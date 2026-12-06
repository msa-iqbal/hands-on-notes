# Migrate Database

Database migration is the process of moving database structures, records, indexes, constraints, and related database objects from one database environment to another.

A migration may involve:

* Moving a database between servers.
* Migrating between database engines.
* Upgrading to a newer database version.
* Moving from on-premises infrastructure to cloud hosting.
* Splitting or consolidating databases.
* Changing schemas or data models.
* Replacing a legacy database with a modern platform.

A successful migration requires more than exporting and importing records. It must preserve data integrity, application compatibility, security, and operational availability.

This guide covers practical database migration planning and implementation, including PostgreSQL, MySQL, MongoDB, SQLite, validation, application cutover, and rollback strategies.

# 🗁 Understand Database Migration Types

Database migrations can be categorized by their source, destination, and operational approach.

**Same-engine migration**

Move a database between servers running the same database engine.

Example:

```text
PostgreSQL Server A
        |
        | PostgreSQL backup and restore
        v
PostgreSQL Server B
```

**Cross-engine migration**

Move data between different database engines.

Example:

```text
MySQL
  |
  | Schema conversion and data transformation
  v
PostgreSQL
```

**Version upgrade**

Move a database from an older version to a newer version of the same engine.

Example:

```text
PostgreSQL 15
      |
      | Upgrade
      v
PostgreSQL 17
```

**Cloud migration**

Move a self-hosted database to a managed cloud database service.

Example:

```text
On-premises database
        |
        | Backup, replication, or migration service
        v
Managed cloud database
```

**Schema migration**

Change the database structure while preserving or transforming existing data.

Examples include:

* Adding columns.
* Renaming tables.
* Creating indexes.
* Changing data types.
* Splitting tables.
* Introducing new relationships.

# 🗁 Plan a Database Migration

Before migrating, document the existing environment and define the target architecture.

**Identify the source database**

Collect:

* Database engine and version.
* Database name.
* Database size.
* Number of tables and collections.
* Schema and relationships.
* Indexes and constraints.
* Stored procedures, functions, and triggers.
* Users, roles, and permissions.
* Extensions and engine-specific features.
* Scheduled jobs and integrations.

For PostgreSQL:

```sql
SELECT version();

SELECT
    datname,
    pg_size_pretty(pg_database_size(datname)) AS size
FROM pg_database
WHERE datistemplate = false;
```

For MySQL:

```sql
SELECT VERSION();

SELECT
    table_schema,
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2)
        AS size_mb
FROM information_schema.tables
GROUP BY table_schema;
```

For MongoDB:

```javascript
db.version();

db.adminCommand({
    listDatabases: 1
});
```

For SQLite:

```bash
sqlite3 application.db "SELECT sqlite_version();"
```

**Define the target environment**

Document:

* Target database engine and version.
* Hostname and network connectivity.
* Storage capacity.
* Memory and CPU requirements.
* Authentication configuration.
* Backup and recovery strategy.
* Application connection settings.
* Monitoring and maintenance requirements.

**Define migration objectives**

Establish measurable objectives:

| Objective | Description |
|---|---|
| RPO | Maximum acceptable data loss measured in time |
| RTO | Maximum acceptable recovery or downtime duration |
| Downtime | Permitted application unavailability |
| Data integrity | Required consistency and completeness |
| Performance | Acceptable query latency and throughput |
| Security | Required access controls and encryption |

# 🗁 Choose a Migration Strategy

The appropriate strategy depends on database size, application availability requirements, network capacity, and compatibility.

**Offline migration**

The application is stopped or placed into maintenance mode during migration.

```mermaid
flowchart TD
    A["Stop application writes"] --> B["Create source backup"]
    B --> C["Transfer backup"]
    C --> D["Restore target database"]
    D --> E["Validate migrated data"]
    E --> F["Update application connection"]
    F --> G["Start application"]
```

Advantages:

* Straightforward implementation.
* Consistent source snapshot.
* Easier rollback planning.
* Suitable for small and medium databases.

Limitations:

* Requires downtime.
* Migration duration depends on database size and network speed.
* Long-running transfers can extend the maintenance window.

**Online migration**

The target database is initially populated while the source remains available. Changes made after the initial copy are synchronized through replication, change data capture (CDC), or another supported mechanism.

```mermaid
flowchart TD
    A["Source database"] --> B["Initial data migration"]
    B --> C["Target database"]
    A --> D["Change capture"]
    D --> E["Continuous synchronization"]
    E --> C
    C --> F["Validate replication lag"]
    F --> G["Brief write freeze"]
    G --> H["Final synchronization"]
    H --> I["Application cutover"]
```

Advantages:

* Reduces application downtime.
* Supports large database migrations.
* Allows testing before the final cutover.

Limitations:

* More complex implementation.
* Requires replication or change-capture support.
* Schema changes and incompatible features need special handling.
* Replication lag and consistency must be monitored.

**Phased migration**

Move selected databases, tables, tenants, or application components in stages.

This approach can reduce migration risk but requires careful management of cross-database dependencies and application behavior.

# 🗁 Prepare the Target Database

Create the target environment before transferring production data.

For PostgreSQL:

```bash
sudo -u postgres psql
```

Create a database:

```sql
CREATE DATABASE application_db;
```

Create an application user:

```sql
CREATE USER application_user
WITH PASSWORD 'replace-with-a-secure-password';
```

Grant access:

```sql
GRANT CONNECT ON DATABASE application_db
TO application_user;
```

Connect to the target database:

```sql
\c application_db
```

Grant schema permissions:

```sql
GRANT USAGE, CREATE ON SCHEMA public
TO application_user;
```

For MySQL:

```sql
CREATE DATABASE application_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

Create a user:

```sql
CREATE USER 'application_user'@'%'
IDENTIFIED BY 'replace-with-a-secure-password';
```

Grant privileges:

```sql
GRANT ALL PRIVILEGES
ON application_db.*
TO 'application_user'@'%';
```

For production systems, restrict database users to the minimum required privileges and limit network access.

# 🗁 Back Up the Source Database

Always create a recoverable source backup before migration.

**PostgreSQL**

Create a custom-format backup:

```bash
pg_dump \
  -h source-db.example.com \
  -U postgres \
  -d application_db \
  -Fc \
  -f application_db.dump
```

**MySQL**

Create a logical backup:

```bash
mysqldump \
  -h source-db.example.com \
  -u root \
  -p \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  application_db \
  > application_db.sql
```

For transactional InnoDB tables, `--single-transaction` provides a consistent snapshot without locking all tables for the duration of the dump. Nontransactional tables require additional consideration.

**MongoDB**

Create a database dump:

```bash
mongodump \
  --host source-db.example.com \
  --username backup_user \
  --authenticationDatabase admin \
  --db application_db \
  --out ./mongodb-backup
```

**SQLite**

Use SQLite's backup command:

```bash
sqlite3 application.db \
  ".backup 'application-backup.db'"
```

Verify the source backup before proceeding.

# 🗁 Transfer Database Backups

Use secure transfer methods to move backup files to the target server.

Using `scp`:

```bash
scp application_db.dump \
  migration-user@target-server:/tmp/
```

Using `rsync`:

```bash
rsync -avP \
  application_db.dump \
  migration-user@target-server:/tmp/
```

The `-P` option enables progress reporting and partial-transfer handling.

Verify the transferred file:

```bash
sha256sum application_db.dump
```

Run the checksum on both source and destination and compare the results.

For large databases, consider:

* Compressing the backup.
* Using dedicated backup storage.
* Increasing network throughput.
* Splitting transfers where appropriate.
* Encrypting files before transfer.
* Resuming interrupted transfers.

# 🗁 Migrate PostgreSQL to PostgreSQL

A PostgreSQL migration between compatible versions or servers can use `pg_dump` and `pg_restore`.

Create a custom-format backup on the source:

```bash
pg_dump \
  -h source-db.example.com \
  -U postgres \
  -d application_db \
  -Fc \
  -f application_db.dump
```

Transfer the file:

```bash
scp application_db.dump \
  migration-user@target-server:/tmp/
```

Create the destination database:

```bash
createdb \
  -h target-db.example.com \
  -U postgres \
  application_db
```

Restore:

```bash
pg_restore \
  -h target-db.example.com \
  -U postgres \
  -d application_db \
  --verbose \
  /tmp/application_db.dump
```

For an empty target database, `--no-owner` may be useful when source roles are not available:

```bash
pg_restore \
  -h target-db.example.com \
  -U postgres \
  -d application_db \
  --no-owner \
  --verbose \
  /tmp/application_db.dump
```

If parallel restoration is appropriate:

```bash
pg_restore \
  -h target-db.example.com \
  -U postgres \
  -d application_db \
  -j 4 \
  /tmp/application_db.dump
```

Parallel restore is supported for directory and custom archive formats. It can reduce restore time, depending on the database structure and available resources.

Review PostgreSQL global objects separately when necessary:

```bash
pg_dumpall \
  -h source-db.example.com \
  -U postgres \
  --globals-only \
  > postgres-globals.sql
```

Global objects include roles and tablespaces. Review the generated SQL before applying it to the target.

# 🗁 Migrate MySQL to MySQL

Create the source dump:

```bash
mysqldump \
  -h source-db.example.com \
  -u root \
  -p \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  --default-character-set=utf8mb4 \
  application_db \
  > application_db.sql
```

Transfer the dump:

```bash
scp application_db.sql \
  migration-user@target-server:/tmp/
```

Create the destination database:

```bash
mysql \
  -h target-db.example.com \
  -u root \
  -p \
  -e "CREATE DATABASE application_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

Import the dump:

```bash
mysql \
  -h target-db.example.com \
  -u root \
  -p \
  application_db \
  < /tmp/application_db.sql
```

Review database objects:

```sql
SHOW TABLES;

SHOW TRIGGERS;

SHOW PROCEDURE STATUS
WHERE Db = 'application_db';

SHOW EVENTS;
```

For large databases, consider MySQL Shell dump and load utilities or physical backup tools that are compatible with the source and destination versions.

# 🗁 Migrate MongoDB to MongoDB

Create a source dump:

```bash
mongodump \
  --host source-db.example.com \
  --username backup_user \
  --authenticationDatabase admin \
  --db application_db \
  --out ./mongodb-backup
```

Transfer the dump directory:

```bash
rsync -avP \
  ./mongodb-backup/ \
  migration-user@target-server:/tmp/mongodb-backup/
```

Restore to the destination:

```bash
mongorestore \
  --host target-db.example.com \
  --username migration_user \
  --authenticationDatabase admin \
  --nsInclude="application_db.*" \
  /tmp/mongodb-backup/application_db/
```

When replacing existing collections, evaluate the implications before using `--drop`:

```bash
mongorestore \
  --host target-db.example.com \
  --username migration_user \
  --authenticationDatabase admin \
  --drop \
  --nsInclude="application_db.*" \
  /tmp/mongodb-backup/application_db/
```

The `--drop` option drops collections in the target before restoring their corresponding data. Use it only when replacing the target contents is intentional.

Verify the migrated collections:

```javascript
use application_db

show collections

db.users.countDocuments()

db.orders.countDocuments()
```

Review indexes:

```javascript
db.users.getIndexes()
```

A MongoDB migration must also account for users, roles, replica-set configuration, sharding, and cluster-level settings where applicable.

# 🗁 Migrate SQLite to SQLite

For a migration between SQLite environments, create a consistent database copy.

Create a backup:

```bash
sqlite3 application.db \
  ".backup 'application-backup.db'"
```

Transfer the backup:

```bash
scp application-backup.db \
  migration-user@target-server:/tmp/
```

Copy it into the destination application directory:

```bash
sudo cp /tmp/application-backup.db \
  /var/www/application/database/application.db
```

Set ownership and permissions:

```bash
sudo chown application:application \
  /var/www/application/database/application.db

sudo chmod 640 \
  /var/www/application/database/application.db
```

Verify integrity:

```bash
sqlite3 /var/www/application/database/application.db \
  "PRAGMA integrity_check;"
```

For an active application, stop writes or use an application-aware deployment procedure before replacing its database file.

Also review SQLite version compatibility, required extensions, journal mode, and application-specific schema assumptions.

# 🗁 Migrate Between Different Database Engines

Cross-engine migration is more complex because database engines have different SQL dialects, data types, indexing strategies, and feature implementations.

Example:

```text
MySQL
  |
  v
Schema extraction
  |
  v
Schema conversion
  |
  v
Data extraction
  |
  v
Data transformation
  |
  v
PostgreSQL
  |
  v
Validation
  |
  v
Application cutover
```

Common differences include:

| Area | MySQL | PostgreSQL |
|---|---|---|
| Auto-increment | `AUTO_INCREMENT` | Identity columns or sequences |
| Boolean | `BOOLEAN` alias for `TINYINT(1)` | Native `BOOLEAN` |
| JSON | `JSON` data type | `JSON` and `JSONB` |
| Upsert | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT` |
| String concatenation | `CONCAT()` | `||` or `CONCAT()` |
| Date handling | MySQL-specific date functions | PostgreSQL date/time functions |
| Identifier quoting | Backticks | Double quotes |
| Stored procedures | MySQL procedural SQL | PL/pgSQL and other languages |

A migration may require:

* Schema conversion.
* Data type mapping.
* SQL query rewriting.
* Stored procedure replacement.
* Trigger conversion.
* Index redesign.
* Constraint recreation.
* Sequence or identity adjustment.
* Application code changes.

Do not assume that a successful data import means the application will behave identically on the destination engine.

# 🗁 Use Database Migration Tools

Specialized migration tools can reduce manual work.

**AWS Database Migration Service**

Useful for supported migrations involving AWS database services and other supported sources and targets. It supports full-load and change-data-capture approaches for compatible configurations.

Documentation:

<https://docs.aws.amazon.com/dms/>

**pgloader**

Useful for migrating data from sources such as MySQL and SQLite into PostgreSQL.

Example:

```bash
pgloader \
  mysql://migration_user:password@source-db/application_db \
  postgresql://migration_user:password@target-db/application_db
```

Review connection-string security and the tool's schema-conversion behavior before production use.

Documentation:

<https://pgloader.readthedocs.io/>

**MySQL Shell**

Provides dump and load utilities for supported MySQL environments.

Example:

```bash
mysqlsh \
  --uri migration_user@source-db.example.com \
  --js \
  -e "util.dumpSchemas(['application_db'], '/tmp/mysql-dump')"
```

Load the dump into the target:

```bash
mysqlsh \
  --uri migration_user@target-db.example.com \
  --js \
  -e "util.loadDump('/tmp/mysql-dump')"
```

Documentation:

<https://dev.mysql.com/doc/mysql-shell/8.0/en/>

**MongoDB Database Tools**

Provides `mongodump`, `mongorestore`, and other utilities for MongoDB data transfer and recovery.

Documentation:

<https://www.mongodb.com/docs/database-tools/>

Choose tools based on source and target compatibility, database size, required downtime, and supported migration features.

# 🗁 Migrate Database Schemas

Schema migration changes database structures in a controlled and repeatable manner.

Example PostgreSQL migration:

```sql
BEGIN;

ALTER TABLE users
ADD COLUMN phone_number VARCHAR(30);

CREATE INDEX idx_users_phone_number
ON users(phone_number);

COMMIT;
```

A schema migration should be version-controlled and applied consistently across development, testing, and production environments.

Common schema migration operations:

```sql
-- Add a column
ALTER TABLE users
ADD COLUMN status VARCHAR(20);

-- Add an index
CREATE INDEX idx_users_status
ON users(status);

-- Add a constraint
ALTER TABLE users
ADD CONSTRAINT users_email_unique
UNIQUE (email);
```

For application-managed migrations, tools such as these can help:

* Flyway
* Liquibase
* Prisma Migrate
* TypeORM migrations
* Sequelize migrations
* Django migrations
* Alembic

Schema migration tools do not automatically solve every cross-engine compatibility problem. Review generated SQL and test migrations against realistic data.

# 🗁 Handle Data Transformation

Cross-engine migrations frequently require data transformation.

Examples:

**Convert a numeric boolean value**

MySQL source:

```sql
SELECT id, is_active
FROM users;
```

PostgreSQL destination:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    is_active BOOLEAN
);
```

Transform numeric values during import:

```sql
INSERT INTO users (id, is_active)
SELECT
    id,
    CASE
        WHEN is_active = 1 THEN TRUE
        ELSE FALSE
    END
FROM staging_users;
```

**Normalize date values**

Inspect source date values and convert them to the target database's supported date/time representation.

**Handle character encoding**

Use an appropriate character set, such as UTF-8, and verify multilingual text after migration.

**Transform identifiers**

When converting auto-increment fields to sequences or identity columns, verify that the next generated identifier is greater than the current maximum value.

Example PostgreSQL sequence adjustment:

```sql
SELECT setval(
    pg_get_serial_sequence('users', 'id'),
    COALESCE((SELECT MAX(id) FROM users), 1),
    EXISTS (SELECT 1 FROM users)
);
```

The exact procedure depends on the target column's identity or sequence configuration.

# 🗁 Validate the Migrated Database

Validation is essential before switching production traffic.

**Compare table counts**

PostgreSQL:

```sql
SELECT
    schemaname,
    relname AS table_name,
    n_live_tup AS estimated_rows
FROM pg_stat_user_tables
ORDER BY relname;
```

For exact row counts, query individual tables:

```sql
SELECT COUNT(*) FROM users;

SELECT COUNT(*) FROM orders;
```

MySQL:

```sql
SELECT
    table_name,
    table_rows
FROM information_schema.tables
WHERE table_schema = 'application_db';
```

For exact counts:

```sql
SELECT COUNT(*) FROM users;

SELECT COUNT(*) FROM orders;
```

MongoDB:

```javascript
db.users.countDocuments();

db.orders.countDocuments();
```

**Compare important records**

Check critical records by primary key or business identifier:

```sql
SELECT id, email, status
FROM users
WHERE id IN (1, 2, 3, 100);
```

**Verify constraints**

Review:

* Primary keys.
* Foreign keys.
* Unique constraints.
* Check constraints.
* Not-null constraints.
* Index definitions.

**Verify indexes**

Confirm that required indexes exist and that important queries use appropriate execution plans.

**Verify application behavior**

Test:

* User authentication.
* CRUD operations.
* Search and filtering.
* Transactions.
* Reporting.
* Background jobs.
* API integrations.
* Scheduled tasks.

**Verify data consistency**

For important tables, compare deterministic checksums or application-level aggregates. Ensure both systems use the same normalization rules and data representation before comparing hashes.

# 🗁 Monitor Migration Progress

For large migrations, track:

* Total source records.
* Records migrated.
* Records remaining.
* Transfer throughput.
* Replication lag.
* Failed records.
* Disk utilization.
* Database load.
* Error logs.

A simple migration progress record might look like:

| Metric | Source | Target |
|---|---:|---:|
| Users | 100,000 | 100,000 |
| Orders | 450,000 | 450,000 |
| Products | 25,000 | 25,000 |
| Failed records | — | 0 |

These are illustrative values. Use actual migration measurements when recording progress.

For online migration, monitor replication lag until the target has received and applied all required changes.

# 🗁 Prepare Application Cutover

Cutover is the process of moving application traffic from the source database to the destination database.

Before cutover:

* Complete initial migration.
* Validate schema and records.
* Confirm application compatibility.
* Test database connections.
* Verify user privileges.
* Test critical application workflows.
* Confirm monitoring and backups.
* Prepare a rollback procedure.

A controlled cutover sequence:

```mermaid
flowchart TD
    A["Migration readiness review"] --> B["Enable maintenance mode"]
    B --> C["Stop application writes"]
    C --> D["Complete final synchronization"]
    D --> E["Validate target database"]
    E --> F{"Validation successful?"}
    F -->|No| G["Abort cutover and investigate"]
    F -->|Yes| H["Update database configuration"]
    H --> I["Start application"]
    I --> J["Run smoke tests"]
    J --> K{"Application healthy?"}
    K -->|No| L["Execute rollback plan"]
    K -->|Yes| M["Monitor production traffic"]
```

For a high-availability migration, a short write freeze may be used to ensure the target is fully synchronized before application traffic changes.

Avoid allowing both source and destination to accept independent writes unless a deliberate bidirectional synchronization architecture is implemented. Otherwise, data divergence can occur.

# 🗁 Update Application Database Configuration

Applications typically connect to databases through environment variables or configuration files.

Example:

```env
DB_HOST=target-db.example.com
DB_PORT=5432
DB_NAME=application_db
DB_USER=application_user
DB_PASSWORD=replace-with-a-secure-password
```

Example Node.js PostgreSQL configuration:

```javascript
import pg from "pg";

const { Pool } = pg;

export const pool = new Pool({
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT || 5432),
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    max: 10,
    idleTimeoutMillis: 30000,
    connectionTimeoutMillis: 5000
});
```

Restart or redeploy the application after updating its configuration.

Do not commit production database credentials to source control. Use a secrets manager or protected deployment configuration.

# 🗁 Plan Database Rollback

A rollback plan defines how to recover if the migration fails or the destination causes production problems.

Possible rollback approaches:

* Restore the original application connection settings.
* Continue using the source database if it remains unchanged.
* Restore a verified source backup.
* Rebuild the target database and repeat the migration.
* Use reverse replication when the architecture explicitly supports it.

Important distinction:

If the destination has accepted new writes after cutover, simply switching the application back to the source can lose those writes.

Before cutover, define how post-migration transactions will be handled if rollback becomes necessary.

A rollback decision should consider:

* Whether the source is still available.
* Whether source and target data have diverged.
* Whether reverse synchronization is possible.
* Whether the application schema changed.
* The recovery point and recovery time objectives.

# 🗁 Common Database Migration Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Connection refused | Network, firewall, or database listener issue | Verify connectivity and database service configuration |
| Authentication failed | Incorrect credentials or missing permissions | Validate users, passwords, and grants |
| Missing tables | Incomplete schema migration | Compare schema objects and migration logs |
| Data type errors | Incompatible source and target types | Define explicit data mappings and transformations |
| Character encoding problems | Different character sets or collation behavior | Standardize encoding and validate multilingual data |
| Duplicate key errors | Conflicting identifiers or duplicate records | Inspect source data and key-generation strategy |
| Foreign-key violations | Incorrect migration order or missing parent records | Migrate dependencies first and validate relationships |
| Missing indexes | Indexes were not recreated | Compare source and target index definitions |
| Stored procedure failures | Different SQL dialects | Rewrite and test database-specific routines |
| Slow application queries | Different execution plans or missing indexes | Analyze query plans and tune the target |
| Replication lag | Insufficient resources or high write volume | Monitor throughput and optimize synchronization |
| Application connection failure | Incorrect target connection settings | Verify environment variables and network access |
| Data loss after cutover | Writes were not synchronized | Reconcile transactions and follow the rollback plan |

# 🗁 Database Migration Best Practices

**Always preserve a source backup**

Keep a verified, recoverable copy before changing production systems.

**Test with realistic data**

A small development database may not reveal performance or compatibility problems present in production.

**Automate repeatable steps**

Use scripts and migration tools to reduce manual errors.

**Version-control schema changes**

Keep database schema changes alongside application code.

**Validate before cutover**

Compare critical records, constraints, indexes, and application behavior.

**Secure migration data**

Protect credentials, backups, transfer channels, and temporary files.

**Monitor the target database**

Observe resource utilization, query latency, connection counts, and error logs after migration.

**Keep the source available during the rollback window**

Do not immediately destroy the original environment after a successful cutover.

**Document the migration**

Record the source and target versions, migration tools, configuration changes, validation results, and recovery steps.

**Perform post-migration optimization**

Review query execution plans, indexes, connection pools, maintenance settings, and database-specific tuning.

# 🗁 Production Migration Checklist

**Planning**

* [ ] Identify the source database engine and version.
* [ ] Identify the target engine and version.
* [ ] Document database size and dependencies.
* [ ] Define RPO, RTO, and downtime objectives.
* [ ] Select an offline, online, or phased strategy.
* [ ] Review compatibility and migration tooling.

**Preparation**

* [ ] Provision the target database.
* [ ] Configure networking and firewall rules.
* [ ] Create target users and permissions.
* [ ] Verify storage and compute capacity.
* [ ] Create and verify source backups.
* [ ] Prepare transfer and migration scripts.

**Migration**

* [ ] Transfer source data securely.
* [ ] Convert schemas and data types when necessary.
* [ ] Migrate database objects and indexes.
* [ ] Migrate users and permissions.
* [ ] Monitor migration progress and errors.
* [ ] Synchronize changes when using online migration.

**Validation**

* [ ] Compare table and collection counts.
* [ ] Verify important records.
* [ ] Validate constraints and indexes.
* [ ] Check data encoding and transformations.
* [ ] Test application queries and transactions.
* [ ] Run application smoke tests.
* [ ] Verify backup and recovery procedures.

**Cutover and recovery**

* [ ] Enable the planned maintenance or write-freeze procedure.
* [ ] Complete final synchronization.
* [ ] Update application database configuration.
* [ ] Start application services.
* [ ] Monitor application and database health.
* [ ] Keep the source environment available during the rollback window.
* [ ] Document final migration results.

# 🗁 Official Documentation

* PostgreSQL `pg_dump`: <https://www.postgresql.org/docs/current/app-pgdump.html>
* PostgreSQL `pg_restore`: <https://www.postgresql.org/docs/current/app-pgrestore.html>
* PostgreSQL Backup and Restore: <https://www.postgresql.org/docs/current/backup.html>
* MySQL `mysqldump`: <https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html>
* MySQL Shell Utilities: <https://dev.mysql.com/doc/mysql-shell/8.0/en/mysql-shell-utilities.html>
* MongoDB Database Tools: <https://www.mongodb.com/docs/database-tools/>
* MongoDB `mongodump`: <https://www.mongodb.com/docs/database-tools/mongodump/>
* MongoDB `mongorestore`: <https://www.mongodb.com/docs/database-tools/mongorestore/>
* SQLite Backup API: <https://www.sqlite.org/backup.html>
* AWS Database Migration Service: <https://docs.aws.amazon.com/dms/>
* pgloader: <https://pgloader.readthedocs.io/>
