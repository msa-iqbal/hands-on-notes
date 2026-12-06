# Migrate PostgreSQL Database

PostgreSQL database migration is the process of transferring database structures and data from one PostgreSQL environment to another. Common scenarios include moving from a development server to production, migrating between hosting providers, upgrading infrastructure, consolidating databases, or moving to a new PostgreSQL server.

A reliable migration requires more than copying tables. It must account for schemas, roles, privileges, extensions, sequences, indexes, constraints, large objects, database settings, and application connectivity.

This guide covers practical migration strategies using PostgreSQL utilities such as `pg_dump`, `pg_restore`, and `pg_dumpall`.

# 🗁 Migration Strategies

Choose a migration strategy based on database size, downtime tolerance, PostgreSQL versions, network connectivity, and operational requirements.

| Strategy | Description | Typical use case |
|---|---|---|
| Logical dump and restore | Export database objects and data, then restore them on the destination | Small and medium databases |
| Custom-format dump and restore | Create a compressed archive and restore selectively | Flexible migrations |
| Plain SQL migration | Export SQL statements and execute them on the destination | Portable SQL-based migration |
| Direct streaming migration | Stream a dump through a network connection into the destination | Environments with reliable connectivity |
| Replication-based migration | Keep the destination synchronized using replication | Large databases requiring minimal downtime |

# 🗁 Migration Architecture

A typical logical migration follows this process:

```mermaid
flowchart TD
    A["Source PostgreSQL Server"] --> B["Inspect Source Database"]
    B --> C["Export Roles and Database"]
    C --> D["Transfer Backup Files"]
    D --> E["Prepare Destination Server"]
    E --> F["Create Roles and Permissions"]
    F --> G["Restore Database"]
    G --> H["Validate Schema and Data"]
    H --> I{"Validation Passed?"}
    I -->|No| J["Investigate and Correct"]
    J --> G
    I -->|Yes| K["Update Application Connection"]
    K --> L["Monitor Destination"]
```

# 🗁 Prerequisites

Before starting, collect the required information about both environments.

Source environment:

* Source hostname or IP address.
* PostgreSQL port, usually `5432`.
* Database name.
* Database owner and required roles.
* PostgreSQL version.
* Installed extensions.
* Database size and available backup storage.
* Application dependencies and connection settings.

Destination environment:

* Destination hostname or IP address.
* PostgreSQL port.
* PostgreSQL version.
* Available disk space.
* Required extensions and system packages.
* Administrative access for creating roles and databases.
* Network access from the source or migration workstation.

Check the PostgreSQL client version:

```bash
pg_dump --version
pg_restore --version
psql --version
```

For logical migration, use a `pg_dump` version compatible with the source server. A newer `pg_dump` can generally dump older PostgreSQL servers, but it cannot dump a server newer than its own major version. Restore compatibility also depends on the source and destination versions. Review PostgreSQL's version compatibility documentation before migrating between major versions.

# 🗁 Inspect the Source Database

Connect to the source server:

```bash
psql -h SOURCE_HOST -p 5432 -U postgres -d postgres
```

List databases:

```sql
\l
```

Inspect database sizes:

```sql
SELECT
    datname AS database_name,
    pg_size_pretty(pg_database_size(datname)) AS database_size
FROM pg_database
WHERE datistemplate = false
ORDER BY pg_database_size(datname) DESC;
```

List roles:

```sql
\du
```

List installed extensions in the target database:

```sql
SELECT
    extname AS extension_name,
    extversion AS extension_version
FROM pg_extension
ORDER BY extname;
```

Inspect the current database:

```sql
SELECT
    current_database() AS database_name,
    current_user AS connected_user,
    version() AS server_version;
```

Inspect schemas:

```sql
SELECT schema_name
FROM information_schema.schemata
ORDER BY schema_name;
```

Inspect tables and approximate row counts:

```sql
SELECT
    schemaname,
    relname AS table_name,
    n_live_tup AS estimated_rows
FROM pg_stat_user_tables
ORDER BY schemaname, relname;
```

The row counts from `pg_stat_user_tables` are estimates, not exact counts.

# 🗁 Check PostgreSQL Version Compatibility

On the source server:

```sql
SELECT version();
```

On the destination server:

```sql
SELECT version();
```

Logical dumps are generally suitable for migration between PostgreSQL major versions, subject to compatibility requirements for extensions, SQL features, and application code.

Physical backups and physical replication have stricter version and platform compatibility requirements. Do not treat a physical data directory as a portable logical backup.

For a major-version migration, verify:

* Supported source and destination version combinations.
* Extension availability and compatibility.
* Deprecated or changed SQL features.
* Collation and locale compatibility.
* Application driver compatibility.
* Required changes to configuration parameters.

# 🗁 Export Global Roles and Privileges

A database dump does not include cluster-wide roles and tablespaces. Export global objects separately when the destination must preserve them.

Export roles and other global objects:

```bash
pg_dumpall
    -h SOURCE_HOST
    -p 5432
    -U postgres
    --globals-only
    --file=globals.sql
```

The resulting file may contain:

* Role definitions.
* Role memberships.
* Role attributes.
* Tablespace definitions.

Global exports can contain sensitive role information and configuration details. Store them securely and restrict access.

Inspect the exported SQL before restoring it. In particular, review tablespace paths and role definitions because the destination may use different storage paths or security policies.

If you only need selected roles, create them explicitly on the destination instead of restoring all global objects.

# 🗁 Export a Database Using Custom Format

The custom archive format is a flexible choice for most logical migrations. It supports compression, selective restoration, and parallel restore.

Create a backup:

```bash
pg_dump
    -h SOURCE_HOST
    -p 5432
    -U postgres
    -d app_database
    -F c
    -Z 6
    -f app_database.dump
```

Options:

| Option | Description |
|---|---|
| `-h` | Source PostgreSQL host |
| `-p` | PostgreSQL port |
| `-U` | Database user |
| `-d` | Database name |
| `-F c` | Custom archive format |
| `-Z 6` | Compression level |
| `-f` | Output file |

For a larger database, monitor the dump process and ensure enough disk space is available.

Verify the archive:

```bash
pg_restore --list app_database.dump
```

Check its size:

```bash
ls -lh app_database.dump
```

# 🗁 Export a Database Using Plain SQL

A plain SQL dump contains SQL statements that can be executed with `psql`.

```bash
pg_dump
    -h SOURCE_HOST
    -p 5432
    -U postgres
    -d app_database
    --no-owner
    --no-acl
    -f app_database.sql
```

This example omits ownership and access-control commands. It is useful when destination roles differ from source roles and privileges will be configured separately.

To preserve ownership and privileges, omit `--no-owner` and `--no-acl`, then ensure the required roles exist on the destination.

Plain SQL dumps can be restored with `psql`:

```bash
psql
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    -v ON_ERROR_STOP=1
    -f app_database.sql
```

The `ON_ERROR_STOP` setting makes `psql` stop when an SQL error occurs instead of continuing through the rest of the script.

# 🗁 Transfer Backup Files

Transfer the database archive and global objects file to the destination or a secure migration workstation.

Using `scp`:

```bash
scp app_database.dump globals.sql
    migration_user@DESTINATION_HOST:/var/backups/postgresql/
```

Using `rsync`:

```bash
rsync -avh --progress
    app_database.dump globals.sql
    migration_user@DESTINATION_HOST:/var/backups/postgresql/
```

Verify the transferred files:

```bash
ssh migration_user@DESTINATION_HOST
    'ls -lh /var/backups/postgresql/'
```

For stronger integrity verification, calculate checksums before and after transfer.

On the source:

```bash
sha256sum app_database.dump globals.sql
```

On the destination:

```bash
cd /var/backups/postgresql
sha256sum app_database.dump globals.sql
```

The corresponding checksum values should match.

# 🗁 Prepare the Destination PostgreSQL Server

Connect to the destination server:

```bash
psql -h DESTINATION_HOST -p 5432 -U postgres -d postgres
```

Check the server version:

```sql
SELECT version();
```

Check available databases:

```sql
\l
```

Check available disk space from the operating system:

```bash
df -h
```

Ensure that the destination has:

* Sufficient storage for the restored database and temporary operations.
* The required PostgreSQL extensions.
* Appropriate database encoding and locale settings.
* Correct authentication and network access.
* Suitable memory and connection settings.
* Required roles and permissions.

Install required extensions using the destination operating system's package manager when necessary. Some extensions require additional shared libraries before they can be created inside a database.

# 🗁 Restore Global Roles

Restore global objects before restoring the database when the dump depends on source roles or tablespaces.

```bash
psql
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d postgres
    -v ON_ERROR_STOP=1
    -f /var/backups/postgresql/globals.sql
```

If the source and destination environments differ, review the global SQL file first.

For example, a tablespace might reference a source-specific directory:

```sql
CREATE TABLESPACE app_tablespace
LOCATION '/old-server/postgresql/tablespace';
```

The directory may not exist on the destination. Adjust the tablespace configuration to match the destination's storage layout.

If restoring all global objects is unnecessary, create only the required destination roles:

```sql
CREATE ROLE app_user
    WITH LOGIN
    PASSWORD 'REPLACE_WITH_SECURE_PASSWORD';

CREATE ROLE reporting_user
    WITH LOGIN
    PASSWORD 'REPLACE_WITH_SECURE_PASSWORD';
```

Use a secure password-management process rather than storing real passwords in migration scripts or shell history.

# 🗁 Create the Destination Database

Create the database with the intended owner and locale configuration.

```sql
CREATE DATABASE app_database
    WITH OWNER = app_user
    ENCODING = 'UTF8'
    TEMPLATE = template0;
```

`template0` provides a clean template and is useful when selecting an encoding or locale that differs from the default template.

If the source database uses a specific locale, inspect it before migration and configure the destination accordingly. For example:

```sql
CREATE DATABASE app_database
    WITH OWNER = app_user
    ENCODING = 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    TEMPLATE = template0;
```

The locale must be available on the destination operating system. Locale configuration is platform-dependent and should be verified before creating the database.

# 🗁 Restore a Custom-Format Archive

Restore the archive into the destination database:

```bash
pg_restore
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    --verbose
    /var/backups/postgresql/app_database.dump
```

If ownership and privileges should be preserved, ensure the required source roles exist on the destination.

If ownership should be assigned according to the destination environment, use:

```bash
pg_restore
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    --no-owner
    --no-acl
    --verbose
    /var/backups/postgresql/app_database.dump
```

Then assign ownership and privileges explicitly.

For example:

```sql
ALTER DATABASE app_database OWNER TO app_user;

GRANT CONNECT ON DATABASE app_database TO app_user;
```

Connect to the database and configure schema privileges:

```sql
GRANT USAGE, CREATE ON SCHEMA public TO app_user;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_user;

GRANT USAGE, SELECT, UPDATE
ON ALL SEQUENCES IN SCHEMA public
TO app_user;
```

Configure default privileges for objects created in the future. Run these commands as the role that will create those objects:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES TO app_user;

ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT USAGE, SELECT, UPDATE
ON SEQUENCES TO app_user;
```

Default privileges apply to objects created by the role executing the `ALTER DEFAULT PRIVILEGES` statement. They do not automatically apply to objects created by every other role.

# 🗁 Restore with Parallel Jobs

Custom and directory archive formats support parallel restoration.

For example:

```bash
pg_restore
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    --jobs=4
    --verbose
    /var/backups/postgresql/app_database.dump
```

The `--jobs` option allows multiple restore workers to process eligible archive entries concurrently.

Use a reasonable worker count based on:

* Available CPU cores.
* Disk I/O capacity.
* Memory.
* Destination database workload.
* Connection limits.
* Lock contention.

Parallel restore is not guaranteed to improve performance in every environment. Monitor the destination server while restoring.

# 🗁 Restore a Plain SQL Dump

For a plain SQL dump, use `psql` instead of `pg_restore`.

```bash
psql
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    -v ON_ERROR_STOP=1
    -f /var/backups/postgresql/app_database.sql
```

If the SQL dump contains database creation commands, connect to an appropriate maintenance database and ensure the commands match the destination environment.

A plain SQL dump created with `pg_dump` normally contains statements for the selected database, not the cluster-wide roles and tablespaces. Those global objects must be handled separately when required.

# 🗁 Direct Migration Between Servers

For environments with reliable network connectivity, a dump can be streamed directly from the source to the destination.

Using a custom archive is not directly compatible with streaming into `psql`. For a plain SQL stream, use:

```bash
pg_dump
    -h SOURCE_HOST
    -p 5432
    -U postgres
    -d app_database
    --no-owner
    --no-acl
| psql
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    -v ON_ERROR_STOP=1
```

This approach avoids creating an intermediate dump file, but it has important limitations:

* A network interruption can interrupt the migration.
* The command does not automatically provide a reusable backup artifact.
* The destination database must already exist.
* Global roles and tablespaces are not transferred.
* Error handling and recovery require additional planning.

For important production migrations, a verified backup file is generally easier to audit and retry.

# 🗁 Migrate Selected Schemas

To migrate only selected schemas, create a custom-format dump using `--schema`.

```bash
pg_dump
    -h SOURCE_HOST
    -p 5432
    -U postgres
    -d app_database
    -F c
    --schema=public
    -f public_schema.dump
```

Restore the selected schema:

```bash
pg_restore
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    --verbose
    public_schema.dump
```

Schema selection does not automatically include every dependency outside the selected schema. Review cross-schema references, extensions, roles, and other dependencies before using a partial migration.

# 🗁 Migrate Selected Tables

To export specific tables:

```bash
pg_dump
    -h SOURCE_HOST
    -p 5432
    -U postgres
    -d app_database
    -F c
    -t public.users
    -t public.orders
    -f selected_tables.dump
```

Restore them:

```bash
pg_restore
    -h DESTINATION_HOST
    -p 5432
    -U postgres
    -d app_database
    --verbose
    selected_tables.dump
```

When migrating selected tables, consider related foreign keys, sequences, indexes, triggers, functions, and referenced objects. A partial dump may not contain all required dependencies.

# 🗁 Handle Extensions and Large Objects

Extensions must be available on the destination server.

List source extensions:

```sql
SELECT
    extname,
    extversion
FROM pg_extension
ORDER BY extname;
```

Create an extension when it is not already included in the restored database:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

The extension's package and compatible version must be installed on the destination before this command succeeds.

PostgreSQL logical dumps include large objects by default. If the application uses large objects, validate them after restoration and ensure that the relevant application permissions are preserved.

# 🗁 Validate the Migrated Database

A successful restore command does not prove that the migration is complete. Validate the destination before changing application traffic.

Connect to the destination:

```bash
psql -h DESTINATION_HOST -p 5432 -U postgres -d app_database
```

Check database identity:

```sql
SELECT
    current_database(),
    current_user,
    version();
```

List schemas:

```sql
\dn
```

List tables:

```sql
\dt *.*
```

List extensions:

```sql
SELECT extname, extversion
FROM pg_extension
ORDER BY extname;
```

Check table sizes:

```sql
SELECT
    schemaname,
    relname AS table_name,
    pg_size_pretty(
        pg_total_relation_size(
            format('%I.%I', schemaname, relname)::regclass
        )
    ) AS total_size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(
    format('%I.%I', schemaname, relname)::regclass
) DESC;
```

Check estimated row counts:

```sql
SELECT
    schemaname,
    relname AS table_name,
    n_live_tup AS estimated_rows
FROM pg_stat_user_tables
ORDER BY schemaname, relname;
```

Refresh planner statistics after a large restore:

```sql
ANALYZE;
```

Test application-level queries and workflows. Verify that:

* Required tables and schemas exist.
* Important records are present.
* Foreign-key relationships are valid.
* Sequences generate expected values.
* Views, functions, and triggers work.
* Extensions are available.
* Application roles can access the required objects.
* Application connections succeed.
* Critical read and write operations behave correctly.

For high-assurance migrations, compare exact row counts or application-specific checksums for critical tables. Estimated statistics are useful for quick inspection but are not a substitute for exact validation.

# 🗁 Update Application Connection Settings

After validating the destination, update the application's database connection configuration.

Example environment variables:

```env
DB_HOST=DESTINATION_HOST
DB_PORT=5432
DB_NAME=app_database
DB_USER=app_user
DB_PASSWORD=REPLACE_WITH_SECURE_PASSWORD
```

A PostgreSQL connection URI may look like:

```text
postgresql://app_user:PASSWORD@DESTINATION_HOST:5432/app_database
```

Use your application's secret-management system to store credentials. Do not commit production credentials to source control.

For production cutover:

1. Put the application into maintenance mode or stop writes if required.
2. Perform the final migration or synchronization step.
3. Validate the destination again.
4. Update the application's database connection settings.
5. Restart or redeploy application services.
6. Verify application health and critical workflows.
7. Monitor database connections, errors, and performance.
8. Keep the source database available according to the rollback plan.

# 🗁 Minimize Downtime for Large Databases

A standard dump-and-restore migration requires a consistent snapshot, but application writes that occur after the dump begins are not automatically transferred to the destination.

For databases with strict downtime requirements, consider logical replication or another controlled synchronization strategy.

A high-level logical replication migration may follow this process:

```mermaid
flowchart TD
    A["Prepare Source and Destination"] --> B["Create Compatible Schema"]
    B --> C["Configure Publication on Source"]
    C --> D["Configure Subscription on Destination"]
    D --> E["Initial Table Synchronization"]
    E --> F["Replicate Ongoing Changes"]
    F --> G["Monitor Replication Lag"]
    G --> H["Stop Application Writes"]
    H --> I["Wait for Changes to Catch Up"]
    I --> J["Validate Destination"]
    J --> K["Switch Application Connections"]
```

Logical replication requires careful planning:

* The publication and subscription must be configured correctly.
* Schema definitions and required objects need separate management.
* Sequences are not automatically synchronized by logical replication.
* Large objects are not replicated by built-in logical replication.
* DDL changes require a separate deployment strategy.
* Replication lag must be monitored.
* The final cutover must prevent writes from diverging between environments.

For a production migration, test the complete process in a staging environment before scheduling the final cutover.

# 🗁 Common Migration Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Role does not exist | Global roles were not migrated | Restore global objects or create required roles |
| Permission denied | Ownership or grants differ | Correct ownership and privileges |
| Extension is unavailable | Destination package is missing | Install a compatible extension package |
| Tablespace location does not exist | Source-specific path was restored | Configure a valid destination tablespace |
| Collation mismatch | Destination locale differs | Create the database with compatible locale settings |
| Version-related errors | Incompatible server or extension versions | Review PostgreSQL and extension compatibility |
| Duplicate object errors | Destination already contains conflicting objects | Use a clean destination or plan object replacement |
| Restore fails on one statement | SQL or environment incompatibility | Inspect the error and correct the underlying issue |
| Sequences generate duplicate IDs | Sequence state is incorrect | Verify and synchronize sequence values |
| Application cannot connect | Network, authentication, or configuration issue | Check connectivity, `pg_hba.conf`, credentials, and connection settings |
| Slow queries after migration | Planner statistics are missing or configuration differs | Run `ANALYZE` and review query plans |

# 🗁 Post-Migration Maintenance

After a successful migration:

Run `ANALYZE` to refresh planner statistics:

```sql
ANALYZE;
```

Review database connections:

```sql
SELECT
    datname,
    usename,
    application_name,
    client_addr,
    state,
    count(*) AS connections
FROM pg_stat_activity
GROUP BY
    datname,
    usename,
    application_name,
    client_addr,
    state
ORDER BY connections DESC;
```

Check database activity:

```sql
SELECT
    pid,
    usename,
    datname,
    state,
    wait_event_type,
    wait_event,
    query_start,
    query
FROM pg_stat_activity
WHERE datname = 'app_database'
ORDER BY query_start;
```

Review:

* Database performance and query latency.
* Connection pool configuration.
* Disk utilization and growth.
* Autovacuum activity.
* Scheduled jobs and background workers.
* Monitoring and alerting.
* Backup and restore procedures.
* Application logs and database errors.

Create a fresh backup of the destination after migration and verify that the new backup can be restored.

# 🗁 Production Migration Checklist

Use this checklist before considering the migration complete.

* [ ] Source and destination PostgreSQL versions verified.
* [ ] Database size and storage requirements checked.
* [ ] Required extensions identified and installed.
* [ ] Roles and memberships reviewed.
* [ ] Tablespaces and locale requirements reviewed.
* [ ] Database backup completed.
* [ ] Backup archive integrity verified.
* [ ] Backup transferred securely.
* [ ] Destination database prepared.
* [ ] Roles and permissions configured.
* [ ] Database restored successfully.
* [ ] Schemas, tables, indexes, and constraints verified.
* [ ] Sequences and large objects checked.
* [ ] Critical data validated.
* [ ] Application connectivity tested.
* [ ] Final synchronization completed if applicable.
* [ ] Application traffic switched to the destination.
* [ ] Monitoring and performance reviewed.
* [ ] Rollback plan retained.
* [ ] Destination backup completed and tested.

# 🗁 Recommended Migration Workflow

For a typical small or medium production database, the following workflow provides a practical balance between reliability and operational simplicity:

1. Inspect the source database, roles, extensions, and version.
2. Confirm destination compatibility and available resources.
3. Export global roles and required tablespaces.
4. Create a custom-format database archive.
5. Verify the archive and transfer it securely.
6. Prepare the destination server and database.
7. Restore roles and database objects.
8. Validate schema, data, permissions, and application behavior.
9. Schedule a controlled cutover and prevent unplanned writes.
10. Perform a final migration or synchronization step.
11. Switch application connections and monitor the destination.
12. Keep the original environment available until the migration is accepted.
13. Configure and test backups for the destination.

# 🗁 Reference Commands

| Task | Command |
|---|---|
| Check PostgreSQL version | `psql --version` |
| Export global objects | `pg_dumpall --globals-only -f globals.sql` |
| Create custom backup | `pg_dump -F c -d app_database -f app_database.dump` |
| Create plain SQL dump | `pg_dump -d app_database -f app_database.sql` |
| Inspect custom archive | `pg_restore --list app_database.dump` |
| Restore custom archive | `pg_restore -d app_database app_database.dump` |
| Restore SQL dump | `psql -d app_database -f app_database.sql` |
| Restore with parallel jobs | `pg_restore -j 4 -d app_database app_database.dump` |
| Check database size | `SELECT pg_size_pretty(pg_database_size('app_database'));` |
| Refresh statistics | `ANALYZE;` |

# 🗁 Further Reading

* PostgreSQL documentation: [Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
* PostgreSQL documentation: [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
* PostgreSQL documentation: [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
* PostgreSQL documentation: [pg_dumpall](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
* PostgreSQL documentation: [Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
* PostgreSQL documentation: [CREATE DATABASE](https://www.postgresql.org/docs/current/sql-createdatabase.html)

A successful PostgreSQL migration is not simply a completed restore command. It is a verified transfer of the database's required data, objects, permissions, dependencies, and operational behavior, followed by a controlled application cutover and a tested backup strategy.
