# Database Terminology

Database terminology refers to the technical vocabulary used to describe database structures, operations, relationships, constraints, performance, and administration.

Understanding database terminology is essential for working with database management systems, designing schemas, writing queries, troubleshooting problems, and communicating effectively with developers and database administrators.

Different database systems may use different terminology for similar concepts. Some terms are specific to relational databases, while others apply to document databases, key-value stores, and other database technologies.

This document introduces the fundamental terminology used across database systems.

# 🗁 Database and DBMS

**Database**

A database is an organized collection of data stored electronically.

Examples:

* An e-commerce database containing customers, products, and orders.
* A school database containing students, courses, and grades.
* A banking database containing accounts and transactions.

**Database Management System (DBMS)**

A DBMS is software that allows users and applications to create, manage, query, and maintain databases.

Examples:

* PostgreSQL
* MySQL
* Microsoft SQL Server
* MongoDB
* Redis
* Oracle Database

**Database Server**

A database server is the service or system that accepts database requests and processes them.

**Database Client**

A database client is an application, tool, or library that communicates with a database server.

| Term | Meaning |
| --- | --- |
| Database | Organized collection of data |
| DBMS | Software that manages databases |
| Database Server | Service that processes database requests |
| Database Client | Interface used to communicate with a database |

# 🗁 Database Organization

**Database Instance**

A database instance generally refers to a running database environment or server process that manages database operations.

Its exact meaning depends on the database system.

In PostgreSQL, an instance commonly refers to a running PostgreSQL server process and its associated data directory and configuration.

**Schema**

A schema is a logical namespace used to organize database objects.

In PostgreSQL, schemas can contain:

* Tables
* Views
* Indexes
* Functions
* Sequences
* Types

Example:

```sql
CREATE SCHEMA sales;

CREATE TABLE sales.orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    total NUMERIC(10, 2)
);
```

**Database Object**

A database object is an entity created and managed inside a database.

Examples:

* Tables
* Views
* Indexes
* Constraints
* Functions
* Triggers
* Sequences

**Metadata**

Metadata is information that describes the structure and properties of stored data.

Examples:

* Table names.
* Column names.
* Data types.
* Constraints.
* Index definitions.
* Database permissions.

Metadata is commonly stored in system catalogs or information schemas.

# 🗁 Table, Row, and Column

These are fundamental concepts in relational databases.

**Table**

A table is a database object that organizes data into rows and columns.

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150)
);
```

**Row**

A row represents a single record in a table.

Example:

```text
id | name  | email
---|-------|------------------
1  | Alice | alice@example.com
2  | Bob   | bob@example.com
```

Each row represents one user.

**Column**

A column represents an attribute of the records stored in a table.

In the example:

* `id` stores user identifiers.
* `name` stores user names.
* `email` stores email addresses.

**Field**

The term field commonly refers to an individual data element.

Depending on the context, it may refer to a column definition or a particular value within a record.

**Record**

A record is another term for a row representing one logical entity.

| Term | Meaning |
| --- | --- |
| Table | Collection of related records |
| Row | One record |
| Column | Attribute of a record |
| Field | Individual data element |
| Record | Logical collection of field values |

# 🗁 Data Types

A data type defines the kind of value that a column or field can store.

Common relational database data types include:

| Category | Examples | Purpose |
| --- | --- | --- |
| Integer | `SMALLINT`, `INTEGER`, `BIGINT` | Whole numbers |
| Decimal | `NUMERIC`, `DECIMAL` | Exact numeric values |
| Floating Point | `REAL`, `DOUBLE PRECISION` | Approximate numeric values |
| Character | `CHAR`, `VARCHAR`, `TEXT` | Text |
| Boolean | `BOOLEAN` | True or false |
| Date and Time | `DATE`, `TIME`, `TIMESTAMP` | Temporal values |
| Binary | `BYTEA` | Binary data |
| JSON | `JSON`, `JSONB` | Structured JSON data |

Example:

```sql
CREATE TABLE products (
    id BIGINT,
    name VARCHAR(150),
    price NUMERIC(10, 2),
    available BOOLEAN,
    created_at TIMESTAMP
);
```

Choosing appropriate data types improves data integrity, storage efficiency, and query behavior.

# 🗁 Keys

Keys identify records and establish relationships between tables.

**Primary Key**

A primary key uniquely identifies each row in a table.

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100)
);
```

Primary key properties:

* Must contain unique values.
* Cannot contain `NULL`.
* A table can have only one primary key constraint.
* A primary key can consist of multiple columns.

**Foreign Key**

A foreign key establishes a relationship between tables by referencing a primary key or another suitable unique key.

Example:

```sql
CREATE TABLE orders (
    id BIGINT PRIMARY KEY,
    user_id BIGINT REFERENCES users(id)
);
```

**Candidate Key**

A candidate key is a minimal set of columns that can uniquely identify a row.

A table may have multiple candidate keys.

**Alternate Key**

An alternate key is a candidate key that was not selected as the primary key.

**Composite Key**

A composite key consists of multiple columns used together to identify a record.

Example:

```sql
CREATE TABLE order_items (
    order_id BIGINT,
    product_id BIGINT,
    quantity INTEGER,
    PRIMARY KEY (order_id, product_id)
);
```

**Unique Key**

A unique constraint ensures that values in a column or combination of columns do not duplicate one another.

Example:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    email VARCHAR(150) UNIQUE
);
```

**Surrogate Key**

A surrogate key is an artificial identifier generated for database records.

Example:

```sql
id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
```

**Natural Key**

A natural key is an identifier derived from meaningful business data.

Examples:

* National identification number.
* Product SKU.
* International Standard Book Number (ISBN).

Natural keys may have business meaning, while surrogate keys are primarily used for identification.

# 🗁 Constraints

A constraint is a rule enforced by the database to maintain data integrity.

Common SQL constraints include:

**NOT NULL**

Prevents a column from storing `NULL`.

```sql
name VARCHAR(100) NOT NULL
```

**UNIQUE**

Prevents duplicate values.

```sql
email VARCHAR(150) UNIQUE
```

**PRIMARY KEY**

Uniquely identifies records.

```sql
id BIGINT PRIMARY KEY
```

**FOREIGN KEY**

Enforces referential integrity between related tables.

```sql
user_id BIGINT REFERENCES users(id)
```

**CHECK**

Enforces a condition on column values.

```sql
price NUMERIC(10, 2) CHECK (price >= 0)
```

**DEFAULT**

Provides a default value when an insert does not supply one.

```sql
status VARCHAR(20) DEFAULT 'pending'
```

Constraints help prevent invalid data from entering the database.

# 🗁 Relationships

A relationship describes how records in different tables are associated.

Common relationship types include:

**One-to-One (1:1)**

One record in a table is associated with at most one record in another table.

Example:

```text
users
-----
id

user_profiles
-------------
id
user_id
```

**One-to-Many (1:N)**

One record in a table can be associated with multiple records in another table.

Example:

```text
users
-----
id

orders
------
id
user_id
```

One user can have multiple orders.

**Many-to-Many (M:N)**

Multiple records in one table can be associated with multiple records in another table.

Example:

```text
students
--------
id

courses
-------
id

student_courses
---------------
student_id
course_id
```

The junction table `student_courses` represents the many-to-many relationship.

# 🗁 Indexes

An index is a database structure that helps locate records efficiently.

Indexes can improve query performance by reducing the amount of data the database must scan.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Common index terminology:

| Term | Meaning |
| --- | --- |
| Index | Data structure used to accelerate data retrieval |
| B-tree | Balanced tree index structure |
| Hash Index | Index optimized for equality comparisons |
| Composite Index | Index containing multiple columns |
| Unique Index | Index that enforces uniqueness |
| Partial Index | Index containing only rows matching a condition |
| Covering Index | Index containing all required values for a particular query |
| Index Scan | Query execution operation that uses an index |
| Sequential Scan | Reads table rows sequentially |

Indexes improve some read operations but introduce storage and write-maintenance overhead.

# 🗁 SQL Operations

SQL (Structured Query Language) is used to define, manipulate, query, and control relational databases.

Common SQL operation categories include:

**DDL — Data Definition Language**

Defines and modifies database structures.

Examples:

* `CREATE`
* `ALTER`
* `DROP`
* `TRUNCATE`

**DML — Data Manipulation Language**

Modifies stored records.

Examples:

* `INSERT`
* `UPDATE`
* `DELETE`

**DQL — Data Query Language**

Retrieves data.

Example:

* `SELECT`

DQL is commonly used as a teaching classification, although SQL standards and implementations may classify statements differently.

**DCL — Data Control Language**

Manages database privileges.

Examples:

* `GRANT`
* `REVOKE`

**TCL — Transaction Control Language**

Controls transactions.

Examples:

* `BEGIN`
* `COMMIT`
* `ROLLBACK`
* `SAVEPOINT`

# 🗁 Transactions

A transaction is a logical unit of database operations that is treated as one unit of work.

Example:

A bank transfer involves:

* Deducting money from one account.
* Adding money to another account.

Both operations should succeed together or be rolled back.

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

Common transaction terminology:

**ACID**

A set of properties describing reliable transaction processing.

* Atomicity: All operations succeed or none are committed.
* Consistency: Transactions preserve database rules and invariants.
* Isolation: Concurrent transactions are controlled to prevent unacceptable interference.
* Durability: Committed changes survive failures according to the database's durability guarantees.

**COMMIT**

Makes a transaction's changes permanent.

**ROLLBACK**

Cancels uncommitted transaction changes.

**SAVEPOINT**

Creates a point inside a transaction to which operations can be rolled back.

**Isolation Level**

Defines how concurrent transactions interact and what data changes they can observe.

**Lock**

A concurrency-control mechanism used to coordinate access to database resources.

**Deadlock**

A situation in which transactions wait indefinitely for resources held by one another, creating a cycle of dependencies.

# 🗁 Normalization and Denormalization

**Normalization**

Normalization is the process of structuring relational database tables to reduce unnecessary duplication and improve data integrity.

Common normal forms include:

* First Normal Form (1NF).
* Second Normal Form (2NF).
* Third Normal Form (3NF).
* Boyce-Codd Normal Form (BCNF).

**Denormalization**

Denormalization intentionally introduces redundant or precomputed data to improve particular read workloads.

It can reduce expensive joins or repeated calculations but introduces additional consistency and maintenance requirements.

**Data Redundancy**

Data redundancy means storing the same information in multiple places.

Redundancy can be intentional or accidental.

**Data Integrity**

Data integrity refers to the accuracy, consistency, and validity of stored data.

Database constraints, transactions, keys, and application rules help maintain integrity.

# 🗁 Queries and Query Processing

**Query**

A query is a request to retrieve or manipulate database information.

Example:

```sql
SELECT *
FROM users
WHERE active = TRUE;
```

**Query Execution**

Query execution is the process of carrying out a database statement.

**Query Planner**

A query planner evaluates possible execution strategies and selects a plan.

**Query Optimizer**

The query optimizer attempts to choose an efficient execution strategy based on available statistics, indexes, and other information.

**Execution Plan**

An execution plan describes the operations the database intends to perform or actually performs when executing a query.

**EXPLAIN**

A command used to inspect a query's execution plan.

Example:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

**EXPLAIN ANALYZE**

In PostgreSQL, executes the statement and reports actual execution statistics alongside plan information.

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Because `EXPLAIN ANALYZE` executes the statement, using it on statements that modify data can produce real changes unless they are safely contained within a transaction that is rolled back.

# 🗁 Database Performance Terminology

Database performance describes how efficiently a database handles requests and workloads.

Important terms include:

**Latency**

The time required to complete an operation or request.

**Throughput**

The amount of work completed within a given period.

Examples:

* Queries per second.
* Transactions per second.
* Rows processed per second.

**Concurrency**

The ability to process multiple operations during overlapping periods.

**Contention**

Competition between operations for shared resources.

Examples:

* Row locks.
* CPU resources.
* Memory.
* Disk I/O.
* Database connections.

**Cache**

A storage layer that keeps frequently accessed data available for faster retrieval.

**Buffer Cache**

A memory area used by a database to cache database pages and reduce physical storage reads.

**Slow Query**

A query whose execution time exceeds an acceptable performance threshold.

**N+1 Query Problem**

A performance problem in which an application executes one initial query followed by additional queries for individual records.

For example:

```text
1 query to retrieve 100 users
100 additional queries to retrieve their orders

Total: 101 queries
```

This often occurs in application data-access patterns and ORM usage.

# 🗁 Database Administration Terminology

**Backup**

A copy of database data used for recovery.

**Restore**

The process of recovering database data from a backup.

**Replication**

Maintaining copies of database data on multiple database servers.

**Primary**

A database node that accepts the primary write workload in a primary-replica architecture.

**Replica**

A database node that receives replicated data from another node.

**Failover**

The process of switching database operations to another node when the current primary becomes unavailable.

**High Availability (HA)**

An architecture designed to minimize service interruption.

**Disaster Recovery (DR)**

A strategy for restoring database services after a major failure.

**Point-in-Time Recovery (PITR)**

A recovery technique that restores a database to a specific point in time using backups and transaction logs.

**Migration**

A controlled change to database structure or schema.

Examples:

* Creating a table.
* Adding a column.
* Changing a data type.
* Creating an index.
* Adding a constraint.

**Seed Data**

Initial or sample records inserted into a database to prepare an environment for development, testing, or demonstration.

# 🗁 NoSQL Terminology

NoSQL databases use different data models and terminology from relational databases.

**Document**

A structured data object stored in a document database.

MongoDB documents are represented using BSON, a binary-encoded document format.

Example:

```json
{
  "_id": 1,
  "name": "Alice",
  "email": "alice@example.com",
  "active": true
}
```

**Collection**

A collection is a group of documents in MongoDB.

It is broadly comparable to a relational table, although the data models differ.

**Key-Value Pair**

A data structure that associates a unique key with a value.

Example:

```text
user:1 -> Alice
user:2 -> Bob
```

Redis commonly uses key-value storage.

**Partition**

A partition is a division of a dataset into smaller logical or physical sections.

**Sharding**

Sharding distributes data across multiple database servers or nodes.

**Replica Set**

In MongoDB, a replica set is a group of database nodes that maintain the same dataset and provide redundancy.

**Eventual Consistency**

A consistency model in which replicas may temporarily contain different values but are expected to converge if updates stop and replication continues.

**Schema Flexibility**

The ability to store documents with varying structures rather than requiring every record to follow an identical relational table definition.

# 🗁 NULL and Missing Values

**NULL**

`NULL` represents an unknown, missing, or inapplicable value in SQL.

It is not the same as:

* Zero.
* An empty string.
* `FALSE`.
* An empty collection.

Example:

```sql
SELECT *
FROM users
WHERE phone IS NULL;
```

SQL uses three-valued logic:

* TRUE
* FALSE
* UNKNOWN

A comparison involving `NULL` usually evaluates to UNKNOWN.

Therefore, use `IS NULL` and `IS NOT NULL` instead of equality comparisons with `NULL`.

**Default Value**

A default value is automatically supplied when an insert omits a column value.

**Missing Field**

In document databases, a field may be absent from a document entirely.

A missing field is conceptually different from a field explicitly storing `null`.

For example:

```json
{
  "name": "Alice"
}
```

Here, `email` is missing.

```json
{
  "name": "Alice",
  "email": null
}
```

Here, `email` exists and contains a null value.

# 🗁 Database Security Terminology

**Authentication**

Verifies the identity of a user or application.

**Authorization**

Determines what an authenticated identity is allowed to access or modify.

**Role**

A database security identity or group used to manage permissions.

**Privilege**

A specific permission granted to a database role.

Examples:

* `SELECT`
* `INSERT`
* `UPDATE`
* `DELETE`
* `CREATE`

**Least Privilege**

A security principle that gives users and applications only the permissions required for their responsibilities.

**SQL Injection**

A vulnerability in which untrusted input changes the intended structure of an SQL statement.

**Encryption at Rest**

Protects stored database files and related storage media.

**Encryption in Transit**

Protects data while it travels between clients and servers.

**Audit Log**

A record of selected database activities used for security, compliance, and troubleshooting.

# 🗁 Common Terminology Comparison

| Term A | Term B | Difference |
| --- | --- | --- |
| Database | DBMS | Stored data vs management software |
| Database Client | Database Server | Initiates requests vs processes requests |
| Table | Schema | Data structure vs logical namespace |
| Row | Column | Record vs attribute |
| Primary Key | Foreign Key | Identifies a record vs references another key |
| Unique Constraint | Primary Key | Enforces uniqueness vs identifies each row and disallows NULL |
| Index | Constraint | Access optimization structure vs data-integrity rule |
| Authentication | Authorization | Identity verification vs permission checking |
| COMMIT | ROLLBACK | Finalizes changes vs cancels uncommitted changes |
| Backup | Replication | Recovery copy vs maintained data copy |
| Normalization | Denormalization | Reduces redundancy vs intentionally introduces it |
| Latency | Throughput | Time per operation vs amount of work per unit of time |
| SQL NULL | Empty String | Unknown or missing value vs a string containing no characters |
| SQL Database | NoSQL Database | Relational data model vs non-relational data models |

# 🗁 Practical Exercises

**Exercise: Identify Database Components**

Consider an e-commerce database containing:

* Users.
* Products.
* Orders.
* Order items.
* Payments.

Identify:

* Database objects.
* Tables.
* Rows.
* Columns.
* Primary keys.
* Foreign keys.
* Relationships.
* Constraints.

**Exercise: Identify SQL Terminology**

Study the following SQL statement:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    total NUMERIC(10, 2) CHECK (total >= 0),
    status VARCHAR(30) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Identify:

* Data definition language.
* Database object.
* Columns.
* Data types.
* Primary key.
* Foreign key.
* NOT NULL constraint.
* CHECK constraint.
* DEFAULT values.

**Exercise: Explore Database Metadata**

Execute the following PostgreSQL queries:

```sql
SELECT current_database();

SELECT current_user;

SELECT version();

SELECT *
FROM information_schema.tables
WHERE table_schema = 'public';
```

Identify what information each query returns.

**Exercise: Explore Database Performance**

Execute:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'alice@example.com';
```

Identify:

* Execution plan.
* Scan type.
* Estimated rows.
* Estimated cost.

**Exercise: Compare SQL and NoSQL Terminology**

Compare PostgreSQL and MongoDB.

Identify the equivalents or conceptual differences between:

* Table and collection.
* Row and document.
* Column and field.
* Primary key and `_id`.
* Schema and document structure.
* SQL query and document query.

# 🗁 Knowledge Check

* What is the difference between a database and a DBMS?
* What is a database schema?
* What is metadata?
* What is the difference between a row and a column?
* What is a primary key?
* What is a foreign key?
* What is a composite key?
* What is a database constraint?
* What is referential integrity?
* What is an index?
* What is the difference between DDL and DML?
* What are the ACID properties?
* What is a database transaction?
* What is normalization?
* What is denormalization?
* What is a query execution plan?
* What is the difference between latency and throughput?
* What is database replication?
* What is point-in-time recovery?
* What is the difference between authentication and authorization?
* What is the difference between SQL `NULL` and an empty string?
* What is the difference between a MongoDB collection and a document?

# 🗁 Key Takeaways

* Database terminology provides a common vocabulary for database development and administration.
* A database contains organized data, while a DBMS manages that data.
* Relational databases organize information into tables, rows, and columns.
* Keys and constraints maintain relationships and data integrity.
* Indexes help improve data retrieval performance.
* SQL provides commands for defining, manipulating, querying, and controlling data.
* Transactions provide reliable execution through ACID properties.
* Normalization and denormalization influence database structure and performance.
* Query plans help developers understand database execution behavior.
* Backup, replication, and recovery are essential administration concepts.
* NoSQL databases introduce concepts such as documents, collections, key-value pairs, and sharding.
* Security terminology distinguishes identity verification from access control.

# 🗁 Further Reading

* [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
* [PostgreSQL Glossary](https://www.postgresql.org/docs/current/glossary.html)
* [MySQL Reference Manual](https://dev.mysql.com/doc/refman/8.4/en/)
* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [Redis Documentation](https://redis.io/docs/latest/)
* [SQL Standard Overview](https://www.iso.org/standard/76583.html)
