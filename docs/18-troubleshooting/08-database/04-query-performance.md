# Database Query Performance

Database query performance refers to how efficiently a database executes SQL statements and returns requested results.

Poor query performance can increase application response times, consume excessive CPU and memory, generate unnecessary disk I/O, and reduce the number of concurrent users a database can support.

A slow query may affect only one application feature or create a broader performance problem across the entire database server.

Common symptoms include:

* SQL queries take longer than expected.
* Application pages load slowly.
* API endpoints experience high response times.
* Database CPU usage remains high.
* Disk I/O increases during query execution.
* Queries perform full table scans unnecessarily.
* Database connections remain occupied for extended periods.
* Reports and analytical queries take too long.
* Database response time increases as data grows.
* Multiple applications experience database-related delays.

Common causes include:

* Missing or inefficient indexes.
* Poor SQL query design.
* Full table scans on large tables.
* Excessive joins.
* Inefficient sorting and grouping.
* Returning unnecessary columns or rows.
* Incorrect database statistics.
* Poor execution plans.
* N+1 query problems.
* Lock contention.
* Insufficient memory.
* Disk I/O bottlenecks.
* Inefficient pagination.
* Excessive concurrent queries.
* Poor connection-pool configuration.

The correct troubleshooting process is to identify the slow query, inspect its execution plan, determine the underlying bottleneck, and apply a measurable optimization.

# 🗁 Understand Query Execution

When an application sends a SQL statement, the database performs several operations before returning the result.

A typical query execution process includes:

1. Receive the SQL statement.
2. Parse and validate the statement.
3. Resolve database objects.
4. Generate possible execution plans.
5. Select an execution plan.
6. Access indexes and table data.
7. Perform joins, filtering, sorting, or aggregation.
8. Return the result to the client.

```mermaid
flowchart TD
    A["Application Sends SQL Query"] --> B["Parse and Validate"]
    B --> C["Resolve Tables and Columns"]
    C --> D["Generate Execution Plans"]
    D --> E["Select Execution Plan"]
    E --> F["Read Indexes and Table Data"]
    F --> G["Filter, Join, Sort and Aggregate"]
    G --> H["Return Query Results"]
```

Query performance depends on the SQL statement, database schema, indexes, data distribution, execution plan, available resources, and concurrent workload.

# 🗁 Identify Slow Queries

Start by identifying which queries are consuming the most execution time or resources.

Do not optimize database settings before identifying the actual source of the problem.

Collect the following information:

* SQL statement.
* Execution duration.
* Number of executions.
* Rows returned.
* Rows examined.
* CPU consumption.
* Disk reads.
* Temporary file usage.
* Lock wait duration.
* Application endpoint using the query.
* Frequency of execution.

A query that takes several seconds once may be less important than a query that takes a few milliseconds but executes thousands of times per minute.

Consider both individual execution time and total workload impact.

# 🗁 Understand Query Performance Metrics

| Metric | Meaning |
|---|---|
| Execution time | Time required to execute a query |
| Planning time | Time required to create an execution plan |
| Rows returned | Number of rows delivered to the client |
| Rows examined | Number of rows processed during execution |
| Buffer hits | Data retrieved from database memory buffers |
| Disk reads | Data read from storage |
| CPU usage | Processor time consumed by query execution |
| Temporary files | Temporary storage used during operations |
| Lock wait time | Time spent waiting for conflicting locks |
| Query frequency | Number of times a query executes |
| Cache hit ratio | Proportion of data requests served from cache |

A useful optimization process compares these metrics before and after a change.

# 🗁 Monitor Database Resource Usage

Slow queries may result from database resource limitations rather than SQL design alone.

Check Linux memory:

```bash
free -h
```

Check CPU usage:

```bash
top
```

Alternatively:

```bash
htop
```

Check disk utilization:

```bash
iostat -xz 1 5
```

Install the required utility if it is unavailable:

```bash
sudo apt install sysstat
```

Check filesystem capacity:

```bash
df -h
```

Check database processes:

```bash
ps aux | grep -E '[p]ostgres|[m]ysqld|[m]ariadbd|[m]ongod'
```

Investigate whether slow queries correlate with:

* High CPU utilization.
* Memory pressure.
* Swap activity.
* High storage latency.
* Excessive disk reads.
* Database process restarts.
* Increased concurrent connections.

A database server under resource pressure may execute even well-designed queries slowly.

# 🗁 Troubleshoot PostgreSQL Slow Queries

PostgreSQL provides several tools for identifying slow queries and analyzing execution plans.

# 🗁 Identify Active Queries

Connect to PostgreSQL:

```bash
psql -U postgres -d appdb
```

Inspect currently running queries:

```sql
SELECT
    pid,
    usename,
    datname,
    state,
    wait_event_type,
    wait_event,
    now() - query_start AS duration,
    query
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY duration DESC;
```

This query identifies active statements and their execution duration.

Important columns:

* `pid`: Backend process identifier.
* `usename`: Database user.
* `datname`: Database name.
* `state`: Current connection state.
* `wait_event_type`: Category of the current wait.
* `wait_event`: Specific wait event.
* `duration`: Time since the query started.
* `query`: SQL statement being executed.

A long-running query is not necessarily inefficient. It may be performing a legitimate large operation or waiting for another transaction.

Inspect the wait events before deciding how to respond.

# 🗁 Use `pg_stat_statements`

The `pg_stat_statements` extension tracks planning and execution statistics for SQL statements.

Check whether the extension is available:

```sql
SELECT *
FROM pg_available_extensions
WHERE name = 'pg_stat_statements';
```

The extension may require configuration in `shared_preload_libraries`.

Example configuration:

```conf
shared_preload_libraries = 'pg_stat_statements'
```

If other libraries are already configured, preserve them when updating this setting.

Restart PostgreSQL when required for the preload configuration to take effect.

Create the extension in the target database:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Inspect queries with the highest total execution time:

```sql
SELECT
    queryid,
    calls,
    total_exec_time,
    mean_exec_time,
    max_exec_time,
    rows,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

Inspect queries with the highest average execution time:

```sql
SELECT
    queryid,
    calls,
    mean_exec_time,
    max_exec_time,
    total_exec_time,
    query
FROM pg_stat_statements
WHERE calls > 0
ORDER BY mean_exec_time DESC
LIMIT 20;
```

Interpretation:

* High `total_exec_time` indicates significant cumulative execution cost.
* High `mean_exec_time` indicates slow average execution.
* High `calls` indicates frequent execution.
* High `max_exec_time` may indicate occasional performance spikes.

Consider both total execution time and average execution time when prioritizing optimization.

# 🗁 Analyze PostgreSQL Execution Plans

Use `EXPLAIN` to inspect how PostgreSQL intends to execute a query.

Example:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

`EXPLAIN` displays the planned execution strategy without executing the statement.

Use `EXPLAIN ANALYZE` to execute the query and collect actual execution statistics:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Important plan information includes:

| Field | Meaning |
|---|---|
| `Seq Scan` | Sequential table scan |
| `Index Scan` | Index-based row lookup |
| `Index Only Scan` | Index-only retrieval when visibility conditions allow |
| `Bitmap Index Scan` | Index scan used to build a bitmap |
| `Nested Loop` | Nested-loop join |
| `Hash Join` | Hash-based join |
| `Merge Join` | Merge-based join |
| `Sort` | Sorting operation |
| `Buffers` | Buffer access statistics |
| `actual time` | Measured execution timing |
| `rows` | Estimated or actual row count |

A sequential scan is not automatically a problem. It can be the most efficient option when a query retrieves a large proportion of a table.

Look for:

* Large differences between estimated and actual row counts.
* Unexpected sequential scans on selective queries.
* Expensive sorting operations.
* Repeated nested-loop operations over large datasets.
* Excessive disk reads.
* Temporary data written to disk.
* Inefficient join order.

Important: `EXPLAIN ANALYZE` actually executes the statement.

For statements that modify data, execution can change the database. Use a controlled test environment or an appropriate transaction strategy.

For example:

```sql
BEGIN;

EXPLAIN ANALYZE
UPDATE orders
SET status = 'processed'
WHERE customer_id = 1001;

ROLLBACK;
```

A rollback does not eliminate every possible side effect, such as external effects from functions or sequence advancement. Do not treat it as a universal safety mechanism.

# 🗁 Fix Missing PostgreSQL Indexes

Indexes allow PostgreSQL to locate matching rows without scanning an entire table.

Consider:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001;
```

If the table contains millions of rows and frequently filters by `customer_id`, an appropriate index may improve performance.

Create an index:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

For a production table, consider concurrent index creation:

```sql
CREATE INDEX CONCURRENTLY idx_orders_customer_id
ON orders(customer_id);
```

`CREATE INDEX CONCURRENTLY` reduces the impact of index creation on normal writes, but has additional operational considerations and cannot run inside a transaction block.

Inspect existing indexes:

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'orders';
```

Inspect index usage statistics:

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY idx_scan DESC;
```

Before adding an index:

* Confirm that the query benefits from it.
* Check existing indexes.
* Consider write overhead.
* Evaluate storage requirements.
* Test with representative data.
* Measure execution-plan changes.

Indexes improve some read operations but increase storage consumption and the cost of writes and maintenance.

# 🗁 Optimize PostgreSQL Table Statistics

PostgreSQL uses table statistics to estimate row counts and choose execution plans.

Outdated or insufficient statistics can produce inefficient plans.

Update statistics:

```sql
ANALYZE orders;
```

Analyze the entire database:

```sql
ANALYZE;
```

Update statistics and reclaim reusable storage where appropriate:

```sql
VACUUM ANALYZE orders;
```

Inspect the last maintenance operations:

```sql
SELECT
    schemaname,
    relname,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY relname;
```

PostgreSQL normally uses autovacuum and auto-analyze to maintain tables automatically.

Investigate autovacuum configuration and table activity when statistics remain outdated.

Do not disable autovacuum as a general performance optimization.

# 🗁 Fix PostgreSQL Inefficient Joins

Consider a query joining customers and orders:

```sql
SELECT
    c.id,
    c.name,
    o.id AS order_id,
    o.total
FROM customers c
JOIN orders o
    ON o.customer_id = c.id
WHERE c.id = 1001;
```

Ensure that the join columns have appropriate indexes when they are useful for the query plan.

Example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

If `customers.id` is a primary key, PostgreSQL already maintains a unique index for it.

Avoid unnecessary joins and retrieve only the required columns.

Analyze the execution plan:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    c.id,
    c.name,
    o.id,
    o.total
FROM customers c
JOIN orders o
    ON o.customer_id = c.id
WHERE c.id = 1001;
```

Check whether the planner chooses an appropriate join method and whether row estimates match actual results.

# 🗁 Optimize PostgreSQL Sorting and Pagination

Large sorting operations can consume substantial memory and temporary storage.

Inefficient example:

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 20 OFFSET 100000;
```

The database may need to process and skip a large number of rows.

For repeated access patterns, create an appropriate index:

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at DESC);
```

For large datasets, keyset pagination is often more efficient.

Example:

```sql
SELECT
    id,
    created_at,
    total
FROM orders
WHERE created_at < '2026-12-01 10:00:00'
ORDER BY created_at DESC
LIMIT 20;
```

For stable pagination, use a unique tie-breaker:

```sql
SELECT
    id,
    created_at,
    total
FROM orders
WHERE (created_at, id) < ('2026-12-01 10:00:00', 5000)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Create a matching index:

```sql
CREATE INDEX idx_orders_created_at_id
ON orders(created_at DESC, id DESC);
```

Keyset pagination is especially useful for sequential navigation through large datasets.

# 🗁 Troubleshoot MySQL Slow Queries

MySQL provides the slow query log, Performance Schema, and execution-plan tools for performance analysis.

# 🗁 Enable the MySQL Slow Query Log

Inspect the current configuration:

```sql
SHOW VARIABLES LIKE 'slow_query_log';
SHOW VARIABLES LIKE 'long_query_time';
SHOW VARIABLES LIKE 'slow_query_log_file';
```

Enable the slow query log dynamically:

```sql
SET GLOBAL slow_query_log = 'ON';
```

Set a query-duration threshold:

```sql
SET GLOBAL long_query_time = 1;
```

This example logs queries exceeding approximately one second, subject to the configured logging behavior.

For persistent configuration, update the appropriate MySQL configuration file:

```ini
[mysqld]
slow_query_log = ON
long_query_time = 1
```

Restart or reload according to the configuration setting and installed version.

Inspect the slow query log:

```bash
sudo tail -f /var/log/mysql/mysql-slow.log
```

The actual log location depends on the MySQL configuration.

# 🗁 Analyze MySQL Slow Query Statistics

MySQL can summarize slow query logs using `mysqldumpslow`.

Example:

```bash
sudo mysqldumpslow -s t -t 10 \
  /var/log/mysql/mysql-slow.log
```

Common sorting options:

| Option | Meaning |
|---|---|
| `-s t` | Sort by query time |
| `-s c` | Sort by query count |
| `-s r` | Sort by rows examined |
| `-t 10` | Display the top 10 entries |

This helps identify frequently executed or expensive queries.

# 🗁 Analyze MySQL Execution Plans

Use `EXPLAIN`:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

MySQL 8.0.18 and later also support `EXPLAIN ANALYZE`:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Inspect important fields:

| Field | Meaning |
|---|---|
| `type` | Access method |
| `possible_keys` | Indexes that may be used |
| `key` | Selected index |
| `rows` | Estimated rows examined |
| `filtered` | Estimated percentage of rows retained |
| `Extra` | Additional execution information |

Common access types include:

* `system`
* `const`
* `eq_ref`
* `ref`
* `range`
* `index`
* `ALL`

`ALL` generally indicates a full table scan.

However, a full scan may be appropriate for small tables or queries that retrieve a large percentage of rows.

# 🗁 Add MySQL Indexes

Consider:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Create an index:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

For queries filtering and sorting by multiple columns, consider a composite index.

Example:

```sql
SELECT
    id,
    total,
    created_at
FROM orders
WHERE customer_id = 1001
ORDER BY created_at DESC;
```

Create:

```sql
CREATE INDEX idx_orders_customer_created
ON orders(customer_id, created_at);
```

Column order matters in composite indexes.

An index beginning with `customer_id` can support queries filtering by that column and queries filtering by both indexed columns in the appropriate order.

It may not efficiently support queries filtering only by `created_at`.

Inspect existing indexes:

```sql
SHOW INDEX FROM orders;
```

Check whether the index is actually selected by the execution plan before keeping it.

# 🗁 Optimize MySQL Query Design

Avoid retrieving unnecessary columns:

```sql
SELECT *
FROM customers;
```

Prefer:

```sql
SELECT
    id,
    name,
    email
FROM customers;
```

Use selective conditions:

```sql
SELECT
    id,
    total
FROM orders
WHERE customer_id = 1001
  AND status = 'completed';
```

Avoid applying functions to indexed columns when the condition can be expressed as a range.

Less efficient:

```sql
SELECT *
FROM orders
WHERE YEAR(created_at) = 2026;
```

Prefer:

```sql
SELECT *
FROM orders
WHERE created_at >= '2026-01-01'
  AND created_at < '2027-01-01';
```

The second form can use an appropriate index on `created_at`.

# 🗁 Troubleshoot MySQL Temporary Tables and Sorting

Queries involving `GROUP BY`, `ORDER BY`, `DISTINCT`, and large joins may require temporary tables or sorting operations.

Inspect the execution plan:

```sql
EXPLAIN
SELECT
    customer_id,
    SUM(total)
FROM orders
GROUP BY customer_id;
```

Look for execution-plan indicators such as:

* `Using temporary`
* `Using filesort`

These indicators do not automatically mean the query is inefficient, but they help identify operations worth investigating.

Consider:

* Appropriate indexes.
* Reducing unnecessary sorting.
* Filtering data before aggregation.
* Avoiding unnecessary columns.
* Reducing intermediate result sizes.
* Reviewing the query's grouping and join structure.

# 🗁 Troubleshoot MongoDB Slow Queries

MongoDB provides the database profiler, query execution statistics, and explain plans.

Inspect query execution:

```javascript
db.orders.find({
    customerId: 1001
}).explain("executionStats")
```

Important execution statistics include:

| Field | Meaning |
|---|---|
| `executionTimeMillis` | Execution duration |
| `totalKeysExamined` | Index entries examined |
| `totalDocsExamined` | Documents examined |
| `nReturned` | Documents returned |
| `winningPlan` | Selected execution plan |

A query examining many documents to return only a few results may benefit from a suitable index.

Create an index:

```javascript
db.orders.createIndex({
    customerId: 1
})
```

For a query that filters by customer and sorts by date:

```javascript
db.orders.createIndex({
    customerId: 1,
    createdAt: -1
})
```

Inspect existing indexes:

```javascript
db.orders.getIndexes()
```

Avoid creating indexes for every query without measuring their impact.

Indexes consume storage and increase write overhead.

# 🗁 Enable MongoDB Database Profiling

MongoDB supports database profiling to record query operations that meet configured thresholds.

Inspect the current profiling level:

```javascript
db.getProfilingStatus()
```

Enable profiling for slow operations:

```javascript
db.setProfilingLevel(1, {
    slowms: 100
})
```

This example records operations exceeding the configured threshold.

Inspect profiler records:

```javascript
db.system.profile.find()
    .sort({ ts: -1 })
    .limit(10)
```

Disable profiling when it is no longer required:

```javascript
db.setProfilingLevel(0)
```

Profiling can add overhead and generate sensitive operational data. Use appropriate thresholds, retention, and access controls.

# 🗁 Fix N+1 Query Problems

The N+1 query problem occurs when an application executes one query to retrieve a collection and then performs another query for every individual record.

Example application logic:

```javascript
const users = await db.query(
    "SELECT id, name FROM users"
);

for (const user of users) {
    user.orders = await db.query(
        "SELECT * FROM orders WHERE user_id = ?",
        [user.id]
    );
}
```

If the first query returns 100 users, the application may execute:

* One query to retrieve users.
* One hundred queries to retrieve orders.

Total: 101 queries.

A more efficient approach retrieves the related data in one operation:

```sql
SELECT
    u.id,
    u.name,
    o.id AS order_id,
    o.total
FROM users u
LEFT JOIN orders o
    ON o.user_id = u.id;
```

For ORM-based applications, investigate:

* Eager loading.
* Batch loading.
* Relationship preloading.
* DataLoader patterns.
* Query batching.

The best solution depends on the application's data model and result requirements.

# 🗁 Optimize SQL Query Filtering

A database can perform unnecessary work when queries retrieve more rows than the application needs.

Avoid loading entire tables:

```sql
SELECT *
FROM orders;
```

Use appropriate filtering:

```sql
SELECT
    id,
    customer_id,
    total
FROM orders
WHERE status = 'pending'
LIMIT 100;
```

Ensure that frequently used filtering conditions are supported by suitable indexes when beneficial.

Avoid using `LIMIT` as a substitute for proper filtering or pagination.

# 🗁 Optimize Database Joins

Poorly designed joins can create large intermediate result sets.

Consider:

```sql
SELECT *
FROM orders o
JOIN customers c
    ON c.id = o.customer_id
JOIN order_items oi
    ON oi.order_id = o.id;
```

Investigate:

* Join conditions.
* Duplicate rows.
* Join cardinality.
* Index availability.
* Unnecessary tables.
* Unnecessary selected columns.
* Filters applied too late.

Use execution plans to understand how the database processes joins.

Avoid assuming that replacing every join with a subquery or vice versa automatically improves performance.

The optimizer may transform different SQL expressions into equivalent execution strategies.

# 🗁 Understand Index Types and Selection

Different query patterns may require different index structures.

| Index type | Common purpose |
|---|---|
| B-tree | Equality, range, and ordering operations |
| Hash | Equality lookups in supported databases |
| Composite | Queries involving multiple columns |
| Unique | Enforce uniqueness and support lookups |
| Partial | Index only rows matching a condition |
| Full-text | Search textual content |
| GIN | PostgreSQL arrays, JSONB, and full-text search |
| GiST | Geometric, range, and specialized search |
| BRIN | Efficiently summarize large physically ordered tables |

PostgreSQL partial index example:

```sql
CREATE INDEX idx_orders_pending
ON orders(created_at)
WHERE status = 'pending';
```

This index contains only rows matching the predicate.

PostgreSQL JSONB index example:

```sql
CREATE INDEX idx_products_attributes
ON products
USING GIN(attributes);
```

Select index types based on actual query operators and data distribution.

# 🗁 Fix Inefficient Pagination

Large offsets can cause unnecessary row processing.

Example:

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 20 OFFSET 100000;
```

The database may need to locate and skip many rows before returning the requested page.

For sequential navigation, use keyset pagination:

```sql
SELECT
    id,
    name,
    price
FROM products
WHERE id > 100000
ORDER BY id
LIMIT 20;
```

This approach works well when `id` is indexed and provides a stable ordering key.

For complex sorting, use a unique tie-breaker in the pagination condition.

# 🗁 Check Database Locks and Wait Events

A query may appear slow because it is waiting for another transaction rather than performing expensive computation.

In PostgreSQL:

```sql
SELECT
    pid,
    state,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE wait_event_type IS NOT NULL;
```

Inspect blocked sessions:

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocked.query AS blocked_query,
    blocking.pid AS blocking_pid,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking
    ON blocking.pid = ANY(
        pg_blocking_pids(blocked.pid)
    );
```

In MySQL, inspect InnoDB transaction information:

```sql
SELECT *
FROM information_schema.innodb_trx;
```

Inspect lock waits where supported:

```sql
SELECT *
FROM performance_schema.data_lock_waits;
```

If queries are blocked by other transactions, investigate the blocking transaction and transaction duration.

Do not treat lock waits as ordinary query execution inefficiency.

# 🗁 Check Database Connection and Concurrency Pressure

Excessive concurrent queries can reduce performance even when individual queries are reasonably optimized.

In PostgreSQL:

```sql
SELECT
    state,
    COUNT(*)
FROM pg_stat_activity
GROUP BY state;
```

Inspect maximum connections:

```sql
SHOW max_connections;
```

In MySQL:

```sql
SHOW STATUS LIKE 'Threads_connected';
```

```sql
SHOW VARIABLES LIKE 'max_connections';
```

Investigate:

* Excessive application concurrency.
* Unbounded database connections.
* Long-running idle transactions.
* Connection-pool configuration.
* Background jobs running simultaneously.
* Expensive reports competing with transactional workloads.

Increasing database connection limits does not automatically improve query performance. Too many concurrent queries may increase contention and resource consumption.

# 🗁 Optimize Database Memory and Cache Usage

Database memory settings influence how efficiently queries can access data and perform intermediate operations.

For PostgreSQL, inspect:

```sql
SHOW shared_buffers;
SHOW work_mem;
SHOW effective_cache_size;
SHOW maintenance_work_mem;
```

For MySQL, inspect:

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SHOW VARIABLES LIKE 'tmp_table_size';
SHOW VARIABLES LIKE 'max_heap_table_size';
```

Important concepts:

* Buffer cache stores frequently accessed data in memory.
* Sort memory supports sorting operations.
* Hash memory supports hash-based operations.
* Buffer pool caches InnoDB data and index pages.
* Temporary-table limits influence intermediate query processing.

Memory configuration must account for concurrent operations and total system RAM.

For example, PostgreSQL `work_mem` may be allocated multiple times per query and across concurrent sessions. Setting it excessively high can cause memory exhaustion.

Do not copy memory settings from another server without measuring the workload and available resources.

# 🗁 Understand Database Vacuum and Table Maintenance

Database tables require maintenance to manage obsolete row versions, update statistics, and preserve efficient storage usage.

PostgreSQL uses `VACUUM` to reclaim reusable space and maintain visibility information.

Run:

```sql
VACUUM ANALYZE orders;
```

Inspect table maintenance statistics:

```sql
SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    last_autovacuum,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

High dead-tuple counts may indicate that vacuum activity is insufficient for the workload.

For MySQL InnoDB, investigate table statistics and storage behavior:

```sql
ANALYZE TABLE orders;
```

For tables requiring physical reorganization, evaluate maintenance options carefully because some operations can be expensive or disruptive.

Do not run table-rebuilding operations on large production tables without understanding locking, storage, and replication implications.

# 🗁 Use Query Caching Carefully

Caching can reduce repeated database work, but it should not hide inefficient queries or incorrect data access patterns.

Possible caching layers include:

* Application-level caching.
* Redis.
* Memcached.
* Database buffer caches.
* Materialized views.
* Precomputed aggregates.

Example Redis caching pattern:

```javascript
const cacheKey = "customer:1001";

const cached = await redis.get(cacheKey);

if (cached) {
    return JSON.parse(cached);
}

const customer = await database.query(
    "SELECT id, name FROM customers WHERE id = ?",
    [1001]
);

await redis.set(
    cacheKey,
    JSON.stringify(customer),
    "EX",
    300
);

return customer;
```

Caching considerations:

* Cache invalidation.
* Expiration policy.
* Data freshness.
* Cache consistency.
* Memory limits.
* Cache stampede prevention.
* Sensitive data exposure.

Use caching for frequently accessed data where the performance benefit justifies the additional complexity.

# 🗁 Investigate Materialized Views and Precomputed Aggregates

Complex reports may repeatedly calculate expensive joins and aggregations.

A materialized view can store the result of a query for later retrieval.

PostgreSQL example:

```sql
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT
    DATE_TRUNC('month', created_at) AS sales_month,
    SUM(total) AS total_sales
FROM orders
GROUP BY DATE_TRUNC('month', created_at);
```

Query the materialized view:

```sql
SELECT *
FROM monthly_sales
ORDER BY sales_month DESC;
```

Refresh it:

```sql
REFRESH MATERIALIZED VIEW monthly_sales;
```

For concurrent refresh:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales;
```

A concurrent refresh requires a suitable unique index on the materialized view and has additional restrictions.

Materialized views trade freshness and storage for faster read operations.

Choose an appropriate refresh schedule based on reporting requirements.

# 🗁 Troubleshoot Slow Queries in Production

Production optimization requires careful measurement and controlled changes.

Recommended workflow:

1. Identify the slow application endpoint or database operation.
2. Capture the SQL statement and execution statistics.
3. Determine query frequency and cumulative impact.
4. Inspect the execution plan.
5. Identify the primary bottleneck.
6. Reproduce the workload in a representative environment.
7. Test the proposed optimization.
8. Compare execution plans and measured results.
9. Deploy the change using an appropriate release process.
10. Monitor performance after deployment.

For production databases:

* Avoid running expensive diagnostic queries without evaluating their impact.
* Be careful with `EXPLAIN ANALYZE` on write operations.
* Avoid creating indexes during peak traffic without planning.
* Monitor replication lag after heavy maintenance.
* Avoid terminating queries without understanding their effects.
* Preserve rollback options for schema changes.
* Measure the impact on both reads and writes.

# 🗁 Compare Query Performance Before and After Optimization

A successful optimization should produce measurable improvements.

Example comparison:

| Metric | Before | After |
|---|---:|---:|
| Average execution time | 850 ms | 45 ms |
| Rows examined | 250,000 | 120 |
| Disk reads | 12,000 | 40 |
| Query frequency | 1,000/min | 1,000/min |
| Total execution time per minute | 850 seconds | 45 seconds |

These values are illustrative, not expected performance targets.

Compare measurements under similar conditions:

* Same dataset size.
* Similar cache state.
* Similar concurrency.
* Same query parameters.
* Same database configuration.
* Same execution environment.

Do not rely on a single execution result.

# 🗁 Query Performance Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Application or Database Is Slow"] --> B["Identify Slow SQL Query"]
    B --> C["Measure Execution Time and Frequency"]
    C --> D["Inspect Execution Plan"]
    D --> E{"Inefficient Access Path?"}
    E -->|Yes| F["Review SQL and Indexes"]
    E -->|No| G{"High CPU or Disk I/O?"}
    G -->|Yes| H["Investigate Resource Bottlenecks"]
    G -->|No| I{"Waiting for Locks?"}
    I -->|Yes| J["Inspect Blocking Transactions"]
    I -->|No| K{"Excessive Query Frequency?"}
    K -->|Yes| L["Optimize Application Queries or Add Caching"]
    K -->|No| M["Inspect Memory, Statistics and Concurrency"]
    F --> N["Test Optimization"]
    H --> N
    J --> N
    L --> N
    M --> N
    N --> O["Compare Before and After Metrics"]
    O --> P["Monitor Production Performance"]
```

# 🗁 Prevent Database Query Performance Problems

* Design database schemas according to application requirements.
* Use appropriate primary and foreign keys.
* Create indexes for frequently executed query patterns.
* Avoid unnecessary indexes.
* Review slow query logs regularly.
* Monitor query frequency and cumulative execution time.
* Use execution plans during query optimization.
* Avoid unnecessary `SELECT *` statements.
* Retrieve only required rows and columns.
* Use efficient pagination.
* Avoid N+1 query patterns.
* Maintain database statistics.
* Monitor vacuum and table maintenance.
* Review long-running transactions.
* Monitor lock waits and connection usage.
* Use caching for suitable workloads.
* Evaluate materialized views for expensive repeated reporting queries.
* Maintain appropriate database memory settings.
* Monitor CPU, memory, disk latency, and storage capacity.
* Test query changes using representative datasets.
* Monitor query performance after deployment.

# 🗁 Verification Checklist

After optimizing database query performance, verify:

* [ ] Slow queries have been identified.
* [ ] Query execution frequency has been measured.
* [ ] Execution plans have been reviewed.
* [ ] Estimated and actual row counts are reasonable.
* [ ] Appropriate indexes exist.
* [ ] Unnecessary indexes have been evaluated.
* [ ] Query filtering and joins are efficient.
* [ ] Sorting and pagination are optimized.
* [ ] N+1 query problems have been addressed.
* [ ] Database statistics are current.
* [ ] Lock waits have been investigated.
* [ ] CPU, memory, and disk I/O have been reviewed.
* [ ] Connection and concurrency pressure have been evaluated.
* [ ] Before-and-after measurements have been recorded.
* [ ] Application response times have improved.
* [ ] Read and write workloads remain healthy.
* [ ] Database monitoring shows no new bottlenecks.

# 🗁 Summary

Database query performance problems can originate from inefficient SQL statements, missing indexes, poor execution plans, outdated statistics, resource limitations, lock contention, or excessive application queries.

The most effective troubleshooting process is to:

1. Identify slow queries.
2. Measure execution time and query frequency.
3. Inspect execution plans.
4. Review indexes and filtering conditions.
5. Investigate joins, sorting, and pagination.
6. Check database resources and lock waits.
7. Optimize SQL and application query patterns.
8. Maintain database statistics and storage.
9. Test changes using representative workloads.
10. Monitor performance after deployment.

Effective database optimization is measurement-driven. Always identify the actual bottleneck before changing indexes, memory settings, database configuration, or application behavior.
