# Query Performance

Query performance describes how efficiently a database executes individual queries and returns the required results.

A query's performance depends on several factors, including query structure, data volume, indexes, table statistics, execution plans, available resources, and concurrent workloads.

Optimizing query performance is one of the most important responsibilities in database engineering.

A well-designed query retrieves the required data with minimal unnecessary processing, memory consumption, disk activity, and network transfer.

# 🗁 What Is Query Performance?

Query performance measures the efficiency of a database query.

Consider two queries that return the same result:

```sql
SELECT *
FROM orders
WHERE customer_id = 1001;
```

```sql
SELECT
    id,
    total_amount,
    status
FROM orders
WHERE customer_id = 1001;
```

The second query requests only the required columns.

When a table contains many columns or large values, retrieving unnecessary data can increase:

* Disk reads.
* Memory consumption.
* Network transfer.
* Query processing time.
* Application serialization overhead.

Query optimization aims to minimize unnecessary work while preserving the correct result.

# 🗁 Factors Affecting Query Performance

Several factors influence query execution time.

**Table size**

Large tables may require more processing, especially when queries cannot use efficient access paths.

**Indexes**

Appropriate indexes can reduce the number of rows the database must examine.

**Query structure**

Poorly designed joins, unnecessary subqueries, and repeated calculations can increase execution cost.

**Data distribution**

The number of matching rows and distribution of values influence the optimizer's decisions.

**Database statistics**

The optimizer uses statistics to estimate query costs and choose execution plans.

**Memory**

Insufficient memory can cause sorting and hashing operations to spill to disk.

**Storage**

Disk latency affects table scans, index reads, and transaction processing.

**Concurrency**

Competing queries and transactions can cause resource contention and lock waits.

**Network**

Large result sets and high network latency can increase end-to-end query response time.

# 🗁 Query Execution Lifecycle

A database generally performs several stages when processing a query.

```text
SQL Query
    |
    v
Parsing
    |
    v
Validation
    |
    v
Query Rewriting
    |
    v
Optimization
    |
    v
Execution Plan
    |
    v
Query Execution
    |
    v
Result Retrieval
```

The exact internal implementation varies by database engine.

**Parsing**

The database checks SQL syntax and builds an internal representation.

**Validation**

The database checks objects, columns, permissions, and data types.

**Query rewriting**

The database may transform the query into an equivalent internal representation.

**Optimization**

The query optimizer evaluates possible execution strategies.

**Execution planning**

The database selects an execution plan based on estimated costs.

**Execution**

The database performs scans, joins, filtering, sorting, and other operations.

**Result retrieval**

The result is returned to the client.

# 🗁 Query Latency and Execution Time

Query latency and execution time are related but not always identical.

A database execution plan may report the time spent executing a query inside the database.

The application may observe additional time from:

* Network communication.
* Connection acquisition.
* Connection establishment.
* Query queueing.
* Result transfer.
* Data decoding.
* Application processing.

For example:

```text
Application-observed query duration:

Connection pool wait:       5 ms
Network request:            3 ms
Database execution:        20 ms
Result transfer:            7 ms
Application processing:    5 ms

Total:                     40 ms
```

This distinction matters when diagnosing slow application endpoints.

A query may execute quickly inside the database while the overall request remains slow.

# 🗁 Measure Query Performance

Optimization should begin with measurement.

For PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 1001;
```

For MySQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 1001;
```

For MongoDB:

```javascript
db.orders.find({
    customer_id: 1001
}).explain("executionStats");
```

For Redis:

```redis
SLOWLOG GET 10
```

These tools provide different kinds of execution information.

Use the appropriate diagnostic mechanism for the database engine.

# 🗁 SELECT Only Required Columns

Avoid retrieving unnecessary columns.

Inefficient:

```sql
SELECT *
FROM customers
WHERE id = 1001;
```

Improved:

```sql
SELECT
    id,
    name,
    email
FROM customers
WHERE id = 1001;
```

Benefits include:

* Reduced data transfer.
* Lower memory usage.
* Less application processing.
* Potentially better opportunities for index-only access.

Selecting fewer columns does not automatically guarantee a faster query. The execution plan, table layout, indexes, and data volume still matter.

# 🗁 Filter Rows Efficiently

Use selective predicates to reduce the number of rows processed.

Example:

```sql
SELECT
    id,
    total_amount
FROM orders
WHERE status = 'completed'
  AND created_at >= '2026-01-01';
```

The database may use indexes to identify matching records.

An appropriate index depends on the actual workload and data distribution.

Avoid applying unnecessary transformations to indexed columns.

Potentially less index-friendly:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'alice@example.com';
```

Possible solution using an expression index in PostgreSQL:

```sql
CREATE INDEX idx_users_lower_email
ON users (LOWER(email));
```

Then:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'alice@example.com';
```

The index expression must match the query expression in a form the optimizer can recognize.

# 🗁 Avoid Unnecessary SELECT *

Using `SELECT *` can create problems in production applications.

Consider:

```sql
SELECT *
FROM products;
```

A product table may contain:

* Product description.
* Image metadata.
* Large JSON documents.
* Internal configuration.
* Audit information.
* Binary or large text values.

The application may need only the product ID, name, and price.

Better:

```sql
SELECT
    id,
    name,
    price
FROM products;
```

Explicit column selection also makes application data contracts clearer.

# 🗁 Use Appropriate WHERE Conditions

Filtering should express the intended conditions accurately.

Example:

```sql
SELECT
    id,
    name
FROM employees
WHERE department_id = 10
  AND active = TRUE;
```

Consider whether a composite index would support this query:

```sql
CREATE INDEX idx_employees_department_active
ON employees (department_id, active);
```

The usefulness of this index depends on selectivity, query frequency, data distribution, and other workload requirements.

Do not create indexes solely because a column appears in a WHERE clause.

# 🗁 Avoid Functions on Indexed Columns When Unnecessary

Applying a function to an indexed column may prevent a normal index from being used efficiently.

Example:

```sql
SELECT *
FROM orders
WHERE DATE(created_at) = DATE '2026-11-27';
```

A range predicate is often preferable:

```sql
SELECT *
FROM orders
WHERE created_at >= TIMESTAMPTZ '2026-11-27 00:00:00+00'
  AND created_at < TIMESTAMPTZ '2026-11-28 00:00:00+00';
```

This preserves a direct range condition on `created_at`.

The time boundaries must use the intended business timezone.

# 🗁 Index-Based Query Optimization

Indexes help the database locate records without scanning the entire table.

Example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

Query:

```sql
SELECT
    id,
    total_amount,
    created_at
FROM orders
WHERE customer_id = 1001;
```

A B-tree index is often suitable for equality and range conditions.

Other index types support different access patterns.

Examples:

* B-tree for common equality, range, and ordering operations.
* Hash for equality comparisons.
* GIN for arrays, JSONB, and full-text search.
* GiST for geometric, range, and other specialized operators.
* BRIN for suitable large tables with physically correlated values.

An index should match the query's operators and workload.

# 🗁 Composite Index Optimization

A composite index contains multiple indexed columns.

Example:

```sql
CREATE INDEX idx_orders_customer_status
ON orders(customer_id, status);
```

It can support queries such as:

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

However, it is not generally an efficient replacement for an index beginning with `status` when the query filters only by that column.

Column order matters.

A common design approach is to place frequently used equality conditions before range conditions, while considering selectivity, ordering, and the complete workload.

# 🗁 Optimize JOIN Operations

Joins combine rows from multiple tables.

Poorly designed joins can process large intermediate result sets.

Example:

```sql
SELECT
    customers.name,
    orders.total_amount
FROM customers
INNER JOIN orders
    ON customers.id = orders.customer_id
WHERE customers.id = 1001;
```

Useful optimization practices:

* Ensure join conditions are correct.
* Index frequently used join keys where appropriate.
* Filter data early when it reduces work.
* Avoid joining unnecessary tables.
* Select only required columns.
* Review join algorithms in the execution plan.

For a common one-to-many relationship, an index on the child foreign key may help:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

PostgreSQL does not automatically create an index on the referencing side of a foreign key.

# 🗁 Avoid N+1 Query Problems

The N+1 query problem occurs when an application executes one query to retrieve a collection and then executes another query for every item.

Example:

```javascript
const users = await db.query(
    "SELECT id, name FROM users"
);

for (const user of users.rows) {
    const orders = await db.query(
        "SELECT * FROM orders WHERE customer_id = $1",
        [user.id]
    );

    console.log(orders.rows);
}
```

For 100 users, this may execute 101 queries.

A join can retrieve related information in fewer database round trips:

```sql
SELECT
    users.id,
    users.name,
    orders.id AS order_id,
    orders.total_amount
FROM users
LEFT JOIN orders
    ON orders.customer_id = users.id;
```

Alternatively, use a separate bulk query:

```sql
SELECT *
FROM orders
WHERE customer_id = ANY($1::bigint[]);
```

The best approach depends on the relationship, result size, and application data requirements.

# 🗁 Use EXISTS Instead of Unnecessary Joins

When the requirement is only to check whether related records exist, `EXISTS` can express the intent directly.

Example:

```sql
SELECT
    customers.id,
    customers.name
FROM customers
WHERE EXISTS (
    SELECT 1
    FROM orders
    WHERE orders.customer_id = customers.id
);
```

This avoids returning duplicate customer rows caused by multiple matching orders.

The optimizer may transform equivalent queries into similar plans, so compare actual execution plans rather than assuming `EXISTS` is always faster.

# 🗁 Optimize Sorting

Sorting can be expensive when a large number of rows must be processed.

Example:

```sql
SELECT
    id,
    created_at
FROM orders
ORDER BY created_at DESC
LIMIT 20;
```

An index may support the requested ordering:

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at DESC);
```

The database may use the index to retrieve rows in the required order.

Whether this is beneficial depends on the query predicates, data distribution, and execution plan.

# 🗁 Optimize Pagination

Offset pagination is simple:

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 20 OFFSET 10000;
```

However, the database may still need to process or skip many preceding rows.

Keyset pagination can be more efficient for deep pagination.

Example:

```sql
SELECT *
FROM products
WHERE id > 10000
ORDER BY id
LIMIT 20;
```

For a descending timestamp order with a unique tie-breaker:

```sql
SELECT
    id,
    created_at,
    total_amount
FROM orders
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

A corresponding index:

```sql
CREATE INDEX idx_orders_created_id
ON orders(created_at DESC, id DESC);
```

Keyset pagination requires stable ordering and correctly maintained cursor values.

# 🗁 Avoid Excessive Subqueries

Subqueries are useful for expressing complex data requirements, but poorly structured queries can create unnecessary work.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id IN (
    SELECT id
    FROM customers
    WHERE active = TRUE
);
```

An equivalent join may be easier to inspect:

```sql
SELECT orders.*
FROM orders
INNER JOIN customers
    ON customers.id = orders.customer_id
WHERE customers.active = TRUE;
```

Neither form is universally faster.

Modern query optimizers can transform many equivalent query expressions.

Use the form that expresses the required logic clearly, then inspect the execution plan.

# 🗁 Optimize Aggregation

Aggregation can consume substantial memory and CPU.

Example:

```sql
SELECT
    customer_id,
    COUNT(*) AS order_count,
    SUM(total_amount) AS total_spent
FROM orders
GROUP BY customer_id;
```

Potential improvements:

* Filter unnecessary rows before aggregation.
* Avoid grouping by unnecessary columns.
* Use appropriate indexes where they help.
* Reduce the amount of data transferred.
* Consider precomputed summaries for frequently requested expensive reports.

A materialized view may help when a costly aggregate is requested repeatedly and slightly stale results are acceptable.

# 🗁 Avoid Unnecessary Database Round Trips

Multiple sequential queries can increase application latency.

Less efficient:

```javascript
const user = await db.query(
    "SELECT * FROM users WHERE id = $1",
    [userId]
);

const orders = await db.query(
    "SELECT * FROM orders WHERE customer_id = $1",
    [userId]
);

const payments = await db.query(
    "SELECT * FROM payments WHERE customer_id = $1",
    [userId]
);
```

If the queries are independent and the connection-management strategy permits it, some can run concurrently:

```javascript
const [user, orders, payments] = await Promise.all([
    db.query(
        "SELECT * FROM users WHERE id = $1",
        [userId]
    ),
    db.query(
        "SELECT * FROM orders WHERE customer_id = $1",
        [userId]
    ),
    db.query(
        "SELECT * FROM payments WHERE customer_id = $1",
        [userId]
    )
]);
```

For a single transaction, use one database connection and preserve the required transaction ordering.

Concurrency can increase database load, so it should be applied selectively.

# 🗁 Reduce Result Set Size

Returning thousands of rows when an application needs only a small subset wastes resources.

Use:

* `LIMIT`.
* Appropriate filters.
* Pagination.
* Aggregation.
* Column projection.
* Server-side filtering.

Example:

```sql
SELECT
    id,
    name,
    price
FROM products
WHERE active = TRUE
ORDER BY name
LIMIT 50;
```

Large result sets can also increase application memory consumption and network transfer time.

# 🗁 Database Statistics and Query Optimization

The query optimizer uses statistics to estimate the number of rows and the cost of different execution strategies.

In PostgreSQL, `ANALYZE` collects statistics:

```sql
ANALYZE orders;
```

Inspect column statistics:

```sql
SELECT
    attname,
    n_distinct,
    correlation
FROM pg_stats
WHERE tablename = 'orders';
```

Accurate statistics help the optimizer choose suitable access paths and join strategies.

PostgreSQL autovacuum normally performs automatic analyze operations when configured thresholds are reached.

Manual analysis may be useful after significant data changes or bulk loading.

# 🗁 Query Performance and Concurrency

A query that performs well in isolation may behave differently under concurrent load.

For example:

```text
100 Application Requests
          |
          v
    Database Server
          |
    +-----+-----+
    |           |
    v           v
  Queries    Transactions
    |           |
    v           v
  CPU Load   Lock Contention
    |           |
    +-----+-----+
          |
          v
   Increased Latency
```

Performance testing should consider:

* Concurrent users.
* Transaction volume.
* Connection pool size.
* Lock contention.
* Cache behavior.
* Query mix.
* Resource saturation.

A realistic benchmark should reproduce the workload patterns expected in production.

# 🗁 Query Performance Monitoring

Monitor queries using both database and application metrics.

Important measurements include:

| Metric | Purpose |
| --- | --- |
| Mean execution time | Average query cost |
| p95 latency | Slow-request behavior |
| p99 latency | Tail latency |
| Calls | Query frequency |
| Total execution time | Cumulative workload impact |
| Rows returned | Result size |
| Rows scanned | Amount of data examined |
| Shared buffer hits | PostgreSQL buffer cache activity |
| Temporary blocks | Disk-backed temporary processing |
| Lock waits | Concurrency problems |

In PostgreSQL:

```sql
SELECT
    calls,
    mean_exec_time,
    total_exec_time,
    rows,
    query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

A query with moderate execution time but millions of calls may deserve more attention than a slow query executed only once per day.

# 🗁 Common Query Optimization Mistakes

**Optimizing without measurement**

Changes should be based on actual performance evidence.

**Assuming indexes always improve queries**

Indexes can increase write overhead and may not help low-selectivity queries.

**Using SELECT * everywhere**

Unnecessary columns increase data transfer and processing.

**Ignoring N+1 queries**

Repeated application-level database calls can dominate request latency.

**Using deep OFFSET pagination**

Large offsets can increase processing cost.

**Assuming JOIN is always faster than a subquery**

The optimizer may produce similar plans for equivalent expressions.

**Ignoring data distribution**

A query's performance may change significantly as data grows or becomes unevenly distributed.

**Ignoring concurrency**

Single-query benchmarks do not represent production behavior.

**Applying functions without considering indexes**

Some expressions require expression indexes or alternative predicates.

# 🗁 Practical Exercise

Optimize an e-commerce database query workload.

Create a sample table:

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

* Insert at least 100,000 representative rows.
* Execute the query without additional indexes.
* Inspect its execution plan.
* Create a suitable composite index.
* Execute the query again.
* Compare execution time and buffer activity.
* Test different customer IDs.
* Test customers with different order volumes.
* Compare offset and keyset pagination.
* Measure the impact of concurrent requests.
* Record the results and explain the improvements.

# 🗁 Knowledge Check

* What is query performance?
* What is the difference between database execution time and application-observed latency?
* Why should applications avoid unnecessary `SELECT *` queries?
* How do WHERE conditions reduce query processing?
* Why can functions on indexed columns affect index usage?
* What is a composite index?
* How can indexes improve JOIN operations?
* What is the N+1 query problem?
* When is `EXISTS` useful?
* How can indexes help with sorting?
* What is the difference between offset and keyset pagination?
* Why are database statistics important?
* How can concurrent transactions affect query latency?
* Why should frequently executed queries be monitored?
* Why is query optimization an iterative process?

# 🗁 Key Takeaways

* Query performance depends on query design, indexes, statistics, resources, and concurrency.
* Database execution time and application-observed latency are different measurements.
* Retrieve only the columns and rows that are required.
* Use suitable indexes based on real query patterns.
* Composite index column order matters.
* Optimize joins and avoid unnecessary database round trips.
* N+1 queries can create substantial application overhead.
* Keyset pagination is useful for deep pagination.
* Query optimizers depend on accurate statistics.
* Benchmark under realistic concurrent workloads.
* Use execution plans and monitoring to identify bottlenecks.
* Measure every optimization rather than relying on assumptions.

# 🗁 Further Reading

* PostgreSQL Using EXPLAIN: <https://www.postgresql.org/docs/current/using-explain.html>
* PostgreSQL Indexes: <https://www.postgresql.org/docs/current/indexes.html>
* PostgreSQL Planner Statistics: <https://www.postgresql.org/docs/current/planner-stats.html>
* PostgreSQL `pg_stat_statements`: <https://www.postgresql.org/docs/current/pgstatstatements.html>
* MySQL Optimization: <https://dev.mysql.com/doc/refman/8.4/en/optimization.html>
* MongoDB Query Optimization: <https://www.mongodb.com/docs/manual/core/query-optimization/>
