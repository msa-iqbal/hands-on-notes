# Google Cloud Spanner

Google Cloud Spanner is a fully managed, distributed relational database service designed for applications that require strong consistency, high availability, horizontal scalability, and relational database capabilities.

Unlike traditional relational databases that commonly rely on vertical scaling or database sharding, Spanner distributes data across multiple machines and locations while maintaining transactional consistency.

It combines relational database functionality with distributed database architecture.

Spanner is suitable for financial systems, global commerce platforms, inventory management, payment processing, enterprise applications, and mission-critical systems that require transactional correctness at scale.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand Google Cloud Spanner architecture.
* Explain distributed relational database concepts.
* Understand instances, databases, tables, and schemas.
* Understand Spanner's consistency and transaction model.
* Create and configure Spanner instances.
* Create databases and relational tables.
* Execute SQL queries.
* Understand primary keys and indexes.
* Implement transactions.
* Understand regional and multi-region configurations.
* Connect Spanner with Node.js.
* Configure IAM permissions.
* Monitor and optimize Spanner performance.
* Compare Spanner with Cloud SQL, Firestore, and Bigtable.

# 🗁 What Is Google Cloud Spanner?

Google Cloud Spanner is a globally distributed relational database service.

It supports relational schemas, SQL queries, secondary indexes, and ACID transactions while distributing data across multiple machines.

Its architecture is designed to support high availability and horizontal scalability without requiring applications to manage database sharding manually.

Key characteristics include:

* Relational data model.
* Distributed database architecture.
* SQL query support.
* ACID transactions.
* Strong consistency.
* Horizontal scalability.
* Synchronous replication within supported configurations.
* Regional and multi-region deployments.
* Automatic data distribution.
* Managed database infrastructure.

Spanner is particularly useful when an application needs relational database guarantees and must operate at a scale beyond the practical limits of a conventional single-node database.

# 🗁 Spanner Architecture

A Spanner deployment consists of an instance containing one or more databases.

An instance contains compute resources called processing units or nodes, depending on the selected configuration and provisioning model.

Spanner distributes database data across storage resources and serving infrastructure.

```mermaid
flowchart TD
    A["Application"]
    A --> B["Cloud Spanner Instance"]
    B --> C["Database"]
    C --> D["Relational Tables"]
    D --> E["Distributed Data"]
    E --> F["Storage and Serving Infrastructure"]
    F --> G["Replica in Zone A"]
    F --> H["Replica in Zone B"]
    F --> I["Replica in Zone C"]
```

Important architectural components:

* **Instance:** Logical container for databases and compute capacity.
* **Database:** Contains schemas, tables, indexes, and data.
* **Table:** Stores relational records.
* **Row:** Represents an individual record.
* **Column:** Stores an attribute of a record.
* **Primary key:** Uniquely identifies a row.
* **Index:** Provides additional access paths for queries.
* **Processing units:** Represent provisioned compute capacity in applicable instance configurations.
* **Replica:** Maintains a copy of database data for availability and consistency.

# 🗁 Relational Data Model

Spanner uses a relational data model.

Data is organized into tables containing rows and columns.

Example:

**Users table**

| user_id | name | email |
|---|---|---|
| 101 | Alice | <alice@example.com> |
| 102 | Bob | <bob@example.com> |
| 103 | Charlie | <charlie@example.com> |

**Orders table**

| order_id | user_id | total |
|---|---|---|
| 1001 | 101 | 150.00 |
| 1002 | 102 | 250.00 |
| 1003 | 101 | 300.00 |

The `user_id` column in the Orders table can reference the corresponding user record.

Spanner supports relational constraints and SQL operations appropriate to its database model.

# 🗁 Spanner vs Traditional Relational Databases

Traditional relational databases often operate with a primary database server and optional replicas.

Spanner uses a distributed architecture that can spread data and processing across multiple machines and locations.

| Feature | Traditional Relational Database | Cloud Spanner |
|---|---|---|
| Data model | Relational | Relational |
| SQL | Supported | Supported |
| ACID transactions | Supported | Supported |
| Horizontal scaling | Often requires additional architecture | Built into distributed architecture |
| Sharding | May require manual design | Managed data distribution |
| Replication | Depends on database configuration | Integrated distributed replication |
| Global deployment | Requires additional architecture | Supported through multi-region configurations |
| Infrastructure management | Varies by deployment | Fully managed |

Spanner is not automatically the best choice for every relational workload. A smaller application may be more cost-effective on Cloud SQL.

# 🗁 Spanner Instances

An instance is the primary resource used to manage Spanner databases and compute capacity.

An instance defines:

* Instance configuration.
* Deployment location.
* Compute capacity.
* Database hosting.
* Operational boundaries.

An instance can contain multiple databases.

Example:

```text
Cloud Spanner
│
└── production-instance
    │
    ├── ecommerce-db
    │   ├── users
    │   ├── products
    │   └── orders
    │
    └── analytics-db
        ├── events
        └── metrics
```

Instance configuration should reflect workload requirements, geographic distribution, and availability objectives.

# 🗁 Spanner Instance Configurations

Spanner supports regional and multi-region instance configurations.

**Regional configuration**

A regional configuration deploys the database within a selected region.

It is appropriate for applications that primarily operate within one geographic region.

**Multi-region configuration**

A multi-region configuration distributes replicas across multiple geographic locations.

It is useful for applications requiring geographic resilience and access from different regions.

The exact replica placement and availability characteristics depend on the selected instance configuration.

# 🗁 Regional and Multi-Region Architecture

Regional deployment:

```mermaid
flowchart TD
    A["Application"]
    A --> B["Spanner Regional Instance"]
    B --> C["Region"]
    C --> D["Zone A Replica"]
    C --> E["Zone B Replica"]
    C --> F["Zone C Replica"]
```

Multi-region deployment:

```mermaid
flowchart TD
    A["Global Application"]
    A --> B["Spanner Multi-Region Instance"]
    B --> C["Primary Region"]
    B --> D["Secondary Region"]
    B --> E["Additional Replica Location"]
    C --> F["Distributed Replicas"]
    D --> F
    E --> F
```

Multi-region deployments can improve availability and reduce geographic dependency on a single region.

However, they introduce additional considerations involving latency, replication, and cost.

# 🗁 Spanner Processing Units and Nodes

Spanner compute capacity can be provisioned using nodes or processing units, depending on the instance configuration and provisioning model.

A node represents a larger unit of capacity, while processing units allow finer-grained capacity allocation in supported configurations.

Compute capacity influences:

* Query execution.
* Transaction processing.
* Concurrent workload handling.
* Throughput.
* Background database operations.

Capacity should be selected based on measured workload demand.

# 🗁 Creating a Spanner Instance

Spanner instances can be created through Google Cloud Console, Google Cloud CLI, APIs, and infrastructure-as-code tools.

Enable the Spanner API:

```bash
gcloud services enable spanner.googleapis.com
```

Set the project:

```bash
gcloud config set project YOUR_PROJECT_ID
```

Create a regional instance:

```bash
gcloud spanner instances create production-instance \
  --config=regional-asia-south1 \
  --description="Production Spanner Instance" \
  --nodes=1 \
  --project=YOUR_PROJECT_ID
```

The instance configuration must be supported for the project and selected region.

# 🗁 Listing and Inspecting Instances

List instances:

```bash
gcloud spanner instances list
```

Describe an instance:

```bash
gcloud spanner instances describe production-instance
```

Inspect the available configurations:

```bash
gcloud spanner instance-configs list
```

Inspect a specific configuration:

```bash
gcloud spanner instance-configs describe regional-asia-south1
```

These commands help administrators inspect deployment configuration and available resources.

# 🗁 Creating a Spanner Database

A database contains tables, indexes, schemas, and application data.

Create a database:

```bash
gcloud spanner databases create ecommerce-db \
  --instance=production-instance
```

List databases:

```bash
gcloud spanner databases list \
  --instance=production-instance
```

Describe a database:

```bash
gcloud spanner databases describe ecommerce-db \
  --instance=production-instance
```

# 🗁 Spanner SQL

Spanner supports GoogleSQL and PostgreSQL dialects.

The selected dialect affects SQL syntax, data types, schema definitions, and compatibility.

**GoogleSQL**

GoogleSQL is Spanner's native SQL dialect.

It is commonly used with Google Cloud Spanner examples and client libraries.

**PostgreSQL dialect**

The PostgreSQL dialect provides PostgreSQL-compatible SQL syntax for supported functionality.

The database dialect is selected when creating the database and cannot be treated as an interchangeable runtime setting.

# 🗁 Creating Tables

Spanner uses SQL DDL statements to define relational schemas.

Example using GoogleSQL:

```sql
CREATE TABLE Users (
  UserId INT64 NOT NULL,
  Name STRING(100),
  Email STRING(255),
  CreatedAt TIMESTAMP
) PRIMARY KEY (UserId);
```

Create an Orders table:

```sql
CREATE TABLE Orders (
  OrderId INT64 NOT NULL,
  UserId INT64 NOT NULL,
  Total NUMERIC,
  Status STRING(30),
  CreatedAt TIMESTAMP
) PRIMARY KEY (OrderId);
```

Spanner requires a primary key for every table.

The primary key determines the logical organization and ordering of rows.

# 🗁 Primary Keys

A primary key uniquely identifies each row in a table.

Example:

```sql
CREATE TABLE Products (
  ProductId INT64 NOT NULL,
  Name STRING(100),
  Price NUMERIC
) PRIMARY KEY (ProductId);
```

The primary key is `ProductId`.

Spanner uses primary-key values to organize data.

Poorly designed primary keys can create hotspots when new writes concentrate in a narrow key range.

# 🗁 Composite Primary Keys

A composite primary key consists of multiple columns.

Example:

```sql
CREATE TABLE OrderItems (
  OrderId INT64 NOT NULL,
  ItemId INT64 NOT NULL,
  ProductId INT64 NOT NULL,
  Quantity INT64 NOT NULL
) PRIMARY KEY (OrderId, ItemId);
```

Here, the combination of `OrderId` and `ItemId` uniquely identifies each record.

Composite primary keys are useful when data is naturally grouped by a parent identifier.

# 🗁 Interleaved Tables

Spanner supports interleaved tables for organizing related records according to a parent-child relationship.

Example:

```sql
CREATE TABLE Customers (
  CustomerId INT64 NOT NULL,
  Name STRING(100)
) PRIMARY KEY (CustomerId);

CREATE TABLE CustomerOrders (
  CustomerId INT64 NOT NULL,
  OrderId INT64 NOT NULL,
  Total NUMERIC
) PRIMARY KEY (CustomerId, OrderId),
  INTERLEAVE IN PARENT Customers ON DELETE CASCADE;
```

Interleaved tables can improve locality for related parent-child records.

The parent key must be included in the child table's primary key.

Use interleaving only when the relationship and access patterns justify it. It is a physical data organization decision, not a general-purpose replacement for every foreign-key relationship.

# 🗁 Inserting Data

Insert records using SQL.

Example:

```sql
INSERT INTO Users (
  UserId,
  Name,
  Email,
  CreatedAt
)
VALUES (
  101,
  'Alice',
  'alice@example.com',
  CURRENT_TIMESTAMP()
);
```

Insert an order:

```sql
INSERT INTO Orders (
  OrderId,
  UserId,
  Total,
  Status,
  CreatedAt
)
VALUES (
  1001,
  101,
  150.00,
  'completed',
  CURRENT_TIMESTAMP()
);
```

Applications can also insert data using Spanner client libraries.

# 🗁 Reading Data

Retrieve records using SELECT:

```sql
SELECT *
FROM Users;
```

Retrieve selected columns:

```sql
SELECT
  UserId,
  Name,
  Email
FROM Users;
```

Filter records:

```sql
SELECT *
FROM Orders
WHERE Status = 'completed';
```

Order results:

```sql
SELECT *
FROM Orders
ORDER BY CreatedAt DESC;
```

Limit results:

```sql
SELECT *
FROM Orders
LIMIT 10;
```

Use appropriate filters and indexes for large production tables.

# 🗁 Updating Data

Update existing records using UPDATE:

```sql
UPDATE Users
SET Name = 'Alice Smith'
WHERE UserId = 101;
```

Update order status:

```sql
UPDATE Orders
SET Status = 'shipped'
WHERE OrderId = 1001;
```

Updates should include appropriate conditions to avoid unintentionally modifying large numbers of records.

# 🗁 Deleting Data

Delete a record:

```sql
DELETE FROM Users
WHERE UserId = 101;
```

Delete completed test orders:

```sql
DELETE FROM Orders
WHERE Status = 'test';
```

Production deletion operations should be carefully controlled.

# 🗁 Joins

Spanner supports relational joins.

Example:

```sql
SELECT
  Users.Name,
  Orders.OrderId,
  Orders.Total
FROM Users
JOIN Orders
  ON Users.UserId = Orders.UserId;
```

This retrieves customer information together with related order records.

Relational joins make Spanner suitable for applications that need structured relationships between entities.

# 🗁 Secondary Indexes

Secondary indexes provide additional access paths to table data.

They can improve queries that filter or order by columns other than the primary key.

Example:

```sql
CREATE INDEX UsersByEmail
ON Users (Email);
```

Query using the indexed column:

```sql
SELECT *
FROM Users
WHERE Email = 'alice@example.com';
```

Spanner automatically maintains secondary indexes as table data changes.

Indexes consume storage and introduce write overhead, so create them according to actual query requirements.

# 🗁 Stored Computed Columns

Spanner supports generated columns for storing or calculating values derived from other columns, subject to supported expression rules.

Example:

```sql
CREATE TABLE Products (
  ProductId INT64 NOT NULL,
  Price NUMERIC NOT NULL,
  Quantity INT64 NOT NULL,
  TotalValue NUMERIC AS (
    Price * Quantity
  ) STORED
) PRIMARY KEY (ProductId);
```

Generated columns can reduce repeated application-side calculations.

Review the supported expression restrictions for the selected SQL dialect.

# 🗁 Transactions

Spanner supports ACID transactions.

A transaction groups multiple operations into a single atomic unit.

Important transaction properties:

* **Atomicity:** All operations succeed or fail together.
* **Consistency:** Transactions preserve database constraints and application invariants.
* **Isolation:** Concurrent operations are coordinated according to the database's transaction model.
* **Durability:** Committed changes are persisted.

Spanner supports read-only and read-write transactions.

Read-write transactions provide strong transactional guarantees and may require retries when concurrent transactions conflict.

# 🗁 Read-Write Transactions

A read-write transaction allows an application to read records and conditionally update them.

Example using GoogleSQL through a conceptual application workflow:

```text
BEGIN TRANSACTION

1. Read account balance.
2. Validate available funds.
3. Deduct amount from source account.
4. Add amount to destination account.
5. Commit transaction.

If validation or commit fails:
    Roll back or retry as appropriate.
```

Transactions are especially important for financial operations, inventory updates, and other workflows where multiple records must remain consistent.

# 🗁 Transaction Isolation and Concurrency

Spanner provides externally consistent transactions.

This means committed transactions are ordered consistently with real-time ordering constraints.

Spanner uses distributed coordination and TrueTime-based mechanisms to support this consistency model.

Applications should still implement retry handling for transaction aborts and transient failures.

Transaction callbacks should be safe to execute again.

Avoid performing irreversible external side effects inside retryable transaction callbacks.

# 🗁 TrueTime

TrueTime is a distributed clock API used by Spanner's architecture.

It provides time intervals rather than assuming that every machine has a perfectly synchronized clock.

Spanner uses this mechanism as part of its distributed transaction coordination.

Conceptually:

```mermaid
flowchart TD
    A["Distributed Transaction"]
    A --> B["Timestamp Assignment"]
    B --> C["TrueTime Interval"]
    C --> D["Commit Coordination"]
    D --> E["Consistent Commit Order"]
```

TrueTime helps Spanner provide externally consistent transactions across distributed infrastructure.

# 🗁 Strong Consistency

Strong consistency means that clients observe database results according to the database's consistency guarantees rather than reading arbitrary stale replicas.

Spanner provides strong consistency for its supported transaction and read modes.

This is especially important for:

* Account balances.
* Payment records.
* Inventory reservations.
* Order processing.
* User entitlements.
* Financial ledgers.

The selected read mode and transaction type still matter when designing application behavior.

# 🗁 Node.js Integration

Node.js applications can communicate with Spanner through the official Google Cloud client library.

Install the package:

```bash
npm install @google-cloud/spanner
```

Initialize the client:

```javascript
const { Spanner } = require("@google-cloud/spanner");

const spanner = new Spanner({
  projectId: "YOUR_PROJECT_ID"
});

const instance = spanner.instance(
  "production-instance"
);

const database = instance.database(
  "ecommerce-db"
);
```

The client uses Google Cloud authentication, commonly through Application Default Credentials.

# 🗁 Executing SQL Queries with Node.js

Retrieve records:

```javascript
async function getUsers() {
  const [rows] = await database.run({
    sql: `
      SELECT
        UserId,
        Name,
        Email
      FROM Users
    `
  });

  for (const row of rows) {
    console.log(row);
  }
}

getUsers().catch(console.error);
```

Parameterized queries should be used when values come from user input.

Example:

```javascript
async function getUser(userId) {
  const [rows] = await database.run({
    sql: `
      SELECT *
      FROM Users
      WHERE UserId = @userId
    `,
    params: {
      userId
    },
    types: {
      userId: "int64"
    }
  });

  return rows;
}
```

Parameterized queries improve safety and help prevent SQL injection.

# 🗁 Inserting Data with Node.js

Use a transaction to insert data:

```javascript
async function createUser() {
  const [rowCount] = await database.runTransactionAsync(
    async (transaction) => {
      await transaction.runUpdate({
        sql: `
          INSERT INTO Users (
            UserId,
            Name,
            Email,
            CreatedAt
          )
          VALUES (
            @userId,
            @name,
            @email,
            CURRENT_TIMESTAMP()
          )
        `,
        params: {
          userId: 201,
          name: "Bob",
          email: "bob@example.com"
        },
        types: {
          userId: "int64"
        }
      });

      await transaction.commit();

      return 1;
    }
  );

  console.log("Inserted records:", rowCount);
}
```

For production code, handle transaction retries and errors according to the client library's transaction API.

# 🗁 Updating Data with Node.js

Update a record:

```javascript
async function updateUser(userId, name) {
  const [rowCount] = await database.runTransactionAsync(
    async (transaction) => {
      const [result] = await transaction.runUpdate({
        sql: `
          UPDATE Users
          SET Name = @name
          WHERE UserId = @userId
        `,
        params: {
          userId,
          name
        },
        types: {
          userId: "int64"
        }
      });

      await transaction.commit();

      return result;
    }
  );

  console.log("Updated records:", rowCount);
}
```

Always validate input and ensure that application authorization is enforced before modifying database records.

# 🗁 IAM and Access Control

Spanner integrates with Google Cloud IAM.

IAM determines which identities can manage instances, access databases, and perform database operations.

Common roles include:

| Role | Purpose |
|---|---|
| Spanner Database Reader | Read database data |
| Spanner Database User | Read and write database data |
| Spanner Database Admin | Manage databases and schemas |
| Spanner Viewer | View Spanner resources |
| Spanner Admin | Manage Spanner resources |

Prefer granting the narrowest appropriate role.

Example:

```bash
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:APP_SERVICE_ACCOUNT" \
  --role="roles/spanner.databaseUser"
```

Replace the service account with the identity used by your application.

# 🗁 Monitoring Spanner

Cloud Monitoring provides visibility into Spanner performance and resource usage.

Important metrics include:

* CPU utilization.
* Request latency.
* Transaction throughput.
* Query execution latency.
* Storage utilization.
* Lock wait time.
* Transaction abort rate.
* Instance capacity utilization.

Cloud Logging and query insights can help investigate operational issues and identify expensive or inefficient queries.

# 🗁 Performance Optimization

Spanner performance depends on schema design, primary-key selection, query patterns, transaction behavior, and compute capacity.

Important practices include:

**Design primary keys carefully**

Avoid key patterns that concentrate writes on a narrow range.

**Use secondary indexes selectively**

Create indexes for frequently used filters and ordering operations.

**Optimize SQL queries**

Retrieve only required columns and apply selective filters.

**Avoid unnecessary transactions**

Keep transactions focused and minimize the time spent performing work before committing.

**Use parameterized queries**

Parameterization improves safety and supports reusable query patterns.

**Monitor hotspots**

Investigate uneven load and frequently accessed key ranges.

**Choose appropriate capacity**

Provision sufficient processing units or nodes for the expected workload.

**Use appropriate locality**

Design related data and application deployment locations to minimize unnecessary network latency.

**Review query plans**

Use Spanner query insights and supported query analysis tools to identify expensive execution patterns.

# 🗁 Hotspots and Key Design

Spanner distributes data using key ranges.

Poor primary-key design can create hotspots when write traffic is concentrated on a narrow range.

For example:

```sql
CREATE TABLE Events (
  EventId INT64 NOT NULL,
  CreatedAt TIMESTAMP,
  EventType STRING(50)
) PRIMARY KEY (EventId);
```

If `EventId` increases sequentially, new records may concentrate writes toward the end of the key range.

Possible improvements include:

* Using distributed identifiers.
* Designing composite primary keys.
* Using hash-based key components when suitable.
* Distributing writes across key ranges.
* Reviewing query patterns before changing key structure.

A distributed key design should not make common queries unnecessarily expensive.

# 🗁 Backup and Recovery

Spanner supports managed backup and recovery capabilities.

Backups provide a recovery mechanism for accidental data loss, application errors, and operational incidents.

A recovery strategy should define:

* Backup frequency.
* Backup retention.
* Backup location.
* Recovery point objectives.
* Recovery time objectives.
* Restoration testing.
* Administrative access controls.

Spanner's replication and backup mechanisms serve different purposes.

Replication supports availability and resilience, while backups provide recoverable historical states.

# 🗁 Spanner Cost Management

Spanner pricing depends on the selected configuration and resource usage.

Important cost factors include:

* Provisioned compute capacity.
* Storage consumption.
* Backup storage.
* Network usage.
* Regional or multi-region configuration.
* Additional features and operational requirements.

Cost optimization practices include:

* Right-sizing compute capacity.
* Monitoring CPU utilization.
* Removing unused databases and instances.
* Reviewing backup retention.
* Optimizing expensive queries.
* Evaluating regional versus multi-region deployment.
* Using appropriate configurations for development and testing.

A multi-region configuration may provide valuable availability characteristics, but it can have a higher cost than a regional deployment.

# 🗁 Cloud Spanner vs Cloud SQL

| Feature | Cloud Spanner | Cloud SQL |
|---|---|---|
| Database type | Distributed relational | Managed relational |
| SQL support | GoogleSQL and PostgreSQL dialect | MySQL, PostgreSQL, SQL Server |
| Horizontal scaling | Distributed architecture | Depends on engine and architecture |
| Transactions | Distributed ACID transactions | ACID transactions |
| Global deployment | Native multi-region configurations | Regional architecture with additional options |
| Automatic sharding | Managed distribution | Not generally automatic in the same way |
| Best suited for | Large-scale distributed applications | Conventional relational workloads |

Choose Cloud SQL when standard relational capabilities and conventional scaling are sufficient.

Choose Spanner when horizontal scalability, distributed consistency, and high availability are essential architectural requirements.

# 🗁 Cloud Spanner vs Firestore

| Feature | Spanner | Firestore |
|---|---|---|
| Data model | Relational | Document |
| Query interface | SQL | Document SDK queries |
| Relationships | Relational keys and joins | References and denormalization |
| Transactions | ACID distributed transactions | Document transactions |
| Schema | Structured relational schema | Flexible document schema |
| Best suited for | Transactional relational systems | Flexible application data |

Spanner is generally a stronger fit when the application requires relational modeling and SQL joins.

Firestore is often more suitable for document-oriented application data and client-side real-time synchronization.

# 🗁 Cloud Spanner vs Bigtable

| Feature | Spanner | Bigtable |
|---|---|---|
| Data model | Relational | Wide-column |
| SQL | Supported | No general-purpose SQL interface |
| Joins | Supported | Not designed for relational joins |
| ACID transactions | Supported | Different transaction capabilities |
| Main workload | Distributed transactional systems | High-throughput key-based workloads |
| Schema | Relational tables | Rows and column families |

Use Spanner for relational workloads that need distributed transactions.

Use Bigtable for large-scale workloads that rely on efficient key-based access and high throughput.

# 🗁 Best Practices

* Choose the appropriate regional or multi-region configuration.
* Design primary keys around application access patterns.
* Avoid sequential keys that create hotspots.
* Use secondary indexes selectively.
* Optimize SQL queries.
* Use parameterized queries.
* Keep transactions short.
* Implement transaction retry handling.
* Avoid external side effects inside retryable transactions.
* Use IAM least privilege.
* Use service accounts or workload identity.
* Monitor CPU utilization and transaction latency.
* Review query insights regularly.
* Configure backups and retention.
* Test recovery procedures.
* Evaluate compute capacity using real workload measurements.
* Design application deployment locations carefully.
* Review operational costs regularly.

# 🗁 Practical Lab: Build an E-Commerce Database

In this lab, you will create a Spanner instance, create a database, define relational tables, insert records, and query data using Google Cloud CLI and SQL.

**Requirements**

* Google Cloud project.
* Google Cloud CLI installed.
* Spanner API enabled.
* Appropriate IAM permissions.

**Step 1: Select your project**

```bash
gcloud config set project YOUR_PROJECT_ID
```

**Step 2: Enable Spanner API**

```bash
gcloud services enable spanner.googleapis.com
```

**Step 3: Create a Spanner instance**

```bash
gcloud spanner instances create ecommerce-instance \
  --config=regional-asia-south1 \
  --description="E-Commerce Database" \
  --nodes=1
```

**Step 4: Create a database**

```bash
gcloud spanner databases create ecommerce-db \
  --instance=ecommerce-instance
```

**Step 5: Create the Users table**

```bash
gcloud spanner databases ddl update ecommerce-db \
  --instance=ecommerce-instance \
  --ddl='
    CREATE TABLE Users (
      UserId INT64 NOT NULL,
      Name STRING(100),
      Email STRING(255)
    ) PRIMARY KEY (UserId)
  '
```

**Step 6: Create the Orders table**

```bash
gcloud spanner databases ddl update ecommerce-db \
  --instance=ecommerce-instance \
  --ddl='
    CREATE TABLE Orders (
      OrderId INT64 NOT NULL,
      UserId INT64 NOT NULL,
      Total NUMERIC,
      Status STRING(30)
    ) PRIMARY KEY (OrderId)
  '
```

**Step 7: Insert user records**

```bash
gcloud spanner databases execute-sql ecommerce-db \
  --instance=ecommerce-instance \
  --sql="
    INSERT INTO Users (UserId, Name, Email)
    VALUES
      (101, 'Alice', 'alice@example.com'),
      (102, 'Bob', 'bob@example.com')
  "
```

**Step 8: Insert order records**

```bash
gcloud spanner databases execute-sql ecommerce-db \
  --instance=ecommerce-instance \
  --sql="
    INSERT INTO Orders (OrderId, UserId, Total, Status)
    VALUES
      (1001, 101, 150.00, 'completed'),
      (1002, 102, 250.00, 'pending')
  "
```

**Step 9: Retrieve users**

```bash
gcloud spanner databases execute-sql ecommerce-db \
  --instance=ecommerce-instance \
  --sql="SELECT * FROM Users"
```

**Step 10: Retrieve orders**

```bash
gcloud spanner databases execute-sql ecommerce-db \
  --instance=ecommerce-instance \
  --sql="SELECT * FROM Orders"
```

**Step 11: Execute a join**

```bash
gcloud spanner databases execute-sql ecommerce-db \
  --instance=ecommerce-instance \
  --sql="
    SELECT
      Users.Name,
      Orders.OrderId,
      Orders.Total,
      Orders.Status
    FROM Users
    JOIN Orders
      ON Users.UserId = Orders.UserId
  "
```

**Step 12: Create a secondary index**

```bash
gcloud spanner databases ddl update ecommerce-db \
  --instance=ecommerce-instance \
  --ddl='
    CREATE INDEX OrdersByStatus
    ON Orders (Status)
  '
```

**Step 13: Query using the indexed column**

```bash
gcloud spanner databases execute-sql ecommerce-db \
  --instance=ecommerce-instance \
  --sql="
    SELECT *
    FROM Orders
    WHERE Status = 'completed'
  "
```

**Step 14: Clean up the lab**

Delete the database:

```bash
gcloud spanner databases delete ecommerce-db \
  --instance=ecommerce-instance
```

Delete the instance:

```bash
gcloud spanner instances delete ecommerce-instance
```

**Expected Result**

You should have:

* Created a Spanner instance.
* Created a relational database.
* Defined Users and Orders tables.
* Inserted records.
* Executed SELECT queries.
* Executed a relational JOIN.
* Created a secondary index.
* Queried indexed data.
* Removed lab resources.

# 🗁 Troubleshooting Common Spanner Issues

| Problem | Possible Cause | Solution |
|---|---|---|
| Instance creation fails | Unsupported instance configuration | Inspect available configurations |
| Permission denied | Missing IAM permissions | Review IAM roles and authenticated identity |
| Database creation fails | Invalid instance name or permissions | Verify the instance and access |
| SQL syntax error | Incorrect dialect or SQL syntax | Check the selected database dialect |
| Primary key error | Missing or invalid primary key | Define a valid primary key |
| Query is slow | Inefficient query or missing index | Review query execution and indexes |
| High CPU utilization | Insufficient capacity or inefficient workload | Review query patterns and compute capacity |
| Transaction aborted | Concurrent transaction conflict | Retry the transaction safely |
| High lock wait time | Contention between transactions | Reduce transaction scope and contention |
| Write hotspots | Poor primary-key distribution | Redesign key distribution |
| Node.js authentication failure | Incorrect credentials or IAM configuration | Configure Application Default Credentials |
| Unexpected query results | Incorrect parameters or schema assumptions | Inspect query parameters and table definitions |
| Storage growth | Increasing data volume or retained records | Review retention and cleanup strategies |

# 🗁 Knowledge Check

1. What is Google Cloud Spanner?
2. What makes Spanner different from traditional relational databases?
3. What is a Spanner instance?
4. What is the purpose of a Spanner database?
5. What is the difference between regional and multi-region configurations?
6. What are processing units?
7. Which SQL dialects does Spanner support?
8. Why does every Spanner table require a primary key?
9. What is a composite primary key?
10. What are interleaved tables?
11. What is a secondary index?
12. What are ACID transactions?
13. What is external consistency?
14. What is TrueTime?
15. How does Spanner distribute data?
16. What causes write hotspots?
17. How can primary-key design improve performance?
18. How do read-write transactions work?
19. Why should transaction callbacks support retries?
20. How does IAM control database access?
21. How can Node.js connect to Spanner?
22. Which metrics should be monitored?
23. What is the difference between replication and backup?
24. When should an application use Spanner instead of Cloud SQL?
25. When is Bigtable a better choice than Spanner?

# 🗁 Official Documentation

* [Cloud Spanner Documentation](https://cloud.google.com/spanner/docs)
* [Spanner Overview](https://cloud.google.com/spanner/docs/overview)
* [Spanner Architecture](https://cloud.google.com/spanner/docs/whitepapers/architecture)
* [Create and Manage Instances](https://cloud.google.com/spanner/docs/create-manage-instances)
* [Create and Manage Databases](https://cloud.google.com/spanner/docs/create-manage-databases)
* [GoogleSQL Reference](https://cloud.google.com/spanner/docs/reference/standard-sql)
* [PostgreSQL Interface](https://cloud.google.com/spanner/docs/postgresql)
* [Schema Design](https://cloud.google.com/spanner/docs/schema-design)
* [Indexes](https://cloud.google.com/spanner/docs/secondary-indexes)
* [Transactions](https://cloud.google.com/spanner/docs/transactions)
* [TrueTime](https://cloud.google.com/spanner/docs/true-time-external-consistency)
* [Replication](https://cloud.google.com/spanner/docs/replication)
* [Node.js Client Library](https://cloud.google.com/nodejs/docs/reference/spanner/latest)
* [IAM Access Control](https://cloud.google.com/spanner/docs/iam)
* [Monitoring](https://cloud.google.com/spanner/docs/monitoring)
* [Backup and Restore](https://cloud.google.com/spanner/docs/backup)
* [Spanner Pricing](https://cloud.google.com/spanner/pricing)
