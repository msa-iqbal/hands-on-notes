# Database Migration Fundamentals

Database migration is the process of moving a database from one environment, platform, engine, or architecture to another.

Organizations migrate databases to modernize infrastructure, move workloads to the cloud, improve performance, reduce operational overhead, adopt managed database services, or meet business and compliance requirements.

A successful database migration requires more than copying data. It involves schema conversion, data transfer, application compatibility, security, validation, performance testing, and controlled cutover.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain database migration and its business objectives.
* Identify common database migration scenarios.
* Understand schema and data migration.
* Distinguish homogeneous and heterogeneous migrations.
* Understand database migration lifecycle stages.
* Compare offline and online migration approaches.
* Plan migration downtime and data synchronization.
* Validate migrated databases.
* Understand common migration risks and best practices.

# 🗁 What Is Database Migration?

Database migration is the controlled movement of database structures and data from a source environment to a target environment.

The source and target may differ in:

* Hosting environment.
* Cloud provider.
* Database engine.
* Database version.
* Storage architecture.
* Data model.
* Network architecture.
* Security configuration.
* Operational management model.

Example:

```mermaid id="cn8q45"
flowchart LR
    A["On-Premises Database"] --> B["Migration Process"]
    B --> C["Cloud Database"]
    C --> D["Application Validation"]
    D --> E["Production Workload"]
```

A migration may involve moving an existing database without changing its engine, or transforming the database into a different technology.

# 🗁 Why Organizations Migrate Databases

Common business and technical motivations include:

**Cloud adoption**

Move databases from physical data centers or private infrastructure to cloud platforms.

**Infrastructure modernization**

Replace aging hardware, outdated database versions, and unsupported platforms.

**Managed database adoption**

Reduce operational responsibilities by using managed database services.

**Performance improvement**

Adopt infrastructure with better compute, storage, indexing, or scaling capabilities.

**Cost optimization**

Reduce data center maintenance and improve resource utilization.

**Database consolidation**

Combine multiple database systems into a smaller number of managed platforms.

**Technology modernization**

Move from legacy database engines to modern relational or NoSQL platforms.

**Business continuity**

Relocate workloads to infrastructure with stronger availability and disaster recovery capabilities.

**Compliance and data residency**

Move data to environments that satisfy organizational or regulatory requirements.

# 🗁 Database Migration Components

A database migration commonly involves several components.

| Component | Description |
|---|---|
| Schema | Tables, columns, indexes, constraints, views |
| Data | Records and stored values |
| Database logic | Procedures, functions, triggers |
| Users and permissions | Roles, privileges, authentication |
| Configuration | Database parameters and settings |
| Extensions | Engine-specific functionality |
| Applications | Services and clients that use the database |
| Integrations | ETL pipelines, reporting, analytics, external systems |
| Operational processes | Backup, monitoring, maintenance, recovery |

Not every component can be transferred directly. Engine-specific features may require redesign or replacement.

# 🗁 Types of Database Migration

Database migrations can be classified according to the source and target technology.

**Homogeneous migration**

A homogeneous migration moves data between environments using the same database engine.

Example:

```text id="j6d4tn"
Source:
PostgreSQL on a physical server

Target:
PostgreSQL on a managed cloud service
```

Common characteristics:

* The database engine remains the same.
* SQL compatibility is generally high.
* Schema conversion is often limited.
* Data transfer can use native database tools.
* Application changes may still be necessary.

**Heterogeneous migration**

A heterogeneous migration moves data between different database engines.

Example:

```text id="k9xj3w"
Source:
Oracle Database

Target:
PostgreSQL
```

Common characteristics:

* SQL dialects may differ.
* Data types may require conversion.
* Stored procedures may need rewriting.
* Indexing and constraint behavior may differ.
* Application queries may require modification.
* Performance characteristics may change.

# 🗁 Homogeneous vs Heterogeneous Migration

| Characteristic | Homogeneous | Heterogeneous |
|---|---|---|
| Database engine | Same | Different |
| Schema conversion | Usually limited | Often significant |
| SQL compatibility | Generally high | May be limited |
| Data type conversion | Usually limited | Often required |
| Application changes | May be required | More likely |
| Complexity | Usually lower | Usually higher |
| Testing requirements | Important | Extensive |

The actual complexity depends on the source and target engines, schema design, database features, and application dependencies.

# 🗁 Database Migration Approaches

Different migration approaches address different business requirements.

**Lift and shift**

Move the database to a new infrastructure environment with minimal architectural changes.

Example:

```text id="t8c4zz"
Physical Server
      |
      v
Cloud Virtual Machine
      |
      v
Same Database Engine
```

This approach can reduce infrastructure migration time but may preserve existing operational limitations.

**Replatforming**

Move the database to a managed or optimized platform while keeping the database engine largely unchanged.

Example:

```text id="0t5m5z"
Self-Managed PostgreSQL
          |
          v
Managed PostgreSQL Service
```

**Refactoring**

Modify database architecture, schema, or application logic to use a different platform or data model.

Example:

```text id="w1g7c2"
Legacy Relational Database
          |
          v
Modernized Database Architecture
```

Refactoring generally requires more design, development, and testing.

# 🗁 Database Migration Lifecycle

A structured migration lifecycle reduces risk and improves predictability.

```mermaid id="r82p2w"
flowchart TD
    A["Migration Planning"] --> B["Source Assessment"]
    B --> C["Target Design"]
    C --> D["Schema Preparation"]
    D --> E["Data Migration"]
    E --> F["Data Validation"]
    F --> G["Application Testing"]
    G --> H["Production Cutover"]
    H --> I["Post-Migration Monitoring"]
    I --> J["Migration Closure"]
```

The main stages are:

1. Planning and requirements gathering.
2. Source database assessment.
3. Target architecture design.
4. Schema and compatibility preparation.
5. Data migration.
6. Data validation.
7. Application testing.
8. Production cutover.
9. Post-migration monitoring.
10. Documentation and closure.

# 🗁 Migration Planning

Migration planning defines the scope, objectives, constraints, and success criteria.

Important planning questions include:

* What database is being migrated?
* What is the target database?
* How large is the database?
* Which applications depend on it?
* What is the acceptable downtime?
* What are the RPO and RTO requirements?
* Are schema changes required?
* Are database features compatible?
* What security controls must be preserved?
* How will the migration be validated?
* What is the rollback strategy?

# 🗁 Migration Inventory

Create an inventory of the source environment before starting the migration.

| Category | Information to collect |
|---|---|
| Database | Name, engine, version |
| Infrastructure | CPU, RAM, storage |
| Database size | Total data and index size |
| Workload | Read/write volume and peak usage |
| Schema | Tables, indexes, constraints |
| Database logic | Functions, procedures, triggers |
| Security | Users, roles, privileges |
| Connectivity | Applications, networks, ports |
| Availability | Replicas, failover, backup |
| Dependencies | ETL, reporting, integrations |

An accurate inventory helps identify compatibility issues and migration dependencies early.

# 🗁 Source Database Assessment

The source database must be assessed before selecting a migration strategy.

Important assessment areas include:

**Database engine and version**

Identify the exact engine version and supported migration paths.

**Database size**

Estimate how long it will take to transfer the data.

**Workload characteristics**

Identify peak transaction volume, read/write ratios, and long-running queries.

**Schema complexity**

Review tables, relationships, indexes, constraints, and database-specific features.

**Application dependencies**

Identify services, scripts, reports, and integrations that access the database.

**Security configuration**

Review authentication, authorization, encryption, network restrictions, and auditing.

**Operational requirements**

Review backup schedules, maintenance windows, monitoring, and availability objectives.

# 🗁 Target Database Design

The target database should be designed according to workload and business requirements.

Important design decisions include:

* Database engine and version.
* Compute capacity.
* Storage capacity and performance.
* Region and availability zones.
* Network connectivity.
* High availability.
* Backup and recovery.
* Security and encryption.
* Monitoring and logging.
* Scaling strategy.
* Cost model.

A migration should not simply reproduce the source architecture without evaluating whether it remains appropriate.

# 🗁 Schema Migration

Schema migration transfers or transforms the logical database structure.

Typical schema objects include:

* Tables.
* Columns.
* Primary keys.
* Foreign keys.
* Unique constraints.
* Indexes.
* Views.
* Materialized views.
* Stored procedures.
* Functions.
* Triggers.
* Sequences.
* Database extensions.

For homogeneous migration, schema transfer may be relatively straightforward.

For heterogeneous migration, schema objects may require conversion or redesign.

Example source schema:

```sql
CREATE TABLE customers (
    customer_id INTEGER PRIMARY KEY,
    full_name VARCHAR(150),
    email VARCHAR(255) UNIQUE
);
```

Example target schema:

```sql
CREATE TABLE customers (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) UNIQUE
);
```

The example illustrates a possible schema adaptation. Such changes must be evaluated against the source data, application assumptions, and target engine.

# 🗁 Data Migration

Data migration transfers records from the source database to the target database.

Common approaches include:

**Full data load**

Transfer all required data in one migration operation.

**Incremental data load**

Transfer only records that have changed since a previous migration stage.

**Continuous replication**

Continuously synchronize source changes to the target database.

**Export and import**

Export data into files and import them into the target database.

# 🗁 Data Migration Workflow

```mermaid id="f0w5w8"
flowchart TD
    A["Source Database"] --> B["Extract Data"]
    B --> C["Transform if Required"]
    C --> D["Load Target Database"]
    D --> E["Validate Data"]
    E --> F{"Validation Passed?"}
    F -->|No| G["Investigate and Correct"]
    G --> B
    F -->|Yes| H["Continue Migration"]
```

The migration process should preserve:

* Record values.
* Data types.
* Relationships.
* Primary keys.
* Referential integrity.
* Required ordering where applicable.
* Transaction consistency.

# 🗁 Offline Database Migration

Offline migration, also called a cold migration or downtime migration, temporarily stops application writes while the database is transferred.

Typical workflow:

1. Stop application writes.
2. Create a final backup or export.
3. Transfer data to the target.
4. Restore and validate the target.
5. Update application connections.
6. Resume application traffic.

```mermaid id="e9a5k8"
flowchart TD
    A["Application Running"] --> B["Stop Writes"]
    B --> C["Export Source Database"]
    C --> D["Transfer Data"]
    D --> E["Restore Target Database"]
    E --> F["Validate Data"]
    F --> G["Update Application Connection"]
    G --> H["Resume Application"]
```

**Advantages**

* Easier to coordinate.
* Simpler consistency management.
* Fewer replication components.
* Suitable for smaller databases or planned maintenance windows.

**Disadvantages**

* Requires application downtime.
* Downtime increases with database size.
* May be unsuitable for critical services.
* Requires careful scheduling.

# 🗁 Online Database Migration

Online migration aims to minimize downtime by transferring the initial data while the source database continues operating.

It commonly uses change data capture (CDC) or database replication to synchronize ongoing changes.

Typical workflow:

1. Prepare the target database.
2. Perform an initial data load.
3. Capture source database changes.
4. Apply changes to the target continuously.
5. Monitor replication lag.
6. Stop or restrict source writes during cutover.
7. Apply remaining changes.
8. Validate consistency.
9. Redirect applications to the target.

```mermaid id="9v1w2s"
flowchart TD
    A["Source Database"] --> B["Initial Data Load"]
    B --> C["Target Database"]
    A --> D["Change Data Capture"]
    D --> E["Continuous Synchronization"]
    E --> C
    C --> F["Monitor Replication Lag"]
    F --> G["Final Cutover"]
    G --> H["Application Uses Target"]
```

**Advantages**

* Minimal planned downtime.
* Suitable for larger databases.
* Supports gradual synchronization.
* Allows testing before production cutover.

**Disadvantages**

* More complex architecture.
* Requires change capture and replication monitoring.
* May introduce data conversion challenges.
* Requires careful cutover coordination.
* Conflict handling may be necessary in certain designs.

# 🗁 Change Data Capture (CDC)

Change Data Capture identifies and transfers changes made to a database after an initial data load.

Changes may include:

* Inserts.
* Updates.
* Deletes.
* Schema changes, depending on the CDC technology.

CDC commonly reads database transaction logs or uses database-specific change streams.

```mermaid id="b0rmr5"
flowchart LR
    A["Source Database"] --> B["Transaction Log"]
    B --> C["CDC Connector"]
    C --> D["Change Events"]
    D --> E["Target Database"]
```

CDC is useful for online migrations because it keeps the target synchronized while the source continues handling application traffic.

Important CDC considerations include:

* Log retention.
* Replication lag.
* Event ordering.
* Duplicate event handling.
* Transaction boundaries.
* Schema changes.
* Initial load consistency.
* Recovery after connector failure.

CDC implementations differ. Not all connectors provide the same transaction guarantees or support every database feature.

# 🗁 Migration Downtime

Migration downtime is the period during which an application cannot safely use the database for its normal workload.

Downtime may occur during:

* Final synchronization.
* Schema changes.
* Database promotion.
* Application connection updates.
* DNS or endpoint changes.
* Validation.
* Rollback.

A migration plan should estimate the duration of each activity.

Example:

| Activity | Estimated duration |
|---|---:|
| Stop application writes | 5 minutes |
| Final synchronization | 10 minutes |
| Database validation | 10 minutes |
| Update application configuration | 5 minutes |
| Application smoke testing | 10 minutes |
| Total planned downtime | 40 minutes |

Actual duration should be established through migration rehearsals rather than estimates alone.

# 🗁 Data Consistency During Migration

Data consistency ensures that the target database contains the correct and complete data from the source.

Potential consistency problems include:

* Missing records.
* Duplicate records.
* Out-of-order changes.
* Incomplete transactions.
* Incorrect data type conversion.
* Broken relationships.
* Replication lag.
* Concurrent source writes.

Consistency techniques include:

* Transactionally consistent snapshots.
* Log-based replication.
* Controlled write freezes.
* Sequence and identity synchronization.
* Record counts.
* Checksums and hashes.
* Business-level validation.
* Foreign key verification.

For online migration, the cutover process must ensure that all required changes have been applied before the target becomes authoritative.

# 🗁 Data Validation

Data validation verifies that the migrated database is correct.

Common validation methods include:

**Record counts**

Compare row counts between source and target tables.

```sql
SELECT COUNT(*)
FROM customers;
```

**Aggregate comparisons**

Compare business totals.

```sql
SELECT
    COUNT(*) AS total_orders,
    SUM(order_total) AS total_value
FROM orders;
```

**Primary key validation**

Check for missing or duplicate keys.

**Referential integrity validation**

Confirm that foreign key relationships remain valid.

**Checksum validation**

Compare deterministic hashes or checksums for corresponding data sets.

**Application validation**

Run representative application workflows against the target.

No single validation method is sufficient for every database. Critical migrations should combine structural, record-level, and business-level checks.

# 🗁 Database Migration Rollback

Rollback is the process of returning to the original database environment or a known-good state when the migration fails.

A rollback plan should define:

* Conditions that trigger rollback.
* Who can authorize rollback.
* Whether the source database remains writable.
* How target-side writes are handled.
* How application connections are redirected.
* How data consistency is preserved.
* How the original environment is validated.

```mermaid id="t3zzqa"
flowchart TD
    A["Migration Cutover"] --> B["Monitor Target"]
    B --> C{"Migration Successful?"}
    C -->|Yes| D["Complete Migration"]
    C -->|No| E["Assess Impact"]
    E --> F{"Rollback Approved?"}
    F -->|Yes| G["Redirect Applications to Source"]
    F -->|No| H["Apply Recovery or Fix"]
    G --> I["Validate Source"]
    I --> J["Resume Service"]
    H --> B
```

Rollback becomes more difficult after applications begin writing to the target. New target-side transactions must be reconciled before returning to the source.

# 🗁 Database Migration Security

Migration operations involve sensitive data and temporary infrastructure.

Important security practices include:

* Encrypt data in transit.
* Encrypt temporary export files.
* Use TLS for database connections.
* Restrict migration account privileges.
* Use dedicated migration identities.
* Protect credentials in secret-management systems.
* Limit network access to migration endpoints.
* Audit migration operations.
* Secure temporary storage.
* Remove temporary files after successful completion.
* Verify target encryption and access controls.

Migration accounts should have only the permissions necessary to perform the migration.

# 🗁 Database Migration Tools

Several tools support database migration and synchronization.

| Tool | Typical use |
|---|---|
| AWS Database Migration Service | Homogeneous and heterogeneous database migration |
| AWS Schema Conversion Tool | Schema assessment and conversion assistance |
| Google Database Migration Service | Supported migrations to Google Cloud database services |
| Azure Database Migration Service | Supported database migration scenarios |
| pg_dump | PostgreSQL logical export |
| pg_restore | PostgreSQL archive restoration |
| pg_basebackup | PostgreSQL physical base backup |
| mysqldump | MySQL logical export |
| mysqlpump | MySQL logical export in supported versions |
| mysqlbinlog | MySQL binary log inspection and replay |
| Debezium | Change Data Capture using supported connectors |
| Apache Kafka Connect | Data integration and streaming connector framework |

Tool selection depends on database engine compatibility, workload size, migration direction, and required downtime.

# 🗁 Migration Performance Considerations

Database migration performance depends on several factors:

* Database size.
* Network bandwidth.
* Source and target storage throughput.
* CPU capacity.
* Index creation time.
* Transaction log volume.
* Concurrent application workload.
* Data transformation complexity.
* Replication lag.
* Target database configuration.

Large migrations should be rehearsed using realistic data volumes.

Index creation, constraint validation, and statistics collection can consume significant resources after data loading.

# 🗁 Post-Migration Activities

After cutover, the target database must be monitored and optimized.

Important activities include:

* Verify application connectivity.
* Monitor query latency.
* Monitor CPU and memory.
* Review storage usage.
* Check database connections.
* Validate replication and HA status.
* Verify backup completion.
* Review database logs.
* Check scheduled jobs.
* Validate monitoring and alerting.
* Review access permissions.
* Update operational documentation.
* Retain the source environment according to the rollback plan.

The source database should not be decommissioned until the migration has been formally accepted and the required retention period has passed.

# 🗁 Common Database Migration Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Incomplete dependency inventory | Applications or integrations fail | Identify all database consumers |
| Skipping compatibility assessment | Unsupported schema features | Perform schema and feature assessment |
| No migration rehearsal | Unexpected downtime | Run representative test migrations |
| Ignoring replication lag | Incomplete target data | Monitor synchronization continuously |
| Insufficient target capacity | Poor application performance | Size target resources using workload data |
| No rollback strategy | Prolonged outage | Define rollback before cutover |
| Incomplete validation | Silent data corruption | Combine technical and business checks |
| Exposing credentials | Security compromise | Use dedicated identities and secret management |
| Decommissioning too early | Loss of recovery options | Retain source until acceptance |
| Ignoring application behavior | Runtime failures | Perform end-to-end testing |

# 🗁 Practical Lab: PostgreSQL Database Migration

This lab demonstrates a simple homogeneous migration from one PostgreSQL database environment to another using logical backup and restoration.

**Lab objectives**

* Create a source database.
* Add sample tables and records.
* Export the source database.
* Restore it into a target database.
* Validate the migrated records.

**Step 1: Create the source database**

```sql
CREATE DATABASE migration_source;
```

Connect to it:

```bash
psql -U postgres -d migration_source
```

Create a table:

```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE
);
```

Insert sample records:

```sql
INSERT INTO customers (name, email)
VALUES
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com');
```

**Step 2: Verify source data**

```sql
SELECT *
FROM customers
ORDER BY id;
```

**Step 3: Export the source database**

Exit the database session and run:

```bash
pg_dump \
  -U postgres \
  -d migration_source \
  -Fc \
  -f migration_source.dump
```

The custom archive format is suitable for restoration with `pg_restore`.

**Step 4: Create the target database**

```sql
CREATE DATABASE migration_target;
```

**Step 5: Restore the database**

```bash
pg_restore \
  -U postgres \
  -d migration_target \
  migration_source.dump
```

This simple lab uses a local target database. A real migration may require a different host, port, network path, authentication method, and target configuration.

**Step 6: Validate migrated records**

Connect to the target:

```bash
psql -U postgres -d migration_target
```

Run:

```sql
SELECT *
FROM customers
ORDER BY id;
```

Compare record counts:

```sql
SELECT COUNT(*)
FROM customers;
```

Expected result:

```text
3
```

**Step 7: Compare source and target**

Run the same queries against both databases.

Compare:

* Record counts.
* Primary keys.
* Customer names.
* Email addresses.
* Constraints.
* Indexes.
* Table definitions.

**Step 8: Test application connectivity**

Configure a test application to connect to `migration_target`.

Verify:

* Database authentication.
* Read operations.
* Insert operations.
* Update operations.
* Transaction behavior.

**Lab completion criteria**

* The source database was created.
* Sample data was inserted.
* A logical backup was generated.
* The target database was restored successfully.
* Source and target records were compared.
* Application connectivity was tested.

# 🗁 Migration Planning Checklist

Use this checklist when preparing a real database migration.

* [ ] Identify source and target databases.
* [ ] Document database engine versions.
* [ ] Inventory schemas and database objects.
* [ ] Identify application dependencies.
* [ ] Estimate database size and transfer time.
* [ ] Assess schema and data compatibility.
* [ ] Define RPO and RTO requirements.
* [ ] Select offline or online migration.
* [ ] Prepare target infrastructure.
* [ ] Configure secure connectivity.
* [ ] Test backup and restoration.
* [ ] Perform a migration rehearsal.
* [ ] Define validation criteria.
* [ ] Prepare the rollback plan.
* [ ] Schedule the production cutover.
* [ ] Monitor the target after migration.
* [ ] Obtain business and technical acceptance.

# 🗁 Best Practices

* Assess the source database before choosing migration tools.
* Document all database and application dependencies.
* Prefer repeatable, automated migration procedures.
* Test schema conversion before moving production data.
* Use online migration when downtime requirements justify its complexity.
* Monitor CDC and replication lag.
* Validate data at structural, record, and business levels.
* Protect credentials and temporary migration files.
* Rehearse production cutover and rollback.
* Preserve the source database until migration acceptance.
* Monitor application performance after migration.
* Update backup, HA, monitoring, and operational procedures.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is database migration?
2. What is the difference between homogeneous and heterogeneous migration?
3. What is lift-and-shift migration?
4. What is the difference between offline and online migration?
5. What is Change Data Capture?
6. Why is schema conversion important?
7. How does replication lag affect migration?
8. What is database cutover?
9. Why is rollback more difficult after target-side writes begin?
10. What validation methods can be used after migration?

**Practical Exercises**

1. Create a PostgreSQL source database.
2. Export the database using `pg_dump`.
3. Restore it into a separate target database.
4. Compare source and target record counts.
5. Compare table definitions and constraints.
6. Configure a test application to use the target.
7. Document a production cutover plan.
8. Design a rollback procedure for a failed migration.

# 🗁 Summary

Database migration moves database structures and data between environments, platforms, or database technologies.

A successful migration requires source assessment, target design, schema preparation, data transfer, consistency validation, application testing, and controlled cutover.

Offline migration is generally simpler but requires downtime. Online migration uses mechanisms such as CDC to synchronize changes while the source remains operational, reducing planned downtime at the cost of additional complexity.

Migration success should be measured through data correctness, application compatibility, performance, security, and the ability to meet business recovery requirements.
