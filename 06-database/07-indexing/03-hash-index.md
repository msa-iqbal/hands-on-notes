# Hash Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What a hash index is and how it works.
* How PostgreSQL organizes hash index entries.
* Why hash indexes are designed for equality comparisons.
* How hash indexes differ from B-tree indexes.
* How to create, inspect, and remove hash indexes.
* How hash indexes handle collisions and bucket management.
* When hash indexes may be useful.
* Why B-tree is often preferable for general-purpose indexing.

# 🗁 Introduction to Hash Indexes

### 🖆 What Is a Hash Index?

A hash index is a database index that uses a hash function to map indexed values to locations in an index structure.

A hash function transforms an input value into a hash value, which helps identify the bucket where the corresponding index entry is stored.

For example, consider a users table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

Suppose an application frequently searches for a user by username:

```sql
SELECT *
FROM users
WHERE username = 'alex';
```

A hash index can support this equality lookup.

Create the index:

```sql
CREATE INDEX idx_users_username_hash
ON users USING HASH (username);
```

The hash index helps PostgreSQL locate entries associated with the searched value.

### 🖆 How a Hash Function Works

A hash function accepts an input and produces a hash value.

Conceptually:

```text
Input Value
     |
     v
Hash Function
     |
     v
Hash Value
     |
     v
Bucket Location
     |
     v
Matching Index Entries
```

For illustration, imagine a simplified hash function:

```text
hash("alex")  ->  120
hash("sarah") ->  245
hash("john")  ->  310
```

The resulting values help determine where entries are stored.

These numbers are illustrative. PostgreSQL uses its own type-specific hash support functions and internal bucket-management mechanisms.

### 🖆 Why Use Hash Indexes?

Hash indexes are designed for equality comparisons.

They are useful when the workload frequently performs operations such as:

```sql
SELECT *
FROM users
WHERE username = 'alex';
```

They are not designed to provide ordered values or support ordinary range searches.

# 🗁 Internal Structure of Hash Indexes

### 🖆 Buckets

A hash index organizes entries into buckets.

A bucket is a logical storage location that contains index entries associated with particular hash values.

Simplified representation:

```text
                  Hash Index
                      |
                Hash Function
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Bucket 0    Bucket 1    Bucket 2
          |           |           |
       Entries     Entries     Entries
```

The hash function determines the bucket associated with a value.

### 🖆 Hash Collisions

A hash collision occurs when different input values produce the same hash value.

For example:

```text
hash("alex")  ->  120
hash("sam")   ->  120
```

Both values map to the same hash value in this simplified example.

A collision does not mean that the values are equal.

PostgreSQL must still verify the original indexed value when checking matching rows.

This preserves correctness even when multiple values share a hash value.

### 🖆 Overflow Pages

A bucket may require additional storage when it contains more entries than fit in its primary page.

PostgreSQL hash indexes use overflow pages to accommodate additional entries.

Conceptually:

```text
Bucket
  |
  v
Primary Page
  |
  v
Overflow Page
  |
  v
Additional Entries
```

PostgreSQL manages bucket splitting and related structural operations as the index grows.

### 🖆 Hash Values and Original Values

PostgreSQL hash indexes store hash values and tuple identifiers rather than storing complete copies of the original indexed values as B-tree leaf entries do.

Because different values can have the same hash value, PostgreSQL must recheck the original table value when necessary.

This is why hash index scans can include a filter condition after locating candidate entries.

# 🗁 Hash Index in PostgreSQL

### 🖆 Creating a Hash Index

General syntax:

```sql
CREATE INDEX index_name
ON table_name USING HASH (column_name);
```

Example:

```sql
CREATE INDEX idx_users_email_hash
ON users USING HASH (email);
```

This creates a hash index on the `email` column.

### 🖆 Querying an Indexed Column

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

PostgreSQL may use the hash index if the planner estimates that doing so is beneficial.

### 🖆 Using Hash Indexes with Multiple Values

```sql
SELECT *
FROM users
WHERE username IN ('alex', 'sarah', 'john');
```

PostgreSQL may use the hash index for suitable equality conditions.

The actual plan depends on table statistics, the number of matching rows, and estimated execution costs.

### 🖆 Creating a Hash Index Concurrently

PostgreSQL supports concurrent hash index creation:

```sql
CREATE INDEX CONCURRENTLY idx_users_email_hash
ON users USING HASH (email);
```

This operation cannot run inside a transaction block.

Concurrent index creation involves additional work and can take longer than a standard index build.

# 🗁 Equality Comparisons

### 🖆 Equality Operator

The primary use case for a hash index is equality comparison.

```sql
SELECT *
FROM employees
WHERE employee_code = 'EMP-1001';
```

Potential index:

```sql
CREATE INDEX idx_employees_code_hash
ON employees USING HASH (employee_code);
```

### 🖆 Equality with Numeric Values

```sql
CREATE INDEX idx_products_sku_hash
ON products USING HASH (sku);
```

Query:

```sql
SELECT *
FROM products
WHERE sku = 10025;
```

### 🖆 Equality with Text Values

```sql
CREATE INDEX idx_users_username_hash
ON users USING HASH (username);
```

Query:

```sql
SELECT *
FROM users
WHERE username = 'alex';
```

The data type must have suitable hash support, and the query must use an operator supported by the index operator class.

# 🗁 Operations Hash Indexes Do Not Support

### 🖆 Range Comparisons

Hash indexes do not support ordered range searches.

Example:

```sql
SELECT *
FROM products
WHERE price BETWEEN 100 AND 500;
```

A hash index on `price` cannot provide the required range lookup.

A B-tree index is more appropriate:

```sql
CREATE INDEX idx_products_price
ON products USING BTREE (price);
```

### 🖆 Greater-Than and Less-Than Searches

Hash indexes do not provide the ordered access needed for comparisons such as:

```sql
SELECT *
FROM products
WHERE price > 500;
```

Similarly:

```sql
SELECT *
FROM products
WHERE price < 100;
```

Use B-tree indexes for these common ordered comparisons.

### 🖆 Sorting

Hash indexes do not maintain entries in sorted order.

Therefore, they cannot provide the ordering required by:

```sql
SELECT *
FROM products
ORDER BY price;
```

A B-tree index can support this query when its ordering is compatible with the requested order.

### 🖆 Prefix and Pattern Searches

Hash indexes are not suitable for prefix searches:

```sql
SELECT *
FROM users
WHERE username LIKE 'alex%';
```

They also do not provide arbitrary substring searching:

```sql
SELECT *
FROM users
WHERE username LIKE '%alex%';
```

Choose an appropriate B-tree operator class, trigram index, or full-text search index depending on the search requirement.

# 🗁 Hash Index vs B-tree Index

### 🖆 Main Differences

| Feature | Hash Index | B-tree Index |
| --- | --- | --- |
| Internal structure | Hash-based buckets | Balanced tree |
| Equality searches | Supported | Supported |
| Range searches | Not supported | Supported |
| Sorting | Not supported | Supported |
| Ordered retrieval | Not supported | Supported |
| Prefix searches | Not supported as an ordered lookup | Supported in suitable cases |
| Unique constraints | Not supported as a unique hash index | Supported |
| General-purpose use | Limited | Broad |
| Default PostgreSQL index | No | Yes |

### 🖆 Choosing Between Hash and B-tree

Consider this query:

```sql
SELECT *
FROM users
WHERE email = 'alex@example.com';
```

Both hash and B-tree indexes can support equality lookup.

However, consider another query:

```sql
SELECT *
FROM users
WHERE email BETWEEN 'a@example.com' AND 'm@example.com';
```

A B-tree index supports ordered range comparisons, while a hash index does not.

B-tree is therefore more flexible for general-purpose indexing.

### 🖆 Is Hash Always Faster for Equality?

No.

A hash index is not automatically faster than a B-tree index for equality queries.

Performance depends on factors such as:

* Data distribution.
* Table size.
* Index size.
* Cache behavior.
* Hash collisions.
* Query selectivity.
* PostgreSQL version and implementation.
* Overall workload.

Choose an index based on measured performance rather than assuming that its name guarantees better speed.

# 🗁 Creating a Practical Hash Index

### 🖆 Create a Sample Table

```sql
CREATE TABLE application_users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    account_status VARCHAR(30) NOT NULL
);
```

### 🖆 Insert Sample Data

```sql
INSERT INTO application_users (
    username,
    email,
    account_status
)
SELECT
    'user' || number,
    'user' || number || '@example.com',
    CASE
        WHEN number % 2 = 0 THEN 'active'
        ELSE 'inactive'
    END
FROM generate_series(1, 100000) AS number;
```

### 🖆 Create a Hash Index

```sql
CREATE INDEX idx_application_users_username_hash
ON application_users USING HASH (username);
```

### 🖆 Update Table Statistics

```sql
ANALYZE application_users;
```

This collects statistics that help PostgreSQL estimate query costs.

### 🖆 Execute an Equality Query

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM application_users
WHERE username = 'user50000';
```

Inspect whether PostgreSQL chooses the hash index.

Possible plan:

```text
Index Scan using idx_application_users_username_hash
  on application_users
  Index Cond: (username = 'user50000')
```

The actual execution plan may differ.

### 🖆 Compare with a B-tree Index

Create another table or remove the hash index before testing an alternative index.

For example:

```sql
DROP INDEX idx_application_users_username_hash;

CREATE INDEX idx_application_users_username_btree
ON application_users USING BTREE (username);
```

Run the same query:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM application_users
WHERE username = 'user50000';
```

Compare:

* Execution time.
* Estimated and actual rows.
* Buffer hits and reads.
* Index size.
* Write overhead in a representative workload.

Avoid drawing conclusions from a single execution. Repeat measurements under comparable conditions.

# 🗁 Inspecting Hash Indexes

### 🖆 List Hash Indexes

PostgreSQL catalogs can identify index access methods.

```sql
SELECT
    index_class.relname AS index_name,
    table_class.relname AS table_name,
    access_method.amname AS index_type
FROM pg_class AS index_class
JOIN pg_index AS index_info
    ON index_info.indexrelid = index_class.oid
JOIN pg_class AS table_class
    ON table_class.oid = index_info.indrelid
JOIN pg_am AS access_method
    ON access_method.oid = index_class.relam
WHERE index_class.relkind = 'i'
  AND access_method.amname = 'hash'
ORDER BY table_class.relname, index_class.relname;
```

### 🖆 Inspect Index Definitions

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;
```

### 🖆 Inspect Index Sizes

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY pg_relation_size(indexrelid) DESC;
```

### 🖆 Inspect Index Usage

```sql
SELECT
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC;
```

These statistics provide useful operational information but should be interpreted alongside constraints and application query patterns.

# 🗁 Hash Index Maintenance

### 🖆 Rebuild a Hash Index

PostgreSQL supports rebuilding an index using `REINDEX`.

```sql
REINDEX INDEX idx_application_users_username_hash;
```

For production environments, concurrent rebuilding may be appropriate:

```sql
REINDEX INDEX CONCURRENTLY
idx_application_users_username_hash;
```

Concurrent reindexing has additional operational requirements and cannot run inside a transaction block.

### 🖆 Remove a Hash Index

```sql
DROP INDEX idx_application_users_username_hash;
```

For production environments where ordinary writes should continue:

```sql
DROP INDEX CONCURRENTLY
idx_application_users_username_hash;
```

Concurrent removal cannot run inside a transaction block.

### 🖆 Hash Index Splitting

PostgreSQL dynamically manages hash index buckets as the index grows.

When a bucket becomes too full, PostgreSQL can split it and redistribute entries.

This helps the hash index accommodate increasing numbers of records.

The process is managed internally; application developers do not manually select bucket locations.

# 🗁 Advantages and Limitations

### 🖆 Advantages

* Designed specifically for equality comparisons.
* Provides a dedicated hash-based access method.
* Supports common equality operators when suitable hash support exists.
* Can be useful for workloads dominated by equality lookups.
* PostgreSQL manages bucket growth and splitting automatically.

### 🖆 Limitations

* Does not support range searches.
* Does not provide sorted index output.
* Does not support ordinary ordered pagination.
* Cannot be used to enforce uniqueness as a unique hash index.
* Requires additional storage.
* Adds write-maintenance overhead.
* Is not automatically faster than B-tree.
* Has a narrower set of use cases than B-tree.

# 🗁 Best Practices

* Use hash indexes only when the workload justifies them.
* Prefer B-tree as the general-purpose default.
* Use hash indexes for appropriate equality comparisons.
* Do not use hash indexes for range conditions.
* Do not expect hash indexes to provide sorted results.
* Compare hash and B-tree performance using representative data.
* Inspect execution plans with `EXPLAIN (ANALYZE, BUFFERS)`.
* Monitor index size and usage statistics.
* Avoid maintaining multiple indexes without a measurable benefit.
* Consider write performance and storage requirements before adding indexes.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Hash Index

Create a table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    employee_code VARCHAR(50) NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(12, 2)
);
```

Insert sample records:

```sql
INSERT INTO employees (
    employee_code,
    department,
    salary
)
SELECT
    'EMP-' || number,
    CASE
        WHEN number % 3 = 0 THEN 'Engineering'
        WHEN number % 3 = 1 THEN 'Finance'
        ELSE 'HR'
    END,
    30000 + (number % 70000)
FROM generate_series(1, 100000) AS number;
```

Complete these tasks:

* Create a hash index on `employee_code`.
* Run an equality query using `employee_code`.
* Inspect its execution plan.
* Create a B-tree index on the same column after removing the hash index.
* Compare both execution plans.
* Inspect index sizes.
* Compare the results using repeated measurements.

### 🖆 Exercise: Identify Supported Operations

For each query, decide whether a hash index is an appropriate access method:

```sql
SELECT *
FROM employees
WHERE employee_code = 'EMP-1000';
```

```sql
SELECT *
FROM employees
WHERE employee_code > 'EMP-1000';
```

```sql
SELECT *
FROM employees
ORDER BY employee_code;
```

```sql
SELECT *
FROM employees
WHERE employee_code IN ('EMP-1000', 'EMP-2000');
```

Explain why each query may or may not benefit from a hash index.

# 🗁 Knowledge Check

### 🖆 Questions

**What is the primary purpose of a hash index?**

* Equality-based lookup.
* Range-based sorting.
* Full-text indexing.
* Table partitioning.

**What is a hash collision?**

* Two different values producing the same hash value.
* A deleted database row.
* A failed transaction.
* A missing table index.

**Which operation is not supported by a hash index?**

* Equality comparison.
* Equality lookup with `IN`.
* Ordered range retrieval.
* Hash-based lookup.

**Which index is PostgreSQL's default?**

* Hash.
* B-tree.
* GIN.
* BRIN.

**Does a hash index automatically outperform B-tree for equality queries?**

* Yes.
* No, performance depends on the workload and execution costs.
* Only for text columns.
* Only for primary keys.

### 🖆 Answers

* Equality-based lookup.
* Two different values producing the same hash value.
* Ordered range retrieval.
* B-tree.
* No, performance depends on the workload and execution costs.

# 🗁 Key Takeaways

* A hash index uses a hash function to organize indexed entries into buckets.
* Hash indexes are designed for equality comparisons.
* Hash collisions are handled without compromising comparison correctness.
* PostgreSQL manages bucket growth and splitting internally.
* Hash indexes do not support range searches or ordered retrieval.
* B-tree indexes are more versatile for general-purpose workloads.
* Hash indexes are not automatically faster than B-tree indexes.
* Execution plans and representative performance measurements should guide index selection.

# 🗁 Further Reading

* PostgreSQL Documentation — Hash Indexes: <https://www.postgresql.org/docs/current/hash-index.html>
* PostgreSQL Documentation — Index Types: <https://www.postgresql.org/docs/current/indexes-types.html>
* PostgreSQL Documentation — CREATE INDEX: <https://www.postgresql.org/docs/current/sql-createindex.html>
* PostgreSQL Documentation — REINDEX: <https://www.postgresql.org/docs/current/sql-reindex.html>
* PostgreSQL Documentation — EXPLAIN: <https://www.postgresql.org/docs/current/sql-explain.html>
