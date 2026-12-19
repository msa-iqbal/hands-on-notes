# Database Migration

Database migration is the process of moving a database from one environment, platform, database engine, or infrastructure to another.

In cloud computing, database migration commonly involves moving databases from on-premises data centers to managed cloud database services, cloud-hosted database servers, or different cloud providers.

Database migration requires careful planning because databases contain critical business information, application state, transactions, relationships, and operational records.

A successful migration must preserve data integrity, consistency, security, availability, and application compatibility.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain database migration and its objectives.
* Identify different database migration types.
* Assess source and target database compatibility.
* Understand schema and data migration.
* Compare offline and online migration.
* Understand full load, incremental load, and change data capture.
* Plan database migration with minimal downtime.
* Validate data integrity and application compatibility.
* Design database cutover and rollback strategies.

# 🗁 Database Migration Fundamentals

### 🖆 What Is Database Migration?

Database migration transfers database structures and data from a source database to a target database.

The migration may involve:

* Moving a database between servers.
* Moving from on-premises infrastructure to the cloud.
* Migrating between cloud providers.
* Changing database engines.
* Upgrading database versions.
* Moving from self-managed databases to managed database services.
* Consolidating multiple databases.
* Splitting a database into separate databases.

### 🖆 Database Migration Architecture

```mermaid
flowchart LR
    subgraph Source["Source Environment"]
        SDB[(Source Database)]
        SSCHEMA[Schema]
        SDATA[Data]
        SDB --> SSCHEMA
        SDB --> SDATA
    end

    MIGRATION[Migration Process]

    subgraph Target["Target Environment"]
        TDB[(Target Database)]
        TSCHEMA[Target Schema]
        TDATA[Target Data]
        TDB --> TSCHEMA
        TDB --> TDATA
    end

    Source --> MIGRATION
    MIGRATION --> Target
    TDB --> VALIDATE[Validation]
```

### 🖆 Database Migration Components

| Component | Description |
|---|---|
| Source database | Existing database |
| Target database | Destination database |
| Schema | Tables, indexes, constraints, views, and relationships |
| Data | Database records and stored information |
| Migration engine | Tool or process that transfers schema and data |
| Replication | Continuous transfer of database changes |
| Validation | Verification of migration correctness |
| Cutover | Switching applications to the target database |

### 🖆 Database Migration vs. Database Replication

| Area | Database Migration | Database Replication |
|---|---|---|
| Purpose | Move a database to another environment | Maintain copies of database data |
| Duration | Usually a defined project | Often continuous |
| Schema changes | May be required | Depends on replication technology |
| Data transfer | Full, incremental, or both | Continuous or scheduled |
| Completion | Usually ends after cutover | May continue indefinitely |

Replication is frequently used as part of an online migration.

# 🗁 Database Migration Types

### 🖆 Homogeneous Migration

Homogeneous migration moves a database between environments while keeping the same database engine.

Examples:

* PostgreSQL on-premises to managed PostgreSQL.
* MySQL on-premises to managed MySQL.
* SQL Server on-premises to SQL Server on a cloud VM.
* Oracle database to Oracle database in another environment.

Advantages:

* Similar SQL syntax.
* Familiar database behavior.
* Easier schema compatibility.
* Existing application code may require fewer changes.

However, database versions, extensions, configuration, and managed-service limitations still require assessment.

### 🖆 Heterogeneous Migration

Heterogeneous migration moves data between different database engines.

Examples:

* Oracle to PostgreSQL.
* SQL Server to MySQL.
* MySQL to PostgreSQL.
* MongoDB to a relational database.

Challenges include:

* SQL dialect differences.
* Data type differences.
* Stored procedure conversion.
* Function compatibility.
* Index behavior.
* Transaction semantics.
* Constraint differences.

Heterogeneous migrations often require schema conversion and application changes.

### 🖆 On-Premises to Cloud Migration

This migration moves an existing database from a local data center to a cloud environment.

Possible target services include:

* Managed relational databases.
* Managed NoSQL databases.
* Cloud database virtual machines.
* Cloud data warehouses.

### 🖆 Cloud-to-Cloud Migration

Cloud-to-cloud migration moves databases between cloud providers or between different cloud database services.

Consider:

* Data export and import formats.
* Network transfer costs.
* Provider-specific database features.
* Encryption and identity integration.
* Replication support.
* Application connectivity.
* Operational differences.

# 🗁 Database Migration Assessment

### 🖆 Source Database Inventory

Before migration, collect information about the source database.

| Field | Description |
|---|---|
| Database name | Database identifier |
| Database engine | PostgreSQL, MySQL, SQL Server, etc. |
| Version | Database engine version |
| Database size | Total allocated or used storage |
| Table count | Number of tables |
| Record count | Approximate or exact row count |
| Indexes | Existing indexes |
| Extensions | Installed extensions |
| Stored procedures | Database routines |
| Triggers | Database triggers |
| Users and roles | Database identities |
| Connections | Application and client connections |
| Dependencies | Applications and external systems |

### 🖆 Workload Assessment

Analyze the source database workload.

Important metrics include:

* Transactions per second.
* Queries per second.
* Read/write ratio.
* Average query latency.
* Peak connections.
* CPU utilization.
* Memory utilization.
* Disk IOPS.
* Storage throughput.
* Lock contention.
* Replication lag.

A database should be sized using representative workload measurements rather than storage capacity alone.

### 🖆 Dependency Assessment

Identify all systems that interact with the database.

Examples:

* Web applications.
* Backend APIs.
* Background workers.
* Reporting systems.
* Business intelligence tools.
* ETL pipelines.
* Scheduled jobs.
* Database clients.
* Monitoring systems.
* Backup systems.

```mermaid
flowchart TD
    WEB[Web Application]
    API[Backend API]
    WORKER[Background Worker]
    REPORT[Reporting Service]
    DB[(Source Database)]

    WEB --> API
    API --> DB
    WORKER --> DB
    REPORT --> DB
```

### 🖆 Compatibility Assessment

Evaluate source and target compatibility.

Check:

* Database engine and version.
* Supported data types.
* SQL syntax.
* Character sets.
* Collations.
* Time zones.
* Extensions.
* Stored procedures.
* Triggers.
* Index types.
* Constraints.
* Authentication mechanisms.
* Maximum connection limits.

### 🖆 Migration Readiness

A database is ready for migration when:

* The source database is healthy.
* Backups are available and tested.
* Target capacity is provisioned.
* Compatibility issues are understood.
* Data transfer is feasible.
* Security requirements are defined.
* Applications can connect to the target.
* Cutover and rollback procedures are documented.

# 🗁 Schema Migration

### 🖆 Understanding Database Schema

A database schema defines the organization and structure of database objects.

It can include:

* Tables.
* Columns.
* Data types.
* Primary keys.
* Foreign keys.
* Unique constraints.
* Check constraints.
* Indexes.
* Views.
* Functions.
* Stored procedures.
* Triggers.

Schema migration creates or modifies these structures in the target database.

### 🖆 Schema Migration Workflow

```mermaid
flowchart TD
    SOURCE[Source Schema]
    EXTRACT[Extract Schema]
    CONVERT[Convert Unsupported Objects]
    REVIEW[Review Compatibility]
    CREATE[Create Target Schema]
    VALIDATE[Validate Schema]

    SOURCE --> EXTRACT
    EXTRACT --> CONVERT
    CONVERT --> REVIEW
    REVIEW --> CREATE
    CREATE --> VALIDATE
```

### 🖆 Example: PostgreSQL Schema

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    department_id BIGINT NOT NULL,
    full_name VARCHAR(200) NOT NULL,
    email VARCHAR(255) UNIQUE,
    salary NUMERIC(12, 2),
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_department
        FOREIGN KEY (department_id)
        REFERENCES departments(id)
);
```

The target schema should preserve the intended relationships, constraints, and data semantics.

### 🖆 Schema Conversion

For heterogeneous migrations, source objects may need conversion.

Examples:

| Source Feature | Migration Consideration |
|---|---|
| Auto-increment | Convert identity or sequence behavior |
| Boolean types | Verify target representation |
| Date/time | Verify time zone semantics |
| JSON | Check JSON data type support |
| Stored procedures | Rewrite incompatible procedural code |
| Sequences | Recreate and synchronize values |
| Indexes | Reevaluate supported index types |
| Functions | Convert database-specific syntax |

### 🖆 Schema Validation

Verify:

* All required tables exist.
* Column names and types are correct.
* Constraints are present.
* Indexes are created.
* Sequences are synchronized.
* Views return expected results.
* Functions execute correctly.
* Triggers behave as expected.

# 🗁 Data Migration

### 🖆 Full Data Migration

Full migration transfers the complete required dataset from the source database to the target.

Typical process:

1. Establish a consistent source snapshot.
2. Extract database data.
3. Transfer the extracted data.
4. Load data into the target.
5. Validate the loaded records.

Full migration is straightforward but can require significant time for large databases.

### 🖆 Incremental Data Migration

Incremental migration transfers only data changes made after an initial load.

It reduces repeated data transfer and is useful for large databases.

### 🖆 Change Data Capture

Change Data Capture (CDC) tracks database changes and transfers them to another system.

Common changes include:

* INSERT.
* UPDATE.
* DELETE.

```mermaid
flowchart LR
    SOURCE[(Source Database)]
    LOG[Transaction Log]
    CDC[CDC Process]
    TARGET[(Target Database)]

    SOURCE --> LOG
    LOG --> CDC
    CDC --> TARGET
```

CDC can use transaction logs, database change streams, or other supported mechanisms.

### 🖆 Full Load and CDC Workflow

```mermaid
flowchart TD
    START[Start Migration]
    SNAPSHOT[Capture Initial Snapshot]
    FULL[Load Existing Data]
    CDC[Capture Ongoing Changes]
    SYNC[Apply Changes to Target]
    CHECK{Lag Within Threshold?}
    FREEZE[Stop Source Writes]
    FINAL[Apply Final Changes]
    VALIDATE[Validate Target]
    CUTOVER[Switch Application]

    START --> SNAPSHOT
    SNAPSHOT --> FULL
    FULL --> CDC
    CDC --> SYNC
    SYNC --> CHECK
    CHECK -->|No| SYNC
    CHECK -->|Yes| FREEZE
    FREEZE --> FINAL
    FINAL --> VALIDATE
    VALIDATE --> CUTOVER
```

### 🖆 Data Consistency

Data consistency means that the target database contains the expected data and relationships.

Validation techniques include:

* Row counts.
* Aggregate comparisons.
* Primary key checks.
* Foreign key checks.
* Checksums.
* Sample record comparisons.
* Application-level tests.

For mutable databases, comparisons must account for changes occurring during migration.

# 🗁 Database Migration Strategies

### 🖆 Offline Migration

Offline migration temporarily stops application access or database writes during the migration.

Typical workflow:

1. Stop application writes.
2. Create a consistent backup or snapshot.
3. Transfer database data.
4. Restore the target database.
5. Validate data.
6. Update application connectivity.
7. Resume application operations.

Advantages:

* Simpler consistency model.
* Easier final validation.
* Fewer replication dependencies.

Limitations:

* Longer downtime.
* Potential business disruption.
* Large datasets may take considerable time to transfer.

### 🖆 Online Migration

Online migration keeps the source database operational while data is initially transferred and changes are continuously replicated.

Typical workflow:

1. Prepare the target database.
2. Perform the initial full load.
3. Enable change capture.
4. Apply ongoing changes.
5. Monitor replication lag.
6. Schedule final cutover.
7. Synchronize remaining changes.
8. Redirect applications.

Advantages:

* Lower planned downtime.
* Suitable for large databases.
* Continuous synchronization.

Limitations:

* More operational complexity.
* Requires replication monitoring.
* Schema changes may need coordination.
* Final cutover still requires controlled consistency handling.

### 🖆 Choosing a Migration Strategy

| Requirement | Suitable Approach |
|---|---|
| Small database with acceptable downtime | Offline migration |
| Large database with low downtime | Online migration |
| Same database engine | Homogeneous migration |
| Different database engines | Heterogeneous migration |
| Managed database destination | Native or provider-supported migration |
| Complex application dependencies | Phased migration with extensive validation |

# 🗁 Database Migration Tools

### 🖆 Native Database Tools

Database engines provide native backup, restore, and export utilities.

Examples:

| Database | Common Utilities |
|---|---|
| PostgreSQL | `pg_dump`, `pg_restore`, `pg_basebackup` |
| MySQL | `mysqldump`, MySQL Shell |
| SQL Server | Backup and Restore, BACPAC |
| Oracle | Data Pump |
| MongoDB | `mongodump`, `mongorestore` |

### 🖆 Cloud Migration Services

Cloud providers offer migration services for supported database engines.

Examples include:

* AWS Database Migration Service.
* Azure Database Migration Service.
* Google Cloud Database Migration Service.

Before choosing a service, verify supported source engines, target engines, versions, migration modes, and regional availability.

### 🖆 Migration Tool Selection

Consider:

* Source and target compatibility.
* Database size.
* Downtime requirements.
* CDC support.
* Schema conversion.
* Encryption.
* Monitoring.
* Error handling.
* Cost.
* Operational complexity.

# 🗁 PostgreSQL Migration Example

### 🖆 Source Database Backup

Create a logical backup using `pg_dump`.

```bash
pg_dump \
  -h source-db.example.com \
  -U migration_user \
  -d application_db \
  -Fc \
  -f application_db.dump
```

The custom archive format supports selective restoration through `pg_restore`.

### 🖆 Create Target Database

Connect to the target PostgreSQL server and create the destination database.

```sql
CREATE DATABASE application_db;
```

Create or configure the required database roles and permissions separately.

### 🖆 Restore Database

Restore the backup into the target database.

```bash
pg_restore \
  -h target-db.example.com \
  -U migration_user \
  -d application_db \
  --verbose \
  application_db.dump
```

Review restoration output and resolve any errors before proceeding.

### 🖆 Validate Database

Check table counts:

```sql
SELECT COUNT(*)
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE';
```

Check approximate table row counts:

```sql
SELECT
    schemaname,
    relname AS table_name,
    n_live_tup AS estimated_rows
FROM pg_stat_user_tables
ORDER BY relname;
```

`n_live_tup` is an estimate, not an exact count. Use exact `COUNT(*)` queries when exact record validation is required.

### 🖆 Validate Connectivity

Connect to the target database:

```bash
psql \
  -h target-db.example.com \
  -U application_user \
  -d application_db
```

Test a simple query:

```sql
SELECT
    current_database(),
    current_user,
    CURRENT_TIMESTAMP;
```

# 🗁 Database Performance and Target Sizing

### 🖆 Compute Resources

Evaluate:

* CPU requirements.
* Memory requirements.
* Connection concurrency.
* Query execution patterns.
* Transaction volume.
* Background maintenance workloads.

### 🖆 Storage Performance

Evaluate:

* Database size.
* Expected growth.
* Read/write IOPS.
* Storage throughput.
* Latency.
* Backup storage.
* Temporary storage requirements.

### 🖆 Connection Management

Database connection behavior may change when moving to a managed service.

Review:

* Maximum connections.
* Application connection pools.
* Connection timeouts.
* TLS configuration.
* Private network connectivity.
* Connection proxy requirements.

### 🖆 Query Performance

After migration, compare important queries against the source environment.

For PostgreSQL:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM employees
WHERE department_id = 10;
```

Check execution plans, indexes, buffer activity, and query latency.

A database migration is not complete from a performance perspective until critical workloads have been tested.

# 🗁 Security and Compliance

### 🖆 Data Encryption

Protect database data:

* In transit using TLS.
* At rest using supported storage encryption.
* In backups using encryption.
* During temporary transfer and staging.

### 🖆 Database Access Control

Review:

* Database users.
* Roles.
* Privileges.
* Administrative accounts.
* Application accounts.
* Network access policies.
* Secret management.

Use least privilege for migration accounts and application connections.

### 🖆 Sensitive Data Handling

Identify sensitive information before transferring data.

Consider:

* Personal information.
* Financial records.
* Authentication data.
* Customer information.
* Business-confidential records.

Apply applicable retention, residency, access, and audit requirements.

### 🖆 Audit and Monitoring

Configure monitoring for:

* Authentication failures.
* Privilege changes.
* Database configuration changes.
* Suspicious queries.
* Unusual access patterns.
* Replication failures.
* Backup failures.

# 🗁 Database Cutover and Rollback

### 🖆 Cutover Preparation

Before cutover:

* Confirm target database readiness.
* Verify backups.
* Check replication health.
* Review replication lag.
* Validate application compatibility.
* Confirm credentials.
* Test target connectivity.
* Obtain business approval.

### 🖆 Cutover Workflow

```mermaid
flowchart TD
    SOURCE[(Source Database)]
    TARGET[(Target Database)]
    SYNC[Final Synchronization]
    STOP[Stop Application Writes]
    VALIDATE[Final Data Validation]
    SWITCH[Update Application Connection]
    TEST[Test Application]
    SUCCESS[Production on Target]

    SOURCE --> SYNC
    TARGET --> SYNC
    SYNC --> STOP
    STOP --> VALIDATE
    VALIDATE --> SWITCH
    SWITCH --> TEST
    TEST --> SUCCESS
```

The exact order of stopping writes and final synchronization depends on the migration mechanism. The key requirement is to prevent unreplicated source changes from being lost during cutover.

### 🖆 Rollback Planning

A rollback strategy should define:

* Conditions that trigger rollback.
* Maximum acceptable outage.
* Source database preservation.
* Target database write behavior.
* Application connection reversal.
* DNS or routing changes.
* Data reconciliation.
* Business approval.

If the target database accepts production writes after cutover, switching back to the source without reconciling those writes can cause data loss or divergence.

### 🖆 Rollback Decision Criteria

Examples:

* Critical application transactions fail.
* Data integrity validation fails.
* Database performance is unacceptable.
* Required integrations cannot connect.
* Security controls are not functioning.
* Replication or recovery requirements are not met.

# 🗁 Post-Migration Validation

### 🖆 Structural Validation

Verify:

* Tables.
* Columns.
* Data types.
* Indexes.
* Constraints.
* Views.
* Functions.
* Stored procedures.
* Triggers.

### 🖆 Data Validation

Verify:

* Table row counts.
* Critical record values.
* Aggregate totals.
* Foreign key relationships.
* Nullability.
* Unique constraints.
* Transaction consistency.

### 🖆 Application Validation

Test:

* Application connectivity.
* Authentication.
* Read operations.
* Write operations.
* Transaction processing.
* Reporting.
* Background jobs.
* Integrations.

### 🖆 Operational Validation

Confirm:

* Monitoring is active.
* Backups are successful.
* Alerts are configured.
* Database maintenance is scheduled.
* Access permissions are correct.
* Performance is acceptable.
* Recovery procedures are documented.

# 🗁 Common Database Migration Challenges

### 🖆 Data Type Incompatibility

Different database engines may represent the same logical data differently.

Solution:

* Map source and target data types.
* Test boundary values.
* Verify precision and scale.
* Check date and time behavior.
* Validate character encoding.

### 🖆 Long Migration Duration

Large databases can take significant time to transfer.

Solution:

* Estimate data volume.
* Measure available bandwidth.
* Use parallel transfer where supported.
* Use incremental synchronization.
* Consider physical transfer services for very large datasets.

### 🖆 Replication Lag

Replication lag occurs when the target database falls behind the source.

Solution:

* Monitor lag continuously.
* Check network throughput.
* Review target write capacity.
* Investigate slow transactions.
* Reduce unnecessary source write activity before cutover.

### 🖆 Application Compatibility

Applications may depend on database-specific behavior.

Solution:

* Review SQL queries.
* Test stored procedures.
* Validate driver versions.
* Check transaction behavior.
* Test connection pooling.
* Perform application regression testing.

### 🖆 Data Integrity Problems

Migration can expose missing records, duplicate records, or conversion errors.

Solution:

* Validate row counts.
* Compare aggregates.
* Check constraints.
* Verify critical records.
* Review migration logs.
* Reconcile failed records.

# 🗁 Practical Labs

### 🖆 Lab: Database Migration Assessment

Select a sample database and document:

* Database engine.
* Version.
* Size.
* Table count.
* Indexes.
* Extensions.
* Stored procedures.
* Application dependencies.
* Target database platform.
* Compatibility concerns.

### 🖆 Lab: PostgreSQL Backup and Restore

1. Create a sample PostgreSQL database.
2. Create tables and insert sample records.
3. Export the database using `pg_dump`.
4. Create a target database.
5. Restore the archive using `pg_restore`.
6. Compare table structures and data.
7. Test application connectivity.

### 🖆 Lab: Design an Online Migration

Design a migration workflow using:

* Initial full load.
* Change Data Capture.
* Replication monitoring.
* Final synchronization.
* Application cutover.
* Data validation.

Document the conditions that allow cutover to proceed.

### 🖆 Lab: Database Migration Validation

Create a validation script that checks:

* Required tables.
* Record counts.
* Aggregate totals.
* Primary keys.
* Foreign keys.
* Application connectivity.

### 🖆 Lab: Rollback Planning

Create a rollback plan for a production database migration.

Include failure criteria, source preservation, write consistency, connection reversal, and data reconciliation.

# 🗁 Best Practices

* Inventory the source database before migration.
* Understand application and database dependencies.
* Check compatibility before selecting a target platform.
* Choose an appropriate homogeneous or heterogeneous strategy.
* Test schema conversion before production migration.
* Validate backups and recovery procedures.
* Encrypt data during transfer and storage.
* Use incremental replication when low downtime is required.
* Monitor replication lag and migration errors.
* Validate data integrity using multiple techniques.
* Test application behavior against the target database.
* Define cutover and rollback criteria in advance.
* Monitor database performance after migration.
* Keep the source database available until migration acceptance.
* Document the final database architecture and operational procedures.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is database migration?
2. What is the difference between homogeneous and heterogeneous migration?
3. Why is schema compatibility important?
4. What is Change Data Capture?
5. How does online migration reduce downtime?
6. What is the purpose of a full data load?
7. Why must replication lag be monitored?
8. What techniques can be used to validate migrated data?
9. Why can application compatibility become a migration challenge?
10. What should a database rollback strategy consider?

### 🖆 Practical Assignment

Plan a migration of an on-premises PostgreSQL database to a managed cloud PostgreSQL service.

Your project must include:

* Source database inventory.
* Target database design.
* Schema compatibility assessment.
* Data migration strategy.
* Backup and recovery plan.
* Network and security design.
* Initial data load.
* Incremental synchronization.
* Replication monitoring.
* Cutover procedure.
* Rollback strategy.
* Data integrity validation.
* Application testing.
* Post-migration performance monitoring.

Use Mermaid diagrams for all architecture and process diagrams.

# 🗁 Summary

Database migration moves database structures and data from a source environment to a target environment.

It can be homogeneous or heterogeneous, offline or online, and may use full data loads, incremental transfers, or Change Data Capture.

A successful database migration requires compatibility assessment, schema conversion, data consistency, security, application testing, controlled cutover, and a reliable rollback strategy.

The target database must preserve the correctness of business data while meeting application performance, availability, and operational requirements.
