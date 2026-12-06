# Database Connection Pool Exhausted

Database connection pool exhaustion occurs when an application has no available database connections to serve new requests.

Applications commonly use connection pools to reuse established database connections instead of creating a new connection for every database operation.

A connection pool maintains a controlled collection of database connections. When application code needs database access, it borrows an available connection, executes its operation, and returns the connection to the pool.

When all connections are occupied, new requests must wait until a connection becomes available. If the waiting period exceeds the configured timeout, the application reports a connection acquisition failure.

Common symptoms include:

* Database connection acquisition timeouts.
* API requests failing intermittently.
* Application response times increasing.
* Background jobs becoming stuck.
* Requests waiting for database connections.
* Database connection counts reaching configured limits.
* Application logs reporting pool exhaustion.
* Increased request failures during traffic spikes.
* Database connections remaining active or idle for too long.
* Application instances becoming unhealthy.

Common causes include:

* Connection leaks.
* Connections not being returned to the pool.
* Long-running database queries.
* Transactions remaining open too long.
* Database lock waits.
* Connection pool size being too small.
* Excessive application concurrency.
* Too many application instances.
* Database connection limits being reached.
* Slow external operations inside transactions.
* Incorrect connection lifecycle management.
* Database server overload.

Connection pool exhaustion may originate in the application, the database, or the interaction between them.

Increasing the pool size without identifying the underlying cause can make the database overload worse.

# 🗁 Understand Database Connection Pooling

A connection pool manages reusable database connections.

Without connection pooling, an application may create a new database connection for every request.

```text
Application Request
       |
       v
Create Database Connection
       |
       v
Execute Query
       |
       v
Close Connection
```

Creating connections repeatedly introduces authentication, network, and resource-management overhead.

With connection pooling:

```mermaid id="b8w3qk"
flowchart TD
    A["Application Request"] --> B["Connection Pool"]
    B --> C{"Available Connection?"}
    C -->|Yes| D["Borrow Connection"]
    D --> E["Execute Database Query"]
    E --> F["Return Connection"]
    F --> B
    C -->|No| G["Wait in Connection Queue"]
    G --> H{"Acquisition Timeout?"}
    H -->|No| B
    H -->|Yes| I["Connection Acquisition Failure"]
```

The pool maintains connections and makes them available to multiple application requests over time.

# 🗁 Understand Connection Pool Components

A connection pool commonly includes the following settings:

| Setting | Purpose |
|---|---|
| Minimum pool size | Minimum number of maintained connections |
| Maximum pool size | Maximum number of simultaneous pooled connections |
| Connection timeout | Maximum time to wait for an available connection |
| Idle timeout | Maximum idle duration before a connection may be removed |
| Maximum lifetime | Maximum age of a connection |
| Validation query | Query used to verify connection health |
| Leak detection | Detects connections held longer than expected |
| Acquisition queue | Requests waiting for an available connection |

Names and behavior differ between connection pool implementations.

# 🗁 Understand How Pool Exhaustion Occurs

Assume an application has a maximum pool size of 10 connections.

Ten concurrent operations borrow all available connections.

A new request arrives and attempts to acquire another connection.

Because all connections are occupied, the request waits.

If an existing operation finishes and returns its connection, the waiting request can continue.

If no connection becomes available before the acquisition timeout, the request fails.

```mermaid id="i7c0vx"
sequenceDiagram
    participant A as Application
    participant P as Connection Pool
    participant DB as Database

    A->>P: Request connections
    P->>DB: Maintain 10 connections
    A->>P: Borrow connection 1-10
    P-->>A: Connections allocated

    A->>P: Request another connection
    P-->>A: No connection available
    A->>P: Wait for available connection

    DB-->>P: Operation completes
    P-->>A: Connection returned
    P-->>A: Connection allocated
```

Pool exhaustion is a resource-capacity problem, but the actual cause may be that connections are held too long or never returned.

# 🗁 Identify Connection Pool Exhaustion Errors

Error messages depend on the programming language, database driver, and pool implementation.

Common examples include:

Java with HikariCP:

```text
Connection is not available,
request timed out after 30000ms.
```

Node.js with PostgreSQL:

```text
Timeout acquiring a connection from the pool
```

Python SQLAlchemy:

```text
QueuePool limit of size 5 overflow 10 reached,
connection timed out
```

PHP applications may report:

```text
SQLSTATE[08004] [1040]
Too many connections
```

Other common symptoms include:

```text
Connection acquisition timeout
Pool exhausted
Maximum pool size reached
Too many database connections
Unable to obtain JDBC connection
```

Collect the complete error message, timestamp, application instance, request context, and pool metrics.

# 🗁 Diagnose Application and Database Symptoms Separately

Pool exhaustion and database connection exhaustion are related but different conditions.

| Condition | Meaning |
|---|---|
| Application pool exhausted | The application has no free connection in its local pool |
| Database connection limit reached | The database refuses additional connections |
| Connection leak | Application code fails to return a borrowed connection |
| Slow query | A connection remains occupied while a query executes |
| Lock wait | A connection remains occupied while waiting for another transaction |
| Network interruption | Connections may become unusable or fail validation |

An application pool can be exhausted even when the database has unused connection capacity.

Likewise, the database can reach its connection limit while individual application pools still have room to grow.

# 🗁 Troubleshoot PostgreSQL Connection Pool Exhaustion

PostgreSQL provides session information through `pg_stat_activity`.

# 🗁 Inspect PostgreSQL Active Connections

Connect to PostgreSQL:

```bash
psql -U postgres -d appdb
```

Inspect connection counts:

```sql
SELECT
    count(*) AS total_connections,
    count(*) FILTER (
        WHERE state = 'active'
    ) AS active_connections,
    count(*) FILTER (
        WHERE state = 'idle'
    ) AS idle_connections,
    count(*) FILTER (
        WHERE state = 'idle in transaction'
    ) AS idle_in_transaction
FROM pg_stat_activity;
```

This provides a quick overview of current session states.

# 🗁 Inspect Connections by Database

```sql
SELECT
    datname,
    count(*) AS connection_count
FROM pg_stat_activity
GROUP BY datname
ORDER BY connection_count DESC;
```

Identify which databases consume the most connections.

# 🗁 Inspect Connections by Application

```sql
SELECT
    application_name,
    usename,
    client_addr,
    state,
    count(*) AS connection_count
FROM pg_stat_activity
GROUP BY
    application_name,
    usename,
    client_addr,
    state
ORDER BY connection_count DESC;
```

This helps identify applications or client hosts consuming excessive connections.

# 🗁 Inspect Long-Running PostgreSQL Sessions

```sql
SELECT
    pid,
    usename,
    application_name,
    client_addr,
    state,
    now() - backend_start AS connection_age,
    now() - xact_start AS transaction_age,
    now() - query_start AS query_age,
    wait_event_type,
    wait_event,
    query
FROM pg_stat_activity
WHERE pid <> pg_backend_pid()
ORDER BY xact_start NULLS LAST;
```

Investigate:

* Long-running queries.
* Idle transactions.
* Sessions waiting for locks.
* Connections that remain open unexpectedly.
* Sessions from terminated or unhealthy application instances.

# 🗁 Inspect PostgreSQL Connection Limits

```sql
SHOW max_connections;
```

Inspect reserved connection settings:

```sql
SHOW superuser_reserved_connections;
```

On PostgreSQL versions that support it, inspect reserved slots:

```sql
SHOW reserved_connections;
```

The number of usable connections depends on the configured limits, reserved slots, user permissions, and PostgreSQL version.

Do not assume that the entire `max_connections` value is available to ordinary application users.

# 🗁 Inspect PostgreSQL Connection Usage

```sql
SELECT
    max_conn.setting::int AS max_connections,
    current_conn.count AS current_connections,
    max_conn.setting::int - current_conn.count AS remaining_connections
FROM
    (
        SELECT setting
        FROM pg_settings
        WHERE name = 'max_connections'
    ) max_conn,
    (
        SELECT count(*) AS count
        FROM pg_stat_activity
    ) current_conn;
```

This provides a simple estimate of remaining connection capacity.

The result does not account for every permission or reserved-slot restriction.

# 🗁 Configure PostgreSQL Connection Limits

Inspect the current configuration:

```sql
SHOW max_connections;
```

A configuration example:

```ini
max_connections = 200
```

PostgreSQL generally requires a server restart for changes to `max_connections`.

Do not increase this value without reviewing available memory, workload characteristics, and expected connection demand.

Every PostgreSQL backend consumes server resources.

# 🗁 Investigate PostgreSQL Idle Transactions

Idle transactions can retain locks and other resources.

```sql
SELECT
    pid,
    usename,
    application_name,
    state,
    now() - xact_start AS transaction_age,
    query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY xact_start;
```

If the application frequently leaves transactions idle, inspect its transaction lifecycle.

Consider configuring an appropriate timeout:

```sql
ALTER DATABASE appdb
SET idle_in_transaction_session_timeout = '60s';
```

This can terminate abandoned idle transactions, but it should not replace fixing application connection management.

# 🗁 Terminate a Problematic PostgreSQL Session

If a session is confirmed to be abandoned or harmful, an authorized administrator can terminate it.

```sql
SELECT pg_terminate_backend(12345);
```

Replace `12345` with the actual backend PID.

Before termination:

* Identify the owning application.
* Check whether a transaction is active.
* Confirm whether the operation can safely be interrupted.
* Understand the effect on application requests.
* Verify that the session is genuinely stuck or abandoned.

Terminating a session may roll back its active transaction.

Do not routinely terminate sessions merely because they are idle.

# 🗁 Troubleshoot MySQL Connection Pool Exhaustion

MySQL exposes connection information through server variables, status counters, and process-list information.

# 🗁 Inspect MySQL Connection Usage

```sql
SHOW STATUS LIKE 'Threads_connected';
SHOW STATUS LIKE 'Threads_running';
SHOW STATUS LIKE 'Max_used_connections';
SHOW VARIABLES LIKE 'max_connections';
```

Important values:

| Variable | Meaning |
|---|---|
| `Threads_connected` | Currently open connections |
| `Threads_running` | Connections executing work rather than sleeping |
| `Max_used_connections` | Highest simultaneous connection count since server startup or status reset |
| `max_connections` | Configured maximum simultaneous connections |

A high `Threads_connected` value indicates substantial connection usage, but it does not automatically mean all connections are actively executing queries.

# 🗁 Inspect MySQL Process List

```sql
SHOW FULL PROCESSLIST;
```

Review:

* Long-running queries.
* Sleeping connections.
* Lock waits.
* Repeated queries.
* Connections from unexpected application hosts.
* Sessions that remain open longer than expected.

Inspect connection counts by user and host:

```sql
SELECT
    USER,
    HOST,
    COMMAND,
    COUNT(*) AS connection_count
FROM information_schema.PROCESSLIST
GROUP BY USER, HOST, COMMAND
ORDER BY connection_count DESC;
```

# 🗁 Inspect MySQL Connection Limits

```sql
SHOW VARIABLES LIKE 'max_connections';
```

Inspect current usage:

```sql
SHOW STATUS LIKE 'Threads_connected';
```

MySQL also provides a reserved administrative connection for eligible administrative access in supported configurations.

Do not assume that every application can use the reserved administrative connection.

# 🗁 Increase MySQL Connection Capacity

A temporary global configuration change:

```sql
SET GLOBAL max_connections = 300;
```

Persistent configuration:

```ini
[mysqld]
max_connections = 300
```

The global change affects the running server. The configuration-file change persists across restarts.

Before increasing the connection limit:

* Review available memory.
* Inspect current connection usage.
* Estimate application instance count.
* Evaluate connection pool sizes.
* Investigate connection leaks.
* Review database workload.
* Monitor server resource consumption.

Increasing `max_connections` without adequate resources can increase memory pressure and reduce database stability.

# 🗁 Identify MySQL Idle Connections

Inspect sleeping sessions:

```sql
SELECT
    ID,
    USER,
    HOST,
    DB,
    COMMAND,
    TIME,
    STATE
FROM information_schema.PROCESSLIST
WHERE COMMAND = 'Sleep'
ORDER BY TIME DESC;
```

Long-idle sessions may be normal when applications use connection pooling.

Investigate them when their count is unexpectedly high or when application connection lifecycle behavior is incorrect.

# 🗁 Troubleshoot Java HikariCP Connection Pools

HikariCP is a commonly used JDBC connection pool.

# 🗁 Inspect HikariCP Configuration

Example Spring Boot configuration:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/appdb
    username: appuser
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
      leak-detection-threshold: 60000
```

Important properties:

| Property | Purpose |
|---|---|
| `maximum-pool-size` | Maximum number of connections in the pool |
| `minimum-idle` | Minimum number of idle connections maintained |
| `connection-timeout` | Maximum time to wait for a connection |
| `idle-timeout` | Maximum idle time before an eligible connection is removed |
| `max-lifetime` | Maximum lifetime of a connection |
| `leak-detection-threshold` | Logs a warning when a connection is held too long |

These values are examples, not universal production defaults.

# 🗁 Enable HikariCP Metrics

HikariCP exposes pool metrics through supported monitoring integrations.

Useful metrics include:

* Active connections.
* Idle connections.
* Total connections.
* Pending connection requests.
* Connection acquisition duration.
* Connection usage duration.
* Connection creation failures.

With Spring Boot Actuator and Micrometer configured, inspect the available metrics:

```text
hikaricp.connections.active
hikaricp.connections.idle
hikaricp.connections.max
hikaricp.connections.pending
hikaricp.connections.acquire
hikaricp.connections.usage
```

Metric names and availability depend on the Micrometer version and monitoring configuration.

A growing pending-request count is a strong indicator that application demand exceeds currently available pool capacity.

# 🗁 Detect HikariCP Connection Leaks

A common connection leak occurs when application code borrows a connection but fails to close it.

Problematic JDBC code:

```java
Connection connection = dataSource.getConnection();

PreparedStatement statement =
    connection.prepareStatement(
        "SELECT * FROM users"
    );

ResultSet resultSet = statement.executeQuery();

// Connection and resources are not closed.
```

Improved implementation:

```java
String sql = "SELECT * FROM users";

try (
    Connection connection = dataSource.getConnection();
    PreparedStatement statement =
        connection.prepareStatement(sql);
    ResultSet resultSet = statement.executeQuery()
) {
    while (resultSet.next()) {
        System.out.println(
            resultSet.getString("email")
        );
    }
}
```

Try-with-resources ensures that JDBC resources are closed when execution leaves the block.

When using frameworks or transaction managers, follow their connection lifecycle rules rather than manually closing framework-managed connections.

# 🗁 Configure HikariCP Leak Detection

```yaml
spring:
  datasource:
    hikari:
      leak-detection-threshold: 60000
```

HikariCP logs a warning when a connection remains checked out beyond the configured threshold.

Leak detection is diagnostic. A warning does not necessarily prove a permanent connection leak; a legitimately long-running operation may also exceed the threshold.

# 🗁 Troubleshoot Node.js PostgreSQL Connection Pools

Node.js applications commonly use the `pg` package and its `Pool` implementation.

# 🗁 Configure a Node.js PostgreSQL Pool

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
    host: process.env.DB_HOST,
    port: 5432,
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,

    max: 10,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000
});

export default pool;
```

Important properties:

| Property | Purpose |
|---|---|
| `max` | Maximum pool size |
| `idleTimeoutMillis` | Time before an idle connection can be closed |
| `connectionTimeoutMillis` | Maximum time to wait for connection acquisition |

# 🗁 Inspect Node.js Pool Metrics

The `pg` pool exposes useful properties:

```javascript
console.log({
    total: pool.totalCount,
    idle: pool.idleCount,
    waiting: pool.waitingCount
});
```

Interpretation:

* `total`: Total connections currently maintained.
* `idle`: Connections available for reuse.
* `waiting`: Requests waiting for an available connection.

If `waiting` increases continuously while `idle` remains zero, investigate long-running queries, connection leaks, and excessive concurrency.

# 🗁 Release Node.js Client Connections

Problematic code:

```javascript
const client = await pool.connect();

const result = await client.query(
    "SELECT * FROM users"
);

// Missing client.release()
```

Improved implementation:

```javascript
const client = await pool.connect();

try {
    const result = await client.query(
        "SELECT * FROM users"
    );

    console.log(result.rows);
} finally {
    client.release();
}
```

Always release a borrowed client, including when a query fails.

# 🗁 Use Node.js Pool Query for Simple Operations

For a single query, use the pool directly:

```javascript
const result = await pool.query(
    "SELECT * FROM users WHERE id = $1",
    [1001]
);
```

The pool manages connection acquisition and release for this operation.

For multiple statements that must execute within one transaction, borrow one client and explicitly release it.

```javascript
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

For production code, ensure rollback failures are also handled and do not hide the original transaction error.

# 🗁 Troubleshoot Python SQLAlchemy Connection Pools

SQLAlchemy manages database connections through its engine and pool implementation.

# 🗁 Configure SQLAlchemy Pool Settings

```python
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql+psycopg://appuser:password@localhost/appdb",
    pool_size=10,
    max_overflow=5,
    pool_timeout=30,
    pool_recycle=1800,
    pool_pre_ping=True
)
```

Important options:

| Option | Purpose |
|---|---|
| `pool_size` | Number of persistent pooled connections |
| `max_overflow` | Additional temporary connections permitted |
| `pool_timeout` | Maximum time to wait for a connection |
| `pool_recycle` | Maximum connection age before recycling on checkout |
| `pool_pre_ping` | Tests connection liveness before use |

The maximum simultaneous connection count for this engine can reach:

```text
pool_size + max_overflow
```

For the example:

```text
10 + 5 = 15 connections
```

This calculation applies to one engine instance, not the entire application deployment.

# 🗁 Use SQLAlchemy Connection Context Managers

Recommended:

```python
from sqlalchemy import text

with engine.connect() as connection:
    result = connection.execute(
        text("SELECT * FROM users")
    )

    for row in result:
        print(row)
```

The context manager returns the connection to the pool when the block exits.

For transactional operations:

```python
from sqlalchemy import text

with engine.begin() as connection:
    connection.execute(
        text("""
            UPDATE accounts
            SET balance = balance - :amount
            WHERE id = :account_id
        """),
        {
            "amount": 100,
            "account_id": 1001
        }
    )
```

The transaction is committed when the block completes successfully and rolled back if an exception occurs.

# 🗁 Inspect SQLAlchemy Pool Status

```python
print(engine.pool.status())
```

This provides a textual summary of pool capacity and usage.

Investigate the output alongside application request metrics and database session information.

# 🗁 Configure PHP PDO Connection Management

PHP applications using PDO should ensure connections and transactions are managed correctly.

Example:

```php
<?php

$pdo = new PDO(
    "pgsql:host=localhost;port=5432;dbname=appdb",
    "appuser",
    getenv("DB_PASSWORD"),
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_PERSISTENT => false
    ]
);

try {
    $statement = $pdo->prepare(
        "SELECT * FROM users WHERE id = :id"
    );

    $statement->execute([
        "id" => 1001
    ]);

    $user = $statement->fetch(PDO::FETCH_ASSOC);
} finally {
    $statement = null;
    $pdo = null;
}
```

Persistent connections behave differently from ordinary PDO connections and must be evaluated in the context of the PHP runtime and deployment model.

For PHP-FPM, each worker process can maintain its own database connection. Total potential connections therefore depend on worker count and application architecture.

# 🗁 Calculate Application-Wide Connection Demand

A frequent configuration mistake is sizing each application pool independently without considering the total number of application instances.

Example:

```text
Application instances: 5
Maximum pool size: 20

Potential connections:
5 × 20 = 100
```

If another service uses 30 connections and administrative operations require additional capacity, the database must accommodate the combined demand.

A practical capacity estimate is:

```text
Total potential connections =
    Application instance count
    × Maximum pool size per instance
    + Other service connections
    + Operational reserve
```

Example:

| Component | Potential connections |
|---|---:|
| Web application: 5 instances × 20 | 100 |
| Background workers | 20 |
| Reporting service | 10 |
| Monitoring and administration | 10 |
| Operational reserve | 20 |
| Total planned capacity | 160 |

The database connection limit must be evaluated against the total demand.

The calculation should account for autoscaling, deployment overlap, failover, and temporary connection spikes.

# 🗁 Identify the Root Cause

Use the following table to narrow down the problem.

| Observation | Possible cause | Investigation |
|---|---|---|
| Active connections remain near maximum | High concurrent workload | Inspect request volume and query duration |
| Idle connections increase continuously | Pool sizing or lifecycle issue | Inspect application connection management |
| Pending requests increase | Pool capacity unavailable | Inspect active and idle pool metrics |
| Connections remain borrowed for a long time | Long-running queries or connection leaks | Enable leak detection and inspect query duration |
| Database connection count reaches its limit | Excessive total connection demand | Calculate all application pool capacities |
| Lock waits increase | Transactions retain connections while waiting | Inspect blocking sessions |
| Failures occur only during traffic spikes | Insufficient capacity or slow database processing | Perform load testing |
| Connections fail after a period of inactivity | Stale connections or network timeout | Review validation and lifetime settings |

# 🗁 Fix Connection Leaks

A connection leak occurs when application code borrows a connection but fails to return it to the pool.

Common reasons include:

* Missing `finally` blocks.
* Missing resource cleanup.
* Exceptions bypassing connection release.
* Transactions that are never completed.
* Incorrect ORM session management.
* Manual connection handling mixed with framework-managed transactions.

Use:

* Java try-with-resources.
* Node.js `try/finally`.
* Python context managers.
* Framework-managed transactions.
* Consistent connection lifecycle conventions.

Monitor connection usage duration to identify operations that hold connections unexpectedly long.

# 🗁 Reduce Connection Hold Time

The connection hold time is the period between borrowing a connection and returning it to the pool.

Reduce it by:

* Optimizing slow queries.
* Avoiding unnecessary database round trips.
* Performing independent calculations outside transactions.
* Avoiding external API calls while holding database connections.
* Reducing transaction duration.
* Limiting unnecessary result-set processing.
* Streaming large result sets when appropriate.

A connection pool can become exhausted even when individual queries are relatively fast if application code holds connections long after database operations finish.

# 🗁 Configure Pool Size Carefully

A larger pool allows more concurrent database operations, but it also increases database resource consumption.

A smaller pool can limit database concurrency but may create application-side waiting under heavy workloads.

Choose pool size based on:

* Database server capacity.
* Application instance count.
* Query execution time.
* Request concurrency.
* Transaction duration.
* Workload characteristics.
* Database connection limits.
* Available memory.

Do not use the maximum database connection limit as the maximum pool size for every application instance.

# 🗁 Use Connection Pooling Infrastructure

For applications with many instances, an external connection pooler can reduce the number of direct database connections.

PostgreSQL options include:

* PgBouncer.
* Pgpool-II.

A connection pooler can manage client connections and reuse a smaller number of database server connections.

Important considerations:

* Transaction pooling changes connection semantics.
* Session-level settings may not behave as expected under transaction pooling.
* Prepared statements and temporary objects require compatibility review.
* Connection limits must be configured at both the application and pooler layers.
* Monitoring must cover client connections and server connections separately.

Connection pooling infrastructure does not eliminate connection leaks inside application code.

# 🗁 Configure Connection Timeouts

Connection acquisition timeouts limit how long requests wait for a connection.

Example PostgreSQL Node.js configuration:

```javascript
const pool = new Pool({
    max: 10,
    connectionTimeoutMillis: 5000,
    idleTimeoutMillis: 30000
});
```

Example SQLAlchemy configuration:

```python
engine = create_engine(
    DATABASE_URL,
    pool_size=10,
    max_overflow=5,
    pool_timeout=10
)
```

Example HikariCP configuration:

```yaml
spring:
  datasource:
    hikari:
      connection-timeout: 10000
```

Timeouts should match application latency requirements.

A short timeout can fail requests quickly during temporary contention. A long timeout can cause requests to accumulate and consume application resources.

# 🗁 Monitor Connection Pool Health

Track the following metrics continuously:

| Metric | Why it matters |
|---|---|
| Active connections | Shows current connection usage |
| Idle connections | Shows available pool capacity |
| Maximum connections | Shows configured capacity |
| Pending requests | Identifies acquisition pressure |
| Acquisition latency | Measures time required to obtain a connection |
| Connection usage duration | Identifies long-held connections |
| Connection creation failures | Reveals connection establishment problems |
| Database active sessions | Shows actual database workload |
| Database idle sessions | Helps identify excessive idle connections |
| Lock wait duration | Reveals connections blocked by database contention |

Alert on sustained pool saturation, growing pending queues, and acquisition timeouts rather than relying only on a single connection-count threshold.

# 🗁 Troubleshooting Decision Tree

```mermaid id="5e5qaz"
flowchart TD
    A["Application Reports Pool Exhaustion"] --> B["Inspect Application Pool Metrics"]
    B --> C{"Are All Connections Occupied?"}
    C -->|No| D["Inspect Connection Acquisition and Network Errors"]
    C -->|Yes| E["Inspect Connection Hold Duration"]
    E --> F{"Are Connections Held Too Long?"}
    F -->|Yes| G["Investigate Slow Queries, Lock Waits, and Transactions"]
    F -->|No| H{"Are Connections Being Returned?"}
    H -->|No| I["Fix Connection Lifecycle and Resource Cleanup"]
    H -->|Yes| J["Calculate Total Connection Demand"]
    J --> K{"Does Demand Exceed Capacity?"}
    K -->|Yes| L["Tune Pool Size and Application Concurrency"]
    K -->|No| M["Inspect Database Limits and Connection Failures"]
    G --> N["Load Test and Monitor"]
    I --> N
    L --> N
    M --> N
    D --> N
    N --> O{"Pool Stable?"}
    O -->|Yes| P["Deploy and Continue Monitoring"]
    O -->|No| B
```

# 🗁 Verification Checklist

After resolving connection pool exhaustion, verify:

* [ ] Application connection pool metrics are available.
* [ ] Active and idle connections are monitored.
* [ ] Pending connection requests are monitored.
* [ ] Connection acquisition latency is acceptable.
* [ ] Connection leaks have been investigated.
* [ ] Connections are released after successful operations.
* [ ] Connections are released after exceptions.
* [ ] Transactions are committed or rolled back correctly.
* [ ] Long-running queries have been investigated.
* [ ] Lock waits have been investigated.
* [ ] Application-wide connection demand has been calculated.
* [ ] Database connection limits have been reviewed.
* [ ] Pool size is appropriate for each application instance.
* [ ] Connection timeout settings are appropriate.
* [ ] Database server memory and CPU usage are acceptable.
* [ ] Load testing has been performed.
* [ ] Connection acquisition failures have decreased.
* [ ] Application requests complete successfully.
* [ ] Monitoring and alerting are configured.

# 🗁 Summary

Database connection pool exhaustion occurs when an application cannot obtain an available database connection from its pool.

The underlying problem may be connection leaks, long-running queries, lock waits, excessive concurrency, or insufficient connection capacity.

The most effective troubleshooting process is to:

1. Inspect application pool metrics.
2. Identify active, idle, and pending connection counts.
3. Inspect database session activity.
4. Find long-running queries and transactions.
5. Detect connections that are not being returned.
6. Calculate total connection demand across all application instances.
7. Tune pool size and database limits carefully.
8. Reduce connection hold time.
9. Configure appropriate acquisition timeouts.
10. Perform load testing and monitor connection behavior.

The long-term solution is proper connection lifecycle management, efficient database operations, and balanced connection capacity across the entire application deployment.
