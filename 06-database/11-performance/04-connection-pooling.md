# Connection Pooling

Connection pooling is a database connection management technique that maintains a reusable collection of database connections.

Instead of opening a new database connection for every request, an application borrows an existing connection from a pool, executes database operations, and returns the connection for reuse.

Connection pooling reduces connection establishment overhead, controls database connection usage, and improves application scalability.

It is especially important in web applications, APIs, microservices, and systems that handle many concurrent requests.

# 🗁 What Is a Database Connection?

A database connection is a communication channel between an application and a database server.

Applications use database connections to:

* Execute SQL statements.
* Retrieve query results.
* Insert, update, and delete records.
* Start and manage transactions.
* Receive database responses.

A typical connection involves:

1. Establishing network communication.
2. Authenticating the client.
3. Allocating database-side resources.
4. Initializing session settings.
5. Executing database operations.
6. Closing or reusing the connection.

Creating connections repeatedly can introduce unnecessary overhead.

# 🗁 What Is Connection Pooling?

Connection pooling maintains a collection of reusable database connections.

Without pooling:

```text
Application Request
        |
        v
Create Connection
        |
        v
Authenticate
        |
        v
Execute Query
        |
        v
Close Connection
```

This process repeats for every request.

With pooling:

```text
             Application
                  |
          Request Database Access
                  |
                  v
           Connection Pool
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Conn 1  Conn 2  Conn 3
          |       |       |
          +-------+-------+
                  |
                  v
             Database
```

The pool reuses connections instead of repeatedly creating them.

# 🗁 Why Connection Pooling Is Important

Connection pooling provides several benefits.

**Reduced connection overhead**

Existing connections can be reused without repeating connection establishment and authentication.

**Controlled connection usage**

A pool limits the number of connections an application creates.

**Improved resource utilization**

The database does not need to manage an unlimited number of application connections.

**Better application scalability**

Applications can handle many incoming requests while sharing a controlled number of database connections.

**Reduced connection churn**

Reusing connections avoids repeatedly creating and destroying database sessions.

**Centralized connection management**

Connection configuration, timeouts, and lifecycle management can be handled by a pool.

# 🗁 Connection Pool Lifecycle

A connection generally moves through the following lifecycle:

```text
          Pool Initialization
                  |
                  v
          Create Connections
                  |
                  v
            Idle State
                  |
          Application Requests
                  |
                  v
           Acquire Connection
                  |
                  v
           Execute Queries
                  |
                  v
          Complete Operation
                  |
                  v
           Release Connection
                  |
                  v
              Idle State
```

If no connection is available, a request may wait until:

* An existing connection becomes available.
* The pool creates another connection within its configured limit.
* The acquisition timeout expires.

# 🗁 Pool Configuration Parameters

Connection pools provide several important configuration options.

| Parameter | Description |
| --- | --- |
| `min` | Minimum maintained connections |
| `max` | Maximum connections allowed |
| `idleTimeoutMillis` | Time before an idle connection can be removed |
| `connectionTimeoutMillis` | Maximum time to wait for a connection |
| `maxUses` | Maximum reuse count before connection replacement, when supported |
| `acquireTimeout` | Maximum connection acquisition wait |
| `idleTimeout` | Idle connection lifetime |
| `maxLifetime` | Maximum connection lifetime |
| `healthCheck` | Connection validation mechanism, when supported |

Names and exact behavior differ between database drivers and pool implementations.

# 🗁 Maximum Pool Size

Maximum pool size determines how many connections a pool can maintain simultaneously.

Example:

```text
Maximum Pool Size: 10

Connection 1
Connection 2
Connection 3
Connection 4
Connection 5
Connection 6
Connection 7
Connection 8
Connection 9
Connection 10
```

If all connections are busy, additional requests wait for a connection to become available.

A pool that is too small may create unnecessary application-side waiting.

A pool that is too large may overwhelm the database with excessive concurrent sessions.

# 🗁 Minimum Pool Size

Minimum pool size defines the minimum number of connections maintained by some pool implementations.

Example:

```text
Minimum Pool Size: 2
Maximum Pool Size: 10
```

The pool may maintain at least two connections while allowing growth up to ten.

Maintaining connections reduces connection establishment delays during bursts of traffic.

However, idle connections still consume resources.

Not all pool implementations support a configurable minimum.

# 🗁 Connection Acquisition Timeout

A connection acquisition timeout determines how long an application waits to obtain a connection.

Example:

```text
Maximum Pool Size: 5
Acquisition Timeout: 3000 ms
```

If all five connections remain busy, a new request may wait for up to three seconds.

If no connection becomes available, the acquisition operation fails.

Acquisition timeouts help prevent requests from waiting indefinitely.

# 🗁 Idle Connection Timeout

An idle timeout controls how long an unused connection remains in the pool before it can be closed.

Example:

```text
Idle Timeout: 30000 ms
```

A connection that remains idle for approximately 30 seconds may become eligible for removal.

Actual behavior depends on the pool implementation and minimum connection settings.

Idle timeouts help release unnecessary resources during periods of low activity.

# 🗁 Connection Lifetime

A connection lifetime defines the maximum period a connection may remain in use or in the pool before replacement.

Long-lived connections can become problematic when infrastructure imposes connection limits or closes idle sessions.

Connection lifetime management can help:

* Rotate connections.
* Avoid stale sessions.
* Accommodate infrastructure limits.
* Distribute connection reuse over time.

The pool should replace connections safely rather than interrupting active transactions.

# 🗁 Pool Sizing Strategy

Pool sizing should be based on application concurrency and database capacity.

Suppose an application has four application instances:

```text
Application Instance 1: Maximum 10 connections
Application Instance 2: Maximum 10 connections
Application Instance 3: Maximum 10 connections
Application Instance 4: Maximum 10 connections

Potential Total: 40 connections
```

The database must accommodate the combined connection demand from all instances and other clients.

Consider:

* Database connection limits.
* Number of application instances.
* Query execution duration.
* Transaction duration.
* Concurrent workload.
* CPU and memory capacity.
* Administrative and monitoring connections.
* Background workers.
* Other applications sharing the database.

Do not choose pool size using application instance count alone.

# 🗁 Little's Law and Connection Demand

Little's Law provides a useful relationship between concurrency, throughput, and time.

\[
L = \lambda W
\]

Where:

* \(L\) = average number of items in the system.
* \(\lambda\) = average arrival rate.
* \(W\) = average time spent in the system.

For database connection planning, consider:

```text
Average Database Request Rate: 100 requests/second
Average Connection Hold Time: 0.05 seconds

Average Concurrent Connections:
100 × 0.05 = 5
```

This suggests an average of five simultaneously occupied connections under those assumptions.

It does not mean the pool should always be configured to exactly five.

Traffic bursts, tail latency, transactions, and workload variability require additional capacity analysis.

# 🗁 Database Connection Pool vs Request Concurrency

An application may receive thousands of concurrent HTTP requests while maintaining a much smaller database connection pool.

Example:

```text
1,000 HTTP Requests
        |
        v
Application Request Queue
        |
        v
Connection Pool
        |
        +---- 20 Database Connections
        |
        v
Database Server
```

The application controls how many requests can access the database concurrently.

Requests waiting for database access consume application resources even when they do not hold a database connection.

This is why acquisition latency and queue behavior should be monitored.

# 🗁 Connection Pooling in Node.js

Node.js applications commonly use connection pools through database drivers and ORM libraries.

For PostgreSQL, the `pg` package provides a `Pool` class.

Install:

```bash
npm install pg
```

Create a connection pool:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT ?? 5432),
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,

    max: 10,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000
});

export default pool;
```

The pool manages connections and makes them available for queries.

# 🗁 Executing Queries Through a Pool

Use the pool's `query()` method for ordinary independent queries.

```javascript
import pool from "./database.js";

const result = await pool.query(
    "SELECT id, name FROM users WHERE id = $1",
    [1001]
);

console.log(result.rows);
```

Parameterized queries separate SQL structure from user-supplied values.

The pool automatically acquires and releases a connection for this query operation.

For simple queries, manually acquiring a client is unnecessary.

# 🗁 Using a Client for Transactions

A transaction must use the same database connection from `BEGIN` through `COMMIT` or `ROLLBACK`.

Use `pool.connect()` to acquire a dedicated client.

```javascript
import pool from "./database.js";

const client = await pool.connect();

try {
    await client.query("BEGIN");

    await client.query(
        "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
        [100, 1]
    );

    await client.query(
        "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
        [100, 2]
    );

    await client.query("COMMIT");
} catch (error) {
    await client.query("ROLLBACK");
    throw error;
} finally {
    client.release();
}
```

Important rules:

* Acquire one client for the transaction.
* Execute every transaction statement through that client.
* Commit or roll back before releasing it.
* Always release the client in a `finally` block.

Using `pool.query()` independently for statements inside a transaction is incorrect because separate calls are not guaranteed to use the same connection.

# 🗁 Handling Pool Errors

Long-running Node.js applications should monitor pool errors.

Example:

```javascript
pool.on("error", (error) => {
    console.error(
        "Unexpected idle PostgreSQL client error:",
        error
    );
});
```

Also monitor application-level query failures and connection acquisition errors.

A pool should be closed gracefully when the application shuts down:

```javascript
await pool.end();
```

For an HTTP server, perform shutdown in response to the application's termination lifecycle rather than after every request.

# 🗁 Connection Pooling with Prisma

Prisma manages database connections through its query engine or driver adapter, depending on configuration.

A typical Prisma Client setup:

```javascript
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

export default prisma;
```

Reuse a Prisma Client instance instead of constructing a new instance for every request.

In a long-running application, the client should normally be shared across the application process.

Connection pool behavior depends on the Prisma version, connector, and configured driver.

For applications using Prisma in serverless environments, connection management requires special attention because many short-lived instances can collectively create excessive connections.

# 🗁 Connection Pooling with TypeORM

TypeORM supports pooling through its database drivers.

Example:

```typescript
import { DataSource } from "typeorm";

export const AppDataSource = new DataSource({
    type: "postgres",
    host: process.env.DB_HOST,
    port: 5432,
    username: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,

    synchronize: false,

    extra: {
        max: 10
    },

    entities: [],
    migrations: []
});
```

Pool-specific configuration is passed through driver options such as `extra`.

Exact settings depend on the selected database driver and TypeORM version.

# 🗁 Connection Pooling with MySQL

The Node.js `mysql2` package supports connection pooling.

Install:

```bash
npm install mysql2
```

Create a pool:

```javascript
import mysql from "mysql2/promise";

const pool = mysql.createPool({
    host: process.env.DB_HOST,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_NAME,

    waitForConnections: true,
    connectionLimit: 10,
    queueLimit: 0
});

export default pool;
```

Execute a query:

```javascript
const [rows] = await pool.execute(
    "SELECT id, name FROM users WHERE id = ?",
    [1001]
);

console.log(rows);
```

Acquire a connection when explicit lifecycle control is needed:

```javascript
const connection = await pool.getConnection();

try {
    await connection.beginTransaction();

    await connection.execute(
        "UPDATE accounts SET balance = balance - ? WHERE id = ?",
        [100, 1]
    );

    await connection.commit();
} catch (error) {
    await connection.rollback();
    throw error;
} finally {
    connection.release();
}
```

# 🗁 Connection Pooling in PostgreSQL

PostgreSQL uses a process-based architecture in which each client connection is normally handled by a dedicated server backend process.

A large number of simultaneous connections can increase:

* Memory consumption.
* Process management overhead.
* Context switching.
* Scheduling overhead.
* Operational complexity.

A connection pool helps control the number of active database sessions.

PostgreSQL has a configurable `max_connections` setting.

Inspect it:

```sql
SHOW max_connections;
```

Inspect active connections:

```sql
SELECT
    state,
    COUNT(*)
FROM pg_stat_activity
GROUP BY state
ORDER BY COUNT(*) DESC;
```

Inspect connection details:

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state,
    wait_event_type,
    wait_event
FROM pg_stat_activity;
```

# 🗁 PgBouncer

PgBouncer is a lightweight connection pooler commonly used with PostgreSQL.

It sits between applications and PostgreSQL servers.

```text
Application Instances
        |
        v
    PgBouncer
        |
        v
 PostgreSQL Server
```

PgBouncer can accept many client connections while maintaining a smaller number of server connections.

It supports three primary pooling modes.

**Session pooling**

A server connection is assigned to a client for the entire client session.

**Transaction pooling**

A server connection is assigned only while a transaction is active.

**Statement pooling**

A server connection is assigned for one statement at a time. Multi-statement transactions are not supported in this mode.

# 🗁 Session Pooling

In session pooling, the client retains the same server connection until the client disconnects.

Advantages:

* Session behavior is largely preserved.
* Session-level settings can remain available.
* Session-based application features are easier to use.

Disadvantages:

* Connections remain assigned while idle.
* Multiplexing efficiency is limited.

Session pooling is useful when applications depend on session state or session-level behavior.

# 🗁 Transaction Pooling

In transaction pooling, a server connection is assigned to a client when a transaction begins and released when it finishes.

Example:

```text
Client A                 Client B
   |                        |
   v                        v
BEGIN                    BEGIN
   |                        |
   v                        v
Server Connection 1      Server Connection 2
   |                        |
COMMIT                   COMMIT
   |                        |
   v                        v
Connection Returned to Pool
```

Advantages:

* Many application clients can share fewer server connections.
* Idle application sessions do not permanently occupy server connections.
* It can improve connection scalability.

However, transaction pooling changes session semantics.

Features that rely on persistent session state may not work as expected.

Examples include:

* Session-level `SET` state.
* Session-scoped temporary tables.
* Session advisory locks.
* Session-level prepared statements, depending on configuration and PgBouncer version.
* Other features that assume the same backend connection across transactions.

Use transaction pooling only when the application's connection behavior is compatible with it.

# 🗁 Statement Pooling

Statement pooling assigns a server connection for one statement at a time.

It does not support multi-statement transactions.

This mode is restrictive and unsuitable for many conventional application workloads.

# 🗁 Connection Pooling and Transactions

Transactions occupy a connection until completion.

Consider:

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

If an application keeps a transaction open for several seconds, the connection remains unavailable to other requests using that pool slot.

Long-running transactions can reduce pool availability.

Good practices:

* Keep transactions short.
* Avoid external API calls inside transactions.
* Avoid unnecessary user interaction while holding a transaction open.
* Complete or roll back transactions promptly.
* Monitor idle-in-transaction sessions.

Inspect PostgreSQL sessions:

```sql
SELECT
    pid,
    state,
    xact_start,
    query_start,
    NOW() - xact_start AS transaction_duration,
    query
FROM pg_stat_activity
WHERE state = 'idle in transaction';
```

# 🗁 Connection Pool Exhaustion

Pool exhaustion occurs when all available connections are occupied and additional requests cannot acquire one.

Common causes include:

* Maximum pool size being too small.
* Long-running queries.
* Transactions remaining open.
* Connections not being released.
* Excessive application concurrency.
* Database overload.
* Connection leaks.

Example:

```text
Maximum Pool Size: 10

Busy Connections: 10
Idle Connections: 0
Waiting Requests: 25
```

New requests must wait until a connection becomes available.

If waiting exceeds the configured timeout, acquisition fails.

# 🗁 Connection Leaks

A connection leak occurs when application code acquires a connection but does not return it to the pool.

Incorrect:

```javascript
const client = await pool.connect();

await client.query(
    "SELECT * FROM users"
);

// Connection never released
```

Correct:

```javascript
const client = await pool.connect();

try {
    await client.query(
        "SELECT * FROM users"
    );
} finally {
    client.release();
}
```

Use structured cleanup with `try/finally` or an equivalent resource-management abstraction.

# 🗁 Connection Pool Monitoring

Monitor both pool-level and database-level metrics.

| Metric | Purpose |
| --- | --- |
| Total connections | Current pool connections |
| Active connections | Connections executing operations |
| Idle connections | Available connections |
| Waiting requests | Requests waiting for a connection |
| Acquisition latency | Time required to obtain a connection |
| Query duration | Database operation duration |
| Connection errors | Failed connection operations |
| Pool timeouts | Failed acquisition attempts |
| Connection creation rate | Frequency of new connections |
| Transaction duration | Time connections remain occupied by transactions |

For Node.js `pg`:

```javascript
console.log({
    total: pool.totalCount,
    idle: pool.idleCount,
    waiting: pool.waitingCount
});
```

These values help diagnose whether the application is waiting for database access or whether the database itself is processing queries slowly.

# 🗁 Connection Pooling in Serverless Applications

Serverless applications can create many short-lived execution environments.

For example:

```text
Function Instance 1 -> Pool
Function Instance 2 -> Pool
Function Instance 3 -> Pool
Function Instance 4 -> Pool
```

If every instance creates a large pool, the combined connection count can exceed database capacity.

Consider:

* Reusing clients where execution environments are reused.
* Keeping per-instance pools small.
* Using a managed connection proxy or external pooler.
* Limiting concurrent function execution.
* Monitoring aggregate connection demand.

A pool inside one function instance does not automatically coordinate with pools in other instances.

# 🗁 Connection Pooling Best Practices

* Use one appropriately managed pool per application process and database configuration.
* Avoid creating a new pool for every request.
* Set realistic maximum connection limits.
* Account for every application instance when calculating total connections.
* Configure acquisition timeouts.
* Keep transactions short.
* Release manually acquired connections reliably.
* Monitor active, idle, and waiting connections.
* Investigate connection leaks.
* Use parameterized queries.
* Avoid unnecessary long-lived idle sessions.
* Consider PgBouncer for PostgreSQL workloads that require connection multiplexing.
* Test pool settings under realistic concurrent workloads.
* Close pools gracefully during application shutdown.

# 🗁 Practical Exercise

Build a Node.js application using PostgreSQL and the `pg` package.

**Create a connection pool**

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    max: 5,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000
});

export default pool;
```

**Create a query endpoint**

```javascript
app.get("/users", async (req, res, next) => {
    try {
        const result = await pool.query(
            "SELECT id, name FROM users LIMIT 50"
        );

        res.json(result.rows);
    } catch (error) {
        next(error);
    }
});
```

**Inspect pool metrics**

```javascript
setInterval(() => {
    console.log({
        total: pool.totalCount,
        idle: pool.idleCount,
        waiting: pool.waitingCount
    });
}, 5000);
```

Then complete these tasks:

* Generate concurrent HTTP requests.
* Observe total and active database connections.
* Reduce the maximum pool size.
* Increase the number of concurrent requests.
* Observe waiting requests.
* Introduce a deliberately slow query in a test environment.
* Measure connection acquisition latency.
* Simulate a connection leak in a controlled test.
* Fix the leak using `finally`.
* Compare behavior before and after the correction.
* Experiment with different pool sizes.
* Document the impact on throughput and response latency.

# 🗁 Knowledge Check

* What is database connection pooling?
* Why is opening a connection for every request inefficient?
* What is the purpose of maximum pool size?
* What does minimum pool size control?
* What happens when all connections are occupied?
* What is connection acquisition timeout?
* What is connection pool exhaustion?
* What is a connection leak?
* Why must transactions use the same connection?
* Why should transactions be kept short?
* What is the difference between session and transaction pooling?
* What is PgBouncer?
* How can serverless applications create excessive database connections?
* Which metrics help diagnose pool exhaustion?
* How can Little's Law help estimate average connection demand?

# 🗁 Key Takeaways

* Connection pooling reuses database connections instead of creating new ones for every request.
* Pools reduce connection overhead and control database connection demand.
* Maximum pool size should account for all application instances.
* Acquisition timeouts prevent requests from waiting indefinitely.
* Transactions must use one connection from beginning to completion.
* Long-running transactions reduce connection availability.
* Connections must always be released after manual acquisition.
* PgBouncer provides connection pooling for PostgreSQL.
* Transaction pooling improves multiplexing but changes session behavior.
* Serverless applications require careful aggregate connection management.
* Monitoring pool utilization and waiting requests is essential for reliable applications.

# 🗁 Further Reading

* PostgreSQL Connection Settings: <https://www.postgresql.org/docs/current/runtime-config-connection.html>
* PostgreSQL `pg_stat_activity`: <https://www.postgresql.org/docs/current/monitoring-stats.html>
* PgBouncer Documentation: <https://www.pgbouncer.org/config.html>
* Node.js `pg` Pool API: <https://node-postgres.com/apis/pool>
* MySQL2 Documentation: <https://sidorares.github.io/node-mysql2/docs>
* Prisma Connection Management: <https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/databases-connections>
