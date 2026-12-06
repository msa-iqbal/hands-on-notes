# Database Development Terms

A practical glossary of database concepts, relational and non-relational database systems, SQL, data modeling, transactions, indexing, query optimization, replication, backup, recovery, and database administration.

This reference is intended for developers, database engineers, software architects, and system administrators working with database technologies and data-driven applications.

# 🗁 Database Fundamentals

### 🖆 Database

An organized collection of data stored and managed electronically so that information can be accessed, modified, and maintained efficiently.

### 🖆 Database Management System (DBMS)

Software responsible for defining, creating, storing, querying, updating, and managing databases.

Examples include PostgreSQL, MySQL, Microsoft SQL Server, Oracle Database, and MongoDB.

### 🖆 Relational Database

A database that organizes structured data into tables containing rows and columns, with relationships established through keys and constraints.

### 🖆 Relational Database Management System (RDBMS)

A DBMS that implements the relational data model and commonly provides SQL for defining and manipulating data.

### 🖆 Non-Relational Database

A database that does not primarily use the traditional relational table model.

Examples include document, key-value, wide-column, and graph databases.

### 🖆 NoSQL

A broad category of database technologies designed around data models other than the traditional relational model.

### 🖆 Database Server

A software process or system that manages database operations and accepts connections from client applications.

### 🖆 Database Client

An application, library, or tool that connects to a database server to execute queries and manage data.

### 🖆 Database Instance

A running database environment consisting of the database engine and its associated processes, memory, and configuration.

The precise meaning varies by database technology.

### 🖆 Database Catalog

System-maintained metadata describing database objects, including tables, columns, indexes, constraints, and permissions.

### 🖆 Database Schema

A logical structure that defines database objects and their relationships.

In some database systems, a schema is also a namespace containing database objects.

### 🖆 Database Object

An object managed by a database system, such as a table, view, index, sequence, function, procedure, or trigger.

### 🖆 Table

A relational database structure that stores records in rows and organizes their attributes into columns.

### 🖆 Row

A single record in a relational database table.

### 🖆 Column

A named attribute that defines a particular type of information stored in a table.

### 🖆 Record

A collection of related field values representing one logical entry in a dataset.

### 🖆 Field

An individual data value or attribute within a record.

### 🖆 Cell

The intersection of a row and a column in a table.

### 🖆 Data Type

A definition that specifies the kind of values a column or variable can store.

Examples include integer, decimal, text, date, timestamp, boolean, and binary data.

### 🖆 Constraint

A rule enforced by a database to maintain data validity and integrity.

### 🖆 Primary Key

A column or combination of columns that uniquely identifies each row in a table.

A primary key must be unique and cannot contain NULL values.

### 🖆 Foreign Key

A column or combination of columns that references a candidate key, commonly a primary key, in another or the same table.

### 🖆 Candidate Key

A minimal set of columns that can uniquely identify a row.

### 🖆 Alternate Key

A candidate key that is not selected as the primary key.

### 🖆 Composite Key

A key consisting of two or more columns.

### 🖆 Natural Key

A key based on meaningful business data, such as an externally defined identifier.

### 🖆 Surrogate Key

An artificial identifier created specifically to identify database records.

Examples include generated integers and UUIDs.

### 🖆 Unique Constraint

A database constraint that prevents duplicate values across a column or combination of columns.

### 🖆 NOT NULL Constraint

A constraint that prevents a column from storing NULL values.

### 🖆 CHECK Constraint

A constraint that requires values to satisfy a specified Boolean condition.

### 🖆 DEFAULT Constraint

A definition that supplies a value when an insert operation does not explicitly provide one for a column.

### 🖆 Referential Integrity

A database property that ensures relationships between records remain valid, commonly through foreign key constraints.

### 🖆 NULL

A special marker representing missing, unknown, or inapplicable information.

NULL is not equivalent to zero, an empty string, or false.

### 🖆 Cardinality

A term with multiple database meanings. In relational modeling, it describes the number of possible relationships between entities. In query planning, it can describe the number of rows in a result or the number of distinct values in a column.

### 🖆 Degree

The number of attributes or columns in a relation.

### 🖆 Database Metadata

Information describing database structures, objects, configuration, and other database characteristics.

### 🖆 Data Dictionary

A collection of metadata describing database objects, columns, data types, constraints, and other definitions.

# 🗁 SQL Fundamentals

### 🖆 SQL

Structured Query Language is the standard language commonly used to define, query, and manipulate relational database data.

### 🖆 SQL Statement

An instruction sent to a database engine for execution.

Examples include `SELECT`, `INSERT`, `UPDATE`, and `DELETE`.

### 🖆 SQL Query

A statement used to retrieve or process information from a database.

### 🖆 DDL

Data Definition Language contains statements used to define or modify database structures.

Common statements:

* `CREATE`
* `ALTER`
* `DROP`
* `TRUNCATE`

### 🖆 DML

Data Manipulation Language contains statements used to insert, update, and delete data.

Common statements:

* `INSERT`
* `UPDATE`
* `DELETE`
* `MERGE`

### 🖆 DQL

Data Query Language is a commonly used classification for statements that retrieve data, particularly `SELECT`.

### 🖆 DCL

Data Control Language contains statements used to manage database privileges.

Common statements include `GRANT` and `REVOKE`.

### 🖆 TCL

Transaction Control Language contains statements used to manage transactions.

Common statements include `COMMIT`, `ROLLBACK`, and `SAVEPOINT`.

### 🖆 SELECT

An SQL statement used to retrieve data from one or more tables or other queryable sources.

### 🖆 INSERT

An SQL statement used to add new rows to a table.

### 🖆 UPDATE

An SQL statement used to modify existing rows.

### 🖆 DELETE

An SQL statement used to remove selected rows from a table.

### 🖆 MERGE

An SQL statement, supported by several database systems, that combines conditional insert, update, or delete operations based on matching criteria.

### 🖆 CREATE

An SQL statement used to create database objects.

### 🖆 ALTER

An SQL statement used to modify existing database objects.

### 🖆 DROP

An SQL statement used to remove database objects.

### 🖆 TRUNCATE

An SQL statement used to remove all rows from a table efficiently.

Its transaction behavior, identity handling, and permission requirements vary by database system.

### 🖆 WHERE

An SQL clause used to filter rows according to a condition.

### 🖆 ORDER BY

An SQL clause used to sort query results.

### 🖆 GROUP BY

An SQL clause used to group rows that share common values, commonly for aggregation.

### 🖆 HAVING

An SQL clause used to filter grouped results after aggregation.

### 🖆 DISTINCT

An SQL keyword used to eliminate duplicate rows from query results.

### 🖆 LIMIT

A clause supported by several database systems for restricting the number of returned rows.

Other systems may use `TOP`, `FETCH FIRST`, or equivalent syntax.

### 🖆 OFFSET

A query clause or expression used to skip a specified number of rows before returning results.

### 🖆 JOIN

An SQL operation that combines rows from multiple tables based on a related condition.

### 🖆 INNER JOIN

Returns rows that satisfy the join condition in both participating sources.

### 🖆 LEFT JOIN

Returns all rows from the left source and matching rows from the right source. Unmatched right-side columns contain NULL.

### 🖆 RIGHT JOIN

Returns all rows from the right source and matching rows from the left source.

### 🖆 FULL OUTER JOIN

Returns matching rows and unmatched rows from both sources, filling missing-side columns with NULL.

### 🖆 CROSS JOIN

Returns the Cartesian product of two sources.

### 🖆 SELF JOIN

A join in which a table is joined with itself.

### 🖆 NATURAL JOIN

A join that automatically matches columns with the same names according to database-specific rules.

Explicit join conditions are generally easier to maintain and less vulnerable to unexpected schema changes.

### 🖆 UNION

Combines the results of multiple compatible queries and removes duplicate rows.

### 🖆 UNION ALL

Combines query results without removing duplicate rows.

### 🖆 INTERSECT

Returns rows common to the results of two compatible queries.

### 🖆 EXCEPT

Returns rows from the first query that are absent from the second query.

Some database systems use `MINUS` for similar functionality.

### 🖆 Subquery

A query nested inside another SQL statement.

### 🖆 Correlated Subquery

A subquery that references columns from an outer query and may be evaluated in relation to each outer row.

### 🖆 Common Table Expression (CTE)

A named temporary result set defined within a SQL statement using the `WITH` clause.

### 🖆 Recursive CTE

A CTE that references itself to process hierarchical or recursive data.

### 🖆 Aggregate Function

A function that calculates a result from multiple input rows.

Common examples include:

* `COUNT()`
* `SUM()`
* `AVG()`
* `MIN()`
* `MAX()`

### 🖆 Scalar Function

A function that returns a single value for each invocation.

Examples include string, date, mathematical, and conversion functions.

### 🖆 Window Function

A function that calculates values across a related set of rows while preserving individual result rows.

Examples include `ROW_NUMBER()`, `RANK()`, `LAG()`, and `LEAD()`.

### 🖆 CASE Expression

An SQL expression that evaluates conditions and returns a value based on the first matching condition.

### 🖆 Parameterized Query

A query that uses bound parameters instead of directly embedding untrusted values into SQL text.

Parameterized queries help prevent SQL injection.

### 🖆 Prepared Statement

A database statement prepared for execution with parameters supplied separately.

### 🖆 Dynamic SQL

SQL statements constructed and executed dynamically at runtime.

Dynamic SQL must handle identifiers, values, and permissions carefully to prevent injection vulnerabilities.

### 🖆 Stored Procedure

A named database routine that can contain SQL statements and procedural logic.

### 🖆 Stored Function

A database routine that returns a value and can be used according to the database engine's function rules.

### 🖆 Trigger

A database object that automatically executes specified logic when configured database events occur.

### 🖆 Cursor

A database mechanism for processing query results row by row.

### 🖆 Sequence

A database object that generates a sequence of numeric values, commonly used for identifiers.

### 🖆 Identity Column

A database column whose values are automatically generated according to database-specific identity rules.

# 🗁 Database Relationships and Data Modeling

### 🖆 Data Modeling

The process of defining how data is structured, related, stored, and accessed within a database.

### 🖆 Data Model

A representation of the structure, relationships, constraints, and meaning of stored data.

### 🖆 Conceptual Data Model

A high-level representation of business entities and their relationships without implementation-specific details.

### 🖆 Logical Data Model

A detailed representation of entities, attributes, keys, and relationships independent of a specific database engine.

### 🖆 Physical Data Model

A database implementation model describing tables, columns, indexes, data types, constraints, and storage-related decisions.

### 🖆 Entity

A distinct object or concept represented in a data model.

Examples include users, products, orders, and departments.

### 🖆 Attribute

A property that describes an entity.

For example, a user entity may have attributes such as email, name, and date of birth.

### 🖆 Relationship

An association between two or more entities.

### 🖆 One-to-One Relationship

A relationship in which one record in an entity is associated with at most one record in another entity, and vice versa.

### 🖆 One-to-Many Relationship

A relationship in which one record can be associated with multiple records in another entity.

### 🖆 Many-to-Many Relationship

A relationship in which multiple records in one entity can be associated with multiple records in another entity.

### 🖆 Junction Table

A table used to implement a many-to-many relationship through foreign keys.

It is also called a bridge table or associative table.

### 🖆 Associative Entity

An entity representing a relationship between other entities, commonly used when the relationship has its own attributes.

### 🖆 Entity-Relationship Diagram (ERD)

A visual representation of entities, attributes, and relationships in a data model.

### 🖆 Crow's Foot Notation

A notation used in ER diagrams to represent relationship cardinality and optionality.

### 🖆 Normalization

The process of organizing relational data to reduce redundancy and improve data integrity.

### 🖆 First Normal Form (1NF)

A relational normalization level requiring each row-column intersection to contain a single value from the relevant domain and each column to represent values of a consistent type.

### 🖆 Second Normal Form (2NF)

A normalization level requiring 1NF and ensuring that every non-key attribute depends on the whole candidate key rather than only part of a composite candidate key.

### 🖆 Third Normal Form (3NF)

A normalization level requiring 2NF and eliminating specified transitive dependencies of non-key attributes on candidate keys.

### 🖆 Boyce-Codd Normal Form (BCNF)

A stronger normalization form in which every non-trivial functional dependency has a determinant that is a superkey.

### 🖆 Fourth Normal Form (4NF)

A normalization level that addresses non-trivial multivalued dependencies.

### 🖆 Fifth Normal Form (5NF)

A normalization level that addresses join dependencies that cannot be explained by candidate keys alone.

### 🖆 Functional Dependency

A relationship in which one set of attributes determines another set of attributes.

### 🖆 Partial Dependency

A functional dependency in which a non-key attribute depends on only part of a composite candidate key.

### 🖆 Transitive Dependency

A dependency in which a non-key attribute depends indirectly on a candidate key through another attribute or set of attributes.

### 🖆 Denormalization

The intentional introduction of redundancy or precomputed data to improve particular read-performance characteristics.

### 🖆 Data Redundancy

The unnecessary or repeated storage of the same information in multiple places.

### 🖆 Data Anomaly

An undesirable data condition caused by poor database design or inconsistent updates.

Common anomalies include insertion, update, and deletion anomalies.

### 🖆 Hierarchical Data

Data organized into parent-child relationships, commonly represented as trees.

### 🖆 Adjacency List Model

A hierarchical data representation in which each record stores a reference to its parent record.

### 🖆 Nested Set Model

A hierarchical data representation that uses interval boundaries to represent tree relationships.

### 🖆 Materialized Path

A hierarchical data representation that stores a path describing a record's position within a tree.

### 🖆 Closure Table

A hierarchical data model that stores ancestor-descendant relationships in a separate table.

### 🖆 Polymorphic Association

A relationship model in which one record can reference different entity types through a shared association structure.

### 🖆 Inheritance Mapping

A database design approach for representing object-oriented inheritance structures in relational tables.

# 🗁 Database Transactions and Concurrency

### 🖆 Transaction

A logical unit of database work containing one or more operations that should be completed according to defined transactional guarantees.

### 🖆 ACID

A set of properties describing reliable transaction behavior:

* Atomicity
* Consistency
* Isolation
* Durability

### 🖆 Atomicity

The property ensuring that a transaction's operations succeed as a unit or are rolled back.

### 🖆 Consistency

The property ensuring that committed transactions preserve database constraints and integrity rules.

### 🖆 Isolation

The property controlling how concurrent transactions interact and observe each other's changes.

### 🖆 Durability

The property ensuring that committed changes survive failures according to the database's durability guarantees.

### 🖆 COMMIT

A transaction operation that makes the transaction's changes permanent according to the database's commit semantics.

### 🖆 ROLLBACK

A transaction operation that cancels uncommitted changes.

### 🖆 SAVEPOINT

A marker within a transaction that allows partial rollback to a specified point.

### 🖆 Isolation Level

A setting that defines the visibility of concurrent transaction changes.

Common SQL isolation levels include:

* Read Uncommitted
* Read Committed
* Repeatable Read
* Serializable

Actual behavior differs among database engines.

### 🖆 Dirty Read

Reading data written by another transaction before that transaction commits.

### 🖆 Non-Repeatable Read

A situation in which reading the same row twice within one transaction produces different committed values.

### 🖆 Phantom Read

A situation in which repeating a query returns a different set of rows because another transaction inserted, deleted, or modified rows matching the query condition.

### 🖆 Lost Update

A concurrency problem in which one transaction overwrites another transaction's update without correctly accounting for it.

### 🖆 Write Skew

A concurrency anomaly in which concurrent transactions make individually valid changes that together violate a higher-level consistency rule.

### 🖆 Lock

A database mechanism that coordinates access to resources during concurrent operations.

### 🖆 Shared Lock

A lock that generally allows multiple transactions to read a resource while restricting conflicting modifications.

### 🖆 Exclusive Lock

A lock that generally prevents other transactions from performing conflicting operations on a resource.

### 🖆 Row-Level Lock

A lock applied to individual rows.

### 🖆 Table-Level Lock

A lock applied to an entire table.

### 🖆 Predicate Lock

A lock mechanism that protects a logical condition or range of rows rather than only specific existing rows.

### 🖆 Lock Contention

Competition between transactions attempting to acquire incompatible locks.

### 🖆 Deadlock

A condition in which transactions wait for resources held by one another, preventing progress.

Database engines commonly detect deadlocks and abort one transaction to resolve them.

### 🖆 Optimistic Concurrency Control

A concurrency strategy that allows operations to proceed and detects conflicting changes during validation or commit.

### 🖆 Pessimistic Concurrency Control

A concurrency strategy that acquires locks before performing operations to prevent conflicting changes.

### 🖆 Version Column

A column used to track record revisions and support optimistic concurrency checks.

### 🖆 MVCC

Multi-Version Concurrency Control is a concurrency technique that maintains multiple versions of records so transactions can read consistent snapshots while other transactions perform updates.

### 🖆 Snapshot Isolation

An isolation model in which a transaction reads from a consistent snapshot of committed data.

Snapshot isolation is not equivalent to full serializability.

### 🖆 Serializable Isolation

An isolation level that provides behavior equivalent to some serial execution order of concurrent transactions.

### 🖆 Transaction Log

A record of database changes used for durability, recovery, replication, or auditing.

### 🖆 Write-Ahead Logging (WAL)

A logging technique in which changes are recorded in a log before corresponding data pages are written to their final storage locations.

### 🖆 Two-Phase Commit (2PC)

A distributed transaction protocol with prepare and commit phases used to coordinate atomic decisions across participating systems.

### 🖆 Distributed Transaction

A transaction that involves multiple independent transactional resources or systems.

### 🖆 Saga Pattern

A distributed workflow pattern that coordinates a sequence of local transactions with compensating actions for failure handling.

### 🖆 Idempotent Transaction

A transaction or operation designed so that repeating it does not create unintended duplicate effects.

# 🗁 Database Indexing

### 🖆 Index

A database structure that improves data retrieval by maintaining searchable references to table records or data locations.

### 🖆 Primary Index

An index associated with the primary key or primary data organization, depending on the database's terminology.

### 🖆 Secondary Index

An additional index created on columns other than the primary data access key.

### 🖆 Unique Index

An index that enforces uniqueness for its indexed key values.

### 🖆 Composite Index

An index containing multiple columns or expressions.

### 🖆 Clustered Index

An index structure that determines or is closely associated with the physical or logical ordering of table data, depending on the database engine.

### 🖆 Nonclustered Index

An index stored separately from the table's main data organization and containing references to the corresponding rows.

### 🖆 B-Tree Index

A balanced tree-based index structure designed to support efficient searches and ordered access.

### 🖆 B+ Tree Index

A balanced tree structure in which data entries or record references are stored at leaf nodes, commonly used by database systems.

### 🖆 Hash Index

An index structure that uses a hash function to locate entries, commonly optimized for equality comparisons.

### 🖆 Bitmap Index

An index that represents column values using bitmaps, potentially useful for certain analytical workloads with low-cardinality columns.

### 🖆 Full-Text Index

An index designed to support text searching, tokenization, and linguistic matching.

### 🖆 Spatial Index

An index designed to accelerate queries involving geographic or geometric data.

### 🖆 Partial Index

An index that includes only rows satisfying a specified condition.

### 🖆 Expression Index

An index built on an expression or computed value rather than only a stored column.

### 🖆 Covering Index

An index that contains all the columns needed to satisfy a particular query, potentially avoiding additional table lookups.

### 🖆 Index Selectivity

A measure of how effectively an index distinguishes rows based on the indexed values.

### 🖆 Cardinality of an Index Column

The number of distinct values in an indexed column or set of columns.

### 🖆 Index Scan

A query execution operation that uses an index to locate matching records.

### 🖆 Index Seek

A term used by some database systems for directly navigating an index to locate matching key values.

### 🖆 Full Table Scan

An operation that reads all or most rows of a table to evaluate a query.

### 🖆 Index-Only Scan

A query execution strategy that retrieves required values from an index without accessing the table's main data pages when visibility and other engine-specific conditions permit.

### 🖆 Index Fragmentation

A condition in which index pages or entries become less efficiently organized due to data modifications.

### 🖆 Index Rebuild

The process of recreating an index structure.

### 🖆 Index Reorganization

A maintenance operation that rearranges existing index pages or entries, depending on the database engine.

### 🖆 Index Maintenance

The process of monitoring, updating, rebuilding, or removing indexes to maintain performance and manage storage.

### 🖆 Over-Indexing

Creating excessive indexes that increase storage use and slow down write operations and maintenance.

# 🗁 Query Processing and Optimization

### 🖆 Query Optimizer

A database engine component that evaluates alternative execution strategies and selects a query execution plan.

### 🖆 Query Execution Plan

A representation of the operations a database engine intends to perform to execute a query.

### 🖆 Execution Plan

Another term for a query execution plan.

### 🖆 Cost-Based Optimizer

An optimizer that estimates the resource cost of alternative execution plans and chooses a preferred plan.

### 🖆 Rule-Based Optimizer

An optimizer that uses predefined rules or heuristics to select query execution strategies.

### 🖆 Cardinality Estimation

The process of estimating the number of rows produced by a query operation.

### 🖆 Database Statistics

Metadata describing data distribution and table characteristics, used by query optimizers to estimate execution costs.

### 🖆 Table Statistics

Information such as row counts, data distribution, and page counts maintained for query planning.

### 🖆 Histogram

A statistical representation of value distribution used by query optimizers to estimate predicate selectivity.

### 🖆 Sequential Scan

An operation that reads table data sequentially rather than relying on an index for row lookup.

### 🖆 Nested Loop Join

A join algorithm that compares rows from one input with rows from another input, often using repeated lookups.

### 🖆 Hash Join

A join algorithm that builds a hash structure from one input and probes it using rows from another input.

### 🖆 Merge Join

A join algorithm that combines sorted inputs by comparing their ordered join keys.

### 🖆 Sort Operation

An execution step that orders data according to specified expressions.

### 🖆 Materialization

The process of storing an intermediate query result temporarily rather than recomputing it whenever needed.

### 🖆 Predicate Pushdown

An optimization that applies filtering conditions as close as possible to the data source to reduce the amount of data processed.

### 🖆 Projection Pushdown

An optimization that retrieves only the required columns as early as possible in query processing.

### 🖆 Query Plan Cache

A database mechanism that stores reusable execution plans for queries.

### 🖆 Plan Regression

A condition in which a query receives a less efficient execution plan after a change in data, statistics, configuration, or database behavior.

### 🖆 Slow Query

A query that takes longer than an expected or configured threshold to execute.

### 🖆 Query Profiling

The process of measuring query execution behavior to identify performance bottlenecks.

### 🖆 Query Tuning

The process of improving SQL statements, indexes, data structures, or database configuration to achieve better performance.

### 🖆 N+1 Query Problem

A performance issue in which an application executes one query to retrieve a collection and then issues an additional query for each returned record.

### 🖆 Connection Pooling

The practice of maintaining and reusing database connections to reduce connection-establishment overhead.

### 🖆 Prepared Statement Cache

A mechanism that reuses prepared statements to reduce parsing and planning overhead.

### 🖆 Query Parameterization

The use of separate parameter values in SQL statements instead of directly embedding user-supplied data.

### 🖆 Database Benchmark

A controlled performance test used to measure database behavior under a defined workload.

### 🖆 Throughput

The number of transactions, queries, or operations completed within a given period.

### 🖆 Query Latency

The time required for a query to complete.

### 🖆 P95 Latency

The latency value below which 95 percent of measured requests or queries complete.

### 🖆 P99 Latency

The latency value below which 99 percent of measured requests or queries complete.

# 🗁 Database Storage and Physical Architecture

### 🖆 Data File

A file or storage structure containing database data.

### 🖆 Database Storage Engine

The component responsible for storing, retrieving, and managing database records and indexes.

### 🖆 Tablespace

A logical storage container that maps database objects to underlying storage locations.

### 🖆 Page

A fixed-size or engine-defined unit of data storage and I/O used by a database engine.

### 🖆 Block

A storage unit used by a database or filesystem. Its exact meaning and size depend on the system.

### 🖆 Extent

A group of storage pages or blocks allocated together, depending on the database engine.

### 🖆 Buffer Pool

A memory area used by a database engine to cache data pages and reduce disk I/O.

### 🖆 Buffer Cache

A cache containing database pages or blocks held in memory.

### 🖆 Dirty Page

A cached data page that has been modified in memory but has not yet been written to its durable storage location.

### 🖆 Checkpoint

A database operation that advances the recovery position by ensuring required changes are safely represented in persistent storage according to the engine's design.

### 🖆 Write-Ahead Log (WAL)

A log containing database changes written before the corresponding data pages are flushed to their final locations.

### 🖆 Redo Log

A log containing information used to reapply changes during database recovery.

### 🖆 Undo Log

A log containing information used to reverse or reconstruct previous data states, depending on the database engine.

### 🖆 Transaction Log File

A file or log structure recording transaction-related changes for recovery and durability.

### 🖆 Data Page

A storage page containing database records or index entries.

### 🖆 Row Store

A storage model that organizes data primarily by rows.

### 🖆 Column Store

A storage model that organizes data primarily by columns, often useful for analytical workloads.

### 🖆 Heap Table

A table whose rows are stored without a defined physical ordering by a particular key.

### 🖆 Clustered Storage

A storage organization in which data records are physically or logically arranged according to an index or key, depending on the database system.

### 🖆 Compression

The process of reducing the storage required for database data.

### 🖆 Data Compression

The application of compression algorithms or encoding techniques to database records, pages, or files.

### 🖆 Database Encryption

The use of cryptographic techniques to protect database data, including encryption at rest and encryption in transit.

### 🖆 Transparent Data Encryption (TDE)

A database feature that encrypts data files and associated storage automatically without requiring applications to encrypt individual values.

### 🖆 Storage IOPS

Input/output operations per second, a measure of storage device operation throughput.

### 🖆 Storage Latency

The time required for a storage operation to complete.

### 🖆 Disk I/O

Read and write operations performed against storage devices.

### 🖆 Storage Capacity

The amount of data that a storage system can hold.

# 🗁 Database Replication and High Availability

### 🖆 Database Replication

The process of maintaining copies of database data across multiple database instances.

### 🖆 Primary Database

The authoritative database instance that accepts writes in a primary-replica architecture.

### 🖆 Replica

A database instance that maintains a copy of data from another database instance.

### 🖆 Read Replica

A replicated database instance used primarily to serve read operations.

### 🖆 Primary-Replica Architecture

A replication model in which one database instance accepts authoritative writes and one or more replicas receive the changes.

### 🖆 Primary-Primary Replication

A replication model in which multiple database instances can accept writes, requiring mechanisms to manage conflicts and consistency.

### 🖆 Synchronous Replication

A replication mode in which a primary waits for a defined acknowledgment from a replica before considering a transaction committed according to the configured durability policy.

### 🖆 Asynchronous Replication

A replication mode in which the primary does not wait for replicas to confirm every transaction before completing the commit.

### 🖆 Semi-Synchronous Replication

A replication mode in which the primary waits for acknowledgment from at least one replica according to the implementation's configured rules.

### 🖆 Replication Lag

The delay between a change being committed on a primary database and becoming visible on a replica.

### 🖆 Replication Slot

A mechanism, supported by systems such as PostgreSQL, that tracks the replication progress of a consumer and can retain required log records.

### 🖆 Logical Replication

A replication approach that transfers logical data changes, such as row-level insert, update, and delete operations.

### 🖆 Physical Replication

A replication approach that transfers physical database changes or storage-level records.

### 🖆 Streaming Replication

A mechanism that continuously transmits database log records or changes to replicas.

### 🖆 Log Shipping

A replication or recovery technique that transfers transaction log files from one database system to another.

### 🖆 Failover

The process of switching database operations to another instance when the current primary becomes unavailable.

### 🖆 Automatic Failover

A failover process triggered by monitoring or coordination software without requiring manual initiation.

### 🖆 Manual Failover

A failover process initiated by an administrator or operator.

### 🖆 Split Brain

A condition in which multiple database nodes incorrectly operate as independent authoritative primaries.

### 🖆 Quorum

The minimum number of votes or participating nodes required to make a coordinated decision.

### 🖆 Fencing

A mechanism that prevents an old or failed leader from continuing to access or modify shared resources after leadership has changed.

### 🖆 High Availability (HA)

An architecture designed to minimize service interruptions through redundancy, monitoring, and failover.

### 🖆 Database Cluster

A group of database instances or nodes operating together to provide shared database services, replication, or distributed storage.

### 🖆 Shared-Nothing Architecture

An architecture in which nodes have independent memory and storage resources and communicate through a network.

### 🖆 Distributed Database

A database whose data or processing is distributed across multiple networked nodes.

### 🖆 Sharding

A technique that horizontally partitions data across multiple database nodes.

### 🖆 Shard

An individual partition or database node containing part of a distributed dataset.

### 🖆 Shard Key

A key used to determine where a record or request should be assigned in a sharded database.

### 🖆 Shard Rebalancing

The process of redistributing data across shards to maintain balanced storage and workload distribution.

### 🖆 Consistent Hashing

A hashing technique that distributes keys across nodes while minimizing reassignment when the node set changes.

### 🖆 CAP Theorem

A distributed systems principle stating that during a network partition, a distributed data system cannot simultaneously guarantee both consistency and availability in the strict CAP sense.

### 🖆 Eventual Consistency

A consistency model in which replicas may temporarily contain different values but are expected to converge when updates stop and replication completes.

### 🖆 Strong Consistency

A consistency guarantee under which reads observe the latest committed write according to the system's defined consistency model.

# 🗁 Database Backup and Recovery

### 🖆 Database Backup

A copy of database data and, where required, related configuration or transaction information used for restoration.

### 🖆 Full Backup

A backup containing a complete copy of the selected database or data scope.

### 🖆 Incremental Backup

A backup containing changes made since a previous backup of a defined type.

### 🖆 Differential Backup

A backup containing changes made since the most recent full backup.

### 🖆 Logical Backup

A backup containing database objects and data represented through logical structures, commonly SQL statements or an export format.

### 🖆 Physical Backup

A backup containing database files or storage-level representations.

### 🖆 Hot Backup

A backup performed while the database remains available for normal operations.

### 🖆 Cold Backup

A backup performed while the database is stopped or otherwise placed into an appropriate offline state.

### 🖆 Snapshot

A point-in-time representation of data or storage, often created through filesystem, storage, or database-specific mechanisms.

### 🖆 Snapshot Backup

A backup method that uses a storage or database snapshot to capture a point-in-time state.

### 🖆 Backup Retention Policy

A policy defining how long backups are stored and when they are deleted.

### 🖆 Backup Rotation

A strategy for maintaining multiple backup generations while managing storage capacity.

### 🖆 Backup Verification

The process of checking that backup files are complete and usable.

### 🖆 Restore

The process of recovering database data from a backup.

### 🖆 Recovery

The process of bringing a database back to a consistent and usable state after a failure or interruption.

### 🖆 Point-in-Time Recovery (PITR)

A recovery method that restores a database to a selected time using a base backup and transaction logs or equivalent recovery data.

### 🖆 Recovery Point Objective (RPO)

The maximum acceptable amount of data loss measured in time after a disruptive incident.

### 🖆 Recovery Time Objective (RTO)

The target maximum duration for restoring a system or service after a disruption.

### 🖆 Disaster Recovery (DR)

A collection of plans and procedures for restoring critical systems and data after major failures.

### 🖆 Disaster Recovery Site

A secondary location or environment prepared to support recovery after a major incident.

### 🖆 Recovery Testing

Testing backup restoration and recovery procedures to verify that systems can be restored within required objectives.

### 🖆 Archive Log

A preserved copy of transaction log records used for recovery or replication.

### 🖆 WAL Archiving

The process of preserving PostgreSQL write-ahead log segments for recovery and replication purposes.

### 🖆 Backup Consistency

The property that a backup represents a database state that can be restored into a valid and usable condition.

### 🖆 Backup Encryption

The application of encryption to backup files or storage to protect sensitive information.

### 🖆 Offsite Backup

A backup stored in a separate physical or logical location to protect against local disasters.

### 🖆 Immutable Backup

A backup protected against modification or deletion for a defined period through storage or access-control mechanisms.

# 🗁 Database Migration and Administration

### 🖆 Database Administration (DBA)

The discipline of managing database systems, including installation, configuration, security, performance, backup, and recovery.

### 🖆 Database Administrator (DBA)

A professional responsible for maintaining database availability, security, integrity, and performance.

### 🖆 Database Provisioning

The process of creating and configuring database resources for an application or environment.

### 🖆 Database Installation

The process of installing database software and its required components.

### 🖆 Database Configuration

The process of adjusting database settings to control resource usage, security, connections, and behavior.

### 🖆 Database Migration

A controlled change to database structure or data, commonly managed through versioned migration scripts.

### 🖆 Schema Migration

A migration that changes database structures, such as creating tables or modifying columns.

### 🖆 Data Migration

The process of transferring data between schemas, database systems, or storage platforms.

### 🖆 Migration Script

A script that performs a specific database change.

### 🖆 Migration Version

An identifier representing the position of a migration in a migration history.

### 🖆 Migration History Table

A database table used by migration tools to track which migrations have been applied.

### 🖆 Up Migration

A migration that applies a defined database change.

### 🖆 Down Migration

A migration that attempts to reverse a previously applied database change.

### 🖆 Rollback Migration

The process of reversing a migration or returning to a previous database structure.

### 🖆 Expand-and-Contract Migration

A deployment-friendly migration strategy that introduces compatible schema changes first, migrates application behavior, and removes obsolete structures later.

### 🖆 Backward-Compatible Migration

A database change designed to work with both the current application version and the preceding application version.

### 🖆 Online Schema Change

A technique for changing database structures while minimizing disruption to normal database operations.

### 🖆 Database Maintenance

Routine operations intended to preserve database performance, integrity, availability, and storage efficiency.

### 🖆 Vacuum

A PostgreSQL maintenance operation that reclaims or makes reusable space occupied by obsolete row versions and performs related cleanup.

### 🖆 Analyze

A database operation that collects or updates statistics used by the query optimizer.

### 🖆 Auto-Vacuum

PostgreSQL's background maintenance mechanism for vacuuming and analyzing tables according to configured thresholds.

### 🖆 Database Monitoring

The process of collecting and analyzing database metrics, logs, and operational status.

### 🖆 Connection Limit

The maximum number of database connections permitted by a database system or configuration.

### 🖆 Idle Connection

A database connection that is open but not currently executing a query.

### 🖆 Idle Transaction

A connection that has an open transaction but is not currently executing a statement.

Long-running idle transactions can prevent cleanup and contribute to database maintenance problems.

### 🖆 Connection Leak

A condition in which an application fails to release database connections after use.

### 🖆 Database Health Check

An operation used to determine whether a database is reachable and functioning according to defined health criteria.

### 🖆 Database Audit

A review of database activity, configuration, access, and security controls.

### 🖆 Database User

An identity used to authenticate to a database system.

### 🖆 Database Role

A database security principal or permission grouping, depending on the database engine.

### 🖆 Privilege

A permission allowing a database user or role to perform an operation on a database object.

### 🖆 GRANT

An SQL statement used to assign privileges to database users or roles.

### 🖆 REVOKE

An SQL statement used to remove previously granted privileges.

### 🖆 Least Privilege

A security principle that grants each database identity only the permissions required for its responsibilities.

### 🖆 Database Hardening

The process of reducing database security risks through secure configuration, access control, patching, encryption, and monitoring.

# 🗁 Database Security

### 🖆 SQL Injection

A vulnerability in which untrusted input changes the structure or behavior of an SQL statement.

### 🖆 Parameterized SQL

An approach that separates SQL statement structure from user-supplied parameter values.

### 🖆 Authentication

The process of verifying the identity of a user or application connecting to a database.

### 🖆 Authorization

The process of determining which database operations an authenticated identity is permitted to perform.

### 🖆 Encryption at Rest

Encryption applied to stored database data, including files, disks, backups, and storage volumes.

### 🖆 Encryption in Transit

Encryption applied to data transmitted between clients, database servers, and replicas.

### 🖆 TLS

Transport Layer Security is a cryptographic protocol that protects data exchanged between communicating systems.

### 🖆 Transparent Data Encryption (TDE)

A database feature that encrypts stored database files without requiring applications to encrypt every individual field.

### 🖆 Column-Level Encryption

Encryption applied to selected database columns containing sensitive information.

### 🖆 Application-Level Encryption

Encryption performed by application code before data is stored in the database.

### 🖆 Hashing

A one-way transformation that produces a fixed-length representation of input data.

### 🖆 Password Hashing

The use of dedicated password-hashing algorithms to store passwords safely.

### 🖆 Salting

Adding a unique random value to password input before hashing.

### 🖆 Data Masking

Hiding or replacing sensitive values while preserving enough information for a particular use.

### 🖆 Dynamic Data Masking

A database or application feature that changes how sensitive values are presented to users based on permissions or policies.

### 🖆 Data Redaction

The removal or concealment of sensitive information from displayed or exported data.

### 🖆 Data Classification

The process of categorizing information according to sensitivity, business importance, or regulatory requirements.

### 🖆 Personally Identifiable Information (PII)

Information that identifies or can reasonably be used to identify an individual.

### 🖆 Data Retention

A policy defining how long information is stored before it is archived or deleted.

### 🖆 Data Anonymization

A process intended to prevent individuals from being identified from a dataset.

### 🖆 Data Pseudonymization

A process that replaces identifying information with pseudonyms while retaining the possibility of re-identification through separately protected information.

### 🖆 Audit Trail

A chronological record of database or application activities used for accountability and investigation.

### 🖆 Access Control

Mechanisms that determine who can connect to a database and which resources they can access.

### 🖆 Role-Based Access Control (RBAC)

An authorization model in which permissions are assigned to roles and users receive permissions through those roles.

### 🖆 Row-Level Security (RLS)

A database feature that restricts which rows a user or role can access or modify according to defined policies.

### 🖆 Database Firewall

A security mechanism that monitors or controls database traffic and queries according to defined policies.

### 🖆 Secret Management

The secure storage, distribution, rotation, and access control of database passwords, certificates, and other credentials.

# 🗁 Database Types and Technologies

### 🖆 Relational Database

A database that stores structured data in tables with relationships and constraints.

### 🖆 Document Database

A database that stores records as documents, commonly using JSON-like structures.

Examples include MongoDB and Couchbase.

### 🖆 Key-Value Database

A database that stores data as key-value pairs.

Examples include Redis and Amazon DynamoDB.

### 🖆 Wide-Column Database

A database that organizes data into rows and flexible column families or related structures.

Examples include Apache Cassandra and Apache HBase.

### 🖆 Graph Database

A database designed to represent and query relationships between entities using nodes and edges.

Examples include Neo4j and Amazon Neptune.

### 🖆 Time-Series Database

A database optimized for storing and querying timestamped measurements or events.

Examples include InfluxDB and TimescaleDB.

### 🖆 Search Engine Database

A data system optimized for indexing and searching large collections of documents.

Examples include Elasticsearch and OpenSearch.

### 🖆 In-Memory Database

A database that primarily stores active data in memory to provide low-latency operations.

Examples include Redis and SAP HANA.

### 🖆 Embedded Database

A database engine integrated into an application process rather than operated primarily as a separate network service.

Examples include SQLite and DuckDB.

### 🖆 Distributed SQL Database

A relational database system designed to distribute data and SQL processing across multiple nodes.

Examples include CockroachDB and Google Cloud Spanner.

### 🖆 NewSQL

A term commonly used for relational database systems that aim to combine SQL and transactional guarantees with distributed scalability.

### 🖆 OLTP

Online Transaction Processing describes workloads focused on frequent, short, transactional operations such as order creation and account updates.

### 🖆 OLAP

Online Analytical Processing describes workloads focused on complex queries, aggregations, and analysis of large datasets.

### 🖆 HTAP

Hybrid Transactional and Analytical Processing describes systems designed to support transactional and analytical workloads within a combined architecture.

### 🖆 Data Warehouse

A centralized analytical data platform designed to store and query data from multiple sources.

### 🖆 Data Lake

A storage platform designed to hold large volumes of raw or processed data in different formats.

### 🖆 Data Lakehouse

An architecture combining aspects of data lakes and data warehouses, often providing structured metadata and analytical capabilities over data lake storage.

### 🖆 Data Mart

A focused analytical data repository serving a specific department, business function, or subject area.

### 🖆 Operational Database

A database used to support the day-to-day operations of an application or organization.

### 🖆 Analytical Database

A database optimized for querying and analyzing large volumes of data.

### 🖆 Columnar Database

A database or storage engine that organizes data by columns to improve analytical scans and compression.

### 🖆 Vector Database

A database designed to store and search vector embeddings, commonly supporting similarity search and AI applications.

### 🖆 Spatial Database

A database that stores and queries geographic or geometric data.

### 🖆 Hierarchical Database

A database model that organizes records in parent-child tree structures.

### 🖆 Network Database Model

A database model that represents records through interconnected relationships, allowing more complex associations than a strict hierarchy.

# 🗁 PostgreSQL Terms

### 🖆 PostgreSQL

An open-source object-relational database management system known for SQL compliance, extensibility, reliability, and advanced database features.

### 🖆 Database Cluster in PostgreSQL

A collection of databases managed by a single PostgreSQL server instance and sharing the same data directory.

### 🖆 Data Directory

The filesystem directory containing PostgreSQL database files, configuration-related files, and other cluster data.

### 🖆 `pg_hba.conf`

The PostgreSQL host-based authentication configuration file that controls which clients can connect, which databases and users they can access, and which authentication methods apply.

### 🖆 `postgresql.conf`

The primary PostgreSQL configuration file containing settings for memory, connections, logging, replication, and other server behavior.

### 🖆 `pg_ident.conf`

A PostgreSQL configuration file used for mapping external authentication identities to PostgreSQL database users.

### 🖆 `psql`

The interactive command-line client for PostgreSQL.

### 🖆 `pg_dump`

A PostgreSQL utility used to create logical backups of individual databases.

### 🖆 `pg_dumpall`

A PostgreSQL utility used to export an entire database cluster, including global objects.

### 🖆 `pg_restore`

A PostgreSQL utility used to restore archives created by `pg_dump` in supported archive formats.

### 🖆 `pg_basebackup`

A PostgreSQL utility used to create a physical base backup of a running database cluster.

### 🖆 WAL

Write-Ahead Logging is PostgreSQL's mechanism for recording changes before corresponding data pages are written.

### 🖆 WAL Segment

A file containing a portion of PostgreSQL's write-ahead log stream.

### 🖆 WAL Archiving

The preservation of completed WAL segments for recovery or other purposes.

### 🖆 Logical Replication

PostgreSQL's mechanism for publishing and subscribing to logical data changes.

### 🖆 Publication

A PostgreSQL logical replication object defining which changes are made available for subscribers.

### 🖆 Subscription

A PostgreSQL logical replication object that receives changes from a publication.

### 🖆 Replication Slot

A PostgreSQL object that tracks replication consumer progress and can prevent required WAL records from being removed.

### 🖆 VACUUM

A PostgreSQL command that reclaims or makes reusable storage occupied by obsolete row versions and performs related maintenance.

### 🖆 VACUUM FULL

A PostgreSQL operation that rewrites a table to reclaim disk space more aggressively and generally requires an exclusive lock on that table.

### 🖆 ANALYZE

A PostgreSQL command that collects statistics used by the query planner.

### 🖆 Autovacuum

A PostgreSQL background process that automatically performs vacuum and analyze operations according to configured thresholds.

### 🖆 MVCC in PostgreSQL

PostgreSQL's Multi-Version Concurrency Control implementation, which maintains row versions to support concurrent transactions.

### 🖆 TOAST

The PostgreSQL mechanism used to store or compress large field values that do not fit efficiently within ordinary table rows.

### 🖆 JSONB

A PostgreSQL data type that stores JSON data in a decomposed binary representation optimized for processing and indexing.

### 🖆 GIN Index

A Generalized Inverted Index used by PostgreSQL for composite values such as arrays, JSONB, and full-text search documents.

### 🖆 GiST Index

A Generalized Search Tree index framework supporting extensible indexing strategies, including geometric and range-related data.

### 🖆 BRIN Index

A Block Range Index that summarizes values across ranges of table pages and can be efficient for large, naturally ordered datasets.

### 🖆 Partial Index in PostgreSQL

An index containing only rows that satisfy a specified `WHERE` condition.

### 🖆 Expression Index in PostgreSQL

An index built on the result of an expression or function.

### 🖆 Materialized View in PostgreSQL

A stored query result that can be refreshed to reflect changes in the underlying data.

### 🖆 Extension

A PostgreSQL package that adds functionality such as data types, operators, functions, or indexing methods.

Examples include PostGIS and `pg_stat_statements`.

### 🖆 `pg_stat_activity`

A PostgreSQL system view that provides information about active server processes and their current activity.

### 🖆 `pg_stat_statements`

A PostgreSQL extension that tracks planning and execution statistics for SQL statements.

### 🖆 `EXPLAIN`

A PostgreSQL command that displays the query execution plan.

### 🖆 `EXPLAIN ANALYZE`

A PostgreSQL command that executes a query and reports actual execution information alongside the plan.

### 🖆 `pg_isready`

A PostgreSQL utility used to check the connection status of a PostgreSQL server.

# 🗁 MySQL and MariaDB Terms

### 🖆 MySQL

An open-source relational database management system widely used for web applications and transactional workloads.

### 🖆 MariaDB

An open-source relational database management system originally developed as a community-driven fork of MySQL.

### 🖆 InnoDB

The default storage engine in modern MySQL installations, providing transactions, row-level locking, and foreign key support.

### 🖆 MyISAM

A legacy MySQL storage engine that does not provide transactional support or foreign key enforcement.

### 🖆 Binary Log

A MySQL log that records database changes and statements according to the configured binary logging format.

### 🖆 Relay Log

A log used by MySQL replicas to store events received from a source server before applying them.

### 🖆 Redo Log

An InnoDB log used to recover changes after failures.

### 🖆 Undo Log

An InnoDB structure used to support transaction rollback and consistent reads.

### 🖆 Buffer Pool

InnoDB's memory area used to cache table and index pages.

### 🖆 Doublewrite Buffer

An InnoDB mechanism that helps protect database pages against partial page writes.

### 🖆 MySQL Replication

A mechanism for copying database changes from a source server to one or more replicas.

### 🖆 GTID

Global Transaction Identifier is a unique identifier used by MySQL to identify transactions across replication systems.

### 🖆 Binlog Format

A setting controlling how MySQL records changes in the binary log.

Common formats include:

* STATEMENT
* ROW
* MIXED

### 🖆 InnoDB Cluster

A MySQL high-availability solution built around Group Replication and MySQL Router.

### 🖆 Group Replication

A MySQL replication mechanism that coordinates transactions across a group of database instances.

### 🖆 MySQL Router

A routing component that directs application connections to appropriate MySQL instances.

### 🖆 `mysqldump`

A MySQL command-line utility used to create logical database backups.

### 🖆 `mysqlbinlog`

A MySQL utility used to inspect or process binary log files.

### 🖆 Performance Schema

A MySQL feature that collects detailed runtime performance information.

### 🖆 Slow Query Log

A MySQL log that records queries exceeding a configured execution-time threshold or other specified criteria.

### 🖆 `EXPLAIN`

A MySQL statement used to inspect the execution plan of a query.

# 🗁 SQL Server and Oracle Terms

### 🖆 Microsoft SQL Server

A relational database management system developed by Microsoft.

### 🖆 SQL Server Database Engine

The core SQL Server component responsible for storing, processing, and securing database data.

### 🖆 MDF File

The primary SQL Server database data file.

### 🖆 NDF File

A secondary SQL Server database data file.

### 🖆 LDF File

A SQL Server transaction log file.

### 🖆 SQL Server Agent

A SQL Server service used to schedule and execute jobs, alerts, and automated administrative tasks.

### 🖆 SQL Server Management Studio (SSMS)

A graphical management and development environment for SQL Server.

### 🖆 SQL Server Always On Availability Groups

A SQL Server high-availability and disaster-recovery feature that provides availability for a group of user databases.

### 🖆 SQL Server Failover Cluster Instance

A SQL Server installation configured to operate as a clustered instance across supported Windows Server cluster nodes.

### 🖆 SQL Server Recovery Model

A database setting that controls transaction log management and available recovery options.

Common recovery models include Simple, Full, and Bulk-Logged.

### 🖆 SQL Server Execution Plan

A representation of how SQL Server intends to execute a query.

### 🖆 Oracle Database

A commercial relational database management system developed by Oracle.

### 🖆 Oracle Instance

The memory structures and background processes associated with an Oracle database instance.

### 🖆 Oracle System Global Area (SGA)

A shared memory area used by an Oracle instance for data caching, SQL processing, and related operations.

### 🖆 Oracle Program Global Area (PGA)

A memory area associated with an Oracle server process or session, used for process-specific data and execution operations.

### 🖆 Oracle Tablespace

A logical storage unit used to organize Oracle database objects and map them to physical data files.

### 🖆 Oracle Datafile

A physical operating-system file used to store Oracle database data.

### 🖆 Oracle Redo Log

A log containing information required to recover committed database changes.

### 🖆 Oracle Undo Tablespace

A tablespace used to store undo information for transaction rollback and consistent reads.

### 🖆 Oracle RMAN

Recovery Manager is an Oracle utility used for database backup, restoration, and recovery.

### 🖆 Oracle Data Guard

An Oracle technology used to maintain standby databases for high availability and disaster recovery.

### 🖆 Oracle RAC

Real Application Clusters is an Oracle architecture that allows multiple instances to access a shared database.

# 🗁 MongoDB and NoSQL Terms

### 🖆 MongoDB

A document-oriented database that stores records as BSON documents.

### 🖆 Document

A structured record containing field-value pairs in a document database.

### 🖆 BSON

Binary JSON is a binary-encoded serialization format used by MongoDB to represent documents and support additional data types.

### 🖆 Collection

A MongoDB grouping of documents, conceptually similar to a relational table.

### 🖆 Database in MongoDB

A logical container that holds collections and associated database metadata.

### 🖆 `_id`

The unique identifier field required for every MongoDB document.

MongoDB automatically generates an `ObjectId` when an `_id` value is not supplied.

### 🖆 ObjectId

A BSON identifier type commonly used for MongoDB document IDs.

### 🖆 Embedded Document

A document stored as a field within another document.

### 🖆 Embedded Relationship

A data modeling approach in which related information is stored inside the same document.

### 🖆 Referenced Relationship

A data modeling approach in which one document stores an identifier referring to another document.

### 🖆 Aggregation Pipeline

A MongoDB processing framework that transforms and analyzes documents through a sequence of stages.

### 🖆 Aggregation Stage

An individual operation within an aggregation pipeline, such as `$match`, `$group`, or `$project`.

### 🖆 `$lookup`

A MongoDB aggregation stage used to perform a left outer join with another collection.

### 🖆 MongoDB Index

A data structure that improves query performance by supporting efficient document lookup.

### 🖆 Compound Index

A MongoDB index that includes multiple fields.

### 🖆 Multikey Index

A MongoDB index created on a field containing array values.

### 🖆 Text Index

A MongoDB index designed to support text search.

### 🖆 TTL Index

A MongoDB index that allows documents to expire automatically after a configured time or date condition.

### 🖆 Replica Set

A group of MongoDB servers that maintain the same dataset through replication and provide automatic failover capabilities.

### 🖆 Primary Node

The replica set member that normally accepts writes.

### 🖆 Secondary Node

A replica set member that maintains replicated data from the primary or another eligible source.

### 🖆 Arbiter

A MongoDB replica set member that participates in elections but does not store a copy of the dataset.

### 🖆 Sharded Cluster

A MongoDB deployment that distributes data across multiple shards.

### 🖆 Shard Key

A field or combination of fields used to distribute documents across shards.

### 🖆 Config Server

A MongoDB component that stores metadata and configuration information for a sharded cluster.

### 🖆 Mongos

A MongoDB query router that directs client requests to the appropriate shards.

### 🖆 Change Streams

A MongoDB feature that allows applications to observe database changes in real time.

### 🖆 Write Concern

A MongoDB setting that specifies the level of acknowledgment required for write operations.

### 🖆 Read Concern

A MongoDB setting that specifies the consistency and isolation properties required for read operations.

### 🖆 Read Preference

A MongoDB setting that determines which replica set members can serve read operations.

### 🖆 Transaction in MongoDB

A transactional operation that provides ACID guarantees across supported document or multi-document operations.

# 🗁 Redis and In-Memory Database Terms

### 🖆 Redis

An in-memory data structure server commonly used for caching, messaging, session storage, and other low-latency workloads.

### 🖆 Key-Value Pair

A data representation in which a unique key identifies an associated value.

### 🖆 Redis Key

A string identifier used to access a value stored in Redis.

### 🖆 Redis Data Structure

A structured value supported by Redis, such as a string, list, set, sorted set, hash, stream, or bitmap.

### 🖆 Redis String

A Redis data type that stores binary-safe string values and can also represent numeric values.

### 🖆 Redis List

An ordered collection of values supporting operations at both ends.

### 🖆 Redis Set

An unordered collection of unique values.

### 🖆 Sorted Set

A Redis collection in which each unique member is associated with a score used for ordering.

### 🖆 Redis Hash

A mapping of fields to values stored under a single Redis key.

### 🖆 Redis Stream

An append-oriented data structure used for event records and message processing.

### 🖆 Redis Pub/Sub

A messaging mechanism that allows publishers to send messages to subscribers through channels.

### 🖆 Redis Persistence

The mechanisms used to preserve Redis data beyond the lifetime of its in-memory state.

### 🖆 RDB Snapshot

A Redis persistence mechanism that stores a point-in-time snapshot of the dataset.

### 🖆 AOF

Append Only File is a Redis persistence mechanism that records write operations for reconstruction during recovery.

### 🖆 Redis Replication

The process of maintaining copies of Redis data across primary and replica instances.

### 🖆 Redis Sentinel

A Redis component that monitors primary and replica instances and can coordinate automatic failover.

### 🖆 Redis Cluster

A distributed Redis deployment that partitions data across multiple nodes using hash slots.

### 🖆 Hash Slot

A logical partition used by Redis Cluster to distribute keys across cluster nodes.

### 🖆 Eviction Policy

A policy that determines which keys should be removed when Redis reaches its configured memory limit.

### 🖆 LRU

Least Recently Used is a replacement strategy that favors removing items that have not been accessed recently.

### 🖆 LFU

Least Frequently Used is a replacement strategy that favors removing items with lower access frequency.

### 🖆 Cache Stampede

A condition in which many requests simultaneously attempt to regenerate the same expired or missing cached value.

# 🗁 Data Warehousing and Analytics

### 🖆 Data Warehouse

A centralized data platform designed for reporting, historical analysis, and decision support.

### 🖆 Data Mart

A smaller analytical data repository focused on a specific business function or subject area.

### 🖆 Data Lake

A storage architecture designed to hold large volumes of raw or processed data in multiple formats.

### 🖆 Data Lakehouse

An architecture combining data lake flexibility with database and data warehouse management capabilities.

### 🖆 ETL

Extract, Transform, Load is a data integration process that extracts information from sources, transforms it, and loads it into a target system.

### 🖆 ELT

Extract, Load, Transform is a data integration approach that loads source data into a target platform before transforming it.

### 🖆 Data Pipeline

A sequence of operations that moves, transforms, validates, or processes data between systems.

### 🖆 Data Ingestion

The process of collecting and importing data from external sources into a target system.

### 🖆 Batch Ingestion

The process of loading data in scheduled groups or batches.

### 🖆 Streaming Ingestion

The continuous ingestion of events or records as they become available.

### 🖆 Data Transformation

The process of converting data into a different structure, format, or representation.

### 🖆 Data Cleaning

The process of identifying and correcting incomplete, invalid, inconsistent, or duplicate data.

### 🖆 Data Quality

The degree to which data is accurate, complete, consistent, valid, timely, and suitable for its intended use.

### 🖆 Data Lineage

The record of where data originated, how it was transformed, and where it moved.

### 🖆 Data Governance

The policies, responsibilities, standards, and processes used to manage data throughout its lifecycle.

### 🖆 Data Catalog

A searchable inventory of data assets and their associated metadata.

### 🖆 Fact Table

A central table in a dimensional data warehouse containing measurable business events or observations.

### 🖆 Dimension Table

A table containing descriptive attributes used to categorize and analyze facts.

### 🖆 Star Schema

A dimensional data model in which a central fact table connects directly to surrounding dimension tables.

### 🖆 Snowflake Schema

A dimensional model in which dimension tables are further normalized into related tables.

### 🖆 Slowly Changing Dimension (SCD)

A technique for managing changes to dimension attributes over time.

### 🖆 SCD Type 1

A method that overwrites old dimension values without preserving historical versions.

### 🖆 SCD Type 2

A method that creates new dimension records to preserve historical versions.

### 🖆 SCD Type 3

A method that stores limited historical information through additional columns.

### 🖆 OLAP Cube

A multidimensional analytical data structure used to support fast aggregation and analysis.

### 🖆 Materialized View

A stored representation of a query result that can be refreshed to reflect underlying data changes.

### 🖆 Data Aggregation

The process of combining multiple records into summary values.

### 🖆 Data Partitioning

The division of a large dataset into smaller logical or physical sections.

### 🖆 Time-Based Partitioning

A partitioning strategy that divides records according to date or timestamp ranges.

### 🖆 Analytical Query

A query designed to summarize, aggregate, or examine large datasets.

### 🖆 Data Federation

An approach that provides a unified view of data from multiple sources without necessarily moving all data into one physical repository.

# 🗁 Database Design Best Practices

### 🖆 Atomic Column Values

Store individual values in their appropriate columns rather than combining unrelated values into one field.

### 🖆 Appropriate Data Types

Choose data types that accurately represent the information and provide suitable storage and comparison behavior.

### 🖆 Explicit Constraints

Use primary keys, foreign keys, unique constraints, and checks to enforce important data rules at the database level.

### 🖆 Consistent Naming

Use predictable naming conventions for tables, columns, indexes, constraints, and database objects.

### 🖆 Avoid Unnecessary NULL Values

Design columns with appropriate nullability and distinguish missing information from meaningful default values.

### 🖆 Normalize Before Denormalizing

Start with a normalized design and introduce controlled redundancy only when measured workload requirements justify it.

### 🖆 Index Based on Workload

Create indexes according to actual query patterns, filtering conditions, joins, ordering, and measured performance.

### 🖆 Avoid Excessive Indexes

Every additional index introduces storage and maintenance overhead, especially for write-heavy workloads.

### 🖆 Use Transactions Appropriately

Group logically related operations into transactions and keep transaction duration as short as practical.

### 🖆 Parameterize Queries

Use parameterized queries for values supplied by users or external systems.

### 🖆 Limit Database Privileges

Assign application identities only the database permissions required for their responsibilities.

### 🖆 Monitor Slow Queries

Collect query statistics and investigate expensive execution plans.

### 🖆 Maintain Statistics

Keep optimizer statistics current so query planning can make informed decisions.

### 🖆 Test Backup Restoration

Regularly verify that backups can be restored and that recovery objectives can be achieved.

### 🖆 Plan for Schema Evolution

Design migrations to support application deployment, compatibility, and data transformation requirements.

### 🖆 Protect Sensitive Data

Apply appropriate encryption, access controls, masking, auditing, and retention policies.

# 🗁 Database Concepts at a Glance

| Term | Meaning |
|---|---|
| DBMS | Database Management System |
| RDBMS | Relational Database Management System |
| SQL | Structured Query Language |
| DDL | Data Definition Language |
| DML | Data Manipulation Language |
| DQL | Data Query Language |
| DCL | Data Control Language |
| TCL | Transaction Control Language |
| CRUD | Create, Read, Update, Delete |
| PK | Primary Key |
| FK | Foreign Key |
| ERD | Entity-Relationship Diagram |
| 1NF | First Normal Form |
| 2NF | Second Normal Form |
| 3NF | Third Normal Form |
| BCNF | Boyce-Codd Normal Form |
| ACID | Atomicity, Consistency, Isolation, Durability |
| MVCC | Multi-Version Concurrency Control |
| WAL | Write-Ahead Logging |
| CTE | Common Table Expression |
| ORM | Object-Relational Mapping |
| ODM | Object-Document Mapping |
| DBA | Database Administrator |
| PITR | Point-in-Time Recovery |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| HA | High Availability |
| OLTP | Online Transaction Processing |
| OLAP | Online Analytical Processing |
| HTAP | Hybrid Transactional and Analytical Processing |
| ETL | Extract, Transform, Load |
| ELT | Extract, Load, Transform |
| CDC | Change Data Capture |
| SCD | Slowly Changing Dimension |
| TDE | Transparent Data Encryption |
| RLS | Row-Level Security |
| IOPS | Input/Output Operations Per Second |
| LRU | Least Recently Used |
| LFU | Least Frequently Used |
| BSON | Binary JSON |
| AOF | Append Only File |
| RDB | Redis Database Snapshot Format |
| GTID | Global Transaction Identifier |
| SGA | System Global Area |
| PGA | Program Global Area |
| RMAN | Recovery Manager |
| RAC | Real Application Clusters |

# 🗁 Recommended Learning Order

For developers learning database engineering, the following progression provides a practical foundation:

* Database fundamentals and relational concepts
* SQL syntax and query operations
* Data modeling and entity relationships
* Database normalization and constraints
* Transactions, ACID, and concurrency control
* Indexing and query optimization
* Database storage and physical architecture
* Backup, restoration, and recovery
* Replication, high availability, and sharding
* Database security and administration
* PostgreSQL, MySQL, SQL Server, and MongoDB
* Data warehousing, ETL, and analytical systems

# 🗁 Additional References

* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [MySQL Documentation](https://dev.mysql.com/doc/)
* [MariaDB Documentation](https://mariadb.com/docs/)
* [Microsoft SQL Server Documentation](https://learn.microsoft.com/en-us/sql/)
* [Oracle Database Documentation](https://docs.oracle.com/en/database/)
* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [Redis Documentation](https://redis.io/docs/)
* [SQLite Documentation](https://www.sqlite.org/docs.html)
* [DuckDB Documentation](https://duckdb.org/docs/)
* [Apache Cassandra Documentation](https://cassandra.apache.org/doc/latest/)
* [Neo4j Documentation](https://neo4j.com/docs/)
* [Elasticsearch Documentation](https://www.elastic.co/guide/)
* [Timescale Documentation](https://docs.timescale.com/)
* [OWASP Database Security](https://owasp.org/)
* [SQL Standard Information](https://www.iso.org/standard/76583.html)
* [Database Normalization Overview](https://learn.microsoft.com/en-us/office/troubleshoot/access/database-normalization-description)
