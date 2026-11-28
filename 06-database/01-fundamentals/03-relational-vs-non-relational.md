# Relational vs Non-Relational Databases

Databases provide different ways to organize, store, and retrieve information. Two major categories are relational databases and non-relational databases.

Relational databases organize information into structured tables with rows, columns, and relationships. Non-relational databases use alternative data models such as documents, key-value pairs, graphs, and wide-column structures.

Understanding their differences is essential when designing application architectures, selecting database technologies, and making data-modeling decisions.

# 🗁 What Is a Relational Database?

A relational database stores information in tables consisting of rows and columns.

Each table represents a particular entity or concept, such as users, products, orders, or payments.

Tables can be connected through relationships using primary keys and foreign keys.

For example, consider an e-commerce database.

**users**

| id | name | email |
|---:|---|---|
| 1 | Muhammad | <muhammad@example.com> |
| 2 | Ahmed | <ahmed@example.com> |
| 3 | Sara | <sara@example.com> |

**orders**

| id | user_id | total |
|---:|---:|---:|
| 101 | 1 | 2500 |
| 102 | 2 | 1800 |
| 103 | 1 | 3200 |

The `user_id` column in the `orders` table references the `id` column in the `users` table.

This relationship allows the database to identify which user owns each order.

**Main characteristics**

* Data is organized into tables.
* Tables contain rows and columns.
* Relationships are established through keys.
* Schemas define table structures and data types.
* Constraints enforce data integrity.
* SQL is commonly used to interact with the database.
* Transactions support reliable data modifications.
* Normalization helps reduce data duplication.

**Popular relational databases**

* PostgreSQL
* MySQL
* MariaDB
* Microsoft SQL Server
* Oracle Database
* SQLite

# 🗁 What Is a Non-Relational Database?

A non-relational database stores information using data models other than the traditional relational table model.

These databases are commonly associated with the term **NoSQL**, meaning Not Only SQL.

NoSQL databases can support flexible schemas, specialized data structures, distributed storage, and workload-specific query mechanisms.

Unlike relational databases, they do not necessarily require information to be organized into tables connected through foreign keys.

For example, a document database might store a user as:

```json
{
  "_id": 1,
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "address": {
    "city": "Gazipur",
    "country": "Bangladesh"
  },
  "orders": [
    {
      "order_id": 101,
      "total": 2500
    },
    {
      "order_id": 103,
      "total": 3200
    }
  ]
}
```

The document contains nested objects and an array of orders.

This structure can represent related information together without requiring a traditional relational join for every retrieval.

**Main characteristics**

* Uses different data models depending on the database.
* Often supports flexible or schema-optional structures.
* Can represent nested and hierarchical information.
* May provide specialized query mechanisms.
* Many systems support horizontal distribution.
* Relationships can be represented through embedding, references, or graph edges.
* Consistency and transaction guarantees vary by implementation.

**Popular non-relational databases**

* MongoDB
* Redis
* Apache Cassandra
* Neo4j
* Couchbase
* Amazon DynamoDB

# 🗁 Major Types of Non-Relational Databases

Non-relational databases are not a single database model. They include several distinct categories.

**Document databases**

Store information as documents, commonly using JSON-like structures.

Examples:

* MongoDB
* Couchbase

Common use cases:

* User profiles.
* Product catalogs.
* Content management.
* Flexible application data.

**Key-value databases**

Store values associated with unique keys.

Examples:

* Redis
* Amazon DynamoDB

Common use cases:

* Caching.
* Session management.
* Shopping carts.
* Real-time counters.

**Wide-column databases**

Organize information using rows and column families.

Examples:

* Apache Cassandra
* Apache HBase

Common use cases:

* Large-scale event storage.
* Distributed logging.
* High-volume write workloads.
* IoT data.

**Graph databases**

Represent entities as nodes and their connections as relationships.

Examples:

* Neo4j
* Amazon Neptune

Common use cases:

* Social networks.
* Recommendation engines.
* Fraud detection.
* Relationship analysis.

# 🗁 Structural Differences

The most important difference is how the two database categories represent information.

Consider an application that stores users and their orders.

**Relational representation**

```text
users
┌────┬──────────┬───────────────────────┐
│ id │ name     │ email                 │
├────┼──────────┼───────────────────────┤
│ 1  │ Muhammad │ muhammad@example.com  │
│ 2  │ Ahmed    │ ahmed@example.com     │
└────┴──────────┴───────────────────────┘

orders
┌─────┬─────────┬───────┐
│ id  │ user_id │ total │
├─────┼─────────┼───────┤
│ 101 │ 1       │ 2500  │
│ 102 │ 2       │ 1800  │
│ 103 │ 1       │ 3200  │
└─────┴─────────┴───────┘
```

The relationship is represented through the `user_id` foreign key.

**Document representation**

```json
[
  {
    "_id": 1,
    "name": "Muhammad",
    "email": "muhammad@example.com",
    "orders": [
      {
        "order_id": 101,
        "total": 2500
      },
      {
        "order_id": 103,
        "total": 3200
      }
    ]
  },
  {
    "_id": 2,
    "name": "Ahmed",
    "email": "ahmed@example.com",
    "orders": [
      {
        "order_id": 102,
        "total": 1800
      }
    ]
  }
]
```

The related order information is embedded inside each user document.

Both approaches can represent the same business information, but they have different modeling and querying characteristics.

# 🗁 Relational vs Non-Relational Comparison

| Feature | Relational | Non-Relational |
|---|---|---|
| Data model | Tables | Documents, key-value, graph, wide-column, etc. |
| Data structure | Rows and columns | Depends on database model |
| Schema | Generally predefined | Often flexible or model-specific |
| Relationships | Keys and relational constraints | Embedding, references, edges, or application logic |
| Query language | Primarily SQL | Varies by technology |
| Joins | Commonly supported | Support varies |
| Transactions | Commonly supported | Depends on implementation |
| Data integrity | Constraints and relational mechanisms | Database-specific mechanisms |
| Scaling | Vertical and horizontal approaches | Often designed for distributed scaling |
| Data duplication | Often reduced through normalization | May be intentionally introduced |
| Query patterns | Flexible relational queries | Often optimized for known access patterns |
| Examples | PostgreSQL, MySQL | MongoDB, Redis, Cassandra, Neo4j |

These are general comparisons, not universal limitations. Modern relational databases support JSON, distributed deployment, and advanced scaling. Several NoSQL systems support transactions, strong consistency, and structured schemas.

# 🗁 Schema and Flexibility

Schema describes how information is organized and what structures or constraints apply to it.

**Relational schema**

Relational databases generally define table structures before inserting records.

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    age INTEGER
);
```

Each record follows the table's defined column structure.

If the application needs a new column, the schema can be changed:

```sql
ALTER TABLE users
ADD COLUMN country VARCHAR(100);
```

**Non-relational schema**

Many non-relational databases allow documents or records to contain different fields.

Example:

```json
{
  "_id": 1,
  "name": "Muhammad",
  "email": "muhammad@example.com"
}
```

Another document might contain additional information:

```json
{
  "_id": 2,
  "name": "Ahmed",
  "email": "ahmed@example.com",
  "country": "Bangladesh",
  "skills": [
    "JavaScript",
    "TypeScript"
  ]
}
```

Both documents can exist within the same collection in MongoDB.

However, flexible schemas do not eliminate the need for data validation. Applications can enforce document validation rules to maintain consistent structures.

# 🗁 Relationships and Data Modeling

Relational and non-relational databases approach relationships differently.

**Relational relationships**

Relational databases use keys and constraints to represent relationships.

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    total NUMERIC(10, 2) NOT NULL,

    CONSTRAINT fk_orders_users
        FOREIGN KEY (user_id)
        REFERENCES users(id)
);
```

The foreign key ensures that an order references an existing user.

Related information can be retrieved through joins:

```sql
SELECT
    users.name,
    orders.id,
    orders.total
FROM users
INNER JOIN orders
    ON users.id = orders.user_id;
```

**Non-relational relationships**

Non-relational databases can represent relationships in several ways.

Embedding:

```json
{
  "_id": 1,
  "name": "Muhammad",
  "address": {
    "city": "Gazipur",
    "country": "Bangladesh"
  }
}
```

Referencing:

```json
{
  "_id": 101,
  "user_id": 1,
  "total": 2500
}
```

Graph relationships:

```text
(Muhammad) ── PLACED ──> (Order 101)
```

The appropriate approach depends on how the application accesses and updates related information.

# 🗁 Transactions and Consistency

A transaction is a group of database operations treated as a single logical unit.

Relational databases commonly provide ACID transaction guarantees:

* Atomicity.
* Consistency.
* Isolation.
* Durability.

For example, transferring money between two bank accounts requires two updates:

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

Both changes should succeed together. If the operation fails before committing, the transaction can be rolled back.

Non-relational databases have different transaction capabilities.

For example:

* MongoDB supports atomic operations at the single-document level and multi-document transactions.
* Redis supports transactions using commands such as `MULTI` and `EXEC`, with semantics different from conventional relational transactions.
* Cassandra provides lightweight transactions for specific conditional operations and consistency requirements.

Therefore, it is inaccurate to assume that non-relational databases cannot support transactions.

The important consideration is understanding the exact guarantees provided by the selected database.

# 🗁 Scalability Differences

Scalability describes a system's ability to handle increasing workloads.

Two common approaches are vertical scaling and horizontal scaling.

**Vertical scaling**

Increasing the resources of an existing server.

```text
Before:
┌─────────────────┐
│ Database Server │
│  4 CPU / 16 GB  │
└─────────────────┘

After:
┌─────────────────┐
│ Database Server │
│  16 CPU / 64 GB │
└─────────────────┘
```

Benefits:

* Relatively straightforward.
* Often requires fewer architectural changes.
* Can improve performance significantly.

Limitations:

* Hardware capacity has practical limits.
* More powerful hardware can become expensive.
* A single server may remain an availability bottleneck.

**Horizontal scaling**

Adding more servers or nodes to distribute workload or data.

```text
          ┌──────────────┐
          │ Application  │
          └──────┬───────┘
                 │
          ┌──────┴──────┐
          │ Distribution│
          │   Layer     │
          └──┬────┬─────┘
             │    │
          ┌──▼─┐ ┌▼───┐
          │Node│ │Node│
          │  1 │ │  2 │
          └────┘ └────┘
```

Benefits:

* Additional capacity can be introduced.
* Workloads can be distributed.
* Appropriate architectures can improve availability.

Limitations:

* More complex infrastructure.
* Network communication overhead.
* Data distribution and coordination challenges.
* More complicated operational management.

Many NoSQL databases were designed around distributed architectures, but relational databases can also scale horizontally through replication, sharding, and distributed database technologies.

# 🗁 Performance Considerations

Neither relational nor non-relational databases are universally faster.

Performance depends on:

* Data model.
* Query patterns.
* Index design.
* Dataset size.
* Read and write frequency.
* Transaction requirements.
* Hardware resources.
* Network latency.
* Database configuration.

For example:

**Scenario: Retrieve a user by email**

A relational database with an index on the email column can efficiently retrieve the user.

```sql
SELECT *
FROM users
WHERE email = 'muhammad@example.com';
```

**Scenario: Retrieve a cached session**

A key-value database can retrieve session data directly using a known key.

```text
GET session:abc123
```

**Scenario: Find friends of friends**

A graph database may provide a natural model for traversing relationships.

The correct choice depends on the access pattern rather than a general claim that one category is faster.

# 🗁 When to Use Relational Databases

Relational databases are often a strong choice when:

* Data has clearly defined relationships.
* Referential integrity is important.
* Complex joins are required.
* Transactions involve multiple related records.
* Structured querying is important.
* Business rules require database-level constraints.
* The application needs flexible reporting across related entities.

Typical examples:

* Banking systems.
* E-commerce platforms.
* Enterprise resource planning systems.
* Accounting applications.
* Inventory management systems.
* Reservation systems.

# 🗁 When to Use Non-Relational Databases

Non-relational databases can be appropriate when:

* Data naturally fits a specialized data model.
* Documents contain nested or evolving structures.
* Key-based access dominates the workload.
* Relationship traversal is central to queries.
* Large distributed workloads require a suitable architecture.
* Time-series ingestion or other specialized access patterns dominate.

Typical examples:

* Caching platforms.
* Event-processing systems.
* IoT applications.
* Social graph applications.
* Large-scale distributed logging.
* Flexible product catalogs.

A non-relational database should be selected because its data model and capabilities fit the requirements, not simply because the application is expected to become large.

# 🗁 Can SQL and NoSQL Work Together?

Yes. Modern application architectures frequently use multiple database technologies when different workloads justify them.

This approach is commonly called **polyglot persistence**.

Consider an e-commerce application:

```text
                    ┌──────────────────┐
                    │    Frontend      │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Backend API      │
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
       ┌────────────┐ ┌────────────┐ ┌────────────┐
       │ PostgreSQL │ │   Redis    │ │  MongoDB   │
       │            │ │            │ │            │
       │ Orders     │ │ Cache      │ │ Flexible   │
       │ Payments   │ │ Sessions   │ │ Content    │
       │ Users      │ │ Counters   │ │ Documents  │
       └────────────┘ └────────────┘ └────────────┘
```

Possible responsibilities:

| Database | Responsibility |
|---|---|
| PostgreSQL | Users, orders, payments, inventory |
| Redis | Caching, sessions, rate limiting |
| MongoDB | Flexible content or document-oriented data |

This architecture can provide specialized capabilities, but it also introduces additional infrastructure, synchronization, backup, monitoring, and consistency challenges.

Start with a single database when possible and introduce additional technologies only when the requirements justify them.

# 🗁 Practical Example: E-Commerce Data Modeling

Consider an application that manages customers and their purchases.

**Relational approach**

Create separate tables:

```sql
CREATE TABLE customers (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);

CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    total NUMERIC(10, 2) NOT NULL,

    FOREIGN KEY (customer_id)
        REFERENCES customers(id)
);
```

Advantages:

* Customer information is stored independently.
* Orders reference existing customers.
* Customer information does not need to be duplicated for every order.
* Joins support flexible reporting.

**Document approach**

Store a customer and embedded order summaries:

```json
{
  "_id": 1,
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "orders": [
    {
      "order_id": 101,
      "total": 2500,
      "status": "completed"
    },
    {
      "order_id": 102,
      "total": 1800,
      "status": "pending"
    }
  ]
}
```

Advantages:

* Related information can be retrieved together.
* Nested structures are natural.
* Some read operations require fewer separate database requests.

However, embedding every order inside a customer document may become problematic if customers accumulate large numbers of orders or if orders need independent lifecycle management.

A separate orders collection with customer references may be more appropriate.

The correct design depends on document size, query patterns, update frequency, and consistency requirements.

# 🗁 Common Misconceptions

**Relational databases are always better for structured data.**

Relational databases are excellent for many structured workloads, but specialized non-relational systems can also manage structured information effectively.

**NoSQL databases do not have schemas.**

Many NoSQL databases have flexible schemas, while others enforce schemas or validation rules.

**NoSQL automatically means horizontal scalability.**

Horizontal scaling depends on the specific database architecture and configuration.

**Relational databases cannot handle large datasets.**

Relational databases can manage very large datasets using appropriate indexing, partitioning, replication, and distributed architectures.

**Non-relational databases are always faster.**

Performance depends on the workload, data model, query design, and infrastructure.

**Using multiple databases always improves architecture.**

Additional databases introduce operational complexity and should solve an identifiable problem.

# 🗁 Knowledge Check

* What is a relational database?
* What is a non-relational database?
* What does NoSQL mean?
* What are the four major categories of NoSQL databases?
* How do relational databases represent relationships?
* How can document databases represent related information?
* What is the difference between a primary key and a foreign key?
* What are the differences between embedding and referencing?
* Do NoSQL databases support transactions?
* What is vertical scaling?
* What is horizontal scaling?
* What is polyglot persistence?
* When would PostgreSQL be preferable to MongoDB?
* When would Redis be preferable to PostgreSQL?

# 🗁 Practical Exercises

**Exercise: Compare data models**

Create a simple user-and-orders example using:

* PostgreSQL tables.
* MongoDB documents.
* Redis key-value pairs.

Explain how each database represents the same information.

**Exercise: Design a relational schema**

Design tables for:

* Customers.
* Products.
* Orders.
* Order items.
* Payments.

Identify primary keys, foreign keys, and relationships.

**Exercise: Design a document model**

Represent the same e-commerce data using MongoDB documents.

Decide which information should be embedded and which should be stored separately.

Explain the trade-offs.

**Exercise: Database selection**

Choose a suitable database for each requirement:

* A financial transaction system.
* A session management service.
* A social relationship platform.
* A product catalog with flexible attributes.
* A large-scale IoT monitoring platform.

Explain your choices based on data models and workload characteristics.

# 🗁 Key Takeaways

* Relational databases organize data into tables and establish relationships through keys.
* Non-relational databases use document, key-value, wide-column, and graph models.
* Relational databases commonly provide strong schema enforcement and referential integrity.
* Non-relational databases offer different modeling and distribution capabilities.
* Both categories can support transactions, but their guarantees vary.
* Neither category is universally faster or more scalable.
* Database performance depends on workload, queries, indexing, and infrastructure.
* SQL and NoSQL technologies can coexist through polyglot persistence.
* The right database is the one that satisfies the application's actual requirements with acceptable complexity and cost.

# 🗁 Further Reading

* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [Redis Documentation](https://redis.io/docs/)
* [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)
* [Neo4j Documentation](https://neo4j.com/docs/)
* [AWS: SQL vs NoSQL](https://aws.amazon.com/nosql/)
* [Google Cloud: Relational vs Non-Relational Databases](https://cloud.google.com/discover/what-is-a-relational-database)
