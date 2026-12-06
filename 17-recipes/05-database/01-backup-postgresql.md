# Back Up PostgreSQL

PostgreSQL backup is the process of creating a recoverable copy of database data, schema definitions, and other required database objects.

A reliable backup strategy protects applications against accidental data deletion, database corruption, hardware failures, infrastructure outages, and unsuccessful deployments.

PostgreSQL provides several backup mechanisms, including logical backups, physical backups, and continuous archiving. The appropriate method depends on database size, recovery requirements, available storage, and acceptable downtime.

This guide focuses on practical PostgreSQL backup procedures using `pg_dump`, `pg_dumpall`, and related PostgreSQL utilities. It also covers backup formats, compression, remote backups, automation, verification, and operational best practices.

# 🗁 Learning Objectives

By the end of this guide, you will be able to:

* Understand PostgreSQL backup methods.
* Identify the appropriate backup utility.
* Back up individual databases using `pg_dump`.
* Create plain SQL backups.
* Create custom-format and directory-format backups.
* Back up an entire PostgreSQL cluster using `pg_dumpall`.
* Back up database roles and global objects.
* Compress and organize backup files.
* Create backups from remote PostgreSQL servers.
* Automate scheduled backups.
* Verify backup files and monitor backup operations.
* Apply secure backup retention practices.

# 🗁 Prerequisites

You should have:

* PostgreSQL installed or access to a PostgreSQL server.
* PostgreSQL client utilities installed.
* A database account with appropriate backup permissions.
* Access to a secure backup destination.
* Basic knowledge of PostgreSQL databases, roles, schemas, and tables.

Verify the PostgreSQL client version:

```bash
pg_dump --version
psql --version
pg_restore --version
```

Check whether the PostgreSQL service is running on Linux:

```bash
sudo systemctl status postgresql
```

Connect to PostgreSQL:

```bash
sudo -u postgres psql
```

List databases:

```sql
\l
```

Exit the PostgreSQL shell:

```sql
\q
```

# 🗁 Understand PostgreSQL Backup Methods

PostgreSQL supports several backup strategies.

| Backup Method | Utility or Mechanism | Description |
|---|---|---|
| Logical backup | `pg_dump` | Exports one database into a portable logical representation |
| Cluster-wide logical backup | `pg_dumpall` | Exports all databases and cluster-wide objects into SQL |
| Physical backup | `pg_basebackup` | Copies the physical database cluster files |
| Continuous archiving | WAL archiving | Preserves transaction logs for point-in-time recovery |
| Filesystem-level backup | Filesystem or storage snapshots | Captures database storage using a consistency-aware procedure |

Logical backups are suitable for database-level exports, migrations, and selective restoration.

Physical backups are useful for larger databases and recovery strategies that require restoring the database cluster as a unit.

Continuous archiving can be combined with a base backup to support point-in-time recovery.

# 🗁 Understand PostgreSQL Backup Architecture

A logical backup reads database objects and data through PostgreSQL's database interfaces and writes them into a selected backup format.

```mermaid
flowchart TD
    A["PostgreSQL Server"] --> B["Database"]
    B --> C["pg_dump"]
    C --> D{"Backup Format"}
    D --> E["Plain SQL"]
    D --> F["Custom Archive"]
    D --> G["Directory Archive"]
    E --> H[".sql File"]
    F --> I[".dump File"]
    G --> J["Backup Directory"]

    H --> K["Secure Backup Storage"]
    I --> K
    J --> K
```

A typical backup and recovery process:

```mermaid
flowchart TD
    A["PostgreSQL Database"] --> B["Create Backup"]
    B --> C["Validate Backup"]
    C --> D["Store Securely"]
    D --> E["Transfer or Retain"]
    E --> F["Prepare Recovery Environment"]
    F --> G["Restore Backup"]
    G --> H["Verify Database"]
    H --> I["Reconnect Application"]
```

# 🗁 Identify PostgreSQL Backup Utilities

PostgreSQL provides several command-line utilities.

| Utility | Purpose |
|---|---|
| `pg_dump` | Back up a single PostgreSQL database |
| `pg_dumpall` | Back up all databases and global objects as SQL |
| `pg_restore` | Restore custom-format, directory-format, and tar-format archives |
| `psql` | Execute SQL scripts and restore plain SQL dumps |
| `pg_basebackup` | Create a physical base backup of a PostgreSQL cluster |
| `pg_verifybackup` | Verify supported physical base backups |
| `pg_isready` | Check whether a PostgreSQL server accepts connections |

For most database-level backup tasks, `pg_dump` is the primary utility.

# 🗁 Configure PostgreSQL Connection Details

PostgreSQL client utilities can connect using connection parameters.

Common parameters include:

| Parameter | Description |
|---|---|
| `-h` | PostgreSQL server hostname or IP address |
| `-p` | PostgreSQL server port |
| `-U` | Database username |
| `-d` | Database name |
| `-W` | Prompt for a password |
| `-w` | Never prompt for a password |

Example connection:

```bash
psql \
  -h localhost \
  -p 5432 \
  -U app_user \
  -d app_db
```

To check server connectivity:

```bash
pg_isready \
  -h localhost \
  -p 5432 \
  -U app_user
```

A successful readiness check indicates that the server is accepting connections. It does not prove that the supplied database credentials have permission to access a particular database.

# 🗁 Back Up a PostgreSQL Database

Use `pg_dump` to back up an individual database.

Basic syntax:

```bash
pg_dump [connection-options] [database-name] > backup.sql
```

Example:

```bash
pg_dump \
  -h localhost \
  -p 5432 \
  -U postgres \
  -d app_db \
  > app_db_backup.sql
```

The command creates a plain SQL backup.

If the operation succeeds, the file contains SQL statements representing database definitions and data.

Verify the generated file:

```bash
ls -lh app_db_backup.sql
```

Inspect the beginning of the file:

```bash
head -n 20 app_db_backup.sql
```

A plain SQL backup is human-readable and can be restored using `psql`.

# 🗁 Create a Timestamped Backup

Using timestamps prevents new backups from overwriting older files.

Create a backup directory:

```bash
mkdir -p backups/postgresql
```

Generate a timestamp:

```bash
BACKUP_DATE=$(date +%Y-%m-%d_%H-%M-%S)
```

Create the backup:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  > "backups/postgresql/app_db_${BACKUP_DATE}.sql"
```

Example filename:

```text
app_db_2026-12-05_02-00-00.sql
```

Use a consistent naming convention across environments.

# 🗁 Create a Plain SQL Backup

The default `pg_dump` output format is plain SQL.

Create a plain SQL backup explicitly:

```bash
pg_dump \
  --format=plain \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db.sql
```

Equivalent short option:

```bash
pg_dump \
  -Fp \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db.sql
```

Important characteristics:

* Human-readable SQL statements.
* Easy to inspect and process.
* Restored using `psql`.
* Suitable for portable logical exports.
* Does not support selective archive restoration through `pg_restore`.

Plain SQL backups are useful when portability and inspectability are priorities.

# 🗁 Create a Custom-Format Backup

The custom format is useful for flexible restoration.

Create a custom-format backup:

```bash
pg_dump \
  --format=custom \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db.dump
```

Equivalent short option:

```bash
pg_dump \
  -Fc \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db.dump
```

Custom-format characteristics:

* Stored in PostgreSQL archive format.
* Usually more convenient for selective restoration.
* Supports compression.
* Can be restored using `pg_restore`.
* Supports parallel restoration with suitable options.

Inspect the archive:

```bash
pg_restore --list app_db.dump
```

Custom format is a strong default for many PostgreSQL database backup workflows.

# 🗁 Create a Directory-Format Backup

Directory format stores backup data in a directory containing multiple files.

Create a directory-format backup:

```bash
pg_dump \
  --format=directory \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db_backup
```

Equivalent short option:

```bash
pg_dump \
  -Fd \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db_backup
```

Inspect the backup directory:

```bash
ls -lah app_db_backup
```

Directory-format characteristics:

* Stores archive components as separate files.
* Supports parallel dumping.
* Supports parallel restoration.
* Supports selective restoration.
* Requires preserving the entire directory structure.

For large databases, directory format can improve backup throughput by using parallel workers.

# 🗁 Create a Tar-Format Backup

PostgreSQL also supports tar-format archives.

Create a tar-format backup:

```bash
pg_dump \
  --format=tar \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db.tar
```

Equivalent short option:

```bash
pg_dump \
  -Ft \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db.tar
```

Inspect the archive:

```bash
pg_restore --list app_db.tar
```

Tar format supports archive restoration through `pg_restore`, but it does not provide the same parallel restore capability as custom and directory formats.

# 🗁 Compare PostgreSQL Backup Formats

| Format | Option | Output | Restore Utility | Parallel Support |
|---|---|---|---|---|
| Plain | `-Fp` | SQL file | `psql` | No archive-level parallel restore |
| Custom | `-Fc` | Archive file | `pg_restore` | Parallel restore |
| Directory | `-Fd` | Directory | `pg_restore` | Parallel dump and restore |
| Tar | `-Ft` | Tar archive | `pg_restore` | No parallel restore |

Choose the format based on the required recovery workflow.

* Plain format is convenient for SQL inspection and simple imports.
* Custom format is convenient for general-purpose logical backup and flexible restoration.
* Directory format is useful for parallel backup and restore operations.
* Tar format is useful when a tar archive is preferred.

# 🗁 Compress PostgreSQL Backups

Custom and directory formats support compression.

Create a custom-format backup with compression:

```bash
pg_dump \
  -Fc \
  -Z 6 \
  -h localhost \
  -U postgres \
  -d app_db \
  -f app_db.dump
```

The `-Z` option controls compression for supported archive formats.

For plain SQL backups, use an external compression utility.

Create a gzip-compressed backup:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  | gzip > app_db.sql.gz
```

Check the compressed file size:

```bash
ls -lh app_db.sql.gz
```

Inspect compressed SQL without extracting it:

```bash
zcat app_db.sql.gz | head -n 20
```

Compression can reduce storage requirements and transfer time, but it also consumes CPU resources.

# 🗁 Back Up a Specific Schema

Use the `--schema` option to export a selected schema.

Example:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --schema=public \
  -Fc \
  -f public_schema.dump
```

Back up another schema:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --schema=reporting \
  -Fc \
  -f reporting_schema.dump
```

Multiple schemas can be selected by repeating the option:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --schema=public \
  --schema=reporting \
  -Fc \
  -f selected_schemas.dump
```

Schema-specific backups are useful when different application modules have separate ownership or deployment requirements.

# 🗁 Back Up Specific Tables

Use `--table` to back up selected tables.

Example:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --table=public.users \
  -Fc \
  -f users.dump
```

Back up multiple tables:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --table=public.users \
  --table=public.orders \
  -Fc \
  -f selected_tables.dump
```

Table-level backups are useful for selective data recovery and development workflows.

Keep in mind that exporting selected tables may not include every dependent object or prerequisite required for an independent restore.

# 🗁 Exclude Tables or Schemas

Exclude a table:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --exclude-table=public.audit_logs \
  -Fc \
  -f app_db_without_audit.dump
```

Exclude a schema:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --exclude-schema=temporary \
  -Fc \
  -f app_db_without_temporary.dump
```

Multiple exclusions can be specified:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --exclude-table=public.audit_logs \
  --exclude-table=public.debug_logs \
  -Fc \
  -f app_db.dump
```

Exclusions should be documented because they intentionally produce an incomplete representation of the source database.

# 🗁 Back Up Schema Only

To export database structure without table data:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --schema-only \
  -Fc \
  -f app_db_schema.dump
```

This includes database objects such as:

* Tables.
* Views.
* Functions.
* Sequences.
* Indexes.
* Constraints.
* Triggers.
* Schema definitions.

The exact objects included depend on permissions and selected options.

Schema-only backups are useful for reviewing database structure and preparing deployment environments.

# 🗁 Back Up Data Only

To export table data without schema definitions:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  --data-only \
  -Fc \
  -f app_db_data.dump
```

This is useful when the target database already has the required schema.

A data-only restore can fail if the target schema is incompatible or required objects do not exist.

# 🗁 Back Up PostgreSQL Roles and Global Objects

A normal `pg_dump` backup contains one database. It does not include cluster-wide roles and tablespace definitions.

Use `pg_dumpall` to export global objects:

```bash
pg_dumpall \
  -h localhost \
  -U postgres \
  --globals-only \
  > postgres_globals.sql
```

This includes global objects such as:

* Roles.
* Role memberships.
* Tablespace definitions.

Global object backups are important when rebuilding a PostgreSQL environment on another server.

Restore global objects using:

```bash
psql \
  -h localhost \
  -U postgres \
  -d postgres \
  -f postgres_globals.sql
```

The restore account must have the privileges required to create the exported objects.

Review tablespace definitions and filesystem paths before restoring them on another server.

# 🗁 Back Up All PostgreSQL Databases

Use `pg_dumpall` to export all databases and global objects into a plain SQL script.

Example:

```bash
pg_dumpall \
  -h localhost \
  -U postgres \
  > full_cluster_backup.sql
```

Specify a port:

```bash
pg_dumpall \
  -h localhost \
  -p 5432 \
  -U postgres \
  > full_cluster_backup.sql
```

Compress the output:

```bash
pg_dumpall \
  -h localhost \
  -U postgres \
  | gzip > full_cluster_backup.sql.gz
```

`pg_dumpall` is useful when a complete logical export of the PostgreSQL cluster is required.

Important considerations:

* It produces plain SQL output.
* It includes multiple databases and global objects.
* It does not produce a custom-format archive.
* It does not provide a single atomic snapshot across every database.
* It may require appropriate privileges to export all required objects.
* Restoration is generally performed using `psql`.

For large clusters or workloads requiring a consistent cluster-wide recovery point, evaluate physical backup and WAL archiving strategies.

# 🗁 Back Up a Remote PostgreSQL Database

PostgreSQL client utilities can create backups from remote servers.

Example:

```bash
pg_dump \
  -h 192.168.1.100 \
  -p 5432 \
  -U backup_user \
  -d production_db \
  -Fc \
  -f production_db.dump
```

For a hostname:

```bash
pg_dump \
  -h db.example.com \
  -p 5432 \
  -U backup_user \
  -d production_db \
  -Fc \
  -f production_db.dump
```

The database server must permit the connection through its network configuration and authentication rules.

Check connectivity:

```bash
pg_isready \
  -h db.example.com \
  -p 5432 \
  -U backup_user
```

For encrypted network communication, configure PostgreSQL SSL according to the server's certificate and authentication requirements.

Example using SSL mode:

```bash
pg_dump \
  "host=db.example.com port=5432 dbname=production_db user=backup_user sslmode=verify-full" \
  -Fc \
  -f production_db.dump
```

`verify-full` requires a trusted certificate and hostname verification.

# 🗁 Configure Password Authentication Securely

Avoid embedding database passwords directly in shell commands.

Use an interactive password prompt:

```bash
pg_dump \
  -h localhost \
  -U backup_user \
  -W \
  -d app_db \
  -Fc \
  -f app_db.dump
```

For automation, PostgreSQL supports password files.

On Linux, create:

```text
~/.pgpass
```

Example entry:

```text
localhost:5432:app_db:backup_user:your_password
```

Set restrictive permissions:

```bash
chmod 600 ~/.pgpass
```

PostgreSQL ignores password files with overly permissive permissions on supported Unix-like systems.

A password file should be owned by the appropriate user and protected from unauthorized access.

For more advanced environments, use a managed secret store or a secure credential management mechanism.

# 🗁 Understand Backup Permissions

The PostgreSQL account performing a backup needs permission to access the objects being exported.

A database administrator can grant appropriate privileges to a dedicated backup account.

For example:

```sql
CREATE ROLE backup_user
WITH LOGIN
PASSWORD 'replace_with_secure_secret';
```

Grant connection access:

```sql
GRANT CONNECT ON DATABASE app_db TO backup_user;
```

Connect to the target database:

```sql
\c app_db
```

Grant schema usage:

```sql
GRANT USAGE ON SCHEMA public TO backup_user;
```

Grant read access to existing tables:

```sql
GRANT SELECT ON ALL TABLES IN SCHEMA public TO backup_user;
```

Grant sequence access:

```sql
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO backup_user;
```

Grant access to future tables and sequences created by a particular owner:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA public
GRANT SELECT ON TABLES TO backup_user;

ALTER DEFAULT PRIVILEGES
FOR ROLE app_owner
IN SCHEMA public
GRANT SELECT ON SEQUENCES TO backup_user;
```

Default privileges apply to objects subsequently created by the specified role. They do not automatically cover objects created by every other role.

A backup account may also need access to additional schemas, large objects, or other database-specific objects.

For a complete backup, ensure that the selected account can read every required object. Review PostgreSQL version-specific privileges and row-level security behavior when designing the backup role.

# 🗁 Use Parallel Backup for Large Databases

Directory-format backups support parallel workers.

Example:

```bash
pg_dump \
  -Fd \
  -j 4 \
  -h localhost \
  -U postgres \
  -d large_db \
  -f large_db_backup
```

The `-j` option specifies the number of parallel jobs.

Parallel dumping can improve performance when the database contains many large tables and the system has sufficient CPU, memory, and storage throughput.

Important considerations:

* Parallel dumping requires directory format.
* Additional connections are opened to the server.
* The backup account must be able to access the selected objects.
* Resource usage can increase during the operation.
* More workers do not always produce faster backups.

Choose the worker count based on available system resources and database workload.

# 🗁 Understand Backup Consistency

`pg_dump` uses a consistent snapshot of the database for its export.

This means that concurrent database activity does not normally produce a logically inconsistent mixture of table states within that single database dump.

Important considerations:

* Applications can generally remain online during a logical dump.
* Large backups can still increase I/O and resource usage.
* Concurrent schema changes can interfere with backup operations.
* Parallel dumps use synchronized snapshots to maintain consistency across workers.
* A logical dump of one database is not a single atomic snapshot of the entire PostgreSQL cluster.

For application deployments, coordinate database schema changes with backup operations when necessary.

# 🗁 Create a Physical Backup with pg_basebackup

`pg_basebackup` creates a physical copy of a PostgreSQL cluster.

It is commonly used as the base backup component of physical recovery strategies.

Basic example:

```bash
pg_basebackup \
  -h localhost \
  -p 5432 \
  -U replication_user \
  -D /backups/postgresql/base \
  -Fp \
  -Xs \
  -P
```

Option descriptions:

| Option | Purpose |
|---|---|
| `-h` | PostgreSQL server hostname |
| `-p` | PostgreSQL server port |
| `-U` | Replication connection username |
| `-D` | Destination directory |
| `-Fp` | Plain directory output format |
| `-Xs` | Stream required WAL during backup |
| `-P` | Display progress |

The destination directory must satisfy PostgreSQL's requirements for physical backup output.

The replication account needs appropriate replication privileges, and the server must be configured to allow the replication connection.

Example role:

```sql
CREATE ROLE replication_user
WITH REPLICATION LOGIN
PASSWORD 'replace_with_secure_secret';
```

Physical backup configuration also depends on PostgreSQL server settings, authentication rules, available storage, and version compatibility.

A physical base backup is not equivalent to a `pg_dump` export. It represents the database cluster's physical storage and has different restore requirements.

# 🗁 Understand WAL Archiving

PostgreSQL uses Write-Ahead Logging (WAL) to record database changes.

WAL archiving preserves completed WAL segments so they can be used for recovery.

Conceptual architecture:

```mermaid
flowchart TD
    A["PostgreSQL Database"] --> B["WAL Generation"]
    B --> C["WAL Segments"]
    C --> D["Archive Command"]
    D --> E["WAL Archive Storage"]
    F["Physical Base Backup"] --> G["Backup Storage"]
    E --> H["Recovery Environment"]
    G --> H
    H --> I["Replay WAL Records"]
    I --> J["Recovered Database"]
```

WAL archiving is commonly used with physical base backups for point-in-time recovery.

The general configuration involves:

* Enabling WAL archiving.
* Defining an archive destination.
* Implementing a reliable archive command.
* Monitoring archive failures.
* Taking and retaining base backups.
* Preserving the WAL segments required for the desired recovery window.

A typical configuration concept:

```ini
wal_level = replica
archive_mode = on
archive_command = 'test ! -f /archive/%f && cp %p /archive/%f'
```

This example illustrates the mechanism. A production archive command must handle permissions, failures, retries, storage capacity, and secure off-server retention.

Do not delete WAL segments required by an active recovery chain.

# 🗁 Verify PostgreSQL Backup Files

A successful backup command should be followed by verification.

Check the file:

```bash
ls -lh app_db.dump
```

Inspect a custom archive:

```bash
pg_restore --list app_db.dump
```

Check a plain SQL file:

```bash
head -n 30 app_db.sql
```

Check a gzip archive:

```bash
gzip -t app_db.sql.gz
```

Check the command exit status:

```bash
echo $?
```

A zero exit status indicates that the previous command completed successfully.

For stronger validation, restore the backup into an isolated test database and verify:

* Expected schemas exist.
* Tables and indexes are present.
* Required data is available.
* Sequences and constraints are correct.
* Functions and triggers are present.
* Application queries work as expected.

A backup file's existence alone does not prove that it is recoverable.

# 🗁 Generate Backup Checksums

Checksums help detect accidental file corruption during storage or transfer.

Generate a SHA-256 checksum:

```bash
sha256sum app_db.dump > app_db.dump.sha256
```

Verify the checksum:

```bash
sha256sum -c app_db.dump.sha256
```

Example output:

```text
app_db.dump: OK
```

For a directory-format backup, create a checksum manifest for its files:

```bash
find app_db_backup -type f -print0 \
  | sort -z \
  | xargs -0 sha256sum > app_db_backup.sha256
```

Verify the files later from the directory containing the backup:

```bash
sha256sum -c app_db_backup.sha256
```

Checksums help detect corruption but do not prove that a backup can be successfully restored.

# 🗁 Transfer PostgreSQL Backups to Another Server

Use `scp` to transfer a backup file securely over SSH.

Example:

```bash
scp app_db.dump \
  backup_user@192.168.1.200:/backups/postgresql/
```

Use `rsync` for efficient transfers:

```bash
rsync -avh --progress \
  app_db.dump \
  backup_user@192.168.1.200:/backups/postgresql/
```

For directory-format backups:

```bash
rsync -avh --progress \
  app_db_backup/ \
  backup_user@192.168.1.200:/backups/postgresql/app_db_backup/
```

Preserve the complete directory structure of directory-format backups.

After transfer, verify the checksum on the destination server.

# 🗁 Create an Automated PostgreSQL Backup Script

A backup script can standardize recurring database backups.

Create:

```text
postgres-backup.sh
```

Script:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

DB_HOST="localhost"
DB_PORT="5432"
DB_NAME="app_db"
DB_USER="backup_user"

BACKUP_DIR="/var/backups/postgresql"
BACKUP_DATE=$(date +%Y-%m-%d_%H-%M-%S)

BACKUP_FILE="${BACKUP_DIR}/${DB_NAME}_${BACKUP_DATE}.dump"

mkdir -p "$BACKUP_DIR"

echo "Starting PostgreSQL backup..."

pg_dump \
  -h "$DB_HOST" \
  -p "$DB_PORT" \
  -U "$DB_USER" \
  -d "$DB_NAME" \
  -Fc \
  -f "$BACKUP_FILE"

if [[ ! -s "$BACKUP_FILE" ]]; then
    echo "Backup file is missing or empty."
    exit 1
fi

sha256sum "$BACKUP_FILE" > "${BACKUP_FILE}.sha256"

echo "Backup completed successfully."
echo "Backup file: $BACKUP_FILE"
echo "Checksum: ${BACKUP_FILE}.sha256"

ls -lh "$BACKUP_FILE"
```

Make it executable:

```bash
chmod +x postgres-backup.sh
```

Run it:

```bash
./postgres-backup.sh
```

The script uses a PostgreSQL password file or another supported credential mechanism for non-interactive authentication.

# 🗁 Add Backup Retention

Old backups consume storage space. A retention policy controls how long backup files are kept.

For example, retain timestamped `.dump` backups for 30 days.

Add this command after successful backup creation:

```bash
find "$BACKUP_DIR" \
  -type f \
  -name "${DB_NAME}_*.dump" \
  -mtime +30 \
  -delete
```

Remove checksum files belonging to expired backups:

```bash
find "$BACKUP_DIR" \
  -type f \
  -name "${DB_NAME}_*.dump.sha256" \
  -mtime +30 \
  -delete
```

For production systems, retention should be designed around recovery objectives, regulatory requirements, backup verification, and available storage.

Do not delete the only valid recovery copy of a database.

# 🗁 Schedule Backups with Cron

Open the user's crontab:

```bash
crontab -e
```

Schedule a daily backup at 02:00:

```cron
0 2 * * * /usr/local/bin/postgres-backup.sh >> /var/log/postgres-backup.log 2>&1
```

Schedule a backup every six hours:

```cron
0 */6 * * * /usr/local/bin/postgres-backup.sh >> /var/log/postgres-backup.log 2>&1
```

Use absolute paths in scheduled scripts because cron may execute with a limited environment.

Ensure that:

* The scheduled user can access the backup directory.
* PostgreSQL credentials are available securely.
* The required PostgreSQL client utilities are in the execution path.
* Backup logs are monitored.
* Backup failures generate an operational alert.

# 🗁 Back Up Multiple PostgreSQL Databases

A PostgreSQL cluster may contain several independent databases.

List databases:

```bash
psql \
  -h localhost \
  -U postgres \
  -d postgres \
  -c '\l'
```

Create a shell script to back up each connectable database:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

DB_HOST="localhost"
DB_PORT="5432"
DB_USER="backup_user"

BACKUP_DIR="/var/backups/postgresql"
BACKUP_DATE=$(date +%Y-%m-%d_%H-%M-%S)

mkdir -p "$BACKUP_DIR"

DATABASES=$(psql \
  -h "$DB_HOST" \
  -p "$DB_PORT" \
  -U "$DB_USER" \
  -d postgres \
  -Atc "SELECT datname
        FROM pg_database
        WHERE datallowconn
          AND NOT datistemplate;")

while IFS= read -r DB_NAME; do
    [[ -z "$DB_NAME" ]] && continue

    echo "Backing up database: $DB_NAME"

    pg_dump \
      -h "$DB_HOST" \
      -p "$DB_PORT" \
      -U "$DB_USER" \
      -d "$DB_NAME" \
      -Fc \
      -f "${BACKUP_DIR}/${DB_NAME}_${BACKUP_DATE}.dump"

done <<< "$DATABASES"

echo "Database backup process completed."
```

This example assumes the backup account can connect to every selected database and read all required objects.

It creates individual database backups rather than a single cluster-wide atomic snapshot.

For complete cluster recovery, include global objects and consider a physical backup strategy.

# 🗁 Monitor Backup Operations

Backup automation should report success and failure clearly.

Useful monitoring information includes:

| Metric | Purpose |
|---|---|
| Backup status | Detect successful and failed operations |
| Backup duration | Identify unusual performance changes |
| Backup size | Detect unexpected changes in exported data |
| Last successful backup | Confirm that recent recovery points exist |
| Storage utilization | Prevent backup destination exhaustion |
| Checksum verification | Detect file corruption |
| Restore test status | Confirm actual recoverability |
| Retention status | Verify that the retention policy is applied |

A backup process should fail visibly when the export, verification, or storage operation fails.

For production systems, send monitoring results to a centralized logging or alerting platform.

# 🗁 Troubleshoot Common Backup Problems

**1. Password authentication failed**

Example:

```text
pg_dump: error: connection to server failed:
FATAL: password authentication failed for user "backup_user"
```

Check the username and password.

Test connectivity:

```bash
psql \
  -h localhost \
  -U backup_user \
  -d app_db
```

Check password file permissions:

```bash
ls -l ~/.pgpass
```

Set the correct permissions:

```bash
chmod 600 ~/.pgpass
```

**2. Connection refused**

Example:

```text
connection to server at "localhost",
port 5432 failed: Connection refused
```

Check PostgreSQL service status:

```bash
sudo systemctl status postgresql
```

Check server readiness:

```bash
pg_isready -h localhost -p 5432
```

Confirm that the hostname, port, and server listening configuration are correct.

**3. Permission denied for a table**

Example:

```text
pg_dump: error: query failed:
ERROR: permission denied for table users
```

The backup account may not have sufficient privileges.

Review the database grants:

```sql
\dp public.users
```

Grant the required access:

```sql
GRANT SELECT ON public.users TO backup_user;
```

Review other schemas, tables, sequences, and large objects as required.

**4. Backup file is empty**

Check the command exit status:

```bash
echo $?
```

Check file size:

```bash
ls -lh app_db.dump
```

Run the command again while capturing errors:

```bash
pg_dump \
  -h localhost \
  -U postgres \
  -d app_db \
  -Fc \
  -f app_db.dump \
  2> backup-error.log
```

Inspect the error log:

```bash
cat backup-error.log
```

**5. pg_dump and server versions are incompatible**

Example:

```text
pg_dump: error:
aborting because of server version mismatch
```

Check the client version:

```bash
pg_dump --version
```

Check the server version:

```sql
SELECT version();
```

Use a compatible `pg_dump` client. In general, `pg_dump` can dump servers of the same or older major version, but it cannot dump from a server newer than its own major version.

Review the compatibility requirements for the installed PostgreSQL release.

**6. Backup directory already exists**

Directory-format backups require a suitable destination directory.

Check the path:

```bash
ls -lah app_db_backup
```

Choose a new destination or intentionally manage the existing backup after confirming it is no longer needed.

Do not overwrite or remove an existing valid backup accidentally.

**7. Disk space is insufficient**

Check available space:

```bash
df -h
```

Check backup directory usage:

```bash
du -sh /var/backups/postgresql
```

Choose a larger backup destination, review retention policies, or use an appropriate compression strategy.

**8. Remote connection fails**

Check:

* Server hostname and port.
* Network connectivity.
* Firewall rules.
* PostgreSQL `listen_addresses`.
* Client authentication rules in `pg_hba.conf`.
* SSL requirements.
* Backup account privileges.

Test readiness:

```bash
pg_isready \
  -h db.example.com \
  -p 5432
```

**9. Backup succeeds but restoration fails**

Inspect the archive:

```bash
pg_restore --list app_db.dump
```

Check the PostgreSQL server and client versions.

Perform a test restoration in an isolated environment and review the restore error output.

A successful export does not guarantee that every target environment is compatible with the backup.

# 🗁 PostgreSQL Backup Best Practices

* Use `pg_dump` for logical backups of individual databases.
* Prefer custom format for flexible database restoration.
* Use directory format when parallel backup and restore are beneficial.
* Use `pg_dumpall` when cluster-wide logical exports are required.
* Include global objects such as roles in recovery planning.
* Use `pg_basebackup` and WAL archiving when physical recovery or PITR is required.
* Keep backups outside the primary database server.
* Encrypt backup files when they contain sensitive information.
* Use dedicated backup accounts with appropriate privileges.
* Store credentials securely.
* Use timestamped filenames.
* Apply a documented retention policy.
* Verify backup checksums after transfer.
* Monitor backup duration, size, and exit status.
* Test restoration regularly.
* Coordinate backups with schema changes and maintenance windows.
* Keep multiple recovery copies in separate failure domains.
* Document backup and recovery procedures.

# 🗁 PostgreSQL Backup Command Reference

| Task | Command |
|---|---|
| Plain SQL backup | `pg_dump -Fp -d app_db -f app_db.sql` |
| Custom-format backup | `pg_dump -Fc -d app_db -f app_db.dump` |
| Directory-format backup | `pg_dump -Fd -d app_db -f app_db_backup` |
| Tar-format backup | `pg_dump -Ft -d app_db -f app_db.tar` |
| Schema-only backup | `pg_dump --schema-only -d app_db -f schema.sql` |
| Data-only backup | `pg_dump --data-only -d app_db -f data.sql` |
| Specific schema backup | `pg_dump --schema=public -d app_db -f public.sql` |
| Specific table backup | `pg_dump --table=public.users -d app_db -f users.sql` |
| All databases | `pg_dumpall -f all_databases.sql` |
| Global objects | `pg_dumpall --globals-only -f globals.sql` |
| Inspect custom archive | `pg_restore --list app_db.dump` |
| Physical base backup | `pg_basebackup -D /backups/base -Fp -Xs -P` |
| Check server readiness | `pg_isready -h localhost -p 5432` |

# 🗁 Complete Backup Workflow

```mermaid
flowchart TD
    A["Start Backup Operation"] --> B["Identify Database and Requirements"]
    B --> C["Check Server and Client Versions"]
    C --> D["Verify Permissions and Connectivity"]
    D --> E["Choose Backup Format"]
    E --> F["Create Timestamped Backup"]
    F --> G{"Backup Command Successful?"}

    G -->|"No"| H["Record Error and Notify Operator"]
    G -->|"Yes"| I["Verify File and Archive"]
    I --> J["Generate Checksum"]
    J --> K["Transfer to Secure Storage"]
    K --> L["Apply Retention Policy"]
    L --> M["Schedule Restore Test"]
    M --> N["Document Backup Status"]
    N --> O["Complete"]
```

# 🗁 Summary

PostgreSQL offers flexible backup mechanisms for different database sizes and recovery requirements.

Use `pg_dump` for individual database backups, choosing plain, custom, directory, or tar format according to the intended restoration workflow. Use `pg_dumpall` when a cluster-wide logical export and global objects are required. For physical recovery and point-in-time recovery, use an appropriate `pg_basebackup` and WAL archiving strategy.

A reliable backup process includes secure credentials, timestamped files, checksums, off-server storage, retention management, monitoring, and regular restoration testing.

The most important principle is that a backup is only useful when it can be restored successfully.
