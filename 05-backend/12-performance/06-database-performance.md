# Database Performance

Database performance is the ability of a database system to execute queries, process transactions, and manage data efficiently while maintaining reliability and consistency.

Database performance directly affects backend application performance because most backend applications depend on databases for storing and retrieving information.

A poorly optimized database can cause:

* Slow API responses.
* High request latency.
* Low application throughput.
* Excessive CPU and memory usage.
* Database connection exhaustion.
* Transaction contention.
* Increased infrastructure costs.

Understanding database performance helps backend developers design efficient queries, optimize database access, and build applications that scale reliably.

# 🗁 What Is Database Performance?

Database performance describes how efficiently a database handles its workload.

Important database performance characteristics include:

* Query execution time.
* Transaction throughput.
* Query throughput.
* Connection utilization.
* CPU utilization.
* Memory utilization.
* Disk I/O.
* Lock contention.
* Cache hit ratio.
* Replication lag.

Example:

```text
Database Performance

Query Latency:       15ms
Queries Per Second:  2,000
Active Connections:  80
CPU Utilization:     65%
Memory Utilization:  70%
Disk I/O:            Moderate
```

These measurements help developers understand database behavior and identify bottlenecks.

# 🗁 Database Latency

Database latency is the time required for a database operation to complete.

Example:

```sql
SELECT *
FROM users
WHERE id = 100;
```

Suppose the query takes 120ms to execute.

```text
Query Execution Time = 120ms
```

Database latency can be affected by:

* Query complexity.
* Missing indexes.
* Large datasets.
* Table scans.
* Lock contention.
* Disk I/O.
* Connection establishment.
* Database load.
* Network communication.

A query that takes 120ms may be acceptable for a complex report but unacceptable for a frequently executed API lookup.

Performance requirements depend on the workload and user experience.

# 🗁 Database Throughput

Database throughput measures how many database operations are completed within a specific period.

Common measurements include:

* Queries per second (QPS).
* Transactions per second (TPS).
* Rows processed per second.
* Records inserted per second.

Example:

```text
Completed Queries:  30,000
Elapsed Time:       10 seconds

QPS = 30,000 / 10

QPS = 3,000
```

High QPS does not automatically mean a database is performing well.

A database may process thousands of simple queries per second but struggle with a smaller number of expensive analytical queries.

Always evaluate throughput alongside latency, error rates, and resource utilization.

# 🗁 Database Connections

Applications communicate with databases through connections.

Creating a new database connection for every query can introduce unnecessary overhead.

Connection pooling reuses existing connections.

Example:

```text
Without Connection Pooling

Request A ----> New Connection
Request B ----> New Connection
Request C ----> New Connection
Request D ----> New Connection
```

With connection pooling:

```text
Application
    |
    v
Connection Pool
    |
    +---- Connection 1
    |
    +---- Connection 2
    |
    +---- Connection 3
    |
    v
Database
```

Connection pooling helps reduce connection establishment overhead and controls the number of simultaneous database connections.

# 🗁 Connection Pool Configuration

A pool typically defines:

* Minimum connections.
* Maximum connections.
* Connection acquisition timeout.
* Idle connection timeout.
* Connection lifetime.

Example using Prisma:

```typescript
import {
  PrismaClient,
} from "@prisma/client";

const prisma = new PrismaClient();
```

The underlying database connection pool is managed by Prisma's query engine or driver adapter, depending on the configuration.

With the PostgreSQL Node.js driver:

```typescript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  host: "localhost",
  port: 5432,
  database: "app",
  user: "postgres",
  password: process.env.DB_PASSWORD,

  max: 20,

  idleTimeoutMillis: 30000,

  connectionTimeoutMillis: 2000,
});
```

Use the pool:

```typescript
const result = await pool.query(
  "SELECT id, name FROM users WHERE id = $1",
  [100]
);

console.log(result.rows);
```

The maximum pool size should account for:

* Database connection limits.
* Number of application instances.
* Expected concurrency.
* Query duration.
* Other applications sharing the database.

For example, ten application instances with a maximum pool size of 20 could collectively open up to 200 connections.

Connection pooling is not simply a matter of increasing the maximum connection count.

# 🗁 Database Indexes

An index is a data structure that helps a database locate records more efficiently.

Without a suitable index, the database may need to scan many rows to find matching records.

Example:

```sql
SELECT *
FROM users
WHERE email = 'john@example.com';
```

If the `email` column is not indexed, the database may perform a sequential scan.

Create an index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

The database can then use the index to locate matching records more efficiently.

Indexes are especially useful for:

* Frequently filtered columns.
* Join columns.
* Sorting operations.
* Unique constraints.
* Frequently accessed lookup fields.

# 🗁 How Indexes Work

An index stores organized references to table records.

Many relational databases use B-tree indexes by default for common lookup operations.

Simplified example:

```text
Users Table

id | name  | email
---+-------+------------------
1  | Alice | alice@example.com
2  | Bob   | bob@example.com
3  | Carol | carol@example.com
```

An index on `email` provides an additional lookup structure:

```text
Email Index

alice@example.com ---> User 1
bob@example.com   ---> User 2
carol@example.com ---> User 3
```

The database can use this structure instead of examining every row.

The actual implementation is more sophisticated and depends on the database engine and index type.

# 🗁 Indexing Strategies

Different indexes serve different query patterns.

**Single-Column Index**

Indexes one column.

```sql
CREATE INDEX idx_users_email
ON users(email);
```

**Composite Index**

Indexes multiple columns.

```sql
CREATE INDEX idx_orders_customer_status
ON orders(customer_id, status);
```

**Unique Index**

Prevents duplicate indexed values.

```sql
CREATE UNIQUE INDEX idx_users_email_unique
ON users(email);
```

**Partial Index**

Indexes only rows satisfying a condition.

```sql
CREATE INDEX idx_orders_pending
ON orders(created_at)
WHERE status = 'pending';
```

**Expression Index**

Indexes the result of an expression.

```sql
CREATE INDEX idx_users_lower_email
ON users(LOWER(email));
```

Expression indexes can help when queries use the same expression.

# 🗁 Composite Indexes and Column Order

Composite indexes contain multiple columns.

Example:

```sql
CREATE INDEX idx_orders_customer_status_date
ON orders(customer_id, status, created_at);
```

This index can support suitable queries that filter by the leading columns.

Example:

```sql
SELECT *
FROM orders
WHERE customer_id = 100;
```

It may also support:

```sql
SELECT *
FROM orders
WHERE customer_id = 100
  AND status = 'pending';
```

And:

```sql
SELECT *
FROM orders
WHERE customer_id = 100
  AND status = 'pending'
ORDER BY created_at DESC;
```

However, a query filtering only by `status` may not benefit efficiently from this index because `status` is not the leading column.

Column order matters.

Design composite indexes according to actual query patterns and execution plans.

# 🗁 Index Trade-Offs

Indexes improve certain read operations but introduce costs.

Advantages:

* Faster lookups.
* Efficient filtering.
* Faster suitable joins.
* Better sorting performance.
* Support for uniqueness constraints.

Disadvantages:

* Additional disk storage.
* Additional memory usage.
* Slower inserts.
* Slower updates to indexed columns.
* Slower deletes.
* Index maintenance overhead.

Do not create indexes on every column.

Create indexes that support important workload patterns.

# 🗁 Query Execution Plans

A query execution plan describes how the database intends to retrieve or modify data.

Execution plans help identify expensive operations.

PostgreSQL provides:

```sql
EXPLAIN
SELECT *
FROM orders
WHERE customer_id = 100;
```

This displays the planned execution strategy without executing the query.

For actual execution details:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 100;
```

`EXPLAIN ANALYZE` executes the query and reports actual execution information.

Important plan concepts include:

* Sequential Scan.
* Index Scan.
* Index Only Scan.
* Bitmap Index Scan.
* Nested Loop.
* Hash Join.
* Merge Join.
* Sort.
* Aggregate.

# 🗁 Understanding Execution Plans

Example:

```text
Seq Scan on users
  (cost=0.00..35.50 rows=10 width=64)
  (actual time=0.020..0.450 rows=10 loops=1)
  Filter: (email = 'john@example.com')
  Rows Removed by Filter: 990
```

Interpretation:

* `Seq Scan` means the database scanned the table sequentially.
* `cost` represents the planner's estimated cost.
* `actual time` represents measured execution time.
* `rows` indicates returned rows.
* `Rows Removed by Filter` indicates rows that did not match the condition.

A sequential scan is not inherently bad.

For small tables or queries returning a large percentage of rows, a sequential scan may be more efficient than using an index.

# 🗁 Query Optimization

Query optimization improves the efficiency of database operations.

Consider:

```sql
SELECT *
FROM users;
```

This retrieves every column and every row.

If the application only needs user names:

```sql
SELECT id, name
FROM users;
```

Retrieving only required columns reduces unnecessary data transfer and processing.

Other optimization techniques include:

* Avoid unnecessary columns.
* Filter rows early.
* Use suitable indexes.
* Avoid unnecessary sorting.
* Optimize joins.
* Use pagination.
* Avoid repeated queries.
* Use efficient aggregation.
* Analyze execution plans.

# 🗁 Avoid SELECT *

Using `SELECT *` retrieves every column in a table.

Example:

```sql
SELECT *
FROM users
WHERE id = 100;
```

If the table contains large profile images, JSON documents, or other unnecessary columns, the query may transfer much more data than required.

Prefer:

```sql
SELECT id, name, email
FROM users
WHERE id = 100;
```

This reduces unnecessary data retrieval and can improve performance.

It also makes the application's data requirements more explicit.

# 🗁 The N+1 Query Problem

The N+1 query problem occurs when an application executes one query to retrieve a collection and then executes another query for every individual record.

Example:

```typescript
const users = await prisma.user.findMany();

for (const user of users) {
  const orders = await prisma.order.findMany({
    where: {
      userId: user.id,
    },
  });

  console.log(user.name, orders);
}
```

If the application retrieves 100 users, it executes:

```text
1 query to retrieve users
100 queries to retrieve orders

Total = 101 queries
```

This creates unnecessary database round trips.

Use a suitable relational query:

```typescript
const users = await prisma.user.findMany({
  include: {
    orders: true,
  },
});
```

Or retrieve related records through a separate batched query.

```typescript
const users = await prisma.user.findMany();

const orders = await prisma.order.findMany({
  where: {
    userId: {
      in: users.map((user) => user.id),
    },
  },
});
```

The second approach requires grouping orders by user ID in application code.

Choose an approach based on data volume, query complexity, and the behavior of the ORM.

# 🗁 Database Joins

Joins combine related records from multiple tables.

Example:

```sql
SELECT
    users.id,
    users.name,
    orders.id AS order_id,
    orders.total
FROM users
INNER JOIN orders
    ON users.id = orders.user_id;
```

Common join types include:

* INNER JOIN.
* LEFT JOIN.
* RIGHT JOIN.
* FULL OUTER JOIN.
* CROSS JOIN.

Joins are not inherently slow.

Performance depends on:

* Table sizes.
* Join conditions.
* Index availability.
* Cardinality.
* Data distribution.
* Query plan.
* Memory availability.

Use execution plans to evaluate expensive joins rather than avoiding joins without evidence.

# 🗁 Database Pagination

Pagination limits the amount of data returned by a query.

It is useful when working with large tables and API endpoints.

**Offset Pagination**

```sql
SELECT id, name
FROM users
ORDER BY id
LIMIT 20 OFFSET 40;
```

This retrieves up to 20 records after skipping the first 40.

Offset pagination is simple, but large offsets can become expensive because the database may need to process and discard many preceding rows.

**Cursor Pagination**

```sql
SELECT id, name
FROM users
WHERE id > 40
ORDER BY id
LIMIT 20;
```

Cursor pagination uses a position in an ordered dataset.

It can be more efficient for large datasets when the cursor column has an appropriate index.

For stable pagination, use a unique and deterministic ordering.

# 🗁 Transactions and Performance

A database transaction groups multiple operations into a logical unit.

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

Transactions help preserve data integrity.

However, long-running transactions can increase:

* Lock duration.
* Contention.
* Connection usage.
* Transaction overhead.
* Storage cleanup pressure.

Best practices:

* Keep transactions short.
* Avoid external API calls inside transactions.
* Lock only the necessary resources.
* Use appropriate isolation levels.
* Handle deadlocks.
* Commit or roll back reliably.

# 🗁 Locking and Contention

Database locks coordinate concurrent operations and protect data consistency.

However, contention occurs when many transactions compete for the same resources.

Example:

```text
Transaction A ----> Locks Row 1
Transaction B ----> Waits for Row 1
Transaction C ----> Waits for Row 1
```

The waiting transactions may increase query latency and reduce throughput.

Common sources of contention include:

* Frequently updated rows.
* Long-running transactions.
* Broad locking operations.
* Hot records.
* Inconsistent lock acquisition order.

Optimization strategies include:

* Shorter transactions.
* Smaller update batches.
* Appropriate indexing.
* Reduced unnecessary writes.
* Consistent lock ordering.
* Suitable transaction isolation.

# 🗁 Connection Pool Exhaustion

Connection pool exhaustion occurs when all available database connections are occupied.

New requests must wait until a connection becomes available.

Example:

```text
Maximum Pool Size: 20

Active Connections: 20
Waiting Requests:  50
```

This can increase API latency even when the database itself is not fully utilizing its CPU.

Common causes include:

* Slow queries.
* Long-running transactions.
* Too many concurrent requests.
* Connections not released correctly.
* Excessive application instances.
* Inappropriate pool configuration.

Monitor active connections, idle connections, waiting requests, and connection acquisition time.

# 🗁 Database Caching

Databases use caching to reduce repeated disk access and improve query performance.

Caching can occur at different levels:

**Database Buffer Cache**

Keeps frequently accessed database pages in memory.

**Operating System Page Cache**

Caches filesystem data in memory.

**Application Cache**

Stores frequently used results in the backend application.

**Distributed Cache**

Stores reusable data in systems such as Redis.

Example:

```text
Application Request
       |
       v
Application Cache
       |
       +---- Hit ----> Return Result
       |
       +---- Miss
              |
              v
           Database
              |
              v
         Store Result
```

Caching can reduce database workload, but it introduces invalidation, expiration, and consistency considerations.

# 🗁 Read Replicas

Read replicas are database instances that receive replicated data from a primary database.

They can distribute read workloads.

Example:

```text
             Application
                  |
          +-------+-------+
          |               |
          v               v
       Writes           Reads
          |               |
          v               v
       Primary       Read Replica
          |
          +------ Replication ------+
```

Read replicas can improve read scalability.

However, asynchronous replication may introduce replication lag.

A recently committed write may not immediately be visible on a replica.

Use the primary database for operations that require immediate read-after-write consistency unless the replication strategy guarantees the required behavior.

# 🗁 Database Partitioning

Partitioning divides a large table into smaller physical or logical sections.

Example:

```sql
CREATE TABLE events (
    id BIGINT,
    created_at TIMESTAMP NOT NULL,
    event_type TEXT
)
PARTITION BY RANGE (created_at);
```

Create a monthly partition:

```sql
CREATE TABLE events_2026_01
PARTITION OF events
FOR VALUES FROM ('2026-01-01')
TO ('2026-02-01');
```

Partitioning can help with:

* Very large tables.
* Time-based data retention.
* Query pruning.
* Data lifecycle management.
* Maintenance operations.

Partitioning is not automatically a performance improvement.

Queries should use partition keys appropriately, and partition design should reflect actual access patterns.

# 🗁 Database Sharding

Sharding distributes data across multiple database instances.

Each shard stores a subset of the overall dataset.

Example:

```text
               Application
                    |
               Shard Router
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Shard 1   Shard 2   Shard 3
       Users     Users     Users
       1-1000    1001-2000 2001-3000
```

Sharding can improve scalability when a single database instance cannot handle the workload.

However, it introduces complexity:

* Shard key selection.
* Cross-shard queries.
* Distributed transactions.
* Rebalancing.
* Data migration.
* Operational monitoring.

Sharding should usually be considered after simpler optimization and scaling approaches have been evaluated.

# 🗁 Database Monitoring

Database monitoring provides visibility into database performance and resource utilization.

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Query Latency | Measures query duration |
| QPS | Measures query throughput |
| TPS | Measures transaction throughput |
| Active Connections | Shows current connection usage |
| Connection Wait Time | Identifies pool contention |
| CPU Usage | Shows processor utilization |
| Memory Usage | Shows memory consumption |
| Disk I/O | Identifies storage activity |
| Cache Hit Ratio | Indicates cache effectiveness |
| Lock Waits | Identifies transaction contention |
| Replication Lag | Measures replica delay |
| Deadlocks | Tracks transaction conflicts |

Monitoring should include application-level and database-level metrics.

# 🗁 PostgreSQL Performance Monitoring

PostgreSQL provides system views and statistics for monitoring database activity.

**Active Queries**

```sql
SELECT
    pid,
    state,
    query,
    query_start
FROM pg_stat_activity
WHERE state = 'active';
```

This helps inspect currently active database sessions.

**Database Statistics**

```sql
SELECT
    datname,
    numbackends,
    xact_commit,
    xact_rollback,
    blks_read,
    blks_hit
FROM pg_stat_database;
```

This provides database-level activity statistics.

**Table Statistics**

```sql
SELECT
    relname,
    seq_scan,
    idx_scan,
    n_live_tup,
    n_dead_tup
FROM pg_stat_user_tables;
```

This helps inspect table access patterns and estimated row counts.

These statistics should be interpreted over time and in the context of the actual workload.

# 🗁 PostgreSQL Slow Query Analysis

PostgreSQL can log queries that exceed a configured duration.

Example configuration:

```conf
log_min_duration_statement = 500
```

This logs statements taking at least 500 milliseconds.

The configuration should be selected according to workload requirements and logging capacity.

For more advanced query analysis, consider:

* `pg_stat_statements`.
* `EXPLAIN ANALYZE`.
* PostgreSQL logs.
* Query monitoring tools.
* Database observability platforms.

`pg_stat_statements` provides aggregated statistics about executed SQL statements.

# 🗁 ORM Performance

Object-Relational Mapping (ORM) tools simplify database interactions by mapping database records to application objects.

Popular Node.js ORM tools include:

* Prisma.
* TypeORM.
* Sequelize.
* Drizzle ORM.

ORMs can improve development productivity, but inefficient ORM usage can produce expensive queries.

Common problems include:

* N+1 queries.
* Excessive relation loading.
* Unnecessary data retrieval.
* Unbounded pagination.
* Large transactions.
* Repeated query execution.

Best practices:

* Inspect generated SQL.
* Select only required fields.
* Use appropriate relation loading.
* Avoid unnecessary queries.
* Use pagination.
* Use transactions carefully.
* Measure ORM performance against actual database execution.

# 🗁 Database Performance Testing

Database performance testing evaluates how the database behaves under different workloads.

Common testing approaches include:

**Benchmark Testing**

Measures performance under a defined workload.

**Load Testing**

Evaluates performance under expected traffic.

**Stress Testing**

Identifies the limits of database capacity.

**Concurrency Testing**

Evaluates behavior under simultaneous transactions.

**Soak Testing**

Identifies long-term performance degradation.

Useful tools include:

* pgbench.
* sysbench.
* Apache JMeter.
* k6.
* Grafana.
* Prometheus.

Example using PostgreSQL's `pgbench`:

```bash
pgbench -i -s 10 my_database
```

This initializes a benchmark schema.

Run a benchmark:

```bash
pgbench -c 20 -j 4 -T 60 my_database
```

This runs a 60-second benchmark with 20 clients and 4 worker threads.

Benchmark results should be interpreted alongside latency, transaction success, and resource utilization.

# 🗁 Database Performance Best Practices

* Design tables according to access patterns.
* Choose appropriate data types.
* Create indexes for important queries.
* Avoid unnecessary indexes.
* Analyze query execution plans.
* Avoid `SELECT *` when unnecessary.
* Eliminate N+1 queries.
* Use suitable pagination.
* Keep transactions short.
* Configure connection pools carefully.
* Monitor database resource utilization.
* Investigate slow queries.
* Use caching for appropriate workloads.
* Consider read replicas for read-heavy workloads.
* Use partitioning for suitable large datasets.
* Avoid premature sharding.
* Test performance using realistic data.
* Monitor query latency and throughput continuously.

# 🗁 Practical Exercise

Build a backend application with PostgreSQL and optimize its database performance.

**Database Requirements**

Create these tables:

* Users.
* Products.
* Orders.
* Order Items.
* Payments.

Add realistic test data with at least:

* 100,000 users.
* 50,000 products.
* 500,000 orders.
* 1,000,000 order items.

**Query Tasks**

* Retrieve a user by email.
* Retrieve orders by customer.
* Retrieve pending orders.
* Join orders with order items.
* Calculate customer spending.
* Generate monthly sales reports.
* Paginate product listings.

**Optimization Tasks**

* Measure query execution time.
* Inspect execution plans.
* Identify sequential scans.
* Add appropriate indexes.
* Compare single-column and composite indexes.
* Eliminate N+1 queries.
* Replace unnecessary `SELECT *`.
* Compare offset and cursor pagination.
* Optimize expensive joins.
* Introduce Redis caching.

**Concurrency Tasks**

* Configure a database connection pool.
* Simulate concurrent API requests.
* Measure connection acquisition time.
* Reproduce row-lock contention.
* Test transaction behavior.
* Investigate deadlocks.
* Measure throughput under concurrent workloads.

**Monitoring Tasks**

* Inspect `pg_stat_activity`.
* Analyze `pg_stat_database`.
* Inspect table statistics.
* Enable slow query logging.
* Evaluate `pg_stat_statements`.
* Monitor CPU, memory, and disk I/O.

Record your results:

| Measurement | Before | After |
| --- | --- | --- |
| Query Latency | Measure | Measure |
| P95 Query Latency | Measure | Measure |
| Database QPS | Measure | Measure |
| Connection Wait Time | Measure | Measure |
| CPU Utilization | Measure | Measure |
| Cache Hit Ratio | Measure | Measure |
| Database Throughput | Measure | Measure |

The objective is to understand how database design, query execution, indexing, caching, and concurrency influence backend performance.

# 🗁 Knowledge Check

* What is database performance?
* What is the difference between database latency and throughput?
* What is connection pooling?
* Why can excessive database connections reduce performance?
* What is a database index?
* How do B-tree indexes help query execution?
* What are single-column and composite indexes?
* Why does composite index column order matter?
* What are the trade-offs of indexing?
* What is a query execution plan?
* What is the difference between `EXPLAIN` and `EXPLAIN ANALYZE`?
* What is a sequential scan?
* Why is `SELECT *` sometimes inefficient?
* What is the N+1 query problem?
* How can joins reduce unnecessary database round trips?
* What is the difference between offset and cursor pagination?
* How can long-running transactions affect performance?
* What is lock contention?
* What is connection pool exhaustion?
* How does database caching improve performance?
* What are read replicas?
* What is replication lag?
* What is database partitioning?
* What is database sharding?
* How can PostgreSQL statistics help diagnose performance problems?
* What is `pg_stat_statements`?
* How can database performance be tested?

# 🗁 Key Takeaways

* Database performance directly influences backend responsiveness and scalability.
* Query latency, throughput, connection usage, and resource utilization are important performance metrics.
* Connection pooling reduces connection overhead and controls concurrent database access.
* Indexes accelerate suitable queries but introduce storage and write overhead.
* Composite indexes should reflect real query patterns and column order.
* Execution plans reveal how databases retrieve and process data.
* N+1 queries create unnecessary database round trips.
* Pagination prevents applications from retrieving excessive amounts of data.
* Long-running transactions and lock contention can reduce throughput.
* Caching and read replicas can reduce database workload when used appropriately.
* Partitioning and sharding address different data-scaling requirements.
* Monitoring and realistic load testing are essential for database optimization.
* Effective optimization begins with measurement rather than assumptions.

# 🗁 Further Reading

* [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
* [PostgreSQL Indexes](https://www.postgresql.org/docs/current/indexes.html)
* [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
* [PostgreSQL Monitoring Statistics](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
* [Prisma Documentation](https://www.prisma.io/docs)
* [Drizzle ORM Documentation](https://orm.drizzle.team/docs/overview)
* [Redis Documentation](https://redis.io/docs/latest/)
* [PgBouncer Documentation](https://www.pgbouncer.org/)
* [PostgreSQL pgbench](https://www.postgresql.org/docs/current/pgbench.html)
* [Use The Index, Luke](https://use-the-index-luke.com/)
