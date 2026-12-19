# Query Plans

A query plan is the execution strategy selected by a database query optimizer to retrieve or modify data.

When a SQL query is submitted, the database does not necessarily execute it in the order in which it is written. Instead, the optimizer evaluates possible execution strategies and selects a plan based on estimated costs.

Understanding query plans is essential for database performance engineering because they reveal how a database accesses tables, uses indexes, joins records, sorts results, and performs aggregations.

# 🗁 What Is a Query Plan?

A query plan describes the operations a database performs to execute a query.

Consider:

```sql
SELECT
    id,
    name,
    email
FROM users
WHERE email = 'alice@example.com';
```

The database might use an index scan:

```text
Index Scan using idx_users_email on users
  Index Cond: (email = 'alice@example.com')
```

Alternatively, it might scan the entire table:

```text
Seq Scan on users
  Filter: (email = 'alice@example.com')
```

Both plans can return the correct result, but their performance may differ significantly depending on table size, data distribution, and available indexes.

# 🗁 Why Query Plans Matter

Query plans help database engineers understand:

* Whether an index is being used.
* Whether the database performs a sequential scan.
* How tables are joined.
* Whether sorting is required.
* How many rows are estimated and actually processed.
* Whether operations consume excessive memory.
* Whether intermediate results are large.
* Whether execution spills to disk.
* Which operations contribute most to execution cost.

Without examining the execution plan, optimization often becomes guesswork.

# 🗁 Query Planning Lifecycle

A simplified query processing lifecycle looks like this:

```text
SQL Statement
     |
     v
Parser
     |
     v
Query Validation
     |
     v
Query Rewriter
     |
     v
Query Optimizer
     |
     v
Execution Plan
     |
     v
Query Executor
     |
     v
Result
```

**Parser**

Checks SQL syntax and creates an internal representation.

**Query validation**

Checks referenced tables, columns, data types, and permissions.

**Query rewriter**

Transforms the query into an equivalent representation where appropriate.

**Query optimizer**

Evaluates possible execution strategies and estimates their costs.

**Execution plan**

Represents the selected strategy.

**Query executor**

Runs the operations described by the selected plan.

# 🗁 Estimated Cost

Database optimizers estimate the resources required by different execution strategies.

PostgreSQL commonly displays cost information in this format:

```text
(cost=0.42..8.44 rows=1 width=64)
```

The values represent:

| Field | Meaning |
| --- | --- |
| `0.42` | Estimated startup cost |
| `8.44` | Estimated total cost |
| `rows=1` | Estimated output row count |
| `width=64` | Estimated average row width in bytes |

PostgreSQL cost units are internal planner units, not milliseconds.

The startup cost estimates the work required before the node can return its first row.

The total cost estimates the work required to produce all rows.

A parent node may consume only part of a child node's output, so actual execution behavior can differ from the full estimated total cost.

# 🗁 Query Plan Nodes

Execution plans are composed of nodes.

Each node represents an operation performed by the database.

Common PostgreSQL plan nodes include:

| Plan node | Purpose |
| --- | --- |
| Seq Scan | Reads a table sequentially |
| Index Scan | Uses an index and fetches table rows |
| Index Only Scan | Attempts to satisfy a query from an index |
| Bitmap Index Scan | Identifies matching index entries |
| Bitmap Heap Scan | Fetches table pages using a bitmap |
| Nested Loop | Joins rows using repeated inner-side execution |
| Hash Join | Joins rows using a hash table |
| Merge Join | Joins ordered inputs |
| Sort | Sorts rows |
| Aggregate | Performs aggregation |
| HashAggregate | Performs hash-based aggregation |
| Limit | Restricts returned rows |
| Materialize | Stores an intermediate result for reuse |
| Gather | Collects parallel worker results |
| Gather Merge | Combines ordered results from parallel workers |

A plan usually forms a tree. Child nodes provide rows to their parent nodes.

# 🗁 Sequential Scan

A sequential scan reads a table's pages and examines its rows.

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE active = TRUE;
```

Possible plan:

```text
Seq Scan on users
  Filter: (active = true)
```

A sequential scan is not automatically inefficient.

It can be the best choice when:

* The table is small.
* A large proportion of rows match.
* An index would require many table lookups.
* The table is already cached.
* The estimated cost of scanning is lower than using an index.

Creating an index does not guarantee that the optimizer will use it.

# 🗁 Index Scan

An index scan uses an index to locate matching rows.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Query:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Possible plan:

```text
Index Scan using idx_users_email on users
  Index Cond: (email = 'alice@example.com')
```

An index scan is particularly useful when a query needs a relatively small number of rows.

However, fetching many scattered table rows can make an index scan more expensive than a sequential scan.

# 🗁 Index Only Scan

An index-only scan attempts to retrieve all required values from an index without visiting the table heap for every matching row.

Example:

```sql
CREATE INDEX idx_users_email_name
ON users(email)
INCLUDE (name);
```

Query:

```sql
EXPLAIN
SELECT email, name
FROM users
WHERE email = 'alice@example.com';
```

Possible plan:

```text
Index Only Scan using idx_users_email_name on users
  Index Cond: (email = 'alice@example.com')
```

PostgreSQL may still need heap visibility checks when visibility map information does not establish that relevant tuples are visible to the current transaction.

Therefore, an index-only scan does not guarantee zero heap fetches.

# 🗁 Bitmap Scan

PostgreSQL can use bitmap scans to combine matching locations from one or more indexes.

Example:

```sql
CREATE INDEX idx_orders_customer
ON orders(customer_id);

CREATE INDEX idx_orders_status
ON orders(status);
```

Query:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001
  AND status = 'completed';
```

A possible plan:

```text
Bitmap Heap Scan on orders
  Recheck Cond: (
    customer_id = 1001
    AND status = 'completed'
  )
  -> BitmapAnd
       -> Bitmap Index Scan on idx_orders_customer
       -> Bitmap Index Scan on idx_orders_status
```

The database combines matching index locations and then retrieves the corresponding table pages.

Bitmap scans can be useful when several index conditions apply or when many rows are retrieved from relatively few table pages.

# 🗁 Nested Loop Join

A nested loop join processes rows from an outer input and searches the inner input for matching rows.

Conceptually:

```text
FOR each outer row:
    Find matching inner rows
```

Example:

```sql
SELECT
    customers.name,
    orders.total_amount
FROM customers
INNER JOIN orders
    ON orders.customer_id = customers.id;
```

Possible plan:

```text
Nested Loop
  -> Seq Scan on customers
  -> Index Scan using idx_orders_customer
       Index Cond: (customer_id = customers.id)
```

Nested loop joins are often effective when:

* The outer input contains relatively few rows.
* The inner input can be accessed efficiently.
* A suitable index exists on the inner join key.

They can become expensive when the outer input is large and the inner operation is repeated many times.

# 🗁 Hash Join

A hash join uses a hash table to match rows from two inputs.

Conceptually:

```text
Build hash table from one input
             |
             v
Scan another input
             |
             v
Find matching hash entries
```

Example:

```sql
SELECT
    customers.name,
    orders.total_amount
FROM customers
INNER JOIN orders
    ON orders.customer_id = customers.id;
```

Possible plan:

```text
Hash Join
  Hash Cond: (orders.customer_id = customers.id)
  -> Seq Scan on orders
  -> Hash
       -> Seq Scan on customers
```

Hash joins are useful for joining substantial datasets when suitable hash-joinable equality conditions exist.

They require memory for the hash table.

If the hash operation exceeds its available memory, it may use temporary disk storage.

# 🗁 Merge Join

A merge join combines two inputs that are ordered by their join keys.

Conceptually:

```text
Sorted Input A       Sorted Input B
      |                     |
      v                     v
   Compare keys and advance through inputs
                 |
                 v
          Matching rows
```

Example:

```sql
SELECT
    customers.id,
    orders.id
FROM customers
INNER JOIN orders
    ON customers.id = orders.customer_id;
```

Possible plan:

```text
Merge Join
  Merge Cond: (customers.id = orders.customer_id)
  -> Index Scan using customers_pkey on customers
  -> Index Scan using idx_orders_customer on orders
```

The optimizer may also sort one or both inputs before performing the merge join.

Merge joins are useful when inputs are already ordered or sorting is reasonably efficient.

# 🗁 Sort Operation

Sorting arranges rows according to specified ordering expressions.

Example:

```sql
EXPLAIN
SELECT *
FROM orders
ORDER BY created_at DESC;
```

Possible plan:

```text
Sort
  Sort Key: created_at DESC
  -> Seq Scan on orders
```

A large sort can consume substantial memory.

If the operation exceeds its available memory, PostgreSQL may use temporary files.

An appropriate index may eliminate the need for a separate sort:

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at DESC);
```

Whether the optimizer uses the index depends on the complete query and its estimated cost.

# 🗁 Aggregate Operations

Aggregation groups rows or calculates summary values.

Example:

```sql
EXPLAIN
SELECT
    customer_id,
    COUNT(*)
FROM orders
GROUP BY customer_id;
```

PostgreSQL may choose:

**HashAggregate**

Builds a hash table to group rows.

**GroupAggregate**

Processes rows ordered by grouping keys.

A large aggregation may require substantial memory or temporary disk activity.

Indexes can sometimes provide useful ordering, but they do not guarantee that aggregation becomes inexpensive.

# 🗁 Parallel Query Plans

PostgreSQL can execute certain operations using multiple worker processes.

Example:

```text
Gather
  Workers Planned: 2
  -> Parallel Seq Scan on orders
```

A parallel plan can divide work across workers and gather the results.

Important considerations:

* Not every operation supports parallel execution.
* Small queries may not benefit.
* Worker startup and coordination have overhead.
* Available worker processes are limited.
* Parallel workers still compete for CPU, memory, and storage resources.

A parallel plan is not automatically faster than a serial plan.

# 🗁 Reading a Query Plan Tree

Consider this simplified plan:

```text
Limit
  -> Sort
       Sort Key: created_at DESC
       -> Seq Scan on orders
            Filter: (status = 'completed')
```

Read the plan from the bottom upward to understand how rows flow through the operations.

**Seq Scan**

Reads the orders table and filters rows.

**Sort**

Orders the qualifying rows by creation time.

**Limit**

Returns only the requested number of rows.

The plan suggests that the database scans and sorts qualifying rows before applying the limit.

An index designed around the filtering and ordering requirements might improve this query.

For example:

```sql
CREATE INDEX idx_orders_status_created
ON orders(status, created_at DESC);
```

The actual benefit must be verified using execution measurements.

# 🗁 Estimated Rows vs Actual Rows

One of the most important query-plan comparisons is estimated row count versus actual row count.

Consider:

```text
Index Scan using idx_orders_customer on orders
  (cost=0.42..15.20 rows=10 width=48)
  (actual time=0.030..8.200 rows=5000 loops=1)
```

The optimizer estimated 10 rows but the operation actually returned 5,000.

This difference may indicate inaccurate statistics or data-distribution assumptions.

Incorrect estimates can cause poor decisions, such as:

* Choosing nested loops for large inputs.
* Choosing unsuitable join strategies.
* Allocating insufficient memory.
* Underestimating sorting or aggregation work.

Investigate statistics and query predicates when estimated and actual row counts differ significantly.

# 🗁 Understanding Loops

PostgreSQL reports the number of times a plan node executes.

Example:

```text
Index Scan using idx_orders_customer on orders
  (actual time=0.010..0.020 rows=2 loops=1000)
```

The node ran 1,000 times.

The displayed actual time and row count are generally per-loop averages when multiple loops occur.

For this example, the node returned approximately 2,000 rows across all executions.

Repeated execution of an expensive inner node can indicate a costly nested loop or correlated operation.

# 🗁 Query Plan Cost and Actual Time

Estimated cost and actual execution time represent different measurements.

Example:

```text
Index Scan
  (cost=0.42..8.44 rows=1 width=64)
  (actual time=0.025..0.030 rows=1 loops=1)
```

**Estimated cost**

The optimizer's internal estimate of resource consumption.

**Actual time**

Measured execution time in milliseconds.

**Actual rows**

Number of rows produced.

**Loops**

Number of node executions.

Never interpret PostgreSQL cost units as milliseconds.

# 🗁 PostgreSQL EXPLAIN

`EXPLAIN` displays the estimated execution plan without executing the query.

Example:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

It helps inspect:

* Selected scan methods.
* Join algorithms.
* Estimated rows.
* Estimated costs.
* Sort operations.
* Index conditions.

`EXPLAIN` is useful when you want to inspect the optimizer's intended strategy without running the query.

# 🗁 PostgreSQL EXPLAIN ANALYZE

`EXPLAIN ANALYZE` executes the query and reports actual runtime measurements.

Example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 1001;
```

It provides:

* Actual execution time.
* Actual row counts.
* Loop counts.
* Estimated versus actual rows.
* Execution-plan details.

For additional information:

```sql
EXPLAIN (
    ANALYZE,
    BUFFERS,
    VERBOSE,
    SETTINGS
)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

**ANALYZE**

Executes the statement and collects actual measurements.

**BUFFERS**

Reports buffer activity.

**VERBOSE**

Displays additional plan details.

**SETTINGS**

Shows relevant non-default planner settings.

Because `EXPLAIN ANALYZE` executes the statement, be careful with data-modifying statements.

A transactional test can use:

```sql
BEGIN;

EXPLAIN ANALYZE
UPDATE orders
SET status = 'archived'
WHERE created_at < TIMESTAMPTZ '2025-01-01 00:00:00+00';

ROLLBACK;
```

The rollback reverses transactional table changes, but execution can still acquire locks, generate work, and trigger external side effects through mechanisms that are not rolled back. Use a safe test environment when appropriate.

# 🗁 Buffer Statistics

PostgreSQL's `BUFFERS` option provides information about buffer activity.

Example:

```text
Buffers: shared hit=120 read=35
```

**shared hit**

The required page was found in PostgreSQL shared buffers.

**shared read**

The page was loaded into shared buffers from the storage layer.

A shared read does not necessarily mean a physical disk read because the operating system may satisfy it from its filesystem cache.

Other fields can include:

* `dirtied`: shared buffers dirtied by the operation.
* `written`: shared buffers written by the operation.
* `temp read`: temporary blocks read.
* `temp written`: temporary blocks written.

Buffer statistics help distinguish memory-cache activity from storage-related work.

# 🗁 MySQL Execution Plans

MySQL provides `EXPLAIN` to inspect query execution strategies.

Example:

```sql
EXPLAIN
SELECT
    id,
    email
FROM users
WHERE email = 'alice@example.com';
```

MySQL plan output can include:

| Field | Purpose |
| --- | --- |
| `id` | Query block identifier |
| `select_type` | Query block type |
| `table` | Table accessed |
| `type` | Access method |
| `possible_keys` | Potential indexes |
| `key` | Selected index |
| `rows` | Estimated rows examined |
| `filtered` | Estimated percentage passing conditions |
| `Extra` | Additional execution information |

MySQL 8.0.18 and later supports:

```sql
EXPLAIN ANALYZE
SELECT
    id,
    email
FROM users
WHERE email = 'alice@example.com';
```

This executes the query and reports actual timing and row information.

# 🗁 MongoDB Execution Plans

MongoDB provides `explain()` to inspect query execution.

Example:

```javascript
db.users.find({
    email: "alice@example.com"
}).explain("executionStats");
```

Important fields include:

| Field | Meaning |
| --- | --- |
| `winningPlan` | Selected execution plan |
| `stage` | Execution stage |
| `nReturned` | Number of returned documents |
| `totalKeysExamined` | Number of index keys examined |
| `totalDocsExamined` | Number of documents examined |
| `executionTimeMillis` | Execution duration measurement |

Common stages include:

* `COLLSCAN`: collection scan.
* `IXSCAN`: index scan.
* `FETCH`: retrieves documents after index access.
* `SORT`: performs sorting.
* `LIMIT`: limits output.

A collection scan is not automatically bad, particularly for small collections or queries that match most documents.

# 🗁 Query Plan Caching and Prepared Statements

Some database engines cache or reuse parts of query processing.

Prepared statements can reduce repeated parsing and planning overhead.

Example in PostgreSQL:

```sql
PREPARE customer_orders (BIGINT) AS
SELECT
    id,
    total_amount
FROM orders
WHERE customer_id = $1;
```

Execute:

```sql
EXECUTE customer_orders(1001);
```

PostgreSQL can use custom or generic plans for prepared statements.

A generic plan is reusable across parameter values, while a custom plan can account for the current parameter values.

If different parameter values have very different data distributions, one reusable plan may not be optimal for every execution.

Plan selection and caching behavior should be considered when investigating parameter-sensitive performance.

# 🗁 Common Query Plan Problems

**Unexpected sequential scan**

Investigate table size, selectivity, statistics, and available indexes.

**Large estimated-versus-actual row difference**

Investigate stale statistics, correlated predicates, and data skew.

**Expensive nested loop**

Check outer row counts and repeated inner scans.

**Large sort operation**

Check sorting requirements, index availability, and memory usage.

**Hash operation spilling to disk**

Investigate hash workload size and memory configuration.

**High loop counts**

Inspect repeatedly executed nodes and correlated operations.

**Large number of rows removed by filter**

Consider whether an appropriate index or more selective access path would reduce scanning.

**Unexpected temporary reads and writes**

Investigate sorting, hashing, aggregation, and memory pressure.

# 🗁 Practical Exercise

Use a PostgreSQL database containing a large orders table.

Start with:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert representative data and run:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    id,
    total_amount
FROM orders
WHERE customer_id = 1001
ORDER BY created_at DESC
LIMIT 20;
```

Complete these tasks:

* Identify the scan method.
* Record estimated and actual row counts.
* Identify sort operations.
* Inspect buffer statistics.
* Create an index on the relevant columns.
* Run the query again.
* Compare both execution plans.
* Test a customer with many orders.
* Test a customer with very few orders.
* Explain why the optimizer may select different plans.

# 🗁 Knowledge Check

* What is a query plan?
* What is the purpose of a query optimizer?
* What does PostgreSQL estimated cost represent?
* What is the difference between startup cost and total cost?
* What is a sequential scan?
* When is an index scan useful?
* What is an index-only scan?
* How does a bitmap scan work?
* What is the difference between nested loop, hash, and merge joins?
* Why can a hash join spill to disk?
* What does a Sort node indicate?
* Why should estimated rows be compared with actual rows?
* What does the loops value represent?
* What is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`?
* What do PostgreSQL buffer statistics reveal?
* What does MongoDB `COLLSCAN` mean?
* Why is a sequential scan not always a performance problem?

# 🗁 Key Takeaways

* Query plans describe how database engines execute queries.
* The optimizer selects execution strategies using estimated costs.
* Query plans contain scan, join, sort, aggregate, and other operation nodes.
* Sequential scans can be efficient when they cost less than index access.
* Nested loop, hash, and merge joins serve different workloads.
* Estimated costs are not execution times.
* Estimated and actual row counts should be compared.
* PostgreSQL `EXPLAIN ANALYZE` executes the statement.
* Buffer statistics help identify memory and storage behavior.
* MySQL and MongoDB provide their own execution-plan diagnostics.
* Execution plans should guide optimization decisions.

# 🗁 Further Reading

* PostgreSQL EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* PostgreSQL Query Planning: <https://www.postgresql.org/docs/current/planner-optimizer.html>
* PostgreSQL EXPLAIN Reference: <https://www.postgresql.org/docs/current/sql-explain.html>
* MySQL EXPLAIN: <https://dev.mysql.com/doc/refman/8.4/en/explain.html>
* MongoDB Explain Results: <https://www.mongodb.com/docs/manual/reference/explain-results/>
