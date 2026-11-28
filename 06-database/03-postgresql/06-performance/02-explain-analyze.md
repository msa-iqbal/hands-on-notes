# PostgreSQL EXPLAIN ANALYZE

**EXPLAIN ANALYZE** is a PostgreSQL command that executes an SQL statement and displays its actual execution statistics alongside the query plan.

While ordinary `EXPLAIN` shows what PostgreSQL estimates will happen, `EXPLAIN ANALYZE` shows what actually happened during execution.

It is one of the most important tools for diagnosing slow queries and optimizing database performance.

With EXPLAIN ANALYZE, you can investigate:

* Actual execution time.
* Actual number of rows returned.
* Number of times each plan node executed.
* Differences between estimated and actual row counts.
* Sequential scans and index scans.
* Join performance.
* Sorting and aggregation costs.
* Buffer usage.
* Temporary file activity.
* Parallel execution behavior.

# 🗁 EXPLAIN vs EXPLAIN ANALYZE

Both commands generate execution plans, but they provide different information.

**EXPLAIN**

```sql
EXPLAIN
SELECT *
FROM users
WHERE id = 10;
```

Displays the planned execution strategy and estimated statistics.

It does not execute the normal SELECT operation.

**EXPLAIN ANALYZE**

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE id = 10;
```

Executes the SELECT statement and reports actual execution statistics.

| Feature | EXPLAIN | EXPLAIN ANALYZE |
| --- | --- | --- |
| Generates a query plan | Yes | Yes |
| Executes the query | No, not normally | Yes |
| Displays estimated rows | Yes | Yes |
| Displays actual rows | No | Yes |
| Displays actual execution time | No | Yes |
| Useful for measuring runtime behavior | Limited | Yes |
| Executes data modifications | No, not normally | Yes |

# 🗁 Basic Syntax

```sql
EXPLAIN ANALYZE query;
```

Example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Possible output:

```text
Index Scan using users_email_idx on users
  (cost=0.29..8.30 rows=1 width=72)
  (actual time=0.025..0.027 rows=1 loops=1)
  Index Cond: (email = 'alice@example.com')
Planning Time: 0.150 ms
Execution Time: 0.050 ms
```

The output contains estimated statistics and actual execution statistics.

Understanding both is essential for interpreting query performance.

# 🗁 Understanding Actual Execution Statistics

Consider:

```text
(actual time=0.025..0.027 rows=1 loops=1)
```

This section contains three important measurements.

**Actual Time**

```text
actual time=0.025..0.027
```

The first value represents the time until the node produces its first row.

The second value represents the time until the node finishes producing its rows.

Times are measured in milliseconds.

**Actual Rows**

```text
rows=1
```

The node produced one row per execution loop, on average as displayed by PostgreSQL.

**Loops**

```text
loops=1
```

The number of times the plan node executed.

A node inside a Nested Loop Join might execute thousands of times.

# 🗁 Understanding Loops

Consider this output:

```text
Nested Loop
  (actual time=0.050..2.500 rows=100 loops=1)
  -> Seq Scan on users
       (actual time=0.020..0.300 rows=100 loops=1)
  -> Index Scan using orders_user_id_idx on orders
       (actual time=0.010..0.015 rows=1 loops=100)
```

The inner Index Scan executed 100 times.

This happens because the Nested Loop processes rows from the outer input and executes the inner operation for each relevant outer row.

When interpreting actual time and row counts for nodes with multiple loops, remember that PostgreSQL reports per-loop averages for these measurements.

An approximate total number of rows emitted by a node can be calculated as:

```text
Actual rows × loops
```

For example:

```text
1 row × 100 loops = approximately 100 rows
```

However, do not multiply every displayed timing value by loops and treat it as total wall-clock query time.

Nested execution, parallel workers, and parent plan nodes make timing interpretation more complicated.

# 🗁 Planning Time

Example:

```text
Planning Time: 0.150 ms
```

Planning Time represents the time PostgreSQL spent generating the execution plan.

Planning includes activities such as:

* Parsing and analyzing the query.
* Considering possible execution strategies.
* Estimating operation costs.
* Choosing scan methods.
* Choosing join order and algorithms.

Planning time is separate from the execution time reported for the statement.

For frequently executed queries, planning overhead can matter, particularly when queries are complex or repeatedly planned.

# 🗁 Execution Time

Example:

```text
Execution Time: 0.050 ms
```

Execution Time represents the time spent executing the statement after planning.

It includes executor-related work and applicable execution overhead, but does not represent the entire client-observed request duration.

For example, it does not necessarily include:

* Application processing.
* Network transmission to the application.
* Client-side result processing.
* Time spent waiting before the statement reaches PostgreSQL.

When investigating end-to-end application latency, measure database execution and application-level latency separately.

# 🗁 Estimated Rows vs Actual Rows

One of the most valuable uses of EXPLAIN ANALYZE is comparing estimated rows with actual rows.

Example:

```text
Index Scan using orders_status_idx on orders
  (cost=0.29..20.50 rows=10 width=64)
  (actual time=0.030..0.900 rows=5000 loops=1)
  Index Cond: (status = 'pending')
```

Comparison:

| Metric | Estimated | Actual |
|---|---:|---:|
| Rows | 10 | 5000 |

PostgreSQL expected 10 rows but received 5000.

This is a significant estimation error.

Poor estimates can lead to inefficient decisions involving:

* Index scans.
* Sequential scans.
* Join algorithms.
* Join order.
* Hash table sizing.
* Sort operations.
* Memory usage.

A planner that expects only 10 rows may choose a plan that becomes inefficient when thousands of rows are actually returned.

# 🗁 Why Row Estimates Can Be Wrong

Several factors can produce inaccurate row estimates.

**Outdated Statistics**

PostgreSQL uses statistics to estimate data distribution.

If the statistics do not reflect the current table contents, estimates can become inaccurate.

Refresh them using:

```sql
ANALYZE orders;
```

**Skewed Data Distribution**

A column might contain a small number of very common values and many uncommon values.

Example:

```text
status:
    pending     80%
    completed   15%
    cancelled    5%
```

A query filtering for `pending` behaves differently from a query filtering for `cancelled`.

PostgreSQL uses column statistics to estimate selectivity.

**Correlated Columns**

Two columns may have a relationship that ordinary independent estimates do not capture accurately.

For example:

```text
country = 'Bangladesh'
city = 'Dhaka'
```

These conditions are not statistically independent.

PostgreSQL supports extended statistics for certain cross-column relationships.

Example:

```sql
CREATE STATISTICS users_country_city_stats
    (dependencies, mcv)
ON country, city
FROM users;

ANALYZE users;
```

Extended statistics can improve estimates for queries involving related columns.

**Complex Expressions**

Expressions and functions can make selectivity estimation more difficult.

For example:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'alice@example.com';
```

An appropriate expression index can help with access, while statistics and query design influence estimation quality.

# 🗁 BUFFERS Option

The BUFFERS option displays information about shared buffers and temporary blocks accessed during execution.

Example:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE status = 'pending';
```

Possible output:

```text
Bitmap Heap Scan on orders
  (actual time=0.100..2.500 rows=500 loops=1)
  Recheck Cond: (status = 'pending')
  Heap Blocks: exact=120
  Buffers: shared hit=15 read=120
  -> Bitmap Index Scan on orders_status_idx
       Buffers: shared hit=5
Planning Time: 0.200 ms
Execution Time: 2.700 ms
```

Important buffer metrics include:

**Shared Hit**

```text
shared hit=15
```

The required blocks were found in PostgreSQL's shared buffer cache.

**Shared Read**

```text
shared read=120
```

The required blocks had to be loaded into PostgreSQL shared buffers.

A shared read does not necessarily mean a physical disk read occurred. The operating system may satisfy the read from its own filesystem cache.

**Shared Dirtied**

```text
shared dirtied=5
```

The operation dirtied shared buffer pages.

**Shared Written**

```text
shared written=3
```

The operation caused shared buffer pages to be written.

**Temporary Blocks**

Temporary block metrics describe activity involving temporary files or buffers used by operations such as sorting and hashing when temporary storage is required.

These metrics help identify memory pressure and disk-related work.

# 🗁 BUFFERS Interpretation

Suppose a query produces:

```text
Buffers: shared hit=500 read=200
```

This indicates that:

* 500 block accesses were satisfied from shared buffers.
* 200 block accesses required loading blocks into shared buffers.

It does not necessarily indicate 700 distinct table pages because buffer statistics count accesses and can include repeated access to the same blocks.

High shared reads are not automatically a problem.

Evaluate them alongside:

* Execution time.
* Table size.
* Query selectivity.
* Cache behavior.
* Storage performance.
* Overall workload.

# 🗁 WAL Option

For statements that generate write-ahead log records, PostgreSQL can report WAL-related statistics.

Example:

```sql
EXPLAIN (ANALYZE, WAL)
UPDATE accounts
SET balance = balance - 100
WHERE id = 1;
```

Possible output includes information such as:

```text
WAL:
  records=3
  fpi=1
  bytes=250
```

These values describe WAL activity generated by the execution.

Important fields include:

* `records`: Number of WAL records generated.
* `fpi`: Number of full-page images generated.
* `bytes`: Amount of WAL data generated.

WAL statistics can help investigate the write overhead of data-modification queries.

# 🗁 TIMING Option

The TIMING option controls whether actual timing information is collected for individual plan nodes.

Example:

```sql
EXPLAIN (ANALYZE, TIMING OFF)
SELECT *
FROM orders
WHERE status = 'pending';
```

With `TIMING OFF`, PostgreSQL avoids collecting detailed per-node timing measurements.

Actual row counts and other execution information remain available.

This can reduce measurement overhead for queries where detailed node timing is not necessary.

The overall execution time is still reported.

# 🗁 VERBOSE Option

VERBOSE provides additional details about plan nodes.

Example:

```sql
EXPLAIN (ANALYZE, VERBOSE)
SELECT *
FROM users
WHERE id = 10;
```

It can display:

* Output expressions.
* Schema-qualified object names.
* Additional plan information.
* Details useful for understanding complex queries.

This is especially useful when inspecting joins, subqueries, CTEs, and expressions.

# 🗁 SETTINGS Option

The SETTINGS option displays relevant non-default planner configuration settings that affect planning.

Example:

```sql
EXPLAIN (ANALYZE, SETTINGS)
SELECT *
FROM orders
WHERE status = 'pending';
```

This helps identify whether configuration differences may influence the execution plan.

It is particularly useful when comparing query behavior across environments.

# 🗁 FORMAT JSON

JSON output makes execution plans easier to process programmatically.

Example:

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)
SELECT *
FROM orders
WHERE status = 'pending';
```

The result contains a structured representation of the execution plan.

JSON is useful for:

* Automated performance analysis.
* Plan comparison.
* Monitoring tools.
* Database diagnostics.
* Query optimization workflows.

Other supported output formats include TEXT, YAML, and XML.

# 🗁 Complete EXPLAIN ANALYZE Example

You can combine multiple options:

```sql
EXPLAIN (
    ANALYZE,
    BUFFERS,
    WAL,
    VERBOSE,
    SETTINGS,
    SUMMARY,
    FORMAT TEXT
)
SELECT
    u.id,
    u.name,
    COUNT(o.id) AS total_orders
FROM users AS u
LEFT JOIN orders AS o
    ON o.user_id = u.id
WHERE u.status = 'active'
GROUP BY u.id, u.name
ORDER BY total_orders DESC;
```

This provides a detailed picture of the query's execution.

You can investigate:

* Scan methods.
* Join algorithms.
* Aggregation strategy.
* Sorting operations.
* Estimated and actual rows.
* Per-node execution timing.
* Buffer activity.
* WAL generation where applicable.
* Relevant non-default planner settings.

Not every option is useful for every query. Start with `ANALYZE` and `BUFFERS`, then add other options when investigating a specific problem.

# 🗁 EXPLAIN ANALYZE with UPDATE

EXPLAIN ANALYZE executes UPDATE statements.

Example:

```sql
EXPLAIN ANALYZE
UPDATE products
SET price = price * 1.10
WHERE category = 'electronics';
```

The actual data modification takes place.

If you only want to inspect the execution and roll back transactional changes:

```sql
BEGIN;

EXPLAIN (ANALYZE, BUFFERS)
UPDATE products
SET price = price * 1.10
WHERE category = 'electronics';

ROLLBACK;
```

The rollback reverses transactional table changes.

However, it does not reverse every possible side effect. Sequence advancement and external effects performed by functions or triggers may remain.

# 🗁 EXPLAIN ANALYZE with INSERT

Example:

```sql
EXPLAIN ANALYZE
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

This actually inserts a row.

To inspect it without retaining the transactional insert:

```sql
BEGIN;

EXPLAIN ANALYZE
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');

ROLLBACK;
```

Remember that rollback does not reset sequences or reverse external side effects.

# 🗁 EXPLAIN ANALYZE with DELETE

Example:

```sql
EXPLAIN ANALYZE
DELETE FROM sessions
WHERE expires_at < NOW();
```

This actually deletes matching rows.

For controlled testing:

```sql
BEGIN;

EXPLAIN ANALYZE
DELETE FROM sessions
WHERE expires_at < NOW();

ROLLBACK;
```

Use appropriate care with statements that modify production data.

# 🗁 EXPLAIN ANALYZE and Triggers

When analyzing INSERT, UPDATE, or DELETE statements, PostgreSQL can also report trigger execution information.

Example output:

```text
Trigger trg_update_audit:
  time=0.250 calls=1
```

This helps identify whether triggers contribute significant execution overhead.

A query that appears simple may spend considerable time executing trigger functions.

Review trigger behavior when modifying queries that interact with audit tables, validation logic, or automatic data maintenance.

# 🗁 EXPLAIN ANALYZE and Parallel Execution

Parallel plans can contain nodes such as:

```text
Gather
  Workers Planned: 2
  Workers Launched: 2
  -> Parallel Seq Scan on orders
```

Important fields:

**Workers Planned**

The number of parallel workers PostgreSQL intended to use.

**Workers Launched**

The number of workers that actually started.

These numbers may differ because worker availability depends on system resources and configuration.

With VERBOSE output, PostgreSQL can provide additional per-worker execution details.

When interpreting parallel execution, remember that plan-node timing and row statistics can reflect work across processes. They should not be interpreted as a simple sum of elapsed wall-clock time.

# 🗁 Common Performance Problems

**Large Estimated-versus-Actual Row Differences**

Example:

```text
rows=10
actual rows=100000
```

Possible causes:

* Outdated statistics.
* Data skew.
* Correlated columns.
* Complex expressions.
* Inaccurate selectivity estimates.

Possible solution:

```sql
ANALYZE orders;
```

For correlated columns, consider extended statistics.

**Unexpected Sequential Scans**

A sequential scan may be appropriate for small tables or queries that retrieve a large percentage of rows.

Investigate:

* Table size.
* Selectivity.
* Statistics.
* Index availability.
* Estimated cost.

Do not force index usage without understanding the workload.

**Expensive Nested Loop Joins**

A Nested Loop Join may become expensive when the outer input contains many rows and the inner operation is repeatedly executed.

Investigate:

* Outer row count.
* Inner node loops.
* Index availability.
* Join selectivity.
* Alternative join strategies.

**Expensive Sorting**

Large sorting operations may require temporary storage.

Inspect:

```text
Sort Method: external merge
Disk: 2048kB
```

This indicates that the sort used disk-based temporary storage.

Investigate:

* Whether an index can provide the required ordering.
* Whether the query sorts unnecessary rows.
* Whether the selected columns can be reduced.
* Whether work_mem is appropriate.

**High Buffer Reads**

High shared reads can indicate substantial data access.

Investigate:

* Query selectivity.
* Index effectiveness.
* Table size.
* Cache behavior.
* Storage performance.

**Trigger Overhead**

A data-modification query may spend substantial time executing trigger functions.

Inspect trigger timing and optimize expensive trigger logic when appropriate.

# 🗁 Practical EXPLAIN ANALYZE Workflow

Follow a consistent process when investigating a slow query.

**Understand the Query**

Identify what the query does and what result it should produce.

**Measure the Baseline**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE status = 'pending';
```

Record:

* Execution Time.
* Planning Time.
* Actual Rows.
* Estimated Rows.
* Loops.
* Buffer statistics.

**Inspect the Plan Tree**

Start with the lowest-level scan nodes and work toward the root.

Understand how rows flow through:

* Scans.
* Joins.
* Filters.
* Aggregation.
* Sorting.

**Find the Expensive Operations**

Look for:

* High execution time.
* Large row-estimation errors.
* Repeated expensive loops.
* Excessive buffer reads.
* Temporary disk activity.

**Investigate the Cause**

Possible causes include:

* Missing or unsuitable indexes.
* Outdated statistics.
* Poor join order.
* Inefficient query structure.
* Excessive row retrieval.
* Expensive functions.
* Lock contention or external waiting.

**Make One Change**

For example:

* Create a suitable index.
* Rewrite a predicate.
* Refresh statistics.
* Reduce unnecessary columns.
* Improve a join condition.

**Measure Again**

Execute the same EXPLAIN ANALYZE command and compare the results.

Optimization should be based on measured improvements, not assumptions.

# 🗁 Best Practices

* Use EXPLAIN ANALYZE for actual execution measurements.
* Start with `EXPLAIN (ANALYZE, BUFFERS)`.
* Compare estimated rows with actual rows.
* Understand the meaning of loops.
* Do not interpret planner costs as milliseconds.
* Investigate buffer activity alongside execution time.
* Use TIMING OFF when per-node timing overhead is undesirable.
* Use JSON output for automated analysis.
* Inspect trigger execution for data-modification queries.
* Compare execution plans before and after optimization.
* Avoid changing multiple performance variables simultaneously.
* Remember that EXPLAIN ANALYZE executes the statement.
* Use transaction rollback for controlled testing of transactional modifications.
* Measure end-to-end application latency separately from database execution time.

# 🗁 Practical Exercises

**Exercise: Basic EXPLAIN ANALYZE**

* Create a users table.
* Insert thousands of records.
* Execute a filtered SELECT query.
* Run EXPLAIN ANALYZE.
* Identify actual rows and execution time.
* Compare the estimated and actual row counts.

**Exercise: Index Comparison**

* Execute a query without a supporting index.
* Record its execution plan.
* Create a suitable index.
* Execute the same query again.
* Compare scan methods and buffer usage.

**Exercise: Buffer Analysis**

* Run EXPLAIN ANALYZE with BUFFERS.
* Observe shared hits and reads.
* Execute the query again.
* Compare buffer statistics.
* Explain why cache behavior influences the results.

**Exercise: Join Analysis**

* Create users and orders tables.
* Populate them with representative data.
* Execute a JOIN query.
* Identify the join algorithm.
* Examine the loops and actual row counts.
* Investigate whether an index improves the query.

**Exercise: Sorting**

* Execute a large ORDER BY query.
* Inspect the Sort Method.
* Determine whether temporary disk storage is used.
* Create an appropriate index.
* Compare the execution plans.

**Exercise: Data Modification**

* Execute an UPDATE using EXPLAIN ANALYZE inside a transaction.
* Inspect its execution statistics.
* Roll back the transaction.
* Verify the table contents.
* Investigate whether triggers or constraints contribute overhead.

**Exercise: JSON Plan Analysis**

* Generate a JSON execution plan.
* Identify the root plan node.
* Extract estimated and actual row counts.
* Identify the node with the highest execution time.
* Build a simple script to compare plan statistics.

# 🗁 Knowledge Check

* What is EXPLAIN ANALYZE?
* How is it different from ordinary EXPLAIN?
* What does actual time represent?
* What does actual rows represent?
* What does loops represent?
* Why should actual rows be compared with estimated rows?
* What is Planning Time?
* What is Execution Time?
* What does BUFFERS display?
* What is the difference between shared hit and shared read?
* Does a shared read always indicate physical disk access?
* What does the WAL option measure?
* What does TIMING OFF change?
* Why is JSON plan output useful?
* Does EXPLAIN ANALYZE execute UPDATE statements?
* How can you test an UPDATE and roll back its transactional changes?
* Why can PostgreSQL choose a sequential scan despite an available index?
* What does an external merge sort indicate?
* How can you investigate expensive Nested Loop operations?
* Why should query performance be measured before and after optimization?

# 🗁 Key Takeaways

* EXPLAIN ANALYZE executes SQL statements and reports actual execution statistics.
* It provides actual rows, execution times, and loop counts.
* Comparing estimates with actual measurements reveals planner estimation problems.
* BUFFERS helps investigate database block access and cache behavior.
* WAL statistics help analyze write-related overhead.
* TIMING OFF reduces detailed per-node timing collection.
* Parallel execution plans require careful interpretation.
* EXPLAIN ANALYZE executes INSERT, UPDATE, and DELETE statements.
* Transaction rollback can reverse transactional changes during controlled tests, but not every possible side effect.
* Systematic optimization requires measuring a baseline, making controlled changes, and measuring again.

# 🗁 Further Reading

* [PostgreSQL Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
* [PostgreSQL EXPLAIN Command](https://www.postgresql.org/docs/current/sql-explain.html)
* [PostgreSQL Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html)
* [PostgreSQL Extended Statistics](https://www.postgresql.org/docs/current/planner-stats.html#PLANNER-STATS-EXTENDED)
* [PostgreSQL Parallel Query](https://www.postgresql.org/docs/current/parallel-query.html)
* [PostgreSQL Runtime Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
