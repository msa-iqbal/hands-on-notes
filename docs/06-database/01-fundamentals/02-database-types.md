# Database Types

Databases are designed to store, organize, retrieve, and manage information. However, not every application stores data in the same way.

A banking application may require strict transactional consistency, while a social media platform may need flexible document storage and a caching layer for frequently accessed information.

Different database types address different data structures, workloads, consistency requirements, and scalability needs.

Understanding database types helps developers and software architects choose an appropriate database technology for an application's requirements.

# 🗁 Database Classification

Databases can be classified according to several characteristics:

* **Data model:** How information is structured and represented.
* **Architecture:** How database components are organized and deployed.
* **Workload:** Whether the system primarily handles transactions, analytical queries, or both.
* **Deployment:** Whether the database runs locally, on-premises, or in the cloud.
* **Distribution:** Whether data is stored on a single server or distributed across multiple nodes.

The most common classification for developers is based on the data model.

# 🗁 Relational Databases (SQL)

A relational database organizes information into tables consisting of rows and columns.

Each table generally represents an entity or a particular type of information.

For example, an e-commerce database might contain:

**users**

| id | name | email |
|---:|---|---|
| 1 | Muhammad | <muhammad@example.com> |
| 2 | Ahmed | <ahmed@example.com> |

**orders**

| id | user_id | total |
|---:|---:|---:|
| 101 | 1 | 2500 |
| 102 | 2 | 1800 |
| 103 | 1 | 3200 |

The `user_id` column in the `orders` table can reference the `id` column in the `users` table.

This relationship allows the database to associate orders with their respective users.

**Key characteristics**

* Data is organized into tables.
* Tables contain rows and columns.
* Relationships can be established using keys.
* SQL is commonly used to query and manipulate data.
* Constraints help enforce data integrity.
* Transactions support reliable data modifications.
* Normalization helps reduce unnecessary duplication.

**Popular relational databases**

* PostgreSQL
* MySQL
* MariaDB
* Microsoft SQL Server
* Oracle Database
* SQLite

**Common use cases**

* Banking and financial systems.
* E-commerce applications.
* Enterprise applications.
* Inventory management.
* Accounting systems.
* Content management systems.

**Example SQL query**

```sql
SELECT
    users.name,
    orders.id AS order_id,
    orders.total
FROM users
INNER JOIN orders
    ON users.id = orders.user_id;
```

This query retrieves users together with their associated orders.

# 🗁 Non-Relational Databases (NoSQL)

NoSQL generally refers to database systems that do not primarily follow the traditional relational table model.

Many NoSQL databases are designed for flexible data structures, distributed workloads, or specialized access patterns.

NoSQL does not mean that a database cannot use SQL-like query languages or support transactions.

Common characteristics include:

* Flexible or specialized data models.
* Different approaches to data relationships.
* Support for horizontal scaling in many systems.
* Workload-specific storage and retrieval mechanisms.
* Different consistency and transaction models depending on the technology.

NoSQL databases are commonly divided into several categories.

# 🗁 Document Databases

Document databases store information as individual documents, typically using JSON-like structures or binary representations such as BSON.

Example document:

```json
{
  "_id": 101,
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "address": {
    "city": "Gazipur",
    "country": "Bangladesh"
  },
  "skills": [
    "JavaScript",
    "TypeScript",
    "Node.js"
  ]
}
```

Unlike traditional relational tables, documents can contain nested objects and arrays.

Different documents within the same collection may have different fields, depending on the database's schema and validation configuration.

**Key characteristics**

* Stores data as documents.
* Supports nested objects and arrays.
* Often provides flexible schema management.
* Supports document-oriented queries.
* Can be suitable for aggregate-oriented data models.

**Popular document databases**

* MongoDB
* Couchbase
* Amazon DocumentDB

**Common use cases**

* Content management systems.
* Product catalogs.
* User profiles.
* Event data.
* Applications with evolving data structures.

# 🗁 Key-Value Databases

Key-value databases store information as a collection of key-value pairs.

Each key uniquely identifies a value within its relevant keyspace.

Example:

```text
user:101:name       → Muhammad
user:101:email      → muhammad@example.com
user:101:country    → Bangladesh
session:abc123      → {"userId": 101}
```

The application retrieves information using the associated key.

**Key characteristics**

* Uses keys to identify values.
* Supports efficient key-based retrieval.
* Often provides simple data access operations.
* Some systems support expiration and specialized data structures.
* Frequently used for caching and session management.

**Popular key-value databases**

* Redis
* Amazon DynamoDB
* Riak KV

**Common use cases**

* Application caching.
* Session storage.
* Shopping cart data.
* Rate limiting.
* Real-time counters.
* Feature flags.

# 🗁 Wide-Column Databases

Wide-column databases organize information using rows and column families.

Unlike traditional relational databases, rows within a table can have different sets of columns, depending on the database's data model.

Example conceptual structure:

```text
users
│
├── user_101
│   ├── name: Muhammad
│   ├── email: muhammad@example.com
│   └── country: Bangladesh
│
└── user_102
    ├── name: Ahmed
    ├── email: ahmed@example.com
    └── last_login: 2026-11-24
```

This illustrates flexible row structures rather than a conventional relational table.

**Key characteristics**

* Organizes data using rows and column families.
* Supports distributed data storage.
* Designed for particular high-volume workloads.
* Often uses partition keys to distribute data.
* Query patterns and data modeling are important design considerations.

**Popular wide-column databases**

* Apache Cassandra
* Apache HBase
* ScyllaDB

**Common use cases**

* Large-scale event storage.
* Time-series workloads.
* IoT applications.
* Distributed logging systems.
* High-volume write workloads.

# 🗁 Graph Databases

Graph databases represent information using nodes, relationships, and properties.

They are particularly useful when relationships between entities are central to application queries.

Example:

```text
(Muhammad)
    │
    ├── FOLLOWS ──> (Ahmed)
    │
    └── PURCHASED ──> (Laptop)
                           │
                           └── BELONGS_TO ──> (Electronics)
```

In this model:

* Nodes represent entities.
* Relationships represent connections between entities.
* Properties describe nodes and relationships.

**Key characteristics**

* Represents connected data naturally.
* Supports relationship traversal.
* Can efficiently handle certain complex relationship queries.
* Uses graph-specific query languages or APIs.

**Popular graph databases**

* Neo4j
* Amazon Neptune
* ArangoDB

**Common use cases**

* Social networks.
* Recommendation engines.
* Fraud detection.
* Knowledge graphs.
* Network topology analysis.
* Identity and relationship analysis.

# 🗁 Time-Series Databases

Time-series databases are designed to store and query measurements associated with timestamps.

Examples include:

```text
timestamp           cpu_usage
2026-11-24 09:00    42.5
2026-11-24 09:01    45.2
2026-11-24 09:02    51.8
2026-11-24 09:03    48.1
```

The data is commonly generated continuously by monitoring systems, devices, applications, and infrastructure.

**Key characteristics**

* Optimized for timestamp-oriented data.
* Supports time-range queries.
* Often provides data compression.
* May support retention and downsampling policies.
* Designed for continuous ingestion and time-based analysis.

**Popular time-series databases**

* InfluxDB
* TimescaleDB
* QuestDB
* Prometheus (a monitoring and time-series system)

**Common use cases**

* Server monitoring.
* Application metrics.
* IoT telemetry.
* Financial market data.
* Industrial monitoring.
* Infrastructure observability.

# 🗁 In-Memory Databases

In-memory databases primarily maintain their working data in RAM rather than relying exclusively on disk-based access.

This can provide very low-latency data operations.

Some in-memory databases also support persistence mechanisms to recover data after a restart.

**Key characteristics**

* Uses RAM for primary or working data storage.
* Provides low-latency access.
* Can support persistence and replication.
* Memory capacity and cost influence deployment decisions.

**Popular technologies**

* Redis
* SAP HANA
* VoltDB

**Common use cases**

* Caching.
* Real-time analytics.
* Session management.
* Low-latency applications.
* High-speed transactional workloads.

An important distinction: an in-memory database is a storage architecture characteristic, not necessarily a completely separate data model. For example, Redis is commonly described as a key-value store and an in-memory data structure server.

# 🗁 Embedded Databases

An embedded database runs inside an application process or is integrated directly into an application rather than requiring a separately managed database server.

**Key characteristics**

* Minimal deployment complexity.
* Often operates without a separate database server.
* Can provide local persistent storage.
* Suitable for standalone or embedded applications.
* Concurrency and deployment capabilities depend on the implementation.

**Popular embedded databases**

* SQLite
* DuckDB
* RocksDB

**Common use cases**

* Desktop applications.
* Mobile applications.
* Local application storage.
* Development and testing.
* Embedded devices.
* Analytical workloads within applications.

# 🗁 Centralized vs Distributed Databases

Databases can also be classified by their deployment and distribution architecture.

**Centralized database**

A centralized database stores and manages data through a primary database system located in one central environment.

```text
          ┌──────────────┐
          │  Application │
          └──────┬───────┘
                 │
                 ▼
          ┌──────────────┐
          │   Database   │
          │    Server    │
          └──────────────┘
```

Characteristics:

* Simpler infrastructure.
* Centralized administration.
* Easier initial deployment.
* Potential resource and availability bottlenecks.
* Can still use replication, backups, and high-availability mechanisms.

**Distributed database**

A distributed database stores or manages data across multiple networked nodes.

```text
                 ┌──────────────┐
                 │ Application  │
                 └──────┬───────┘
                        │
             ┌──────────┼──────────┐
             │          │          │
             ▼          ▼          ▼
         ┌───────┐  ┌───────┐  ┌───────┐
         │ Node 1│  │ Node 2│  │ Node 3│
         └───────┘  └───────┘  └───────┘
```

Characteristics:

* Data can be distributed across multiple nodes.
* Supports horizontal scaling in appropriate systems.
* Can improve availability and fault tolerance.
* Requires coordination between nodes.
* Introduces additional consistency and operational complexity.

Examples of distributed database technologies include Cassandra, CockroachDB, and YugabyteDB.

# 🗁 OLTP Databases

OLTP stands for **Online Transaction Processing**.

OLTP systems are designed to process frequent operational transactions.

Examples:

* Creating an order.
* Transferring money.
* Registering a user.
* Updating inventory.
* Processing payments.

**Key characteristics**

* Frequent insert, update, and delete operations.
* Many concurrent users.
* Relatively short transactions.
* Strong consistency requirements in many applications.
* Efficient access to individual records.

PostgreSQL, MySQL, and Microsoft SQL Server are commonly used for OLTP workloads.

# 🗁 OLAP Databases

OLAP stands for **Online Analytical Processing**.

OLAP systems are designed for analytical queries involving large volumes of data.

Examples:

* Monthly sales reports.
* Revenue analysis.
* Customer behavior analysis.
* Business performance dashboards.
* Historical trend analysis.

**Key characteristics**

* Complex queries.
* Aggregations across large datasets.
* Historical data analysis.
* Read-intensive workloads.
* Analytical data models such as star schemas.

Popular analytical database technologies include:

* Snowflake
* Google BigQuery
* Amazon Redshift
* ClickHouse
* DuckDB

# 🗁 OLTP vs OLAP

| Feature | OLTP | OLAP |
|---|---|---|
| Full form | Online Transaction Processing | Online Analytical Processing |
| Primary purpose | Operational transactions | Data analysis |
| Workload | Read and write operations | Primarily analytical reads |
| Query complexity | Usually simple and short | Often complex |
| Data scope | Current operational data | Historical and aggregated data |
| Users | Application users and services | Analysts and business intelligence systems |
| Typical example | Order placement | Monthly sales reporting |

A modern architecture may use an OLTP database for application operations and an analytical platform for reporting.

# 🗁 SQL vs NoSQL

SQL and NoSQL are commonly discussed as two broad database categories.

| Feature | SQL Databases | NoSQL Databases |
|---|---|---|
| Data model | Primarily relational | Document, key-value, graph, wide-column, etc. |
| Structure | Tables with defined columns | Depends on database model |
| Schema | Generally structured | Often flexible or model-specific |
| Relationships | Commonly represented through keys | Depends on the database |
| Query language | SQL | Varies by technology |
| Transactions | Commonly supported | Varies by technology |
| Scaling | Vertical and horizontal approaches | Often designed with distributed scaling in mind |
| Examples | PostgreSQL, MySQL | MongoDB, Redis, Cassandra |

These are general tendencies, not absolute rules. Modern relational databases support JSON and distributed deployment, while many NoSQL databases support schemas, transactions, and strong consistency.

# 🗁 Database Selection Criteria

Choosing a database should be based on technical requirements rather than popularity.

Consider the following factors.

**Data structure**

Determine whether the application needs relational tables, documents, key-value storage, graph relationships, or another model.

**Consistency requirements**

Consider whether operations require strong consistency, eventual consistency, or specific transactional guarantees.

**Query patterns**

Understand how the application reads, writes, filters, joins, and aggregates information.

**Transaction requirements**

Determine whether multiple operations must execute atomically.

**Scalability**

Evaluate expected data volume, traffic, concurrent connections, and growth.

**Performance**

Consider read latency, write throughput, indexing requirements, and query complexity.

**Availability**

Determine acceptable downtime and recovery objectives.

**Operational complexity**

Consider deployment, monitoring, backup, replication, maintenance, and team expertise.

**Cost**

Evaluate infrastructure, licensing, storage, managed services, and operational expenses.

# 🗁 Practical Database Selection Examples

**E-commerce application**

Recommended starting point: PostgreSQL.

Reasons:

* Strong relational data modeling.
* Foreign key constraints.
* Transaction support.
* Complex queries and joins.
* Reliable handling of orders and payments.

Redis can complement PostgreSQL for caching and session management.

**Social networking application**

Possible architecture:

* PostgreSQL for user accounts and core transactional data.
* Graph database for relationship-heavy traversal when justified.
* Redis for caching and real-time counters.
* Document storage for suitable flexible content.

**IoT monitoring platform**

Possible architecture:

* Time-series database for sensor measurements.
* PostgreSQL for device registration and application metadata.
* Redis for short-lived operational state.

**Analytics platform**

Possible architecture:

* PostgreSQL or another operational database for application transactions.
* A data warehouse such as BigQuery or Snowflake for analytical workloads.
* An ingestion pipeline to transfer and transform data.

There is no requirement to use multiple databases. Start with the simplest architecture that satisfies the application's requirements, and introduce additional systems when measurable needs justify them.

# 🗁 Common Misconceptions

**NoSQL databases are always faster than SQL databases.**

Performance depends on the workload, data model, query patterns, indexing, hardware, and implementation.

**Relational databases cannot scale horizontally.**

Many relational systems support replication, partitioning, sharding, and distributed deployment.

**NoSQL databases do not support transactions.**

Several NoSQL systems support transactions, although their scope and guarantees vary.

**Every application needs multiple databases.**

A single well-designed database is often sufficient for an application's initial and even long-term requirements.

**In-memory databases never persist data.**

Some in-memory systems provide snapshots, logs, or other persistence mechanisms.

**Distributed databases automatically provide better performance.**

Distribution introduces network communication, coordination, replication, and operational overhead. It is useful when the workload and architecture justify those costs.

# 🗁 Knowledge Check

* What is a relational database?
* What does NoSQL mean?
* What are the major NoSQL database categories?
* How does a document database differ from a key-value database?
* What are nodes and relationships in a graph database?
* What is a time-series database designed to handle?
* What is an embedded database?
* What is the difference between centralized and distributed databases?
* What do OLTP and OLAP represent?
* Why should database selection depend on workload requirements?

# 🗁 Practical Exercises

**Exercise: Classify database technologies**

Classify the following technologies by their primary data model or purpose:

* PostgreSQL
* MongoDB
* Redis
* Apache Cassandra
* Neo4j
* InfluxDB
* SQLite
* Snowflake

**Exercise: Match databases to applications**

Choose an appropriate database technology for each scenario:

* A banking application processing financial transactions.
* A shopping cart requiring fast temporary storage.
* A social network analyzing complex relationships.
* An IoT platform collecting millions of timestamped measurements.
* A mobile application requiring local persistent storage.
* A business intelligence platform analyzing historical sales data.

Explain the reasoning behind each selection.

**Exercise: Design a database architecture**

Design a basic architecture for an e-commerce application.

Identify:

* The primary database.
* The caching system, if needed.
* The database responsible for transactional operations.
* The possible analytical storage system.
* The communication between the backend and each database.

# 🗁 Key Takeaways

* Databases have different data models and architectural designs.
* Relational databases organize information into tables.
* NoSQL includes document, key-value, wide-column, and graph databases.
* Time-series databases specialize in timestamp-oriented information.
* In-memory databases prioritize low-latency access to memory-resident data.
* Embedded databases run within or alongside an application.
* Centralized and distributed databases describe deployment architectures.
* OLTP systems handle operational transactions.
* OLAP systems support analytical workloads.
* Database selection should be driven by data structure, workload, consistency, scalability, and operational requirements.

# 🗁 Further Reading

* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [Redis Documentation](https://redis.io/docs/)
* [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)
* [Neo4j Documentation](https://neo4j.com/docs/)
* [InfluxDB Documentation](https://docs.influxdata.com/)
* [Google Cloud: OLTP vs OLAP](https://cloud.google.com/learn/what-is-olap)
* [AWS: What Is a Database?](https://aws.amazon.com/what-is/database/)
