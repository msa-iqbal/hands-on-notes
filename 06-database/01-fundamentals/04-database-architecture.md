# Database Architecture

Database architecture describes how a database system is structured, how its components interact, how applications communicate with it, and how data is stored, processed, and managed.

A well-designed database architecture helps applications achieve reliability, security, performance, scalability, and maintainability.

For example, a small desktop application may use SQLite embedded directly inside the application, while a large enterprise application may use a dedicated database server accessed through multiple backend services.

Understanding database architecture helps developers and software architects design systems that meet application requirements without introducing unnecessary complexity.

# 🗁 What Is Database Architecture?

Database architecture defines the overall organization of a database system.

It describes:

* How users and applications access databases.
* How database clients communicate with database servers.
* How queries are processed.
* How data is stored and retrieved.
* How database components interact.
* How security and permissions are enforced.
* How transactions and concurrency are managed.
* How database systems scale and recover from failures.

Database architecture can be discussed from different perspectives, including deployment architecture, database abstraction levels, and internal DBMS components.

# 🗁 Main Components of Database Architecture

A typical client-server database environment contains several components.

**Database client**

The client is the application or tool that connects to a database.

Examples:

* Backend applications.
* Database administration tools.
* Command-line clients.
* Reporting applications.
* Data-processing services.

**Database server**

The database server hosts the DBMS and processes client requests.

Examples:

* PostgreSQL server.
* MySQL server.
* MongoDB server.

**Database management system**

The DBMS provides the software mechanisms for querying, storing, updating, securing, and managing data.

**Database storage**

The storage layer maintains persistent data and supporting structures.

It may contain:

* Table or collection data.
* Indexes.
* Transaction logs.
* Metadata.
* Configuration and control information.

**Network communication**

In client-server environments, the client and database server communicate through a network protocol.

For example, PostgreSQL commonly listens on TCP port `5432`, while MySQL commonly listens on TCP port `3306`.

# 🗁 Three-Tier Database Architecture

Three-tier architecture separates an application into three logical layers:

* Presentation layer.
* Application layer.
* Data layer.

This is a common architecture for modern web applications.

```text
┌──────────────────────────────────┐
│         Presentation Layer       │
│                                  │
│       Browser / Mobile App       │
└────────────────┬─────────────────┘
                 │ HTTP / HTTPS
                 ▼
┌──────────────────────────────────┐
│         Application Layer        │
│                                  │
│          Backend API             │
│                                  │
│    Business Logic / Validation   │
└────────────────┬─────────────────┘
                 │ Database Protocol
                 ▼
┌──────────────────────────────────┐
│             Data Layer           │
│                                  │
│          Database Server         │
│                                  │
│        DBMS / Storage Engine     │
└──────────────────────────────────┘
```

**Presentation layer**

Responsible for interacting with users.

Examples:

* React frontend.
* Vue frontend.
* Angular application.
* Mobile application.

Responsibilities:

* Displaying information.
* Collecting user input.
* Sending requests to backend services.
* Presenting responses.

**Application layer**

Responsible for business logic and application processing.

Examples:

* Node.js with Express.
* NestJS.
* Django.
* Laravel.
* Spring Boot.

Responsibilities:

* Validating requests.
* Applying business rules.
* Authenticating users.
* Authorizing operations.
* Communicating with databases.
* Formatting responses.

**Data layer**

Responsible for managing persistent application data.

Responsibilities:

* Storing information.
* Executing database queries.
* Enforcing data constraints.
* Managing transactions.
* Maintaining indexes.
* Providing database-level security.

The application layer communicates with the data layer using database drivers, connection libraries, or ORM tools.

# 🗁 Two-Tier Database Architecture

Two-tier architecture separates the system into two logical layers:

* Client layer.
* Database server layer.

The client communicates directly with the database server.

```text
┌──────────────────────────────┐
│          Client              │
│                              │
│   Application / UI / Logic   │
└──────────────┬───────────────┘
               │
               │ Database Connection
               │
               ▼
┌──────────────────────────────┐
│       Database Server        │
│                              │
│        DBMS / Database       │
└──────────────────────────────┘
```

**Client responsibilities**

* Presenting the user interface.
* Executing application logic.
* Sending database queries.
* Displaying retrieved information.

**Database server responsibilities**

* Processing queries.
* Managing stored information.
* Enforcing database constraints.
* Handling transactions.
* Returning query results.

**Advantages**

* Simple architecture.
* Easy to understand.
* Suitable for small applications.
* Direct database communication.

**Limitations**

* Client applications may require database credentials.
* Business logic can become duplicated across clients.
* Database access is harder to centralize.
* Managing many direct database connections can become difficult.
* Exposing a database directly to untrusted clients creates security concerns.

Two-tier architecture is often appropriate for trusted internal tools and desktop applications, but public web applications generally benefit from a separate application server.

# 🗁 Three-Tier vs Two-Tier Architecture

| Feature | Two-Tier | Three-Tier |
|---|---|---|
| Logical layers | 2 | 3 |
| Database access | Client connects directly | Backend connects to database |
| Business logic | Usually in client | Application server |
| Security boundary | Less centralized | More centralized |
| Maintenance | Can become difficult across many clients | Business logic centralized |
| Scalability | More limited in common deployments | Easier to scale application tier independently |
| Typical use | Desktop and internal applications | Web and enterprise applications |

The number of logical tiers does not necessarily indicate the number of physical servers. Multiple tiers can run on one machine, and one tier can be distributed across several machines.

# 🗁 Single-Tier Database Architecture

Single-tier architecture places the application, DBMS, and database within one local environment.

```text
┌──────────────────────────────────┐
│          Local System            │
│                                  │
│          Application             │
│                │                 │
│                ▼                 │
│             DBMS                 │
│                │                 │
│                ▼                 │
│           Database Files         │
└──────────────────────────────────┘
```

The application accesses the database locally without requiring a separate remote database server.

**Examples**

* SQLite in a desktop application.
* Local development databases.
* Embedded database systems.
* Standalone database testing environments.

**Advantages**

* Simple deployment.
* Minimal infrastructure.
* No separate database server required.
* Useful for local storage and development.

**Limitations**

* Less suitable for applications requiring many remote clients.
* Shared access and concurrency capabilities depend on the database.
* Scaling across multiple application servers may require architectural changes.

# 🗁 Database Abstraction Architecture

Database systems can also be understood through three levels of abstraction.

This architecture separates how users see data from how the DBMS logically organizes and physically stores it.

The three levels are:

* External level.
* Conceptual level.
* Internal level.

```text
┌─────────────────────────────────┐
│          External Level         │
│                                 │
│       User / Application Views  │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│         Conceptual Level        │
│                                 │
│       Logical Database Schema   │
└────────────────┬────────────────┘
                 │
                 ▼
┌─────────────────────────────────┐
│           Internal Level        │
│                                 │
│      Physical Storage Details   │
└─────────────────────────────────┘
```

**External level**

The external level describes how individual users or applications view database information.

Different users may require different views of the same database.

For example:

* Customers can view their own orders.
* Administrators can view all orders.
* Accountants can access payment information.

A database view can expose only the required information.

**Conceptual level**

The conceptual level describes the complete logical structure of the database.

It includes:

* Entities.
* Tables.
* Attributes.
* Relationships.
* Constraints.
* Logical data types.

It focuses on what information exists and how that information is related, without describing the physical storage details.

**Internal level**

The internal level describes how information is physically organized and accessed.

It includes:

* Data files.
* Storage pages.
* Index structures.
* Record organization.
* Storage allocation.
* Access paths.

The DBMS manages these physical details.

# 🗁 Data Independence

Data independence means changes at one database abstraction level should have minimal impact on higher levels.

There are two major types.

**Physical data independence**

Physical data independence allows changes to the internal storage implementation without requiring changes to the conceptual schema or application interfaces.

Examples:

* Creating or removing indexes.
* Changing storage organization.
* Moving database files.
* Changing physical storage allocation.

For example, adding an index to improve query performance should not require rewriting an application's SQL queries.

**Logical data independence**

Logical data independence allows changes to the conceptual schema without requiring changes to every external view or application.

Examples:

* Adding a new table.
* Adding an optional column.
* Introducing a new relationship.
* Separating a table into multiple logical structures while preserving compatible views.

Logical data independence is generally more difficult to achieve than physical data independence.

# 🗁 Database Server Architecture

A database server typically contains several internal subsystems responsible for processing requests and managing information.

A simplified DBMS architecture:

```text
┌──────────────────────────────────┐
│          Database Client         │
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│         Connection Manager       │
│                                  │
│  Authentication / Connections    │
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│          Query Processor         │
│                                  │
│   Parser / Planner / Optimizer   │
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│           Execution Engine       │
│                                  │
│       Query Execution            │
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│           Storage Engine         │
│                                  │
│     Buffer / Index / Data Access │
└────────────────┬─────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│          Persistent Storage      │
│                                  │
│       Data Files / Logs          │
└──────────────────────────────────┘
```

This is a conceptual representation. Actual DBMS implementations organize these responsibilities differently.

# 🗁 Connection Manager

The connection manager handles communication between database clients and the DBMS.

Its responsibilities may include:

* Accepting client connections.
* Authenticating users.
* Checking connection permissions.
* Managing connection state.
* Handling communication protocols.
* Enforcing connection limits.

For example, PostgreSQL uses its server processes to handle client sessions.

Connection pooling systems can reduce the overhead associated with establishing large numbers of database connections.

# 🗁 Query Processor

The query processor handles database queries.

Consider:

```sql
SELECT *
FROM users
WHERE email = 'muhammad@example.com';
```

The DBMS needs to understand the statement, verify its validity, determine an execution strategy, and retrieve the requested information.

Common query-processing stages include:

**Parsing**

The DBMS checks the query's syntax and converts it into an internal representation.

**Semantic analysis**

The DBMS validates references such as tables, columns, functions, and permissions.

**Query planning**

The DBMS identifies possible ways to execute the query.

**Optimization**

The DBMS evaluates alternative execution strategies and selects an appropriate plan based on available statistics and estimated costs.

**Execution**

The execution engine performs the operations described by the selected plan.

The exact stages and terminology vary between DBMS implementations.

# 🗁 Query Optimizer

A query optimizer attempts to select an efficient execution plan.

For example, suppose a users table contains millions of records.

Without an appropriate index, the database may need to inspect many rows to find a specific email address.

An index may provide a more efficient access path.

```sql
CREATE INDEX idx_users_email
ON users(email);
```

The optimizer evaluates whether using this index is beneficial for a particular query.

An index is not automatically used for every query. The optimizer considers selectivity, statistics, estimated costs, and available execution strategies.

# 🗁 Storage Engine

The storage engine is responsible for managing how database information is stored, accessed, and modified.

Depending on the DBMS, it may handle:

* Data pages.
* Index structures.
* Buffer management.
* Record storage.
* Transaction logging.
* Physical data access.
* Storage allocation.

Different DBMS products use different storage architectures.

For example:

* PostgreSQL uses a built-in storage architecture with heap files, indexes, shared buffers, and WAL.
* MySQL supports storage engines such as InnoDB.
* MongoDB uses the WiredTiger storage engine by default in standard deployments.

# 🗁 Buffer Manager

Reading data from persistent storage is generally more expensive than accessing information already in memory.

A buffer manager manages database pages held in memory.

Its responsibilities include:

* Loading pages from storage.
* Keeping frequently accessed pages in memory.
* Managing memory allocation.
* Replacing less useful pages when memory is needed.
* Tracking modified pages.

In PostgreSQL, shared buffers are an important part of database memory management.

For example, if an application repeatedly queries the same records, caching their database pages in memory can reduce physical storage reads.

# 🗁 Transaction Manager

The transaction manager coordinates operations that belong to database transactions.

Its responsibilities may include:

* Starting transactions.
* Committing transactions.
* Rolling back transactions.
* Maintaining transaction consistency.
* Coordinating concurrent operations.
* Supporting recovery mechanisms.

Consider a money transfer:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

The transaction groups the operations into one logical unit.

If the transaction fails before commit, a rollback can undo its changes.

# 🗁 Concurrency Control Manager

A database often receives simultaneous requests from multiple users.

Concurrency control helps coordinate those operations while maintaining the database's correctness guarantees.

Common mechanisms include:

* Locks.
* Multi-Version Concurrency Control (MVCC).
* Isolation levels.
* Transaction scheduling.
* Deadlock detection.

For example, two users might attempt to update the same inventory record at nearly the same time.

The DBMS must manage these operations according to its concurrency and isolation mechanisms.

PostgreSQL uses MVCC to support concurrent access while maintaining transaction visibility rules.

# 🗁 Recovery Manager

The recovery manager helps restore a database to a consistent state after failures.

Failures may include:

* Unexpected server shutdowns.
* Operating system crashes.
* Power interruptions.
* Transaction failures.
* Storage failures.

Recovery mechanisms may use:

* Transaction logs.
* Write-ahead logging.
* Checkpoints.
* Undo and redo operations.
* Backups.

PostgreSQL uses Write-Ahead Logging (WAL) to support crash recovery and durability.

The recovery process and guarantees depend on the DBMS configuration and storage environment.

# 🗁 Database Deployment Architectures

Database systems can be deployed in different physical and logical arrangements.

**Standalone database**

A single database server handles the database workload.

```text
Application
    │
    ▼
Database Server
    │
    ▼
Storage
```

Suitable for:

* Small applications.
* Development environments.
* Initial production deployments with modest workloads.

**Primary-replica architecture**

A primary database handles writes while one or more replicas receive replicated changes.

```text
               ┌───────────────┐
               │  Application  │
               └───────┬───────┘
                       │
                       ▼
               ┌───────────────┐
               │    Primary    │
               │   Database    │
               └───────┬───────┘
                       │
                Replication
                 ┌─────┴─────┐
                 │           │
                 ▼           ▼
          ┌──────────┐ ┌──────────┐
          │ Replica 1│ │ Replica 2│
          └──────────┘ └──────────┘
```

Depending on the database and configuration, replicas may serve read queries and provide additional availability options.

**Clustered database**

Multiple database nodes cooperate to provide a distributed or highly available database system.

Depending on the implementation, a cluster may distribute data, replicate data, or coordinate query execution.

**Sharded database**

Data is divided into partitions distributed across multiple database nodes.

```text
               ┌───────────────┐
               │  Application  │
               └───────┬───────┘
                       │
                       ▼
               ┌───────────────┐
               │ Shard Router  │
               └───────┬───────┘
                       │
              ┌────────┼────────┐
              │        │        │
              ▼        ▼        ▼
           Shard 1  Shard 2  Shard 3
```

Sharding can distribute storage and query workloads, but requires careful partition-key selection and data management.

# 🗁 Cloud Database Architecture

Cloud databases run on cloud infrastructure and may be managed by a cloud provider or operated by the application team.

Common deployment models include:

**Self-managed database on cloud infrastructure**

The organization provisions virtual machines or containers and manages the database software.

Examples:

* PostgreSQL on an AWS EC2 instance.
* MySQL on a Google Compute Engine virtual machine.

**Managed database service**

The cloud provider manages some operational responsibilities.

Examples:

* Amazon RDS.
* Amazon Aurora.
* Google Cloud SQL.
* Azure SQL Database.
* MongoDB Atlas.

Depending on the service, managed responsibilities may include:

* Automated backups.
* Software maintenance.
* Monitoring.
* Replication.
* Failover.
* Storage management.

The exact responsibilities vary by provider and service configuration.

# 🗁 Connection Pooling Architecture

Opening and closing database connections for every application request can introduce unnecessary overhead.

Connection pooling maintains a reusable set of database connections.

```text
┌──────────────────────┐
│   Backend Requests   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Connection Pool    │
│                      │
│  Connection 1        │
│  Connection 2        │
│  Connection 3        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Database Server    │
└──────────────────────┘
```

When a request needs database access:

* The application obtains an available connection.
* The connection executes database operations.
* The application releases the connection back to the pool.
* Another request can reuse it.

Benefits:

* Reduces connection establishment overhead.
* Controls the number of active database connections.
* Improves resource utilization.
* Helps applications handle concurrent requests.

Popular pooling technologies include:

* PgBouncer for PostgreSQL.
* HikariCP for Java applications.
* Application-level connection pools provided by database drivers.

Connection pools must be configured carefully to avoid exhausting database resources or creating excessive contention.

# 🗁 Practical Example: Node.js and PostgreSQL Architecture

Consider a web application built with React, Node.js, Express, and PostgreSQL.

Its architecture:

```text
┌────────────────────────────┐
│       React Frontend       │
└─────────────┬──────────────┘
              │ HTTP Request
              ▼
┌────────────────────────────┐
│       Express Backend      │
│                            │
│     Routes / Controllers   │
│     Services / Validation  │
└─────────────┬──────────────┘
              │
              ▼
┌────────────────────────────┐
│     PostgreSQL Driver      │
│                            │
│       Connection Pool      │
└─────────────┬──────────────┘
              │ PostgreSQL Protocol
              ▼
┌────────────────────────────┐
│     PostgreSQL Server      │
│                            │
│     Query Processing       │
│     Transaction Handling   │
│     Storage Management     │
└─────────────┬──────────────┘
              │
              ▼
┌────────────────────────────┐
│       Persistent Storage   │
└────────────────────────────┘
```

Install the PostgreSQL driver:

```bash
npm install pg
```

Create a database connection pool:

```javascript
import pg from "pg";

const { Pool } = pg;

export const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT ?? 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: 10,
});
```

Execute a parameterized query:

```javascript
import { pool } from "./database.js";

export async function findUserByEmail(email) {
  const result = await pool.query(
    "SELECT id, name, email FROM users WHERE email = $1",
    [email]
  );

  return result.rows[0] ?? null;
}
```

The application does not need to implement SQL parsing, indexing, storage management, or transaction scheduling itself. PostgreSQL handles those database responsibilities.

The backend communicates with PostgreSQL through the driver and its connection pool.

# 🗁 Database Architecture Best Practices

* Separate presentation, application, and data responsibilities.
* Keep database credentials on trusted server-side systems.
* Use least-privilege database accounts.
* Use parameterized queries.
* Implement connection pooling where appropriate.
* Design indexes based on actual query patterns.
* Use transactions for operations requiring atomicity.
* Monitor database connections and query performance.
* Plan backups and recovery procedures.
* Use replication when availability or read scaling requires it.
* Introduce sharding only when justified by workload and operational requirements.
* Avoid exposing database servers directly to public clients.
* Keep database configuration separate from application source code.
* Document database dependencies and deployment architecture.

# 🗁 Common Misconceptions

**Three-tier architecture requires three physical servers.**

The three tiers are logical layers. They can run on one machine or across multiple machines.

**A database server and a database are the same thing.**

A database server runs the DBMS, which can manage one or multiple databases.

**Every database uses the same internal architecture.**

Different DBMS products implement query processing, storage, transactions, and concurrency differently.

**Adding replicas automatically makes every read faster.**

Replicas can distribute read workloads, but replication lag, routing, and consistency requirements affect whether they are suitable for a particular query.

**Connection pooling eliminates database connection limits.**

Connection pools manage and reuse connections, but the database still has finite resource limits.

**Sharding is always necessary for large applications.**

Many applications can handle substantial workloads with a well-configured database before sharding becomes necessary.

# 🗁 Knowledge Check

* What is database architecture?
* What are the main components of a database system?
* What is two-tier database architecture?
* What is three-tier database architecture?
* What is the difference between logical and physical database architecture?
* What are the external, conceptual, and internal abstraction levels?
* What is physical data independence?
* What is logical data independence?
* What does a query processor do?
* What is the purpose of a query optimizer?
* What does a storage engine manage?
* What are buffer managers and transaction managers?
* How does concurrency control work?
* What is the purpose of a recovery manager?
* What is connection pooling?
* What is the difference between replication and sharding?

# 🗁 Practical Exercises

**Exercise: Draw a three-tier architecture**

Design an architecture for a simple user-management application.

Include:

* Frontend.
* Backend API.
* Database server.
* Communication between each layer.
* Authentication and authorization responsibilities.

**Exercise: Identify database components**

For a PostgreSQL deployment, identify the responsibilities of:

* Client connection handling.
* Query parsing and planning.
* Query execution.
* Shared buffers.
* WAL.
* Transaction management.
* Persistent storage.

**Exercise: Design a deployment architecture**

Imagine an application with:

* 10,000 registered users.
* Multiple concurrent application requests.
* Frequent read operations.
* Occasional database writes.

Design a basic architecture using:

* Backend application servers.
* PostgreSQL.
* Connection pooling.
* A primary database.
* Optional read replicas.

Explain which components are essential initially and which can be introduced as the application grows.

**Exercise: Explore database abstraction**

Create a PostgreSQL table and an SQL view.

Explain how the view provides an external representation of underlying database information without exposing every table column.

# 🗁 Key Takeaways

* Database architecture defines how database components are organized and interact.
* Two-tier architecture allows clients to communicate directly with database servers.
* Three-tier architecture separates presentation, application, and data responsibilities.
* Database abstraction uses external, conceptual, and internal levels.
* Data independence reduces the impact of changes between abstraction levels.
* DBMS internals include query processing, storage management, buffering, transactions, concurrency control, and recovery.
* Deployment architectures include standalone, primary-replica, clustered, and sharded systems.
* Connection pooling improves database connection reuse and resource management.
* Architecture decisions should reflect application requirements, security, performance, availability, and operational complexity.

# 🗁 Further Reading

* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [PostgreSQL: Architecture](https://www.postgresql.org/docs/current/tutorial-arch.html)
* [MySQL Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
* [MongoDB Architecture](https://www.mongodb.com/docs/manual/core/)
* [Database System Concepts](https://www.db-book.com/)
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
