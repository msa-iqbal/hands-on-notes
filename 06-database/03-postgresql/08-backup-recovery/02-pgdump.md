# PostgreSQL pg_dump

`pg_dump` is a PostgreSQL command-line utility used to create logical backups of individual databases.

It exports database objects and data into a backup file that can later be restored using `psql` or `pg_restore`, depending on the selected output format.

`pg_dump` provides flexible backup options, including:

* Plain SQL scripts.
* Custom archive format.
* Directory archive format.
* Tar archive format.
* Schema-only backups.
* Data-only backups.
* Selective table backups.
* Selective schema backups.
* Parallel dump operations.

It is particularly useful for database migration, development environments, scheduled backups, and selective recovery.

# 🗁 How pg_dump Works

`pg_dump` connects to a running PostgreSQL server and exports a consistent logical representation of the requested database.

It does not require stopping the database server.

A simplified workflow:

```text
       PostgreSQL Server
              |
              v
           pg_dump
              |
              v
       Read Database Objects
              |
              v
        Export Database
              |
              v
         Backup File
              |
              v
        Storage Location
```

`pg_dump` uses a consistent snapshot of the database, so concurrent transactions do not normally cause the dump to contain an arbitrary mixture of database states.

It does not block ordinary readers or writers in the way an exclusive database lock would.

However, schema-changing operations can conflict with a dump, and the backup process consumes database and storage resources.

# 🗁 Basic Syntax

The general syntax is:

```bash
pg_dump [OPTIONS] [DBNAME]
```

Example:

```bash
pg_dump company_db > company_db.sql
```

This creates a plain SQL backup named `company_db.sql`.

The connection parameters can also be provided explicitly:

```bash
pg_dump \
    -h localhost \
    -p 5432 \
    -U postgres \
    -d company_db \
    -f company_db.sql
```

Important options:

| Option | Description |
| --- | --- |
| `-h` | PostgreSQL server hostname |
| `-p` | PostgreSQL server port |
| `-U` | Database username |
| `-d` | Database name |
| `-f` | Output file |
| `-F` | Output format |
| `-v` | Verbose output |
| `-W` | Prompt for password |
| `-Z` | Compression level where supported |
| `--no-password` | Never prompt for a password |

The connection options are similar to those used by other PostgreSQL client utilities.

# 🗁 Plain SQL Format

Plain SQL is the default output format.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -f company_db.sql
```

The resulting file contains SQL statements for recreating database objects and restoring data.

A simplified example of generated SQL:

```sql
CREATE TABLE public.employees (
    id integer NOT NULL,
    name text,
    department text
);

COPY public.employees (id, name, department)
FROM stdin;

1    Alice    Engineering
2    Bob      Marketing
\.
```

The actual output may include additional statements for ownership, privileges, constraints, indexes, sequences, and other objects.

Restore a plain SQL dump using `psql`:

```bash
psql \
    -U postgres \
    -d company_db \
    -f company_db.sql
```

Plain SQL dumps are convenient because they can be inspected and executed using standard SQL client tools.

They are not restored using `pg_restore`.

# 🗁 Custom Archive Format

Custom format is one of the most flexible `pg_dump` formats.

Use `-F c`:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -F c \
    -f company_db.backup
```

The custom archive format provides:

* Selective object restoration.
* Compression.
* Parallel restoration with `pg_restore`.
* Archive inspection.
* Flexible restoration ordering.

Restore it using `pg_restore`:

```bash
pg_restore \
    -U postgres \
    -d company_db \
    company_db.backup
```

Custom format is commonly used for operational database backups.

# 🗁 Directory Format

Directory format creates an archive directory containing multiple files.

Use `-F d`:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -F d \
    -f company_db_backup
```

Example structure:

```text
company_db_backup/
├── toc.dat
├── 1234.dat.gz
├── 1235.dat.gz
├── 1236.dat.gz
└── ...
```

The actual filenames and number of data files depend on the database contents.

Directory format supports parallel dump operations:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -F d \
    -j 4 \
    -f company_db_backup
```

Here:

* `-F d` selects directory format.
* `-j 4` uses four parallel workers.

Directory format is useful for large databases where parallel backup operations can reduce backup time.

# 🗁 Tar Format

Tar format creates a tar archive.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -F t \
    -f company_db.tar
```

Restore it using:

```bash
pg_restore \
    -U postgres \
    -d company_db \
    company_db.tar
```

Tar format supports selective restoration but does not support parallel dumping or parallel restoration.

# 🗁 Backup Format Comparison

| Format | Option | Output | Restore Tool | Parallel Restore |
| --- | --- | --- | --- | --- |
| Plain | `-F p` | SQL file | `psql` | No |
| Custom | `-F c` | Archive file | `pg_restore` | Yes |
| Directory | `-F d` | Directory | `pg_restore` | Yes |
| Tar | `-F t` | Tar archive | `pg_restore` | No |

Plain format is useful for portability and inspection.

Custom format is useful for flexible restoration.

Directory format is useful for parallel backup and restoration.

Tar format is useful when a tar-based archive is preferred.

# 🗁 Schema-Only Backup

A schema-only backup exports database definitions without table data.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    --schema-only \
    -f schema.sql
```

It can include:

* Tables.
* Indexes.
* Constraints.
* Views.
* Functions.
* Triggers.
* Sequences.
* Other schema definitions.

This is useful when preparing a database structure for a development environment or reviewing database definitions.

# 🗁 Data-Only Backup

A data-only backup exports table data without the schema definitions.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    --data-only \
    -f data.sql
```

This is useful when the target database already has the required structure.

The destination must contain compatible tables and other required objects.

# 🗁 Backup a Specific Table

Use `-t` or `--table` to select a table.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -t employees \
    -f employees.sql
```

Specify a schema-qualified table:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -t public.employees \
    -f employees.sql
```

You can include multiple tables:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -t public.employees \
    -t public.departments \
    -f selected_tables.sql
```

Important considerations:

* Table selection does not automatically include every related object.
* Dependencies such as referenced tables may need separate handling.
* A selected-table dump is not necessarily a complete database backup.
* Restore may require the destination schema and dependencies to exist.

# 🗁 Exclude a Table

Use `-T` or `--exclude-table` to exclude tables.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -T public.audit_logs \
    -f company_db.sql
```

Exclude multiple tables:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -T public.audit_logs \
    -T public.temporary_data \
    -f company_db.sql
```

This is useful when certain data is not required in a particular backup.

# 🗁 Backup a Specific Schema

Use `-n` or `--schema` to select a schema.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -n public \
    -f public_schema.sql
```

Multiple schemas can be selected:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -n public \
    -n reporting \
    -f selected_schemas.sql
```

Schema selection does not automatically include every external dependency.

# 🗁 Exclude a Schema

Use `-N` or `--exclude-schema`.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -N audit \
    -f company_db.sql
```

This excludes objects belonging to the selected schema.

# 🗁 Compression

Archive formats support compression.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -F c \
    -Z 6 \
    -f company_db.backup
```

The `-Z` option specifies a compression level where supported by the selected format and PostgreSQL version.

For directory format, compression can be configured using the supported compression options.

Compression can reduce storage usage but may increase CPU consumption and backup duration.

# 🗁 Parallel Backup

Parallel dumping is supported with directory format.

Example:

```bash
pg_dump \
    -U postgres \
    -d company_db \
    -F d \
    -j 4 \
    -f company_db_backup
```

The `-j` option specifies the number of parallel jobs.

Benefits:

* Faster backups for suitable workloads.
* Better utilization of available resources.
* Reduced backup duration for large databases.

Important considerations:

* Parallel dumping requires directory format.
* Each worker uses a separate database connection.
* The database server must support the additional workload.
* Parallel workers can increase resource consumption.
* The selected tables and their dependencies must be handled correctly.

# 🗁 Backup Using Environment Variables

PostgreSQL client utilities support environment variables for connection configuration.

Example:

```bash
export PGHOST=localhost
export PGPORT=5432
export PGUSER=postgres
export PGDATABASE=company_db

pg_dump -F c -f company_db.backup
```

This avoids repeating connection options.

On Windows PowerShell:

```powershell
$env:PGHOST = "localhost"
$env:PGPORT = "5432"
$env:PGUSER = "postgres"
$env:PGDATABASE = "company_db"

pg_dump -F c -f company_db.backup
```

Environment variables can simplify scripts, but they should be managed carefully when credentials are involved.

# 🗁 Password Handling

Avoid embedding database passwords directly in shell commands.

Command-line arguments can be exposed through shell history or process inspection.

A common PostgreSQL approach is the password file:

```text
~/.pgpass
```

Example entry:

```text
hostname:port:database:username:password
```

Example:

```text
localhost:5432:company_db:postgres:your_password
```

On Unix-like systems, restrict permissions:

```bash
chmod 600 ~/.pgpass
```

On Windows, PostgreSQL expects the password file in the user's application data directory and applies Windows-specific permission requirements.

Another option is to use `PGPASSFILE` to specify an alternate password file.

For interactive use, `-W` prompts for a password:

```bash
pg_dump -W -U postgres -d company_db -F c -f company_db.backup
```

# 🗁 Backup All Databases

`pg_dump` exports one database per invocation.

To export all databases and global objects in a cluster as a logical SQL script, use `pg_dumpall`.

Example:

```bash
pg_dumpall \
    -U postgres \
    -f all_databases.sql
```

This includes database definitions and global objects such as roles and tablespaces.

The resulting file is a plain SQL script.

It is not a custom archive that can be restored using `pg_restore`.

# 🗁 Inspect a Backup Archive

For custom, directory, and tar archive formats, use `pg_restore --list`.

Example:

```bash
pg_restore --list company_db.backup
```

This displays the archive's table of contents.

You can use this information to inspect the objects included in the backup.

You can also save the table of contents:

```bash
pg_restore --list company_db.backup > backup_contents.txt
```

This is useful for reviewing backup contents before restoration.

# 🗁 Restore a Plain SQL Backup

Plain SQL dumps are restored with `psql`.

Create the destination database if it does not exist:

```bash
createdb -U postgres company_db_restore
```

Restore the SQL file:

```bash
psql \
    -U postgres \
    -d company_db_restore \
    -f company_db.sql
```

For a script that should stop when an SQL error occurs:

```bash
psql \
    -U postgres \
    -d company_db_restore \
    -v ON_ERROR_STOP=1 \
    -f company_db.sql
```

The `ON_ERROR_STOP` variable makes `psql` stop processing the script after an error instead of continuing with subsequent commands.

# 🗁 Restore a Custom Archive

Custom archives are restored with `pg_restore`.

Create a destination database:

```bash
createdb -U postgres company_db_restore
```

Restore the archive:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    company_db.backup
```

Restore with multiple workers:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    -j 4 \
    company_db.backup
```

Parallel restoration is supported for custom and directory archive formats.

# 🗁 Restore with Clean Options

When restoring into an existing database, `--clean` requests that objects be dropped before being recreated.

Example:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --clean \
    company_db.backup
```

Use `--if-exists` with `--clean` to avoid errors when objects do not exist:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --clean \
    --if-exists \
    company_db.backup
```

These options can remove existing objects.

Review the destination and archive contents before using them.

# 🗁 Restore Ownership and Privileges

By default, dump files can include ownership and privilege-related statements.

During restoration, these statements may fail if the target roles do not exist or the restoring role lacks the necessary permissions.

Use `--no-owner` to avoid restoring original ownership:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --no-owner \
    company_db.backup
```

Use `--no-acl` to skip access-control commands:

```bash
pg_restore \
    -U postgres \
    -d company_db_restore \
    --no-acl \
    company_db.backup
```

These options are useful when restoring into development or staging environments with different role configurations.

# 🗁 Common pg_dump Errors

**Connection Refused**

Example:

```text
connection to server failed: Connection refused
```

Possible causes:

* PostgreSQL is not running.
* Incorrect host.
* Incorrect port.
* Server is not listening on the requested interface.
* Firewall rules block the connection.

**Authentication Failed**

Example:

```text
FATAL: password authentication failed
```

Possible causes:

* Incorrect username or password.
* Incorrect authentication configuration.
* Wrong connection target.

**Permission Denied**

Possible causes:

* Insufficient privileges to read selected objects.
* Missing permissions on tables or schemas.
* Restricted access to certain database objects.

**No Space Left on Device**

Possible causes:

* Insufficient destination storage.
* Backup files growing larger than expected.
* Temporary storage exhaustion.

**Version Compatibility Problems**

Logical dumps are intended to support migrations across compatible PostgreSQL versions, but compatibility is not unlimited.

A `pg_dump` client cannot dump a server newer than its own major version.

For reliable migrations, use a `pg_dump` version that is the same as or newer than the source server, and test restoration with the target PostgreSQL version.

# 🗁 Backup Automation Example

A simple shell script can automate a daily custom-format backup.

```bash
#!/usr/bin/env bash

set -euo pipefail

DB_NAME="company_db"
DB_USER="postgres"

BACKUP_DIR="/var/backups/postgresql"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")

BACKUP_FILE="${BACKUP_DIR}/${DB_NAME}_${TIMESTAMP}.backup"

mkdir -p "$BACKUP_DIR"

pg_dump \
    -U "$DB_USER" \
    -d "$DB_NAME" \
    -F c \
    -f "$BACKUP_FILE"

echo "Backup completed: $BACKUP_FILE"
```

The script:

* Creates a backup directory if necessary.
* Generates a timestamp.
* Creates a custom-format backup.
* Stops on command failure.
* Reports successful completion.

For production use, also implement:

* Secure credential management.
* Backup verification.
* Retention cleanup.
* Logging.
* Monitoring and alerting.
* Off-site backup storage.
* Restore testing.

# 🗁 Important pg_dump Considerations

* `pg_dump` backs up one database at a time.
* It does not include cluster-wide roles and tablespaces.
* `pg_dumpall` can export all databases and global objects.
* Plain SQL dumps are restored with `psql`.
* Archive formats are restored with `pg_restore`.
* Parallel dumping requires directory format.
* Custom and directory formats support parallel restoration.
* Table and schema selection can omit required dependencies.
* A successful dump should be followed by verification.
* Keep database backups outside the production data directory.
* Protect backup files with appropriate encryption and permissions.
* Use a consistent backup and recovery procedure.

# 🗁 Practical Exercises

**Exercise: Create a Plain SQL Backup**

* Create a database named `company_db`.
* Insert sample tables and records.
* Run `pg_dump` using plain SQL format.
* Inspect the resulting SQL file.
* Restore it into another database.

**Exercise: Create a Custom Archive**

* Back up `company_db` using `-F c`.
* Inspect the archive using `pg_restore --list`.
* Restore it into `company_db_restore`.
* Compare the original and restored databases.

**Exercise: Create a Schema-Only Backup**

* Export only the schema.
* Restore it into an empty database.
* Verify that tables and indexes exist.
* Confirm that table data was not exported.

**Exercise: Create a Data-Only Backup**

* Export only table data.
* Prepare a destination database with compatible schema definitions.
* Restore the data.
* Verify the row counts.

**Exercise: Selective Backup**

* Back up one table.
* Back up one schema.
* Exclude an audit table.
* Inspect each backup.
* Explain the limitations of selective backups.

**Exercise: Parallel Backup**

* Create a directory-format backup.
* Use four parallel jobs.
* Compare backup duration with a single-job backup.
* Observe CPU, memory, and database resource consumption.

**Exercise: Automate Backups**

* Create a backup script.
* Add timestamps to filenames.
* Configure secure authentication.
* Add logging and error handling.
* Implement a retention policy.
* Schedule the script using an operating-system scheduler.

# 🗁 Knowledge Check

* What is `pg_dump`?
* What is the difference between `pg_dump` and `pg_dumpall`?
* What is the default output format of `pg_dump`?
* Which format is suitable for selective restoration?
* Which format supports parallel dumping?
* How do you create a schema-only backup?
* How do you create a data-only backup?
* How do you back up a specific table?
* How do you exclude a table?
* How do you back up a specific schema?
* What is the purpose of `pg_restore --list`?
* Why are plain SQL dumps restored with `psql`?
* What does `--no-owner` do?
* What does `--no-acl` do?
* Why should passwords not be embedded in shell commands?
* What does `ON_ERROR_STOP` do?
* Why should selective backups be checked for dependencies?
* Why should automated backups include verification and retention?

# 🗁 Key Takeaways

* `pg_dump` creates logical backups of individual PostgreSQL databases.
* It supports plain, custom, directory, and tar output formats.
* Plain SQL backups are restored with `psql`.
* Archive backups are restored with `pg_restore`.
* Schema-only and data-only backups support selective export requirements.
* Table and schema filters provide additional backup flexibility.
* Directory format supports parallel dumping.
* Custom and directory formats support parallel restoration.
* `pg_dumpall` handles cluster-wide logical exports and global objects.
* Backup automation should include secure credentials, verification, retention, and recovery testing.

# 🗁 Further Reading

* [PostgreSQL pg_dump Documentation](https://www.postgresql.org/docs/current/app-pgdump.html)
* [PostgreSQL pg_restore Documentation](https://www.postgresql.org/docs/current/app-pgrestore.html)
* [PostgreSQL pg_dumpall Documentation](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
* [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
* [PostgreSQL Password File](https://www.postgresql.org/docs/current/libpq-pgpass.html)
* [PostgreSQL Client Environment Variables](https://www.postgresql.org/docs/current/libpq-envars.html)
