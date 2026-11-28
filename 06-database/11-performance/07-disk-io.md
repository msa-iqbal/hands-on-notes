# Database Disk I/O

Database Disk I/O refers to the reading and writing of data between a database engine and persistent storage.

Disk I/O is one of the most important factors affecting database performance because database systems continuously retrieve, modify, and persist data.

Even when a database has sufficient CPU and memory, slow storage can become a performance bottleneck.

Understanding disk I/O helps developers and database administrators identify storage-related performance problems, optimize queries, and select appropriate storage infrastructure.

# 🗁 What Is Disk I/O?

Disk I/O describes input and output operations performed against storage devices.

* **Input:** Reading data from storage into memory.
* **Output:** Writing data from memory to persistent storage.

A database performs disk I/O when it needs to:

* Read table pages.
* Read index pages.
* Write modified pages.
* Flush transaction logs.
* Create temporary files.
* Perform checkpoints.
* Execute backups.
* Recover after a failure.

A simplified database I/O workflow:

```text
              Application
                   |
                   v
              SQL Query
                   |
                   v
             Query Executor
                   |
                   v
              Memory Cache
                   |
          +--------+--------+
          |                 |
          v                 v
       Cache Hit         Cache Miss
          |                 |
          v                 v
      Read from RAM     Read from Storage
                            |
                            v
                       Load Page
                            |
                            v
                       Return Data
```

The database attempts to satisfy requests from memory whenever possible, reducing storage access.

# 🗁 Database Storage Hierarchy

Database systems operate across multiple storage and memory layers.

| Layer | Typical characteristics | Database purpose |
| --- | --- | --- |
| CPU cache | Extremely low latency | Processor data access |
| RAM | Very low latency | Buffer pools and query execution |
| NVMe SSD | High throughput and low latency | Database files and indexes |
| SATA SSD | Lower latency than HDD | Database storage |
| HDD | Mechanical storage | Large-capacity storage and archives |
| Network storage | Depends on network and storage system | Shared or remote database storage |

The actual performance depends on hardware, workload, filesystem, database configuration, and storage architecture.

# 🗁 I/O Operations

Database storage activity can be divided into several categories.

**Sequential I/O**

Reads or writes data in contiguous or largely sequential regions.

Example:

```text
Block 1 → Block 2 → Block 3 → Block 4
```

Sequential access is generally efficient for large scans and bulk operations.

**Random I/O**

Accesses data from different storage locations.

Example:

```text
Block 15 → Block 240 → Block 8 → Block 105
```

Random access is common in index lookups and queries that retrieve scattered records.

**Read I/O**

Retrieves pages from persistent storage.

**Write I/O**

Persists modified pages or transaction-related data.

# 🗁 IOPS

IOPS means Input/Output Operations Per Second.

It measures how many storage operations a device or storage system can complete per second.

Example:

```text
Storage Device
     |
     v
  10,000 IOPS
     |
     v
10,000 I/O Operations
      Per Second
```

IOPS is important for workloads that perform many small storage operations.

Examples include:

* OLTP applications.
* High-concurrency transactional systems.
* Index-heavy workloads.
* Random database reads.
* Small transaction-log writes.

A higher IOPS capability can improve performance when the workload is limited by storage operation capacity.

However, IOPS alone does not describe total storage performance.

# 🗁 Throughput

Storage throughput measures the amount of data transferred per unit of time.

Common units include:

* MB/s.
* GB/s.

Example:

```text
Storage Throughput = 500 MB/s
```

A device capable of high throughput can transfer large amounts of data efficiently.

Throughput is particularly important for:

* Large sequential scans.
* Database backups.
* Bulk imports.
* Bulk exports.
* Large analytical queries.
* Database restoration.

# 🗁 IOPS vs Throughput

IOPS and throughput measure different aspects of storage performance.

| Metric | Measures | Typical workload |
| --- | --- | --- |
| IOPS | Number of I/O operations per second | Small random operations |
| Throughput | Amount of data transferred per second | Large sequential operations |
| Latency | Time required for an I/O operation | All storage workloads |

The relationship between IOPS, I/O size, and throughput can be approximated by:

\[
\text{Throughput} =
\text{IOPS} \times \text{I/O Size}
\]

For example:

```text
IOPS = 5,000 operations/second
I/O Size = 16 KB

Throughput = 5,000 × 16 KB
           = 80,000 KB/second
           ≈ 78.1 MiB/second
```

Actual throughput depends on device limits, queue depth, workload characteristics, and protocol overhead.

# 🗁 Disk Latency

Disk latency measures the time required to complete an I/O operation.

It is commonly expressed in:

* Microseconds (µs).
* Milliseconds (ms).

Lower latency generally improves database responsiveness, especially for transactional workloads.

Example:

| Storage | Illustrative latency |
| --- | ---: |
| NVMe SSD | Tens to hundreds of microseconds |
| SATA SSD | Hundreds of microseconds |
| HDD | Several milliseconds or more |

These are illustrative ranges, not guaranteed device specifications.

Storage latency can vary significantly with queue depth, device utilization, caching, virtualization, and request size.

# 🗁 Queue Depth

Queue depth represents the number of I/O requests waiting or being processed by a storage device or storage layer.

Example:

```text
Database Requests
       |
       v
+-------------------+
| I/O Queue         |
|                   |
| Request 1         |
| Request 2         |
| Request 3         |
| Request 4         |
+-------------------+
       |
       v
  Storage Device
```

A higher queue depth may allow modern storage devices to process more operations concurrently.

However, excessive queueing can increase latency.

The ideal queue depth depends on the storage device and workload.

# 🗁 Database Read Operations

A database reads pages from storage when the required data is not available in its memory cache.

For example:

```sql
SELECT *
FROM orders
WHERE id = 1001;
```

If the required table or index pages are already cached, the database may avoid physical storage reads.

Otherwise, it must retrieve the necessary pages.

Read performance depends on:

* Cache efficiency.
* Index design.
* Query selectivity.
* Storage latency.
* Storage throughput.
* Page size.
* Data distribution.
* Query execution strategy.

# 🗁 Sequential Scans and Random Reads

Consider a query that retrieves a large portion of a table:

```sql
SELECT *
FROM orders
WHERE created_at >= DATE '2026-01-01';
```

A sequential scan may be more efficient than repeatedly accessing individual pages through an index.

By contrast:

```sql
SELECT *
FROM orders
WHERE id = 1001;
```

A B-tree index lookup may retrieve a small number of relevant pages.

The query planner evaluates estimated costs and chooses an execution plan.

An index scan is not always faster than a sequential scan.

The optimal choice depends on how much data must be retrieved and the physical access pattern.

# 🗁 Database Write Operations

Database writes involve modifying data and eventually persisting the changes to storage.

A simplified write workflow:

```text
             SQL UPDATE
                  |
                  v
           Modify Database Page
                  |
                  v
           Mark Page as Dirty
                  |
                  v
          Write-Ahead Log (WAL)
                  |
                  v
            Commit Transaction
                  |
                  v
          Flush WAL as Required
                  |
                  v
          Persist Data Pages Later
```

This describes a common PostgreSQL-style approach.

The transaction log and data pages have different durability responsibilities.

# 🗁 Write-Ahead Logging

Write-Ahead Logging (WAL) records changes before the corresponding modified data pages are written to their final database locations.

PostgreSQL uses WAL to support:

* Transaction durability.
* Crash recovery.
* Point-in-time recovery.
* Physical replication.
* Data consistency after unexpected shutdowns.

The fundamental rule is that the required WAL records must be safely persisted before corresponding data pages are written.

Example:

```text
Transaction
     |
     v
Generate WAL Records
     |
     v
Flush Required WAL
     |
     v
Commit Acknowledged
     |
     v
Data Pages Written Later
```

This reduces the need to synchronously write every modified table page during each transaction commit.

# 🗁 Dirty Pages

A dirty page is a database page modified in memory but not yet written to its persistent data file.

Example:

```text
Buffer Pool
     |
     v
Read Page from Storage
     |
     v
Modify Page
     |
     v
Mark as Dirty
     |
     v
Write Page Later
```

Database engines manage dirty pages through background writing, checkpoints, and other storage-management mechanisms.

Dirty pages are normal in database systems.

However, excessive dirty-page accumulation can contribute to write pressure and checkpoint-related performance problems.

# 🗁 Checkpoints

A checkpoint is a database recovery mechanism that establishes a known point from which crash recovery can proceed.

In PostgreSQL, checkpoints ensure that required modified data pages have been written to the data files and that the corresponding recovery requirements are satisfied.

Checkpoints help limit the amount of WAL that must be processed during crash recovery.

Inspect PostgreSQL checkpoint statistics:

```sql
SELECT
    num_timed,
    num_requested,
    write_time,
    sync_time,
    buffers_written
FROM pg_stat_checkpointer;
```

The available statistics columns depend on the PostgreSQL version.

A checkpoint may create substantial storage activity.

Frequent requested checkpoints can indicate that WAL generation or checkpoint configuration needs investigation.

# 🗁 PostgreSQL WAL Configuration

Important PostgreSQL WAL and checkpoint settings include:

| Parameter | Purpose |
| --- | --- |
| `wal_level` | Amount of information written to WAL |
| `wal_buffers` | Memory used for WAL buffering |
| `max_wal_size` | Target maximum WAL size between automatic checkpoints |
| `min_wal_size` | Minimum WAL storage retained for reuse |
| `checkpoint_timeout` | Maximum interval between time-based checkpoints |
| `checkpoint_completion_target` | Target portion of the checkpoint interval for spreading writes |
| `synchronous_commit` | Controls commit acknowledgment and WAL flush behavior |

Inspect settings:

```sql
SELECT
    name,
    setting,
    unit
FROM pg_settings
WHERE name IN (
    'wal_level',
    'wal_buffers',
    'max_wal_size',
    'min_wal_size',
    'checkpoint_timeout',
    'checkpoint_completion_target',
    'synchronous_commit'
)
ORDER BY name;
```

These settings should be adjusted according to durability requirements, workload, and storage capacity.

Disabling durability-related protections without understanding the consequences is not a general performance optimization.

# 🗁 Temporary Disk I/O

Database operations may use temporary storage when intermediate results cannot remain entirely in memory.

Examples include:

* External sorting.
* Hash operations that spill to disk.
* Large intermediate query results.
* Temporary tables.
* Materialized intermediate data.

PostgreSQL configuration:

```conf
log_temp_files = 10MB
```

Inspect temporary-file activity:

```sql
SELECT
    datname,
    temp_files,
    pg_size_pretty(temp_bytes) AS temporary_data
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY temp_bytes DESC;
```

Large temporary-file activity may indicate:

* Insufficient query memory.
* Inefficient query plans.
* Large sorting operations.
* Large hash operations.
* Queries processing unnecessary data.

Temporary files are not automatically problematic, but they deserve investigation when they contribute to high I/O or latency.

# 🗁 PostgreSQL Buffer Statistics

PostgreSQL exposes database-level block statistics through `pg_stat_database`.

Example:

```sql
SELECT
    datname,
    blks_hit,
    blks_read,
    ROUND(
        100.0 * blks_hit /
        NULLIF(blks_hit + blks_read, 0),
        2
    ) AS shared_buffer_hit_ratio
FROM pg_stat_database
WHERE datname IS NOT NULL
ORDER BY blks_read DESC;
```

Important fields:

| Field | Meaning |
| --- | --- |
| `blks_hit` | Blocks found in shared buffers |
| `blks_read` | Blocks read into shared buffers |
| `temp_files` | Temporary files created |
| `temp_bytes` | Temporary data written |

`blks_read` does not necessarily mean physical device reads because the operating-system filesystem cache may satisfy the request.

Likewise, the shared-buffer hit ratio is not a complete measurement of storage performance.

# 🗁 PostgreSQL Query I/O Analysis

Use `EXPLAIN` with execution and buffer information:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE customer_id = 1001;
```

Important plan information:

* Shared buffer hits.
* Shared buffer reads.
* Dirtied buffers.
* Written buffers.
* Temporary block reads.
* Temporary block writes.
* Actual execution time.
* Rows processed.

Example:

```text
Buffers: shared hit=120 read=15
```

This indicates that the plan accessed 120 shared-buffer blocks that were already cached and 15 blocks that had to be loaded into shared buffers.

It does not prove that all 15 blocks required physical device reads.

# 🗁 MySQL InnoDB Disk I/O

MySQL InnoDB manages storage operations through its buffer pool, redo log, undo structures, and background flushing.

Important activities include:

* Reading table pages.
* Reading index pages.
* Writing dirty pages.
* Flushing redo logs.
* Performing checkpoints.
* Managing background I/O.

Inspect storage engine activity:

```sql
SHOW ENGINE INNODB STATUS;
```

Inspect relevant configuration:

```sql
SHOW VARIABLES
WHERE Variable_name IN (
    'innodb_buffer_pool_size',
    'innodb_io_capacity',
    'innodb_io_capacity_max',
    'innodb_flush_log_at_trx_commit',
    'innodb_flush_method'
);
```

`innodb_io_capacity` and `innodb_io_capacity_max` influence background flushing behavior.

Their appropriate values depend on actual storage capabilities and workload.

# 🗁 MongoDB Disk I/O

MongoDB WiredTiger manages storage reads and writes through its internal cache and storage engine.

Common disk-related activities include:

* Reading collection data.
* Reading index pages.
* Writing modified pages.
* Flushing checkpoints.
* Managing journal data.
* Performing recovery.

Inspect storage-engine information:

```javascript
db.serverStatus().wiredTiger
```

For operating-system-level monitoring, use tools such as:

```bash
iostat -xz 1
```

The exact MongoDB storage metrics available depend on the version and storage engine configuration.

# 🗁 Linux Disk I/O Monitoring

Linux provides several tools for monitoring storage activity.

**iostat**

```bash
iostat -xz 1
```

Useful fields include:

| Field | Description |
| --- | --- |
| `r/s` | Read operations per second |
| `w/s` | Write operations per second |
| `rMB/s` | Read throughput |
| `wMB/s` | Write throughput |
| `await` | Average I/O request time |
| `aqu-sz` | Average queue size |
| `%util` | Device utilization indicator |

Interpret these metrics together.

For example, high latency combined with increasing queue depth may indicate storage saturation.

`%util` should not be treated as a universal saturation measure, particularly for modern parallel storage devices and RAID systems.

**iotop**

```bash
sudo iotop
```

Identifies processes performing disk I/O.

**lsblk**

```bash
lsblk
```

Displays block devices and their relationships.

**df**

```bash
df -h
```

Displays filesystem capacity and free space.

**du**

```bash
du -sh /var/lib/postgresql
```

Displays the approximate storage size of a directory.

# 🗁 Disk I/O Bottlenecks

Common storage bottlenecks include:

**High storage latency**

Individual I/O requests take too long.

**Insufficient IOPS**

The device cannot complete the required number of operations per second.

**Low throughput**

Large data transfers cannot be completed quickly enough.

**High queue depth**

Requests accumulate while waiting for storage processing.

**Excessive random reads**

Queries retrieve many scattered pages.

**Excessive writes**

The workload generates more write activity than the storage system can handle efficiently.

**Temporary-file pressure**

Queries repeatedly spill intermediate data to disk.

**Checkpoint spikes**

Large or poorly distributed checkpoint writes create temporary I/O pressure.

# 🗁 Storage Optimization Strategies

Use these practices to improve database storage performance:

* Choose storage appropriate for the workload.
* Prefer low-latency SSD or NVMe storage for demanding transactional workloads.
* Use appropriate indexes to reduce unnecessary page access.
* Avoid retrieving unnecessary columns.
* Optimize large scans and aggregations.
* Keep frequently accessed data in memory where practical.
* Monitor temporary-file activity.
* Tune checkpoint behavior based on measured WAL generation.
* Avoid excessive random writes.
* Monitor storage latency and queue depth.
* Separate storage-intensive workloads when architecture permits.
* Maintain sufficient filesystem capacity.
* Monitor disk health and available I/O bandwidth.
* Test storage changes under representative workloads.

# 🗁 SSD vs HDD for Databases

| Characteristic | SSD | HDD |
| --- | --- | --- |
| Random read performance | Generally high | Generally low |
| Sequential throughput | High | Moderate to high |
| Mechanical components | None | Moving parts |
| Access latency | Low | Higher |
| IOPS | Generally high | Generally low |
| Cost per capacity | Usually higher | Usually lower |

SSD storage is generally preferable for latency-sensitive database workloads.

HDD storage can still be useful for large backups, archival data, and less latency-sensitive workloads.

# 🗁 RAID and Database Storage

RAID combines multiple physical storage devices into a logical storage arrangement.

Common RAID levels include:

| RAID level | General characteristics |
| --- | --- |
| RAID 0 | Striping; performance without redundancy |
| RAID 1 | Mirroring |
| RAID 5 | Striping with distributed parity |
| RAID 6 | Striping with dual parity |
| RAID 10 | Mirroring and striping |

RAID selection affects:

* Read performance.
* Write performance.
* Failure tolerance.
* Storage capacity.
* Rebuild performance.

RAID is not a substitute for database backups.

Database durability and recovery strategies must account for storage failure, corruption, and accidental deletion.

# 🗁 Database Storage Capacity Planning

Database storage planning should consider more than the current size of table data.

Important components include:

* Table files.
* Index files.
* Transaction logs.
* Temporary files.
* Write-ahead logs.
* Backups.
* Replication requirements.
* Database maintenance overhead.
* Expected growth.

A simplified planning formula:

\[
\text{Required Storage} =
\text{Data}
+
\text{Indexes}
+
\text{Logs}
+
\text{Temporary Space}
+
\text{Growth Reserve}
\]

Actual requirements depend on retention, backup strategy, replication architecture, and workload characteristics.

# 🗁 Practical Exercise

Use a PostgreSQL test database.

Create a table:

```sql
CREATE TABLE io_test (
    id BIGSERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    description TEXT NOT NULL
);
```

Populate it:

```sql
INSERT INTO io_test (
    customer_id,
    amount,
    description
)
SELECT
    (random() * 100000)::INTEGER,
    (random() * 10000)::NUMERIC(12, 2),
    repeat('database storage test ', 5)
FROM generate_series(1, 1000000);
```

Analyze the table:

```sql
ANALYZE io_test;
```

**Test a query without a supporting index**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM io_test
WHERE customer_id = 500;
```

Create an index:

```sql
CREATE INDEX idx_io_test_customer
ON io_test(customer_id);
```

Repeat the query:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM io_test
WHERE customer_id = 500;
```

Compare:

* Execution time.
* Scan type.
* Shared buffer hits.
* Shared buffer reads.
* Rows processed.
* Index usage.

Then perform these additional tasks:

* Inspect database-level block statistics.
* Inspect temporary-file statistics.
* Run `iostat -xz 1` on the database server.
* Observe read and write throughput.
* Observe storage latency.
* Compare sequential and indexed access patterns.
* Investigate checkpoint statistics.
* Document the observed bottlenecks.

Repeat the experiment with different data volumes and selectivities.

# 🗁 Knowledge Check

* What is database Disk I/O?
* What is the difference between sequential and random I/O?
* What does IOPS measure?
* What does storage throughput measure?
* What is disk latency?
* What is queue depth?
* How does a database buffer pool reduce storage reads?
* What is a dirty page?
* What is Write-Ahead Logging?
* Why are checkpoints important?
* What causes temporary files in PostgreSQL?
* What information does `EXPLAIN (ANALYZE, BUFFERS)` provide?
* What is the difference between `blks_hit` and `blks_read`?
* How can `iostat` help diagnose storage bottlenecks?
* Why is SSD storage generally suitable for transactional databases?
* Why is RAID not a replacement for database backups?

# 🗁 Key Takeaways

* Disk I/O describes database storage reads and writes.
* IOPS measures operation frequency, while throughput measures data transfer volume.
* Storage latency directly influences the responsiveness of many database workloads.
* Random and sequential access patterns have different performance characteristics.
* Buffer pools reduce repeated storage reads.
* WAL protects transaction durability and supports recovery.
* Dirty pages are written to persistent storage through background processes and checkpoints.
* Temporary files can increase storage activity when query operations spill to disk.
* PostgreSQL, MySQL, and MongoDB provide different storage monitoring mechanisms.
* Linux tools such as `iostat`, `iotop`, and `lsblk` help diagnose storage behavior.
* Indexes and query optimization can reduce unnecessary I/O.
* Storage selection should match workload requirements.
* Monitoring latency, IOPS, throughput, and queue depth together provides a better understanding of storage performance.

# 🗁 Further Reading

* PostgreSQL WAL: <https://www.postgresql.org/docs/current/wal-intro.html>
* PostgreSQL Checkpoints: <https://www.postgresql.org/docs/current/wal-configuration.html>
* PostgreSQL Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* PostgreSQL EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* MySQL InnoDB I/O: <https://dev.mysql.com/doc/refman/8.4/en/innodb-io-capacity.html>
* MongoDB WiredTiger: <https://www.mongodb.com/docs/manual/core/wiredtiger/>
* Linux iostat Manual: <https://man7.org/linux/man-pages/man1/iostat.1.html>
