# Index Maintenance

### 🖆 Learning Objectives

By the end of this document, you will understand:

* Why database indexes require maintenance.
* How inserts, updates, and deletes affect indexes.
* How PostgreSQL manages index storage and dead tuples.
* How to inspect index usage and size.
* How to identify unused, duplicate, and redundant indexes.
* How to rebuild indexes using `REINDEX`.
* How `VACUUM` and `ANALYZE` support database maintenance.
* How to maintain indexes safely in production.
* How to develop an index maintenance strategy.

# 🗁 Introduction to Index Maintenance

### 🖆 What Is Index Maintenance?

Index maintenance is the process of monitoring, optimizing, and managing database indexes to preserve query performance and control storage overhead.

Indexes improve read operations, but they introduce additional work during data modifications.

For example, when a row is inserted into a table, PostgreSQL may also need to update several associated indexes.

As a database grows, index maintenance becomes important for:

* Query performance.
* Storage efficiency.
* Write performance.
* Index health.
* Database availability.
* Operational reliability.

### 🖆 Why Indexes Need Maintenance

Consider a table with several indexes:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total NUMERIC(12, 2),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_orders_customer
ON orders (customer_id);

CREATE INDEX idx_orders_status
ON orders (status);

CREATE INDEX idx_orders_created_at
ON orders (created_at);
```

Every insert may require maintaining:

* The primary key index.
* The customer index.
* The status index.
* The creation-date index.

Additional indexes increase the work required for writes.

Maintenance helps ensure that indexes remain useful, appropriately sized, and consistent with the application's query workload.

# 🗁 How Data Modifications Affect Indexes

### 🖆 INSERT Operations

When PostgreSQL inserts a row, it adds the relevant index entries.

Example:

```sql
INSERT INTO orders (
    customer_id,
    status,
    total
)
VALUES (
    25,
    'pending',
    150.00
);
```

PostgreSQL updates the indexes associated with the inserted row.

More indexes generally mean more write work.

### 🖆 UPDATE Operations

An update can affect one or more indexes.

Example:

```sql
UPDATE orders
SET status = 'completed'
WHERE id = 100;
```

Because `status` is indexed, PostgreSQL must maintain the corresponding index entry.

PostgreSQL uses multiversion concurrency control (MVCC). An update generally creates a new row version rather than modifying the existing row version in place.

The previous row version may remain physically present until it is no longer needed and can be reclaimed.

### 🖆 HOT Updates

PostgreSQL supports Heap-Only Tuple (HOT) updates.

A HOT update can avoid creating new index entries when:

* The update does not modify columns referenced by indexes, including relevant index expressions and predicates.
* There is sufficient free space on the same heap page for the new row version.

Example:

```sql
UPDATE orders
SET total = 175.00
WHERE id = 100;
```

If `total` is not referenced by an index and the page has sufficient space, PostgreSQL may perform a HOT update.

HOT updates reduce index maintenance overhead.

### 🖆 DELETE Operations

Example:

```sql
DELETE FROM orders
WHERE id = 100;
```

PostgreSQL marks the row version as deleted from the perspective of MVCC.

The associated index entries are not necessarily removed immediately.

They may remain until vacuum processing determines that they are no longer needed.

This is one reason routine vacuum maintenance matters.

# 🗁 Understanding Dead Tuples and Bloat

### 🖆 What Are Dead Tuples?

PostgreSQL uses MVCC to support concurrent transactions.

When a row is updated or deleted, older row versions can remain in the table until no active transaction needs to see them.

These obsolete versions are commonly called dead tuples.

Example:

```sql
UPDATE users
SET email = 'new@example.com'
WHERE id = 10;
```

Conceptually:

```text
Before UPDATE

id | email
---|-------------------
10 | old@example.com


After UPDATE

Old Version
id | email
---|-------------------
10 | old@example.com

New Version
id | email
---|-------------------
10 | new@example.com
```

The old version becomes eligible for cleanup when transaction visibility rules permit it.

### 🖆 What Is Table Bloat?

Table bloat refers to wasted or reusable space in a table's physical storage caused by obsolete row versions, fragmentation, and other storage behavior.

PostgreSQL normally reuses space made available by vacuum operations.

Ordinary `VACUUM` generally makes space reusable inside the relation; it does not normally shrink the table file and return that space to the operating system.

### 🖆 What Is Index Bloat?

Index bloat refers to inefficient or underutilized index storage.

It can develop through:

* Heavy insert and delete workloads.
* Updates that create new index entries.
* Page splits.
* Changing data distributions.
* Accumulated free space.
* Workload patterns that leave index pages sparsely populated.

Not every large index is bloated.

An index may simply be large because it contains many entries or indexes wide values.

Index size should be evaluated alongside its workload and structure.

# 🗁 VACUUM and Index Maintenance

### 🖆 What Is VACUUM?

`VACUUM` reclaims storage occupied by dead tuples and performs other maintenance tasks required by PostgreSQL's MVCC system.

Example:

```sql
VACUUM orders;
```

For a database:

```sql
VACUUM;
```

Ordinary vacuum can:

* Make dead-tuple space reusable.
* Clean up obsolete index entries when appropriate.
* Update the visibility map.
* Help prevent transaction ID wraparound.
* Maintain database storage health.

It normally allows regular reads and writes to continue.

### 🖆 VACUUM ANALYZE

```sql
VACUUM ANALYZE orders;
```

This performs vacuum maintenance and collects planner statistics.

It is useful after substantial data changes when both storage cleanup and updated statistics are needed.

### 🖆 VACUUM FULL

```sql
VACUUM FULL orders;
```

`VACUUM FULL` rewrites the table into a compact form.

Important characteristics:

* Reclaims unused space more aggressively.
* Rewrites the table.
* Requires additional disk space during the operation.
* Acquires an `ACCESS EXCLUSIVE` lock.
* Blocks normal reads and writes on the table while running.
* Rebuilds indexes associated with the rewritten table.

Use it only when the operational impact is acceptable.

Ordinary `VACUUM` is generally the routine maintenance choice.

### 🖆 Autovacuum

PostgreSQL includes an automatic maintenance process called autovacuum.

It monitors database activity and automatically performs vacuum and analysis operations when configured thresholds are reached.

Autovacuum helps manage:

* Dead tuples.
* Table statistics.
* Transaction ID wraparound risk.
* General storage maintenance.

Check whether autovacuum is enabled:

```sql
SHOW autovacuum;
```

Inspect table-level settings:

```sql
SELECT
    relname,
    reloptions
FROM pg_class
WHERE relkind = 'r'
  AND relnamespace = 'public'::regnamespace;
```

Autovacuum is essential for routine PostgreSQL maintenance. Disabling it without a carefully designed replacement maintenance strategy can create serious operational problems.

# 🗁 REINDEX

### 🖆 What Is REINDEX?

`REINDEX` rebuilds an existing index.

It creates a new index structure from the table data and replaces the old index.

Common reasons include:

* Recovering from index corruption.
* Rebuilding an index after substantial structural changes.
* Addressing confirmed index bloat.
* Reclaiming unused index storage.
* Rebuilding an index after changing index-related configuration or operator behavior.

Syntax:

```sql
REINDEX INDEX index_name;
```

Example:

```sql
REINDEX INDEX idx_orders_customer;
```

### 🖆 Reindexing a Table

Rebuild all indexes associated with a table:

```sql
REINDEX TABLE orders;
```

### 🖆 Reindexing a Schema

```sql
REINDEX SCHEMA public;
```

### 🖆 Reindexing a Database

```sql
REINDEX DATABASE application_db;
```

These commands can involve substantial work and locking.

Choose the scope carefully.

### 🖆 REINDEX CONCURRENTLY

For production environments, concurrent rebuilding can reduce disruption.

```sql
REINDEX INDEX CONCURRENTLY idx_orders_customer;
```

Advantages:

* Allows ordinary reads and writes to continue during much of the operation.
* Reduces the period of disruptive locking.
* Useful for rebuilding indexes on active tables.

Limitations:

* Requires additional disk space.
* Takes longer than ordinary reindexing in many cases.
* Cannot run inside a transaction block.
* Has operational restrictions, including restrictions involving partitioned indexes.
* Still requires locks during certain phases.
* Can fail and leave invalid index artifacts that may require cleanup.

Concurrent reindexing is not completely lock-free.

Always check the documentation for the PostgreSQL version in use before scheduling large rebuild operations.

### 🖆 REINDEX Options

| Command | Purpose |
| --- | --- |
| `REINDEX INDEX` | Rebuild one index |
| `REINDEX TABLE` | Rebuild indexes associated with a table |
| `REINDEX SCHEMA` | Rebuild indexes in a schema |
| `REINDEX DATABASE` | Rebuild indexes in a database |
| `REINDEX SYSTEM` | Rebuild system catalog indexes |
| `REINDEX ... CONCURRENTLY` | Rebuild with reduced disruption to normal activity |

# 🗁 Monitoring Index Usage

### 🖆 pg_stat_user_indexes

PostgreSQL provides `pg_stat_user_indexes` for inspecting index usage statistics.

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

Important columns:

| Column | Meaning |
| --- | --- |
| `schemaname` | Schema containing the table |
| `relname` | Table name |
| `indexrelname` | Index name |
| `idx_scan` | Number of index scans initiated |
| `idx_tup_read` | Index entries returned by scans |
| `idx_tup_fetch` | Live table rows fetched by index scans |

These statistics help identify frequently used indexes.

They do not prove that an index is necessary or unnecessary.

### 🖆 Find Potentially Unused Indexes

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY schemaname, relname;
```

An index with zero recorded scans may be a candidate for investigation.

However, do not drop it automatically.

Consider:

* Statistics may have been reset recently.
* The monitoring period may be too short.
* The index may support rare but important queries.
* A unique index may enforce business rules.
* A primary key index may be required by constraints.
* The index may be used for foreign-key checks or other operations not fully represented by ordinary scan counters.

### 🖆 Check Statistics Reset Time

```sql
SELECT
    datname,
    stats_reset
FROM pg_stat_database
WHERE datname = current_database();
```

Understanding the statistics collection period is important before evaluating index usage.

# 🗁 Monitoring Index Size

### 🖆 Check Index Sizes

```sql
SELECT
    schemaname,
    relname AS table_name,
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;
```

This identifies the largest indexes in user tables.

### 🖆 Compare Table and Index Sizes

```sql
SELECT
    relname AS table_name,
    pg_size_pretty(
        pg_relation_size(relid)
    ) AS table_size,
    pg_size_pretty(
        pg_indexes_size(relid)
    ) AS indexes_size,
    pg_size_pretty(
        pg_total_relation_size(relid)
    ) AS total_size
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC;
```

This helps identify tables where indexes account for a substantial amount of storage.

### 🖆 Understanding Relation Size Functions

| Function | Purpose |
| --- | --- |
| `pg_relation_size()` | Size of a relation fork, by default the main fork |
| `pg_indexes_size()` | Total size of indexes attached to a table |
| `pg_total_relation_size()` | Total size including table, indexes, and associated TOAST storage |
| `pg_size_pretty()` | Converts bytes into a readable size |

These measurements help with capacity planning and storage monitoring.

# 🗁 Detecting Duplicate and Redundant Indexes

### 🖆 Why Duplicate Indexes Matter

Duplicate indexes can waste:

* Disk space.
* Insert processing time.
* Update processing time.
* Maintenance resources.
* Backup and recovery time.

Example:

```sql
CREATE INDEX idx_users_email
ON users (email);

CREATE INDEX idx_users_email_duplicate
ON users (email);
```

Both indexes have the same key definition and are usually redundant.

A unique constraint or primary key may also already provide an index that makes a separate index unnecessary.

### 🖆 Inspect Index Definitions

```sql
SELECT
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;
```

Review:

* Indexed columns.
* Column order.
* Sort direction.
* Operator classes.
* Included columns.
* Partial-index predicates.
* Uniqueness.
* Expression definitions.

### 🖆 Composite Indexes and Redundancy

Consider:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

A separate index on `customer_id` may be redundant for some workloads because the composite B-tree index has `customer_id` as its leading column.

However, the smaller single-column index may still be useful for certain queries or operational requirements.

An index on `status` is not equivalent to the composite index for ordinary status-only lookups.

Do not remove indexes based only on matching column names.

### 🖆 Investigating Before Dropping

Before removing an index:

* Check its definition.
* Inspect usage over a representative period.
* Check whether it supports a constraint.
* Review application query patterns.
* Check whether it overlaps with another index.
* Evaluate write and storage overhead.
* Test the effect in a staging environment.

PostgreSQL's `DROP INDEX CONCURRENTLY` can reduce disruption when removing an eligible index from a production system.

Example:

```sql
DROP INDEX CONCURRENTLY idx_users_email_duplicate;
```

It cannot be executed inside a transaction block and has additional restrictions.

Do not use it to remove an index backing a primary key or unique constraint without handling the constraint itself.

# 🗁 Invalid and Unusable Indexes

### 🖆 What Is an Invalid Index?

An index can become invalid when index creation or maintenance does not complete successfully.

For example, a failed concurrent index build can leave an invalid index behind.

An invalid index is not available for ordinary query planning as a valid index.

Inspect index validity:

```sql
SELECT
    n.nspname AS schema_name,
    t.relname AS table_name,
    i.relname AS index_name,
    ix.indisvalid,
    ix.indisready
FROM pg_index ix
JOIN pg_class i
    ON i.oid = ix.indexrelid
JOIN pg_class t
    ON t.oid = ix.indrelid
JOIN pg_namespace n
    ON n.oid = t.relnamespace
WHERE NOT ix.indisvalid
   OR NOT ix.indisready;
```

### 🖆 Handling an Invalid Index

First, inspect the index and determine why the operation failed.

Depending on the situation, you may:

* Retry the concurrent index build.
* Drop the invalid index.
* Rebuild it using `REINDEX`.
* Investigate disk space, locking, or uniqueness violations.

Example:

```sql
DROP INDEX CONCURRENTLY IF EXISTS idx_orders_customer;
```

Then recreate it if necessary.

Never assume an invalid index can safely be ignored without understanding why it exists.

# 🗁 Index Fillfactor and Storage Behavior

### 🖆 What Is Fillfactor?

Fillfactor controls how full PostgreSQL initially packs index pages during index creation or rebuilding.

For B-tree indexes, the default fillfactor is generally 90.

A lower fillfactor leaves more free space on index pages.

Example:

```sql
CREATE INDEX idx_orders_created_at
ON orders (created_at)
WITH (fillfactor = 80);
```

### 🖆 Why Adjust Fillfactor?

A lower fillfactor can provide additional room for future inserts into pages, potentially reducing page splits for some workloads.

It can be useful for indexes that experience frequent insertions into existing key ranges.

Trade-offs:

* Larger index size.
* More available page space.
* Potentially fewer page splits for certain workloads.
* Different cache and storage characteristics.

Fillfactor is not a universal performance optimization.

Benchmark before changing it.

### 🖆 Changing Fillfactor

```sql
ALTER INDEX idx_orders_created_at
SET (fillfactor = 80);
```

Changing the setting does not immediately repack existing pages.

Rebuild the index for the new fillfactor to affect its existing structure:

```sql
REINDEX INDEX idx_orders_created_at;
```

# 🗁 Maintaining Indexes in Production

### 🖆 Routine Maintenance

A production maintenance strategy should include:

* Monitoring index sizes.
* Monitoring index usage.
* Monitoring autovacuum activity.
* Reviewing query performance.
* Checking for invalid indexes.
* Reviewing duplicate and redundant indexes.
* Monitoring disk capacity.
* Rebuilding indexes when justified.

### 🖆 Avoid Unnecessary Reindexing

Rebuilding every index on a schedule is usually wasteful.

It can:

* Consume substantial disk space.
* Generate heavy I/O.
* Increase CPU usage.
* Compete with application workloads.
* Cause disruptive locks when using non-concurrent operations.

Use evidence from monitoring, performance investigations, or corruption diagnostics to justify rebuilding.

### 🖆 Maintenance Windows

For operations that require disruptive locks, schedule maintenance during a suitable window.

Before running large maintenance operations:

* Check available disk space.
* Review active transactions.
* Check replication lag.
* Evaluate I/O capacity.
* Confirm backups and recovery procedures.
* Estimate the expected operation duration.
* Prepare a rollback or recovery plan.

### 🖆 Monitor Long-Running Maintenance

Inspect active operations:

```sql
SELECT
    pid,
    datname,
    relid::regclass AS table_name,
    index_relid::regclass AS index_name,
    command,
    phase,
    lockers_total,
    lockers_done,
    blocks_total,
    blocks_done,
    tuples_total,
    tuples_done
FROM pg_stat_progress_create_index;
```

This view provides progress information for index creation and reindexing operations where supported.

# 🗁 Index Maintenance Checklist

### 🖆 Daily Monitoring

* Monitor database disk usage.
* Monitor long-running queries.
* Review unusual increases in query latency.
* Check replication health where applicable.
* Monitor autovacuum activity and failures.

### 🖆 Weekly Review

* Review large indexes.
* Inspect potentially unused indexes.
* Check index and table growth.
* Review important query execution plans.
* Investigate unusual write overhead.

### 🖆 Periodic Review

* Identify duplicate and redundant indexes.
* Review composite index effectiveness.
* Reassess indexes after application changes.
* Investigate possible bloat.
* Rebuild indexes when evidence supports it.
* Review autovacuum and statistics settings.
* Verify backup and recovery readiness.

The frequency should be adjusted to database size, workload, and operational requirements.

# 🗁 Common Mistakes

### 🖆 Rebuilding Every Index Regularly

**Problem:** Reindexing is scheduled without evidence that an index needs rebuilding.

**Solution:** Use monitoring and performance measurements to justify rebuild operations.

### 🖆 Confusing VACUUM with REINDEX

**Problem:** Developers expect `VACUUM` to rebuild every index.

**Solution:** Understand their different responsibilities. Vacuum cleans up obsolete tuple references and performs maintenance; reindex rebuilds an index structure.

### 🖆 Dropping Unused Indexes Immediately

**Problem:** An index appears unused during a short monitoring period.

**Solution:** Examine statistics history, constraints, rare query patterns, and the complete workload.

### 🖆 Ignoring Write Overhead

**Problem:** Too many indexes are created to improve reads.

**Solution:** Evaluate both read benefits and write costs.

### 🖆 Running VACUUM FULL During Peak Traffic

**Problem:** A disruptive table rewrite blocks normal access.

**Solution:** Prefer routine vacuuming and schedule `VACUUM FULL` only when its locking and storage requirements are acceptable.

### 🖆 Ignoring Failed Concurrent Index Builds

**Problem:** An invalid index remains after an unsuccessful operation.

**Solution:** Inspect index validity and resolve incomplete index builds.

# 🗁 Best Practices

* Keep autovacuum enabled and properly configured.
* Use ordinary `VACUUM` for routine cleanup.
* Use `VACUUM ANALYZE` when both cleanup and updated statistics are needed.
* Understand that ordinary vacuum makes space reusable but generally does not shrink relation files.
* Use `REINDEX` when rebuilding is justified.
* Prefer concurrent index operations when reduced production disruption is important and their restrictions are acceptable.
* Monitor index usage over representative periods.
* Inspect index sizes regularly.
* Review duplicate and redundant indexes carefully.
* Check index validity after failed concurrent operations.
* Avoid maintaining indexes that do not provide sufficient value.
* Consider fillfactor only after measuring workload behavior.
* Account for storage, I/O, locking, and replication impact.
* Document significant index maintenance operations.

# 🗁 Practical Exercises

### 🖆 Exercise: Inspect Index Usage

Create an orders table with:

* `id`
* `customer_id`
* `status`
* `total`
* `created_at`

Create several indexes and insert at least 100,000 records.

Tasks:

* Query the table using different conditions.
* Inspect `pg_stat_user_indexes`.
* Identify frequently scanned indexes.
* Identify indexes with no recorded scans.
* Explain why zero scans do not automatically mean an index is unnecessary.

### 🖆 Exercise: Inspect Index Storage

Tasks:

* List all indexes on the orders table.
* Measure their sizes.
* Compare index storage with table storage.
* Identify the largest indexes.
* Explain why an index may be large.

### 🖆 Exercise: Reindex Operations

Tasks:

* Create a test index.
* Rebuild it using `REINDEX INDEX`.
* Rebuild it using `REINDEX INDEX CONCURRENTLY`.
* Compare the operational behavior.
* Inspect index validity.
* Record the time and storage requirements.

### 🖆 Exercise: Investigate Redundant Indexes

Create these indexes:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);

CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);

CREATE INDEX idx_orders_status
ON orders (status);
```

Tasks:

* Compare their definitions.
* Run queries using each condition.
* Inspect execution plans.
* Review index usage statistics.
* Explain which indexes might overlap.
* Decide whether any index should be removed based on the workload.

# 🗁 Knowledge Check

### 🖆 Questions

**Why do PostgreSQL indexes require maintenance?**

* Data modifications affect index structures.
* Indexes automatically disappear after queries.
* Indexes never change after creation.
* Indexes do not use disk storage.

**What is a dead tuple?**

* An obsolete row version that is no longer visible to relevant transactions.
* A row with a NULL primary key.
* An invalid SQL statement.
* A duplicate index.

**What does ordinary VACUUM primarily do?**

* Makes space occupied by dead tuples reusable.
* Rebuilds every index from scratch.
* Deletes all unused tables.
* Shrinks every relation file.

**What is the purpose of REINDEX?**

* Rebuilds an index.
* Collects table statistics.
* Deletes dead tuples.
* Changes a column's data type.

**What is a HOT update?**

* An update that can avoid creating new index entries under specific conditions.
* A database backup operation.
* A full table rewrite.
* A concurrent index deletion.

**What does `pg_stat_user_indexes` provide?**

* Statistics about index usage.
* User passwords.
* Table definitions.
* Transaction isolation settings.

**What should you investigate before dropping an apparently unused index?**

* Its constraints, workload, monitoring period, and query requirements.
* Only its name.
* Only its creation date.
* Nothing; zero scans always means unnecessary.

### 🖆 Answers

* Data modifications affect index structures.
* An obsolete row version that is no longer visible to relevant transactions.
* Makes space occupied by dead tuples reusable.
* Rebuilds an index.
* An update that can avoid creating new index entries under specific conditions.
* Statistics about index usage.
* Its constraints, workload, monitoring period, and query requirements.

# 🗁 Key Takeaways

* Indexes improve reads but increase write and storage overhead.
* Inserts, updates, and deletes can require index maintenance.
* PostgreSQL MVCC creates row versions that may become dead tuples.
* HOT updates can reduce index maintenance overhead.
* Ordinary `VACUUM` makes dead-tuple space reusable.
* `VACUUM FULL` rewrites a table and requires an exclusive lock.
* `REINDEX` rebuilds index structures.
* Concurrent reindexing reduces disruption but has additional restrictions.
* `pg_stat_user_indexes` helps monitor index usage.
* PostgreSQL provides functions for measuring index and table sizes.
* Duplicate and redundant indexes increase maintenance costs.
* Invalid indexes should be investigated and resolved.
* Fillfactor can influence index page utilization and write behavior.
* Production index maintenance should be driven by evidence and workload requirements.

# 🗁 Further Reading

* PostgreSQL Documentation — Routine Vacuuming: <https://www.postgresql.org/docs/current/routine-vacuuming.html>
* PostgreSQL Documentation — VACUUM: <https://www.postgresql.org/docs/current/sql-vacuum.html>
* PostgreSQL Documentation — REINDEX: <https://www.postgresql.org/docs/current/sql-reindex.html>
* PostgreSQL Documentation — Monitoring Statistics: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* PostgreSQL Documentation — Progress Reporting: <https://www.postgresql.org/docs/current/progress-reporting.html>
* PostgreSQL Documentation — Indexes: <https://www.postgresql.org/docs/current/indexes.html>
* PostgreSQL Documentation — Heap-Only Tuples: <https://www.postgresql.org/docs/current/storage-hot.html>
