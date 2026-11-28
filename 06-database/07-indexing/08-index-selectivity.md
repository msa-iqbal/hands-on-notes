# Index Selectivity

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What index selectivity means in database systems.
* How cardinality and data distribution affect index efficiency.
* The relationship between selectivity and query performance.
* How PostgreSQL estimates selectivity using statistics.
* How to inspect column statistics and data distributions.
* Why highly selective conditions often benefit from indexes.
* Why low-selectivity conditions do not always benefit from indexes.
* How composite indexes affect selectivity.
* How to improve index design using workload analysis.

# 🗁 Introduction to Index Selectivity

### 🖆 What Is Selectivity?

Selectivity describes how narrowly a condition filters the rows in a table.

In database indexing, selectivity is commonly expressed as the fraction of table rows that satisfy a condition.

A highly selective condition returns a small fraction of rows.

A low-selectivity condition returns a large fraction of rows.

Consider a table containing 1,000,000 users.

Query A:

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

If only one row matches, the condition is highly selective.

Query B:

```sql
SELECT *
FROM users
WHERE is_active = TRUE;
```

If 900,000 users are active, the condition is not very selective.

The first query is generally a stronger candidate for an index lookup than the second, although the actual execution strategy depends on the workload and query plan.

### 🖆 Selectivity Formula

A common definition is:

\[
\text{Selectivity} =
\frac{\text{Matching Rows}}{\text{Total Rows}}
\]

Example:

* Total rows: 100,000
* Matching rows: 500

\[
\text{Selectivity} =
\frac{500}{100000} = 0.005
\]

The selectivity is `0.005`, or `0.5%`.

A smaller selectivity value means the condition matches a smaller fraction of the table.

### 🖆 Selectivity vs Selectiveness

Database terminology can be confusing because selectivity is sometimes discussed using different conventions.

This curriculum uses the following convention:

* **Selectivity:** Fraction of rows that match a condition.
* **Highly selective condition:** Matches a small fraction of rows.
* **Low-selectivity condition:** Matches a large fraction of rows.

Some database materials use the term *selectivity* differently or refer to the discriminating power of an index. Always check the formula being used.

# 🗁 Understanding Cardinality

### 🖆 What Is Cardinality?

Cardinality describes the number of distinct values in a column or expression.

Consider:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    country VARCHAR(100),
    is_active BOOLEAN
);
```

Possible cardinalities:

| Column | Example Distinct Values | Cardinality |
| --- | --- | ---: |
| `id` | Every row has a different ID | 1,000,000 |
| `email` | Every user has a different email | 1,000,000 |
| `country` | 30 different countries | 30 |
| `is_active` | TRUE and FALSE | 2 |

A column with many distinct values has high cardinality.

A column with few distinct values has low cardinality.

### 🖆 Cardinality Is Not Selectivity

Cardinality and selectivity are related but different.

Consider a table containing 1,000,000 records.

A `country` column may have 200 distinct values.

Its cardinality is 200.

However, the number of matching rows depends on the value distribution.

For example:

* Country A: 500,000 rows.
* Country B: 100,000 rows.
* Country C: 10 rows.

The condition:

```sql
WHERE country = 'Country C'
```

is highly selective even though the column has relatively low cardinality.

Therefore, cardinality alone does not determine whether an index is useful.

### 🖆 Data Distribution

A column's distribution describes how frequently individual values occur.

Uniform distribution:

```text
active    50%
inactive  50%
```

Skewed distribution:

```text
active    95%
inactive   5%
```

Even when a column has only two distinct values, different conditions can have very different selectivity.

This is why database statistics and actual data distribution matter.

# 🗁 Selectivity and Index Performance

### 🖆 Highly Selective Conditions

Consider:

```sql
SELECT *
FROM customers
WHERE email = 'alex@example.com';
```

If the email address uniquely identifies one customer, an index can quickly locate the matching entry.

Example:

```sql
CREATE INDEX idx_customers_email
ON customers (email);
```

Potential benefits:

* Fewer rows need to be examined.
* Fewer heap pages may need to be accessed.
* Faster lookup for large tables.

### 🖆 Low-Selectivity Conditions

Consider:

```sql
SELECT *
FROM users
WHERE is_active = TRUE;
```

If 95% of users are active, an index lookup may require accessing a large proportion of the table.

A sequential scan may be cheaper because it reads table pages efficiently rather than following many index entries and accessing scattered heap pages.

This does not mean low-cardinality columns should never be indexed.

An index can still be useful when:

* A particular value is rare.
* The query uses a partial index.
* The index covers the query.
* The index supports ordering or pagination.
* The table is physically organized in a way that makes matching rows inexpensive to retrieve.
* The planner estimates that the index path is cheaper.

### 🖆 Index Scan vs Sequential Scan

A simplified comparison:

```text
Index Scan

Query
  |
  v
Find Matching Index Entries
  |
  v
Locate Matching Heap Tuples
  |
  v
Return Rows
```

```text
Sequential Scan

Query
  |
  v
Read Table Pages
  |
  v
Evaluate Filter
  |
  v
Return Matching Rows
```

An index scan is often advantageous when relatively few rows match.

A sequential scan may be preferable when a large fraction of the table must be read.

There is no universal selectivity threshold at which PostgreSQL switches from one strategy to another. Costs depend on table size, row width, caching, correlation, storage characteristics, and configuration.

# 🗁 Understanding Selectivity with Examples

### 🖆 Unique Column

Consider:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku VARCHAR(100) NOT NULL UNIQUE,
    category VARCHAR(100),
    price NUMERIC(12, 2)
);
```

Query:

```sql
SELECT *
FROM products
WHERE sku = 'SKU-10025';
```

Because `sku` is unique, the condition matches at most one row.

This is highly selective.

The unique constraint automatically creates a unique index in PostgreSQL.

### 🖆 Low-Cardinality Column

Consider:

```sql
SELECT *
FROM products
WHERE category = 'Electronics';
```

If 70% of products belong to Electronics, this condition has relatively low selectivity.

An index may not be beneficial for retrieving every matching row.

However, if the query also filters by price:

```sql
SELECT *
FROM products
WHERE category = 'Electronics'
  AND price < 100;
```

The combined condition may be more selective.

### 🖆 Boolean Column

Boolean columns have only two possible values:

```sql
SELECT *
FROM users
WHERE is_active = FALSE;
```

If inactive users represent only 1% of the table, this condition may be highly selective.

A partial index can be particularly useful:

```sql
CREATE INDEX idx_users_inactive
ON users (id)
WHERE is_active = FALSE;
```

The index stores only inactive users.

### 🖆 Date Range

Consider:

```sql
SELECT *
FROM orders
WHERE created_at >= '2026-01-01'
  AND created_at < '2026-02-01';
```

The selectivity depends on how many orders were created during that month.

A date-range index may be useful:

```sql
CREATE INDEX idx_orders_created_at
ON orders (created_at);
```

A narrow date range may match a small fraction of the table.

A range covering nearly the entire table may not benefit from an index scan.

# 🗁 PostgreSQL Statistics

### 🖆 Why Statistics Matter

PostgreSQL's query planner estimates how many rows a query will return.

It uses these estimates to compare possible execution plans.

Statistics help the planner understand:

* Approximate row counts.
* Distinct values.
* Common values.
* Value distribution.
* Null fractions.
* Correlation between physical row order and column values.

These statistics are not a complete representation of the table. They are sampled and can become outdated after significant data changes.

### 🖆 ANALYZE Command

`ANALYZE` collects statistics used by the query planner.

```sql
ANALYZE users;
```

Analyze a specific column:

```sql
ANALYZE users (is_active);
```

Analyze the entire database:

```sql
ANALYZE;
```

PostgreSQL also runs automatic analysis through the autovacuum system when configured thresholds are reached.

### 🖆 Inspecting Table Statistics

The `pg_stats` view provides readable column statistics.

```sql
SELECT
    attname,
    null_frac,
    n_distinct,
    most_common_vals,
    most_common_freqs,
    correlation
FROM pg_stats
WHERE tablename = 'users';
```

Important fields:

| Field | Meaning |
| --- | --- |
| `attname` | Column name |
| `null_frac` | Fraction of NULL values |
| `n_distinct` | Estimated number of distinct values |
| `most_common_vals` | Most common values |
| `most_common_freqs` | Frequencies of common values |
| `correlation` | Correlation between logical column order and physical row order |

### 🖆 Understanding n_distinct

The `n_distinct` value has special behavior:

* A positive value represents an estimated number of distinct values.
* A negative value represents the negative fraction of table rows expected to be distinct.

For example:

```text
n_distinct = 100
```

Approximately 100 distinct values are estimated.

```text
n_distinct = -1
```

Approximately every row is estimated to have a distinct value.

```text
n_distinct = -0.5
```

Approximately half as many distinct values as table rows are estimated.

These are planner statistics, not exact constraints.

### 🖆 Most Common Values

PostgreSQL records frequent values and their estimated frequencies.

Example:

```text
most_common_vals  = {active,inactive}
most_common_freqs = {0.95,0.05}
```

This indicates that approximately:

* 95% of rows contain `active`.
* 5% of rows contain `inactive`.

The planner can use this information when estimating query selectivity.

# 🗁 How PostgreSQL Estimates Selectivity

### 🖆 Equality Conditions

For:

```sql
SELECT *
FROM users
WHERE is_active = TRUE;
```

PostgreSQL can use most-common-value statistics when available.

If a value is not in the most-common-value list, it may estimate its frequency using other statistics, including the number of distinct values.

The actual estimation method depends on the operator, data type, statistics, and available information.

### 🖆 Range Conditions

For:

```sql
SELECT *
FROM orders
WHERE total > 1000;
```

PostgreSQL can use histogram statistics to estimate the fraction of values within the requested range.

Histograms divide the sampled data distribution into ranges.

They help estimate conditions such as:

```sql
WHERE price < 100
```

```sql
WHERE created_at >= '2026-01-01'
```

### 🖆 NULL Conditions

For:

```sql
SELECT *
FROM users
WHERE phone_number IS NULL;
```

PostgreSQL can use `null_frac` to estimate the fraction of NULL values.

For example:

```text
null_frac = 0.20
```

Approximately 20% of rows contain NULL in that column.

### 🖆 Correlation Statistics

The `correlation` statistic measures how closely the logical ordering of column values matches their physical ordering in the table.

Values close to:

* `1`: Strong positive correlation.
* `-1`: Strong negative correlation.
* `0`: Little linear correlation.

High absolute correlation can make index scans more efficient for some range queries because matching heap rows may be physically clustered together.

This is different from statistical correlation between two independent columns.

# 🗁 Measuring Actual Selectivity

### 🖆 Count Matching Rows

Use `COUNT(*)` to measure the number of matching rows.

```sql
SELECT COUNT(*)
FROM users
WHERE is_active = TRUE;
```

### 🖆 Count Total Rows

```sql
SELECT COUNT(*)
FROM users;
```

### 🖆 Calculate Selectivity

```sql
SELECT
    COUNT(*) FILTER (
        WHERE is_active = TRUE
    )::NUMERIC
    /
    NULLIF(COUNT(*), 0) AS selectivity
FROM users;
```

This calculates the fraction of rows where `is_active` is true.

### 🖆 Compare Different Values

```sql
SELECT
    country,
    COUNT(*) AS total_users,
    ROUND(
        COUNT(*)::NUMERIC
        /
        NULLIF(
            SUM(COUNT(*)) OVER (),
            0
        ),
        4
    ) AS selectivity
FROM users
GROUP BY country
ORDER BY total_users DESC;
```

This reveals how frequently each country appears in the table.

For large production tables, exact `COUNT(*)` queries can be expensive. Use sampled analysis or planner statistics when an approximate distribution is sufficient.

# 🗁 Selectivity and Composite Indexes

### 🖆 Combined Selectivity

A query can filter on multiple columns.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id = 25
  AND status = 'pending';
```

The combined condition may be more selective than either condition alone.

Candidate index:

```sql
CREATE INDEX idx_orders_customer_status
ON orders (customer_id, status);
```

The index supports the combined lookup.

### 🖆 Independent Conditions

When two columns are statistically independent, their matching fractions can be approximately multiplied.

Suppose:

* `customer_id = 25` matches 0.1% of rows.
* `status = 'pending'` matches 5% of rows.

Under independence:

\[
0.001 \times 0.05 = 0.00005
\]

The combined selectivity is approximately `0.005%`.

However, real application data is often correlated.

For example, certain customers may have a much higher percentage of pending orders.

### 🖆 Correlated Columns

Suppose an orders table contains:

```text
country
city
```

The values are correlated because a city belongs to a particular country.

A query:

```sql
SELECT *
FROM customers
WHERE country = 'Bangladesh'
  AND city = 'Dhaka';
```

A planner that assumes independence may estimate the matching rows incorrectly.

PostgreSQL supports extended statistics to improve estimates for certain multi-column relationships.

### 🖆 Creating Extended Statistics

Create dependency statistics:

```sql
CREATE STATISTICS customers_country_city_stats
    (dependencies)
ON country, city
FROM customers;
```

Collect statistics:

```sql
ANALYZE customers;
```

Inspect the statistics:

```sql
SELECT *
FROM pg_stats_ext
WHERE tablename = 'customers';
```

PostgreSQL supports several kinds of extended statistics:

| Type | Purpose |
| --- | --- |
| `dependencies` | Functional or near-functional dependencies |
| `ndistinct` | Distinct counts for column combinations |
| `mcv` | Most common combinations of column values |

Example:

```sql
CREATE STATISTICS customers_country_city_stats
    (dependencies, ndistinct, mcv)
ON country, city
FROM customers;
```

Extended statistics can improve row estimates for supported query conditions. They do not automatically create indexes or solve every correlation problem.

# 🗁 Selectivity and Partial Indexes

### 🖆 Why Partial Indexes Help

A partial index can focus on a small and frequently queried subset.

Example:

```sql
CREATE INDEX idx_orders_pending_customer
ON orders (customer_id)
WHERE status = 'pending';
```

If pending orders represent only 2% of the table, the index may be substantially smaller than a full index covering all orders.

Query:

```sql
SELECT *
FROM orders
WHERE status = 'pending'
  AND customer_id = 25;
```

The query predicate implies the partial-index condition.

### 🖆 Selectivity Is Not the Only Factor

Even if a predicate is selective, the planner may choose a different plan.

Factors include:

* Table size.
* Number of matching rows.
* Row width.
* Index size.
* Heap-page locality.
* Cache availability.
* Estimated random and sequential I/O costs.
* Whether the query requires many columns.
* Whether ordering can be supplied by the index.

Index design should consider the complete query rather than selectivity in isolation.

# 🗁 Selectivity and Query Plans

### 🖆 EXPLAIN

Use `EXPLAIN` to inspect the planner's estimated row counts.

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

Example:

```text
Index Scan using idx_users_email on users
  (cost=0.42..8.44 rows=1 width=120)
  Index Cond: (email = 'alex@example.com')
```

The `rows` value is the estimated number of output rows for that plan node.

### 🖆 EXPLAIN ANALYZE

Use:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

This executes the query and reports actual measurements.

Example:

```text
Index Scan using idx_users_email on users
  (cost=0.42..8.44 rows=1 width=120)
  (actual time=0.035..0.036 rows=1 loops=1)
```

Compare:

* Estimated rows.
* Actual rows.
* Estimated cost.
* Actual execution time.
* Buffer activity.

### 🖆 Finding Estimation Errors

Suppose PostgreSQL estimates:

```text
rows=10
```

But the actual result is:

```text
actual rows=50000
```

This is a substantial estimation error.

Possible reasons:

* Outdated statistics.
* Skewed data distribution.
* Correlated columns.
* Insufficient statistics targets.
* Complex expressions or predicates.
* Parameter-sensitive query behavior.

Investigate statistics and query structure before forcing a particular index.

# 🗁 Improving Statistics Quality

### 🖆 Increasing the Statistics Target

PostgreSQL uses a configurable statistics target to determine the amount of detail collected for many column statistics.

Example:

```sql
ALTER TABLE users
ALTER COLUMN country
SET STATISTICS 500;
```

Then:

```sql
ANALYZE users;
```

A higher target can improve estimates for skewed distributions and columns with many distinct values.

Trade-offs:

* More analysis work.
* More statistics storage.
* Potentially longer planning time in some cases.

Do not increase statistics targets indiscriminately.

### 🖆 Checking the Current Statistics Target

```sql
SELECT
    attname,
    attstattarget
FROM pg_attribute
WHERE attrelid = 'users'::regclass
  AND attnum > 0
  AND NOT attisdropped;
```

A value of `-1` means the column uses the default statistics target.

### 🖆 Manual ANALYZE

After large data changes:

```sql
ANALYZE users;
```

For a specific column:

```sql
ANALYZE users (country);
```

This helps the planner use more representative statistics.

# 🗁 Common Selectivity Mistakes

### 🖆 Assuming High Cardinality Always Means High Selectivity

**Problem:** A column has many distinct values, so developers assume every lookup is selective.

**Solution:** Examine the frequency of the actual values being queried.

### 🖆 Assuming Boolean Columns Should Never Be Indexed

**Problem:** Developers avoid indexing Boolean columns because they have only two possible values.

**Solution:** Consider the data distribution. A rare Boolean value may benefit from a partial index.

### 🖆 Ignoring Data Skew

**Problem:** A few values occur much more frequently than others.

**Solution:** Inspect most-common-value statistics and measure actual distributions.

### 🖆 Assuming Independent Columns

**Problem:** The planner's estimates are inaccurate because multiple conditions are correlated.

**Solution:** Consider extended statistics and appropriate composite indexes.

### 🖆 Creating Indexes Without Measuring

**Problem:** Indexes are added based only on assumptions about selectivity.

**Solution:** Compare execution plans and representative workloads.

### 🖆 Treating Selectivity as a Fixed Threshold

**Problem:** Developers assume an index should be used whenever a condition matches fewer than a specific percentage of rows.

**Solution:** Understand that PostgreSQL uses a cost-based planner. There is no universal selectivity threshold.

# 🗁 Best Practices

* Measure the fraction of rows matching important query conditions.
* Understand both column cardinality and value distribution.
* Inspect `pg_stats` when investigating planner estimates.
* Run `ANALYZE` after significant data changes.
* Use `EXPLAIN (ANALYZE, BUFFERS)` to compare estimates and actual behavior.
* Consider partial indexes for frequently queried subsets.
* Design composite indexes around complete query patterns.
* Use extended statistics when correlated columns produce poor estimates.
* Increase statistics targets selectively for skewed or high-cardinality columns.
* Do not assume low-cardinality columns are never useful index candidates.
* Do not create indexes based on selectivity alone.
* Consider read performance, write overhead, storage, and query frequency together.

# 🗁 Practical Exercises

### 🖆 Exercise: Analyze Column Cardinality

Create a users table with:

* `id`
* `email`
* `country`
* `is_active`
* `account_type`

Insert at least 100,000 records.

Tasks:

* Calculate the distinct-value count for each column.
* Measure the frequency of each country.
* Measure the percentage of active users.
* Calculate selectivity for several conditions.
* Compare cardinality with selectivity.
* Explain why they are different.

### 🖆 Exercise: Compare Index Performance

Create a table containing at least 500,000 records.

Create indexes on:

* A unique email column.
* A Boolean status column.
* A country column.

Tasks:

* Query a unique email.
* Query a common Boolean value.
* Query a rare Boolean value.
* Query a common country.
* Query a rare country.
* Inspect each execution plan.
* Compare estimated and actual row counts.
* Explain when PostgreSQL chooses an index scan or sequential scan.

### 🖆 Exercise: Extended Statistics

Create a customers table containing:

* `country`
* `city`
* `customer_type`

Insert data where city and country are strongly correlated.

Tasks:

* Run `ANALYZE`.
* Inspect query estimates for combined country and city filters.
* Create extended dependency statistics.
* Analyze the table again.
* Compare estimated and actual row counts.
* Explain whether the additional statistics improved the estimates.

# 🗁 Knowledge Check

### 🖆 Questions

**What does selectivity measure?**

* The fraction of rows matching a condition.
* The number of indexes on a table.
* The size of a database.
* The number of database connections.

**What does high cardinality mean?**

* A column has many distinct values.
* A column contains many NULL values.
* A table contains many indexes.
* A column has only two possible values.

**Which condition is generally more selective?**

* A query matching one row out of one million.
* A query matching 900,000 rows out of one million.
* Both conditions have identical selectivity.
* Neither condition has selectivity.

**Which PostgreSQL command collects planner statistics?**

* `VACUUM FULL`
* `ANALYZE`
* `DROP INDEX`
* `TRUNCATE`

**What does `n_distinct` represent in `pg_stats`?**

* An estimate of the number of distinct values or their fraction relative to table rows.
* The number of indexes on a column.
* The number of NULL values only.
* The number of table partitions.

**Why can a low-cardinality column still benefit from an index?**

* A particular value may be rare or a partial index may target a small subset.
* Every low-cardinality column automatically requires an index.
* PostgreSQL ignores Boolean values.
* Indexes do not depend on data distribution.

### 🖆 Answers

* The fraction of rows matching a condition.
* A column has many distinct values.
* A query matching one row out of one million.
* `ANALYZE`.
* An estimate of the number of distinct values or their fraction relative to table rows.
* A particular value may be rare or a partial index may target a small subset.

# 🗁 Key Takeaways

* Selectivity measures the fraction of table rows matching a condition.
* Highly selective conditions match a small fraction of rows.
* Cardinality measures the number of distinct values.
* Cardinality and selectivity are related but not interchangeable.
* Data distribution and skew affect selectivity.
* PostgreSQL uses statistics to estimate query result sizes.
* `ANALYZE` collects planner statistics.
* `pg_stats` exposes useful information about column distributions.
* Composite conditions can be affected by correlations between columns.
* Extended statistics help PostgreSQL estimate certain multi-column conditions.
* Partial indexes can efficiently target selective subsets.
* The query planner chooses plans based on estimated costs, not a fixed selectivity threshold.
* Actual execution plans and workload measurements should guide index design.

# 🗁 Further Reading

* PostgreSQL Documentation — Planner Statistics: <https://www.postgresql.org/docs/current/planner-stats.html>
* PostgreSQL Documentation — Statistics Views: <https://www.postgresql.org/docs/current/view-pg-stats.html>
* PostgreSQL Documentation — ANALYZE: <https://www.postgresql.org/docs/current/sql-analyze.html>
* PostgreSQL Documentation — Extended Statistics: <https://www.postgresql.org/docs/current/planner-stats.html#PLANNER-STATS-EXTENDED>
* PostgreSQL Documentation — Using EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* PostgreSQL Documentation — Indexes: <https://www.postgresql.org/docs/current/indexes.html>
