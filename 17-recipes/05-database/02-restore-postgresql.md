# Restore PostgreSQL Database

Restoring a PostgreSQL database means recovering database objects and data from a backup. A restore operation may be required after accidental data deletion, database corruption, server failure, migration, or environment recreation.

PostgreSQL provides different restore procedures depending on the backup format:

* **Plain SQL:** A `.sql` file containing SQL statements, restored with `psql`.
* **Custom archive:** A `.dump` or `.backup` file created with `pg_dump -Fc`, restored with `pg_restore`.
* **Directory archive:** A directory created with `pg_dump -Fd`, restored with `pg_restore`.
* **Tar archive:** A `.tar` archive created with `pg_dump -Ft`, restored with `pg_restore`.

This guide covers safe restoration workflows, database creation, role handling, verification, and common recovery scenarios.

# 🗁 Prerequisites

Before restoring a PostgreSQL database, ensure that:

* PostgreSQL is installed on the target server.
* The PostgreSQL client utilities are available.
* You have access to the backup file.
* You have sufficient privileges to create databases and restore objects.
* The target PostgreSQL version is compatible with the backup.
* You have enough disk space for the restored database.

Check the installed PostgreSQL client version:

```bash
psql --version
pg_restore --version
```

Check whether the PostgreSQL service is running on Ubuntu or Debian:

```bash
sudo systemctl status postgresql
```

Start it if necessary:

```bash
sudo systemctl start postgresql
```

# 🗁 Identify the Backup Format

Choose the restoration utility based on how the backup was created.

| Backup format | Typical file or location | Restore utility |
|---|---|---|
| Plain SQL | `backup.sql` | `psql` |
| Custom | `backup.dump` | `pg_restore` |
| Tar | `backup.tar` | `pg_restore` |
| Directory | `backup_directory/` | `pg_restore` |

A plain SQL backup contains SQL statements and can be inspected with a text editor:

```bash
head -n 20 backup.sql
```

A custom or tar archive can be inspected with:

```bash
pg_restore --list backup.dump
```

For a directory-format backup:

```bash
pg_restore --list backup_directory
```

Do not use `psql` to restore custom, tar, or directory archives. Use `pg_restore` for those formats.

# 🗁 Prepare the Target Database

Connect to PostgreSQL as the administrative operating-system user:

```bash
sudo -u postgres psql
```

Alternatively, connect using a PostgreSQL superuser account:

```bash
psql -U postgres -h localhost -d postgres
```

Create a target database:

```sql
CREATE DATABASE company_db;
```

Exit the PostgreSQL shell:

```sql
\q
```

You can also create the database directly from the terminal:

```bash
sudo -u postgres createdb company_db
```

If the database already exists and must be replaced, first ensure that its existing data can safely be discarded.

Terminate active connections before dropping the database:

```bash
sudo -u postgres psql -d postgres -c "
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'company_db'
  AND pid <> pg_backend_pid();
"
```

Drop and recreate it:

```bash
sudo -u postgres dropdb company_db
sudo -u postgres createdb company_db
```

These commands permanently remove the existing database contents. Confirm the target database name and backup before executing them.

# 🗁 Restore a Plain SQL Backup

A plain SQL backup is typically generated using:

```bash
pg_dump -U postgres -d company_db -f backup.sql
```

Restore it with `psql`:

```bash
psql -U postgres -d company_db -f backup.sql
```

For a local PostgreSQL server using the `postgres` operating-system account:

```bash
sudo -u postgres psql -d company_db -f backup.sql
```

If the backup contains commands that create databases or change connection settings, use the appropriate administrative database and consider whether the dump was created with `pg_dump --create`.

For example:

```bash
sudo -u postgres psql -d postgres -f backup.sql
```

A plain SQL restore executes SQL statements sequentially. If a statement fails, later statements may still execute unless the restore is configured to stop on errors.

Use `ON_ERROR_STOP` to stop processing after the first SQL error:

```bash
sudo -u postgres psql \
  -v ON_ERROR_STOP=1 \
  -d company_db \
  -f backup.sql
```

For a more controlled restore, use a transaction when the SQL dump is compatible with transactional execution:

```bash
sudo -u postgres psql \
  -v ON_ERROR_STOP=1 \
  -1 \
  -d company_db \
  -f backup.sql
```

The `-1` option wraps the restore in a single transaction. It cannot be used with scripts containing commands that cannot run inside a transaction, such as certain database-level operations.

# 🗁 Restore a Custom-Format Backup

Custom-format backups are created with:

```bash
pg_dump -U postgres -d company_db -Fc -f backup.dump
```

Restore the archive using `pg_restore`:

```bash
pg_restore \
  -U postgres \
  -d company_db \
  backup.dump
```

For local administrative access:

```bash
sudo -u postgres pg_restore \
  -d company_db \
  backup.dump
```

Use `--verbose` to display restoration progress:

```bash
sudo -u postgres pg_restore \
  --verbose \
  -d company_db \
  backup.dump
```

To stop after the first restore error:

```bash
sudo -u postgres pg_restore \
  --exit-on-error \
  --verbose \
  -d company_db \
  backup.dump
```

To restore the archive into a newly created database, use:

```bash
sudo -u postgres createdb company_db

sudo -u postgres pg_restore \
  --exit-on-error \
  --verbose \
  -d company_db \
  backup.dump
```

# 🗁 Restore a Custom Backup with Database Creation

If the custom archive was created with database creation information, it may be restored using `--create`.

Example backup:

```bash
pg_dump -U postgres \
  -d company_db \
  --format=custom \
  --create \
  --file=company_db.dump
```

Restore it by connecting to an existing maintenance database:

```bash
sudo -u postgres pg_restore \
  --create \
  --clean \
  --if-exists \
  --exit-on-error \
  -d postgres \
  company_db.dump
```

The `--create` option restores the database itself and then connects to it to restore its contents.

When used with `--create`, the database name stored in the archive is used as the target database name. Ensure that this is the intended destination before running the command.

# 🗁 Restore a Tar-Format Backup

Tar-format backups are created with:

```bash
pg_dump -U postgres \
  -d company_db \
  --format=tar \
  --file=company_db.tar
```

Restore the backup:

```bash
sudo -u postgres pg_restore \
  --exit-on-error \
  --verbose \
  -d company_db \
  company_db.tar
```

Inspect the archive before restoration:

```bash
pg_restore --list company_db.tar
```

# 🗁 Restore a Directory-Format Backup

Directory-format backups are created with:

```bash
pg_dump -U postgres \
  -d company_db \
  --format=directory \
  --file=company_db_backup
```

Restore the directory:

```bash
sudo -u postgres pg_restore \
  --exit-on-error \
  --verbose \
  -d company_db \
  company_db_backup
```

Directory-format backups support parallel dumping and restoration.

Restore using multiple worker processes:

```bash
sudo -u postgres pg_restore \
  --jobs=4 \
  --exit-on-error \
  --verbose \
  -d company_db \
  company_db_backup
```

The `--jobs` option is available for directory and custom archive formats. It can reduce restore time for suitable workloads, but actual performance depends on CPU, storage, database structure, and available resources.

# 🗁 Restore Only Selected Database Objects

Custom, tar, and directory archives allow selective restoration.

List the objects contained in an archive:

```bash
pg_restore --list backup.dump
```

Restore only the schema:

```bash
sudo -u postgres pg_restore \
  --schema-only \
  -d company_db \
  backup.dump
```

Restore only the data:

```bash
sudo -u postgres pg_restore \
  --data-only \
  -d company_db \
  backup.dump
```

Restore a specific schema:

```bash
sudo -u postgres pg_restore \
  --schema=public \
  -d company_db \
  backup.dump
```

Restore a specific table:

```bash
sudo -u postgres pg_restore \
  --table=employees \
  -d company_db \
  backup.dump
```

Restore a table from a particular schema:

```bash
sudo -u postgres pg_restore \
  --schema=public \
  --table=employees \
  -d company_db \
  backup.dump
```

Selective restoration is useful when recovering individual tables or schemas without replacing the entire database.

# 🗁 Handle Database Roles and Ownership

PostgreSQL backups can contain ownership and privilege information.

A restore may fail if the original database roles do not exist on the target server.

Inspect role information on the source server:

```bash
sudo -u postgres psql -c "\du"
```

Create a missing role on the target server:

```sql
CREATE ROLE app_user LOGIN PASSWORD 'strong-password';
```

Assign database privileges:

```sql
GRANT CONNECT ON DATABASE company_db TO app_user;
```

Connect to the target database:

```bash
sudo -u postgres psql -d company_db
```

Grant schema access and object privileges:

```sql
GRANT USAGE ON SCHEMA public TO app_user;

GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_user;

GRANT USAGE, SELECT, UPDATE
ON ALL SEQUENCES IN SCHEMA public
TO app_user;
```

Set default privileges for objects created later by the role that owns those objects:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES TO app_user;
```

Default privileges are associated with the role creating future objects. Run this command under the appropriate object-creating role or use `FOR ROLE` to specify it.

When ownership does not need to be preserved, use `--no-owner`:

```bash
sudo -u postgres pg_restore \
  --no-owner \
  -d company_db \
  backup.dump
```

To avoid restoring archived access-control commands:

```bash
sudo -u postgres pg_restore \
  --no-acl \
  -d company_db \
  backup.dump
```

These options do not automatically create all required application roles or grant every privilege your application needs. Configure ownership and permissions deliberately.

# 🗁 Restore from Another PostgreSQL Server

A backup can be restored to a remote PostgreSQL server.

For a plain SQL backup:

```bash
psql \
  -h 192.168.1.100 \
  -p 5432 \
  -U postgres \
  -d company_db \
  -v ON_ERROR_STOP=1 \
  -f backup.sql
```

For a custom-format backup:

```bash
pg_restore \
  -h 192.168.1.100 \
  -p 5432 \
  -U postgres \
  -d company_db \
  --exit-on-error \
  --verbose \
  backup.dump
```

For password authentication, PostgreSQL may prompt for the password.

You can explicitly request a password prompt:

```bash
pg_restore \
  -W \
  -h 192.168.1.100 \
  -U postgres \
  -d company_db \
  backup.dump
```

For automated environments, use a properly protected `.pgpass` file or another approved secret-management mechanism rather than embedding passwords in command-line arguments.

A `.pgpass` entry follows this format:

```text
hostname:port:database:username:password
```

On Linux, restrict the file permissions:

```bash
chmod 600 ~/.pgpass
```

# 🗁 Restore with a Different Database Name

A custom-format archive can be restored into a database with a different name.

Create the destination database:

```bash
sudo -u postgres createdb company_db_test
```

Restore the archive:

```bash
sudo -u postgres pg_restore \
  --exit-on-error \
  -d company_db_test \
  backup.dump
```

This is useful for testing backups, validating migrations, and creating staging environments.

For plain SQL backups, create the destination database and restore the SQL file into it:

```bash
sudo -u postgres createdb company_db_test

sudo -u postgres psql \
  -v ON_ERROR_STOP=1 \
  -d company_db_test \
  -f backup.sql
```

This assumes the SQL dump does not contain database-specific commands that force restoration into the original database name.

# 🗁 Verify the Restored Database

A successful command exit is not sufficient proof that the restored database is correct.

Connect to the restored database:

```bash
sudo -u postgres psql -d company_db
```

List available tables:

```sql
\dt
```

List schemas:

```sql
\dn
```

List database objects:

```sql
\dt *.*
```

Check database size:

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname)) AS database_size
FROM pg_database
WHERE datname = 'company_db';
```

Check table row counts for important application tables:

```sql
SELECT COUNT(*) FROM public.employees;
```

Check table ownership:

```sql
SELECT
    schemaname,
    tablename,
    tableowner
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;
```

Check indexes:

```sql
SELECT
    schemaname,
    tablename,
    indexname
FROM pg_indexes
WHERE schemaname = 'public'
ORDER BY tablename, indexname;
```

Update planner statistics after a large restore:

```sql
ANALYZE;
```

For a broader database statistics refresh:

```bash
sudo -u postgres vacuumdb \
  --analyze \
  company_db
```

Finally, test application connectivity and execute representative application queries.

# 🗁 Common Restore Errors and Solutions

| Error or symptom | Likely cause | Solution |
|---|---|---|
| `database does not exist` | Target database was not created | Create it or use the appropriate database-creation restore procedure |
| `role does not exist` | Original database role is missing | Create the required role or use `--no-owner` where appropriate |
| `permission denied` | Insufficient database privileges | Restore using an account with the required privileges |
| `already exists` | Objects are already present | Restore into an empty database or use carefully selected cleanup options |
| `unsupported version` | Client utility is incompatible with the archive | Use a compatible or newer PostgreSQL client |
| `could not connect to server` | PostgreSQL is stopped or connection settings are incorrect | Check service status, host, port, and authentication |
| `no space left on device` | Insufficient storage | Free or expand storage before retrying |
| SQL syntax or feature errors | Source and target versions or extensions differ | Review compatibility and install required extensions |
| Restore stops on an object error | A dependency or ownership issue exists | Inspect the first error and resolve the underlying dependency |

For a custom archive, use verbose output to identify the failing object:

```bash
sudo -u postgres pg_restore \
  --verbose \
  --exit-on-error \
  -d company_db \
  backup.dump
```

Do not automatically ignore restore errors in production. A partially restored database may appear usable while missing critical objects or data.

# 🗁 Complete PostgreSQL Restore Workflow

The following example restores a custom-format backup into a clean database.

Assumptions:

* Backup file: `/backup/company_db.dump`
* Database name: `company_db`
* PostgreSQL administrative account: `postgres`
* Target server: local PostgreSQL instance

Check the backup:

```bash
ls -lh /backup/company_db.dump

pg_restore --list /backup/company_db.dump
```

Check PostgreSQL:

```bash
sudo systemctl status postgresql
```

Create the target database:

```bash
sudo -u postgres createdb company_db
```

Restore the backup:

```bash
sudo -u postgres pg_restore \
  --exit-on-error \
  --verbose \
  -d company_db \
  /backup/company_db.dump
```

Refresh database statistics:

```bash
sudo -u postgres vacuumdb \
  --analyze \
  company_db
```

Verify the restored database:

```bash
sudo -u postgres psql -d company_db -c "\dt"
```

Check its size:

```bash
sudo -u postgres psql -d postgres -c "
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname))
FROM pg_database
WHERE datname = 'company_db';
"
```

Run application-level checks before returning the database to production use.

# 🗁 Restoration Process

```mermaid
flowchart TD
    A["Locate PostgreSQL Backup"] --> B["Identify Backup Format"]
    B --> C{"Backup Format?"}
    C -->|"Plain SQL"| D["Restore with psql"]
    C -->|"Custom, Tar, or Directory"| E["Restore with pg_restore"]
    D --> F["Check Restore Errors"]
    E --> F
    F --> G{"Restore Successful?"}
    G -->|"No"| H["Investigate and Resolve Errors"]
    H --> D
    H --> E
    G -->|"Yes"| I["Verify Tables, Data, Roles, and Indexes"]
    I --> J{"Validation Successful?"}
    J -->|"No"| K["Correct Missing Objects or Data"]
    J -->|"Yes"| L["Run Application Tests"]
    L --> M["Return Database to Service"]
```

# 🗁 Best Practices

* Test backups by restoring them regularly to a separate environment.
* Preserve backup files in secure storage with appropriate access permissions.
* Verify backup integrity before starting a production restore.
* Record the backup timestamp, source database, PostgreSQL version, and backup format.
* Restore into a separate database first when investigating recovery problems.
* Use `--exit-on-error` for controlled archive restoration.
* Avoid overwriting production databases until the recovery procedure has been validated.
* Ensure required extensions and roles exist before restoring dependent objects.
* Verify important tables, indexes, constraints, sequences, and application queries.
* Document the restoration procedure and measure the recovery time.
* Protect database credentials and avoid exposing passwords in shell history.
* Keep an independent backup of the current production database before replacing it.

# 🗁 Important Notes

**PostgreSQL version compatibility:** A dump created by a newer PostgreSQL version may use SQL features that an older server does not support. Prefer restoring to the same or a compatible newer server version. PostgreSQL's logical dump tools are generally designed for cross-version migration, but compatibility must still be checked.

**Extensions:** Install required PostgreSQL extensions on the target server before restoring objects that depend on them.

**Large databases:** For large archives, use parallel restoration where supported and ensure sufficient CPU, memory, and storage capacity.

**Point-in-time recovery:** Restoring a `pg_dump` file recovers the database to the state captured by that logical backup. Recovering to a specific moment between backups requires a physical backup and PostgreSQL write-ahead log (WAL) archiving configured for point-in-time recovery.

**Production recovery:** Plan the maintenance window, application downtime, connection handling, validation steps, and rollback procedure before replacing a production database.

# 🗁 Useful Commands Reference

| Task | Command |
|---|---|
| Inspect custom archive | `pg_restore --list backup.dump` |
| Restore plain SQL | `psql -d company_db -f backup.sql` |
| Restore custom archive | `pg_restore -d company_db backup.dump` |
| Restore with verbose output | `pg_restore --verbose -d company_db backup.dump` |
| Stop on first error | `pg_restore --exit-on-error -d company_db backup.dump` |
| Restore schema only | `pg_restore --schema-only -d company_db backup.dump` |
| Restore data only | `pg_restore --data-only -d company_db backup.dump` |
| Ignore ownership | `pg_restore --no-owner -d company_db backup.dump` |
| Ignore archived privileges | `pg_restore --no-acl -d company_db backup.dump` |
| Restore in parallel | `pg_restore --jobs=4 -d company_db backup_directory` |
| Create database | `createdb company_db` |
| Drop database | `dropdb company_db` |
| Analyze database | `vacuumdb --analyze company_db` |

A reliable PostgreSQL restore procedure combines the correct restoration utility, compatible roles and extensions, controlled execution, and post-restore validation. Regularly testing the entire recovery process is the best way to establish that database backups are actually usable.
