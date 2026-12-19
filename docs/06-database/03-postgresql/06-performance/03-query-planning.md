# PostgreSQL Query Planning

Query planning is the process PostgreSQL uses to determine how an SQL query should be executed.

When you submit a query, PostgreSQL does not simply execute SQL clauses in the order they appear. It analyzes the query, considers possible execution strategies, estimates their costs, and selects a plan.

The selected plan is called the **execution plan** or **query plan**.

Understanding query planning helps database developers:

* Understand why PostgreSQL chooses a particular index.
* Diagnose inefficient sequential scans.
* Optimize JOIN operations.
* Understand query costs and row estimates.
* Identify poor cardinality estimates.
* Improve index design.
* Investigate performance differences between environments.

# 🗁 Query Planning Lifecycle

PostgreSQL processes a query through several stages.

```text
SQL Query
    |
    v
Parsing
    |
    v
Analysis and Transformation
    |
    v
Query Rewriting
    |
    v
Planning and Optimization
    |
    v
Execution Plan
    |
    v
Query Execution
    |
    v
Results
```

**Parsing**

PostgreSQL checks SQL syntax and converts the query into an internal representation.

**Analysis and Transformation**

PostgreSQL resolves database objects, identifies columns, determines data types, and checks permissions.

**Query Rewriting**

The query rewriter applies rules and transformations, including applicable view expansion and rewrite rules.

**Planning and Optimization**

The planner considers possible execution strategies and estimates their costs.

**Execution**

The executor runs the selected plan and produces the requested result.

# 🗁 What Is the Query Planner?

The PostgreSQL query planner is responsible for selecting an efficient execution strategy.

For example:

```sql
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

PostgreSQL might choose:

* Sequential Scan.
* Index Scan.
* Bitmap Index Scan followed by Bitmap Heap Scan.

The selected strategy depends on factors such as:

* Table size.
* Number of matching rows.
* Available indexes.
* Data distribution.
* Statistics.
* Planner configuration.
* Estimated operation costs.

The planner chooses the plan with the lowest estimated cost among the alternatives it considers.

The lowest estimated cost does not always produce the fastest real execution.

# 🗁 What Is an Execution Plan?

An execution plan describes the operations PostgreSQL will perform to execute a query.

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Possible output:

```text
Index Scan using users_email_idx on users
  (cost=0.29..8.30 rows=1 width=72)
  Index Cond: (email = 'alice@example.com')
```

This plan indicates that PostgreSQL intends to use an index named `users_email_idx`.

The execution plan is represented as a tree of plan nodes.

Each node performs a particular operation and may consume rows from child nodes.

# 🗁 Understanding Planner Cost

Consider:

```text
(cost=0.29..8.30 rows=1 width=72)
```

The values represent:

| Field | Meaning |
| --- | --- |
| `0.29` | Estimated startup cost |
| `8.30` | Estimated total cost |
| `1` | Estimated output rows |
| `72` | Estimated average output row width in bytes |

**Startup Cost**

The estimated cost before the node can return its first row.

Some operations need to perform substantial work before producing any output.

For example, a Sort node generally needs to process its input before returning the first sorted row.

**Total Cost**

The estimated cost to complete the node and produce all its output rows.

Planner costs are expressed in arbitrary cost units, not milliseconds.

They are estimates used to compare execution strategies.

**Rows**

The estimated number of rows produced by the plan node.

**Width**

The estimated average size of each output row, measured in bytes.

# 🗁 How PostgreSQL Estimates Cost

PostgreSQL uses cost parameters to estimate the relative expense of different operations.

Important planner cost settings include:

| Setting | Purpose |
| --- | --- |
| `seq_page_cost` | Estimated cost of sequential page access |
| `random_page_cost` | Estimated cost of nonsequential page access |
| `cpu_tuple_cost` | Estimated cost of processing a row |
| `cpu_index_tuple_cost` | Estimated cost of processing an index entry |
| `cpu_operator_cost` | Estimated cost of evaluating an operator or function |
| `parallel_setup_cost` | Estimated overhead of starting parallel workers |
| `parallel_tuple_cost` | Estimated cost of transferring tuples between processes |

Inspect their current values:

```sql
SELECT
    name,
    setting,
    unit,
    source
FROM pg_settings
WHERE name IN (
    'seq_page_cost',
    'random_page_cost',
    'cpu_tuple_cost',
    'cpu_index_tuple_cost',
    'cpu_operator_cost',
    'parallel_setup_cost',
    'parallel_tuple_cost'
)
ORDER BY name;
```

PostgreSQL uses these parameters together with statistics and other planning information.

They influence estimated costs, not actual query execution time directly.

Avoid changing planner cost settings simply to force a preferred execution plan. Calibrate them only when you have evidence that the current cost model does not represent your environment adequately.

# 🗁 Sequential Scan Selection

A Sequential Scan reads table pages and examines rows to determine which satisfy the query.

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE status = 'active';
```

Possible plan:

```text
Seq Scan on users
  (cost=0.00..1800.00 rows=80000 width=120)
  Filter: (status = 'active')
```

PostgreSQL may choose a sequential scan when:

* The table is small.
* A large percentage of rows match.
* An index is unavailable.
* Reading the table sequentially is estimated to be cheaper.
* The query needs many columns or rows.

A sequential scan is not inherently inefficient.

For example, if 90% of a table must be returned, reading the table sequentially may be more efficient than performing many separate index-driven table accesses.

# 🗁 Index Scan Selection

An Index Scan uses an index to locate matching entries and retrieve corresponding table rows.

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Possible plan:

```text
Index Scan using users_email_idx on users
  (cost=0.29..8.30 rows=1 width=72)
  Index Cond: (email = 'alice@example.com')
```

An Index Scan can be beneficial when the query retrieves a relatively small number of rows.

However, index access also has costs:

* Traversing the index.
* Locating matching entries.
* Accessing corresponding table pages.
* Performing visibility checks when necessary.

PostgreSQL compares these costs with alternative strategies before selecting a plan.

# 🗁 Bitmap Scan Selection

A Bitmap Scan combines index lookup with heap access.

It commonly appears as two nodes:

```text
Bitmap Heap Scan on users
  Recheck Cond: (status = 'active')
  -> Bitmap Index Scan on users_status_idx
       Index Cond: (status = 'active')
```

The Bitmap Index Scan identifies matching tuple locations.

The Bitmap Heap Scan uses that information to access the corresponding table pages.

This strategy can be efficient when multiple matching rows are distributed across the table.

Bitmap scans can also combine results from multiple indexes using BitmapAnd and BitmapOr operations.

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE status = 'active'
  AND country = 'Bangladesh';
```

PostgreSQL may use separate indexes and combine their bitmap results.

The planner determines whether this strategy is worthwhile.

# 🗁 Join Planning

PostgreSQL considers different algorithms for joining tables.

The main join algorithms are:

* Nested Loop Join.
* Hash Join.
* Merge Join.

The planner selects an algorithm based on estimated row counts, available indexes, ordering, memory, and other costs.

**Nested Loop Join**

A Nested Loop Join processes rows from one input and searches the other input for matching rows.

Example:

```sql
EXPLAIN
SELECT
    u.name,
    o.total
FROM users AS u
JOIN orders AS o
    ON o.user_id = u.id
WHERE u.id = 10;
```

Possible plan:

```text
Nested Loop
  -> Index Scan using users_pkey on users u
       Index Cond: (id = 10)
  -> Index Scan using orders_user_id_idx on orders o
       Index Cond: (user_id = u.id)
```

Nested Loop is often effective when the outer input is small and the inner lookup is efficient.

**Hash Join**

A Hash Join builds a hash table from one input and probes it using the other input.

Example:

```sql
EXPLAIN
SELECT *
FROM users AS u
JOIN orders AS o
    ON o.user_id = u.id;
```

Possible plan:

```text
Hash Join
  Hash Cond: (o.user_id = u.id)
  -> Seq Scan on orders o
  -> Hash
       -> Seq Scan on users u
```

Hash Join is commonly useful for equality joins involving substantial inputs.

**Merge Join**

A Merge Join processes two inputs ordered by their join keys.

Example:

```sql
EXPLAIN
SELECT *
FROM users AS u
JOIN orders AS o
    ON o.user_id = u.id;
```

Possible plan:

```text
Merge Join
  Merge Cond: (u.id = o.user_id)
  -> Index Scan using users_pkey on users u
  -> Index Scan using orders_user_id_idx on orders o
```

The inputs must be available in the required ordering. PostgreSQL may obtain that ordering from indexes or explicit sorting.

# 🗁 Join Order Optimization

Consider a query joining three tables:

```sql
SELECT *
FROM users AS u
JOIN orders AS o
    ON o.user_id = u.id
JOIN order_items AS oi
    ON oi.order_id = o.id;
```

PostgreSQL can consider different join orders.

Conceptually:

```text
(users JOIN orders) JOIN order_items
```

Or:

```text
users JOIN (orders JOIN order_items)
```

The best order depends on estimated intermediate result sizes and join costs.

Poor cardinality estimates can cause the planner to choose an inefficient join order.

For sufficiently large join problems, PostgreSQL may use GEQO (Genetic Query Optimization) to search for a reasonable join strategy without exhaustively exploring every possible join order.

# 🗁 Cardinality Estimation

Cardinality estimation is the process of predicting how many rows an operation will return.

Example:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE status = 'pending';
```

Possible estimate:

```text
Seq Scan on orders
  (cost=0.00..2000.00 rows=10000 width=80)
  Filter: (status = 'pending')
```

The planner estimates that 10,000 rows will match.

Cardinality estimates influence:

* Scan selection.
* Join order.
* Join algorithm.
* Sorting strategy.
* Aggregation strategy.
* Memory requirements.

Incorrect estimates can produce poor plans even when indexes and query syntax are otherwise appropriate.

# 🗁 PostgreSQL Statistics

PostgreSQL maintains statistics describing table and column data distributions.

The planner uses these statistics to estimate query costs and row counts.

Inspect statistics:

```sql
SELECT
    attname,
    null_frac,
    n_distinct,
    most_common_vals,
    most_common_freqs,
    histogram_bounds
FROM pg_stats
WHERE tablename = 'orders';
```

Important fields:

| Field | Meaning |
| --- | --- |
| `null_frac` | Estimated fraction of NULL values |
| `n_distinct` | Estimated number of distinct values |
| `most_common_vals` | Most common column values |
| `most_common_freqs` | Frequencies of common values |
| `histogram_bounds` | Histogram boundaries for data distribution |

Refresh statistics:

```sql
ANALYZE orders;
```

Collect statistics for all tables in the current database:

```sql
ANALYZE;
```

PostgreSQL also performs automatic statistics collection through autovacuum when appropriately configured.

# 🗁 Statistics Target

The statistics target influences the amount of detail collected for a column.

Example:

```sql
ALTER TABLE orders
ALTER COLUMN status
SET STATISTICS 500;
```

Refresh statistics:

```sql
ANALYZE orders;
```

Inspect the configured target:

```sql
SELECT
    attname,
    attstattarget
FROM pg_attribute
WHERE attrelid = 'orders'::regclass
  AND attnum > 0
  AND NOT attisdropped;
```

A higher target can improve estimates for columns with complex or highly skewed distributions.

However, collecting more statistics consumes additional analysis time and catalog storage.

Use higher targets selectively for columns where better estimates are valuable.

# 🗁 Extended Statistics

Ordinary column statistics may not fully represent relationships between multiple columns.

PostgreSQL supports extended statistics to capture additional information.

**Dependencies**

Captures functional dependencies between columns.

```sql
CREATE STATISTICS users_location_dependencies
    (dependencies)
ON country, city
FROM users;
```

**Most Common Values**

Captures common combinations of column values.

```sql
CREATE STATISTICS users_location_mcv
    (mcv)
ON country, city
FROM users;
```

**N-Distinct**

Captures the estimated number of distinct combinations.

```sql
CREATE STATISTICS users_location_ndistinct
    (ndistinct)
ON country, city
FROM users;
```

You can combine multiple kinds:

```sql
CREATE STATISTICS users_location_stats
    (dependencies, mcv, ndistinct)
ON country, city
FROM users;
```

Refresh statistics:

```sql
ANALYZE users;
```

Extended statistics are useful when query predicates involve correlated columns or grouping by multiple columns.

They do not automatically improve every possible query.

# 🗁 Prepared Statements and Generic Plans

Prepared statements allow PostgreSQL to parse and plan a statement for repeated execution.

Example:

```sql
PREPARE user_by_status(text) AS
SELECT *
FROM users
WHERE status = $1;
```

Execute:

```sql
EXECUTE user_by_status('active');
```

PostgreSQL can use either:

* A custom plan based on the supplied parameter values.
* A generic plan that is independent of individual parameter values.

A custom plan can account for the specific parameter value.

A generic plan avoids repeatedly planning for different values.

However, if parameter values have significantly different data distributions, one generic plan may not be optimal for every execution.

PostgreSQL can choose between custom and generic plans according to its plan-cache behavior and configuration.

Inspect prepared statements:

```sql
SELECT *
FROM pg_prepared_statements;
```

The `plan_cache_mode` setting can influence plan selection:

```sql
SHOW plan_cache_mode;
```

Its possible values include:

```text
auto
force_custom_plan
force_generic_plan
```

These settings are useful for controlled investigation, but forcing a plan type globally is not a general optimization strategy.

# 🗁 Query Rewriting and Planner Transformations

PostgreSQL can transform queries into alternative internal representations when the transformation preserves semantics.

Examples include:

* Simplifying expressions.
* Expanding views.
* Pulling up certain subqueries.
* Optimizing predicates.
* Reordering eligible joins.
* Eliminating unnecessary operations.

For example:

```sql
SELECT *
FROM users
WHERE id IN (
    SELECT user_id
    FROM orders
);
```

Depending on the query and constraints, PostgreSQL may transform the operation into a semi-join strategy.

Do not assume that SQL written with a particular syntax must produce a particular execution strategy.

The execution plan is the authoritative way to inspect what PostgreSQL selected.

# 🗁 CTE Planning and Materialization

Common Table Expressions can influence query planning.

Example:

```sql
WITH active_users AS (
    SELECT *
    FROM users
    WHERE status = 'active'
)
SELECT *
FROM active_users
WHERE country = 'Bangladesh';
```

In modern PostgreSQL, a non-recursive, side-effect-free CTE referenced once can generally be folded into its parent query.

This allows the planner to optimize the combined query.

A CTE can be explicitly marked:

```sql
WITH active_users AS MATERIALIZED (
    SELECT *
    FROM users
    WHERE status = 'active'
)
SELECT *
FROM active_users;
```

Or:

```sql
WITH active_users AS NOT MATERIALIZED (
    SELECT *
    FROM users
    WHERE status = 'active'
)
SELECT *
FROM active_users;
```

**MATERIALIZED**

Requests separate calculation of the CTE result.

**NOT MATERIALIZED**

Allows the CTE to be merged into the surrounding query when permitted.

Materialization can be beneficial when a result is reused or when separate evaluation is desirable.

Inlining can be beneficial when it allows predicate pushdown and other optimizations.

These options have restrictions, particularly for recursive or side-effecting CTEs.

# 🗁 Partition Pruning

Partitioned tables allow PostgreSQL to eliminate partitions that cannot contain matching rows.

Example:

```sql
CREATE TABLE orders (
    id BIGINT,
    order_date DATE,
    total NUMERIC(12, 2)
)
PARTITION BY RANGE (order_date);
```

Suppose monthly partitions exist.

Query:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE order_date >= DATE '2026-01-01'
  AND order_date < DATE '2026-02-01';
```

PostgreSQL may scan only the relevant partition.

This is called partition pruning.

Partition pruning can happen during planning or execution, depending on the query and parameter values.

It is especially valuable for large partitioned tables when queries filter on partition keys.

# 🗁 Parallel Query Planning

PostgreSQL can choose parallel execution when it estimates that parallel processing will reduce overall cost.

A parallel plan may contain:

* Parallel Seq Scan.
* Parallel Index Scan.
* Parallel Bitmap Heap Scan.
* Gather.
* Gather Merge.
* Parallel Hash.
* Partial Aggregate.

Example:

```sql
EXPLAIN
SELECT
    status,
    COUNT(*)
FROM orders
GROUP BY status;
```

Possible plan:

```text
Finalize GroupAggregate
  -> Gather Merge
       Workers Planned: 2
       -> Partial GroupAggregate
            -> Parallel Seq Scan on orders
```

Parallel execution introduces overhead:

* Starting workers.
* Coordinating processes.
* Transferring tuples.
* Combining partial results.

A query may be too small to benefit from parallelism.

Relevant configuration settings include:

```sql
SHOW max_parallel_workers;
SHOW max_parallel_workers_per_gather;
SHOW min_parallel_table_scan_size;
SHOW min_parallel_index_scan_size;
SHOW parallel_setup_cost;
SHOW parallel_tuple_cost;
```

The planner considers these settings when evaluating parallel plans.

# 🗁 Planner Configuration

PostgreSQL exposes configuration parameters that influence planner behavior.

Examples:

```sql
SHOW enable_seqscan;
SHOW enable_indexscan;
SHOW enable_bitmapscan;
SHOW enable_nestloop;
SHOW enable_hashjoin;
SHOW enable_mergejoin;
```

These `enable_*` settings can discourage particular plan types for diagnostic purposes.

For example:

```sql
BEGIN;

SET LOCAL enable_seqscan = off;

EXPLAIN
SELECT *
FROM users
WHERE email = 'alice@example.com';

ROLLBACK;
```

This can help investigate alternative plans.

However, these settings are not reliable substitutes for correct statistics, suitable indexes, or good query design.

Some planner methods cannot be completely disabled in every circumstance; certain settings only discourage their use.

# 🗁 Generic Cost vs Real Execution Time

Consider two plans:

```text
Plan A:
  cost=0.29..50.00
```

```text
Plan B:
  cost=0.50..45.00
```

Plan B has a lower estimated total cost.

However, actual performance can differ because of:

* Cache state.
* Storage latency.
* Concurrent workloads.
* Data changes.
* Parameter values.
* Memory pressure.
* Worker availability.
* Operating system behavior.

Use:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE status = 'pending';
```

to compare actual execution behavior.

Remember that even actual execution measurements are specific to the tested execution environment and conditions.

# 🗁 Common Query Planning Problems

**Incorrect Row Estimates**

Possible causes:

* Stale statistics.
* Skewed data.
* Correlated columns.
* Insufficient statistics detail.

Possible investigation:

```sql
ANALYZE orders;
```

Inspect `pg_stats` and consider extended statistics.

**Unexpected Sequential Scan**

Possible causes:

* Low selectivity.
* Small table size.
* Missing index.
* High estimated index access cost.

Inspect the query predicate, statistics, and index design.

**Poor Join Order**

Possible causes:

* Incorrect cardinality estimates.
* Complex joins.
* Missing useful indexes.
* Large intermediate results.

Inspect actual and estimated row counts for each join input.

**Generic Plan Performs Poorly**

Possible causes:

* Highly skewed parameter values.
* Different query selectivity across executions.

Compare custom and generic plans in a controlled environment.

**Parallel Plan Is Slower**

Possible causes:

* Worker startup overhead.
* Small input size.
* Process coordination overhead.
* Data transfer overhead.

Compare parallel and non-parallel execution using representative workloads.

# 🗁 Practical Query Planning Workflow

Use the following workflow when investigating query planning.

**Inspect the Plan**

```sql
EXPLAIN
SELECT *
FROM orders
WHERE status = 'pending';
```

Understand the selected scan and plan nodes.

**Measure Actual Execution**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE status = 'pending';
```

Compare estimates with actual results.

**Inspect Statistics**

```sql
SELECT *
FROM pg_stats
WHERE tablename = 'orders';
```

Check whether the statistics represent the current data distribution.

**Refresh Statistics**

```sql
ANALYZE orders;
```

Repeat the execution-plan inspection.

**Investigate Indexes**

```sql
SELECT
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'orders';
```

Check whether available indexes support the query's predicates, joins, and ordering.

**Inspect Join Strategies**

Look for Nested Loop, Hash Join, and Merge Join nodes.

Investigate their input sizes and estimated costs.

**Check Parallel Execution**

Inspect whether the planner selected parallel operations and whether the workload can benefit from them.

**Compare Results**

Record the original and revised plans.

Evaluate actual execution time, buffer activity, and resource consumption rather than relying on cost estimates alone.

# 🗁 Best Practices

* Understand the execution plan before modifying a query.
* Treat planner costs as relative estimates, not milliseconds.
* Compare estimated rows with actual rows.
* Keep table statistics current.
* Use extended statistics when column relationships affect estimates.
* Design indexes around actual query patterns.
* Do not assume an index scan is always faster.
* Do not force a join algorithm without evidence.
* Investigate generic plans when parameter values have different selectivity.
* Use partition pruning for suitable large partitioned datasets.
* Evaluate parallel execution overhead.
* Use planner configuration switches primarily for controlled diagnostics.
* Measure performance with representative data and workloads.
* Compare actual execution results after every optimization.

# 🗁 Practical Exercises

**Exercise: Inspect a Query Plan**

* Create a users table.
* Insert thousands of rows.
* Execute a filtered SELECT query.
* Run EXPLAIN.
* Identify the selected scan method.
* Explain the estimated cost and row count.

**Exercise: Compare Scan Strategies**

* Run a query without a supporting index.
* Create an index on the filtering column.
* Compare the execution plans.
* Test queries with both selective and nonselective predicates.
* Explain why PostgreSQL may prefer different scan strategies.

**Exercise: Investigate Cardinality**

* Create a table containing highly skewed values.
* Run a filtered query.
* Compare estimated and actual rows.
* Run ANALYZE.
* Increase the statistics target for the relevant column.
* Compare the estimates again.

**Exercise: Extended Statistics**

* Create a table containing related country and city columns.
* Run a query filtering on both columns.
* Examine its estimated row count.
* Create extended statistics.
* Run ANALYZE.
* Compare the execution plan.

**Exercise: Join Algorithms**

* Create two related tables.
* Populate them with representative data.
* Execute a JOIN query.
* Identify its join algorithm.
* Experiment with different table sizes and selectivity.
* Explain how the plan changes.

**Exercise: Prepared Statements**

* Create a prepared statement with a parameterized predicate.
* Execute it with common and uncommon values.
* Inspect prepared statement statistics.
* Compare custom and generic plans using controlled settings.

**Exercise: Partition Pruning**

* Create a range-partitioned table.
* Insert data into multiple partitions.
* Query a limited date range.
* Run EXPLAIN.
* Identify which partitions PostgreSQL scans.

# 🗁 Knowledge Check

* What is query planning?
* What are the major stages between SQL submission and execution?
* What is an execution plan?
* What does startup cost represent?
* What does total cost represent?
* Why are planner costs not measured in milliseconds?
* When might PostgreSQL choose a sequential scan?
* How does an Index Scan work?
* What is the purpose of a Bitmap Heap Scan?
* What are the differences between Nested Loop, Hash Join, and Merge Join?
* What is cardinality estimation?
* How do statistics influence query planning?
* What is the purpose of ANALYZE?
* What are extended statistics?
* What is the difference between a custom plan and a generic plan?
* What is partition pruning?
* How does PostgreSQL decide whether to use parallel execution?
* Why should planner configuration switches be used carefully?
* Why can the lowest estimated cost fail to produce the fastest actual execution?

# 🗁 Key Takeaways

* PostgreSQL uses a cost-based planner to select execution strategies.
* Query planning considers available indexes, statistics, data distribution, and estimated costs.
* Execution plans consist of interconnected plan nodes.
* Sequential scans, index scans, and bitmap scans serve different workloads.
* PostgreSQL supports Nested Loop, Hash, and Merge Join algorithms.
* Accurate cardinality estimates are essential for good planning decisions.
* ANALYZE and extended statistics can improve estimates.
* Prepared statements may use custom or generic plans.
* Partition pruning avoids scanning irrelevant partitions.
* Parallel execution can improve large queries but introduces overhead.
* Actual performance must be measured using representative workloads.

# 🗁 Further Reading

* [PostgreSQL Query Planning](https://www.postgresql.org/docs/current/planner-optimizer.html)
* [PostgreSQL Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
* [PostgreSQL Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html)
* [PostgreSQL Planner Configuration](https://www.postgresql.org/docs/current/runtime-config-query.html)
* [PostgreSQL Parallel Query](https://www.postgresql.org/docs/current/parallel-query.html)
* [PostgreSQL Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
* [PostgreSQL PREPARE](https://www.postgresql.org/docs/current/sql-prepare.html)
