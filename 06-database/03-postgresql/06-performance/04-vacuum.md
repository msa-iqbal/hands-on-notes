# PostgreSQL VACUUM

**VACUUM** is a PostgreSQL maintenance operation that reclaims storage occupied by dead tuples and helps maintain the health and performance of database tables.

PostgreSQL uses Multi-Version Concurrency Control (MVCC) to manage concurrent transactions.

When rows are updated or deleted, PostgreSQL generally does not immediately remove their old physical row versions. These obsolete versions are called **dead tuples**.

VACUUM makes dead tuple space reusable and helps prevent transaction ID wraparound.

Understanding VACUUM is essential for PostgreSQL administration, performance tuning, and storage management.

# 🗁 Why VACUUM Is Necessary

PostgreSQL uses MVCC to allow transactions to access consistent snapshots of data.

For example:

```sql
UPDATE users
SET email = 'new@example.com'
WHERE id = 10;
```

PostgreSQL generally creates a new row version instead of immediately overwriting the existing version.

Conceptually:

```text
Before UPDATE:

id = 10
email = old@example.com

After UPDATE:

Old version:
id = 10
email = old@example.com

New version:
id = 10
email = new@example.com
```

The old version may still be needed by transactions that started before the update.

Once no active transaction or other visibility requirement needs the old version, it becomes eligible for cleanup.

VACUUM identifies eligible dead tuples and makes their space reusable.

# 🗁 What Are Dead Tuples?

A dead tuple is an obsolete row version that is no longer visible to any transaction requiring it.

Dead tuples can result from:

* UPDATE operations.
* DELETE operations.
* Certain conflict-handling operations.
* Other database activities that create obsolete row versions.

Example:

```sql
DELETE FROM users
WHERE id = 10;
```

The deleted row is not necessarily removed from the table file immediately.

Instead, PostgreSQL marks the row version as deleted for MVCC visibility purposes.

VACUUM can later reclaim its space for reuse.

# 🗁 How MVCC Relates to VACUUM

PostgreSQL maintains transaction visibility information for row versions.

Important tuple fields include:

* `xmin`: The transaction ID associated with the creation of a row version.
* `xmax`: The transaction ID associated with its deletion or replacement, when applicable.

These fields help PostgreSQL determine which row versions are visible to a transaction.

A simplified lifecycle:

```text
INSERT
  |
  v
New Row Version
  |
  v
UPDATE or DELETE
  |
  v
Old Row Version Becomes Obsolete
  |
  v
No Transaction Needs the Old Version
  |
  v
VACUUM Can Reclaim Its Space
```

VACUUM cannot remove a dead tuple while an old transaction snapshot may still require it.

Long-running transactions can therefore delay cleanup.

# 🗁 VACUUM Command

Basic syntax:

```sql
VACUUM;
```

This performs routine vacuum maintenance on eligible tables in the current database.

Vacuum a specific table:

```sql
VACUUM users;
```

Vacuum multiple tables:

```sql
VACUUM users, orders, products;
```

Vacuum an entire database:

```sql
VACUUM (VERBOSE, ANALYZE);
```

VACUUM normally operates without requiring an exclusive table lock, allowing ordinary reads and writes to continue.

However, it still consumes database resources and can affect workload performance.

# 🗁 VACUUM vs VACUUM FULL

PostgreSQL provides different vacuum modes.

**VACUUM**

```sql
VACUUM users;
```

Regular VACUUM:

* Marks dead tuple space as reusable.
* Updates visibility information.
* Helps maintain the visibility map.
* Supports transaction ID maintenance.
* Normally does not shrink the table file.

The reclaimed space can be reused by future inserts and updates.

**VACUUM FULL**

```sql
VACUUM FULL users;
```

VACUUM FULL:

* Rewrites the entire table into a compact form.
* Reclaims unused space from the operating system.
* Can reduce the physical size of the table.
* Requires an ACCESS EXCLUSIVE lock.
* Requires additional disk space during rewriting.

Comparison:

| Feature | VACUUM | VACUUM FULL |
| --- | --- | --- |
| Reclaims dead tuple space | Yes | Yes |
| Makes space reusable | Yes | Yes |
| Usually shrinks the table file | No | Yes |
| Rewrites the table | No | Yes |
| Requires ACCESS EXCLUSIVE lock | No | Yes |
| Suitable for routine maintenance | Yes | No |
| Can block ordinary table access | Normally no | Yes |

Use regular VACUUM for routine maintenance.

Use VACUUM FULL only when reclaiming physical disk space justifies the rewrite and exclusive lock.

# 🗁 VACUUM ANALYZE

The ANALYZE operation collects statistics used by the query planner.

You can combine VACUUM and ANALYZE:

```sql
VACUUM ANALYZE users;
```

This performs:

* Dead tuple cleanup.
* Visibility map maintenance.
* Statistics collection.

The statistics help PostgreSQL estimate row counts and select efficient execution plans.

You can also specify options:

```sql
VACUUM (
    VERBOSE,
    ANALYZE
) users;
```

This displays additional maintenance information and collects planner statistics.

# 🗁 VACUUM VERBOSE

VERBOSE displays details about the vacuum operation.

Example:

```sql
VACUUM (VERBOSE) users;
```

It can report information such as:

* Pages scanned.
* Pages removed or remaining.
* Dead tuples found.
* Dead tuples removed.
* Index cleanup information.
* Buffer and maintenance details.

The exact output depends on the PostgreSQL version and the table's state.

VERBOSE is useful when investigating whether VACUUM is successfully cleaning a table.

# 🗁 VACUUM Options

PostgreSQL supports several VACUUM options.

**ANALYZE**

```sql
VACUUM (ANALYZE) users;
```

Collects planner statistics after vacuuming.

**VERBOSE**

```sql
VACUUM (VERBOSE) users;
```

Displays detailed maintenance information.

**FREEZE**

```sql
VACUUM (FREEZE) users;
```

Aggressively freezes eligible old tuple transaction IDs to help prevent transaction ID wraparound.

**INDEX_CLEANUP**

```sql
VACUUM (INDEX_CLEANUP ON) users;
```

Controls index cleanup behavior.

Possible values include:

* `AUTO`
* `ON`
* `OFF`

`AUTO` allows PostgreSQL to decide whether index cleanup is worthwhile.

**TRUNCATE**

```sql
VACUUM (TRUNCATE ON) users;
```

Controls whether VACUUM attempts to truncate empty pages from the end of the table and return that space to the operating system.

Truncation can require a brief ACCESS EXCLUSIVE lock.

**SKIP_LOCKED**

```sql
VACUUM (SKIP_LOCKED) users;
```

Skips a table when the required lock cannot be acquired immediately.

This can be useful when maintenance must avoid waiting behind conflicting locks.

**PARALLEL**

```sql
VACUUM (PARALLEL 2) users;
```

Controls parallel index vacuuming for eligible large tables.

Parallel workers can help clean multiple indexes more efficiently.

This option does not parallelize every part of VACUUM.

**BUFFER_USAGE_LIMIT**

```sql
VACUUM (
    BUFFER_USAGE_LIMIT '128MB'
) users;
```

Controls the size of the buffer access strategy ring used by VACUUM.

The appropriate value depends on workload and available memory.

Option availability and behavior can vary across PostgreSQL versions. Consult the documentation for the deployed server version.

# 🗁 Visibility Map

PostgreSQL maintains a visibility map for heap pages.

It tracks two important properties:

* All-visible: All tuples on a page are visible to all current and future transactions.
* All-frozen: All tuples on a page have been frozen.

These properties help PostgreSQL optimize maintenance and query execution.

**All-Visible Pages**

When a heap page is marked all-visible, an Index Only Scan may avoid visiting the heap for visibility checks.

This can improve query performance.

**All-Frozen Pages**

When a page is all-frozen, its tuples do not require future freezing checks for transaction ID wraparound purposes.

VACUUM maintains visibility map information as part of routine maintenance.

Inspect visibility map information with the `pg_visibility` extension when available:

```sql
CREATE EXTENSION IF NOT EXISTS pg_visibility;
```

Example:

```sql
SELECT *
FROM pg_visibility_map('users'::regclass);
```

The extension provides functions for inspecting visibility information at the page level.

# 🗁 Why VACUUM Does Not Always Shrink Tables

Regular VACUUM makes dead tuple space reusable within the relation.

It does not normally rewrite the table into a smaller physical file.

Example:

```text
Before VACUUM:

[Live][Dead][Live][Dead][Dead][Live]

After VACUUM:

[Live][Free ][Live][Free ][Free ][Live]
```

The free space can be reused by future database operations.

However, the physical file may remain approximately the same size.

If a table has substantial unused space at its end, VACUUM may be able to truncate those pages and return storage to the operating system, provided the relevant conditions and locking requirements are satisfied.

For more extensive physical compaction, VACUUM FULL or other table-rewriting approaches may be necessary.

# 🗁 Transaction ID Wraparound

PostgreSQL uses transaction IDs to manage MVCC visibility.

Transaction IDs are finite-width values.

As transaction IDs advance, PostgreSQL must freeze sufficiently old tuples to prevent transaction ID wraparound from making old and new transaction IDs appear ambiguous.

This is a critical database maintenance responsibility.

VACUUM performs freezing to protect the database from wraparound.

If a database approaches dangerous transaction ID limits, PostgreSQL can restrict operations to protect data integrity.

# 🗁 What Is FREEZE?

FREEZE marks eligible old tuples so their visibility does not depend on normal transaction ID age comparisons.

Example:

```sql
VACUUM (FREEZE, VERBOSE) users;
```

This is useful for understanding and performing aggressive freezing maintenance.

Normal VACUUM also freezes tuples when appropriate.

FREEZE is not a replacement for routine autovacuum.

PostgreSQL tracks transaction ID age and schedules freezing before wraparound becomes dangerous.

# 🗁 Monitoring Transaction ID Age

Inspect database transaction ID age:

```sql
SELECT
    datname,
    age(datfrozenxid) AS xid_age
FROM pg_database
ORDER BY xid_age DESC;
```

The `datfrozenxid` value represents the oldest unfrozen transaction ID associated with a database's relations.

A growing transaction ID age indicates that freezing maintenance deserves attention.

Inspect table-level transaction ID information:

```sql
SELECT
    schemaname,
    relname,
    age(relfrozenxid) AS xid_age
FROM pg_stat_all_tables
ORDER BY xid_age DESC
LIMIT 20;
```

These queries are useful for monitoring transaction ID age and identifying relations that may need maintenance.

# 🗁 Long-Running Transactions and VACUUM

Long-running transactions can prevent PostgreSQL from removing dead tuples.

For example:

```sql
BEGIN;

SELECT *
FROM users;

-- Transaction remains open for a long time.
```

Even if other transactions update or delete rows, the old transaction snapshot may still require older row versions.

VACUUM must preserve any versions that could still be visible to relevant snapshots.

This can cause:

* Dead tuple accumulation.
* Table bloat.
* Increased storage usage.
* Reduced cleanup effectiveness.
* Increased transaction ID age.

Inspect active transactions:

```sql
SELECT
    pid,
    usename,
    state,
    xact_start,
    query_start,
    NOW() - xact_start AS transaction_age,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Pay particular attention to long-running transactions and idle-in-transaction sessions.

# 🗁 Replication and VACUUM Cleanup Delays

Replication can also affect tuple cleanup.

For example, a standby server using hot standby may need old row versions to satisfy queries running against an earlier snapshot.

Replication slots can retain WAL and, depending on their configuration and state, can also hold back the removal of tuples needed by a standby.

Inspect replication slots:

```sql
SELECT
    slot_name,
    slot_type,
    active,
    xmin,
    catalog_xmin,
    restart_lsn
FROM pg_replication_slots;
```

Important fields:

* `xmin`: The oldest transaction ID that the slot may require.
* `catalog_xmin`: The oldest transaction ID needed for system catalog visibility.
* `restart_lsn`: The oldest WAL position that may still be required.

Replication-related retention can contribute to table bloat and storage growth.

Monitor replication slots and standby activity carefully.

# 🗁 Autovacuum

Autovacuum is PostgreSQL's automatic maintenance system.

It automatically performs VACUUM and ANALYZE operations when maintenance thresholds are reached.

Its responsibilities include:

* Removing dead tuples.
* Maintaining visibility information.
* Freezing old tuples.
* Collecting planner statistics.
* Preventing transaction ID wraparound.

Autovacuum uses background worker processes.

It is enabled by default in standard PostgreSQL configurations, although administrators can change its behavior.

Inspect its configuration:

```sql
SHOW autovacuum;
SHOW autovacuum_max_workers;
SHOW autovacuum_naptime;
SHOW autovacuum_vacuum_threshold;
SHOW autovacuum_vacuum_scale_factor;
SHOW autovacuum_analyze_threshold;
SHOW autovacuum_analyze_scale_factor;
```

# 🗁 Autovacuum Thresholds

Autovacuum uses table-level thresholds to determine when maintenance should occur.

A simplified vacuum trigger formula is:

```text
Vacuum threshold =
    autovacuum_vacuum_threshold
    +
    autovacuum_vacuum_scale_factor × estimated table tuples
```

For example, suppose:

```text
autovacuum_vacuum_threshold = 50
autovacuum_vacuum_scale_factor = 0.20
estimated table tuples = 100000
```

The approximate threshold becomes:

```text
50 + (0.20 × 100000)

= 20050 dead tuples
```

This is a simplified explanation of the ordinary vacuum trigger.

PostgreSQL also supports additional thresholds and special handling for insert-heavy tables and transaction ID freezing.

The actual trigger behavior depends on configuration and table-level storage parameters.

# 🗁 Table-Level Autovacuum Settings

Different tables may require different maintenance strategies.

You can configure autovacuum behavior for an individual table.

Example:

```sql
ALTER TABLE orders
SET (
    autovacuum_vacuum_scale_factor = 0.05,
    autovacuum_analyze_scale_factor = 0.02
);
```

This reduces the scale factors for that table.

You can inspect table storage parameters:

```sql
SELECT
    schemaname,
    tablename,
    reloptions
FROM pg_tables
WHERE tablename = 'orders';
```

Reset the custom settings:

```sql
ALTER TABLE orders
RESET (
    autovacuum_vacuum_scale_factor,
    autovacuum_analyze_scale_factor
);
```

Table-level tuning is useful for large or high-churn tables that need more frequent maintenance.

# 🗁 Monitoring VACUUM Activity

PostgreSQL provides system views for monitoring maintenance.

Inspect table statistics:

```sql
SELECT
    schemaname,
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

Important columns:

| Column | Meaning |
| --- | --- |
| `n_live_tup` | Estimated number of live rows |
| `n_dead_tup` | Estimated number of dead rows |
| `last_vacuum` | Last manual VACUUM time |
| `last_autovacuum` | Last automatic VACUUM time |
| `last_analyze` | Last manual ANALYZE time |
| `last_autoanalyze` | Last automatic ANALYZE time |

These values are statistics estimates, not exact physical row counts.

Inspect currently running vacuum operations:

```sql
SELECT
    pid,
    datname,
    relid::regclass AS table_name,
    phase,
    heap_blks_total,
    heap_blks_scanned,
    heap_blks_vacuumed,
    index_vacuum_count
FROM pg_stat_progress_vacuum;
```

This view provides progress information for active VACUUM operations.

# 🗁 VACUUM and Table Bloat

Table bloat refers to excessive physical space occupied by a table compared with the amount of useful data it contains.

It can result from:

* Frequent UPDATE operations.
* Frequent DELETE operations.
* Ineffective vacuum cleanup.
* Long-running transactions.
* Replication-related retention.
* Workload patterns that repeatedly create obsolete row versions.

Example:

```text
Table Size: 2 GB

Useful Live Data: 800 MB

Unused or Reusable Space: 1.2 GB
```

This is a simplified illustration, not a method for accurately measuring bloat.

Regular VACUUM can make dead tuple space reusable, but it does not necessarily reduce the relation's physical size.

Bloat investigation may require examining relation size, free space, tuple statistics, index size, and workload behavior.

Extensions such as `pgstattuple` can help inspect physical tuple and free-space information.

# 🗁 VACUUM and Indexes

VACUUM also performs index-related maintenance.

When dead heap tuples are removed, corresponding obsolete index entries may need cleanup.

Index cleanup helps prevent unnecessary index growth and improves index efficiency.

PostgreSQL supports different index cleanup strategies, including deferred cleanup behavior in appropriate circumstances.

Inspect index sizes:

```sql
SELECT
    indexrelname,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY pg_relation_size(indexrelid) DESC;
```

VACUUM does not normally rebuild indexes from scratch.

If an index needs rebuilding, use an appropriate REINDEX operation after investigating the cause.

# 🗁 VACUUM and Partitioned Tables

Partitioned tables require maintenance attention at the partition level.

A partitioned parent table is a logical table and does not itself contain the ordinary heap data stored in its partitions.

Autovacuum processes eligible leaf partitions independently.

For example:

```sql
VACUUM ANALYZE orders_2026_01;
VACUUM ANALYZE orders_2026_02;
```

When managing partitioned databases:

* Monitor dead tuples in individual partitions.
* Check autovacuum activity for leaf partitions.
* Consider partition-specific maintenance settings.
* Remove obsolete partitions when appropriate instead of deleting millions of rows individually.

Dropping an obsolete partition can be substantially more efficient than deleting its entire contents row by row.

# 🗁 VACUUM Best Practices

* Keep autovacuum enabled under normal operating conditions.
* Monitor dead tuple estimates.
* Monitor transaction ID age.
* Investigate long-running transactions.
* Monitor replication slots and standby retention.
* Tune autovacuum for high-churn tables when necessary.
* Use regular VACUUM for routine cleanup.
* Use VACUUM ANALYZE when both cleanup and statistics collection are needed.
* Avoid VACUUM FULL as a routine maintenance operation.
* Monitor index growth.
* Inspect vacuum progress during large maintenance operations.
* Avoid disabling autovacuum without a well-tested alternative maintenance strategy.
* Test maintenance settings against representative workloads.
* Monitor disk space and transaction ID health continuously.

# 🗁 Practical Exercises

**Exercise: Generate Dead Tuples**

Create a table:

```sql
CREATE TABLE vacuum_demo (
    id SERIAL PRIMARY KEY,
    name TEXT,
    status TEXT
);
```

Insert sample data:

```sql
INSERT INTO vacuum_demo (name, status)
SELECT
    'User ' || n,
    'active'
FROM generate_series(1, 100000) AS n;
```

Update a large portion of the table:

```sql
UPDATE vacuum_demo
SET status = 'inactive'
WHERE id <= 50000;
```

Delete some rows:

```sql
DELETE FROM vacuum_demo
WHERE id > 75000;
```

Inspect estimated dead tuples:

```sql
SELECT
    relname,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables
WHERE relname = 'vacuum_demo';
```

Run:

```sql
VACUUM (VERBOSE) vacuum_demo;
```

Inspect the statistics again.

**Exercise: VACUUM ANALYZE**

* Generate additional dead tuples.
* Run VACUUM ANALYZE.
* Inspect last vacuum and analyze timestamps.
* Compare query plans before and after statistics collection.

**Exercise: VACUUM FULL**

* Create a disposable test table.
* Insert a large dataset.
* Delete most of its rows.
* Record its relation size.
* Run VACUUM FULL.
* Record its relation size again.
* Explain why VACUUM FULL requires an exclusive lock.

**Exercise: Autovacuum Monitoring**

* Inspect autovacuum configuration.
* Generate repeated updates and deletes.
* Monitor `pg_stat_user_tables`.
* Observe automatic vacuum activity.
* Compare manual and automatic maintenance timestamps.

**Exercise: Long-Running Transactions**

* Open two database sessions.
* Start a transaction in the first session.
* Update or delete rows from the second session.
* Keep the first transaction open.
* Run VACUUM from another session.
* Observe how the old transaction can affect cleanup.
* Commit or roll back the first transaction.
* Run VACUUM again.

**Exercise: Transaction ID Monitoring**

* Inspect `age(datfrozenxid)` for databases.
* Inspect `age(relfrozenxid)` for tables.
* Identify the oldest transaction ID ages.
* Explain why freezing maintenance is necessary.

# 🗁 Knowledge Check

* What is VACUUM?
* Why does PostgreSQL create dead tuples?
* How does MVCC relate to VACUUM?
* Why can't VACUUM always remove an obsolete row version immediately?
* What is the difference between VACUUM and VACUUM FULL?
* Does regular VACUUM normally shrink a table file?
* What does VACUUM ANALYZE do?
* What is the purpose of the visibility map?
* What is transaction ID wraparound?
* Why is tuple freezing important?
* How can long-running transactions delay cleanup?
* How can replication slots affect vacuum cleanup?
* What is autovacuum?
* How does PostgreSQL determine when autovacuum should run?
* What is the purpose of `n_dead_tup`?
* How can you monitor active vacuum operations?
* Why does VACUUM perform index cleanup?
* Why should VACUUM FULL not be used routinely?
* How can table-level autovacuum settings improve maintenance?
* Why is transaction ID age monitoring important?

# 🗁 Key Takeaways

* PostgreSQL VACUUM cleans up obsolete row versions created through MVCC.
* Dead tuples are created by UPDATE and DELETE operations.
* Regular VACUUM makes space reusable without normally shrinking the physical table file.
* VACUUM FULL rewrites the table and requires an ACCESS EXCLUSIVE lock.
* VACUUM ANALYZE combines cleanup with planner statistics collection.
* The visibility map supports Index Only Scans and freezing maintenance.
* Transaction ID freezing helps prevent wraparound.
* Long-running transactions and replication-related retention can delay cleanup.
* Autovacuum automates routine vacuuming and statistics collection.
* Effective database maintenance requires monitoring dead tuples, transaction ID age, vacuum activity, and storage growth.

# 🗁 Further Reading

* [PostgreSQL VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html)
* [PostgreSQL Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
* [PostgreSQL Autovacuum Configuration](https://www.postgresql.org/docs/current/runtime-config-autovacuum.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html)
* [PostgreSQL Transaction ID Wraparound](https://www.postgresql.org/docs/current/routine-vacuuming.html#VACUUM-FOR-WRAPAROUND)
