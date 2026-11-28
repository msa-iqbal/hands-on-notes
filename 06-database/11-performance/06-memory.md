# Database Memory

Database memory is a critical performance resource used to cache data, execute queries, manage transactions, and reduce expensive disk operations.

A database engine uses memory to keep frequently accessed data available, process query operations, maintain internal structures, and coordinate concurrent workloads.

Insufficient memory can increase disk I/O, reduce query throughput, and cause performance degradation. Excessive memory allocation can also create problems by exhausting system resources or triggering operating-system swapping.

Understanding database memory helps developers and database administrators optimize database performance and resource utilization.

# 🗁 Why Databases Use Memory

Databases use memory because accessing data from RAM is significantly faster than retrieving it from persistent storage.

Common purposes include:

* Caching frequently accessed database pages.
* Processing SQL queries.
* Sorting and grouping records.
* Building hash tables for joins.
* Maintaining transaction state.
* Managing connections and sessions.
* Caching execution plans and metadata.
* Buffering writes before storage.
* Maintaining internal database structures.

A simplified database memory workflow:

```text
                Application
                     |
                     v
                SQL Query
                     |
                     v
              Query Executor
                     |
          +----------+----------+
          |                     |
          v                     v
     Memory Cache          Query Memory
          |                     |
          v                     v
     Cached Pages          Sort / Join
          |                     |
          +----------+----------+
                     |
                     v
                Disk Storage
```

The database attempts to reuse cached information whenever possible.

# 🗁 Main Types of Database Memory

Database systems use different memory areas for different purposes.

| Memory area | Purpose |
| --- | --- |
| Buffer pool | Caches database pages |
| Shared memory | Stores shared database structures |
| Query memory | Supports sorts, joins, and aggregations |
| Connection memory | Stores session-specific state |
| Plan cache | Reuses execution plans where supported |
| Transaction memory | Maintains transaction-related state |
| Write buffers | Temporarily hold data before storage |

The implementation and configuration of these areas depend on the database engine.

# 🗁 RAM and Disk Storage

RAM and disk storage have different performance characteristics.

| Characteristic | RAM | Disk / SSD |
| --- | --- | --- |
| Access latency | Very low | Higher |
| Capacity | Usually smaller | Usually larger |
| Persistence | Volatile | Persistent |
| Cost per capacity | Higher | Lower |
| Typical database role | Cache and processing | Durable storage |

Databases use memory to reduce repeated disk reads.

However, databases must still preserve durability through appropriate storage and recovery mechanisms.

# 🗁 Buffer Pool

A buffer pool is a memory area used to cache database pages.

A database page is a fixed-size unit of data storage. It may contain multiple rows or records.

When a query requests a page:

1. The database checks whether the page is already cached.
2. If the page exists in memory, it can be accessed without reading it from storage.
3. Otherwise, the database reads the page from storage.
4. The page may be retained in memory for future operations.

Example:

```text
                 Query Request
                       |
                       v
                Buffer Pool Lookup
                       |
               +-------+-------+
               |               |
               v               v
            Cache Hit       Cache Miss
               |               |
               v               v
          Read from RAM    Read from Disk
               |               |
               |               v
               |          Load Page
               |               |
               +-------+-------+
                       |
                       v
                 Return Data
```

A high buffer-cache hit rate generally indicates that frequently accessed pages are being served from memory.

However, a high hit rate alone does not prove that a database is optimally configured.

# 🗁 Database Pages

Database pages are the fundamental units used by many storage engines.

In PostgreSQL, the default database block size is commonly 8 KB.

A page may contain:

* Page header information.
* Item identifiers.
* Tuple data.
* Free space.

Example:

```text
+--------------------------------+
|         Page Header            |
+--------------------------------+
|       Item Identifier Array    |
+--------------------------------+
|                                |
|          Tuple Data            |
|                                |
|                                |
+--------------------------------+
|                                |
|          Free Space            |
|                                |
+--------------------------------+
```

The actual page layout depends on the database engine and storage structure.

Indexes also contain pages and can benefit from caching.

# 🗁 Cache Hit and Cache Miss

A cache hit occurs when requested information is already available in memory.

A cache miss occurs when the database must retrieve the information from another storage layer.

Example:

```text
First Query
    |
    v
Page Not Cached
    |
    v
Read from Storage
    |
    v
Cache Page

Second Query
    |
    v
Page Already Cached
    |
    v
Read from Memory
```

A simplified hit ratio:

\[
\text{Hit Ratio} =
\frac{\text{Cache Hits}}
{\text{Cache Hits}+\text{Cache Misses}}
\times 100
\]

A higher hit ratio can indicate effective caching.

However, workloads that scan large datasets or access mostly unique pages may naturally have lower hit ratios.

# 🗁 PostgreSQL Memory Architecture

PostgreSQL uses several memory areas to support database operations.

Important configuration parameters include:

| Parameter | Purpose |
| --- | --- |
| `shared_buffers` | Shared buffer cache |
| `work_mem` | Memory available for individual query operations |
| `maintenance_work_mem` | Memory for maintenance operations |
| `autovacuum_work_mem` | Memory available to autovacuum workers |
| `temp_buffers` | Temporary-table buffer memory |
| `max_connections` | Maximum concurrent database connections |
| `effective_cache_size` | Planner estimate of available cache |

These parameters have different allocation and accounting behaviors.

# 🗁 shared_buffers

`shared_buffers` defines the amount of memory PostgreSQL allocates for shared buffer caching.

Example:

```sql
SHOW shared_buffers;
```

Change it in `postgresql.conf`:

```conf
shared_buffers = 4GB
```

PostgreSQL generally requires a restart after changing this parameter.

The appropriate value depends on:

* Total available RAM.
* Operating-system memory requirements.
* Database workload.
* Connection count.
* Other PostgreSQL memory settings.
* Concurrent applications running on the server.

A larger buffer cache is not automatically faster.

The operating system also caches filesystem data, so PostgreSQL performance depends on both PostgreSQL shared buffers and the operating-system page cache.

# 🗁 work_mem

`work_mem` controls the approximate amount of memory available to individual query operations before they may need temporary disk files.

Operations that commonly use this memory include:

* Sort operations.
* Hash joins.
* Hash aggregation.
* Hash-based processing.

Example:

```sql
SHOW work_mem;
```

Configuration:

```conf
work_mem = 16MB
```

A query can have multiple memory-consuming operations.

Furthermore, multiple sessions can execute queries concurrently.

Therefore, memory consumption can be substantially greater than:

```text
max_connections × work_mem
```

The actual memory usage depends on the number of active operations, parallel workers, executor behavior, and other allocations.

A simplified example:

```text
Query A
  Sort Operation      16 MB
  Hash Join           16 MB

Query B
  Sort Operation      16 MB

Query C
  Hash Aggregation    16 MB
```

The total can exceed the configured value for one operation.

Increasing `work_mem` indiscriminately can cause memory exhaustion.

# 🗁 maintenance_work_mem

`maintenance_work_mem` controls memory available to certain maintenance operations.

Examples include:

* Creating indexes.
* Running `VACUUM`.
* Running certain constraint-related operations.

Configuration:

```conf
maintenance_work_mem = 512MB
```

Inspect the current setting:

```sql
SHOW maintenance_work_mem;
```

For parallel maintenance operations and multiple simultaneous sessions, consider total memory consumption rather than the value of one operation alone.

# 🗁 autovacuum_work_mem

`autovacuum_work_mem` controls memory available to each autovacuum worker for its maintenance operations.

Example:

```conf
autovacuum_work_mem = 256MB
```

If set to `-1`, PostgreSQL uses `maintenance_work_mem`.

Multiple autovacuum workers may run concurrently, so their combined memory consumption matters.

Inspect:

```sql
SHOW autovacuum_work_mem;
```

# 🗁 temp_buffers

`temp_buffers` defines the maximum number of local buffers available to each database session for temporary tables.

Example:

```conf
temp_buffers = 16MB
```

The buffers are allocated as needed by a session and are relevant to temporary-table access.

This is different from `work_mem`, which supports operations such as sorting and hashing.

# 🗁 effective_cache_size

`effective_cache_size` is a planner estimate of the memory available for caching data through PostgreSQL shared buffers and the operating-system cache.

Example:

```conf
effective_cache_size = 12GB
```

It does not allocate memory.

Instead, PostgreSQL uses the estimate when evaluating query plans and estimating the cost of accessing cached pages.

A realistic value helps the query planner make better decisions.

# 🗁 Inspect PostgreSQL Memory Settings

You can inspect important memory parameters through SQL.

```sql
SELECT
    name,
    setting,
    unit,
    source
FROM pg_settings
WHERE name IN (
    'shared_buffers',
    'work_mem',
    'maintenance_work_mem',
    'autovacuum_work_mem',
    'temp_buffers',
    'effective_cache_size',
    'max_connections'
)
ORDER BY name;
```

This provides a convenient overview of configured memory-related parameters.

To inspect a specific setting:

```sql
SHOW shared_buffers;
SHOW work_mem;
SHOW effective_cache_size;
```

# 🗁 Query Memory Consumption

PostgreSQL does not expose a complete, universally accurate per-query memory accounting view through ordinary SQL statistics.

However, execution plans and temporary-file statistics can help identify memory pressure.

Example:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    customer_id,
    SUM(total_amount)
FROM orders
GROUP BY customer_id;
```

Look for:

* Sort operations.
* Hash operations.
* Disk-based sorting.
* Hash batches.
* Temporary block reads and writes.
* Large intermediate results.

A sort may show:

```text
Sort Method: external merge
Disk: 20480kB
```

This indicates that the sort used temporary disk storage rather than remaining entirely in memory.

A hash operation may show multiple batches when it cannot process its data in one in-memory batch.

# 🗁 Temporary Files

When operations exceed their available memory, PostgreSQL may use temporary files.

These files can support operations such as:

* Sorting.
* Hash joins.
* Hash aggregation.
* Materialization.
* Other executor operations.

Temporary files are not necessarily evidence of a problem.

However, excessive temporary-file activity can increase disk I/O and query latency.

Useful configuration:

```conf
log_temp_files = 10MB
```

This logs temporary files larger than the configured threshold.

To inspect temporary block activity:

```sql
SELECT
    datname,
    temp_files,
    pg_size_pretty(temp_bytes) AS temporary_data
FROM pg_stat_database
ORDER BY temp_bytes DESC;
```

The statistics are cumulative since the relevant statistics reset.

# 🗁 MySQL InnoDB Buffer Pool

MySQL InnoDB uses a buffer pool to cache table and index pages.

Inspect the configuration:

```sql
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
```

Example configuration:

```ini
[mysqld]
innodb_buffer_pool_size = 4G
```

The buffer pool stores:

* Data pages.
* Index pages.
* Modified pages.
* Other internal page information.

Frequently accessed pages can remain in memory, reducing storage reads.

# 🗁 InnoDB Buffer Pool Monitoring

Inspect buffer pool status:

```sql
SHOW ENGINE INNODB STATUS;
```

You can also inspect buffer pool statistics:

```sql
SELECT
    POOL_ID,
    POOL_SIZE,
    FREE_BUFFERS,
    DATABASE_PAGES,
    MODIFIED_DATABASE_PAGES,
    PENDING_READS,
    PENDING_WRITES
FROM information_schema.INNODB_BUFFER_POOL_STATS;
```

Useful indicators include:

* Free buffers.
* Cached database pages.
* Dirty pages.
* Pending reads.
* Pending writes.

A high number of dirty pages is not automatically a problem. InnoDB flushes modified pages to persistent storage as part of its normal operation.

# 🗁 MongoDB WiredTiger Cache

MongoDB's WiredTiger storage engine uses an internal cache to manage frequently accessed data and index pages.

The cache helps reduce repeated storage reads.

Inspect storage-engine statistics:

```javascript
db.serverStatus().wiredTiger.cache
```

Useful information includes:

* Bytes currently in the cache.
* Maximum configured cache size.
* Pages read into cache.
* Pages written from cache.
* Pages currently dirty.
* Cache activity.

MongoDB also uses operating-system filesystem caching.

The WiredTiger cache and filesystem cache are distinct memory-management layers.

# 🗁 Database Memory and Operating-System Memory

Database memory must be considered alongside operating-system memory.

A database server also needs memory for:

* The operating-system kernel.
* Filesystem caches.
* Network buffers.
* Database background processes.
* Monitoring agents.
* Backup utilities.
* Other applications.

For Linux, inspect system memory:

```bash
free -h
```

Inspect memory consumption:

```bash
top
```

Or:

```bash
htop
```

Inspect memory statistics:

```bash
cat /proc/meminfo
```

Check swap activity:

```bash
vmstat 1
```

Memory pressure can cause swapping, which may significantly increase database latency.

# 🗁 Memory Pressure

Memory pressure occurs when applications and the operating system compete for insufficient available memory.

Possible symptoms include:

* Increased disk activity.
* Slow query execution.
* Temporary-file growth.
* Frequent page eviction.
* Increased swap usage.
* Database process termination by the operating system.
* Reduced throughput.
* Unstable application response times.

A simplified memory-pressure scenario:

```text
Available RAM
     |
     v
Database Cache
     |
     v
Query Memory
     |
     v
Other Processes
     |
     v
Memory Exhaustion
     |
     v
Operating-System Pressure
     |
     v
Swapping / Process Termination
```

Monitor the entire database host rather than examining database settings in isolation.

# 🗁 Memory Allocation and Connection Count

Each database connection can consume memory.

The amount depends on:

* Session state.
* Active query execution.
* Temporary buffers.
* Prepared statements.
* Backend process overhead.
* Parallel execution.
* Extension usage.

Increasing the maximum connection count can increase memory pressure.

For example:

```conf
max_connections = 200
```

This does not mean PostgreSQL immediately allocates the maximum possible query memory for all 200 connections.

However, many concurrent active sessions can multiply memory consumption.

Connection pooling can help control concurrency and avoid excessive database backend creation.

# 🗁 Memory and Parallel Query Execution

Parallel queries can use multiple worker processes.

Each worker may require additional resources for query execution.

Memory-consuming operations can therefore increase overall memory demand when parallel execution is enabled.

Example:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    customer_id,
    COUNT(*)
FROM orders
GROUP BY customer_id;
```

Inspect the plan for:

* `Gather`.
* `Gather Merge`.
* Parallel workers.
* Parallel scans.
* Hash operations.
* Sort operations.

When tuning parallel execution, evaluate both query performance and total memory consumption.

# 🗁 Memory Optimization Strategies

Effective database memory optimization requires understanding the workload.

Recommended practices:

* Allocate sufficient memory for frequently accessed data.
* Keep query memory settings conservative until measured.
* Avoid excessive database connections.
* Use connection pooling.
* Optimize queries that create large intermediate results.
* Reduce unnecessary sorting and hashing.
* Use appropriate indexes.
* Monitor temporary-file generation.
* Inspect database and operating-system memory.
* Avoid unnecessary large result sets.
* Monitor parallel query execution.
* Review memory usage during peak traffic.
* Test configuration changes under realistic workloads.

# 🗁 PostgreSQL Memory Monitoring Example

This query summarizes database activity and temporary-file statistics:

```sql
SELECT
    datname,
    numbackends,
    blks_hit,
    blks_read,
    ROUND(
        100.0 * blks_hit /
        NULLIF(blks_hit + blks_read, 0),
        2
    ) AS cache_hit_ratio,
    temp_files,
    pg_size_pretty(temp_bytes) AS temp_bytes
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY blks_read DESC;
```

This provides useful database-level indicators.

Interpret the results carefully:

* `blks_hit` represents shared buffer hits.
* `blks_read` represents blocks read into shared buffers.
* The calculated ratio is a shared-buffer hit ratio.
* `temp_files` counts temporary files created.
* `temp_bytes` measures temporary data written.

This ratio does not measure all operating-system filesystem cache hits, and it should not be treated as a complete measure of storage performance.

# 🗁 Practical Exercise

Create a test database and populate a table:

```sql
CREATE TABLE memory_test (
    id BIGSERIAL PRIMARY KEY,
    category INTEGER NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    description TEXT
);

INSERT INTO memory_test (
    category,
    amount,
    description
)
SELECT
    (random() * 100)::INTEGER,
    (random() * 10000)::NUMERIC(12, 2),
    repeat('database performance ', 10)
FROM generate_series(1, 1000000);
```

Perform the following tasks:

**Inspect memory settings**

```sql
SHOW shared_buffers;
SHOW work_mem;
SHOW maintenance_work_mem;
SHOW effective_cache_size;
```

**Analyze a sorting operation**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM memory_test
ORDER BY description;
```

**Analyze an aggregation**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    category,
    SUM(amount),
    COUNT(*)
FROM memory_test
GROUP BY category;
```

**Inspect temporary-file statistics**

```sql
SELECT
    datname,
    temp_files,
    temp_bytes
FROM pg_stat_database
WHERE datname = current_database();
```

Then:

* Change `work_mem` for your test session.
* Repeat the sorting operation.
* Compare execution plans.
* Observe whether temporary disk usage changes.
* Inspect shared buffer statistics.
* Compare execution times.
* Test concurrent queries.
* Observe total system memory usage.
* Document the results.

Use `SET LOCAL` inside a transaction when you want a setting to apply only to a specific transaction.

# 🗁 Knowledge Check

* Why do database engines use RAM?
* What is a database buffer pool?
* What is a database page?
* What is the difference between a cache hit and a cache miss?
* What does PostgreSQL `shared_buffers` control?
* What is the purpose of `work_mem`?
* Why can `work_mem` create memory pressure?
* What is `maintenance_work_mem`?
* What does `effective_cache_size` represent?
* What causes PostgreSQL to create temporary files?
* How does MySQL InnoDB use its buffer pool?
* What is the WiredTiger cache?
* Why should database memory be monitored alongside operating-system memory?
* How can excessive connections affect memory usage?
* What are the symptoms of memory pressure?
* How can query plans help identify memory-related performance problems?

# 🗁 Key Takeaways

* Memory reduces expensive database storage operations.
* Buffer pools cache frequently accessed database pages.
* PostgreSQL uses shared buffers, query memory, maintenance memory, and other memory areas.
* `work_mem` applies to individual query operations and can multiply across concurrent workloads.
* `effective_cache_size` is a planner estimate, not a memory allocation.
* Temporary files can indicate operations exceeding available execution memory.
* MySQL InnoDB uses a configurable buffer pool.
* MongoDB WiredTiger maintains its own storage-engine cache.
* Database memory configuration must account for operating-system requirements.
* Excessive connections and parallel execution can increase memory consumption.
* Query optimization and connection pooling can improve memory efficiency.
* Monitor memory usage under realistic peak workloads.

# 🗁 Further Reading

* PostgreSQL Resource Consumption: <https://www.postgresql.org/docs/current/runtime-config-resource.html>
* PostgreSQL Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* PostgreSQL EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* MySQL InnoDB Buffer Pool: <https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool.html>
* MongoDB WiredTiger: <https://www.mongodb.com/docs/manual/core/wiredtiger/>
