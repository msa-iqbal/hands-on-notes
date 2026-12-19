# EXPLAIN

`EXPLAIN` is a database command used to inspect how a query will be executed.

It reveals the execution strategy selected by the query optimizer, including table scans, index usage, joins, sorting, aggregation, and estimated resource costs.

Understanding `EXPLAIN` is essential for diagnosing slow queries and making evidence-based database performance improvements.

Different database engines provide different implementations:

* PostgreSQL: `EXPLAIN` and `EXPLAIN ANALYZE`.
* MySQL: `EXPLAIN` and `EXPLAIN ANALYZE`.
* MongoDB: `explain()`.
* SQLite: `EXPLAIN QUERY PLAN`.

This document focuses primarily on PostgreSQL, with practical comparisons to other database engines.

# 🗁 What Is EXPLAIN?

`EXPLAIN` displays the execution plan selected by the database optimizer.

Consider:

```sql
EXPLAIN
SELECT
    id,
    name,
    email
FROM users
WHERE email = 'alice@example.com';
```

Possible output:

```text
Index Scan using idx_users_email on users
  (cost=0.42..8.44 rows=1 width=96)
  Index Cond: (email = 'alice@example.com')
```

This output indicates that PostgreSQL intends to use an index named `idx_users_email` to locate the matching record.

`EXPLAIN` normally does not execute the query. It asks the optimizer to generate and display the plan.

# 🗁 Why Use EXPLAIN?

Use `EXPLAIN` to investigate:

* Whether a query uses an index.
* Whether a table is scanned sequentially.
* Which join algorithm is selected.
* Whether sorting is required.
* How many rows the optimizer expects.
* Whether the query contains expensive operations.
* Whether an index could improve access.
* How the optimizer combines multiple operations.

It helps identify potential performance problems before changing database structures or application code.

# 🗁 Basic PostgreSQL EXPLAIN Syntax

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

General syntax:

```sql
EXPLAIN [ options ]
statement;
```

PostgreSQL supports several options:

```sql
EXPLAIN (
    ANALYZE,
    BUFFERS,
    VERBOSE,
    SETTINGS,
    COSTS,
    SUMMARY,
    TIMING,
    FORMAT
)
SELECT *
FROM orders;
```

The options control the information displayed.

# 🗁 EXPLAIN Options

| Option | Description |
| --- | --- |
| `ANALYZE` | Executes the statement and reports actual measurements |
| `BUFFERS` | Reports buffer activity |
| `VERBOSE` | Displays additional plan details |
| `SETTINGS` | Reports relevant non-default planner settings |
| `COSTS` | Includes estimated costs |
| `SUMMARY` | Includes execution summary information |
| `TIMING` | Reports per-node timing when analyzing |
| `FORMAT` | Selects output format such as TEXT, JSON, XML, or YAML |

Example:

```sql
EXPLAIN (
    COSTS,
    VERBOSE,
    FORMAT TEXT
)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

JSON output is particularly useful when building automated query-plan analysis tools.

```sql
EXPLAIN (
    FORMAT JSON
)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

# 🗁 Understanding EXPLAIN Output

Consider:

```text
Index Scan using idx_orders_customer_id on orders
  (cost=0.42..8.44 rows=1 width=48)
  Index Cond: (customer_id = 1001)
```

Important components:

**Index Scan**

The selected access method.

**idx_orders_customer_id**

The index used to locate matching rows.

**orders**

The table being accessed.

**cost=0.42..8.44**

Estimated startup and total costs.

**rows=1**

Estimated number of rows produced.

**width=48**

Estimated average output row width in bytes.

**Index Cond**

The condition used to search the index.

# 🗁 Startup Cost and Total Cost

PostgreSQL displays estimated cost in this format:

```text
(cost=startup_cost..total_cost)
```

Example:

```text
(cost=0.42..120.50)
```

**Startup cost**

Estimated work required before the node can return its first row.

**Total cost**

Estimated work required to produce all rows from the node.

A query with a low startup cost may begin returning results quickly even if its total cost is relatively high.

This distinction matters for queries using `LIMIT` and other operations that consume only part of an input.

PostgreSQL cost units are internal estimates, not milliseconds.

# 🗁 Estimated Rows

The `rows` field represents the optimizer's estimated number of output rows.

Example:

```text
Seq Scan on orders
  (cost=0.00..250.00 rows=1000 width=64)
```

The optimizer estimates that the operation will return approximately 1,000 rows.

This estimate influences:

* Index selection.
* Join strategy.
* Join order.
* Sorting strategy.
* Aggregation strategy.
* Memory requirements.

Incorrect row estimates can lead to inefficient execution plans.

# 🗁 Width

The `width` field represents the estimated average size of each output row in bytes.

Example:

```text
(cost=0.42..8.44 rows=10 width=128)
```

A larger estimated row width can increase the expected cost of operations that process or transfer rows.

Selecting unnecessary columns can increase row width and memory usage.

# 🗁 Index Conditions and Filters

PostgreSQL distinguishes between conditions used to access an index and conditions applied after retrieving rows.

Consider:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001
  AND status = 'completed';
```

Possible output:

```text
Index Scan using idx_orders_customer_id on orders
  Index Cond: (customer_id = 1001)
  Filter: ((status)::text = 'completed'::text)
```

**Index Cond**

The condition used during index access.

**Filter**

A condition evaluated against rows produced by the scan.

A filter is not necessarily a problem. It may be reasonable to use an index for one selective condition and evaluate another condition afterward.

However, a large number of rows removed by a filter may indicate that a more suitable index or access strategy deserves investigation.

# 🗁 Sequential Scan with EXPLAIN

Example:

```sql
EXPLAIN
SELECT *
FROM products
WHERE category = 'electronics';
```

Possible output:

```text
Seq Scan on products
  (cost=0.00..1200.00 rows=5000 width=120)
  Filter: ((category)::text = 'electronics'::text)
```

The database plans to scan the table and evaluate the filter.

A sequential scan can be appropriate when:

* The table is small.
* Many rows match.
* Most table pages must be accessed anyway.
* Index access would cause many scattered heap reads.
* The table is cached.

Do not assume every sequential scan should be replaced by an index scan.

# 🗁 Index Scan with EXPLAIN

Create an index:

```sql
CREATE INDEX idx_products_category
ON products(category);
```

Inspect the query again:

```sql
EXPLAIN
SELECT *
FROM products
WHERE category = 'electronics';
```

Possible output:

```text
Index Scan using idx_products_category on products
  Index Cond: ((category)::text = 'electronics'::text)
```

The optimizer now has an index access path available.

It may still choose a sequential scan if its cost estimate indicates that scanning the table is cheaper.

# 🗁 Bitmap Scan with EXPLAIN

A bitmap scan can combine index results before accessing table pages.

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

Possible plan:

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

This illustrates how PostgreSQL can combine multiple indexes.

# 🗁 Inspecting JOIN Operations

Consider:

```sql
EXPLAIN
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

The database chooses a hash join.

Other possible join methods include:

* Nested Loop.
* Merge Join.

The optimizer selects a strategy based on estimated input sizes, available indexes, ordering, and resource costs.

# 🗁 Inspecting Sorting Operations

Example:

```sql
EXPLAIN
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20;
```

Possible plan:

```text
Limit
  -> Sort
       Sort Key: created_at DESC
       -> Seq Scan on orders
```

This indicates that PostgreSQL plans to scan the table, sort the qualifying rows, and return the first 20.

An index may support the ordering:

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at DESC);
```

Run `EXPLAIN` again to determine whether the optimizer chooses the new access path.

# 🗁 Inspecting Aggregation Operations

Example:

```sql
EXPLAIN
SELECT
    customer_id,
    COUNT(*)
FROM orders
GROUP BY customer_id;
```

Possible plan:

```text
HashAggregate
  Group Key: customer_id
  -> Seq Scan on orders
```

The optimizer may use:

* `HashAggregate`.
* `GroupAggregate`.
* Parallel aggregation operations.

The chosen approach depends on the estimated workload, available ordering, and memory considerations.

# 🗁 Inspecting LIMIT Operations

Example:

```sql
EXPLAIN
SELECT *
FROM products
ORDER BY created_at DESC
LIMIT 10;
```

A `Limit` node restricts the number of rows returned by its parent operation.

However, `LIMIT` does not always mean that the database examines only that number of rows.

If the plan requires a complete sort, the database may still need to process many rows before returning the first results.

An appropriate ordering index can sometimes avoid that work.

# 🗁 Inspecting CTE and Subquery Plans

Example using a Common Table Expression:

```sql
EXPLAIN
WITH active_customers AS (
    SELECT id, name
    FROM customers
    WHERE active = TRUE
)
SELECT *
FROM active_customers
WHERE id > 1000;
```

PostgreSQL can inline eligible CTEs into the surrounding query.

Explicit materialization can be requested:

```sql
WITH active_customers AS MATERIALIZED (
    SELECT id, name
    FROM customers
    WHERE active = TRUE
)
SELECT *
FROM active_customers
WHERE id > 1000;
```

Or:

```sql
WITH active_customers AS NOT MATERIALIZED (
    SELECT id, name
    FROM customers
    WHERE active = TRUE
)
SELECT *
FROM active_customers
WHERE id > 1000;
```

Materialization and inlining influence optimization opportunities and should be evaluated against the actual workload.

# 🗁 EXPLAIN ANALYZE vs EXPLAIN

These commands serve different purposes.

| Feature | EXPLAIN | EXPLAIN ANALYZE |
| --- | --- | --- |
| Generates a plan | Yes | Yes |
| Executes the statement | No | Yes |
| Shows estimated cost | Yes | Yes |
| Shows actual time | No | Yes |
| Shows actual row counts | No | Yes |
| Useful for runtime analysis | Limited | Yes |

Example:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Actual execution:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Use `EXPLAIN` for inspecting the optimizer's proposed plan.

Use `EXPLAIN ANALYZE` when actual execution measurements are required.

# 🗁 Safe Use of EXPLAIN ANALYZE

`EXPLAIN ANALYZE` executes the supplied statement.

For a read-only query:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE status = 'completed';
```

For a data-modifying statement, use a safe environment.

Example:

```sql
BEGIN;

EXPLAIN ANALYZE
DELETE FROM orders
WHERE status = 'cancelled';

ROLLBACK;
```

The transaction rollback reverses ordinary transactional changes.

However, execution may still cause non-transactional side effects, external calls through extensions or triggers, lock contention, and other operational effects.

Do not treat rollback as a substitute for a controlled test environment.

# 🗁 Using EXPLAIN BUFFERS

PostgreSQL can report buffer statistics during execution.

Example:

```sql
EXPLAIN (
    ANALYZE,
    BUFFERS
)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Possible output:

```text
Index Scan using idx_orders_customer on orders
  (actual time=0.040..1.250 rows=100 loops=1)
  Index Cond: (customer_id = 1001)
  Buffers: shared hit=15 read=8
```

Important fields:

| Field | Meaning |
| --- | --- |
| `shared hit` | Blocks found in shared buffers |
| `shared read` | Blocks loaded into shared buffers |
| `shared dirtied` | Shared blocks modified |
| `shared written` | Shared blocks written |
| `temp read` | Temporary blocks read |
| `temp written` | Temporary blocks written |

These measurements help identify memory and temporary-storage activity.

A shared buffer read does not necessarily correspond to a physical disk read because the operating system may satisfy it from its filesystem cache.

# 🗁 Using EXPLAIN SETTINGS

PostgreSQL allows inspection of relevant non-default planner settings.

Example:

```sql
EXPLAIN (
    SETTINGS,
    VERBOSE
)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

This can help investigate whether non-default planner configuration affects the selected plan.

Avoid changing planner settings merely to force a desired plan without understanding the underlying cost estimation problem.

# 🗁 EXPLAIN in MySQL

MySQL supports execution-plan inspection with `EXPLAIN`.

Example:

```sql
EXPLAIN
SELECT
    id,
    email
FROM users
WHERE email = 'alice@example.com';
```

Common output fields include:

| Field | Description |
| --- | --- |
| `id` | Query block identifier |
| `select_type` | Type of query block |
| `table` | Table being accessed |
| `type` | Access method |
| `possible_keys` | Candidate indexes |
| `key` | Selected index |
| `rows` | Estimated rows examined |
| `filtered` | Estimated percentage passing conditions |
| `Extra` | Additional execution details |

MySQL access types include:

* `system`.
* `const`.
* `eq_ref`.
* `ref`.
* `range`.
* `index`.
* `ALL`.

The meaning of these access types depends on the query and table relationships.

For actual execution information, MySQL 8.0.18 and later supports:

```sql
EXPLAIN ANALYZE
SELECT
    id,
    email
FROM users
WHERE email = 'alice@example.com';
```

# 🗁 EXPLAIN in MongoDB

MongoDB uses the `explain()` method.

Example:

```javascript
db.orders.find({
    customer_id: 1001
}).explain("queryPlanner");
```

To inspect execution statistics:

```javascript
db.orders.find({
    customer_id: 1001
}).explain("executionStats");
```

Important fields include:

* `queryPlanner`.
* `winningPlan`.
* `rejectedPlans`.
* `executionStats`.
* `nReturned`.
* `totalKeysExamined`.
* `totalDocsExamined`.
* `executionTimeMillis`.

Common stages:

| Stage | Meaning |
| --- | --- |
| `COLLSCAN` | Collection scan |
| `IXSCAN` | Index scan |
| `FETCH` | Fetch documents |
| `SORT` | Sorting operation |
| `LIMIT` | Result limit |

MongoDB's `executionStats` mode executes the winning plan to collect statistics.

# 🗁 EXPLAIN in SQLite

SQLite supports:

```sql
EXPLAIN QUERY PLAN
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Possible output:

```text
SEARCH users USING INDEX idx_users_email (email=?)
```

Or:

```text
SCAN users
```

These indicate whether SQLite searches using an index or scans the table.

SQLite's output format is intended for diagnostic use and can change between versions.

# 🗁 Practical Query Analysis Workflow

Use a repeatable workflow when investigating slow SQL.

**Identify the query**

Find the exact SQL statement executed by the application.

**Establish a baseline**

Record query duration, execution frequency, result size, and workload conditions.

**Inspect the estimated plan**

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

**Measure actual execution**

```sql
EXPLAIN (
    ANALYZE,
    BUFFERS
)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

**Identify the expensive operation**

Inspect scans, joins, sorts, aggregations, row estimates, and buffer activity.

**Make one targeted change**

For example, create a suitable index or rewrite an inefficient predicate.

**Measure again**

Compare the new plan and actual performance with the original baseline.

**Validate under realistic load**

Test representative parameter values, concurrency, and data volumes.

# 🗁 Common EXPLAIN Mistakes

**Treating cost as milliseconds**

PostgreSQL cost values are estimates, not execution durations.

**Assuming sequential scans are always bad**

They can be optimal for small tables or queries returning many rows.

**Assuming index scans are always good**

Random table access can make an index scan more expensive than a sequential scan.

**Ignoring actual row counts**

Large estimation errors can lead to poor optimizer decisions.

**Using only one test execution**

Cache state, concurrent activity, and system load can influence measurements.

**Ignoring buffer information**

Execution time alone may not reveal whether the query is storage-bound or memory-efficient.

**Assuming EXPLAIN ANALYZE is non-invasive**

It executes the statement and can have real operational effects.

**Forcing planner settings prematurely**

A forced plan may hide incorrect statistics, poor indexing, or query-design problems.

# 🗁 Practical Exercise

Create a PostgreSQL table:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id),
    status VARCHAR(30) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Investigate the following query:

```sql
SELECT
    customers.name,
    orders.total_amount,
    orders.created_at
FROM customers
INNER JOIN orders
    ON orders.customer_id = customers.id
WHERE customers.active = TRUE
  AND orders.status = 'completed'
ORDER BY orders.created_at DESC
LIMIT 20;
```

Tasks:

* Run `EXPLAIN`.
* Identify the selected scan methods.
* Identify the join algorithm.
* Identify any sorting operation.
* Run `EXPLAIN ANALYZE`.
* Compare estimated and actual rows.
* Inspect buffer statistics.
* Add indexes based on the observed plan.
* Run the query again.
* Compare the before-and-after plans.
* Explain whether the new indexes improved the workload.

# 🗁 Knowledge Check

* What is the purpose of PostgreSQL `EXPLAIN`?
* Does ordinary `EXPLAIN` execute the supplied query?
* What does `ANALYZE` change?
* What is the difference between startup cost and total cost?
* What does `rows` represent?
* What does `width` represent?
* What is the difference between `Index Cond` and `Filter`?
* When is a sequential scan appropriate?
* What information does `BUFFERS` provide?
* Why can an index scan be slower than a sequential scan?
* What is the purpose of `FORMAT JSON`?
* How does MySQL `EXPLAIN ANALYZE` differ from ordinary `EXPLAIN`?
* How can MongoDB `executionStats` help diagnose a query?
* Why should execution plans be compared before and after optimization?

# 🗁 Key Takeaways

* `EXPLAIN` reveals the execution strategy selected by the database optimizer.
* Query plans contain scan, join, sort, aggregate, and other operations.
* PostgreSQL cost values are estimates, not milliseconds.
* Estimated row counts influence optimizer decisions.
* `Index Cond` and `Filter` describe different stages of row selection.
* `EXPLAIN ANALYZE` executes the statement and reports actual measurements.
* `BUFFERS` helps investigate cache and storage activity.
* MySQL, MongoDB, and SQLite provide their own plan-inspection facilities.
* Always compare plans using representative data and workload conditions.
* Query optimization should be driven by measurements rather than assumptions.

# 🗁 Further Reading

* PostgreSQL EXPLAIN: <https://www.postgresql.org/docs/current/sql-explain.html>
* PostgreSQL Using EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* PostgreSQL Planner: <https://www.postgresql.org/docs/current/planner-optimizer.html>
* MySQL EXPLAIN: <https://dev.mysql.com/doc/refman/8.4/en/explain.html>
* MongoDB Explain: <https://www.mongodb.com/docs/manual/reference/method/cursor.explain/>
* SQLite EXPLAIN QUERY PLAN: <https://www.sqlite.org/eqp.html>
