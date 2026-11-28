# Database Clients

A database client is a software application or library that connects to a database server and allows users or applications to interact with stored data.

Database clients provide interfaces for executing queries, managing database objects, inspecting records, monitoring connections, and performing administrative tasks.

They are an essential part of database development because they make database operations easier to perform, inspect, and troubleshoot.

### 🖆 What You Will Learn

* Understand database clients and their purpose.
* Differentiate graphical and command-line database clients.
* Understand database drivers and connection protocols.
* Explore popular database management tools.
* Connect to relational and NoSQL databases.
* Execute queries and manage database objects.
* Understand database client security.
* Configure connections and connection profiles.
* Use database clients in development and production workflows.

# 🗁 Database Client Fundamentals

### 🖆 What Is a Database Client?

A database client is a tool or application that communicates with a database server.

It allows users or programs to perform database operations through a graphical interface, command-line interface, or programming interface.

Common operations include:

* Connecting to database servers.
* Executing SQL queries.
* Reading and modifying records.
* Creating and modifying tables.
* Managing indexes and constraints.
* Inspecting database schemas.
* Exporting and importing data.
* Managing users and permissions.
* Monitoring database activity.

### 🖆 Database Client vs Database Server

A database server stores and manages data. A database client sends requests to that server.

```text
+---------------------------+
|       Database Client     |
|                           |
|  SQL Editor               |
|  Schema Browser           |
|  Data Viewer              |
|  Connection Manager       |
+-------------+-------------+
              |
              | Database Protocol
              |
+-------------v-------------+
|       Database Server     |
|                           |
|  Query Processing         |
|  Storage Engine           |
|  Transaction Management   |
|  Authentication           |
|  Data Storage              |
+---------------------------+
```

Example:

A developer opens a database client, connects to PostgreSQL, and executes:

```sql
SELECT *
FROM users;
```

The client sends the query to the database server.

The server executes it and returns the result.

The client displays the returned records.

### 🖆 Database Client vs Database Driver

These terms are related but different.

**Database client**

A user-facing application or software component used to interact with a database.

Examples:

* DBeaver.
* pgAdmin.
* MongoDB Compass.
* Redis Insight.

**Database driver**

A software library that implements the communication required for an application to connect to a database.

Examples:

* `pg` for Node.js PostgreSQL applications.
* `mysql2` for Node.js MySQL applications.
* MongoDB Node.js driver.
* `ioredis` for Redis.

A graphical database client may use a database driver internally. An application uses a driver to communicate with the database without requiring a separate graphical client.

# 🗁 Types of Database Clients

### 🖆 Graphical Database Clients

Graphical database clients provide a visual interface for database operations.

They commonly include:

* SQL editors.
* Database explorers.
* Table and collection viewers.
* Query result grids.
* Schema diagrams.
* Import and export tools.
* Connection managers.
* Query execution history.

Examples:

* DBeaver.
* pgAdmin.
* MySQL Workbench.
* MongoDB Compass.
* Redis Insight.

Graphical clients are useful for development, database exploration, administration, and troubleshooting.

### 🖆 Command-Line Database Clients

Command-line clients allow users to interact with databases through terminal commands.

Examples:

| Database | Command-Line Client |
| --- | --- |
| PostgreSQL | `psql` |
| MySQL | `mysql` |
| MariaDB | `mariadb` |
| MongoDB | `mongosh` |
| Redis | `redis-cli` |
| SQLite | `sqlite3` |

Example PostgreSQL connection:

```bash
psql -h localhost -p 5432 -U postgres -d app_db
```

Example MySQL connection:

```bash
mysql -h localhost -P 3306 -u root -p
```

Example MongoDB connection:

```bash
mongosh "mongodb://localhost:27017/app_db"
```

Example Redis connection:

```bash
redis-cli -h localhost -p 6379
```

Command-line clients are particularly useful for automation, scripting, remote administration, and server troubleshooting.

### 🖆 Application-Based Database Clients

Applications often connect directly to databases through programming language drivers or database libraries.

Node.js PostgreSQL example:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  host: "localhost",
  port: 5432,
  database: "app_db",
  user: "app_user",
  password: process.env.DB_PASSWORD
});

const result = await pool.query(
  "SELECT id, name FROM users"
);

console.log(result.rows);
```

Unlike a graphical database client, the application uses the driver as part of its runtime.

### 🖆 Embedded Database Clients

Some database systems run directly within an application or process.

SQLite is a common example.

```bash
sqlite3 app.db
```

SQLite does not require a separate database server process for ordinary local database usage.

An application can interact with the database through an embedded library.

# 🗁 Popular Database Clients

### 🖆 DBeaver

<text> <escape>DBeaver</escape> </text> is a universal database management tool that supports many relational and NoSQL databases through drivers and extensions.

<badge color="success">Multi-database support</badge>

<text>Common capabilities:</text>

* SQL editor.
* Database navigator.
* Table and view management.
* Data editing.
* ER diagrams.
* Import and export.
* Query execution plans.
* Connection management.

<text>Commonly supported databases include:</text>

* PostgreSQL.
* MySQL.
* MariaDB.
* SQLite.
* Oracle Database.
* Microsoft SQL Server.
* MongoDB, depending on edition and extension support.

<text>Official website: [DBeaver](https://dbeaver.io/)</text>

### 🖆 pgAdmin

<text> <escape>pgAdmin</escape> </text> is a graphical administration and management tool designed specifically for PostgreSQL.

<badge color="info">PostgreSQL-focused</badge>

Capabilities:

* Browse databases and schemas.
* Create and modify tables.
* Execute SQL queries.
* Manage roles and permissions.
* Inspect indexes and constraints.
* View server activity.
* Manage backup and restore operations.
* Configure server connections.

Official website: [pgAdmin](https://www.pgadmin.org/)

### 🖆 MySQL Workbench

<text> <escape>MySQL Workbench</escape> </text> is a graphical tool for MySQL database development and administration.

Capabilities:

* SQL development.
* Database modeling.
* ER diagrams.
* Schema administration.
* User management.
* Data migration.
* Server status monitoring.

Official website: [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)

### 🖆 MongoDB Compass

<text> <escape>MongoDB Compass</escape> </text> is a graphical interface for working with MongoDB databases.

Capabilities:

* Browse databases and collections.
* Inspect BSON documents.
* Build query filters.
* Create aggregation pipelines.
* Manage indexes.
* Analyze schema patterns.
* View query performance information.

Official website: [MongoDB Compass](https://www.mongodb.com/products/tools/compass)

### 🖆 Redis Insight

<text> <escape>Redis Insight</escape> </text> is a graphical tool for exploring and managing Redis databases.

Capabilities:

* Browse Redis keys.
* Inspect data structures.
* Execute Redis commands.
* Analyze memory usage.
* Monitor database activity.
* Explore Redis Streams.
* Inspect slow queries and performance information.

Official website: [Redis Insight](https://redis.io/insight/)

### 🖆 Other Database Clients

| Tool | Primary Purpose |
| --- | --- |
| DataGrip | Database IDE |
| Azure Data Studio | Database development for supported Microsoft data services |
| SQL Server Management Studio | SQL Server administration |
| TablePlus | Graphical database management |
| Beekeeper Studio | Database GUI |
| HeidiSQL | Database management |
| MongoDB Shell | MongoDB command-line access |
| Redis CLI | Redis command-line access |

Tool support, licensing, and database compatibility can vary by version and edition.

# 🗁 Installing Database Clients

### 🖆 Installation Considerations

Before installing a database client, consider:

* Supported operating systems.
* Database compatibility.
* Required database drivers.
* Network access.
* Authentication methods.
* Security requirements.
* Licensing.
* Available extensions.
* Version compatibility.

### 🖆 Installing DBeaver

Download the appropriate installer:

[https://dbeaver.io/download/](https://dbeaver.io/download/)

After installation:

1. Open DBeaver.
2. Select New Database Connection.
3. Choose a database type.
4. Configure connection details.
5. Download the required driver if prompted.
6. Test the connection.
7. Save the connection profile.

### 🖆 Installing pgAdmin

Download pgAdmin:

[https://www.pgadmin.org/download/](https://www.pgadmin.org/download/)

After installation:

1. Start pgAdmin.
2. Open the server registration dialog.
3. Enter a server name.
4. Configure the connection parameters.
5. Enter authentication details.
6. Save the connection.

### 🖆 Installing MongoDB Compass

Download MongoDB Compass:

[https://www.mongodb.com/try/download/compass](https://www.mongodb.com/try/download/compass)

After installation:

1. Open MongoDB Compass.
2. Enter a MongoDB connection URI.
3. Configure authentication if required.
4. Connect to the database.
5. Browse collections and documents.

### 🖆 Installing Redis Insight

Download Redis Insight:

[https://redis.io/insight/](https://redis.io/insight/)

After installation:

1. Open Redis Insight.
2. Add a Redis database.
3. Enter the host and port.
4. Configure authentication and TLS if required.
5. Test the connection.
6. Open the database browser.

# 🗁 Database Connection Configuration

### 🖆 Connection Parameters

Most database clients require a set of connection parameters.

| Parameter | Description |
| --- | --- |
| Host | Database server hostname or IP address |
| Port | Database listening port |
| Database | Target database name |
| Username | Authentication username |
| Password | Authentication password |
| SSL/TLS | Transport encryption configuration |
| Authentication | Database authentication mechanism |
| Connection Timeout | Maximum time to establish a connection |

### 🖆 Common Database Ports

| Database | Default Port |
| --- | ---: |
| PostgreSQL | 5432 |
| MySQL | 3306 |
| MariaDB | 3306 |
| MongoDB | 27017 |
| Redis | 6379 |
| Microsoft SQL Server | 1433 |
| Oracle Database | 1521 |

These are defaults. Administrators can configure different ports.

### 🖆 Host Configuration

A database client may connect to a database running on the same machine:

```text
localhost
```

It may also connect to a remote server:

```text
192.168.1.100
```

Or use a DNS hostname:

```text
db.example.com
```

The database server must be configured to accept connections from the client, and network access must be available.

### 🖆 PostgreSQL Connection Example

```text
Host: localhost
Port: 5432
Database: app_db
Username: app_user
Password: ********
SSL Mode: Prefer
```

Equivalent connection URI:

```text
postgresql://app_user:password@localhost:5432/app_db
```

### 🖆 MySQL Connection Example

```text
Host: localhost
Port: 3306
Database: app_db
Username: app_user
Password: ********
```

Equivalent connection URI:

```text
mysql://app_user:password@localhost:3306/app_db
```

### 🖆 MongoDB Connection Example

```text
Host: localhost
Port: 27017
Database: app_db
```

Connection URI:

```text
mongodb://localhost:27017/app_db
```

For authenticated connections, the URI may include authentication information and an authentication database.

### 🖆 Redis Connection Example

```text
Host: localhost
Port: 6379
Username: default
Password: ********
```

Redis URI:

```text
redis://default:password@localhost:6379
```

For TLS connections, Redis clients commonly use the `rediss://` scheme.

# 🗁 Working with SQL Database Clients

### 🖆 Exploring Database Objects

A graphical SQL client typically provides a database navigator.

Example:

```text
app_db
|
+-- Schemas
|   |
|   +-- public
|       |
|       +-- Tables
|       |   +-- users
|       |   +-- products
|       |   +-- orders
|       |
|       +-- Views
|       +-- Functions
|       +-- Sequences
|
+-- Roles
```

The exact navigation structure depends on the database system and client.

### 🖆 Executing SQL Queries

Open the SQL editor and execute:

```sql
SELECT id, name, email
FROM users
ORDER BY id DESC;
```

The client displays the returned rows in a result grid.

### 🖆 Inserting Data

```sql
INSERT INTO users (
    name,
    email
)
VALUES (
    'John Doe',
    'john@example.com'
);
```

### 🖆 Updating Data

```sql
UPDATE users
SET name = 'John Smith'
WHERE id = 1;
```

### 🖆 Deleting Data

```sql
DELETE FROM users
WHERE id = 1;
```

### 🖆 Managing Transactions

A SQL client can execute transaction statements:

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

If an operation fails and the transaction remains active, it can be rolled back:

```sql
ROLLBACK;
```

Some graphical clients offer automatic transaction handling or configurable auto-commit behavior.

Understand the client's transaction mode before executing data modifications.

### 🖆 Viewing Query Execution Plans

Many database clients can display execution plans.

PostgreSQL example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'john@example.com';
```

For actual execution statistics:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'john@example.com';
```

The graphical plan viewer can help identify:

* Sequential scans.
* Index scans.
* Join operations.
* Sort operations.
* Estimated row counts.
* Actual execution times.

# 🗁 Working with NoSQL Database Clients

### 🖆 MongoDB Compass

MongoDB Compass allows developers to interact with document-oriented data.

Example document:

```json
{
  "_id": "user-101",
  "name": "John Doe",
  "email": "john@example.com",
  "status": "active"
}
```

Example query filter:

```json
{
  "status": "active"
}
```

Example projection:

```json
{
  "name": 1,
  "email": 1,
  "_id": 0
}
```

Example aggregation pipeline:

```json
[
  {
    "$match": {
      "status": "active"
    }
  },
  {
    "$group": {
      "_id": "$status",
      "total": {
        "$sum": 1
      }
    }
  }
]
```

### 🖆 Redis Insight

Redis Insight allows developers to inspect Redis keys and values.

Example commands:

```redis
SET user:101:name "John Doe"

HSET user:101 email "john@example.com" status "active"

LPUSH notifications "Welcome"

SADD active_users "user:101"
```

The graphical interface can display the underlying data structures and their contents.

### 🖆 Database-Specific Client Features

NoSQL clients may provide specialized interfaces for:

* Document editing.
* JSON inspection.
* Aggregation pipeline construction.
* Key browsing.
* Stream inspection.
* Index management.
* Memory analysis.
* Query profiling.

These capabilities are designed around the data model of each database system.

# 🗁 Database Import and Export

### 🖆 What Is Database Export?

Exporting creates a representation of database data or structure that can be transferred or stored.

Common export formats include:

* SQL.
* CSV.
* JSON.
* JSON Lines.
* BSON.
* XML.
* Database-specific backup formats.

### 🖆 Exporting SQL Query Results

Example:

```sql
SELECT id, name, email
FROM users;
```

A graphical client may provide an export option for the result set.

Typical workflow:

1. Execute the query.
2. Open the result grid.
3. Select Export.
4. Choose a format.
5. Configure columns and encoding.
6. Select a destination.
7. Execute the export.

### 🖆 Exporting PostgreSQL Data

Using `pg_dump`:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  -F c \
  -f app_db.backup
```

This creates a custom-format PostgreSQL backup.

### 🖆 Importing CSV Data

PostgreSQL example:

```sql
COPY users(name, email)
FROM '/path/to/users.csv'
WITH (
    FORMAT CSV,
    HEADER TRUE
);
```

The file path is interpreted by the PostgreSQL server process when using server-side `COPY`.

For a local client-side file, `psql` provides `\copy`:

```text
\copy users(name, email) FROM './users.csv' WITH (FORMAT CSV, HEADER TRUE)
```

### 🖆 Import and Export Best Practices

* Verify the source and destination.
* Check character encoding.
* Validate column mappings.
* Handle duplicate records.
* Check constraints and data types.
* Test large imports on a non-production environment.
* Protect exported files containing sensitive information.
* Use database backup tools for full recovery requirements rather than relying only on CSV exports.

# 🗁 Database Client Security

### 🖆 Secure Connection Configuration

Database clients should use secure communication when connecting across untrusted networks.

TLS can protect data transmitted between the client and database server.

Depending on the database system, connection configuration may include:

* CA certificates.
* Client certificates.
* Private keys.
* Certificate hostname verification.
* TLS version requirements.

### 🖆 Credential Management

Avoid storing passwords in:

* Plain-text configuration files.
* Source code repositories.
* Shared scripts.
* Public documentation.
* Unprotected environment files.

Use secure credential storage where supported.

### 🖆 Read-Only Connections

For inspection and reporting, a read-only database account can reduce accidental modification risks.

PostgreSQL example:

```sql
CREATE ROLE reporting_user
LOGIN
PASSWORD 'secure-password';

GRANT CONNECT
ON DATABASE app_db
TO reporting_user;

GRANT USAGE
ON SCHEMA public
TO reporting_user;

GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO reporting_user;
```

Default privileges should also be configured for future tables when required.

### 🖆 Production Access

Production database access should be controlled.

Recommended practices:

* Use individual accounts.
* Apply least-privilege permissions.
* Use read-only access when possible.
* Require secure transport.
* Audit administrative operations.
* Avoid sharing credentials.
* Limit network access.
* Use approved access mechanisms such as VPNs or bastion hosts.
* Avoid running destructive queries without review.

### 🖆 Query Safety

Before executing a destructive statement, inspect its target.

For example:

```sql
DELETE FROM users;
```

This deletes every row in the table.

A safer workflow is:

```sql
SELECT *
FROM users
WHERE status = 'inactive';
```

Review the affected records before executing a corresponding deletion.

For critical operations, use transactions where supported and appropriate.

# 🗁 Database Client Troubleshooting

### 🖆 Connection Refused

Possible causes:

* Database server is stopped.
* Incorrect host or port.
* Database is not listening on the expected interface.
* Firewall blocks the connection.
* Network route is unavailable.

Useful Linux checks:

```bash
ss -lntp
```

Test a TCP connection:

```bash
nc -vz localhost 5432
```

### 🖆 Authentication Failed

Possible causes:

* Incorrect username.
* Incorrect password.
* Unsupported authentication method.
* Incorrect authentication database.
* Database access rules reject the client.

For PostgreSQL, inspect:

* `pg_hba.conf`.
* Database role configuration.
* Authentication logs.
* Client authentication settings.

### 🖆 SSL or TLS Errors

Possible causes:

* Invalid CA certificate.
* Expired certificate.
* Hostname mismatch.
* Client and server TLS incompatibility.
* Incorrect certificate paths.

Verify certificate configuration and hostname validation requirements.

### 🖆 Query Execution Errors

Possible causes:

* SQL syntax errors.
* Missing database objects.
* Insufficient permissions.
* Constraint violations.
* Data type mismatches.
* Lock timeouts.
* Statement timeouts.

Read the complete error message and inspect the database server logs when necessary.

### 🖆 Slow Query Results

Possible causes:

* Missing or ineffective indexes.
* Expensive joins.
* Large result sets.
* Network latency.
* Database resource contention.
* Inefficient query plans.
* Client-side rendering limitations.

Use execution plans and database monitoring tools to identify the actual bottleneck.

### 🖆 Driver Errors

A graphical database client may require an additional driver.

If a connection fails because a driver is missing or incompatible:

1. Identify the required database driver.
2. Check the client and driver versions.
3. Install or update the driver.
4. Verify the connection configuration.
5. Test the connection again.

# 🗁 Database Clients in Development Workflows

### 🖆 Local Development

Developers commonly use database clients to:

* Inspect application data.
* Verify migrations.
* Debug queries.
* Test constraints.
* Explore database relationships.
* Examine indexes.
* Review query plans.

A typical local development environment:

```text
Developer Machine
|
+-- Application
|
+-- Database Server
|   |
|   +-- PostgreSQL
|   +-- Redis
|   +-- MongoDB
|
+-- Database Clients
    |
    +-- DBeaver
    +-- Redis Insight
    +-- MongoDB Compass
```

### 🖆 Team Collaboration

Database clients can help teams share:

* Connection configurations.
* SQL scripts.
* Database diagrams.
* Query examples.
* Development database environments.

However, shared connection profiles must not expose credentials.

### 🖆 Database Client vs ORM

Database clients and ORMs solve different problems.

| Aspect | Database Client | ORM |
| --- | --- | --- |
| Primary purpose | Direct database interaction | Application data access |
| Main users | Developers and administrators | Application developers |
| Interface | GUI, CLI, or direct query interface | Programming language API |
| Query execution | Usually manual or interactive | Usually application-driven |
| Schema management | May support manual management | Often includes migrations |
| Object mapping | Usually limited or optional | Core capability |
| Typical use | Debugging and administration | Application development |

Examples:

* DBeaver is a database client.
* Prisma is an ORM.
* TypeORM is an ORM.
* Sequelize is an ORM.
* `psql` is a PostgreSQL command-line client.

An application can use an ORM while developers use a graphical database client to inspect the same database.

# 🗁 Choosing the Right Database Client

### 🖆 Selection Criteria

Choose a database client based on:

* Database compatibility.
* Required administrative features.
* SQL editor capabilities.
* Query execution plan visualization.
* Import and export support.
* ER diagram support.
* Connection management.
* Security features.
* Operating system compatibility.
* Licensing and team requirements.

### 🖆 Suggested Tools by Database

| Database | Common Client |
| --- | --- |
| PostgreSQL | pgAdmin, DBeaver, DataGrip, `psql` |
| MySQL | MySQL Workbench, DBeaver, DataGrip, `mysql` |
| MariaDB | DBeaver, HeidiSQL, `mariadb` |
| MongoDB | MongoDB Compass, `mongosh` |
| Redis | Redis Insight, `redis-cli` |
| SQLite | DB Browser for SQLite, `sqlite3` |
| SQL Server | SSMS, Azure Data Studio, DBeaver |

### 🖆 Practical Tool Selection

For a multi-database development environment, DBeaver can provide a unified graphical interface.

For database-specific administration, native tools often expose more specialized features.

A command-line client remains valuable even when a graphical client is available because it is useful for scripting, remote operations, automation, and troubleshooting.

# 🗁 Practical Exercises

### 🖆 Exercise: Connect to PostgreSQL

1. Install PostgreSQL and pgAdmin or DBeaver.
2. Start the PostgreSQL server.
3. Create a database named `practice_db`.
4. Create a database user.
5. Configure a client connection.
6. Test the connection.
7. Execute a basic `SELECT` query.

### 🖆 Exercise: Manage Database Objects

Using a graphical client:

1. Create a `users` table.
2. Add a primary key.
3. Add a unique constraint to the email column.
4. Insert sample records.
5. Update one record.
6. Delete a test record.
7. Inspect the table structure.

### 🖆 Exercise: Explore MongoDB

1. Install MongoDB Compass.
2. Connect to a local MongoDB instance.
3. Create a database named `practice_db`.
4. Create a `users` collection.
5. Insert JSON documents.
6. Execute a filter query.
7. Create an index.
8. Build a simple aggregation pipeline.

### 🖆 Exercise: Explore Redis

1. Install Redis Insight.
2. Connect to a Redis instance.
3. Create a string key.
4. Create a hash.
5. Create a list.
6. Inspect key expiration.
7. Execute commands using the built-in command interface.

### 🖆 Exercise: Investigate a Slow Query

1. Connect to PostgreSQL using DBeaver or pgAdmin.
2. Execute a query against a sample table.
3. Inspect its execution plan.
4. Identify sequential scans and index scans.
5. Create an appropriate index.
6. Execute the query again.
7. Compare estimated and actual execution behavior.

# 🗁 Knowledge Check

1. What is a database client?
2. What is the difference between a database client and a database server?
3. How does a database driver differ from a graphical client?
4. What are the advantages of graphical database clients?
5. What are the advantages of command-line database clients?
6. What is DBeaver used for?
7. What is the primary purpose of pgAdmin?
8. What is MongoDB Compass?
9. What is Redis Insight?
10. What are the common database connection parameters?
11. What are the default ports for PostgreSQL, MySQL, MongoDB, and Redis?
12. What is a database connection URI?
13. How can a client execute SQL queries?
14. What is the purpose of query execution plans?
15. What is the difference between database export and database backup?
16. Why is TLS important for remote database connections?
17. Why should production access use least-privilege permissions?
18. How can connection-refused errors be investigated?
19. What is the difference between an ORM and a database client?
20. Why should developers understand both GUI and CLI database tools?

# 🗁 Key Takeaways

* Database clients provide interfaces for interacting with database servers.
* Clients can be graphical, command-line, application-based, or embedded.
* Database drivers implement communication between applications and database systems.
* DBeaver supports many database systems through drivers and extensions.
* pgAdmin specializes in PostgreSQL administration.
* MySQL Workbench provides MySQL development and management features.
* MongoDB Compass provides a graphical interface for MongoDB.
* Redis Insight helps inspect and manage Redis data.
* Connection profiles contain host, port, database, authentication, and security settings.
* Database clients support query execution, schema management, and data inspection.
* Import and export tools are not substitutes for a complete backup and recovery strategy.
* Secure database access requires appropriate credentials, permissions, and transport encryption.
* GUI and CLI tools complement each other.
* Database clients and ORMs have different responsibilities.

# 🗁 Further Reading

* [DBeaver Documentation](https://dbeaver.com/docs/dbeaver/)
* [pgAdmin Documentation](https://www.pgadmin.org/docs/)
* [MySQL Workbench Documentation](https://dev.mysql.com/doc/workbench/en/)
* [MongoDB Compass Documentation](https://www.mongodb.com/docs/compass/)
* [MongoDB Shell Documentation](https://www.mongodb.com/docs/mongodb-shell/)
* [Redis Insight Documentation](https://redis.io/docs/latest/develop/tools/insight/)
* [Redis CLI Documentation](https://redis.io/docs/latest/develop/tools/cli/)
* [PostgreSQL psql Documentation](https://www.postgresql.org/docs/current/app-psql.html)
* [SQLite Command-Line Shell](https://www.sqlite.org/cli.html)
