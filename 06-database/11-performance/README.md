# Performance

Practical, structured notes for understanding, diagnosing, measuring, and optimizing **database performance**.

# 🗁 Contents

|#|Topic|What You'll Learn|
|---|---|---|
|01|Query Performance|Query execution, slow queries, bottlenecks, filtering, joins, and query optimization|
|02|Query Plans|Query execution plans, operators, cost estimation, scan methods, joins, and plan analysis|
|03|EXPLAIN|`EXPLAIN`, execution plans, query costs, estimated rows, and plan interpretation|
|04|Connection Pooling|Database connections, connection pools, pool sizing, timeouts, reuse, and connection management|
|05|Lock Contention|Lock contention, blocked queries, waiting transactions, concurrency bottlenecks, and diagnosis|
|06|Memory|Database memory, buffers, caches, working memory, memory pressure, and configuration|
|07|Disk I/O|Disk I/O, storage performance, read/write operations, I/O bottlenecks, and monitoring|
|08|Performance Tuning|Performance profiling, bottleneck identification, configuration tuning, benchmarking, and optimization strategies|

# 🗁 Structure

The notes progress from **query performance → query plans and `EXPLAIN` → connection pooling → lock contention → memory and disk I/O → performance tuning**.

The early topics focus on understanding how queries execute and identifying inefficient operations, while later topics cover database resource usage, concurrency bottlenecks, configuration, measurement, and systematic optimization.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 Database Performance

Database performance is the ability of a database system to process queries, transactions, and data operations efficiently while maintaining acceptable response times, throughput, reliability, and resource utilization.

Database performance directly affects application responsiveness, scalability, infrastructure costs, and user experience.

A well-performing database is not necessarily the one with the fastest individual query. It is the one that consistently meets application requirements under expected workloads.

This section introduces the major concepts involved in database performance engineering, including query optimization, execution plans, indexing, connection pooling, resource management, and performance tuning.

# 🗁 What Is Database Performance?

Database performance describes how efficiently a database handles its workload.

Important performance dimensions include:

* Query response time.
* Transaction latency.
* Query throughput.
* Concurrent connections.
* CPU utilization.
* Memory utilization.
* Disk I/O.
* Network utilization.
* Lock contention.
* Replication lag.
* Cache efficiency.

For example, an application may have thousands of users accessing a database simultaneously.

If queries are inefficient or database resources are exhausted, users may experience slow page loading, failed requests, and timeouts.

# 🗁 Why Database Performance Matters

Database performance affects multiple application characteristics.

**Application responsiveness**

Faster database queries reduce the time applications spend waiting for data.

**Scalability**

Efficient queries allow infrastructure to support more concurrent users and requests.

**Infrastructure costs**

Optimized workloads can reduce unnecessary CPU, memory, storage, and cloud resource consumption.

**System reliability**

Excessive resource consumption can cause connection exhaustion, timeouts, and cascading failures.

**User experience**

Slow queries can make otherwise well-designed applications feel unresponsive.

# 🗁 Key Database Performance Metrics

The following metrics help evaluate database performance.

| Metric | Meaning |
| --- | --- |
| Latency | Time required to complete an operation |
| Throughput | Number of operations completed per unit of time |
| QPS | Queries per second |
| TPS | Transactions per second |
| CPU utilization | Processor usage |
| Memory utilization | Memory consumption |
| Disk IOPS | Storage operations per second |
| Disk throughput | Data transferred per second |
| Cache hit ratio | Proportion of requests served from cache |
| Lock wait time | Time spent waiting for locks |
| Connection count | Number of active database connections |
| Replication lag | Delay between primary and replica state |

No single metric describes the complete performance of a database.

Metrics should be interpreted together and in the context of application requirements.

# 🗁 Latency

Latency is the time required to complete an operation.

For database queries, latency usually refers to the time between submitting a query and receiving its result.

Example:

```text
Query A:
    Execution time = 10 ms

Query B:
    Execution time = 250 ms

Query C:
    Execution time = 2 seconds
```

Lower latency is generally desirable.

However, latency should be measured using representative workloads rather than isolated queries.

**Latency percentiles**

Average latency can hide slow requests.

Consider these measurements:

| Percentile | Query latency |
| --- | ---: |
| p50 | 15 ms |
| p90 | 40 ms |
| p95 | 80 ms |
| p99 | 300 ms |
| p99.9 | 1,200 ms |

Interpretation:

* p50 represents the median.
* p90 means 90% of measured requests completed within that time.
* p95 means 95% completed within that time.
* p99 means 99% completed within that time.
* p99.9 represents the slower tail of the distribution.

Tail latency is particularly important for applications that execute many database operations per request.

# 🗁 Throughput

Throughput measures how many operations a database completes within a specific period.

For example:

```text
Database workload:

Queries per second:       5,000
Transactions per second:  1,200
```

Higher throughput can indicate better capacity, but it must be evaluated alongside latency and correctness.

A database completing more queries per second while producing extremely high response times may not provide a better user experience.

# 🗁 Query Performance

Query performance describes how efficiently individual SQL or database operations execute.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001;
```

This query may perform well with an appropriate index.

Without an appropriate access path, the database may scan a large portion of the table.

Common factors affecting query performance include:

* Query complexity.
* Table size.
* Index availability.
* Data distribution.
* Join strategy.
* Sorting and aggregation.
* Statistics accuracy.
* Memory availability.
* Disk performance.
* Concurrent workload.

# 🗁 Database Performance Bottlenecks

A bottleneck is a resource or operation that limits the performance of the overall system.

Common database bottlenecks include:

**CPU bottleneck**

Complex queries, inefficient expressions, excessive sorting, and high concurrency can consume substantial CPU resources.

**Memory bottleneck**

Insufficient memory can cause cache misses, temporary disk operations, and increased storage activity.

**Disk I/O bottleneck**

Slow storage can affect table scans, index access, WAL operations, and checkpoint activity.

**Network bottleneck**

High network latency or insufficient bandwidth can delay query execution and result transfer.

**Lock contention**

Concurrent transactions may wait for conflicting locks.

**Connection exhaustion**

Too many database connections can consume resources and prevent new requests from connecting.

**Poor query design**

Inefficient joins, unnecessary columns, and unselective filters can increase execution cost.

# 🗁 Query Optimization

Query optimization is the process of improving database query execution to reduce latency and resource consumption.

Important optimization techniques include:

* Selecting only required columns.
* Filtering rows efficiently.
* Using appropriate indexes.
* Avoiding unnecessary joins.
* Optimizing join conditions.
* Limiting result sets.
* Using efficient pagination.
* Avoiding repeated database calls.
* Reviewing execution plans.
* Maintaining accurate statistics.

Example of an inefficient query:

```sql
SELECT *
FROM orders;
```

A more focused query:

```sql
SELECT
    id,
    customer_id,
    total_amount,
    created_at
FROM orders
WHERE status = 'pending'
ORDER BY created_at DESC
LIMIT 20;
```

The second query reduces the amount of data requested.

An appropriate index may further improve its execution.

# 🗁 Indexing and Performance

Indexes provide additional data structures that help databases locate records efficiently.

Without an appropriate index, a query may need to inspect many rows.

Example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

Query:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001;
```

An index can allow the database to locate matching records without scanning the entire table.

However, indexes also have costs:

* Additional storage.
* Increased write overhead.
* Index maintenance.
* More complex query planning.
* Potential cache pressure.

Indexes should be designed around actual query patterns.

# 🗁 Execution Plans

An execution plan describes how the database intends to execute a query.

It may include:

* Sequential scans.
* Index scans.
* Index-only scans.
* Nested-loop joins.
* Hash joins.
* Merge joins.
* Sorting.
* Aggregation.
* Parallel execution.

PostgreSQL provides:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 1001;
```

To inspect actual execution statistics:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Execution plans help identify expensive operations and incorrect performance assumptions.

# 🗁 Connection Pooling

Opening a new database connection for every application request creates unnecessary overhead.

Connection pooling maintains reusable database connections.

```text
Application Requests
        |
        v
 Connection Pool
        |
    +---+---+
    |   |   |
    v   v   v
   DB  DB  DB
```

Benefits include:

* Reduced connection establishment overhead.
* Controlled database connection counts.
* Better resource utilization.
* More predictable application behavior.

Pool size must be configured carefully.

A large number of application instances with oversized connection pools can overwhelm the database.

# 🗁 Database Caching

Caching stores frequently accessed data in a faster storage layer.

Common caching layers include:

* Application memory.
* Distributed caches.
* Database buffer caches.
* Operating-system page caches.
* Query result caches where supported.

Example architecture:

```text
Application
     |
     v
Cache Layer
     |
     +------ Cache Hit ------> Return Data
     |
     +------ Cache Miss
                 |
                 v
             Database
                 |
                 v
             Cache Data
                 |
                 v
             Return Data
```

Redis is commonly used as an external caching layer.

Caching can reduce repeated database work, but cache invalidation and consistency must be handled carefully.

# 🗁 Transactions and Performance

Transactions provide atomic execution for related database operations.

However, long-running transactions can affect database performance.

Potential problems include:

* Lock contention.
* Increased transaction duration.
* Delayed cleanup of obsolete row versions.
* Higher resource consumption.
* Increased deadlock risk.

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

Keep transactions focused and avoid unnecessary operations while holding locks.

# 🗁 Lock Contention

Lock contention occurs when transactions compete for resources protected by conflicting locks.

Example:

```text
Transaction A:
    Locks account row
    Performs update

Transaction B:
    Requests same row
    Waits for Transaction A
```

Excessive lock contention increases transaction latency and reduces throughput.

Useful strategies include:

* Keeping transactions short.
* Updating rows in consistent order.
* Avoiding unnecessary locks.
* Creating suitable indexes for update predicates.
* Using appropriate isolation levels.
* Investigating long-running transactions.

# 🗁 Memory and Disk I/O

Memory and storage performance strongly influence database behavior.

Memory is used for:

* Database caches.
* Query execution.
* Sorting.
* Hash operations.
* Connection management.
* Background processes.

Disk I/O is used for:

* Reading table data.
* Reading indexes.
* Writing transaction logs.
* Checkpoint operations.
* Temporary files.
* Backup and recovery.

Insufficient memory can increase disk activity.

Slow storage can make otherwise efficient queries perform poorly.

# 🗁 Database Performance Monitoring

Monitoring provides visibility into database behavior over time.

Useful monitoring categories include:

**Query monitoring**

* Slow queries.
* Query execution time.
* Query frequency.
* Rows examined.
* Rows returned.

**Resource monitoring**

* CPU.
* Memory.
* Disk utilization.
* Disk latency.
* Network throughput.

**Concurrency monitoring**

* Active connections.
* Waiting connections.
* Lock waits.
* Deadlocks.
* Long-running transactions.

**Replication monitoring**

* Replication lag.
* Replica availability.
* WAL or binary log progress.
* Replication errors.

**Storage monitoring**

* Database size.
* Table growth.
* Index size.
* Temporary file usage.
* Disk capacity.

# 🗁 PostgreSQL Performance Tools

PostgreSQL provides several built-in monitoring and diagnostic facilities.

| Tool | Purpose |
| --- | --- |
| `EXPLAIN` | Display estimated execution plan |
| `EXPLAIN ANALYZE` | Execute query and show actual plan statistics |
| `pg_stat_activity` | Inspect active sessions |
| `pg_stat_statements` | Analyze aggregated query statistics |
| `pg_stat_database` | Inspect database-level statistics |
| `pg_stat_user_tables` | Inspect table activity |
| `pg_stat_user_indexes` | Inspect index activity |
| `pg_locks` | Inspect lock information |
| `pg_stat_replication` | Inspect replication state |

Enable `pg_stat_statements` where appropriate:

```conf
shared_preload_libraries = 'pg_stat_statements'
```

Then create the extension:

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

Example query:

```sql
SELECT
    queryid,
    calls,
    total_exec_time,
    mean_exec_time,
    rows,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

This identifies statements with high cumulative execution time.

# 🗁 Performance Optimization Workflow

A disciplined optimization process avoids unnecessary configuration changes.

Recommended workflow:

```text
1. Identify a performance problem
             |
             v
2. Collect baseline metrics
             |
             v
3. Identify the bottleneck
             |
             v
4. Inspect query and execution plan
             |
             v
5. Determine the root cause
             |
             v
6. Apply a targeted optimization
             |
             v
7. Measure the result
             |
             v
8. Validate correctness and stability
             |
             v
9. Monitor continuously
```

Always measure before and after making changes.

An optimization that improves one query may negatively affect another workload.

# 🗁 Performance Best Practices

* Measure actual workload behavior.
* Optimize frequently executed queries.
* Avoid unnecessary data retrieval.
* Use appropriate indexes.
* Review execution plans.
* Keep transactions short.
* Configure connection pools.
* Monitor resource utilization.
* Maintain accurate database statistics.
* Avoid uncontrolled connection growth.
* Monitor replication health.
* Test under realistic concurrency.
* Establish performance baselines.
* Track latency percentiles.
* Reassess optimization decisions as workloads evolve.

# 🗁 Common Database Performance Mistakes

**Adding indexes without analyzing queries**

Unnecessary indexes increase storage and write overhead.

**Optimizing only average latency**

Slow tail requests can still create serious application problems.

**Increasing connection pool size blindly**

More connections do not necessarily increase throughput.

**Ignoring execution plans**

Query syntax alone does not reveal the actual execution strategy.

**Using SELECT unnecessarily**

Retrieving unused columns increases data transfer and processing.

**Ignoring transaction duration**

Long transactions can create lock contention and interfere with maintenance.

**Caching without an invalidation strategy**

Stale cached data can create correctness problems.

**Changing configuration without measurements**

Unmeasured tuning can make the system less stable.

# 🗁 Practical Exercise

Analyze and optimize a database workload.

Assume the following table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Target query:

```sql
SELECT
    id,
    total_amount,
    created_at
FROM orders
WHERE customer_id = 1001
  AND status = 'completed'
ORDER BY created_at DESC
LIMIT 20;
```

Complete these tasks:

* Insert representative test data.
* Run the query without an additional index.
* Inspect the execution plan.
* Create a suitable composite index.
* Run `EXPLAIN ANALYZE` again.
* Compare execution time and buffer activity.
* Test different customer IDs and status values.
* Measure the effect of concurrent queries.
* Inspect index size and write overhead.
* Document the optimization results.

# 🗁 Knowledge Check

* What is database performance?
* What is the difference between latency and throughput?
* Why are p95 and p99 latency important?
* What is a database bottleneck?
* How does query optimization improve performance?
* What is the purpose of an index?
* What is an execution plan?
* What is connection pooling?
* How does caching reduce database workload?
* Why can long-running transactions affect performance?
* What is lock contention?
* How can memory shortages increase disk I/O?
* What is the purpose of `pg_stat_statements`?
* Why should database performance be measured before and after optimization?
* Why can adding more database connections reduce performance?

# 🗁 Key Takeaways

* Database performance includes latency, throughput, resource utilization, and concurrency.
* Query performance is influenced by query design, indexes, statistics, and available resources.
* Execution plans reveal how database queries are processed.
* Connection pooling controls database connection overhead.
* Caching reduces repeated database work.
* Long-running transactions and lock contention can reduce throughput.
* Memory, storage, and network performance influence database behavior.
* Monitoring is necessary to identify performance bottlenecks.
* Optimization should be based on measurements rather than assumptions.
* Performance tuning is an ongoing engineering process.

# 🗁 Further Reading

* PostgreSQL Performance Tips: <https://www.postgresql.org/docs/current/performance-tips.html>
* PostgreSQL Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* PostgreSQL `EXPLAIN`: <https://www.postgresql.org/docs/current/using-explain.html>
* PostgreSQL `pg_stat_statements`: <https://www.postgresql.org/docs/current/pgstatstatements.html>
* MySQL Optimization: <https://dev.mysql.com/doc/refman/8.4/en/optimization.html>
* MongoDB Performance: <https://www.mongodb.com/docs/manual/administration/performance-tuning/>
