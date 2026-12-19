# Database Basics

A database is an organized collection of data that can be stored, accessed, managed, and updated efficiently.

Modern applications generate and process large amounts of information. An e-commerce application stores customers, products, orders, payments, and inventory. A social media platform manages users, posts, comments, messages, and relationships.

Without a structured data-management system, storing and retrieving this information would become difficult, inefficient, and unreliable.

Databases solve this problem by providing a systematic way to organize and manage application data.

# 🗁 What Is Data?

Data refers to raw facts, values, or observations that can be stored and processed.

Examples:

```text
Muhammad
muhammad@example.com
25
Bangladesh
true
2026-11-24
```

Individually, these values represent pieces of information. When organized and interpreted in a meaningful context, they become useful for applications.

For example:

```json
{
  "id": 101,
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "age": 25,
  "country": "Bangladesh",
  "active": true
}
```

This structured representation describes a user.

# 🗁 What Is a Database?

A database is a systematized collection of related data stored electronically.

It allows applications and users to:

* Store information.
* Retrieve existing information.
* Insert new records.
* Update existing records.
* Delete unnecessary records.
* Search and filter information.
* Maintain relationships between related data.
* Protect information through access controls.
* Preserve data consistency and integrity.

For example, an online shopping application's database might contain:

```text
ecommerce
│
├── users
├── products
├── categories
├── orders
├── order_items
├── payments
└── reviews
```

Each collection or table stores a particular category of information.

The exact structure depends on the database technology being used.

# 🗁 What Is a DBMS?

DBMS stands for **Database Management System**.

A DBMS is software that allows users and applications to create, access, manipulate, organize, and manage databases.

Instead of directly managing database files, applications communicate with the DBMS, which handles database operations.

Examples of DBMS software include:

* PostgreSQL
* MySQL
* Microsoft SQL Server
* Oracle Database
* MongoDB
* Redis
* SQLite

A DBMS generally provides:

* Data storage and retrieval.
* Query processing.
* Data manipulation.
* Transaction management.
* Concurrency control.
* Authentication and authorization.
* Backup and recovery mechanisms.
* Data integrity enforcement.
* Performance optimization.

# 🗁 Database vs DBMS

A database and a DBMS are related but different concepts.

| Database | DBMS |
| --- | --- |
| An organized collection of data. | Software that manages databases. |
| Contains stored information. | Provides access to stored information. |
| Represents the data being managed. | Represents the management system. |
| Example: `ecommerce` database. | Example: PostgreSQL. |

**Example:**

Suppose PostgreSQL is installed on a server.

* PostgreSQL is the DBMS.
* `ecommerce` is a database managed by PostgreSQL.
* `users`, `products`, and `orders` are tables inside that database.
* Individual rows contain actual records.

# 🗁 Why Do Applications Need Databases?

Applications need databases because they must preserve information beyond the lifetime of an individual program execution.

Consider a registration form.

A user submits:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com",
  "password": "hashed_password"
}
```

The application needs to store this information so that the user can log in later.

Without persistent storage, the information might disappear when the application restarts.

Databases provide persistent storage and several other capabilities.

**Data persistence**

Information remains available after an application or database process restarts, subject to the database's durability and storage configuration.

**Efficient retrieval**

Applications can retrieve specific records without loading every stored record into application memory.

**Data organization**

Related information can be organized into tables, documents, key-value pairs, graphs, or other structures.

**Data integrity**

Constraints and validation mechanisms help prevent invalid or inconsistent information.

**Concurrency**

Multiple users and application processes can access and modify data concurrently.

**Security**

Authentication, authorization, encryption, and auditing mechanisms help protect sensitive information.

**Scalability**

Database systems provide different strategies for handling increasing data volumes and workloads.

# 🗁 How Does a Database Work?

Most database-backed applications use a client-server architecture.

The application sends a request to the database system. The database processes that request and returns a result.

A simplified communication flow:

```text
┌──────────────────────┐
│      User            │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Frontend           │
│   Browser / Mobile   │
└──────────┬───────────┘
           │ HTTP Request
           ▼
┌──────────────────────┐
│   Backend            │
│   Application Server │
└──────────┬───────────┘
           │ Database Query
           ▼
┌──────────────────────┐
│   Database Server    │
│   DBMS                │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│   Stored Data        │
└──────────────────────┘
```

The typical workflow:

* A user interacts with the frontend.
* The frontend sends an HTTP request to the backend.
* The backend validates the request and applies business logic.
* The backend sends a database query.
* The DBMS processes the query and accesses the stored data.
* The database returns the result.
* The backend prepares an appropriate response.
* The frontend displays the result to the user.

The frontend generally should not connect directly to a database that contains private application data. Database credentials and privileged access belong on the server side.

# 🗁 CRUD Operations

CRUD represents the four fundamental operations performed on persistent data.

| Operation | Meaning | Purpose |
| --- | --- | --- |
| Create | Insert | Add new data. |
| Read | Select | Retrieve existing data. |
| Update | Modify | Change existing data. |
| Delete | Remove | Remove existing data. |

Consider a user-management application.

**Create**

Register a new user.

```sql
INSERT INTO users (name, email)
VALUES ('Muhammad', 'muhammad@example.com');
```

**Read**

Retrieve users.

```sql
SELECT *
FROM users;
```

**Update**

Change a user's name.

```sql
UPDATE users
SET name = 'Muhammad Iqbal'
WHERE id = 1;
```

**Delete**

Remove a user.

```sql
DELETE FROM users
WHERE id = 1;
```

These examples use SQL syntax. Specific syntax and capabilities vary between database systems.

# 🗁 Database Models

A database model describes how information is structured, stored, and related.

Common database models include:

**Relational model**

Organizes data into tables containing rows and columns.

Examples:

* PostgreSQL
* MySQL
* Microsoft SQL Server

**Document model**

Stores information as documents, commonly using JSON-like structures.

Examples:

* MongoDB
* Couchbase

**Key-value model**

Stores data as key-value pairs.

Examples:

* Redis
* Amazon DynamoDB

**Wide-column model**

Organizes data into rows and column families, supporting distributed data workloads.

Examples:

* Apache Cassandra
* HBase

**Graph model**

Represents information through nodes, relationships, and properties.

Examples:

* Neo4j
* Amazon Neptune

These models have different strengths and are suitable for different application requirements.

# 🗁 Database Schema and Data

A database schema describes the logical structure of a database.

Depending on the database model, a schema may define:

* Tables or collections.
* Columns or fields.
* Data types.
* Primary keys.
* Foreign keys.
* Constraints.
* Relationships.
* Indexes.
* Views.

For example, a relational database might have this table definition:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

This schema defines the structure and constraints of a `users` table.

The actual user records are the data stored within that structure.

# 🗁 Database Storage

Databases ultimately store information using persistent storage, typically disks or SSDs.

However, database systems do not necessarily read and write every operation directly from physical storage.

They commonly use:

* Memory buffers and caches.
* Storage engines.
* Data files.
* Transaction logs.
* Index structures.
* Checkpoints.

For example, PostgreSQL uses shared buffers for caching database pages and write-ahead logging (WAL) to support crash recovery and durability.

The exact storage architecture depends on the database engine.

# 🗁 Database vs File System

A file system stores information in files and directories. A DBMS provides higher-level mechanisms for structured data management.

| Feature | File System | DBMS |
| --- | --- | --- |
| Data organization | Files and directories | Tables, documents, and other structures |
| Querying | Application-dependent | Database query mechanisms |
| Relationships | Usually managed by applications | Supported by database models |
| Transactions | Not generally database-style | Supported by many DBMSs |
| Concurrency | File-level mechanisms | Database concurrency control |
| Integrity constraints | Application-dependent | Built-in mechanisms |
| Access control | File permissions | Database-level permissions |
| Recovery | File-system mechanisms and backups | Database recovery mechanisms |

A file system is still essential because database files, logs, and backups must be stored somewhere.

The two technologies serve different but complementary purposes.

# 🗁 Types of Database Operations

Database operations extend beyond CRUD.

**DDL — Data Definition Language**

Defines or changes database structures.

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY,
    name VARCHAR(150)
);
```

**DML — Data Manipulation Language**

Modifies stored records.

```sql
INSERT INTO products (id, name)
VALUES (1, 'Laptop');
```

**DQL — Data Query Language**

Retrieves information.

```sql
SELECT *
FROM products;
```

**DCL — Data Control Language**

Controls database permissions.

```sql
GRANT SELECT ON products TO app_user;
```

**TCL — Transaction Control Language**

Controls transactions.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

COMMIT;
```

These categories are commonly used to explain SQL operations. Their exact classification can vary between educational references and database implementations.

# 🗁 Common Database Technologies

| Technology | Database Model | Common Use Cases |
| --- | --- | --- |
| PostgreSQL | Relational | Complex queries and transactional applications |
| MySQL | Relational | Web applications and content management |
| SQLite | Relational | Embedded applications and local storage |
| MongoDB | Document | Flexible document-oriented applications |
| Redis | Key-value and data structures | Caching, queues, and real-time data |
| Cassandra | Wide-column | Distributed, high-volume workloads |
| Neo4j | Graph | Relationship-heavy data and graph analysis |

Choosing a database depends on the application's data model, consistency requirements, workload, operational constraints, and scalability needs.

# 🗁 Practical Example: Designing a Simple User Database

Consider a basic application that manages registered users.

The application needs to store:

* User ID.
* Full name.
* Email address.
* Account status.
* Registration date.

A PostgreSQL implementation:

```sql
CREATE DATABASE learning_db;
```

Connect to the database and create a table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Insert a user:

```sql
INSERT INTO users (full_name, email)
VALUES (
    'Muhammad Iqbal',
    'muhammad@example.com'
);
```

Retrieve users:

```sql
SELECT
    id,
    full_name,
    email,
    is_active,
    created_at
FROM users;
```

Update account status:

```sql
UPDATE users
SET is_active = FALSE
WHERE id = 1;
```

Delete a user:

```sql
DELETE FROM users
WHERE id = 1;
```

This small example demonstrates how an application can use a database to manage persistent information.

# 🗁 Best Practices

* Choose a database technology based on actual application requirements.
* Design data structures before implementing complex queries.
* Use appropriate data types.
* Define primary keys for entities that require unique identification.
* Apply constraints to protect data integrity.
* Use parameterized queries instead of building SQL queries through string concatenation.
* Avoid storing plaintext passwords.
* Apply least-privilege access permissions.
* Create and test database backups.
* Monitor database performance.
* Use transactions when multiple operations must succeed or fail together.
* Keep database credentials outside source code.
* Avoid unnecessary data duplication.

# 🗁 Common Misconceptions

**A database and a DBMS are the same thing.**

They are different. A database contains data, while a DBMS manages that data.

**Every database uses SQL.**

Not every database uses SQL. MongoDB uses document-oriented query mechanisms, while Redis provides commands for working with keys and data structures.

**A database is simply a collection of files.**

Database systems manage structured data through storage engines, indexes, transaction processing, concurrency control, and other mechanisms.

**NoSQL databases do not support relationships or transactions.**

NoSQL systems vary considerably. Some support relationships through references or application-level modeling, and many provide transaction capabilities.

**More indexes always make a database faster.**

Indexes can improve read performance but introduce storage overhead and additional work during writes and maintenance.

# 🗁 Knowledge Check

Test your understanding:

* What is data?
* What is a database?
* What does DBMS stand for?
* What is the difference between a database and a DBMS?
* Why do applications need persistent storage?
* What are the four CRUD operations?
* What is a database schema?
* What is the difference between a relational and document database?
* How does a backend application communicate with a database server?
* Why are database transactions important?

# 🗁 Practical Exercises

**Exercise: Identify database concepts**

Consider an e-commerce application containing users, products, orders, and payments.

Identify:

* The database.
* The DBMS.
* The tables or collections.
* The individual records or documents.
* The possible relationships between the entities.

**Exercise: Practice CRUD operations**

Using PostgreSQL:

* Create a database named `practice_db`.
* Create a `users` table.
* Insert at least five users.
* Retrieve all users.
* Retrieve one user using their ID.
* Update an email address.
* Delete one user.

**Exercise: Compare database models**

Research PostgreSQL, MongoDB, and Redis.

For each technology, identify:

* Its primary data model.
* How it stores information.
* Its query or command interface.
* Two common use cases.
* One important limitation or trade-off.

# 🗁 Key Takeaways

* Data represents raw facts and values.
* A database is an organized collection of information.
* A DBMS is software responsible for managing databases.
* Applications use databases to store and retrieve persistent information.
* CRUD represents Create, Read, Update, and Delete.
* Database schemas describe the logical structure of stored information.
* Different database models serve different requirements.
* Most backend applications communicate with databases through a client-server architecture.
* Database systems provide mechanisms for security, consistency, concurrency, and recovery.

# 🗁 Further Reading

* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [MySQL Documentation](https://dev.mysql.com/doc/)
* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [Redis Documentation](https://redis.io/docs/)
* [SQLite Documentation](https://www.sqlite.org/docs.html)
* [Database System Concepts](https://www.db-book.com/)
