# Database Performance Tuning

Database Performance Tuning is the process of measuring, analyzing, and optimizing database behavior to improve response times, throughput, resource utilization, and reliability.

A database can become slow because of inefficient queries, missing indexes, excessive locking, memory pressure, storage limitations, poor connection management, or inappropriate configuration.

Performance tuning involves identifying the actual bottleneck and applying targeted improvements rather than randomly changing database settings.

The objective is to achieve predictable performance while maintaining data integrity, transaction correctness, and operational stability.

# 🗁 What Is Database Performance Tuning?

Database performance tuning is a systematic approach to improving how a database processes workloads.

Common objectives include:

* Reducing query execution time.
* Increasing transaction throughput.
* Reducing unnecessary disk I/O.
* Improving memory utilization.
* Minimizing lock contention.
* Optimizing index usage.
* Managing database connections.
* Improving concurrency.
* Reducing resource consumption.
* Maintaining predictable application latency.

Performance tuning should be driven by measurements and workload requirements.

# 🗁 Database Performance Metrics

Before optimizing a database, understand the metrics that describe its behavior.

| Metric | Description |
| --- | --- |
| Query latency | Time required to execute a query |
| Throughput | Number of operations completed per unit of time |
| QPS | Queries per second |
| TPS | Transactions per second |
| CPU utilization | Processor resources consumed |
| Memory utilization | RAM consumed by database workloads |
| IOPS | Storage operations per second |
| Disk throughput | Data transferred per second |
| Disk latency | Time required to complete storage operations |
| Cache hit ratio | Proportion of accesses served from a particular cache |
| Lock wait time | Time spent waiting for locks |
| Connection utilization | Active and available database connections |
| Temporary-file usage | Temporary storage consumed by database operations |

No single metric provides a complete picture of database performance.

# 🗁 Latency and Throughput

Latency measures how long an operation takes.

Throughput measures how many operations the system completes over a period.

Example:

```text
Database Workload

Request 1 → 20 ms
Request 2 → 25 ms
Request 3 → 18 ms
Request 4 → 22 ms

Average Latency = 21.25 ms
```

Throughput example:

```text
Database Transactions

Completed Transactions = 5,000
Duration                = 1 second

Throughput = 5,000 TPS
```

A system can have high throughput while individual requests experience high latency.

Likewise, low latency for a small workload does not guarantee that the database can handle high concurrency.

# 🗁 Percentile Latency

Average latency can hide slow requests.

For example, most queries may complete quickly while a small percentage take several seconds.

Percentile measurements help reveal this behavior.

| Metric | Meaning |
| --- | --- |
| p50 | Half of requests complete within this time |
| p90 | 90% complete within this time |
| p95 | 95% complete within this time |
| p99 | 99% complete within this time |
| p99.9 | 99.9% complete within this time |

Example:

```text
Query Latency

p50  = 10 ms
p90  = 35 ms
p95  = 80 ms
p99  = 450 ms
p99.9 = 1200 ms
```

The large difference between p50 and p99 indicates that some requests are significantly slower than typical requests.

Production performance monitoring should include latency distributions rather than relying only on averages.

# 🗁 Identify the Performance Bottleneck

A database bottleneck occurs when a limited resource prevents the system from processing additional work efficiently.

Common bottlenecks include:

| Bottleneck | Typical symptoms |
| --- | --- |
| CPU | High CPU utilization and slow query execution |
| Memory | Swapping, cache misses, memory pressure |
| Disk I/O | High storage latency and I/O queueing |
| Locks | Blocked transactions and lock waits |
| Connections | Connection acquisition delays |
| Network | High round-trip latency |
| Query design | Excessive scans, joins, or processing |
| Indexes | Missing or inefficient indexes |

A useful diagnostic approach is:

```text
Application Performance Problem
              |
              v
       Measure Latency
              |
              v
      Identify Slow Queries
              |
              v
      Inspect Query Plans
              |
              v
     Check Resource Usage
              |
              v
     Identify Bottleneck
              |
              v
      Apply Optimization
              |
              v
      Benchmark Again
```

Do not assume that every slow query requires an index or additional hardware.

# 🗁 Query Optimization

Query optimization is one of the most effective database performance techniques.

Start by identifying queries that consume significant execution time or resources.

Example of an inefficient query:

```sql
SELECT *
FROM orders
WHERE EXTRACT(YEAR FROM created_at) = 2026;
```

Applying a function to an indexed column can prevent a normal index on `created_at` from being used efficiently.

A range-based alternative:

```sql
SELECT
    id,
    customer_id,
    total_amount,
    created_at
FROM orders
WHERE created_at >= DATE '2026-01-01'
  AND created_at < DATE '2027-01-01';
```

This form can use an appropriate B-tree index on `created_at`.

Additional query optimization practices:

* Retrieve only required columns.
* Filter rows as early as practical.
* Avoid unnecessary joins.
* Avoid repeated subqueries when a better alternative exists.
* Use appropriate aggregation.
* Avoid unnecessary sorting.
* Use pagination carefully.
* Prefer set-based operations over unnecessary row-by-row processing.
* Avoid transferring large result sets to the application.

# 🗁 Avoid SELECT *

Selecting every column can increase:

* Data transfer.
* Memory consumption.
* Disk page access.
* Network traffic.
* Application processing.
* Query execution overhead.

Instead of:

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

Selecting fewer columns does not automatically guarantee a faster query, but it can reduce unnecessary work.

# 🗁 Index Optimization

Indexes help databases locate records without scanning every row.

Example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

Query:

```sql
SELECT
    id,
    total_amount
FROM orders
WHERE customer_id = 1001;
```

The index may allow PostgreSQL to retrieve matching rows more efficiently.

Important indexing practices:

* Index frequently filtered columns when justified.
* Consider columns used in joins.
* Evaluate sorting requirements.
* Design composite indexes around actual query patterns.
* Consider partial indexes for selective subsets.
* Consider covering indexes for appropriate workloads.
* Remove redundant or unused indexes carefully.
* Monitor index size and maintenance overhead.

# 🗁 Composite Index Optimization

Composite indexes contain multiple key columns.

Example:

```sql
CREATE INDEX idx_orders_customer_status
ON orders(customer_id, status);
```

This index can support queries such as:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001;
```

And:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001
  AND status = 'completed';
```

However, it is not generally equivalent to a standalone index on `status`.

The order of columns matters because B-tree indexes are organized according to their key ordering.

Design indexes based on observed filtering, ordering, and join patterns rather than creating every possible combination.

# 🗁 Query Execution Plan Analysis

Execution plans explain how the database intends to retrieve and process data.

PostgreSQL example:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

To execute the query and measure actual behavior:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Important plan operations include:

| Operation | Description |
| --- | --- |
| Sequential Scan | Reads table pages sequentially |
| Index Scan | Uses an index to locate rows |
| Index Only Scan | Attempts to retrieve required values from the index |
| Bitmap Index Scan | Builds a bitmap from index matches |
| Bitmap Heap Scan | Retrieves heap pages using a bitmap |
| Nested Loop | Executes an inner operation for outer rows |
| Hash Join | Uses a hash table to match rows |
| Merge Join | Matches sorted inputs |
| Sort | Sorts intermediate results |
| Aggregate | Performs aggregation |

Do not assume that sequential scans are always bad.

A sequential scan may be the most efficient choice when a large percentage of a table must be read.

# 🗁 PostgreSQL Query Statistics

PostgreSQL's `pg_stat_statements` extension provides aggregated query execution statistics.

Enable it through the appropriate server configuration:

```conf
shared_preload_libraries = 'pg_stat_statements'
```

A PostgreSQL restart is required when changing `shared_preload_libraries`.

Create the extension:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Inspect expensive queries:

```sql
SELECT
    queryid,
    calls,
    ROUND(total_exec_time::numeric, 2) AS total_time_ms,
    ROUND(mean_exec_time::numeric, 2) AS average_time_ms,
    rows,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

Other useful columns include:

* `min_exec_time`
* `max_exec_time`
* `stddev_exec_time`
* `shared_blks_hit`
* `shared_blks_read`
* `temp_blks_read`
* `temp_blks_written`

This extension helps identify expensive normalized query patterns.

Its statistics are aggregated and do not represent individual request latency distributions.

# 🗁 Connection Pool Optimization

Database connections consume resources.

Opening a new connection for every application request can introduce unnecessary overhead.

Connection pooling reuses established database connections.

Example using Node.js and PostgreSQL:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
    host: process.env.DB_HOST,
    port: 5432,
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    max: 20,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000
});

export async function getCustomer(id) {
    const result = await pool.query(
        `
        SELECT id, name, email
        FROM customers
        WHERE id = $1
        `,
        [id]
    );

    return result.rows[0];
}
```

Important considerations:

* Choose an appropriate pool size.
* Account for application instance count.
* Monitor active and idle connections.
* Avoid connection leaks.
* Set acquisition timeouts.
* Release checked-out clients reliably.
* Use external poolers where appropriate.

More connections do not always produce more throughput.

Excessive concurrency can increase contention and resource consumption.

# 🗁 Memory Optimization

Database memory supports caching and query execution.

Important PostgreSQL parameters include:

| Parameter | Purpose |
| --- | --- |
| `shared_buffers` | Shared buffer cache |
| `work_mem` | Memory for individual query operations |
| `maintenance_work_mem` | Memory for maintenance operations |
| `effective_cache_size` | Planner estimate of available cache |

Inspect settings:

```sql
SELECT
    name,
    setting,
    unit
FROM pg_settings
WHERE name IN (
    'shared_buffers',
    'work_mem',
    'maintenance_work_mem',
    'effective_cache_size'
);
```

Avoid increasing `work_mem` without evaluating concurrency.

Multiple query operations and sessions can consume memory simultaneously.

Monitor temporary files and execution plans before changing query-memory configuration.

# 🗁 Disk I/O Optimization

Storage performance influences query latency and transaction throughput.

Useful practices include:

* Use appropriate SSD or NVMe storage.
* Reduce unnecessary table scans.
* Optimize indexes.
* Monitor read and write latency.
* Monitor IOPS and throughput.
* Reduce excessive temporary-file generation.
* Monitor checkpoint activity.
* Maintain sufficient free storage.
* Avoid unnecessary data duplication and large result sets.

Linux monitoring:

```bash
iostat -xz 1
```

Check filesystem capacity:

```bash
df -h
```

Inspect storage devices:

```bash
lsblk
```

Database performance should be evaluated alongside actual storage metrics.

# 🗁 Lock Contention Optimization

Lock contention can reduce throughput even when CPU and storage resources are available.

Common improvements include:

* Keep transactions short.
* Avoid external network calls inside transactions.
* Acquire locks in a consistent order.
* Use appropriate indexes for updates and deletes.
* Avoid repeatedly updating hot rows.
* Use atomic updates when appropriate.
* Use `SKIP LOCKED` for queue consumers.
* Set appropriate lock timeouts.
* Retry deadlocks safely.

PostgreSQL blocking-session inspection:

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocker.pid AS blocker_pid,
    blocked.wait_event_type,
    blocked.wait_event,
    blocked.query AS blocked_query,
    blocker.query AS blocker_query
FROM pg_stat_activity AS blocked
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(blocked.pid)) AS blocking_pid
JOIN pg_stat_activity AS blocker
    ON blocker.pid = blocking_pid;
```

Use this information to identify the transactions responsible for waiting.

# 🗁 Table Maintenance

Database tables and indexes require maintenance as data changes.

In PostgreSQL, `VACUUM` helps reclaim reusable space and maintain visibility information.

Example:

```sql
VACUUM ANALYZE orders;
```

`ANALYZE` collects statistics used by the query planner.

Inspect table statistics:

```sql
SELECT
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```

Important maintenance activities include:

* Vacuuming tables.
* Updating planner statistics.
* Monitoring dead tuples.
* Monitoring index bloat.
* Investigating autovacuum delays.
* Managing large table growth.
* Reviewing partition maintenance.

Do not run `VACUUM FULL` indiscriminately. It requires stronger locking and rewrites the table.

# 🗁 Database Partitioning

Partitioning divides a large logical table into smaller physical partitions.

It can improve performance when queries can eliminate irrelevant partitions.

Example:

```sql
CREATE TABLE orders (
    id BIGINT NOT NULL,
    customer_id BIGINT NOT NULL,
    total_amount NUMERIC(12, 2),
    created_at DATE NOT NULL
)
PARTITION BY RANGE (created_at);
```

Create a partition:

```sql
CREATE TABLE orders_2026
PARTITION OF orders
FOR VALUES FROM ('2026-01-01')
TO ('2027-01-01');
```

A query filtering by partition key:

```sql
SELECT *
FROM orders
WHERE created_at >= DATE '2026-01-01'
  AND created_at < DATE '2027-01-01';
```

PostgreSQL may eliminate partitions that cannot contain matching rows.

Partitioning is useful for certain large datasets, retention policies, and maintenance workflows.

It does not automatically improve every query.

# 🗁 Query Caching

Caching can reduce repeated database work.

Common caching strategies include:

**Application caching**

The application stores frequently requested results.

**Redis caching**

A separate in-memory data store holds frequently accessed data.

**Materialized views**

Precomputed query results are stored in the database.

**Database buffer caching**

The database and operating system cache data pages.

Example using Redis:

```javascript
const cacheKey = `customer:${id}`;

const cached = await redis.get(cacheKey);

if (cached) {
    return JSON.parse(cached);
}

const customer = await getCustomerFromDatabase(id);

if (customer) {
    await redis.set(
        cacheKey,
        JSON.stringify(customer),
        { EX: 300 }
    );
}

return customer;
```

Caching introduces consistency and invalidation challenges.

Define expiration, update, and invalidation policies carefully.

# 🗁 Read and Write Optimization

Different workloads require different optimization strategies.

| Strategy | Read-heavy workload | Write-heavy workload |
| --- | --- | --- |
| Indexing | Useful for selective reads | Adds write overhead |
| Caching | Often highly beneficial | Requires invalidation |
| Read replicas | Distribute reads | Replication adds write-path work |
| Batching | Can reduce repeated reads | Often improves write efficiency |
| Denormalization | Can reduce joins | Increases update complexity |
| Partitioning | Can reduce scanned data | May improve write distribution in suitable designs |

Optimize according to the actual workload rather than following one universal configuration.

# 🗁 Database Benchmarking

Benchmarking measures database performance under controlled workloads.

It helps compare configurations and identify performance changes.

Important benchmarking metrics:

* Transactions per second.
* Queries per second.
* Average latency.
* p95 latency.
* p99 latency.
* CPU utilization.
* Memory utilization.
* Disk I/O.
* Lock waits.
* Error rate.

A benchmark should resemble the real application workload.

A test that runs one simple query repeatedly may not represent a production system with joins, transactions, concurrency, and mixed read/write operations.

# 🗁 PostgreSQL Benchmarking with pgbench

`pgbench` is a PostgreSQL benchmarking tool.

Initialize a test database:

```bash
pgbench -i -s 10 performance_test
```

Run a benchmark:

```bash
pgbench -c 20 -j 4 -T 60 performance_test
```

Parameters:

| Option | Meaning |
| --- | --- |
| `-i` | Initialize benchmark tables |
| `-s` | Scale factor |
| `-c` | Number of concurrent clients |
| `-j` | Number of worker threads |
| `-T` | Test duration in seconds |

Run with a custom script:

```bash
pgbench \
  -c 20 \
  -j 4 \
  -T 60 \
  -f custom.sql \
  performance_test
```

Benchmarking results depend on hardware, database settings, test data, concurrency, and workload.

Avoid comparing results collected under different test conditions.

# 🗁 Performance Monitoring

Continuous monitoring helps identify performance regressions before they become major problems.

Important monitoring areas:

**Database metrics**

* Active sessions.
* Idle connections.
* Slow queries.
* Transaction duration.
* Lock waits.
* Deadlocks.
* Cache activity.
* Temporary-file usage.
* Table and index statistics.

**System metrics**

* CPU utilization.
* RAM utilization.
* Swap activity.
* Disk latency.
* IOPS.
* Storage throughput.
* Network utilization.
* Filesystem capacity.

**Application metrics**

* Request latency.
* Database acquisition time.
* Query execution time.
* Error rates.
* Connection pool saturation.
* Request throughput.

Monitoring should correlate application behavior with database and operating-system metrics.

# 🗁 PostgreSQL Monitoring Query

Inspect active database sessions:

```sql
SELECT
    pid,
    usename,
    application_name,
    state,
    wait_event_type,
    wait_event,
    NOW() - query_start AS query_duration,
    NOW() - xact_start AS transaction_duration,
    LEFT(query, 150) AS query
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY query_start NULLS LAST;
```

Inspect database-level statistics:

```sql
SELECT
    datname,
    numbackends,
    xact_commit,
    xact_rollback,
    blks_hit,
    blks_read,
    temp_files,
    temp_bytes,
    deadlocks
FROM pg_stat_database
WHERE datname = current_database();
```

These queries provide a starting point for diagnosing database activity.

# 🗁 Performance Tuning Workflow

A reliable tuning process follows a repeatable sequence.

**Establish a baseline**

Measure existing latency, throughput, resource utilization, and error rates.

**Identify expensive operations**

Find slow queries and high-resource workloads.

**Inspect execution plans**

Understand how the database executes important queries.

**Locate the bottleneck**

Determine whether the limitation is CPU, memory, storage, locking, networking, or connection management.

**Apply one targeted change**

Make a controlled modification rather than changing many variables simultaneously.

**Benchmark again**

Compare the new measurements against the baseline.

**Validate correctness**

Ensure that the optimization preserves expected query results and transaction behavior.

**Monitor production**

Observe the change under realistic workloads.

A simplified process:

```text
       Establish Baseline
              |
              v
       Identify Problem
              |
              v
       Analyze Workload
              |
              v
      Find Root Cause
              |
              v
      Apply Optimization
              |
              v
       Run Benchmark
              |
              v
      Compare Results
              |
              v
       Validate Changes
              |
              v
       Monitor Production
```

# 🗁 Common Performance Tuning Mistakes

Avoid these common mistakes:

* Adding indexes without examining query plans.
* Increasing memory settings without calculating concurrency.
* Increasing connection counts without measuring throughput.
* Treating every sequential scan as a problem.
* Optimizing average latency while ignoring p99 latency.
* Ignoring lock waits.
* Running benchmarks with unrealistic datasets.
* Changing multiple configuration parameters simultaneously.
* Using caching without an invalidation strategy.
* Ignoring write overhead introduced by indexes.
* Running maintenance commands without considering locks.
* Assuming faster hardware will fix inefficient SQL.
* Making changes without establishing a baseline.
* Ignoring data correctness while optimizing performance.

# 🗁 Practical Exercise

Create a test database:

```sql
CREATE TABLE performance_orders (
    id BIGSERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    status VARCHAR(30) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
```

Insert test data:

```sql
INSERT INTO performance_orders (
    customer_id,
    status,
    total_amount,
    created_at
)
SELECT
    (random() * 10000)::INTEGER,
    CASE
        WHEN random() < 0.3 THEN 'pending'
        WHEN random() < 0.6 THEN 'completed'
        ELSE 'cancelled'
    END,
    (random() * 10000)::NUMERIC(12, 2),
    NOW() - (random() * INTERVAL '365 days')
FROM generate_series(1, 1000000);
```

Update statistics:

```sql
ANALYZE performance_orders;
```

**Establish a baseline**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM performance_orders
WHERE customer_id = 1001
  AND status = 'completed';
```

**Create a composite index**

```sql
CREATE INDEX idx_performance_orders_customer_status
ON performance_orders(customer_id, status);
```

Repeat the query and compare execution plans.

**Test aggregation**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    status,
    COUNT(*),
    SUM(total_amount)
FROM performance_orders
GROUP BY status;
```

**Test date filtering**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    id,
    customer_id,
    total_amount
FROM performance_orders
WHERE created_at >= NOW() - INTERVAL '30 days';
```

Complete these tasks:

* Compare sequential and index scans.
* Compare execution time before and after indexing.
* Inspect buffer hits and reads.
* Examine query plans for sorting and aggregation.
* Inspect database statistics.
* Monitor CPU and memory.
* Inspect disk I/O.
* Test concurrent query execution.
* Investigate lock contention.
* Run a `pgbench` workload.
* Record p50, p95, and p99 latency using an appropriate measurement tool.
* Document the results and explain which changes improved performance.

# 🗁 Knowledge Check

* What is database performance tuning?
* What is the difference between latency and throughput?
* Why are p95 and p99 latency important?
* What is a database bottleneck?
* How can execution plans help optimize queries?
* Why should applications avoid unnecessary `SELECT *` queries?
* How do composite indexes improve query performance?
* Why can too many indexes reduce write performance?
* What is the purpose of `pg_stat_statements`?
* How does connection pooling improve database efficiency?
* Why can excessive connections reduce performance?
* How can memory configuration affect query execution?
* What causes temporary-file generation?
* How does lock contention affect throughput?
* What is the purpose of database partitioning?
* Why does caching introduce consistency challenges?
* What is benchmarking?
* Why should performance tuning begin with a baseline?
* Why should changes be tested individually?
* How can database and application monitoring be correlated?

# 🗁 Key Takeaways

* Database performance tuning is a measurement-driven optimization process.
* Query latency, throughput, and percentile distributions provide important performance information.
* Bottlenecks can occur in CPU, memory, storage, networking, locks, and connection management.
* Query optimization and appropriate indexing can reduce unnecessary database work.
* Execution plans help explain actual query behavior.
* Connection pooling controls database connection overhead and concurrency.
* Memory and storage configuration must reflect real workloads.
* Lock contention can limit throughput even when other resources are available.
* Partitioning and caching can improve suitable workloads but introduce additional complexity.
* Benchmarking provides measurable evidence of performance improvements.
* Establishing a baseline and changing one variable at a time improves diagnostic accuracy.
* Production monitoring is essential for maintaining performance over time.

# 🗁 Further Reading

* PostgreSQL Performance Tips: <https://www.postgresql.org/docs/current/performance-tips.html>
* PostgreSQL Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* PostgreSQL EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* PostgreSQL pg_stat_statements: <https://www.postgresql.org/docs/current/pgstatstatements.html>
* PostgreSQL pgbench: <https://www.postgresql.org/docs/current/pgbench.html>
* MySQL Optimization: <https://dev.mysql.com/doc/refman/8.4/en/optimization.html>
* MongoDB Performance: <https://www.mongodb.com/docs/manual/administration/analyzing-mongodb-performance/>
