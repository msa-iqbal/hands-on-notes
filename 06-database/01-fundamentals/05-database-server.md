# Database Server

A database server is a system that runs database management software and provides database services to applications, users, and other clients.

It receives database requests, processes queries, manages stored information, enforces security rules, and returns results to connected clients.

In modern application development, database servers are essential infrastructure components. They allow multiple applications and users to access persistent data through a centralized and controlled system.

For example, an e-commerce application may use a PostgreSQL database server to manage customers, products, orders, payments, and inventory.

# 🗁 What Is a Database Server?

A database server is a computer system or software service responsible for managing database operations and responding to client requests.

It typically runs a DBMS that provides:

* Database creation and management.
* Query processing and execution.
* Data storage and retrieval.
* Transaction management.
* User authentication.
* Access control.
* Concurrency management.
* Backup and recovery mechanisms.
* Performance optimization.

A database server can run on:

* A physical server.
* A virtual machine.
* A cloud computing instance.
* A container.
* A managed cloud database platform.
* A local development machine.

The term database server can refer to the machine hosting the database software or, more generally, the database service itself.

# 🗁 Database Server vs Database vs DBMS

These three terms are related but represent different concepts.

| Concept | Meaning | Example |
|---|---|---|
| Database server | System or service that provides database functionality | PostgreSQL running on a server |
| DBMS | Software that manages databases | PostgreSQL |
| Database | Organized collection of stored information | `ecommerce` |

Consider this example:

```text
Physical / Virtual Server
│
└── PostgreSQL DBMS
    │
    ├── ecommerce
    │   ├── users
    │   ├── products
    │   └── orders
    │
    └── analytics
        ├── reports
        └── metrics
```

One PostgreSQL server instance can manage multiple databases, subject to its configuration and resource limits.

# 🗁 How Does a Database Server Work?

A database server follows a request-response communication model.

A simplified workflow:

```text
┌──────────────────────┐
│   Client Application │
└──────────┬───────────┘
           │
           │ Database Request
           ▼
┌──────────────────────┐
│   Database Server    │
│                      │
│  Authentication      │
│  Query Processing    │
│  Transaction Control │
│  Storage Management  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Database Storage   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Query Result       │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Client Application │
└──────────────────────┘
```

The process generally works as follows:

* The client establishes a connection with the database server.
* The server authenticates the client.
* The client sends a database query.
* The DBMS parses and validates the query.
* The query planner selects an execution strategy.
* The execution engine accesses the required data.
* The database returns the result to the client.

The exact processing steps depend on the database technology.

# 🗁 Database Server Responsibilities

A database server performs several important responsibilities.

**Data management**

Stores, retrieves, inserts, updates, and deletes information.

**Query processing**

Interprets database queries and determines how to execute them.

**Transaction management**

Coordinates database operations and supports transaction guarantees.

**Concurrency control**

Manages simultaneous requests from multiple clients.

**Authentication**

Verifies the identity of users and applications connecting to the server.

**Authorization**

Determines which operations authenticated users are permitted to perform.

**Data integrity**

Enforces constraints and validation rules to maintain reliable information.

**Recovery**

Uses logs, checkpoints, and backups to recover from failures.

**Performance management**

Uses indexes, caching, query optimization, and resource management to improve database performance.

# 🗁 Database Server Architecture

A database server contains multiple internal components.

A simplified conceptual architecture:

```text
┌────────────────────────────────────┐
│          Database Clients          │
│                                    │
│    Backend / CLI / Admin Tools     │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│         Connection Handling        │
│                                    │
│   Connections / Authentication     │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│          Query Processor           │
│                                    │
│     Parser / Planner / Optimizer   │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│           Execution Engine         │
│                                    │
│       Query Execution              │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│          Storage Management        │
│                                    │
│   Buffers / Indexes / Transactions │
└──────────────────┬─────────────────┘
                   │
                   ▼
┌────────────────────────────────────┐
│          Persistent Storage        │
│                                    │
│       Data Files / Logs            │
└────────────────────────────────────┘
```

This diagram describes common responsibilities rather than a universal implementation. Different DBMS products organize their internal components differently.

# 🗁 Database Server Software

Different database servers support different data models and workloads.

**PostgreSQL**

<text id="unused" color="secondary"> </text>

PostgreSQL is an open-source relational database management system.

Characteristics:

* Relational data model.
* Advanced SQL support.
* ACID transactions.
* MVCC concurrency control.
* JSON and JSONB support.
* Extensibility and indexing capabilities.

Common use cases:

* Web applications.
* Financial systems.
* Enterprise applications.
* Geospatial applications.
* Complex data processing.

**MySQL**

MySQL is a widely used relational database management system.

Characteristics:

* Relational tables.
* SQL interface.
* InnoDB transactional storage engine.
* Replication capabilities.
* Broad application ecosystem.

Common use cases:

* Web applications.
* Content management systems.
* E-commerce platforms.
* Business applications.

**Microsoft SQL Server**

Microsoft SQL Server is a relational database management system developed by Microsoft.

Characteristics:

* SQL-based database management.
* Transaction support.
* Security and access management.
* Reporting and analytics integration.
* Enterprise administration features.

Common use cases:

* Enterprise applications.
* Business intelligence.
* Financial systems.
* Microsoft ecosystem applications.

**MongoDB**

MongoDB is a document-oriented database system.

Characteristics:

* BSON document storage.
* Flexible document structures.
* Aggregation pipelines.
* Indexing.
* Replication and sharding.

Common use cases:

* Content management.
* Product catalogs.
* User profiles.
* Document-oriented applications.

**Redis**

Redis is an in-memory data structure server commonly used as a key-value database.

Characteristics:

* Memory-oriented data access.
* Multiple data structures.
* Expiration mechanisms.
* Persistence options.
* Replication and clustering capabilities.

Common use cases:

* Caching.
* Session storage.
* Real-time counters.
* Message processing.

# 🗁 Database Server Connection

Applications communicate with database servers using database-specific network protocols.

For example:

| Database | Common Default Port | Protocol |
|---|---:|---|
| PostgreSQL | 5432 | PostgreSQL wire protocol over TCP |
| MySQL | 3306 | MySQL protocol over TCP |
| MongoDB | 27017 | MongoDB wire protocol over TCP |
| Redis | 6379 | RESP over TCP |
| Microsoft SQL Server | 1433 | TDS over TCP |

These are common defaults. Database configurations can use different ports and connection methods.

A typical PostgreSQL connection string:

```text
postgresql://username:password@localhost:5432/ecommerce
```

Its components:

| Component | Meaning |
|---|---|
| `postgresql` | Database protocol or scheme |
| `username` | Database username |
| `password` | Authentication credential |
| `localhost` | Database hostname |
| `5432` | Database port |
| `ecommerce` | Database name |

Connection strings should be configured securely and should not expose credentials in public source code or logs.

# 🗁 Database Server and Client Communication

Consider a backend application communicating with PostgreSQL.

```text
┌────────────────────────────┐
│       Web Browser          │
└──────────────┬─────────────┘
               │ HTTP Request
               ▼
┌────────────────────────────┐
│       Node.js Backend      │
│                            │
│      Express API           │
└──────────────┬─────────────┘
               │
               │ PostgreSQL Protocol
               ▼
┌────────────────────────────┐
│     PostgreSQL Server      │
│                            │
│     Database: ecommerce    │
└────────────────────────────┘
```

The browser communicates with the backend using HTTP or HTTPS.

The backend communicates with PostgreSQL using a database driver and PostgreSQL's network protocol.

The browser generally does not need direct database access.

This separation helps protect database credentials, enforce business rules, and centralize database access.

# 🗁 Database Server Installation

A database server can be installed locally or deployed remotely.

For example, PostgreSQL can be installed on Ubuntu Linux using the package manager.

Update package information:

```bash
sudo apt update
```

Install PostgreSQL:

```bash
sudo apt install postgresql postgresql-contrib
```

Check the service status:

```bash
sudo systemctl status postgresql
```

Start PostgreSQL:

```bash
sudo systemctl start postgresql
```

Enable automatic startup:

```bash
sudo systemctl enable postgresql
```

Check the installed version:

```bash
psql --version
```

Connect using the PostgreSQL operating-system account:

```bash
sudo -u postgres psql
```

Inside the PostgreSQL shell:

```sql
SELECT version();
```

Exit:

```sql
\q
```

Package versions and installation procedures can differ depending on the operating system and repository configuration.

# 🗁 Database Server Configuration

Database servers require configuration to control their behavior.

Common configuration areas include:

* Network listening addresses.
* Port numbers.
* Authentication methods.
* Maximum connections.
* Memory allocation.
* Logging.
* Storage locations.
* Backup settings.
* Replication.
* SSL/TLS connections.

For PostgreSQL, two important configuration files are:

**postgresql.conf**

Controls server configuration, including:

* Port.
* Listening addresses.
* Memory settings.
* Connection limits.
* Logging settings.
* WAL configuration.

Example:

```ini
port = 5432

listen_addresses = 'localhost'

max_connections = 100

shared_buffers = 128MB
```

**pg_hba.conf**

Controls client authentication rules.

Example:

```text
# TYPE  DATABASE  USER      ADDRESS          METHOD

local   all       postgres                   peer

host    all       all       127.0.0.1/32     scram-sha-256
```

Authentication configuration determines which clients can connect, which users they can authenticate as, and which methods they must use.

Actual production settings should be based on the deployment environment and security requirements.

# 🗁 Database Server Authentication

Authentication verifies the identity of a database client.

Common authentication methods include:

* Password authentication.
* SCRAM-based authentication.
* Certificate authentication.
* Operating-system authentication.
* Integrated identity authentication.
* Cloud identity mechanisms.

PostgreSQL supports several authentication methods.

For example, `scram-sha-256` provides password authentication using SCRAM.

A client must authenticate successfully before receiving the database privileges associated with its account.

# 🗁 Database Server Authorization

Authorization determines what an authenticated user can do.

Database permissions may control access to:

* Databases.
* Schemas.
* Tables.
* Views.
* Sequences.
* Functions.
* Other database objects.

Example PostgreSQL commands:

Create a role:

```sql
CREATE ROLE app_user
WITH LOGIN PASSWORD 'change_this_password';
```

Grant connection permission:

```sql
GRANT CONNECT
ON DATABASE ecommerce
TO app_user;
```

Grant table access:

```sql
GRANT SELECT, INSERT, UPDATE
ON TABLE users
TO app_user;
```

Authentication and authorization serve different purposes:

* Authentication answers: Who are you?
* Authorization answers: What are you allowed to do?

# 🗁 Database Server Performance

Database server performance depends on several resources and configuration choices.

**CPU**

Database queries consume processing resources, particularly when performing joins, sorting, aggregation, and complex calculations.

**Memory**

Memory is used for caching, sorting, query execution, and internal database operations.

**Storage**

Storage performance affects data access, transaction logs, and database maintenance.

**Network**

Network latency and bandwidth affect communication between clients and database servers.

**Connections**

Too many concurrent connections can consume memory and other server resources.

**Indexes**

Appropriate indexes can reduce the amount of data that must be scanned.

**Query optimization**

Efficient queries and appropriate execution plans help reduce resource consumption.

A database server should be monitored before making performance changes. Configuration changes without workload analysis can create new bottlenecks.

# 🗁 Database Server High Availability

High availability aims to minimize service interruptions.

A single database server can become unavailable because of:

* Hardware failure.
* Operating-system failure.
* Database process crashes.
* Storage problems.
* Network interruptions.
* Maintenance operations.

Replication and automated failover can improve availability.

A simplified primary-replica arrangement:

```text
             ┌──────────────────┐
             │   Application    │
             └────────┬─────────┘
                      │
                      ▼
             ┌──────────────────┐
             │     Primary      │
             │    Database     │
             └────────┬─────────┘
                      │
                 Replication
                      │
                      ▼
             ┌──────────────────┐
             │     Replica      │
             │    Database     │
             └──────────────────┘
```

If the primary becomes unavailable, a replica may be promoted depending on the database's replication and failover configuration.

High availability requires more than replication. It also involves monitoring, failure detection, client routing, recovery procedures, and operational testing.

# 🗁 Database Server Backup and Recovery

Backups protect database information against data loss.

Common backup approaches include:

**Logical backups**

Export database objects and data into a logical representation.

For PostgreSQL:

```bash
pg_dump -U postgres -d ecommerce -F c -f ecommerce.backup
```

**Physical backups**

Copy or archive database storage files using supported physical backup procedures.

PostgreSQL provides tools such as `pg_basebackup`.

**Point-in-time recovery**

Restore a base backup and replay archived WAL records to recover the database to a particular point in time.

A reliable backup strategy should include:

* Regular backups.
* Secure backup storage.
* Appropriate retention policies.
* Off-site or geographically separate copies.
* Backup verification.
* Recovery testing.

A backup is only useful when it can be restored successfully.

# 🗁 Database Server Monitoring

Monitoring provides visibility into database health and workload behavior.

Important metrics include:

| Metric | Purpose |
|---|---|
| CPU usage | Measures processing utilization |
| Memory usage | Tracks memory consumption |
| Disk usage | Tracks storage capacity |
| Disk I/O | Measures storage activity |
| Active connections | Shows current database connections |
| Query duration | Identifies slow queries |
| Lock waits | Reveals transaction contention |
| Cache hit ratio | Helps evaluate memory caching |
| Replication lag | Measures replica delay |
| Error rate | Identifies operational failures |

Popular monitoring tools include:

* Prometheus.
* Grafana.
* pgAdmin.
* pgBadger.
* Percona Monitoring and Management.

PostgreSQL also provides system views and statistics for monitoring internal activity.

# 🗁 Database Server vs Application Server

A database server and an application server have different responsibilities.

| Feature | Database Server | Application Server |
|---|---|---|
| Primary purpose | Manage persistent data | Execute application logic |
| Main software | DBMS | Backend runtime or framework |
| Operations | Queries and transactions | Business logic and APIs |
| Storage | Manages database storage | May use temporary or application storage |
| Examples | PostgreSQL, MySQL | Node.js, Django, Spring Boot |
| Communication | Database protocols | HTTP, application protocols, internal service protocols |

A backend application usually communicates with a database server rather than placing all business logic inside the database.

# 🗁 Practical Example: Connect Node.js to PostgreSQL

Create a project:

```bash
mkdir database-server-demo
cd database-server-demo
npm init -y
npm install pg dotenv
```

Create a `.env` file:

```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce
DB_USER=app_user
DB_PASSWORD=your_password
```

Add `.env` to `.gitignore`:

```gitignore
.env
node_modules/
```

Create `database.js`:

```javascript
import "dotenv/config";
import pg from "pg";

const { Pool } = pg;

export const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: 10,
});

export async function testConnection() {
  try {
    const result = await pool.query(
      "SELECT current_database(), current_user, NOW()"
    );

    console.log("Database connected:", result.rows[0]);
  } catch (error) {
    console.error("Database connection failed:", error.message);
    throw error;
  }
}
```

Create `index.js`:

```javascript
import { testConnection, pool } from "./database.js";

try {
  await testConnection();
} finally {
  await pool.end();
}
```

Enable ES modules in `package.json`:

```json
{
  "type": "module"
}
```

Run the application:

```bash
node index.js
```

The application connects to PostgreSQL through the `pg` driver, executes a query, displays the result, and closes the connection pool.

# 🗁 Best Practices

* Run database servers on appropriately provisioned infrastructure.
* Keep database servers separate from public frontend environments.
* Use dedicated application database accounts.
* Apply least-privilege permissions.
* Use secure authentication methods.
* Restrict network access to trusted clients.
* Enable encrypted connections when appropriate.
* Use connection pooling.
* Monitor CPU, memory, storage, and query performance.
* Maintain regular backups.
* Test database recovery procedures.
* Keep database software updated.
* Avoid exposing database credentials in source code.
* Configure logging and monitoring.
* Document deployment and recovery procedures.

# 🗁 Common Misconceptions

**A database server contains only one database.**

A DBMS instance can manage multiple databases, depending on the technology.

**A database server must be a physical machine.**

It can run on physical hardware, virtual machines, containers, or managed cloud infrastructure.

**The frontend should connect directly to the production database.**

Most public applications should route database operations through a trusted backend service.

**Authentication automatically grants database access.**

Authentication establishes identity. Authorization determines permitted operations.

**Replication replaces backups.**

Replication can copy unwanted changes and deletions. Independent backups are still necessary.

**More database connections always improve performance.**

Excessive connections can increase memory consumption and resource contention.

# 🗁 Knowledge Check

* What is a database server?
* What is the difference between a database server, DBMS, and database?
* What are the main responsibilities of a database server?
* How does a database client communicate with a database server?
* What is a database connection string?
* What are common database network ports?
* What is the purpose of `postgresql.conf`?
* What does `pg_hba.conf` control?
* What is the difference between authentication and authorization?
* Why is connection pooling useful?
* What is database replication?
* Why are backups necessary even when replication is enabled?
* What metrics should be monitored on a database server?

# 🗁 Practical Exercises

**Exercise: Install PostgreSQL**

Install PostgreSQL on a local Linux environment.

* Start the PostgreSQL service.
* Check its status.
* Connect using `psql`.
* Retrieve the server version.
* List available databases.
* Create a database named `practice_db`.

**Exercise: Configure a database user**

* Create a role named `practice_user`.
* Allow it to connect to `practice_db`.
* Grant access to a test table.
* Verify that permitted operations work.
* Test an operation that the role is not authorized to perform.

**Exercise: Connect a backend application**

Create a small Node.js application that connects to PostgreSQL.

* Configure the connection using environment variables.
* Create a connection pool.
* Execute a simple query.
* Handle connection errors.
* Close the pool when the application shuts down.

**Exercise: Explore database monitoring**

Use PostgreSQL system views to inspect active connections.

```sql
SELECT
    pid,
    usename,
    datname,
    state,
    query
FROM pg_stat_activity;
```

Identify active connections and examine the queries being executed.

# 🗁 Key Takeaways

* A database server provides database services to connected clients.
* A DBMS manages one or more databases.
* Database servers handle queries, transactions, security, concurrency, and recovery.
* Applications connect through database drivers and network protocols.
* PostgreSQL commonly uses port `5432`.
* Server configuration controls networking, authentication, memory, logging, and connections.
* Authentication verifies identity, while authorization controls permissions.
* Connection pooling improves connection reuse and resource management.
* Replication, backups, monitoring, and recovery are essential operational capabilities.
* Database servers should be isolated from untrusted public clients and accessed through appropriate application or service layers.

# 🗁 Further Reading

* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [PostgreSQL Server Administration](https://www.postgresql.org/docs/current/admin.html)
* [PostgreSQL Client Authentication](https://www.postgresql.org/docs/current/client-authentication.html)
* [MySQL Server Documentation](https://dev.mysql.com/doc/refman/8.4/en/)
* [MongoDB Server Documentation](https://www.mongodb.com/docs/manual/)
* [Redis Documentation](https://redis.io/docs/)
* [PgBouncer Documentation](https://www.pgbouncer.org/)
