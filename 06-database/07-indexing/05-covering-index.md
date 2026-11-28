# Covering Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What a covering index is and how it improves query performance.
* The relationship between covering indexes and index-only scans.
* How PostgreSQL's `INCLUDE` clause works.
* The difference between index key columns and included columns.
* How to design covering indexes for common application queries.
* How PostgreSQL's visibility map affects index-only scans.
* How to inspect index-only scan execution plans.
* The storage and write-performance trade-offs of covering indexes.

# 🗁 Introduction to Covering Indexes

### 🖆 What Is a Covering Index?

A covering index is an index that contains all the column values required by a particular query.

When an index contains the values needed to satisfy both the query's search conditions and its output requirements, PostgreSQL may execute the query using an index-only scan.

This can reduce or eliminate the need to retrieve corresponding rows from the table's heap.

Consider this table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(12, 2)
);
```

Suppose an application frequently executes:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

A regular index on `email` provides a lookup path:

```sql
CREATE INDEX idx_employees_email
ON employees (email);
```

However, the index does not contain `name`.

PostgreSQL may need to visit the table heap to retrieve the missing column.

A covering index can include both values:

```sql
CREATE INDEX idx_employees_email_covering
ON employees (email)
INCLUDE (name);
```

The index contains:

* `email` as an index key.
* `name` as an included column.

PostgreSQL can potentially retrieve both values from the index.

### 🖆 Why Covering Indexes Matter

A conventional index scan may involve two structures:

```text
             SQL Query
                 |
                 v
             Index Scan
                 |
                 v
          Find Matching Entry
                 |
                 v
          Access Table Heap
                 |
                 v
          Retrieve Missing Data
                 |
                 v
             Return Rows
```

An index-only scan can avoid ordinary heap access when visibility information permits:

```text
             SQL Query
                 |
                 v
          Index-Only Scan
                 |
                 v
          Read Required Values
                 |
                 v
          Check Visibility Map
                 |
                 v
             Return Rows
```

The potential benefit is fewer heap-page accesses, particularly for frequently executed queries.

# 🗁 Understanding Index-Only Scans

### 🖆 What Is an Index-Only Scan?

An index-only scan is a PostgreSQL execution method that retrieves the required query values from an index rather than retrieving every result row from the table heap.

For this to be possible:

* The selected index must support index-only scans.
* The index must contain all required columns.
* The query conditions must be compatible with the index.
* PostgreSQL must be able to establish row visibility.

B-tree indexes support index-only scans.

Some other PostgreSQL index access methods can also support index-only scans when their operator classes provide the necessary functionality.

### 🖆 Regular Index Scan

Consider:

```sql
CREATE INDEX idx_employees_email
ON employees (email);
```

Query:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

The index contains `email`, but not `name`.

PostgreSQL generally needs to access the heap to retrieve `name`.

A simplified plan:

```text
Index Scan using idx_employees_email
  Index Cond: (email = 'alex@example.com')
```

### 🖆 Index-Only Scan

Create a covering index:

```sql
CREATE INDEX idx_employees_email_name
ON employees (email)
INCLUDE (name);
```

Run the query:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

PostgreSQL may select:

```text
Index Only Scan using idx_employees_email_name
  Index Cond: (email = 'alex@example.com')
```

The actual plan depends on statistics, visibility information, table size, and estimated execution costs.

# 🗁 PostgreSQL INCLUDE Clause

### 🖆 What Is INCLUDE?

PostgreSQL supports the `INCLUDE` clause when creating indexes.

It allows additional columns to be stored in the index without making them part of the index's search key.

General syntax:

```sql
CREATE INDEX index_name
ON table_name (key_column)
INCLUDE (included_column);
```

Example:

```sql
CREATE INDEX idx_employees_email_name
ON employees (email)
INCLUDE (name);
```

The index can use `email` to locate entries and return `name` without requiring the name column to participate in index ordering.

### 🖆 Key Columns

Key columns determine the index's ordering and search structure.

Example:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (
    customer_id,
    created_at
);
```

Both columns are key columns.

They can participate in index navigation and ordering.

### 🖆 Included Columns

Included columns are stored as additional payload in the index.

Example:

```sql
CREATE INDEX idx_orders_customer_created_covering
ON orders (customer_id, created_at)
INCLUDE (status, total);
```

Here:

| Column | Role |
| --- | --- |
| `customer_id` | Key |
| `created_at` | Key |
| `status` | Included |
| `total` | Included |

The included columns can provide values for an index-only scan, but they do not participate in the B-tree search ordering.

### 🖆 Key Columns vs Included Columns

| Feature | Key Columns | Included Columns |
| --- | --- | --- |
| Participate in index ordering | Yes | No |
| Support index navigation | Yes | No |
| Can be returned by an index-only scan | Yes | Yes |
| Can be used as index search conditions | Yes | Not as search keys |
| Increase index storage | Yes | Yes |
| Enforce uniqueness in a unique index | Yes | No |

An included column is useful when the query needs the value but does not need it to define index ordering or uniqueness.

# 🗁 Designing Covering Indexes

### 🖆 Covering an Equality Query

Consider:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

Create:

```sql
CREATE INDEX idx_employees_email_covering
ON employees (email)
INCLUDE (name);
```

The index supports the email lookup and contains the requested name.

### 🖆 Covering a Multi-Column Query

Consider an orders table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Application query:

```sql
SELECT
    customer_id,
    status,
    total
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 20;
```

Candidate covering index:

```sql
CREATE INDEX idx_orders_customer_created_covering
ON orders (
    customer_id,
    created_at DESC
)
INCLUDE (
    status,
    total
);
```

This index:

* Uses `customer_id` to locate the customer’s orders.
* Uses `created_at DESC` to provide the required ordering.
* Includes `status` and `total` for the result.

PostgreSQL may use an index-only scan if visibility information permits.

### 🖆 Covering a Reporting Query

Consider:

```sql
SELECT
    department,
    COUNT(*)
FROM employees
WHERE department IS NOT NULL
GROUP BY department;
```

A suitable index could contain the required column:

```sql
CREATE INDEX idx_employees_department_covering
ON employees (department);
```

This index already contains the only referenced column.

Whether PostgreSQL chooses an index-only scan depends on the estimated cost and visibility information. A sequential scan may still be faster.

# 🗁 Visibility Map and Heap Fetches

### 🖆 Why Index-Only Scans May Access the Heap

PostgreSQL uses MVCC (Multi-Version Concurrency Control) to manage concurrent transactions and row visibility.

An index entry does not independently contain all information needed to determine whether its corresponding table tuple is visible to the current transaction.

PostgreSQL therefore maintains a visibility map for heap pages.

The visibility map records whether all tuples on a heap page are visible to all transactions.

When a heap page is marked all-visible, PostgreSQL can often avoid visiting that page to verify tuple visibility.

When the visibility information is insufficient, PostgreSQL may need to access the heap.

### 🖆 Heap Fetches

Consider this execution plan:

```text
Index Only Scan using idx_employees_email_covering
  Index Cond: (email = 'alex@example.com')
  Heap Fetches: 0
```

`Heap Fetches: 0` means PostgreSQL did not need heap visibility checks for the returned index entries.

Another plan might show:

```text
Index Only Scan using idx_employees_email_covering
  Index Cond: (email = 'alex@example.com')
  Heap Fetches: 150
```

The index-only scan still occurred, but PostgreSQL visited heap tuples to verify visibility.

### 🖆 VACUUM and Visibility Information

PostgreSQL's `VACUUM` process helps maintain visibility-map information.

Example:

```sql
VACUUM ANALYZE employees;
```

This can improve the opportunity for index-only scans when dead tuples have been cleaned up and pages qualify as all-visible.

However, running `VACUUM` does not guarantee that every page becomes all-visible.

Frequently updated tables may have fewer all-visible pages than relatively static tables.

# 🗁 Inspecting Index-Only Scans

### 🖆 Create a Sample Table

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    name VARCHAR(150) NOT NULL,
    city VARCHAR(100),
    account_status VARCHAR(30)
);
```

### 🖆 Insert Sample Data

```sql
INSERT INTO customers (
    email,
    name,
    city,
    account_status
)
SELECT
    'customer' || number || '@example.com',
    'Customer ' || number,
    CASE
        WHEN number % 3 = 0 THEN 'Dhaka'
        WHEN number % 3 = 1 THEN 'Chattogram'
        ELSE 'Sylhet'
    END,
    CASE
        WHEN number % 2 = 0 THEN 'active'
        ELSE 'inactive'
    END
FROM generate_series(1, 100000) AS number;
```

### 🖆 Create a Regular Index

```sql
CREATE INDEX idx_customers_email
ON customers (email);
```

### 🖆 Inspect the Regular Index Scan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT email, name
FROM customers
WHERE email = 'customer50000@example.com';
```

The index does not contain `name`, so a heap access may be necessary.

### 🖆 Create a Covering Index

```sql
CREATE INDEX idx_customers_email_covering
ON customers (email)
INCLUDE (name);
```

For a clean comparison, consider using a separate test table or removing the original index so that the planner has an unambiguous candidate.

### 🖆 Update Statistics

```sql
ANALYZE customers;
```

### 🖆 Inspect the Index-Only Scan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT email, name
FROM customers
WHERE email = 'customer50000@example.com';
```

Inspect whether the plan contains:

```text
Index Only Scan
```

Also examine:

* Heap Fetches.
* Shared buffer hits.
* Shared buffer reads.
* Actual execution time.
* Estimated and actual rows.

### 🖆 Improve Visibility Information

For a controlled test:

```sql
VACUUM (ANALYZE) customers;
```

Run the query plan again:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT email, name
FROM customers
WHERE email = 'customer50000@example.com';
```

Compare heap fetches before and after vacuuming.

Results depend on table activity, transaction visibility, and page state.

# 🗁 Covering Indexes and Performance

### 🖆 Reducing Heap Access

A covering index can reduce heap-page access when all required values are available in the index and visibility information allows an index-only scan.

This can be especially useful for read-heavy workloads.

### 🖆 Improving Reporting Queries

Reporting queries frequently retrieve a limited set of columns from large tables.

A covering index can sometimes provide those values directly.

Example:

```sql
SELECT
    customer_id,
    total,
    created_at
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC;
```

Candidate:

```sql
CREATE INDEX idx_orders_customer_created_covering
ON orders (customer_id, created_at DESC)
INCLUDE (total);
```

### 🖆 Reducing Random I/O

Avoiding heap access can reduce random page reads.

This is particularly relevant when matching rows are spread across many heap pages.

The benefit depends on cache state, table organization, index size, and query selectivity.

### 🖆 Covering Indexes Are Not Always Faster

A covering index may be less beneficial when:

* The query returns a large percentage of table rows.
* The table changes frequently.
* Visibility-map coverage is low.
* Included columns make the index excessively large.
* The planner estimates that a sequential scan is cheaper.

Always compare execution plans and representative measurements.

# 🗁 Storage and Write-Performance Trade-Offs

### 🖆 Larger Index Size

Included columns increase index storage.

For example:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);
```

is generally smaller than:

```sql
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id)
INCLUDE (status, total, created_at);
```

The second index stores additional values.

### 🖆 Increased Write Overhead

Changes to included columns may require index maintenance.

Consider:

```sql
UPDATE orders
SET total = 500
WHERE id = 100;
```

If `total` is included in an index, PostgreSQL must account for the changed indexed payload.

This can increase write work and may affect HOT-update opportunities.

### 🖆 Avoid Including Every Column

A common mistake is creating a covering index that includes nearly every table column.

For example:

```sql
CREATE INDEX idx_orders_everything
ON orders (customer_id)
INCLUDE (
    status,
    total,
    created_at,
    shipping_address,
    payment_reference
);
```

Such an index may become large and expensive to maintain.

Include only the additional columns that provide a measurable benefit for important queries.

### 🖆 Index Tuple Size Restrictions

PostgreSQL indexes have practical tuple-size limits.

Adding large included values can cause index creation or modification failures when index tuples become too large.

Avoid including large text, JSON, binary, or other wide values without a clear performance justification.

# 🗁 Covering Index vs Composite Index

### 🖆 Composite Index

A composite index contains multiple key columns.

```sql
CREATE INDEX idx_orders_customer_status
ON orders (
    customer_id,
    status
);
```

Both columns participate in index ordering and navigation.

### 🖆 Covering Index

A covering index may contain one or more key columns and additional included columns.

```sql
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id)
INCLUDE (status, total);
```

Here:

* `customer_id` is a key column.
* `status` and `total` are included columns.

### 🖆 Comparison

| Feature | Composite Index | Covering Index |
| --- | --- | --- |
| Multiple key columns | Yes | Optional |
| Additional included columns | Optional | Common |
| Included columns affect ordering | Not applicable | No |
| Can support index-only scans | Yes, if all required values are present | Yes, if all required values are present |
| Main design objective | Multi-column search and ordering | Avoid missing-column heap access |

A composite index and a covering index are not mutually exclusive. A single index can serve both purposes.

# 🗁 Common Covering Index Mistakes

### 🖆 Missing a Required Column

**Problem:** The query selects a column that is absent from the index.

**Solution:** Include the required column when the expected benefit justifies the additional storage.

### 🖆 Including Too Many Columns

**Problem:** The index becomes unnecessarily large.

**Solution:** Include only columns required by important queries.

### 🖆 Assuming Index-Only Means Zero Heap Access

**Problem:** Developers expect an index-only scan to always avoid heap fetches.

**Solution:** Understand MVCC visibility and the visibility map.

### 🖆 Ignoring Write Workloads

**Problem:** The index improves reads but increases update and insertion costs.

**Solution:** Evaluate read and write performance together.

### 🖆 Ignoring Existing Indexes

**Problem:** A new covering index duplicates an existing composite or unique index.

**Solution:** Inspect existing index definitions before adding another index.

### 🖆 Assuming the Planner Must Use the Index

**Problem:** Developers expect PostgreSQL to select the covering index for every matching query.

**Solution:** Inspect the actual execution plan. A sequential scan may still be cheaper.

# 🗁 Best Practices

* Design covering indexes around frequently executed queries.
* Use key columns for filtering and ordering.
* Use `INCLUDE` for additional output columns that do not need to participate in index ordering.
* Prefer narrow indexes when possible.
* Consider the visibility map and table update frequency.
* Inspect `Heap Fetches` in index-only scan plans.
* Use `VACUUM` and analyze table statistics appropriately.
* Measure index storage and write overhead.
* Avoid including large or unnecessary columns.
* Compare performance using `EXPLAIN (ANALYZE, BUFFERS)`.
* Keep the number of indexes aligned with actual workload requirements.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Covering Index

Create a table:

```sql
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    payment_reference VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample data:

```sql
INSERT INTO payments (
    customer_id,
    payment_reference,
    status,
    amount,
    created_at
)
SELECT
    number % 1000,
    'PAY-' || number,
    CASE
        WHEN number % 2 = 0 THEN 'completed'
        ELSE 'pending'
    END,
    (number % 100000) / 100.0,
    CURRENT_TIMESTAMP - (number || ' minutes')::INTERVAL
FROM generate_series(1, 100000) AS number;
```

Complete these tasks:

* Create a regular index on `customer_id`.
* Execute a query selecting `customer_id`, `status`, and `amount`.
* Inspect its execution plan.
* Create a covering index using `INCLUDE`.
* Run `ANALYZE`.
* Run `VACUUM (ANALYZE)`.
* Execute the query again.
* Compare heap fetches and buffer activity.
* Inspect the covering index size.

### 🖆 Exercise: Choose Key and Included Columns

Consider:

```sql
SELECT
    payment_reference,
    status,
    amount
FROM payments
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 20;
```

Design a covering index that:

* Uses `customer_id` for filtering.
* Uses `created_at` for ordering.
* Includes the required output columns.
* Avoids adding unnecessary key columns.

Explain why each column belongs in its selected position.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a covering index?**

* An index containing all values required by a particular query.
* An index that replaces the database table.
* An index containing only primary keys.
* An index used only for backups.

**What is the purpose of PostgreSQL's `INCLUDE` clause?**

* Add non-key columns to the index payload.
* Create a foreign key.
* Partition an index.
* Remove duplicate rows.

**Do included columns participate in B-tree ordering?**

* Yes.
* No.
* Only when unique.
* Only when nullable.

**What does an index-only scan attempt to avoid?**

* Reading the database catalog.
* Accessing the table heap for every matching row.
* Checking query conditions.
* Reading index pages.

**Why might an index-only scan still perform heap fetches?**

* Because PostgreSQL may need to verify tuple visibility.
* Because included columns are always ignored.
* Because B-tree indexes do not store values.
* Because indexes cannot contain multiple columns.

### 🖆 Answers

* An index containing all values required by a particular query.
* Add non-key columns to the index payload.
* No.
* Accessing the table heap for every matching row.
* Because PostgreSQL may need to verify tuple visibility.

# 🗁 Key Takeaways

* A covering index contains the values required by a particular query.
* PostgreSQL's `INCLUDE` clause adds non-key columns to an index.
* Key columns participate in index ordering and navigation.
* Included columns provide additional values without participating in key ordering.
* Covering indexes can enable index-only scans.
* Index-only scans depend on visibility-map information.
* Heap fetches may still occur when tuple visibility cannot be established from the visibility map.
* Covering indexes can improve read performance but increase storage and write-maintenance costs.
* A good covering index includes only the columns needed by important query patterns.

# 🗁 Further Reading

* PostgreSQL Documentation — Index-Only Scans and Covering Indexes: <https://www.postgresql.org/docs/current/indexes-index-only-scans.html>
* PostgreSQL Documentation — CREATE INDEX: <https://www.postgresql.org/docs/current/sql-createindex.html>
* PostgreSQL Documentation — Visibility Map: <https://www.postgresql.org/docs/current/storage-vm.html>
* PostgreSQL Documentation — VACUUM: <https://www.postgresql.org/docs/current/sql-vacuum.html>

* PostgreSQL Documentation — EXPLAIN: <https://www.postgresql.org/docs/current/sql-explain.html#> 🗁 Covering Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What a covering index is and how it improves query performance.
* The relationship between covering indexes and index-only scans.
* How PostgreSQL's `INCLUDE` clause works.
* The difference between index key columns and included columns.
* How to design covering indexes for common application queries.
* How PostgreSQL's visibility map affects index-only scans.
* How to inspect index-only scan execution plans.
* The storage and write-performance trade-offs of covering indexes.

# 🗁 Introduction to Covering Indexes

### 🖆 What Is a Covering Index?

A covering index is an index that contains all the column values required by a particular query.

When an index contains the values needed to satisfy both the query's search conditions and its output requirements, PostgreSQL may execute the query using an index-only scan.

This can reduce or eliminate the need to retrieve corresponding rows from the table's heap.

Consider this table:

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    department VARCHAR(100),
    salary NUMERIC(12, 2)
);
```

Suppose an application frequently executes:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

A regular index on `email` provides a lookup path:

```sql
CREATE INDEX idx_employees_email
ON employees (email);
```

However, the index does not contain `name`.

PostgreSQL may need to visit the table heap to retrieve the missing column.

A covering index can include both values:

```sql
CREATE INDEX idx_employees_email_covering
ON employees (email)
INCLUDE (name);
```

The index contains:

* `email` as an index key.
* `name` as an included column.

PostgreSQL can potentially retrieve both values from the index.

### 🖆 Why Covering Indexes Matter

A conventional index scan may involve two structures:

```text
             SQL Query
                 |
                 v
             Index Scan
                 |
                 v
          Find Matching Entry
                 |
                 v
          Access Table Heap
                 |
                 v
          Retrieve Missing Data
                 |
                 v
             Return Rows
```

An index-only scan can avoid ordinary heap access when visibility information permits:

```text
             SQL Query
                 |
                 v
          Index-Only Scan
                 |
                 v
          Read Required Values
                 |
                 v
          Check Visibility Map
                 |
                 v
             Return Rows
```

The potential benefit is fewer heap-page accesses, particularly for frequently executed queries.

# 🗁 Understanding Index-Only Scans

### 🖆 What Is an Index-Only Scan?

An index-only scan is a PostgreSQL execution method that retrieves the required query values from an index rather than retrieving every result row from the table heap.

For this to be possible:

* The selected index must support index-only scans.
* The index must contain all required columns.
* The query conditions must be compatible with the index.
* PostgreSQL must be able to establish row visibility.

B-tree indexes support index-only scans.

Some other PostgreSQL index access methods can also support index-only scans when their operator classes provide the necessary functionality.

### 🖆 Regular Index Scan

Consider:

```sql
CREATE INDEX idx_employees_email
ON employees (email);
```

Query:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

The index contains `email`, but not `name`.

PostgreSQL generally needs to access the heap to retrieve `name`.

A simplified plan:

```text
Index Scan using idx_employees_email
  Index Cond: (email = 'alex@example.com')
```

### 🖆 Index-Only Scan

Create a covering index:

```sql
CREATE INDEX idx_employees_email_name
ON employees (email)
INCLUDE (name);
```

Run the query:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

PostgreSQL may select:

```text
Index Only Scan using idx_employees_email_name
  Index Cond: (email = 'alex@example.com')
```

The actual plan depends on statistics, visibility information, table size, and estimated execution costs.

# 🗁 PostgreSQL INCLUDE Clause

### 🖆 What Is INCLUDE?

PostgreSQL supports the `INCLUDE` clause when creating indexes.

It allows additional columns to be stored in the index without making them part of the index's search key.

General syntax:

```sql
CREATE INDEX index_name
ON table_name (key_column)
INCLUDE (included_column);
```

Example:

```sql
CREATE INDEX idx_employees_email_name
ON employees (email)
INCLUDE (name);
```

The index can use `email` to locate entries and return `name` without requiring the name column to participate in index ordering.

### 🖆 Key Columns

Key columns determine the index's ordering and search structure.

Example:

```sql
CREATE INDEX idx_orders_customer_created
ON orders (
    customer_id,
    created_at
);
```

Both columns are key columns.

They can participate in index navigation and ordering.

### 🖆 Included Columns

Included columns are stored as additional payload in the index.

Example:

```sql
CREATE INDEX idx_orders_customer_created_covering
ON orders (customer_id, created_at)
INCLUDE (status, total);
```

Here:

| Column | Role |
| --- | --- |
| `customer_id` | Key |
| `created_at` | Key |
| `status` | Included |
| `total` | Included |

The included columns can provide values for an index-only scan, but they do not participate in the B-tree search ordering.

### 🖆 Key Columns vs Included Columns

| Feature | Key Columns | Included Columns |
| --- | --- | --- |
| Participate in index ordering | Yes | No |
| Support index navigation | Yes | No |
| Can be returned by an index-only scan | Yes | Yes |
| Can be used as index search conditions | Yes | Not as search keys |
| Increase index storage | Yes | Yes |
| Enforce uniqueness in a unique index | Yes | No |

An included column is useful when the query needs the value but does not need it to define index ordering or uniqueness.

# 🗁 Designing Covering Indexes

### 🖆 Covering an Equality Query

Consider:

```sql
SELECT email, name
FROM employees
WHERE email = 'alex@example.com';
```

Create:

```sql
CREATE INDEX idx_employees_email_covering
ON employees (email)
INCLUDE (name);
```

The index supports the email lookup and contains the requested name.

### 🖆 Covering a Multi-Column Query

Consider an orders table:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status VARCHAR(30) NOT NULL,
    total NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Application query:

```sql
SELECT
    customer_id,
    status,
    total
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 20;
```

Candidate covering index:

```sql
CREATE INDEX idx_orders_customer_created_covering
ON orders (
    customer_id,
    created_at DESC
)
INCLUDE (
    status,
    total
);
```

This index:

* Uses `customer_id` to locate the customer’s orders.
* Uses `created_at DESC` to provide the required ordering.
* Includes `status` and `total` for the result.

PostgreSQL may use an index-only scan if visibility information permits.

### 🖆 Covering a Reporting Query

Consider:

```sql
SELECT
    department,
    COUNT(*)
FROM employees
WHERE department IS NOT NULL
GROUP BY department;
```

A suitable index could contain the required column:

```sql
CREATE INDEX idx_employees_department_covering
ON employees (department);
```

This index already contains the only referenced column.

Whether PostgreSQL chooses an index-only scan depends on the estimated cost and visibility information. A sequential scan may still be faster.

# 🗁 Visibility Map and Heap Fetches

### 🖆 Why Index-Only Scans May Access the Heap

PostgreSQL uses MVCC (Multi-Version Concurrency Control) to manage concurrent transactions and row visibility.

An index entry does not independently contain all information needed to determine whether its corresponding table tuple is visible to the current transaction.

PostgreSQL therefore maintains a visibility map for heap pages.

The visibility map records whether all tuples on a heap page are visible to all transactions.

When a heap page is marked all-visible, PostgreSQL can often avoid visiting that page to verify tuple visibility.

When the visibility information is insufficient, PostgreSQL may need to access the heap.

### 🖆 Heap Fetches

Consider this execution plan:

```text
Index Only Scan using idx_employees_email_covering
  Index Cond: (email = 'alex@example.com')
  Heap Fetches: 0
```

`Heap Fetches: 0` means PostgreSQL did not need heap visibility checks for the returned index entries.

Another plan might show:

```text
Index Only Scan using idx_employees_email_covering
  Index Cond: (email = 'alex@example.com')
  Heap Fetches: 150
```

The index-only scan still occurred, but PostgreSQL visited heap tuples to verify visibility.

### 🖆 VACUUM and Visibility Information

PostgreSQL's `VACUUM` process helps maintain visibility-map information.

Example:

```sql
VACUUM ANALYZE employees;
```

This can improve the opportunity for index-only scans when dead tuples have been cleaned up and pages qualify as all-visible.

However, running `VACUUM` does not guarantee that every page becomes all-visible.

Frequently updated tables may have fewer all-visible pages than relatively static tables.

# 🗁 Inspecting Index-Only Scans

### 🖆 Create a Sample Table

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    name VARCHAR(150) NOT NULL,
    city VARCHAR(100),
    account_status VARCHAR(30)
);
```

### 🖆 Insert Sample Data

```sql
INSERT INTO customers (
    email,
    name,
    city,
    account_status
)
SELECT
    'customer' || number || '@example.com',
    'Customer ' || number,
    CASE
        WHEN number % 3 = 0 THEN 'Dhaka'
        WHEN number % 3 = 1 THEN 'Chattogram'
        ELSE 'Sylhet'
    END,
    CASE
        WHEN number % 2 = 0 THEN 'active'
        ELSE 'inactive'
    END
FROM generate_series(1, 100000) AS number;
```

### 🖆 Create a Regular Index

```sql
CREATE INDEX idx_customers_email
ON customers (email);
```

### 🖆 Inspect the Regular Index Scan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT email, name
FROM customers
WHERE email = 'customer50000@example.com';
```

The index does not contain `name`, so a heap access may be necessary.

### 🖆 Create a Covering Index

```sql
CREATE INDEX idx_customers_email_covering
ON customers (email)
INCLUDE (name);
```

For a clean comparison, consider using a separate test table or removing the original index so that the planner has an unambiguous candidate.

### 🖆 Update Statistics

```sql
ANALYZE customers;
```

### 🖆 Inspect the Index-Only Scan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT email, name
FROM customers
WHERE email = 'customer50000@example.com';
```

Inspect whether the plan contains:

```text
Index Only Scan
```

Also examine:

* Heap Fetches.
* Shared buffer hits.
* Shared buffer reads.
* Actual execution time.
* Estimated and actual rows.

### 🖆 Improve Visibility Information

For a controlled test:

```sql
VACUUM (ANALYZE) customers;
```

Run the query plan again:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT email, name
FROM customers
WHERE email = 'customer50000@example.com';
```

Compare heap fetches before and after vacuuming.

Results depend on table activity, transaction visibility, and page state.

# 🗁 Covering Indexes and Performance

### 🖆 Reducing Heap Access

A covering index can reduce heap-page access when all required values are available in the index and visibility information allows an index-only scan.

This can be especially useful for read-heavy workloads.

### 🖆 Improving Reporting Queries

Reporting queries frequently retrieve a limited set of columns from large tables.

A covering index can sometimes provide those values directly.

Example:

```sql
SELECT
    customer_id,
    total,
    created_at
FROM orders
WHERE customer_id = 25
ORDER BY created_at DESC;
```

Candidate:

```sql
CREATE INDEX idx_orders_customer_created_covering
ON orders (customer_id, created_at DESC)
INCLUDE (total);
```

### 🖆 Reducing Random I/O

Avoiding heap access can reduce random page reads.

This is particularly relevant when matching rows are spread across many heap pages.

The benefit depends on cache state, table organization, index size, and query selectivity.

### 🖆 Covering Indexes Are Not Always Faster

A covering index may be less beneficial when:

* The query returns a large percentage of table rows.
* The table changes frequently.
* Visibility-map coverage is low.
* Included columns make the index excessively large.
* The planner estimates that a sequential scan is cheaper.

Always compare execution plans and representative measurements.

# 🗁 Storage and Write-Performance Trade-Offs

### 🖆 Larger Index Size

Included columns increase index storage.

For example:

```sql
CREATE INDEX idx_orders_customer
ON orders (customer_id);
```

is generally smaller than:

```sql
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id)
INCLUDE (status, total, created_at);
```

The second index stores additional values.

### 🖆 Increased Write Overhead

Changes to included columns may require index maintenance.

Consider:

```sql
UPDATE orders
SET total = 500
WHERE id = 100;
```

If `total` is included in an index, PostgreSQL must account for the changed indexed payload.

This can increase write work and may affect HOT-update opportunities.

### 🖆 Avoid Including Every Column

A common mistake is creating a covering index that includes nearly every table column.

For example:

```sql
CREATE INDEX idx_orders_everything
ON orders (customer_id)
INCLUDE (
    status,
    total,
    created_at,
    shipping_address,
    payment_reference
);
```

Such an index may become large and expensive to maintain.

Include only the additional columns that provide a measurable benefit for important queries.

### 🖆 Index Tuple Size Restrictions

PostgreSQL indexes have practical tuple-size limits.

Adding large included values can cause index creation or modification failures when index tuples become too large.

Avoid including large text, JSON, binary, or other wide values without a clear performance justification.

# 🗁 Covering Index vs Composite Index

### 🖆 Composite Index

A composite index contains multiple key columns.

```sql
CREATE INDEX idx_orders_customer_status
ON orders (
    customer_id,
    status
);
```

Both columns participate in index ordering and navigation.

### 🖆 Covering Index

A covering index may contain one or more key columns and additional included columns.

```sql
CREATE INDEX idx_orders_customer_covering
ON orders (customer_id)
INCLUDE (status, total);
```

Here:

* `customer_id` is a key column.
* `status` and `total` are included columns.

### 🖆 Comparison

| Feature | Composite Index | Covering Index |
| --- | --- | --- |
| Multiple key columns | Yes | Optional |
| Additional included columns | Optional | Common |
| Included columns affect ordering | Not applicable | No |
| Can support index-only scans | Yes, if all required values are present | Yes, if all required values are present |
| Main design objective | Multi-column search and ordering | Avoid missing-column heap access |

A composite index and a covering index are not mutually exclusive. A single index can serve both purposes.

# 🗁 Common Covering Index Mistakes

### 🖆 Missing a Required Column

**Problem:** The query selects a column that is absent from the index.

**Solution:** Include the required column when the expected benefit justifies the additional storage.

### 🖆 Including Too Many Columns

**Problem:** The index becomes unnecessarily large.

**Solution:** Include only columns required by important queries.

### 🖆 Assuming Index-Only Means Zero Heap Access

**Problem:** Developers expect an index-only scan to always avoid heap fetches.

**Solution:** Understand MVCC visibility and the visibility map.

### 🖆 Ignoring Write Workloads

**Problem:** The index improves reads but increases update and insertion costs.

**Solution:** Evaluate read and write performance together.

### 🖆 Ignoring Existing Indexes

**Problem:** A new covering index duplicates an existing composite or unique index.

**Solution:** Inspect existing index definitions before adding another index.

### 🖆 Assuming the Planner Must Use the Index

**Problem:** Developers expect PostgreSQL to select the covering index for every matching query.

**Solution:** Inspect the actual execution plan. A sequential scan may still be cheaper.

# 🗁 Best Practices

* Design covering indexes around frequently executed queries.
* Use key columns for filtering and ordering.
* Use `INCLUDE` for additional output columns that do not need to participate in index ordering.
* Prefer narrow indexes when possible.
* Consider the visibility map and table update frequency.
* Inspect `Heap Fetches` in index-only scan plans.
* Use `VACUUM` and analyze table statistics appropriately.
* Measure index storage and write overhead.
* Avoid including large or unnecessary columns.
* Compare performance using `EXPLAIN (ANALYZE, BUFFERS)`.
* Keep the number of indexes aligned with actual workload requirements.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Covering Index

Create a table:

```sql
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    payment_reference VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample data:

```sql
INSERT INTO payments (
    customer_id,
    payment_reference,
    status,
    amount,
    created_at
)
SELECT
    number % 1000,
    'PAY-' || number,
    CASE
        WHEN number % 2 = 0 THEN 'completed'
        ELSE 'pending'
    END,
    (number % 100000) / 100.0,
    CURRENT_TIMESTAMP - (number || ' minutes')::INTERVAL
FROM generate_series(1, 100000) AS number;
```

Complete these tasks:

* Create a regular index on `customer_id`.
* Execute a query selecting `customer_id`, `status`, and `amount`.
* Inspect its execution plan.
* Create a covering index using `INCLUDE`.
* Run `ANALYZE`.
* Run `VACUUM (ANALYZE)`.
* Execute the query again.
* Compare heap fetches and buffer activity.
* Inspect the covering index size.

### 🖆 Exercise: Choose Key and Included Columns

Consider:

```sql
SELECT
    payment_reference,
    status,
    amount
FROM payments
WHERE customer_id = 25
ORDER BY created_at DESC
LIMIT 20;
```

Design a covering index that:

* Uses `customer_id` for filtering.
* Uses `created_at` for ordering.
* Includes the required output columns.
* Avoids adding unnecessary key columns.

Explain why each column belongs in its selected position.

# 🗁 Knowledge Check

### 🖆 Questions

**What is a covering index?**

* An index containing all values required by a particular query.
* An index that replaces the database table.
* An index containing only primary keys.
* An index used only for backups.

**What is the purpose of PostgreSQL's `INCLUDE` clause?**

* Add non-key columns to the index payload.
* Create a foreign key.
* Partition an index.
* Remove duplicate rows.

**Do included columns participate in B-tree ordering?**

* Yes.
* No.
* Only when unique.
* Only when nullable.

**What does an index-only scan attempt to avoid?**

* Reading the database catalog.
* Accessing the table heap for every matching row.
* Checking query conditions.
* Reading index pages.

**Why might an index-only scan still perform heap fetches?**

* Because PostgreSQL may need to verify tuple visibility.
* Because included columns are always ignored.
* Because B-tree indexes do not store values.
* Because indexes cannot contain multiple columns.

### 🖆 Answers

* An index containing all values required by a particular query.
* Add non-key columns to the index payload.
* No.
* Accessing the table heap for every matching row.
* Because PostgreSQL may need to verify tuple visibility.

# 🗁 Key Takeaways

* A covering index contains the values required by a particular query.
* PostgreSQL's `INCLUDE` clause adds non-key columns to an index.
* Key columns participate in index ordering and navigation.
* Included columns provide additional values without participating in key ordering.
* Covering indexes can enable index-only scans.
* Index-only scans depend on visibility-map information.
* Heap fetches may still occur when tuple visibility cannot be established from the visibility map.
* Covering indexes can improve read performance but increase storage and write-maintenance costs.
* A good covering index includes only the columns needed by important query patterns.

# 🗁 Further Reading

* PostgreSQL Documentation — Index-Only Scans and Covering Indexes: <https://www.postgresql.org/docs/current/indexes-index-only-scans.html>
* PostgreSQL Documentation — CREATE INDEX: <https://www.postgresql.org/docs/current/sql-createindex.html>
* PostgreSQL Documentation — Visibility Map: <https://www.postgresql.org/docs/current/storage-vm.html>
* PostgreSQL Documentation — VACUUM: <https://www.postgresql.org/docs/current/sql-vacuum.html>
* PostgreSQL Documentation — EXPLAIN: <https://www.postgresql.org/docs/current/sql-explain.html>
