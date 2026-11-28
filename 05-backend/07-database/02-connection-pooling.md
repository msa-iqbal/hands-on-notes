# Database Connection Pooling

Database connection pooling is a technique that manages a collection of reusable database connections.

Instead of creating a new database connection every time an application executes a query, the application borrows an available connection from a pool, performs the operation, and returns the connection for reuse.

A database connection requires resources such as:

* Network sockets.
* Authentication and session initialization.
* Database server memory.
* Connection management overhead.
* Protocol communication.

Creating and closing connections repeatedly can introduce unnecessary overhead.

Connection pooling reduces this overhead by maintaining a controlled number of reusable connections.

# 🗁 Why Connection Pooling Is Important

Consider a backend application receiving 1,000 HTTP requests.

Without connection pooling, the application might attempt to create a separate database connection for every request.

This can cause:

* Excessive connection creation.
* Increased database server load.
* High memory consumption.
* Connection exhaustion.
* Authentication overhead.
* Poor application performance.

With connection pooling, the application can reuse a limited number of connections.

For example:

```text
Without Connection Pooling

Request 1 ──> New Connection ──> Database
Request 2 ──> New Connection ──> Database
Request 3 ──> New Connection ──> Database
Request 4 ──> New Connection ──> Database
Request 5 ──> New Connection ──> Database


With Connection Pooling

Request 1 ──┐
Request 2 ──┤
Request 3 ──┼──> Connection Pool ──> Database
Request 4 ──┤
Request 5 ──┘
```

The pool manages a limited number of database connections and distributes them among application operations.

# 🗁 How Connection Pooling Works

A connection pool manages the lifecycle of database connections.

The typical process is:

* The application starts.
* The connection pool is initialized.
* Connections are created when needed.
* A database operation requests a connection.
* The pool provides an available connection.
* The application executes the query.
* The connection is returned to the pool.
* Another operation can reuse it.

```text
             Application
                  |
                  v
          Request Connection
                  |
                  v
          +---------------+
          | Connection    |
          |     Pool      |
          +---------------+
             /    |    \
            /     |     \
           v      v      v
        Conn 1  Conn 2  Conn 3
           |      |      |
           +------+------+
                  |
                  v
             Database
```

The pool may create connections lazily when demand increases or initialize some connections in advance, depending on its configuration and implementation.

# 🗁 Connection Pool Lifecycle

A connection generally moves through several states.

**Creation**

The pool establishes a connection to the database server.

**Available**

The connection is idle and ready to be borrowed.

**Acquired**

An application operation temporarily owns the connection.

**In use**

The connection executes queries or participates in a transaction.

**Released**

The application returns the connection to the pool.

**Closed**

The connection is removed from the pool because of shutdown, expiration, errors, or pool-management policies.

Example:

```text
          Create
            |
            v
        Available
            |
            v
         Acquired
            |
            v
          In Use
            |
            v
         Released
            |
            v
        Available
```

A released connection is normally reused rather than physically disconnected.

# 🗁 Connection Pooling in Node.js

Node.js applications commonly use connection pools provided by database drivers or client libraries.

For PostgreSQL, the `pg` package provides a `Pool` implementation.

Install the package:

```bash
npm install pg
```

Create a connection pool:

```typescript
import { Pool } from "pg";

export const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT ?? 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,

  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});
```

The pool can now be reused across the application.

Example:

```typescript
import { pool } from "./database.js";

const result = await pool.query(
  "SELECT id, name FROM users WHERE id = $1",
  [1]
);

console.log(result.rows);
```

The `pool.query()` method acquires an available connection, executes the query, and releases the connection when the operation completes.

For a single independent query, this is usually the simplest approach.

# 🗁 Important Pool Configuration Options

Connection pools provide configuration options that control their behavior.

Common PostgreSQL `pg` pool options include:

| Option | Description |
| --- | --- |
| `max` | Maximum number of connections in the pool |
| `min` | Minimum number of connections maintained by the pool |
| `idleTimeoutMillis` | Time an idle connection can remain before removal |
| `connectionTimeoutMillis` | Maximum time to wait when establishing a connection |
| `maxUses` | Maximum number of times a connection can be used before being closed |
| `allowExitOnIdle` | Allows the Node.js process to exit when the pool is idle |

Example:

```typescript
const pool = new Pool({
  max: 20,
  min: 2,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
  maxUses: 7_500,
});
```

The appropriate values depend on:

* Database server capacity.
* Number of application instances.
* Query execution time.
* Application concurrency.
* Database workload.
* Deployment architecture.

Avoid selecting pool sizes arbitrarily.

# 🗁 Pool Size

Pool size determines how many database connections the pool can maintain or use concurrently.

For example:

```typescript
const pool = new Pool({
  max: 10,
});
```

This pool can use up to 10 database connections concurrently.

If 20 operations request connections simultaneously:

* Up to 10 operations can use connections.
* The remaining operations wait for connections to become available.
* Released connections can serve waiting operations.

The pool therefore limits the application's concurrent database connections.

However, a larger pool does not automatically improve performance.

Too many connections can increase:

* Database memory usage.
* CPU scheduling overhead.
* Lock contention.
* Context switching.
* Resource competition.

The optimal pool size should be determined through workload testing and database monitoring.

# 🗁 Calculating Total Database Connections

A common production mistake is configuring each application instance independently without considering the total connection count.

Suppose an application has:

```text
Application Instances: 4
Maximum Pool Size:     10
```

The theoretical maximum application connections are:

```text
4 × 10 = 40 connections
```

If another service uses 15 connections and administrative tools require 5, the database may need to support at least:

```text
40 + 15 + 5 = 60 connections
```

This is a simplified capacity calculation. Other consumers, operational overhead, and database-reserved connections must also be considered.

A practical planning formula is:

```text
Total Application Connections =
    Number of Instances × Pool Size
```

The result must fit within the database's connection budget.

Reserve capacity for:

* Administrative access.
* Monitoring.
* Background workers.
* Migration processes.
* Other services.
* Database maintenance.

# 🗁 Acquiring a Connection Manually

The `pg` package allows applications to acquire a connection directly from the pool.

```typescript
const client = await pool.connect();

try {
  const result = await client.query(
    "SELECT NOW()"
  );

  console.log(result.rows);
} finally {
  client.release();
}
```

The `release()` method returns the connection to the pool.

The `finally` block ensures that the connection is released even when the query fails.

This pattern is especially important when:

* Executing multiple related queries.
* Managing transactions.
* Using session-level database settings.
* Performing operations that require the same connection.

Never acquire a connection and forget to release it.

A leaked connection remains unavailable to other operations and can eventually exhaust the pool.

# 🗁 Transactions and Connection Pooling

A database transaction must execute on the same database connection.

This is important because transaction state belongs to the connection.

Example:

```typescript
const client = await pool.connect();

try {
  await client.query("BEGIN");

  await client.query(
    `
      UPDATE accounts
      SET balance = balance - $1
      WHERE id = $2
    `,
    [100, 1]
  );

  await client.query(
    `
      UPDATE accounts
      SET balance = balance + $1
      WHERE id = $2
    `,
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

Do not use `pool.query()` separately for each statement in a transaction.

Each `pool.query()` call can acquire a different connection, so the statements may not share the same transaction.

For production code, rollback handling should preserve the original error even if the rollback itself fails. A broken connection should also be removed from the pool rather than returned as healthy.

# 🗁 Connection Acquisition Timeout

A pool may become fully occupied when many operations request connections simultaneously.

If no connection becomes available, new operations may wait.

Example:

```typescript
const pool = new Pool({
  max: 5,
  connectionTimeoutMillis: 5_000,
});
```

If a new connection cannot be established within the configured timeout, the connection attempt fails.

The timeout helps prevent requests from waiting indefinitely.

It is important to distinguish:

* Connection acquisition timeout.
* Database connection establishment timeout.
* Query execution timeout.
* HTTP request timeout.

These are different operations and may require separate configuration.

A connection acquisition timeout does not necessarily mean that the database server is unavailable. It may mean that all connections are currently occupied.

# 🗁 Idle Connections

An idle connection is a connection that is currently not executing a query.

Connection pools generally retain some idle connections for reuse.

Example:

```typescript
const pool = new Pool({
  max: 10,
  idleTimeoutMillis: 30_000,
});
```

With this configuration, an idle connection may be closed after approximately 30 seconds, subject to the driver's pool behavior.

Idle connection management helps balance:

* Connection reuse.
* Database resource consumption.
* Application response time.

Too short an idle timeout can cause frequent connection creation.

Too long an idle timeout can keep unnecessary connections open.

# 🗁 Handling Connection Errors

Database connections can fail because of:

* Database server restarts.
* Network interruptions.
* Authentication failures.
* Connection limits.
* Database maintenance.
* Infrastructure problems.

With `pg`, applications can listen for errors on idle pooled clients:

```typescript
pool.on("error", (error) => {
  console.error(
    "Unexpected error on idle database client:",
    error
  );
});
```

This is important because an idle pooled connection can encounter an error without an active query being responsible for it.

Applications should also handle errors from individual queries and connection acquisition.

Do not assume that a pool guarantees database availability.

A pool manages connections; it does not eliminate network failures or database outages.

# 🗁 Connection Pool Monitoring

Monitoring provides visibility into pool usage and potential bottlenecks.

The `pg` pool exposes useful properties:

```typescript
console.log({
  total: pool.totalCount,
  idle: pool.idleCount,
  waiting: pool.waitingCount,
});
```

These values represent:

| Metric | Meaning |
| --- | --- |
| `totalCount` | Total clients currently managed by the pool |
| `idleCount` | Clients currently idle |
| `waitingCount` | Operations waiting for a client |

Example:

```typescript
setInterval(() => {
  console.log("Database pool metrics:", {
    total: pool.totalCount,
    idle: pool.idleCount,
    waiting: pool.waitingCount,
  });
}, 10_000);
```

This is a basic illustration. Production applications should use their monitoring and metrics infrastructure instead of relying on console output or unmanaged intervals.

Useful metrics include:

* Total connections.
* Active connections.
* Idle connections.
* Waiting requests.
* Connection acquisition latency.
* Query execution duration.
* Connection creation failures.
* Connection timeouts.
* Pool utilization.

A consistently high waiting count may indicate that the pool is undersized, queries are slow, or connections are not being released correctly.

# 🗁 Connection Pool Exhaustion

Connection pool exhaustion occurs when all available connections are occupied and new operations cannot acquire one.

Example:

```text
Pool Maximum: 5

Request 1 ──> Connection 1
Request 2 ──> Connection 2
Request 3 ──> Connection 3
Request 4 ──> Connection 4
Request 5 ──> Connection 5

Request 6 ──> Waiting
Request 7 ──> Waiting
Request 8 ──> Waiting
```

Common causes include:

* Long-running queries.
* Unreleased connections.
* Transactions that remain open too long.
* Excessive application concurrency.
* Too-small pool configuration.
* Database overload.

Solutions include:

* Release manually acquired connections.
* Optimize slow queries.
* Keep transactions short.
* Configure appropriate timeouts.
* Monitor waiting operations.
* Adjust pool size based on database capacity.
* Apply backpressure or limit concurrent database work.

Increasing pool size without investigating the root cause can make database overload worse.

# 🗁 Connection Pooling in Multiple Application Instances

Production applications often run multiple instances behind a load balancer.

Each instance may maintain its own connection pool.

Example:

```text
                Load Balancer
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       App 1        App 2        App 3
          |           |           |
          v           v           v
       Pool 1       Pool 2       Pool 3
          |           |           |
          +-----------+-----------+
                      |
                      v
                  Database
```

If each application instance has a maximum pool size of 10 and there are 3 instances, the application may use up to 30 database connections.

When instances scale horizontally, the total connection count increases.

Pool configuration must therefore account for autoscaling and the maximum number of simultaneously running instances, not only the usual instance count.

# 🗁 Connection Pooling and Database Proxies

For systems with many application instances, a database proxy or external connection pooler may help manage database connections.

Examples include:

* PgBouncer.
* Amazon RDS Proxy.
* Cloud SQL connectors and pooling integrations, depending on the database platform.
* Other managed database proxy services.

A proxy can manage client connections and database server connections separately.

```text
Application Instances
        |
        v
Application Pools
        |
        v
Database Proxy / Pooler
        |
        v
Database Server
```

This can reduce the number of direct connections reaching the database server.

However, proxy pooling modes have different transaction and session semantics.

For example, transaction pooling may not preserve session-level state between transactions. Applications must be compatible with the chosen pooling mode.

A proxy is not a substitute for correct application pool configuration.

# 🗁 Connection Pooling with MySQL

The `mysql2` package supports connection pools.

Install:

```bash
npm install mysql2
```

Create a pool:

```typescript
import mysql from "mysql2/promise";

export const pool = mysql.createPool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT ?? 3306),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,

  waitForConnections: true,
  connectionLimit: 10,
  queueLimit: 0,
});
```

Execute a query:

```typescript
const [rows] = await pool.execute(
  "SELECT id, name FROM users WHERE id = ?",
  [1]
);

console.log(rows);
```

Important options:

| Option | Purpose |
| --- | --- |
| `connectionLimit` | Maximum number of pool connections |
| `waitForConnections` | Whether requests wait when the pool is full |
| `queueLimit` | Maximum number of queued requests; `0` means unlimited |
| `host` | Database hostname |
| `port` | Database port |

MySQL uses `?` placeholders for parameterized values in this API.

# 🗁 Connection Pooling with MongoDB

MongoDB drivers also manage reusable connections.

The MongoDB Node.js driver maintains connection pools associated with server connections.

Example:

```typescript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  process.env.MONGODB_URI!,
  {
    maxPoolSize: 20,
    minPoolSize: 2,
    maxIdleTimeMS: 30_000,
    waitQueueTimeoutMS: 5_000,
  }
);

await client.connect();

const database = client.db("app_db");

const users = database.collection("users");

const result = await users.findOne({
  email: "muhammad@example.com",
});
```

Important options:

| Option | Purpose |
| --- | --- |
| `maxPoolSize` | Maximum connections in a pool |
| `minPoolSize` | Minimum connections maintained |
| `maxIdleTimeMS` | Maximum idle time before a connection may be removed |
| `waitQueueTimeoutMS` | Maximum time an operation waits for a connection |

The MongoDB driver manages pools for server connections as part of its topology-aware connection management.

For production applications, create and reuse a `MongoClient` rather than constructing a new client for every request.

# 🗁 Connection Pooling and Serverless Applications

Serverless applications introduce additional connection-management challenges.

A serverless platform may create many short-lived or concurrent execution environments.

If every environment creates a large database pool, the total number of database connections can grow rapidly.

Example:

```text
100 Serverless Instances
        |
        v
Each Instance: 10 Connections
        |
        v
Potential Total: 1,000 Connections
```

This can overwhelm the database.

Possible strategies include:

* Use smaller pools per execution environment.
* Reuse database clients across warm invocations.
* Use a managed database proxy.
* Use an external connection pooler.
* Limit serverless concurrency.
* Consider database services designed for serverless workloads.

The correct approach depends on the platform's execution model and database provider.

# 🗁 Connection Pooling Best Practices

* Create a shared pool instead of creating a pool for every request.
* Configure pool size according to database capacity.
* Account for all application instances.
* Use connection acquisition timeouts.
* Release manually acquired connections in `finally` blocks.
* Use one connection for all statements in a transaction.
* Keep transactions short.
* Monitor active, idle, and waiting connections.
* Handle idle connection errors.
* Avoid excessive retry loops.
* Close the pool during graceful shutdown.
* Use a database proxy when the architecture requires it.
* Test connection behavior under realistic concurrent workloads.
* Avoid increasing pool size without identifying the bottleneck.

# 🗁 Common Connection Pooling Mistakes

* Creating a new connection pool for every request.
* Configuring an unnecessarily large pool.
* Ignoring the total connection count across application instances.
* Forgetting to release manually acquired connections.
* Using different connections for statements in one transaction.
* Allowing transactions to remain open for too long.
* Ignoring waiting requests and connection timeouts.
* Treating connection pooling as a replacement for query optimization.
* Assuming idle connections can never fail.
* Failing to close the pool during application shutdown.
* Using incompatible session-dependent behavior with transaction-level proxy pooling.

# 🗁 Key Takeaways

* Connection pooling manages reusable database connections.
* It reduces connection creation overhead.
* A pool limits concurrent database connections.
* Pool size must account for every application instance.
* `pool.query()` is convenient for independent PostgreSQL queries.
* Manual connection acquisition is necessary for transactions and connection-specific operations.
* Every manually acquired connection must be released.
* Connection exhaustion can result from slow queries, leaked connections, or excessive concurrency.
* Monitoring pool metrics helps identify bottlenecks.
* Database proxies can help manage large connection workloads.
* Serverless architectures require careful connection management.
* Connection pooling improves resource management but does not replace database optimization.

# 🗁 Practical Exercises

* Install PostgreSQL and the Node.js `pg` package.
* Create a connection pool with a maximum of five connections.
* Execute multiple concurrent database queries.
* Monitor total, idle, and waiting connections.
* Acquire a connection manually and release it using `finally`.
* Implement a transaction using one acquired connection.
* Simulate connection pool exhaustion.
* Configure connection acquisition timeouts.
* Compare different pool sizes under concurrent workloads.
* Observe how slow queries affect waiting requests.
* Implement pool error monitoring.
* Close the connection pool during graceful application shutdown.
* Calculate the total database connection budget for multiple application instances.
* Explore PgBouncer and its pooling modes.

# 🗁 Further Reading

* [node-postgres Connection Pooling](https://node-postgres.com/features/pooling)
* [node-postgres Pool API](https://node-postgres.com/apis/pool)
* [MySQL2 Documentation](https://sidorares.github.io/node-mysql2/)
* [MongoDB Node.js Driver Connection Pools](https://www.mongodb.com/docs/drivers/node/current/connect/connection-options/connection-pools/)
* [PgBouncer Documentation](https://www.pgbouncer.org/)
* [PostgreSQL Connection Settings](https://www.postgresql.org/docs/current/runtime-config-connection.html)
