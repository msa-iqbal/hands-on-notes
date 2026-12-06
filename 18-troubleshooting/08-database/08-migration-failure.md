# Database Migration Failure

A database migration failure occurs when a schema or data migration cannot complete successfully.

Database migrations are used to evolve database structures as an application changes. They may create tables, modify columns, add indexes, change constraints, insert reference data, or transform existing records.

Migration tools commonly maintain a migration history table to track which changes have already been applied.

A failed migration can leave the database in an unexpected state. Depending on the database engine and migration tool, some operations may have completed even though the overall migration failed.

Common symptoms include:

* Application deployment fails during database migration.
* Migration commands report SQL errors.
* A migration is marked as failed.
* Database schema differs between environments.
* Application startup fails because expected tables or columns are missing.
* Duplicate column or table errors appear.
* Foreign-key or constraint violations occur.
* Migration history becomes inconsistent.
* A deployment works in one environment but fails in another.
* Application code and database schema become incompatible.

Common causes include:

* Invalid SQL statements.
* Incorrect migration ordering.
* Missing database permissions.
* Existing objects with conflicting names.
* Duplicate migration execution.
* Data that violates a new constraint.
* Unsupported database operations.
* Database engine differences.
* Long-running DDL operations.
* Lock contention.
* Interrupted deployments.
* Migration scripts that are not safely repeatable.
* Incorrect migration configuration.
* Schema drift between environments.

The correct troubleshooting approach is to identify the failed migration, inspect the actual database state, determine whether partial changes occurred, and recover without losing existing data.

# 🗁 Understand Database Migrations

A database migration is a controlled change to a database schema or data.

For example, an application may initially have a `users` table:

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

A later application version may require an email address:

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(255);
```

A subsequent migration may introduce an index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Each change should be recorded and applied in a predictable order.

# 🗁 Understand Migration Execution Flow

```mermaid
flowchart TD
    A["Start Migration"] --> B["Load Migration Files"]
    B --> C["Read Migration History"]
    C --> D["Identify Pending Migrations"]
    D --> E{"Pending Migration Exists?"}
    E -->|No| F["Migration Complete"]
    E -->|Yes| G["Execute Next Migration"]
    G --> H{"Execution Successful?"}
    H -->|Yes| I["Record Migration as Applied"]
    I --> D
    H -->|No| J["Report Migration Failure"]
    J --> K["Inspect Database State"]
    K --> L["Repair or Recover"]
```

Migration tools differ in how they record migration state and handle transaction boundaries.

Some databases support transactional DDL for many operations. Others execute certain schema changes outside transactions or implicitly commit transactions.

Never assume that a failed migration automatically rolled back every change.

# 🗁 Understand Migration History

Most migration frameworks maintain a history table.

Examples include:

| Tool | Typical history table |
|---|---|
| Flyway | `flyway_schema_history` |
| Liquibase | `DATABASECHANGELOG` |
| Django | `django_migrations` |
| Laravel | `migrations` |
| Rails | `schema_migrations` |
| TypeORM | `migrations` |
| Prisma | `_prisma_migrations` |
| Knex | `knex_migrations` |

The history table records which migrations have been applied.

Depending on the tool, it may also contain execution timestamps, checksums, execution status, and error information.

Do not manually edit migration history unless the migration framework's documented recovery procedure explicitly requires it.

# 🗁 Initial Troubleshooting Procedure

Before changing anything:

1. Stop repeated migration attempts.
2. Record the complete error message.
3. Identify the migration tool and version.
4. Identify the failed migration.
5. Confirm the database environment.
6. Check whether the deployment was interrupted.
7. Inspect the migration history.
8. Inspect the actual database schema.
9. Determine whether partial changes occurred.
10. Create or verify a recoverable backup before destructive repair.

Avoid running the same migration repeatedly without understanding its current state.

# 🗁 Identify the Failed Migration

Inspect the migration command output and application deployment logs.

Examples:

```text
Migration failed:
V20261206__add_user_email.sql
```

```text
ERROR: column "email" already exists
```

```text
Migration failed due to duplicate key value
```

```text
Migration checksum mismatch
```

Record:

* Migration filename or identifier.
* Error message.
* Database engine and version.
* Migration framework and version.
* Deployment environment.
* Whether earlier migrations succeeded.
* Whether the failed migration partially changed the database.

# 🗁 Troubleshoot PostgreSQL Migration Failures

PostgreSQL supports transactional execution for many DDL operations, but not every database operation can run inside a transaction.

# 🗁 Inspect PostgreSQL Migration History

Connect to the database:

```bash
psql -U postgres -d appdb
```

Inspect the schema:

```sql
SELECT
    schema_name
FROM information_schema.schemata
ORDER BY schema_name;
```

Inspect tables:

```sql
SELECT
    table_schema,
    table_name
FROM information_schema.tables
WHERE table_type = 'BASE TABLE'
ORDER BY table_schema, table_name;
```

If using a custom migration history table, inspect it:

```sql
SELECT *
FROM public.schema_migrations
ORDER BY version;
```

The actual table name and structure depend on the migration framework.

For Flyway, inspect:

```sql
SELECT *
FROM flyway_schema_history
ORDER BY installed_rank;
```

For Liquibase, inspect:

```sql
SELECT *
FROM databasechangelog
ORDER BY dateexecuted;
```

# 🗁 Check for Partially Applied PostgreSQL Changes

Suppose a migration contains:

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(255);

CREATE INDEX idx_users_email
ON users(email);
```

If the migration fails, inspect the table:

```sql
SELECT
    column_name,
    data_type,
    is_nullable
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'users'
ORDER BY ordinal_position;
```

Inspect indexes:

```sql
SELECT
    indexname,
    indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename = 'users';
```

Compare the actual database state with the intended migration result.

# 🗁 Check PostgreSQL Constraints

A migration that introduces a new constraint may fail because existing records violate it.

Inspect constraints:

```sql
SELECT
    conname,
    contype,
    conrelid::regclass AS table_name,
    pg_get_constraintdef(oid) AS definition
FROM pg_constraint
WHERE conrelid = 'public.users'::regclass;
```

Find duplicate email addresses before adding a uniqueness constraint:

```sql
SELECT
    email,
    COUNT(*) AS duplicate_count
FROM users
WHERE email IS NOT NULL
GROUP BY email
HAVING COUNT(*) > 1;
```

Find rows that violate a proposed non-null requirement:

```sql
SELECT *
FROM users
WHERE email IS NULL;
```

Correct the existing data before applying the constraint.

# 🗁 Inspect PostgreSQL Migration Permissions

Check the current user:

```sql
SELECT current_user;
```

Check table privileges:

```sql
SELECT
    grantee,
    privilege_type
FROM information_schema.role_table_grants
WHERE table_schema = 'public'
  AND table_name = 'users';
```

A migration may require privileges such as:

* `CREATE` on the target schema.
* `ALTER` privileges on existing objects.
* Ownership of objects for certain operations.
* `REFERENCES` privileges.
* Appropriate sequence privileges.

Grant only the permissions required by the migration process.

Example:

```sql
GRANT CREATE ON SCHEMA public TO app_migrator;
```

For production systems, consider using a dedicated migration role rather than granting schema-changing privileges to the normal application account.

# 🗁 Troubleshoot PostgreSQL Migration Locks

A migration may be waiting for a lock held by another session.

Inspect active queries:

```sql
SELECT
    pid,
    usename,
    state,
    wait_event_type,
    wait_event,
    query_start,
    query
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY query_start;
```

Identify blocked sessions:

```sql
SELECT
    blocked.pid AS blocked_pid,
    blocking.pid AS blocking_pid,
    blocked.query AS blocked_query,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
CROSS JOIN LATERAL
    unnest(pg_blocking_pids(blocked.pid)) AS blocker_pid
JOIN pg_stat_activity blocking
    ON blocking.pid = blocker_pid;
```

Investigate the blocking transaction before terminating it.

Large table changes may require strong locks and can block application traffic.

# 🗁 Handle PostgreSQL Concurrent Index Migration

PostgreSQL supports concurrent index creation:

```sql
CREATE INDEX CONCURRENTLY idx_users_email
ON users(email);
```

This can reduce interference with normal writes compared with a regular index build.

However, `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block.

Some migration tools wrap migrations in transactions by default.

For such tools, configure the migration appropriately so the concurrent index operation runs outside the transaction.

If concurrent index creation fails, PostgreSQL may leave an invalid index behind.

Inspect index validity:

```sql
SELECT
    indexrelid::regclass AS index_name,
    indisvalid,
    indisready
FROM pg_index
WHERE NOT indisvalid
   OR NOT indisready;
```

After confirming that an invalid index belongs to the failed migration, remove it safely:

```sql
DROP INDEX CONCURRENTLY IF EXISTS idx_users_email;
```

Then correct the underlying issue and retry the migration using the appropriate transaction configuration.

# 🗁 Troubleshoot MySQL Migration Failures

MySQL migration behavior depends on the storage engine, statement type, and server version.

Many DDL statements cause implicit commits. Consequently, a failed migration may leave some earlier changes applied.

# 🗁 Inspect MySQL Migration History

Connect to MySQL:

```bash
mysql -u root -p
```

Inspect available tables:

```sql
SHOW TABLES;
```

If using a custom migration history table:

```sql
SELECT *
FROM migrations
ORDER BY batch, migration;
```

For another framework, use its documented history table and schema.

# 🗁 Check Existing MySQL Columns

```sql
SHOW COLUMNS FROM users;
```

Alternatively:

```sql
SELECT
    COLUMN_NAME,
    COLUMN_TYPE,
    IS_NULLABLE
FROM information_schema.columns
WHERE table_schema = DATABASE()
  AND table_name = 'users'
ORDER BY ORDINAL_POSITION;
```

Check whether the column already exists before rerunning an `ALTER TABLE` operation.

# 🗁 Check MySQL Indexes

```sql
SHOW INDEX FROM users;
```

Inspect the existing indexes before creating a new index.

An existing index may have been created before the migration failed.

# 🗁 Check MySQL Foreign-Key Constraints

```sql
SELECT
    CONSTRAINT_NAME,
    TABLE_NAME,
    REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = DATABASE()
  AND REFERENCED_TABLE_NAME IS NOT NULL;
```

Find orphaned child records before adding a foreign-key constraint:

```sql
SELECT
    orders.id,
    orders.customer_id
FROM orders
LEFT JOIN customers
    ON customers.id = orders.customer_id
WHERE orders.customer_id IS NOT NULL
  AND customers.id IS NULL;
```

Resolve invalid references before applying the constraint.

# 🗁 Inspect MySQL Table Storage Engines

```sql
SELECT
    TABLE_NAME,
    ENGINE
FROM information_schema.tables
WHERE TABLE_SCHEMA = DATABASE();
```

InnoDB supports transactional DML and many online schema operations, but MySQL DDL is not generally rolled back like ordinary transactional DML.

Do not assume that a migration failure restored the database to its original state.

# 🗁 Check MySQL Migration Locking

Inspect active sessions:

```sql
SHOW FULL PROCESSLIST;
```

Inspect InnoDB transaction information:

```sql
SELECT
    trx_id,
    trx_state,
    trx_started,
    trx_wait_started,
    trx_mysql_thread_id,
    trx_query
FROM information_schema.innodb_trx;
```

Investigate transactions blocking the migration.

Long-running DDL operations can also wait for metadata locks.

# 🗁 Inspect MySQL Metadata Locks

On supported MySQL versions, inspect Performance Schema metadata locks:

```sql
SELECT
    OBJECT_TYPE,
    OBJECT_SCHEMA,
    OBJECT_NAME,
    LOCK_TYPE,
    LOCK_DURATION,
    LOCK_STATUS,
    OWNER_THREAD_ID
FROM performance_schema.metadata_locks
WHERE LOCK_STATUS = 'PENDING';
```

A pending metadata lock indicates that an operation is waiting for access to a database object.

Inspect the owning sessions and identify long-running transactions or statements that prevent the migration from acquiring the required lock.

# 🗁 Troubleshoot SQL Server Migration Failures

SQL Server provides system catalog views and transaction information for investigating failed schema changes.

# 🗁 Inspect SQL Server Tables and Columns

```sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME,
    COLUMN_NAME,
    DATA_TYPE,
    IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'Users'
ORDER BY ORDINAL_POSITION;
```

Inspect indexes:

```sql
SELECT
    name,
    type_desc,
    is_unique,
    is_primary_key
FROM sys.indexes
WHERE object_id = OBJECT_ID('dbo.Users');
```

Inspect constraints:

```sql
SELECT
    name,
    type_desc,
    is_disabled,
    is_not_trusted
FROM sys.check_constraints
WHERE parent_object_id = OBJECT_ID('dbo.Users');
```

These queries help determine whether earlier parts of a migration were applied.

# 🗁 Inspect SQL Server Migration History

If using Entity Framework migrations, inspect the migration history table:

```sql
SELECT *
FROM dbo.__EFMigrationsHistory
ORDER BY MigrationId;
```

The table name and schema may be customized.

For other migration tools, inspect their corresponding history tables.

# 🗁 Inspect SQL Server Migration Errors

Review the SQL Server error log:

```sql
EXEC xp_readerrorlog;
```

Inspect recent SQL Server errors and correlate them with the migration execution time.

Also review the migration tool's output because it may contain the exact failed statement and migration identifier.

# 🗁 Identify SQL Server Blocking

```sql
SELECT
    session_id,
    blocking_session_id,
    wait_type,
    wait_time,
    wait_resource,
    status
FROM sys.dm_exec_requests
WHERE blocking_session_id <> 0;
```

Inspect active transactions:

```sql
DBCC OPENTRAN;
```

A long-running transaction may prevent schema changes from acquiring the required locks.

# 🗁 Check SQL Server Migration Permissions

Inspect the current login:

```sql
SELECT
    SYSTEM_USER AS current_login,
    USER_NAME() AS database_user;
```

A migration may require:

* `ALTER` permission on existing objects.
* `CREATE TABLE` permission.
* Schema modification privileges.
* Permission to create indexes.
* Appropriate ownership or role membership.

Avoid granting broad administrative roles to the application account simply to make migrations succeed.

# 🗁 Troubleshoot Flyway Migration Failures

Flyway tracks applied migrations in `flyway_schema_history`.

# 🗁 Inspect Flyway Migration Status

```bash
flyway info
```

This displays migration states, including pending, successful, and failed migrations when available.

Inspect migration validation:

```bash
flyway validate
```

Validation checks migration consistency, including checksums for versioned migrations.

# 🗁 Understand Flyway Checksum Mismatch

A checksum mismatch commonly occurs when an already-applied versioned migration file is modified.

For example:

```text
Migration checksum mismatch for migration version 3
```

Recommended procedure:

1. Identify the modified migration.
2. Check the version-control history.
3. Determine whether the migration has already been applied elsewhere.
4. Restore the original migration file when the change was accidental.
5. Create a new migration for additional schema changes.
6. Validate migration history again.

Do not casually modify previously applied versioned migrations.

For an intentional checksum update, use Flyway's documented repair procedure only after confirming that the database schema is correct.

# 🗁 Repair Flyway Migration Metadata

Flyway provides:

```bash
flyway repair
```

This command repairs Flyway schema history metadata, including certain failed migration records and checksum information.

It does not automatically reverse partially applied database changes or correct the actual schema.

Before running it:

* Inspect the failed migration.
* Inspect the actual database objects.
* Determine whether partial changes occurred.
* Correct the schema if necessary.
* Confirm that the intended migration history is accurate.

Run `repair` only when the metadata repair is appropriate.

# 🗁 Troubleshoot Liquibase Migration Failures

Liquibase records executed changesets in `DATABASECHANGELOG`.

# 🗁 Inspect Liquibase Status

```bash
liquibase status
```

Validate changelog files:

```bash
liquibase validate
```

Inspect pending changesets:

```bash
liquibase status --verbose
```

The exact command options depend on the Liquibase version.

# 🗁 Understand Liquibase Changeset Identity

Liquibase identifies a changeset using:

* ID.
* Author.
* Changelog file path.

Changing these values can cause Liquibase to treat a changeset as a different migration.

Avoid changing the identity of an already-applied changeset to bypass migration history.

# 🗁 Handle Liquibase Checksum Problems

Liquibase calculates checksums for changesets.

A checksum mismatch may indicate that an applied changeset was modified.

Review the changeset and its history before using checksum-clearing commands.

Liquibase provides:

```bash
liquibase clear-checksums
```

This clears stored checksums so they can be recalculated.

It does not undo schema changes or repair an inconsistent database.

Use it only when the checksum change is understood and the database state is correct.

# 🗁 Troubleshoot Django Migration Failures

Django stores migration history in the `django_migrations` table.

# 🗁 Inspect Django Migration Status

```bash
python manage.py showmigrations
```

Inspect migration plans:

```bash
python manage.py migrate --plan
```

Inspect SQL generated by a migration:

```bash
python manage.py sqlmigrate app_name 0005
```

Replace `app_name` and the migration identifier with the actual values.

# 🗁 Check Django Migration Dependencies

A migration may fail because another migration has not been applied.

Inspect migration dependencies in the migration files.

Example:

```python
from django.db import migrations


class Migration(migrations.Migration):

    dependencies = [
        ("users", "0004_previous_migration"),
    ]

    operations = [
        # Migration operations
    ]
```

Ensure that dependencies are valid and that the migration graph does not contain an unintended conflict.

# 🗁 Understand Django Migration State

Django maintains both:

* Database schema state.
* Migration history state.

These must remain consistent.

A migration may be recorded as applied without executing its operations when `--fake` is used.

Example:

```bash
python manage.py migrate app_name 0005 --fake
```

Use `--fake` only when the actual database schema already matches the migration's expected result.

Do not use it merely to bypass a failing migration.

# 🗁 Troubleshoot Laravel Migration Failures

Laravel uses a `migrations` table to track applied migrations.

Inspect migration status:

```bash
php artisan migrate:status
```

Run pending migrations:

```bash
php artisan migrate
```

Inspect generated SQL using the database server's query logging or the migration tool's supported debugging options.

For a failed migration:

1. Identify the migration filename.
2. Inspect the exception.
3. Check the affected database objects.
4. Check the `migrations` table.
5. Correct the migration or existing data.
6. Apply the appropriate recovery procedure.

Avoid using `migrate:fresh` on a database containing data that must be preserved. It drops existing tables before recreating the schema.

# 🗁 Troubleshoot Prisma Migration Failures

Prisma stores migration history in `_prisma_migrations`.

Inspect migration status:

```bash
npx prisma migrate status
```

Inspect migration files:

```text
prisma/
└── migrations/
    ├── migration_lock.toml
    ├── 20261201090000_init/
    │   └── migration.sql
    └── 20261206100000_add_email/
        └── migration.sql
```

For a development database, Prisma supports:

```bash
npx prisma migrate dev
```

For production deployments:

```bash
npx prisma migrate deploy
```

If a migration fails, inspect the migration status, SQL file, database schema, and `_prisma_migrations` records.

Prisma provides:

```bash
npx prisma migrate resolve --rolled-back MIGRATION_NAME
```

or:

```bash
npx prisma migrate resolve --applied MIGRATION_NAME
```

Use these commands only after manually establishing that the database state matches the selected resolution.

Marking a migration as applied does not execute its SQL.

# 🗁 Recover from a Partially Applied Migration

A partially applied migration requires careful recovery.

Example migration:

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(255);

CREATE UNIQUE INDEX idx_users_email
ON users(email);
```

Suppose the column was created successfully but index creation failed because duplicate email addresses exist.

The database now contains the column, but the index is missing.

A safe recovery process is:

1. Stop automatic retries.
2. Inspect the actual table structure.
3. Confirm whether the column exists.
4. Identify duplicate values.
5. Correct invalid data according to application requirements.
6. Inspect the migration history.
7. Determine whether the migration framework supports retrying the failed migration.
8. Retry using the framework's documented procedure.
9. Verify the final schema and migration history.

Do not blindly drop existing objects or mark migrations as successful.

# 🗁 Make Migrations Safe to Retry

A migration should be designed with predictable execution behavior.

A simple PostgreSQL example:

```sql
ALTER TABLE users
ADD COLUMN IF NOT EXISTS email VARCHAR(255);
```

This avoids a duplicate-column error if the column already exists.

However, `IF NOT EXISTS` does not verify that an existing column has the correct type, default, or constraints.

Always validate the actual object definition.

For more complex operations, write explicit precondition checks or use migration framework features that verify database state.

# 🗁 Design Backward-Compatible Migrations

Application deployments often involve multiple application instances running different versions simultaneously.

A schema change that immediately removes a column used by older application instances can break a rolling deployment.

Use an expand-and-contract migration strategy.

```mermaid
flowchart TD
    A["Existing Database Schema"] --> B["Expand Schema"]
    B --> C["Deploy Compatible Application"]
    C --> D["Backfill Existing Data"]
    D --> E["Deploy Application Using New Schema"]
    E --> F["Verify Old Schema Is Unused"]
    F --> G["Contract Schema"]
    G --> H["Final Database Schema"]
```

Example sequence:

1. Add a new nullable column.
2. Deploy application code that supports both old and new columns.
3. Backfill existing records.
4. Switch application reads and writes to the new column.
5. Verify that no application instance uses the old column.
6. Remove the old column in a later deployment.

This approach reduces deployment downtime and avoids breaking compatibility during rolling releases.

# 🗁 Handle Large Data Migrations

Large data migrations can cause:

* Long-running transactions.
* Excessive database locks.
* Replication lag.
* Increased disk usage.
* High transaction-log volume.
* Application latency.
* Deployment timeouts.

Avoid performing large transformations in one unbounded transaction when the database and workload require incremental processing.

Example batch strategy:

```sql
UPDATE users
SET normalized_email = LOWER(email)
WHERE id > 0
  AND id <= 10000
  AND normalized_email IS NULL;
```

Continue with subsequent ranges.

A production batch process should:

* Use stable primary-key ranges.
* Track progress.
* Be safe to resume.
* Handle concurrent application writes.
* Commit manageable batches.
* Monitor database performance.
* Verify the final result.

Do not assume that one batch size is suitable for every database and workload.

# 🗁 Test Migrations Before Production

A migration should be tested against a representative database state.

Recommended testing process:

1. Restore a recent production-like database backup in a safe environment.
2. Apply pending migrations.
3. Validate the resulting schema.
4. Run application tests.
5. Test rollback or recovery procedures where supported.
6. Measure migration duration.
7. Inspect locks and database resource usage.
8. Verify compatibility with the deployment strategy.
9. Document operational requirements.
10. Schedule production execution appropriately.

A migration that succeeds against an empty development database may still fail against production data.

# 🗁 Common Migration Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Editing applied migrations | Checksum or history inconsistency | Create a new migration |
| Running migrations repeatedly without inspection | Additional schema conflicts | Inspect actual database state first |
| Ignoring existing data | Constraint violations | Validate and clean data before adding constraints |
| Using destructive reset commands | Data loss | Use controlled forward migrations |
| Running large transformations in one transaction | Long locks and resource pressure | Process data in batches |
| Ignoring migration dependencies | Incorrect execution order | Validate the migration graph |
| Using `--fake` without schema verification | History and schema divergence | Verify actual schema before resolving |
| Assuming all DDL is transactional | Partial schema changes | Understand database-specific DDL behavior |
| Deploying incompatible application versions | Runtime failures | Use backward-compatible migrations |
| Running migrations concurrently | Duplicate execution or lock contention | Coordinate migration execution |

# 🗁 Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Database Migration Failed"] --> B["Identify Failed Migration"]
    B --> C["Inspect Error and Migration History"]
    C --> D["Inspect Actual Database Schema"]
    D --> E{"Were Changes Partially Applied?"}
    E -->|Yes| F["Determine Which Changes Succeeded"]
    E -->|No| G["Investigate Original Failure"]
    F --> H["Plan Safe Recovery"]
    G --> I{"Root Cause Identified?"}
    I -->|No| J["Inspect Permissions, Data, Locks, and SQL"]
    I -->|Yes| H
    J --> H
    H --> K["Correct Schema or Migration"]
    K --> L["Run Migration Recovery Procedure"]
    L --> M["Verify Schema and Migration History"]
    M --> N{"Consistent State?"}
    N -->|Yes| O["Run Application Tests"]
    N -->|No| D
```

# 🗁 Verification Checklist

After resolving a database migration failure, verify:

* [ ] The failed migration has been identified.
* [ ] The complete error message has been recorded.
* [ ] The database engine and version are known.
* [ ] The migration framework and version are known.
* [ ] The migration history has been inspected.
* [ ] The actual database schema has been inspected.
* [ ] Partial schema changes have been identified.
* [ ] Existing data has been checked for constraint violations.
* [ ] Database permissions have been verified.
* [ ] Locking and long-running transactions have been investigated.
* [ ] Migration dependencies have been validated.
* [ ] The migration has been corrected or safely recovered.
* [ ] Migration history matches the actual database state.
* [ ] Application compatibility has been tested.
* [ ] Migration execution has been tested against representative data.
* [ ] Backup and recovery procedures have been verified.
* [ ] Deployment logs show successful completion.
* [ ] Application functionality works with the updated schema.

# 🗁 Summary

Database migration failures occur when schema or data changes cannot be applied successfully.

The cause may be invalid SQL, migration ordering, permission problems, existing data conflicts, database-specific DDL behavior, locking, or inconsistent migration history.

The most effective troubleshooting process is to:

1. Identify the failed migration.
2. Inspect migration logs and history.
3. Examine the actual database schema.
4. Determine whether partial changes occurred.
5. Identify the underlying SQL, data, permission, or locking problem.
6. Recover using the migration framework's documented procedure.
7. Verify that migration history and database state match.
8. Test application compatibility.
9. Validate the migration against production-like data.
10. Monitor the deployment after completion.

The most important principle is to treat migration history and actual database state as separate things that must be reconciled. A migration marked as failed does not necessarily mean that no changes occurred.
