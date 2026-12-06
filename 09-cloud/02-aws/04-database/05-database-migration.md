# AWS Database Migration

Database migration is the process of moving data, database schemas, and database workloads from one database environment to another.

In AWS, database migration commonly involves moving databases from on-premises infrastructure or other cloud providers to AWS database services such as:

* Amazon RDS
* Amazon Aurora
* Amazon DynamoDB
* Amazon Redshift

AWS provides several services and tools to support database migration, including AWS Database Migration Service (AWS DMS), AWS Schema Conversion Tool (AWS SCT), and native database utilities.

Database migration requires careful planning to maintain data integrity, minimize downtime, preserve application compatibility, and control migration costs.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What database migration is and why organizations perform it.
* Different database migration strategies.
* AWS Database Migration Service (AWS DMS).
* AWS Schema Conversion Tool (AWS SCT).
* Homogeneous and heterogeneous migrations.
* Full-load and change data capture (CDC) migration.
* Database migration planning and execution.
* Data validation and migration monitoring.
* Common migration challenges and troubleshooting techniques.

# 🗁 Database Migration Fundamentals

### 🖆 What Is Database Migration?

Database migration is the process of transferring a database from a source environment to a target environment.

A migration may involve:

* Moving database records.
* Converting database schemas.
* Changing database engines.
* Moving database workloads to AWS.
* Changing database versions.
* Consolidating multiple databases.
* Modernizing legacy database architectures.

Example:

```mermaid
flowchart LR
    A[On-Premises Database] --> B[Migration Process]
    B --> C[AWS Database]
    C --> D[Application]
```

An organization may migrate a self-managed MySQL database to Amazon RDS for MySQL to reduce database administration responsibilities.

### 🖆 Why Migrate Databases?

Organizations migrate databases for several reasons:

* **Scalability:** Increase database capacity as application workloads grow.
* **Availability:** Improve resilience through managed database infrastructure.
* **Cost optimization:** Reduce infrastructure and operational expenses.
* **Modernization:** Move from legacy database systems to modern database platforms.
* **Performance:** Improve database performance through suitable AWS infrastructure.
* **Operational efficiency:** Reduce the work required to maintain database servers.
* **Disaster recovery:** Improve backup and recovery capabilities.
* **Cloud adoption:** Move workloads from on-premises environments to AWS.

### 🖆 Database Migration Components

A typical migration includes the following components:

| Component | Description |
|---|---|
| Source database | The database from which data is migrated |
| Target database | The destination database |
| Schema | Database structure, including tables, indexes, and constraints |
| Migration tool | Software or service responsible for transferring data |
| Replication | Process of continuously transferring source changes |
| Validation | Process of verifying migrated data |
| Cutover | Switching application workloads to the target database |

### 🖆 Database Migration Lifecycle

A database migration typically follows these stages:

```mermaid
flowchart TD
    A[Assessment] --> B[Planning]
    B --> C[Target Preparation]
    C --> D[Schema Conversion]
    D --> E[Initial Data Load]
    E --> F[Change Replication]
    F --> G[Data Validation]
    G --> H[Application Cutover]
    H --> I[Post-Migration Monitoring]
```

Each stage should have defined success criteria and a recovery plan.

# 🗁 Database Migration Strategies

### 🖆 Homogeneous Migration

A homogeneous migration moves a database between environments while retaining the same database engine.

Examples:

* MySQL to MySQL.
* PostgreSQL to PostgreSQL.
* Oracle to Oracle.
* SQL Server to SQL Server.

```mermaid
flowchart LR
    A[Source MySQL] --> B[Migration]
    B --> C[Amazon RDS for MySQL]
```

Homogeneous migrations generally require less schema conversion because the source and target use the same database engine.

However, differences in database versions, extensions, configuration, and infrastructure can still require changes.

### 🖆 Heterogeneous Migration

A heterogeneous migration moves data between different database engines.

Examples:

* Oracle to PostgreSQL.
* SQL Server to Amazon Aurora PostgreSQL-Compatible.
* Oracle to Amazon RDS for MySQL.
* Relational database to a NoSQL database.

```mermaid
flowchart LR
    A[Oracle Database] --> B[Schema Conversion]
    B --> C[Data Migration]
    C --> D[Amazon Aurora PostgreSQL]
```

Heterogeneous migrations usually require additional work because database engines may differ in:

* SQL syntax.
* Data types.
* Stored procedures.
* Functions.
* Triggers.
* Indexing mechanisms.
* Transaction behavior.
* Application integration.

### 🖆 Full Migration

A full migration moves the database workload to the target environment and eventually stops using the source database.

The process generally includes:

1. Preparing the target database.
2. Migrating the schema.
3. Loading existing data.
4. Applying changes that occur during migration.
5. Validating the target.
6. Redirecting application traffic.
7. Retiring the source when appropriate.

### 🖆 Minimal-Downtime Migration

A minimal-downtime migration reduces application interruption by continuously replicating source database changes to the target.

The source database remains operational during the initial data transfer.

At cutover:

1. Stop or restrict application writes to the source.
2. Allow pending changes to replicate.
3. Validate replication completion.
4. Redirect application connections to the target.
5. Resume application writes.

Minimal downtime does not necessarily mean zero downtime. The final cutover still requires careful coordination.

### 🖆 Offline Migration

An offline migration temporarily stops application writes while the database is transferred.

Typical process:

1. Stop application writes.
2. Create a database export or backup.
3. Transfer the data.
4. Restore the database on the target.
5. Validate the target.
6. Update application connections.
7. Resume application operations.

Offline migration is simpler in some environments but may require significant downtime.

# 🗁 AWS Database Migration Service

### 🖆 What Is AWS DMS?

AWS Database Migration Service (AWS DMS) is a managed AWS service that helps migrate databases and replicate data between supported database endpoints.

AWS DMS supports migrations involving various relational databases, data warehouses, and other supported data stores.

Common use cases include:

* On-premises database migration to AWS.
* Database migration between AWS services.
* Homogeneous database migration.
* Heterogeneous database migration when schema conversion is handled separately.
* Continuous data replication.
* Database consolidation.
* Data replication for analytics and disaster recovery.

AWS DMS can perform an initial full load and then capture ongoing source changes using Change Data Capture (CDC), when supported by the source and target configuration.

### 🖆 AWS DMS Architecture

A typical AWS DMS architecture contains:

* Source database.
* Target database.
* Replication instance or supported serverless replication resources.
* Source endpoint.
* Target endpoint.
* Replication task.

```mermaid
flowchart TD
    A[Source Database] --> B[Source Endpoint]
    B --> C[AWS DMS]
    C --> D[Target Endpoint]
    D --> E[Target Database]
    C --> F[CloudWatch Monitoring]
```

The replication resources connect to the source and target databases and execute configured migration tasks.

### 🖆 AWS DMS Components

| Component | Description |
|---|---|
| Source endpoint | Connection configuration for the source database |
| Target endpoint | Connection configuration for the destination |
| Replication instance | Compute resources used for replication |
| Replication task | Defines how data is transferred |
| Table mappings | Defines which schemas and tables are included or excluded |
| CDC | Captures and transfers ongoing source changes |
| CloudWatch | Provides monitoring and logging integration |

AWS DMS also supports serverless replication configurations for suitable migration scenarios, where AWS manages the replication capacity.

### 🖆 AWS DMS Replication Instance

A replication instance provides the compute resources used by AWS DMS to execute replication tasks.

Its responsibilities include:

* Connecting to source databases.
* Connecting to target databases.
* Reading source data.
* Transforming or converting supported data representations.
* Transferring data to targets.
* Managing replication task execution.

Choose replication capacity based on:

* Database size.
* Transaction volume.
* Number of tables.
* Change rate.
* Network throughput.
* Migration duration requirements.

### 🖆 AWS DMS Endpoints

An endpoint contains the connection information needed to access a database.

A source endpoint identifies where the data comes from.

A target endpoint identifies where the data will be written.

Endpoint configuration typically includes:

* Database engine.
* Server hostname.
* Port.
* Database name.
* Authentication credentials.
* SSL settings.
* Additional engine-specific connection attributes.

Credentials should be managed securely rather than embedded in application code or exposed in configuration files.

### 🖆 AWS DMS Replication Tasks

A replication task defines how data moves from a source endpoint to a target endpoint.

Common migration task types include:

| Task Type | Description |
|---|---|
| Migrate existing data | Performs an initial full data load |
| Replicate ongoing changes | Captures and applies source changes |
| Migrate existing data and replicate changes | Performs full load followed by CDC |

A task can also include table mappings, transformation rules, and other migration settings.

# 🗁 AWS Schema Conversion Tool

### 🖆 What Is AWS SCT?

AWS Schema Conversion Tool (AWS SCT) helps convert database schemas and code objects from one database engine to another.

It is especially useful for heterogeneous database migrations.

For example, an organization migrating Oracle to PostgreSQL may need to convert:

* Tables.
* Data types.
* Indexes.
* Views.
* Stored procedures.
* Functions.
* Sequences.
* Database-specific SQL code.

AWS SCT analyzes the source schema and identifies objects that can be converted automatically and objects that require manual modification.

AWS SCT is a distinct tool from AWS DMS. Schema conversion and data migration are separate activities, although they are often used together.

### 🖆 AWS SCT Workflow

```mermaid
flowchart TD
    A[Source Database] --> B[AWS SCT]
    B --> C[Schema Assessment]
    C --> D[Schema Conversion]
    D --> E[Target Database Schema]
    E --> F[AWS DMS]
    F --> G[Target Data]
```

### 🖆 Schema Conversion Assessment

An assessment identifies:

* Automatically convertible objects.
* Objects requiring manual changes.
* Unsupported database features.
* Differences between source and target engines.
* Estimated conversion effort.

The assessment helps migration teams understand the complexity of a heterogeneous migration before implementation.

### 🖆 Schema Conversion Challenges

Common conversion challenges include:

* Unsupported data types.
* Different SQL syntax.
* Database-specific functions.
* Stored procedure incompatibilities.
* Trigger behavior differences.
* Different transaction semantics.
* Different indexing capabilities.
* Application dependencies on vendor-specific SQL.

AWS SCT can assist with conversion, but application testing and manual review remain necessary.

# 🗁 Full Load and Change Data Capture

### 🖆 Full Load

Full load transfers existing records from the source database to the target database.

For example, a source table may contain several million records.

AWS DMS reads the existing records and loads them into the target table.

```mermaid
flowchart LR
    A[Source Table] --> B[Full Load]
    B --> C[Target Table]
```

Full-load performance depends on:

* Source database capacity.
* Target database capacity.
* Network bandwidth.
* Table size.
* Number of tables.
* Replication resource capacity.
* Database configuration.

### 🖆 Change Data Capture (CDC)

Change Data Capture identifies changes made to the source database and transfers them to the target.

Common database changes include:

* INSERT
* UPDATE
* DELETE

CDC helps keep the target database synchronized while the source remains operational.

```mermaid
flowchart TD
    A[Application] --> B[Source Database]
    B --> C[Transaction Logs]
    C --> D[AWS DMS CDC]
    D --> E[Target Database]
```

AWS DMS uses database-specific mechanisms to capture changes. These mechanisms may involve transaction logs, binary logs, or other supported change sources.

### 🖆 Full Load and CDC Together

This migration approach is useful when minimizing downtime is important.

```mermaid
sequenceDiagram
    participant S as Source Database
    participant D as AWS DMS
    participant T as Target Database

    D->>S: Read existing data
    S-->>D: Existing records
    D->>T: Load existing data
    S->>D: Capture ongoing changes
    D->>T: Apply changes
    Note over S,T: Target remains synchronized
    S->>S: Stop application writes
    D->>T: Apply remaining changes
    Note over T: Validate and cut over
```

The exact ordering and consistency guarantees depend on the source engine, task configuration, and migration design.

### 🖆 CDC Considerations

Before enabling CDC:

* Verify source database log configuration.
* Ensure required replication permissions exist.
* Confirm sufficient transaction-log retention.
* Monitor replication latency.
* Check target write capacity.
* Validate supported source and target configurations.

If the source transaction logs are unavailable before AWS DMS reads them, replication may fail or require recovery procedures.

# 🗁 Planning a Database Migration

### 🖆 Database Assessment

Before migrating, understand the source database.

Collect information about:

* Database engine and version.
* Database size.
* Number of tables.
* Indexes and constraints.
* Stored procedures and functions.
* Transaction volume.
* Peak workload.
* Application dependencies.
* Network requirements.
* Backup and recovery requirements.

This information helps determine the appropriate AWS target and migration approach.

### 🖆 Choosing a Target Database

Select the AWS database service based on application requirements.

| Requirement | Possible AWS Target |
|---|---|
| Managed MySQL database | Amazon RDS for MySQL |
| Managed PostgreSQL database | Amazon RDS for PostgreSQL |
| High-performance PostgreSQL-compatible database | Amazon Aurora PostgreSQL-Compatible |
| Managed MySQL-compatible database | Amazon Aurora MySQL-Compatible |
| Key-value and document database | Amazon DynamoDB |
| Data warehouse | Amazon Redshift |

A database migration should not automatically change the database engine. Select the target based on data model, application compatibility, performance, operational requirements, and cost.

### 🖆 Migration Assessment Checklist

Before starting the migration, confirm:

* Source database connectivity.
* Target database availability.
* Network connectivity between migration resources and databases.
* Required database permissions.
* Compatible engine versions.
* Schema conversion requirements.
* Migration task configuration.
* Backup availability.
* Data validation approach.
* Cutover procedure.
* Rollback strategy.

### 🖆 Migration Network Architecture

The migration infrastructure must be able to reach both source and target databases.

For example:

```mermaid
flowchart TD
    A[On-Premises Network] --> B[VPN or Direct Connect]
    B --> C[AWS VPC]
    C --> D[AWS DMS]
    D --> E[Source Database]
    D --> F[Target RDS Database]
```

Possible connectivity options include:

* AWS Site-to-Site VPN.
* AWS Direct Connect.
* VPC peering for suitable VPC-to-VPC architectures.
* Private connectivity through supported network configurations.

Configure routing, DNS, network access controls, and security groups appropriately.

### 🖆 Database Migration Permissions

AWS DMS requires permissions to read source data and write target data.

Depending on the database engine, permissions may include:

* Database connection permissions.
* Table read permissions.
* Change-log access.
* Replication-related privileges.
* Target table write permissions.
* Schema creation permissions when applicable.

Use dedicated migration accounts with the minimum permissions required.

# 🗁 Performing a Database Migration with AWS DMS

### 🖆 Step: Prepare the Source Database

Prepare the source database before configuring AWS DMS.

Tasks include:

1. Verify the database engine and version.
2. Confirm source database availability.
3. Configure required replication or logging settings.
4. Create a migration user.
5. Grant required permissions.
6. Verify network access.
7. Confirm sufficient transaction-log retention for CDC.

The exact preparation steps depend on the source database engine.

### 🖆 Step: Create the Target Database

Create the destination database using the appropriate AWS service.

For example, to migrate MySQL to Amazon RDS for MySQL:

1. Open the Amazon RDS console.
2. Select Create database.
3. Choose MySQL.
4. Select the required engine version.
5. Configure the DB instance.
6. Configure storage.
7. Select the VPC and subnet group.
8. Configure security groups.
9. Configure authentication.
10. Create the database.

For production environments, review availability, backup, encryption, and monitoring settings.

### 🖆 Step: Create a DMS Replication Resource

Open AWS Database Migration Service.

Create a replication resource using an appropriate supported option:

* Provisioned replication instance.
* DMS Serverless replication.

For a provisioned instance, configure:

* Replication instance identifier.
* Instance class.
* Allocated storage where applicable.
* VPC.
* Subnet group.
* Availability Zone settings.
* Security groups.
* Encryption settings.

Wait until the replication resource is ready.

### 🖆 Step: Create the Source Endpoint

Create an endpoint for the source database.

Configure:

* Endpoint identifier.
* Source engine type.
* Server name.
* Port.
* Database name.
* Username.
* Password.
* SSL settings where applicable.

Use the correct network address and credentials.

### 🖆 Step: Create the Target Endpoint

Create another endpoint for the target database.

Configure:

* Endpoint identifier.
* Target engine type.
* Target hostname.
* Port.
* Database name.
* Username.
* Password.
* SSL settings where applicable.

The target database must be accessible from the DMS replication resources.

### 🖆 Step: Test Endpoint Connectivity

Use the endpoint connection testing functionality in AWS DMS.

Verify that:

* The source endpoint can connect.
* The target endpoint can connect.
* Network routes are correct.
* Security groups permit the required traffic.
* Database credentials are valid.
* Required database permissions exist.

Resolve connectivity issues before creating the migration task.

### 🖆 Step: Create a Replication Task

Create a replication task and select:

* Replication resource.
* Source endpoint.
* Target endpoint.
* Migration type.
* Task identifier.

Configure table mappings to select the schemas and tables to migrate.

For example, a table mapping can include all tables from a specific schema or selected tables only.

### 🖆 Step: Configure Task Settings

Review task settings such as:

* Full-load behavior.
* Target table preparation mode.
* Error handling.
* Logging.
* Control tables.
* Validation options.
* Batch processing.
* CDC settings.

Choose settings according to the source and target database requirements.

Be careful with target table preparation options. Some modes can delete or recreate existing target tables.

### 🖆 Step: Start the Migration Task

Start the replication task.

Monitor its progress through the AWS DMS console.

Check:

* Full-load progress.
* Table state.
* Records loaded.
* Table errors.
* CDC latency.
* Replication throughput.
* CloudWatch logs.

Do not assume that a task reporting a successful state means every business-level data validation requirement has been satisfied.

### 🖆 Step: Validate Migrated Data

Validate the target database before cutover.

Check:

* Table counts.
* Record counts.
* Important column values.
* Data types.
* Null values.
* Primary keys.
* Foreign keys.
* Indexes.
* Stored procedures and functions.
* Application queries.
* Business-critical calculations.

AWS DMS provides data validation capabilities for supported migration configurations. Additional application-level validation may still be necessary.

### 🖆 Step: Perform Cutover

When the target is ready:

1. Announce the migration window.
2. Stop or restrict source database writes.
3. Wait for outstanding changes to replicate.
4. Confirm CDC latency has reached an acceptable cutover state.
5. Perform final validation.
6. Update application database configuration.
7. Deploy or restart application components as required.
8. Verify application functionality.
9. Monitor the target database.
10. Keep the source available according to the rollback plan.

### 🖆 Step: Complete the Migration

After successful cutover:

* Monitor application performance.
* Review database errors.
* Confirm backup operations.
* Verify monitoring alarms.
* Check database resource utilization.
* Review migration logs.
* Retain or decommission the source according to the approved plan.

Do not delete the source database immediately after cutover unless the rollback and retention requirements have been satisfied.

# 🗁 Data Validation and Consistency

### 🖆 Why Data Validation Matters

A migration may transfer data successfully while still producing incorrect application behavior.

Potential problems include:

* Missing records.
* Duplicate records.
* Incorrect data types.
* Truncated values.
* Incorrect character encoding.
* Missing indexes.
* Different date or time interpretations.
* Incompatible SQL behavior.

Validation verifies that the target database contains the expected information and supports the application's required operations.

### 🖆 Row Count Validation

Compare source and target table counts.

Example SQL:

```sql
SELECT COUNT(*) FROM users;
```

Run the query against both databases and compare the results.

Matching counts are useful but do not prove that the underlying records are identical.

### 🖆 Data Sampling

Compare selected records between the source and target.

Choose records that cover:

* Typical values.
* Large values.
* Null values.
* Boundary conditions.
* Special characters.
* Recently updated records.

### 🖆 Checksum Validation

Checksums can help detect data differences between source and target datasets.

A validation process may calculate hashes over normalized records or selected columns.

Ensure both sides use consistent serialization, ordering, character encoding, and data normalization rules.

### 🖆 Referential Integrity

For relational databases, verify relationships between tables.

Check:

* Primary key uniqueness.
* Foreign key relationships.
* Missing parent records.
* Orphaned child records.
* Required constraints.

Some migration configurations may require constraints to be created or enabled separately.

### 🖆 Application-Level Validation

Test the application against the target database.

Verify:

* Authentication.
* CRUD operations.
* Transactions.
* Reports.
* Search functionality.
* Background jobs.
* Stored procedures.
* Business rules.
* API responses.

Application-level testing is essential because a structurally valid database may still behave differently from the source.

# 🗁 Migration Cutover and Rollback

### 🖆 Cutover Planning

Cutover is the process of switching application workloads from the source database to the target database.

A cutover plan should define:

* Migration completion criteria.
* Allowed replication lag.
* Application maintenance window.
* Final synchronization procedure.
* Connection configuration changes.
* Validation checks.
* Responsible team members.
* Communication process.
* Rollback conditions.

### 🖆 Rollback Planning

A rollback plan defines how to restore application operations if the target database does not perform as expected.

Before cutover, determine:

* Whether the source database remains available.
* Whether source writes will be disabled.
* How application connections will be redirected.
* How writes made after cutover will be handled.
* Whether reverse replication is possible and configured.
* How data divergence will be resolved.

Simply changing the application connection string back to the source may cause data loss if new writes have already occurred on the target.

A safe rollback strategy must account for changes made after cutover.

### 🖆 Post-Cutover Verification

After switching to the target database:

1. Verify database connectivity.
2. Check application health.
3. Test critical business workflows.
4. Monitor error rates.
5. Check query latency.
6. Review database resource utilization.
7. Verify background jobs.
8. Confirm backup and recovery configuration.
9. Document migration completion.

# 🗁 AWS Database Migration Best Practices

### 🖆 Planning Best Practices

* Assess the source database before choosing a target.
* Document application dependencies.
* Estimate data volume and change rate.
* Select an appropriate migration strategy.
* Test the migration using representative data.
* Establish clear cutover criteria.
* Prepare a rollback strategy.
* Schedule migration activities with relevant stakeholders.

### 🖆 Performance Best Practices

* Select appropriate DMS replication capacity.
* Monitor source and target database performance.
* Ensure sufficient network bandwidth.
* Avoid unnecessary migration of unused tables.
* Review full-load parallelism settings.
* Monitor CDC latency.
* Prevent the target database from becoming overloaded.
* Run performance tests before cutover.

### 🖆 Security Best Practices

* Use dedicated migration accounts.
* Apply least-privilege database permissions.
* Protect credentials.
* Use encryption in transit.
* Enable encryption at rest where required.
* Restrict DMS network access.
* Review IAM permissions.
* Audit migration activity.

### 🖆 Operational Best Practices

* Enable appropriate DMS logging.
* Monitor replication tasks.
* Configure CloudWatch alarms.
* Validate migrated data.
* Keep source backups.
* Document migration settings.
* Test recovery procedures.
* Retain migration logs for the required period.

# 🗁 Troubleshooting Database Migration

### 🖆 Endpoint Connection Failure

**Possible causes:**

* Incorrect hostname.
* Incorrect port.
* Invalid credentials.
* Incorrect security group rules.
* Missing network routes.
* DNS resolution problems.
* SSL configuration errors.

**Troubleshooting:**

1. Verify the endpoint hostname and port.
2. Check the database status.
3. Test network connectivity from the replication environment.
4. Review security group rules.
5. Verify database credentials.
6. Check SSL configuration.
7. Review endpoint connection logs.

### 🖆 Full Load Failure

**Possible causes:**

* Insufficient target capacity.
* Missing database permissions.
* Unsupported data types.
* Table mapping errors.
* Network interruptions.
* Source database resource constraints.

**Troubleshooting:**

1. Inspect the failed table status.
2. Review DMS task logs.
3. Check database permissions.
4. Verify target table structure.
5. Review source and target resource utilization.
6. Correct table mapping or conversion issues.
7. Restart or reload affected tables according to the recovery plan.

### 🖆 High CDC Latency

**Possible causes:**

* High source transaction volume.
* Slow target database writes.
* Insufficient replication capacity.
* Network bottlenecks.
* Large transactions.
* Source log access delays.

**Troubleshooting:**

1. Monitor source and target CDC latency metrics.
2. Review replication resource utilization.
3. Check source transaction-log availability.
4. Inspect target database write performance.
5. Review network throughput.
6. Adjust replication capacity or task configuration when appropriate.

### 🖆 Schema Conversion Errors

**Possible causes:**

* Unsupported source features.
* Incompatible data types.
* Database-specific SQL.
* Unsupported stored procedures.
* Different constraint behavior.

**Troubleshooting:**

1. Review the schema assessment report.
2. Identify unsupported objects.
3. Modify incompatible schema definitions.
4. Convert unsupported SQL manually.
5. Test converted objects.
6. Validate application compatibility.

### 🖆 Data Mismatch

**Possible causes:**

* Incomplete migration.
* Incorrect table mappings.
* Unsupported data types.
* Character encoding differences.
* Ongoing source changes.
* Incorrect transformation rules.

**Troubleshooting:**

1. Compare source and target row counts.
2. Identify affected tables.
3. Compare representative records.
4. Review DMS table statistics.
5. Inspect migration logs.
6. Check CDC completion.
7. Correct the migration configuration and repeat the required validation.

# 🗁 Practical Exercises

### 🖆 Exercise: Assess a Source Database

**Objective:** Understand the requirements of a database migration.

Tasks:

1. Identify the source database engine.
2. Record its version.
3. Measure database size.
4. List schemas and tables.
5. Identify stored procedures and functions.
6. Review indexes and constraints.
7. Estimate transaction volume.
8. Document application dependencies.

**Expected Result:** A source database assessment that can be used to select an AWS target and migration strategy.

### 🖆 Exercise: Create a DMS Replication Resource

**Objective:** Prepare AWS DMS for database migration.

Tasks:

1. Open AWS Database Migration Service.
2. Create a replication resource.
3. Select a suitable capacity configuration.
4. Configure the VPC and subnet group.
5. Attach appropriate security groups.
6. Review encryption settings.
7. Wait for the resource to become available.

**Expected Result:** A ready DMS replication resource.

### 🖆 Exercise: Configure Migration Endpoints

**Objective:** Connect AWS DMS to source and target databases.

Tasks:

1. Create a source endpoint.
2. Create a target endpoint.
3. Configure connection details.
4. Provide the required database credentials.
5. Configure SSL where appropriate.
6. Test both endpoint connections.
7. Resolve any connectivity issues.

**Expected Result:** AWS DMS can connect to both databases.

### 🖆 Exercise: Perform a Full-Load Migration

**Objective:** Transfer existing database records.

Tasks:

1. Create a migration task.
2. Select the source and target endpoints.
3. Choose the full-load migration type.
4. Configure table mappings.
5. Review target table preparation settings.
6. Start the migration.
7. Monitor table-level progress.
8. Validate the migrated records.

**Expected Result:** Selected source tables are migrated to the target database.

### 🖆 Exercise: Perform Full Load and CDC

**Objective:** Understand minimal-downtime migration.

Tasks:

1. Prepare a source database for CDC.
2. Configure the DMS source endpoint.
3. Create a full-load-and-CDC task.
4. Start the task.
5. Insert a record into the source database.
6. Update an existing record.
7. Delete a test record.
8. Verify the changes on the target.
9. Monitor CDC latency.

**Expected Result:** Existing data and supported ongoing changes are replicated to the target.

### 🖆 Exercise: Plan a Migration Cutover

**Objective:** Prepare a controlled application migration.

Tasks:

1. Define the migration completion criteria.
2. Establish an acceptable replication-lag threshold.
3. Plan the application write freeze.
4. Define final synchronization steps.
5. Prepare application connection changes.
6. Define validation checks.
7. Document rollback conditions.
8. Perform a test cutover in a non-production environment.

**Expected Result:** A documented and tested cutover procedure.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is database migration?
2. What is the difference between homogeneous and heterogeneous migration?
3. What is AWS Database Migration Service?
4. What is the purpose of an AWS DMS replication resource?
5. What is an AWS DMS endpoint?
6. What is a replication task?
7. What is AWS Schema Conversion Tool?
8. When is schema conversion required?
9. What is the difference between full load and CDC?
10. Why is CDC useful for minimal-downtime migrations?
11. What is the purpose of table mappings?
12. Why should database permissions be reviewed before migration?
13. What is database validation?
14. Why are matching row counts insufficient to prove data correctness?
15. What is a migration cutover?
16. Why is a rollback plan important?
17. What can cause high CDC latency?
18. How can network connectivity affect migration?
19. What should be monitored during a migration?
20. What checks should be completed before decommissioning the source database?

### 🖆 Practical Knowledge Check

An organization operates an on-premises PostgreSQL database and wants to migrate it to Amazon RDS for PostgreSQL with minimal downtime.

Prepare a migration plan covering:

* Source database assessment.
* Target database configuration.
* Network connectivity.
* DMS replication resources.
* Source and target endpoints.
* Full-load migration.
* Change Data Capture.
* Data validation.
* Application cutover.
* Rollback strategy.
* Post-migration monitoring.

Explain how you would verify that the target database is ready before redirecting production application traffic.

# 🗁 Summary

Database migration is the process of transferring database workloads and data from one environment to another.

Key concepts:

* Homogeneous migration retains the same database engine.
* Heterogeneous migration changes the database engine.
* AWS DMS transfers data and supports ongoing replication for supported configurations.
* AWS SCT helps convert database schemas and code objects.
* Full load transfers existing data.
* CDC captures and applies ongoing source changes.
* Data validation verifies migration correctness.
* Cutover redirects application workloads to the target.
* Rollback planning helps manage migration failures.
* Monitoring and testing are essential throughout the migration lifecycle.

A successful AWS database migration requires more than transferring records. It requires schema compatibility, application testing, data validation, operational planning, and a controlled transition to the target environment.
