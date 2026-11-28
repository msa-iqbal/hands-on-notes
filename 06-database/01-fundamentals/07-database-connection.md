# Database Connection

A **database connection** is an active communication channel between a database client and a database server.

Applications, command-line tools, graphical database clients, and database drivers establish connections to interact with databases.

Through a database connection, a client can:

* Authenticate with a database server.
* Execute SQL queries or database commands.
* Retrieve and modify stored data.
* Start, commit, and roll back transactions.
* Receive database errors and responses.
* Maintain communication with the database server.

Database connections are fundamental to application development because most backend applications depend on databases to store and retrieve persistent information.

# 🗁 How a Database Connection Works

A database connection follows a client-server communication process.

```text
Application / Database Client
             |
             v
     Connection Request
             |
             v
      Database Server
             |
             v
       Authentication
             |
             v
      Connection Established
             |
             v
        Execute Queries
             |
             v
       Receive Results
             |
             v
       Close Connection
```

Consider a Node.js application connecting to PostgreSQL.

The application provides:

* Database hostname.
* Port number.
* Database name.
* Username.
* Password.
* Optional SSL configuration.

The PostgreSQL server receives the connection request and performs authentication.

If authentication succeeds and the connection is accepted, the application can execute queries.

# 🗁 Database Connection Components

A database connection depends on several components.

**Database Client**

The client initiates the connection.

Examples:

* `psql`
* pgAdmin
* DBeaver
* Node.js `pg`
* Prisma

**Database Server**

The server accepts connections and processes database requests.

Examples:

* PostgreSQL
* MySQL
* MongoDB
* Redis

**Network**

The client and server communicate through a network.

The connection may use:

* Localhost.
* A private network.
* A public network.
* A VPN.
* A Unix domain socket.

**Database Protocol**

A protocol defines how clients and servers exchange information.

Examples:

* PostgreSQL frontend/backend protocol.
* MySQL client/server protocol.
* MongoDB wire protocol.
* Redis RESP protocol.

**Authentication**

Authentication verifies the identity of the connecting client.

Common authentication methods include:

* Password authentication.
* SCRAM authentication.
* Certificate authentication.
* Operating-system-based authentication.
* Cloud-provider identity authentication.

**Connection Configuration**

Configuration determines how the connection is established and maintained.

It includes host, port, credentials, database name, SSL settings, timeouts, and other options.

# 🗁 Database Connection Parameters

A database client typically requires several connection parameters.

| Parameter | Description | PostgreSQL Example |
| --- | --- | --- |
| Host | Database server address | `localhost` |
| Port | Database listening port | `5432` |
| Database | Target database name | `my_database` |
| Username | Database account | `postgres` |
| Password | Account credential | Environment variable |
| SSL Mode | TLS connection behavior | `require` |
| Connection Timeout | Maximum connection establishment time | `5 seconds` |
| Application Name | Identifies the connecting application | `backend-api` |

**Host**

The hostname or IP address identifies the database server.

Examples:

```text
localhost
127.0.0.1
192.168.1.100
db.example.com
```

`localhost` generally refers to the local machine.

**Port**

The port identifies the service endpoint on the database server.

Common default ports:

| Database | Default Port |
| --- | ---: |
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MongoDB | 27017 |
| Redis | 6379 |
| Microsoft SQL Server | 1433 |
| Oracle Database | 1521 |

A database server can use a non-default port if configured accordingly.

**Database Name**

The database name identifies the database the client wants to access.

For example:

```text
my_database
```

**Username and Password**

These credentials are used during authentication.

The account must also have the required permissions to access the requested database and perform the desired operations.

# 🗁 Connection Strings

A connection string combines database connection parameters into a single string.

Applications commonly use connection strings because they simplify configuration management.

**PostgreSQL connection string:**

```text
postgresql://postgres:password@localhost:5432/my_database
```

General structure:

```text
postgresql://USERNAME:PASSWORD@HOST:PORT/DATABASE
```

**MySQL connection string:**

```text
mysql://root:password@localhost:3306/my_database
```

**MongoDB connection string:**

```text
mongodb://username:password@localhost:27017/my_database
```

**Redis connection string:**

```text
redis://username:password@localhost:6379
```

The exact syntax and supported options depend on the database system and client library.

Connection strings may also include query parameters.

Example:

```text
postgresql://postgres:password@localhost:5432/my_database?sslmode=require
```

This example requests an SSL-enabled PostgreSQL connection.

Passwords containing special URL characters must be URL-encoded when included in a connection URI.

# 🗁 Establishing a PostgreSQL Connection Using psql

PostgreSQL provides `psql`, an interactive terminal client.

Connect to a database:

```bash
psql -h localhost -p 5432 -U postgres -d my_database
```

The options represent:

* `-h`: Database server hostname.
* `-p`: Database server port.
* `-U`: Database username.
* `-d`: Database name.

Alternatively, use a connection string:

```bash
psql "postgresql://postgres:password@localhost:5432/my_database"
```

After connecting, check the connection information:

```text
\conninfo
```

Execute a query:

```sql
SELECT current_database(), current_user;
```

Disconnect:

```text
\q
```

# 🗁 Establishing a PostgreSQL Connection Using Node.js

Node.js applications commonly use the `pg` package to connect to PostgreSQL.

Install the package:

```bash
npm install pg
```

Configure environment variables:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=my_database
DB_USER=postgres
DB_PASSWORD=your_password
```

Create a connection:

```javascript
import pg from "pg";

const { Client } = pg;

const client = new Client({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
});

try {
  await client.connect();

  console.log("Connected to PostgreSQL.");

  const result = await client.query(
    "SELECT NOW() AS current_time"
  );

  console.log(result.rows);
} catch (error) {
  console.error("Database connection failed:", error);
} finally {
  await client.end();
}
```

The `connect()` method establishes the connection.

The `query()` method sends SQL statements to PostgreSQL.

The `end()` method closes the connection.

For a simple script or short-lived task, a standalone client can be appropriate.

For a long-running backend application, a connection pool is generally preferable.

# 🗁 Database Connection Pooling

**Connection pooling** is a technique that maintains a collection of reusable database connections.

Instead of establishing a new database connection for every application request, the application borrows an available connection from the pool.

When the operation finishes, the connection is returned to the pool for reuse.

Without connection pooling:

```text
Request 1 -> Create Connection -> Query -> Disconnect

Request 2 -> Create Connection -> Query -> Disconnect

Request 3 -> Create Connection -> Query -> Disconnect
```

With connection pooling:

```text
                 Connection Pool
                /       |       \
               v        v        v
          Connection Connection Connection
               \        |        /
                \       |       /
                 Application
                      |
                      v
                Incoming Requests
```

Connection pooling reduces connection establishment overhead and helps control the number of database connections used by an application.

**Creating a PostgreSQL connection pool:**

```javascript
import pg from "pg";

const { Pool } = pg;

export const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000,
});
```

Configuration options:

| Option | Purpose |
| --- | --- |
| `max` | Maximum number of connections in the pool |
| `min` | Minimum number of connections to maintain |
| `idleTimeoutMillis` | Maximum idle time before an unused connection is closed |
| `connectionTimeoutMillis` | Maximum time to wait when establishing a connection |

The actual options supported depend on the driver and its version.

**Executing a query through the pool:**

```javascript
const result = await pool.query(
  "SELECT id, name FROM users WHERE active = $1",
  [true]
);

console.log(result.rows);
```

The pool automatically acquires an available connection and releases it after the query completes.

**Using a dedicated connection from the pool:**

Some operations require multiple statements to execute through the same database connection.

For example, transactions must use the same connection from `BEGIN` through `COMMIT` or `ROLLBACK`.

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

The `release()` method returns the connection to the pool.

Failing to release a borrowed connection can eventually exhaust the pool and prevent other requests from accessing the database.

# 🗁 Connection Pool Configuration

Choosing an appropriate pool size is important for application performance and database stability.

Suppose an application has:

* Maximum pool size: 10.
* Application instances: 3.
* Database connection limit: 100.

The application's maximum potential connection usage is:

```text
10 connections x 3 instances = 30 connections
```

This does not include connections used by database administrators, monitoring tools, background workers, or other applications.

A useful planning formula is:

```text
Total Application Connections =
Pool Size x Application Instances
```

Pool configuration should consider:

* Database connection limits.
* Number of application instances.
* Expected concurrent requests.
* Query execution duration.
* Background jobs and workers.
* Connections reserved for administration.
* Database server memory and workload.

A larger pool does not automatically improve performance. Excessive connections can increase resource consumption and contention.

# 🗁 Persistent vs Short-Lived Connections

Database connections can be managed in different ways.

**Short-Lived Connections**

A short-lived connection is created for a particular operation or task and closed afterward.

Example:

```javascript
const client = new Client(config);

await client.connect();

try {
  const result = await client.query(
    "SELECT NOW()"
  );

  console.log(result.rows);
} finally {
  await client.end();
}
```

Typical use cases:

* One-time scripts.
* Database maintenance tasks.
* Small command-line utilities.
* Short-running jobs.

**Persistent Connections**

A persistent connection remains open for repeated database operations.

Typical use cases:

* Long-running backend services.
* Worker processes.
* Applications that repeatedly query the database.

Persistent connections are commonly managed through connection pools.

| Short-Lived Connection | Persistent Connection |
| --- | --- |
| Established for a limited task | Maintained for repeated operations |
| Closed after the task | Reused while the application runs |
| Repeated connection overhead | Reduced connection overhead |
| Suitable for one-time scripts | Suitable for long-running services |

# 🗁 Database Connection Limits

Database servers usually impose limits on the number of simultaneous connections.

For example, PostgreSQL provides the `max_connections` configuration parameter.

Inspect the current setting:

```sql
SHOW max_connections;
```

Check the number of active connections:

```sql
SELECT COUNT(*)
FROM pg_stat_activity;
```

View connection information:

```sql
SELECT
  pid,
  usename,
  datname,
  application_name,
  client_addr,
  state
FROM pg_stat_activity;
```

Common connection states include:

* `active`: Currently executing a query.
* `idle`: Waiting for another client command.
* `idle in transaction`: A transaction is open but not currently executing a query.
* Other states may represent startup or background activity.

Connection limits help protect the server from excessive resource consumption.

When the limit is reached, new connections may be rejected until existing connections are released.

# 🗁 Local and Remote Database Connections

A database client can connect to a database server running on the same machine or on another machine.

**Local Connection**

A local connection is established between a client and a database server running on the same computer.

Example:

```text
Application
    |
    v
localhost:5432
    |
    v
PostgreSQL Server
```

Typical host values:

```text
localhost
127.0.0.1
```

Local connections are common during development and testing.

**Remote Connection**

A remote connection connects to a database server running on another machine.

Example:

```text
Backend Application
        |
        | Network
        v
  192.168.1.100:5432
        |
        v
 PostgreSQL Server
```

Remote database connections require appropriate network configuration.

Common requirements include:

* Database server listening on an accessible interface.
* Correct hostname or IP address.
* Firewall rules permitting the connection.
* Database access rules allowing the client.
* Valid authentication credentials.
* Appropriate TLS/SSL configuration.

For PostgreSQL, relevant configuration settings include:

```text
listen_addresses
port
```

Client access is also controlled by `pg_hba.conf`.

Changing a database server's listening interface or access rules should be done deliberately and according to the deployment's network security requirements.

# 🗁 TCP Connections and Unix Domain Sockets

Database clients may connect through different communication mechanisms.

**TCP/IP Connections**

TCP connections communicate through IP addresses and ports.

Example:

```bash
psql -h 127.0.0.1 -p 5432 -U postgres
```

TCP is commonly used for remote database connections and can also be used locally.

**Unix Domain Sockets**

Unix domain sockets provide local inter-process communication on Unix-like operating systems.

Example:

```bash
psql -h /var/run/postgresql -U postgres
```

The socket directory depends on the PostgreSQL installation and operating-system configuration.

Unix domain sockets are local to the machine and do not provide remote network connectivity.

The `psql` client may use a Unix domain socket when no hostname is specified on systems where the socket is available.

# 🗁 Database Connection Authentication

Authentication verifies the identity of a database client.

Different database systems support different authentication mechanisms.

PostgreSQL commonly supports:

**Password Authentication**

The client provides a username and password.

**SCRAM-SHA-256**

A challenge-response authentication mechanism that avoids sending the actual password directly over the connection.

**Certificate Authentication**

The client presents a trusted certificate to establish its identity.

**Peer Authentication**

On supported Unix-like systems, PostgreSQL can identify a local operating-system user through peer authentication.

PostgreSQL authentication rules are configured through `pg_hba.conf`.

Example:

```text
# TYPE  DATABASE      USER       ADDRESS          METHOD

local   all           all                         peer

host    all           all        127.0.0.1/32     scram-sha-256

host    all           all        ::1/128          scram-sha-256
```

These rules determine which clients can connect, which databases and users they can access, and which authentication method is required.

Authentication and authorization are separate concepts.

* Authentication answers: Who are you?
* Authorization answers: What are you allowed to do?

# 🗁 TLS/SSL Database Connections

TLS (Transport Layer Security) protects communication between a database client and server.

It provides encryption and can also support server identity verification and client certificate authentication.

Without encryption, network traffic may be exposed to interception depending on the network environment.

For PostgreSQL, connection security can be controlled through SSL modes.

Common modes include:

| SSL Mode | Behavior |
| --- | --- |
| `disable` | Uses no TLS |
| `allow` | Tries a non-TLS connection first |
| `prefer` | Tries TLS first, then may fall back |
| `require` | Requires TLS |
| `verify-ca` | Requires TLS and verifies the certificate authority |
| `verify-full` | Verifies the certificate authority and server hostname |

Example connection string:

```text
postgresql://app_user:password@db.example.com:5432/app_db?sslmode=verify-full
```

For production systems, certificate verification is important because encryption alone does not guarantee that the client is connected to the intended server.

The appropriate configuration depends on the database provider and certificate infrastructure.

# 🗁 Connection Timeouts

A connection timeout defines how long a client waits while attempting to establish a connection.

For example:

```javascript
const pool = new Pool({
  connectionTimeoutMillis: 5000,
});
```

This configures the client to stop waiting after approximately five seconds when establishing a connection cannot complete.

Timeouts help prevent application requests from waiting indefinitely.

It is useful to distinguish between:

* Connection timeout: Time allowed to establish a connection.
* Query timeout: Time allowed for a query to execute.
* Idle timeout: Time an unused connection can remain open.
* Request timeout: Time allowed for an application request to complete.

These settings control different stages of application and database communication.

# 🗁 Connection Errors and Troubleshooting

Connection problems can originate from the client, server, network, authentication configuration, or resource limits.

**Connection Refused**

Example:

```text
ECONNREFUSED 127.0.0.1:5432
```

Possible causes:

* PostgreSQL is not running.
* The server is listening on another port.
* The hostname points to the wrong machine.
* The server is not accepting TCP connections.

Check the service:

```bash
sudo systemctl status postgresql
```

Check the listening port:

```bash
ss -lntp | grep 5432
```

**Connection Timeout**

Possible causes:

* Firewall blocks the connection.
* Network routing is incorrect.
* Server is unreachable.
* Database server is overloaded.
* DNS resolution is delayed or failing.

Test PostgreSQL availability:

```bash
pg_isready -h localhost -p 5432
```

**Authentication Failed**

Example:

```text
password authentication failed for user "postgres"
```

Possible causes:

* Incorrect username.
* Incorrect password.
* Authentication rules do not permit the connection.
* Incorrect database authentication configuration.

Check credentials and the relevant `pg_hba.conf` rule.

**Database Does Not Exist**

Example:

```text
database "my_database" does not exist
```

Verify the requested database name:

```sql
SELECT datname
FROM pg_database;
```

**Too Many Connections**

Example:

```text
too many clients already
```

Possible causes:

* Application creates connections without releasing them.
* Connection pools are configured too large.
* Too many application instances are running.
* Long-lived idle connections consume available slots.

Inspect current connections:

```sql
SELECT
  usename,
  datname,
  state,
  COUNT(*)
FROM pg_stat_activity
GROUP BY usename, datname, state;
```

Review pool configuration and connection lifecycle management.

**SSL Errors**

Possible causes:

* Missing certificates.
* Incorrect certificate authority.
* Hostname mismatch.
* Incompatible SSL settings.
* Server does not support the requested configuration.

Verify the database provider's TLS configuration and certificate chain.

# 🗁 Connection Management Best Practices

* Use connection pooling for long-running backend applications.
* Configure pool sizes according to database capacity.
* Set reasonable connection timeouts.
* Release borrowed connections after use.
* Keep transactions short.
* Avoid leaving connections idle inside open transactions.
* Use TLS for remote database communication.
* Verify server certificates where appropriate.
* Store connection credentials in environment variables or a secrets manager.
* Avoid logging passwords and complete connection strings.
* Use separate database accounts for applications and administration.
* Monitor active, idle, and waiting connections.
* Handle connection failures gracefully.
* Recreate failed connections when appropriate rather than assuming a broken connection remains usable.
* Close pools during application shutdown.
* Use a database proxy or managed pooling service when the architecture requires centralized connection management.

# 🗁 Practical Exercises

**Exercise: Establish a Local Connection**

* Install PostgreSQL.
* Start the PostgreSQL service.
* Connect using `psql`.
* Inspect the connection information.
* Execute a query to display the current database and user.
* Disconnect from the database.

**Exercise: Connect Using Node.js**

* Create a Node.js project.
* Install the `pg` package.
* Configure database credentials using environment variables.
* Create a standalone PostgreSQL client.
* Execute a SQL query.
* Handle connection errors.
* Close the connection.

**Exercise: Implement Connection Pooling**

* Replace the standalone client with a connection pool.
* Configure the maximum number of connections.
* Set connection and idle timeouts.
* Execute multiple queries through the pool.
* Borrow a dedicated connection.
* Execute a transaction.
* Release the connection.
* Close the pool when the application shuts down.

**Exercise: Inspect PostgreSQL Connections**

Execute:

```sql
SELECT
  pid,
  usename,
  application_name,
  client_addr,
  state
FROM pg_stat_activity;
```

Identify:

* Database usernames.
* Application names.
* Client IP addresses.
* Active connections.
* Idle connections.

**Exercise: Simulate Connection Failures**

Test the following scenarios:

* Connect using an incorrect port.
* Connect using an incorrect password.
* Connect to a nonexistent database.
* Stop the PostgreSQL service and attempt a connection.
* Configure an intentionally short connection timeout.

Observe the errors and identify their causes.

# 🗁 Knowledge Check

* What is a database connection?
* What happens when a database client connects to a server?
* What information is normally required to establish a database connection?
* What is a connection string?
* What is the difference between a local and remote database connection?
* What is the difference between TCP/IP and Unix domain sockets?
* What is database connection pooling?
* Why is connection pooling useful for backend applications?
* What happens when a borrowed connection is not released?
* Why must all statements in a database transaction use the same connection?
* What is the purpose of `max_connections` in PostgreSQL?
* What is the difference between authentication and authorization?
* What is the purpose of `pg_hba.conf`?
* Why is TLS important for remote database connections?
* What is the difference between a connection timeout and a query timeout?
* How can you inspect active PostgreSQL connections?

# 🗁 Key Takeaways

* A database connection establishes communication between a client and a database server.
* Connection parameters include hostname, port, database, username, and authentication information.
* Connection strings provide a convenient way to configure database access.
* Database clients can connect through TCP/IP or local Unix domain sockets.
* Authentication verifies the identity of the client.
* Authorization controls the operations that the authenticated client can perform.
* Connection pooling allows applications to reuse database connections.
* Transactions require a consistent connection throughout their execution.
* Database servers impose connection limits to manage resource consumption.
* TLS protects database communication across networks.
* Proper connection management improves application reliability, security, and performance.

# 🗁 Further Reading

* [PostgreSQL Documentation — Database Connection Control Functions](https://www.postgresql.org/docs/current/functions-admin.html)
* [PostgreSQL Documentation — Connection Strings](https://www.postgresql.org/docs/current/libpq-connect.html)
* [PostgreSQL Documentation — Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
* [PostgreSQL Documentation — SSL Support](https://www.postgresql.org/docs/current/ssl-tcp.html)
* [node-postgres Documentation — Pooling](https://node-postgres.com/features/pooling)
* [node-postgres Documentation — Connecting](https://node-postgres.com/features/connecting)
