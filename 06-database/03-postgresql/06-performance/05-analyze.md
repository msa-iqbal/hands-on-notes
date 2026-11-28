# PostgreSQL ANALYZE

**ANALYZE** is a PostgreSQL command that collects statistical information about database tables and columns.

PostgreSQL uses these statistics to estimate query costs, predict the number of matching rows, select indexes, choose join algorithms, and generate efficient execution plans.

Without accurate statistics, PostgreSQL may choose an inefficient execution strategy even when suitable indexes and well-written SQL queries are available.

ANALYZE is therefore an essential part of PostgreSQL performance management.

# 🗁 Why ANALYZE Is Important

PostgreSQL uses a cost-based query planner.

Before executing a query, the planner estimates:

* How many rows a query will return.
* How selective a WHERE condition is.
* How much data an operation must process.
* Which indexes are useful.
* Which join algorithm is appropriate.
* How much sorting or aggregation work is required.

These estimates depend heavily on statistics collected by ANALYZE.

Consider:

```sql
SELECT *
FROM orders
WHERE status = 'pending';
```

If PostgreSQL incorrectly estimates that only 10 rows match when 50,000 rows actually match, it may choose an inefficient execution plan.

Running ANALYZE refreshes the statistics used by the planner.

# 🗁 Basic ANALYZE Syntax

Analyze the current database:

```sql
ANALYZE;
```

Analyze a specific table:

```sql
ANALYZE users;
```

Analyze multiple tables:

```sql
ANALYZE users, orders, products;
```

Analyze a specific column:

```sql
ANALYZE users (email);
```

Analyze multiple columns:

```sql
ANALYZE users (email, status, country);
```

Analyze a specific table and its columns:

```sql
ANALYZE users (email, status);
```

The command collects statistics for the specified table or columns.

# 🗁 ANALYZE VERBOSE

The VERBOSE option displays additional information about the analysis operation.

Example:

```sql
ANALYZE VERBOSE users;
```

Possible output:

```text
INFO:  analyzing "public.users"
INFO:  "users": scanned 1200 of 1200 pages,
       containing 50000 live rows and 200 dead rows;
       30000 rows in sample,
       50000 estimated total rows
ANALYZE
```

The exact output depends on the table, PostgreSQL version, and sampling behavior.

VERBOSE helps administrators understand:

* Which relation was analyzed.
* How many pages were sampled or scanned.
* Estimated live row counts.
* Dead row information.
* Sampling details.

# 🗁 How ANALYZE Works

PostgreSQL does not necessarily inspect every row in a large table to collect statistics.

Instead, it uses sampling techniques to estimate data distribution.

A simplified process:

```text
ANALYZE Command
      |
      v
Read Table Pages
      |
      v
Collect a Sample of Rows
      |
      v
Calculate Column Statistics
      |
      v
Update System Catalogs
      |
      v
Query Planner Uses Statistics
```

Sampling allows PostgreSQL to collect useful statistics without requiring a complete scan of every large table.

The amount of collected information depends partly on the statistics target.

# 🗁 PostgreSQL Statistics Catalogs

PostgreSQL stores statistics in system catalogs and exposes them through system views.

Two commonly used views are:

* `pg_stats`
* `pg_statistic`

`pg_stats` provides a readable interface to column statistics.

Example:

```sql
SELECT *
FROM pg_stats
WHERE tablename = 'users';
```

Inspect selected statistics:

```sql
SELECT
    schemaname,
    tablename,
    attname,
    null_frac,
    n_distinct,
    most_common_vals,
    most_common_freqs,
    histogram_bounds
FROM pg_stats
WHERE tablename = 'users';
```

Important fields include:

| Field | Description |
| --- | --- |
| `schemaname` | Schema containing the table |
| `tablename` | Table name |
| `attname` | Column name |
| `null_frac` | Estimated fraction of NULL values |
| `n_distinct` | Estimated number of distinct values |
| `most_common_vals` | Most common column values |
| `most_common_freqs` | Frequencies of common values |
| `histogram_bounds` | Histogram boundaries |
| `correlation` | Statistical correlation between column order and physical row order |

The `pg_statistic` catalog stores the underlying statistics in a more internal representation. Most routine inspection should use `pg_stats`.

# 🗁 Understanding null_frac

`null_frac` represents the estimated fraction of rows containing NULL in a column.

Example:

```text
null_frac = 0.10
```

This indicates that approximately 10% of the sampled or estimated rows contain NULL values.

PostgreSQL uses this information when estimating predicates such as:

```sql
SELECT *
FROM users
WHERE email IS NULL;
```

And:

```sql
SELECT *
FROM users
WHERE email IS NOT NULL;
```

# 🗁 Understanding n_distinct

`n_distinct` estimates the number of distinct non-NULL values in a column.

Example:

```text
n_distinct = 100
```

This indicates approximately 100 distinct values.

A negative value represents a fraction of the estimated total number of rows.

For example:

```text
n_distinct = -1
```

This indicates that the number of distinct values is estimated to be approximately equal to the number of rows.

Another example:

```text
n_distinct = -0.5
```

This indicates that approximately 50% of the table's rows have distinct values.

This information helps PostgreSQL estimate the selectivity of equality conditions and grouping operations.

# 🗁 Most Common Values

PostgreSQL records frequently occurring values in `most_common_vals`.

Their corresponding frequencies are stored in `most_common_freqs`.

Example:

```text
most_common_vals  = {active,pending,completed}
most_common_freqs = {0.70,0.20,0.10}
```

This indicates an estimated distribution of:

| Value | Frequency |
| --- | ---: |
| active | 70% |
| pending | 20% |
| completed | 10% |

This information helps the planner estimate queries involving common values.

For example:

```sql
SELECT *
FROM orders
WHERE status = 'active';
```

The planner can recognize that this predicate matches a large portion of the table.

# 🗁 Histogram Bounds

PostgreSQL maintains histogram information for columns when appropriate.

Histogram boundaries represent approximate divisions of the column's data distribution.

For example:

```text
histogram_bounds = {10,20,30,40,50}
```

This is an illustrative representation.

Histogram statistics help estimate range predicates:

```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 500;
```

They are especially useful when a column contains many distinct values that are not fully represented in the most-common-values list.

# 🗁 Correlation Statistics

The `correlation` field measures the relationship between logical column ordering and physical row ordering.

Its value ranges approximately from -1 to +1.

| Value | Meaning |
| --- | --- |
| Close to +1 | Physical order closely follows ascending column values |
| Close to -1 | Physical order closely follows descending column values |
| Close to 0 | Little relationship between column order and physical row order |

Example:

```sql
SELECT
    attname,
    correlation
FROM pg_stats
WHERE tablename = 'orders';
```

Correlation can influence the planner's estimate of the cost of index-based table access.

An index scan that accesses rows in a physically scattered order may require more random page access than one accessing nearby pages.

# 🗁 Statistics Target

The statistics target controls the amount of statistical detail PostgreSQL attempts to collect for a column.

The default statistics target is controlled by:

```sql
SHOW default_statistics_target;
```

You can configure the default target:

```sql
ALTER SYSTEM
SET default_statistics_target = 200;
```

A configuration change through ALTER SYSTEM must be applied according to the setting's context.

For the statistics target, a reload is sufficient.

You can also configure the target for an individual column.

Example:

```sql
ALTER TABLE orders
ALTER COLUMN status
SET STATISTICS 500;
```

Then refresh the statistics:

```sql
ANALYZE orders (status);
```

Inspect a column's configured target:

```sql
SELECT
    attname,
    attstattarget
FROM pg_attribute
WHERE attrelid = 'orders'::regclass
  AND attnum > 0
  AND NOT attisdropped;
```

Reset a column to the default target:

```sql
ALTER TABLE orders
ALTER COLUMN status
SET STATISTICS -1;
```

A higher statistics target can improve estimates for columns with complex distributions.

However, it also increases analysis work and the amount of statistics stored.

Use higher targets selectively rather than increasing them indiscriminately.

# 🗁 Automatic ANALYZE

PostgreSQL includes autovacuum workers that automatically perform ANALYZE when table changes make refreshed statistics necessary.

This automatic process is called **Autoanalyze**.

It helps keep planner statistics reasonably current without requiring administrators to execute ANALYZE manually after every data modification.

Inspect autovacuum-related settings:

```sql
SHOW autovacuum;
SHOW autovacuum_analyze_threshold;
SHOW autovacuum_analyze_scale_factor;
SHOW autovacuum_naptime;
```

The ordinary autoanalyze trigger is based on a threshold and a scale factor.

A simplified formula is:

```text
Analyze threshold =
    autovacuum_analyze_threshold
    +
    autovacuum_analyze_scale_factor × estimated table tuples
```

For example:

```text
autovacuum_analyze_threshold = 50
autovacuum_analyze_scale_factor = 0.10
estimated table tuples = 100000
```

The approximate threshold becomes:

```text
50 + (0.10 × 100000)

= 10050 changed rows
```

This is a simplified illustration of the ordinary autoanalyze threshold.

Actual behavior depends on table statistics, configuration, and PostgreSQL's maintenance scheduling.

# 🗁 Table-Level Autoanalyze Configuration

Different tables can require different analysis frequencies.

For example, a large table that changes frequently may need more frequent statistics updates.

Configure a table:

```sql
ALTER TABLE orders
SET (
    autovacuum_analyze_threshold = 100,
    autovacuum_analyze_scale_factor = 0.02
);
```

This lowers the scale factor for autoanalyze.

Reset the custom settings:

```sql
ALTER TABLE orders
RESET (
    autovacuum_analyze_threshold,
    autovacuum_analyze_scale_factor
);
```

Table-level tuning is useful when the default database-wide thresholds do not suit a particular workload.

# 🗁 Monitoring ANALYZE Activity

PostgreSQL exposes table statistics through `pg_stat_user_tables`.

Example:

```sql
SELECT
    schemaname,
    relname,
    n_live_tup,
    n_mod_since_analyze,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_mod_since_analyze DESC;
```

Important fields:

| Column | Description |
| --- | --- |
| `n_live_tup` | Estimated number of live rows |
| `n_mod_since_analyze` | Estimated number of rows modified since the last analyze |
| `last_analyze` | Last manual ANALYZE timestamp |
| `last_autoanalyze` | Last automatic ANALYZE timestamp |

These are statistics estimates and timestamps, not exact measurements of every row modification.

Inspect currently running ANALYZE operations:

```sql
SELECT
    pid,
    datname,
    relid::regclass AS table_name,
    phase,
    sample_blks_total,
    sample_blks_scanned,
    ext_stats_total,
    ext_stats_computed
FROM pg_stat_progress_analyze;
```

The progress view provides information about active ANALYZE operations.

The available columns and phases can vary by PostgreSQL version.

# 🗁 ANALYZE and Query Planning

The primary purpose of ANALYZE is to provide information to the query planner.

Consider:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE status = 'pending';
```

Possible output:

```text
Seq Scan on orders
  (cost=0.00..1800.00 rows=50000 width=80)
  Filter: (status = 'pending')
```

After examining the actual execution:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM orders
WHERE status = 'pending';
```

Suppose PostgreSQL returns 50,000 rows while the original estimate was only 500.

This suggests a significant cardinality estimation problem.

Refresh statistics:

```sql
ANALYZE orders;
```

Run the execution plan again.

Improved statistics may produce a more accurate estimate and potentially a better plan.

ANALYZE does not guarantee that the planner will select an index or that query execution will become faster. The appropriate plan still depends on the query and data distribution.

# 🗁 ANALYZE and Indexes

ANALYZE collects table and column statistics used to estimate query selectivity.

It does not rebuild indexes or directly repair index bloat.

However, updated statistics can influence whether PostgreSQL chooses:

* Index Scan.
* Index Only Scan.
* Bitmap Index Scan.
* Sequential Scan.

Example:

```sql
CREATE INDEX orders_status_idx
ON orders (status);
```

Collect statistics:

```sql
ANALYZE orders;
```

Inspect the plan:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE status = 'pending';
```

PostgreSQL may choose the new index when its estimated cost is lower than alternative strategies.

# 🗁 Extended Statistics

Ordinary statistics primarily describe individual columns.

However, columns can have relationships that affect query selectivity.

Example:

```text
country = Bangladesh
city = Dhaka
```

A city value is related to its country.

PostgreSQL supports extended statistics for selected multi-column relationships.

**Dependencies**

```sql
CREATE STATISTICS users_location_dependencies
    (dependencies)
ON country, city
FROM users;
```

**Most Common Value Combinations**

```sql
CREATE STATISTICS users_location_mcv
    (mcv)
ON country, city
FROM users;
```

**Distinct Combinations**

```sql
CREATE STATISTICS users_location_ndistinct
    (ndistinct)
ON country, city
FROM users;
```

Combine multiple types:

```sql
CREATE STATISTICS users_location_stats
    (dependencies, mcv, ndistinct)
ON country, city
FROM users;
```

Refresh the statistics:

```sql
ANALYZE users;
```

Inspect extended statistics:

```sql
SELECT
    statistics_name,
    kinds,
    n_distinct,
    dependencies,
    most_common_vals,
    most_common_freqs
FROM pg_stats_ext
WHERE tablename = 'users';
```

Extended statistics can improve estimates for queries involving related columns and grouping operations.

They are not a replacement for ordinary column statistics.

# 🗁 ANALYZE and Partitioned Tables

Partitioned tables require attention to statistics at both the partition and parent levels.

Example:

```sql
ANALYZE orders;
```

Analyzing a partitioned parent collects statistics for the parent relation using information from its partitions.

Individual partitions can also be analyzed:

```sql
ANALYZE orders_2026_01;
```

Maintaining accurate statistics is particularly important when partitions contain different data distributions.

For example:

* One partition may contain mostly completed orders.
* Another may contain mostly pending orders.
* Recent partitions may have substantially different row counts.

Autovacuum can analyze eligible leaf partitions, but the partitioned parent itself does not receive ordinary autovacuum processing in the same way as a regular table.

Administrators should ensure that parent-level statistics are refreshed when necessary.

# 🗁 ANALYZE and Temporary Tables

Temporary tables can also benefit from ANALYZE.

Example:

```sql
CREATE TEMP TABLE temp_orders AS
SELECT *
FROM orders
WHERE status = 'pending';
```

Collect statistics:

```sql
ANALYZE temp_orders;
```

This is useful when temporary tables are large and subsequent queries depend on accurate row estimates.

Temporary tables are session-specific, and their statistics are not maintained through ordinary autovacuum processing in the same way as permanent tables.

# 🗁 ANALYZE and Data Import

Large imports can significantly change data distribution.

For example:

```sql
COPY orders
FROM '/path/to/orders.csv'
WITH (FORMAT CSV, HEADER);
```

After a substantial import, refresh statistics:

```sql
ANALYZE orders;
```

This helps the planner make decisions based on the newly imported data.

This is especially important when:

* A table was previously empty.
* A large number of rows were added.
* Data distribution changed significantly.
* A bulk operation replaced much of the existing data.

PostgreSQL's autovacuum system will eventually maintain statistics, but an explicit ANALYZE may be appropriate before running important queries immediately after a large import.

# 🗁 ANALYZE vs VACUUM

ANALYZE and VACUUM have different responsibilities.

| Feature | ANALYZE | VACUUM |
| --- | --- | --- |
| Collects planner statistics | Yes | No, unless combined with ANALYZE |
| Removes dead tuples | No | Yes |
| Updates visibility map | No | Yes |
| Helps planner estimates | Yes | Indirectly through maintenance and optional ANALYZE |
| Supports transaction ID freezing | No | Yes |
| Rebuilds indexes | No | No |

Combine both operations:

```sql
VACUUM ANALYZE orders;
```

This performs dead tuple cleanup and statistics collection.

# 🗁 Common ANALYZE Problems

**Outdated Statistics**

Symptoms:

* Estimated rows differ significantly from actual rows.
* Unexpected join algorithms.
* Poor index selection.
* Inefficient query plans.

Solution:

```sql
ANALYZE orders;
```

**Insufficient Statistics Detail**

Symptoms:

* Poor estimates for highly skewed columns.
* Common values are not adequately represented.
* Range estimates are inaccurate.

Solution:

```sql
ALTER TABLE orders
ALTER COLUMN status
SET STATISTICS 500;

ANALYZE orders (status);
```

**Correlated Columns**

Symptoms:

* Queries filtering multiple related columns have inaccurate estimates.

Solution:

```sql
CREATE STATISTICS orders_location_stats
    (dependencies, mcv)
ON country, city
FROM orders;

ANALYZE orders;
```

**Large Data Changes**

Symptoms:

* Query plans change after imports or bulk updates.
* Existing estimates no longer represent the current data.

Solution:

```sql
ANALYZE;
```

Analyze the affected tables or database as appropriate.

**Partition Statistics Problems**

Symptoms:

* Poor estimates for queries against partitioned tables.
* Parent-level estimates do not reflect the current partition distribution.

Solution:

Analyze the relevant parent and partitions when necessary.

# 🗁 Best Practices

* Keep planner statistics current.
* Allow autovacuum and autoanalyze to operate under normal conditions.
* Run ANALYZE after substantial bulk data changes when immediate planning accuracy matters.
* Use VERBOSE when investigating statistics collection.
* Monitor `n_mod_since_analyze`.
* Compare estimated and actual rows using EXPLAIN ANALYZE.
* Increase statistics targets selectively.
* Use extended statistics for relevant column relationships.
* Analyze temporary tables used in complex queries.
* Maintain statistics for partitioned tables and their parents.
* Do not assume ANALYZE rebuilds or repairs indexes.
* Do not expect ANALYZE alone to guarantee faster query execution.
* Evaluate improvements using representative workloads.

# 🗁 Practical Exercises

**Exercise: Basic ANALYZE**

* Create a users table.
* Insert thousands of records.
* Run ANALYZE.
* Inspect `pg_stats`.
* Identify NULL fractions and distinct-value estimates.

**Exercise: Data Distribution**

* Create a table with a status column.
* Insert a highly skewed distribution of values.
* Run ANALYZE.
* Inspect `most_common_vals` and `most_common_freqs`.
* Explain how these statistics influence query planning.

**Exercise: Statistics Target**

* Create a table with many distinct values.
* Run ANALYZE using the default statistics target.
* Inspect its histogram.
* Increase the column statistics target.
* Run ANALYZE again.
* Compare the collected statistics.

**Exercise: Query Plan Comparison**

* Run EXPLAIN ANALYZE before refreshing statistics.
* Run ANALYZE.
* Execute the same query again.
* Compare estimated and actual row counts.
* Explain any differences in the selected plan.

**Exercise: Extended Statistics**

* Create a table with related country and city columns.
* Run a query filtering on both columns.
* Inspect the row estimate.
* Create extended statistics.
* Run ANALYZE.
* Compare the estimated row count.

**Exercise: Autoanalyze Monitoring**

* Inspect autoanalyze configuration.
* Generate repeated updates and inserts.
* Monitor `pg_stat_user_tables`.
* Observe `n_mod_since_analyze`.
* Identify when automatic analysis occurs.

**Exercise: Bulk Import**

* Import a large dataset into a table.
* Inspect the execution plan of a representative query.
* Run ANALYZE.
* Compare the plan and estimates.

# 🗁 Knowledge Check

* What is ANALYZE?
* Why does PostgreSQL need statistics?
* How does the query planner use collected statistics?
* What is the purpose of `pg_stats`?
* What does `null_frac` represent?
* What does `n_distinct` represent?
* What are most common values?
* What is the purpose of histogram bounds?
* What does the correlation statistic measure?
* What is the statistics target?
* How can you increase the statistics target for a column?
* What is autoanalyze?
* How does PostgreSQL determine when autoanalyze should run?
* What does `n_mod_since_analyze` represent?
* What are extended statistics?
* How do dependencies and MCV statistics differ?
* Why should parent-level statistics be maintained for partitioned tables?
* What is the difference between ANALYZE and VACUUM?
* Does ANALYZE rebuild indexes?
* Why is ANALYZE useful after a large data import?

# 🗁 Key Takeaways

* ANALYZE collects statistics that help PostgreSQL plan queries.
* Statistics include NULL fractions, distinct-value estimates, common values, and histograms.
* PostgreSQL uses sampling to estimate data distributions.
* The statistics target controls the amount of statistical detail collected.
* Autoanalyze automatically refreshes statistics when configured thresholds are reached.
* Extended statistics improve estimates for certain relationships between columns.
* Temporary tables and partitioned tables may require additional statistics maintenance.
* VACUUM ANALYZE combines dead tuple cleanup with statistics collection.
* Accurate statistics improve the planner's ability to select appropriate execution strategies.

# 🗁 Further Reading

* [PostgreSQL ANALYZE Command](https://www.postgresql.org/docs/current/sql-analyze.html)
* [PostgreSQL Planner Statistics](https://www.postgresql.org/docs/current/planner-stats.html)
* [PostgreSQL Extended Statistics](https://www.postgresql.org/docs/current/planner-stats.html#PLANNER-STATS-EXTENDED)
* [PostgreSQL Autovacuum Configuration](https://www.postgresql.org/docs/current/runtime-config-autovacuum.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
