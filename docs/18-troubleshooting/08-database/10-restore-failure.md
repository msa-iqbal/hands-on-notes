# Database Restore Failure

A database restore failure occurs when a database backup cannot be successfully recovered into a database server or when the restoration process produces an incomplete, inconsistent, or unusable database.

Database restoration is a critical part of disaster recovery. It is used to recover from data loss, hardware failures, accidental deletion, database corruption, failed deployments, and infrastructure incidents.

A restore operation may fail before it starts, during execution, or after the database appears to have been restored.

Common symptoms include:

* Restore commands return errors.
* Backup files cannot be opened.
* Database restoration stops before completion.
* Database remains in a restoring or recovery state.
* SQL statements fail during import.
* Missing tables, indexes, or stored procedures after restoration.
* Database users or permissions are missing.
* Transaction log restoration fails.
* Point-in-time recovery cannot reach the requested timestamp.
* Database reports corruption after restoration.
* Application cannot connect to the restored database.
* Foreign-key or constraint violations occur.
* Database version incompatibility errors appear.
* Insufficient disk space interrupts restoration.
* Restore duration is significantly longer than expected.

Common causes include:

* Corrupted or incomplete backup files.
* Incorrect backup format.
* Missing backup dependencies.
* Database version incompatibility.
* Insufficient disk space.
* Incorrect database credentials.
* Missing permissions.
* Invalid restore commands.
* Incorrect file paths.
* Incomplete transaction log or WAL sequences.
* Database encryption key unavailable.
* Existing database objects conflict with restored objects.
* Database engine configuration problems.
* Interrupted network transfers.
* Storage failures.
* Incorrect recovery options.
* Unsupported backup compression or encryption settings.

A restore operation should never be considered successful merely because the command completed. The restored database must be checked for integrity, completeness, accessibility, and application compatibility.

# 🗁 Understand Database Restoration

Database restoration is the process of rebuilding a database from backup data.

Depending on the backup strategy, restoration may involve:

* Full database backup.
* Differential backup.
* Incremental backup.
* Transaction log backups.
* Write-Ahead Log (WAL) files.
* Binary log files.
* Database configuration and metadata.
* Encryption keys and certificates.
* Roles, users, and permissions.

The required files and execution order depend on the database engine and backup strategy.

# 🗁 Understand the Restore Workflow

```mermaid
flowchart TD
    A["Start Restore Process"] --> B["Identify Backup and Recovery Point"]
    B --> C["Validate Backup Availability"]
    C --> D{"Backup Accessible?"}
    D -->|No| E["Resolve Storage or Access Problem"]
    D -->|Yes| F["Verify Backup Format and Integrity"]
    F --> G{"Backup Valid?"}
    G -->|No| H["Locate Another Valid Backup"]
    G -->|Yes| I["Prepare Target Database Environment"]
    I --> J["Check Version, Capacity, and Permissions"]
    J --> K["Execute Restore"]
    K --> L{"Restore Completed?"}
    L -->|No| M["Inspect Restore Error"]
    M --> N["Correct Root Cause"]
    N --> K
    L -->|Yes| O["Run Database Integrity Checks"]
    O --> P{"Integrity Valid?"}
    P -->|No| Q["Investigate and Recover"]
    P -->|Yes| R["Validate Schema, Data, and Access"]
    R --> S["Test Application Connectivity"]
    S --> T["Record Recovery Result"]
```

# 🗁 Initial Troubleshooting Procedure

Before attempting another restore:

1. Record the complete restore error message.
2. Identify the database engine and version.
3. Identify the backup utility and version.
4. Confirm the backup type.
5. Identify the intended recovery point.
6. Check whether all required backup files are available.
7. Verify backup integrity.
8. Check available disk space.
9. Confirm target database permissions.
10. Check the database server logs.
11. Determine whether the previous restore partially completed.
12. Preserve the original backup files.
13. Avoid overwriting a working database without an approved recovery plan.

For production recovery, document the current database state before making changes.

# 🗁 Check Backup File Availability

On Linux:

```bash
ls -lh /var/backups/
```

Inspect a specific backup:

```bash
stat /var/backups/appdb.dump
```

Check filesystem capacity:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

On Windows, inspect the backup directory:

```powershell
Get-ChildItem "D:\SQLBackups"
```

Check available volumes:

```powershell
Get-Volume
```

Confirm that:

* The backup file exists.
* The file size is reasonable.
* The file is readable.
* The file transfer completed.
* The required backup chain is available.
* The backup is stored in the expected location.

# 🗁 Verify Backup Checksums

If a checksum was generated during backup, verify it before restoration.

For SHA-256:

```bash
sha256sum -c appdb.dump.sha256
```

Generate a checksum for comparison:

```bash
sha256sum appdb.dump
```

For compressed backups:

```bash
gzip -t appdb.sql.gz
```

A checksum mismatch indicates that the file differs from the recorded checksum.

Do not restore a backup with unexplained integrity failures.

A matching checksum confirms consistency with the recorded checksum, but it does not prove that the backup contains all required database objects or can be restored successfully.

# 🗁 Check Database Server Availability

A database restore may fail because the target database service is unavailable.

For PostgreSQL:

```bash
pg_isready -h localhost -p 5432
```

For MySQL:

```bash
mysqladmin -h localhost -u root -p ping
```

For SQL Server, inspect the service:

```powershell
Get-Service -Name "MSSQLSERVER"
```

For a named SQL Server instance:

```powershell
Get-Service -Name "MSSQL$INSTANCE"
```

Verify that the database service is running and accepting connections before starting the restore.

# 🗁 Check Restore Permissions

The restore account must have sufficient privileges.

Depending on the database engine and restore operation, required permissions may include:

* Database creation privileges.
* Schema modification privileges.
* Table and index creation privileges.
* Ownership or administrative privileges.
* Permission to restore database files.
* Permission to access backup storage.
* Permission to create roles or users.

Use a dedicated recovery account with appropriate permissions.

Avoid granting unrestricted administrative access to an application account merely to bypass a restore error.

# 🗁 Check Database Version Compatibility

A backup created by one database version may not be directly restorable into another version.

Check the source and target database versions.

For PostgreSQL:

```bash
psql --version
pg_dump --version
pg_restore --version
```

For MySQL:

```bash
mysql --version
mysqldump --version
```

For SQL Server:

```sql
SELECT @@VERSION;
```

Review the database vendor's compatibility documentation before restoring across major versions.

A logical backup may offer more flexibility for cross-version migration than a physical backup, but compatibility still depends on database features, extensions, and data types.

# 🗁 Troubleshoot PostgreSQL Restore Failures

PostgreSQL supports logical restoration through `psql` and `pg_restore`, while physical recovery uses base backups and WAL files.

# 🗁 Identify PostgreSQL Backup Format

PostgreSQL supports several `pg_dump` output formats.

| Format | Restore utility |
|---|---|
| Plain SQL | `psql` |
| Custom archive | `pg_restore` |
| Directory archive | `pg_restore` |
| Tar archive | `pg_restore` |

Inspect a custom-format backup:

```bash
pg_restore -l appdb.dump
```

If the archive cannot be listed, investigate file corruption, incomplete transfer, or format incompatibility.

# 🗁 Restore PostgreSQL Plain SQL Backup

Create a target database:

```bash
createdb -h localhost -U postgres appdb_restore
```

Restore the SQL file:

```bash
psql \
  -h localhost \
  -U postgres \
  -d appdb_restore \
  -v ON_ERROR_STOP=1 \
  -f appdb.sql
```

`ON_ERROR_STOP=1` instructs `psql` to stop when an SQL error occurs.

Check the command exit status:

```bash
echo $?
```

A return value of `0` indicates that the command completed successfully.

Review the output and logs for warnings or errors.

# 🗁 Restore PostgreSQL Custom Archive

Create a new database:

```bash
createdb -h localhost -U postgres appdb_restore
```

Restore the custom-format archive:

```bash
pg_restore \
  -h localhost \
  -U postgres \
  -d appdb_restore \
  --verbose \
  appdb.dump
```

To stop on the first restore error:

```bash
pg_restore \
  -h localhost \
  -U postgres \
  -d appdb_restore \
  --exit-on-error \
  --verbose \
  appdb.dump
```

For a clean restoration into an existing database, PostgreSQL provides options such as `--clean` and `--if-exists`.

Use them carefully because they can drop existing database objects.

A safer approach for troubleshooting is to restore into a newly created test database rather than replacing the production database immediately.

# 🗁 Restore PostgreSQL Global Objects

A database backup created with `pg_dump` does not include cluster-wide objects such as roles and tablespaces.

If global objects were separately backed up:

```bash
psql -h localhost -U postgres -f globals.sql
```

Review the SQL file before executing it.

Restoring global objects can affect existing roles and tablespaces. Resolve naming conflicts and environment-specific settings before applying it to a production cluster.

# 🗁 Troubleshoot PostgreSQL Ownership Errors

A restore may fail because the original database owner does not exist on the target server.

Typical error:

```text
ERROR: role "old_owner" does not exist
```

For a logical restore, consider:

```bash
pg_restore \
  -h localhost \
  -U postgres \
  -d appdb_restore \
  --no-owner \
  appdb.dump
```

The `--no-owner` option prevents restoration of original ownership assignments.

Objects will be owned according to the restore execution context or other applicable ownership settings.

If specific ownership is required, create the necessary roles or apply ownership changes after restoration.

# 🗁 Troubleshoot PostgreSQL Permission Errors

Typical errors include:

```text
ERROR: permission denied for schema public
```

Check the current role:

```sql
SELECT current_user;
```

Inspect database privileges:

```sql
SELECT
    datname,
    datacl
FROM pg_database
WHERE datname = 'appdb_restore';
```

Inspect schema privileges:

```sql
SELECT
    schema_name,
    schema_owner
FROM information_schema.schemata;
```

Grant only the required permissions.

Example:

```sql
GRANT CONNECT, CREATE, TEMPORARY
ON DATABASE appdb_restore
TO app_restore_user;
```

For production environments, verify the intended ownership and privilege model instead of granting unnecessary permissions.

# 🗁 Troubleshoot PostgreSQL Extension Errors

A restored database may depend on extensions that are not installed on the target server.

Inspect extensions in the source backup or source database:

```sql
SELECT
    extname,
    extversion
FROM pg_extension;
```

Check installed extension availability on the target server:

```sql
SELECT
    name,
    default_version,
    installed_version
FROM pg_available_extensions;
```

Install the required extension packages on the target host and create the required extensions in the target database.

Example:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

Extension availability and supported versions depend on the PostgreSQL installation.

# 🗁 Troubleshoot PostgreSQL Database Encoding Errors

A restore may fail because of incompatible encoding or locale settings.

Inspect database properties:

```sql
SELECT
    datname,
    pg_encoding_to_char(encoding) AS encoding,
    datcollate,
    datctype
FROM pg_database
WHERE datname = 'appdb_restore';
```

Compare the source and target database requirements.

For a new database, select the appropriate encoding and locale when creating it.

Do not change encoding settings blindly. Some collation and locale requirements depend on the operating system and installed locale definitions.

# 🗁 Troubleshoot PostgreSQL WAL Recovery Failures

Physical PostgreSQL recovery requires a valid base backup and the necessary WAL records.

Common problems include:

* Missing WAL segments.
* Incorrect archive location.
* Invalid recovery configuration.
* Incompatible base backup.
* Incorrect timeline selection.
* Missing encryption or archive credentials.

Inspect PostgreSQL logs for messages indicating missing WAL files or recovery failures.

Check WAL archive configuration:

```sql
SHOW archive_mode;
SHOW archive_command;
```

For supported PostgreSQL versions, inspect recovery status:

```sql
SELECT *
FROM pg_stat_wal_receiver;
```

This view is particularly relevant to standby servers receiving WAL from an upstream server.

Review the recovery configuration for the installed PostgreSQL version. Recovery configuration mechanisms have changed across PostgreSQL releases.

Do not remove or replace WAL files until the recovery requirements are understood.

# 🗁 Troubleshoot PostgreSQL Point-in-Time Recovery

Point-in-time recovery requires:

* A compatible physical base backup.
* Continuous and complete WAL availability.
* Appropriate recovery configuration.
* A valid target recovery timestamp or transaction target.

A missing WAL segment may prevent recovery beyond a specific point.

Verify that the WAL archive contains every required segment between the base backup and the requested recovery point.

If the required WAL sequence is incomplete, select another valid recovery point or backup chain.

# 🗁 Troubleshoot PostgreSQL Database Recovery State

After physical restoration, PostgreSQL may remain in recovery mode.

Check:

```sql
SELECT pg_is_in_recovery();
```

A result of `true` indicates that the server is operating in recovery or standby mode.

For a standby server, this may be expected.

For a server intended to become the primary, verify the recovery procedure and promotion requirements.

Do not promote a standby without understanding the replication topology and the risk of split-brain operation.

# 🗁 Troubleshoot MySQL Restore Failures

MySQL logical restoration commonly uses the `mysql` command-line client.

Physical restoration may use MySQL Enterprise Backup, Percona XtraBackup, or other supported tools.

# 🗁 Restore MySQL SQL Backup

Create a target database:

```sql
CREATE DATABASE appdb_restore;
```

Restore the SQL file:

```bash
mysql \
  -h localhost \
  -u root \
  -p \
  appdb_restore < appdb.sql
```

Check the command exit status:

```bash
echo $?
```

Review the output and server logs for SQL errors.

# 🗁 Troubleshoot MySQL Duplicate Object Errors

A restore may fail because the target database already contains tables, views, or other objects.

Typical error:

```text
ERROR 1050 (42S01): Table 'users' already exists
```

Inspect the target database:

```sql
SHOW TABLES FROM appdb_restore;
```

Compare the existing schema with the backup.

For controlled recovery, use a new empty database.

Avoid dropping the existing database until its contents and recovery requirements have been verified.

# 🗁 Troubleshoot MySQL Character Set Errors

Inspect database character sets:

```sql
SHOW CREATE DATABASE appdb_restore;
```

Inspect table definitions:

```sql
SHOW TABLE STATUS FROM appdb_restore;
```

Compare source and target character sets and collations.

A mismatch may cause incorrect character conversion or restore errors.

Use compatible character sets and collations where possible.

Do not apply broad character-set conversion commands without understanding their effects on existing data.

# 🗁 Troubleshoot MySQL Foreign-Key Errors

A restore may fail because tables are imported in an order that conflicts with foreign-key constraints or because the backup contains inconsistent references.

Inspect constraints:

```sql
SELECT
    TABLE_NAME,
    CONSTRAINT_NAME,
    REFERENCED_TABLE_NAME
FROM information_schema.KEY_COLUMN_USAGE
WHERE TABLE_SCHEMA = 'appdb_restore'
  AND REFERENCED_TABLE_NAME IS NOT NULL;
```

For a logical backup generated by MySQL tools, the dump may include session settings related to foreign-key checks.

If temporarily disabling checks is part of a controlled import procedure, re-enable them afterward:

```sql
SET FOREIGN_KEY_CHECKS = 0;
```

Restore the required data, then:

```sql
SET FOREIGN_KEY_CHECKS = 1;
```

Re-enabling `FOREIGN_KEY_CHECKS` does not retroactively validate every row imported while checks were disabled.

Explicitly check referential integrity before treating the restore as valid.

# 🗁 Troubleshoot MySQL InnoDB Recovery Errors

InnoDB recovery errors may result from:

* Corrupted database files.
* Incomplete physical backup preparation.
* Incorrect file permissions.
* Incompatible MySQL versions.
* Missing tablespace files.
* Storage failures.

Inspect the MySQL error log.

Check service status:

```bash
sudo systemctl status mysql
```

Inspect recent logs:

```bash
sudo journalctl -u mysql -n 100
```

For MariaDB, the service name may be `mariadb`.

Do not delete InnoDB system files or modify recovery-related settings without a documented recovery procedure.

# 🗁 Troubleshoot MySQL Physical Backup Restoration

Physical backups require database-version compatibility and correct preparation procedures.

For Percona XtraBackup, restoration generally involves:

1. Confirming backup completeness.
2. Preparing the backup.
3. Stopping the target database service.
4. Ensuring the target data directory is appropriate for restoration.
5. Restoring the backup files.
6. Applying correct ownership and permissions.
7. Starting the database service.
8. Inspecting database recovery logs.

A prepared backup may be restored using the appropriate XtraBackup version and documented `--copy-back` procedure.

Example:

```bash
xtrabackup --copy-back \
  --target-dir=/var/backups/mysql/full
```

The destination data directory must be prepared correctly.

Never copy physical database files into a running data directory as an improvised restore method.

# 🗁 Troubleshoot MySQL Binary Log Recovery

Point-in-time recovery may require replaying binary logs after restoring a full backup.

Inspect a binary log:

```bash
mysqlbinlog mysql-bin.000001
```

Apply a binary log to the target database:

```bash
mysqlbinlog mysql-bin.000001 |
mysql -u root -p appdb_restore
```

Use the correct sequence of binary log files.

For point-in-time recovery, use the appropriate `mysqlbinlog` position or timestamp filtering options.

Do not replay unrelated or duplicate binary log events.

Preserve the original binary log files until recovery has been validated.

# 🗁 Troubleshoot SQL Server Restore Failures

SQL Server restoration uses the `RESTORE DATABASE` and `RESTORE LOG` commands.

# 🗁 Inspect SQL Server Backup Metadata

Before restoring, inspect the backup contents:

```sql
RESTORE HEADERONLY
FROM DISK = N'D:\SQLBackups\AppDB.bak';
```

Inspect logical file names:

```sql
RESTORE FILELISTONLY
FROM DISK = N'D:\SQLBackups\AppDB.bak';
```

These commands help identify:

* Backup database name.
* Backup type.
* Backup start and finish times.
* Logical data file names.
* Logical log file names.
* Backup position.
* Backup metadata.

Use this information to build the correct restore command.

# 🗁 Restore SQL Server Database

Example:

```sql
RESTORE DATABASE [AppDB_Restore]
FROM DISK = N'D:\SQLBackups\AppDB.bak'
WITH
    MOVE N'AppDB' TO N'D:\SQLData\AppDB_Restore.mdf',
    MOVE N'AppDB_log' TO N'D:\SQLLogs\AppDB_Restore.ldf',
    RECOVERY,
    STATS = 10;
```

The logical file names must match the values returned by `RESTORE FILELISTONLY`.

The physical paths must exist or be valid for the SQL Server service account.

Use a separate target database name when testing a restore.

# 🗁 Troubleshoot SQL Server File Path Errors

A restore may fail because the original database file paths do not exist on the target server.

Inspect logical and physical file names:

```sql
RESTORE FILELISTONLY
FROM DISK = N'D:\SQLBackups\AppDB.bak';
```

Use `WITH MOVE` to map the logical files to valid target paths.

Check that:

* Target directories exist.
* SQL Server service account can access the directories.
* Disk space is sufficient.
* Data and log files do not conflict with existing files.
* The target database name is correct.

# 🗁 Troubleshoot SQL Server Database In Use

A restore may fail because active connections are using the target database.

For a controlled restore into an existing database:

```sql
ALTER DATABASE [AppDB]
SET SINGLE_USER
WITH ROLLBACK IMMEDIATE;
```

Then perform the restore.

After successful restoration:

```sql
ALTER DATABASE [AppDB]
SET MULTI_USER;
```

`ROLLBACK IMMEDIATE` terminates existing sessions and rolls back their active transactions.

Use this only when disconnecting users is authorized and the target database has been confirmed.

# 🗁 Troubleshoot SQL Server Recovery State

SQL Server restore operations use recovery options.

Common options include:

* `NORECOVERY`: Leaves the database in a restoring state so additional backups can be applied.
* `RECOVERY`: Completes recovery and makes the database available.
* `STANDBY`: Leaves the database in a read-only state between log restores, where supported by the recovery workflow.

A full backup followed by differential and transaction log backups generally requires the correct sequence.

Example full restore:

```sql
RESTORE DATABASE [AppDB_Restore]
FROM DISK = N'D:\SQLBackups\AppDB_Full.bak'
WITH
    NORECOVERY,
    MOVE N'AppDB' TO N'D:\SQLData\AppDB_Restore.mdf',
    MOVE N'AppDB_log' TO N'D:\SQLLogs\AppDB_Restore.ldf';
```

Apply a differential backup if available:

```sql
RESTORE DATABASE [AppDB_Restore]
FROM DISK = N'D:\SQLBackups\AppDB_Diff.bak'
WITH NORECOVERY;
```

Apply transaction log backups in order:

```sql
RESTORE LOG [AppDB_Restore]
FROM DISK = N'D:\SQLBackups\AppDB_Log.trn'
WITH NORECOVERY;
```

Complete recovery after the final required backup:

```sql
RESTORE DATABASE [AppDB_Restore]
WITH RECOVERY;
```

Do not issue `WITH RECOVERY` before all required log backups have been applied. Once recovery is completed, additional log backups cannot normally be applied to that same restore sequence.

# 🗁 Troubleshoot SQL Server Log Chain Errors

A log restore may fail because:

* A required log backup is missing.
* Log backups are applied out of order.
* A log backup belongs to a different recovery chain.
* The database was recovered too early.
* The wrong database backup was selected.

Inspect backup metadata and sequence information.

For backup history:

```sql
SELECT
    database_name,
    type,
    first_lsn,
    last_lsn,
    checkpoint_lsn,
    database_backup_lsn,
    backup_start_date,
    backup_finish_date
FROM msdb.dbo.backupset
WHERE database_name = 'AppDB'
ORDER BY backup_start_date;
```

Use LSN metadata to investigate backup-chain continuity.

Select a valid full backup and the required subsequent differential and log backups.

# 🗁 Troubleshoot SQL Server TDE Backup Restoration

A database protected by Transparent Data Encryption (TDE) requires the appropriate certificate and private key on the target SQL Server instance.

Without the required encryption material, the database backup cannot be restored.

The recovery procedure generally requires:

1. Restoring the required certificate.
2. Providing the associated private key.
3. Supplying the correct private-key password.
4. Restoring the database backup.

Example certificate restoration:

```sql
USE master;

CREATE CERTIFICATE AppDB_TDE_Cert
FROM FILE = 'D:\Certificates\AppDB_TDE_Cert.cer'
WITH PRIVATE KEY (
    FILE = 'D:\Certificates\AppDB_TDE_Cert_PrivateKey.pvk',
    DECRYPTION BY PASSWORD = 'SecureCertificatePassword'
);
```

Use the actual certificate files and securely managed password.

Protect certificates and private keys because losing the required encryption material can make encrypted backups unrecoverable.

# 🗁 Troubleshoot SQL Server Backup Verification Errors

SQL Server provides:

```sql
RESTORE VERIFYONLY
FROM DISK = N'D:\SQLBackups\AppDB.bak'
WITH CHECKSUM;
```

This checks whether the backup set is readable and whether applicable backup checksums are valid.

It does not guarantee that every database page is logically consistent or that a complete restoration will succeed.

For stronger validation, perform an actual test restore and run database integrity checks.

# 🗁 Troubleshoot SQL Server Database Integrity

After restoration, run:

```sql
DBCC CHECKDB ('AppDB_Restore')
WITH NO_INFOMSGS;
```

This checks database allocation and structural consistency.

If errors are reported:

1. Preserve the restored database state.
2. Save the complete `DBCC CHECKDB` output.
3. Review SQL Server error logs.
4. Compare with another valid backup.
5. Investigate storage and source database corruption.
6. Follow the documented database recovery process.

Do not immediately use repair options that may involve data loss.

# 🗁 Troubleshoot Backup Encryption Failures

Encrypted backups require the correct decryption key, certificate, or password.

Typical problems include:

* Incorrect password.
* Missing encryption certificate.
* Missing private key.
* Inaccessible key-management service.
* Incorrect key version.
* Unsupported encryption configuration.

Verify that the required encryption material is available before attempting another restore.

For SQL Server TDE, distinguish between:

* Backup encryption.
* Database encryption.

They may require different encryption material.

Maintain secure key backups separately from the database backup files.

# 🗁 Troubleshoot Large Database Restore Failures

Large database restorations may fail or become extremely slow because of:

* Insufficient disk capacity.
* Slow storage.
* High disk latency.
* Network bottlenecks.
* Insufficient memory.
* Transaction log growth.
* Database recovery time.
* Concurrent database workloads.

Check storage:

```bash
df -h
```

Check disk I/O:

```bash
iostat -xz 1
```

Check memory:

```bash
free -h
```

For Windows, inspect disk and memory usage through Task Manager, Resource Monitor, or PowerShell.

Review the database engine's restore progress and logs.

Do not interrupt a large restore simply because progress appears slow. Determine whether the process is actively working or blocked.

# 🗁 Troubleshoot Network-Based Restore Failures

A restore may fail when backup files are read from remote storage.

Possible causes include:

* Network interruptions.
* Remote storage disconnection.
* Authentication expiration.
* Slow transfer speed.
* Incomplete file copy.
* Firewall restrictions.
* DNS resolution problems.

Test network access:

```bash
nc -vz backup.example.com 22
```

Check DNS:

```bash
getent hosts backup.example.com
```

Compare source and destination checksums after transferring a backup file.

For large backup files, use a transfer method that supports resuming interrupted transfers when appropriate.

Do not restore from a file that is still being copied.

# 🗁 Troubleshoot Restore Script Failures

A restore script may report success even when a restore command failed.

Use strict error handling:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_FILE="/var/backups/appdb.dump"
TARGET_DB="appdb_restore"

if [[ ! -s "$BACKUP_FILE" ]]; then
    echo "ERROR: Backup file is missing or empty"
    exit 1
fi

pg_restore -l "$BACKUP_FILE" >/dev/null

createdb -U postgres "$TARGET_DB"

pg_restore \
    -U postgres \
    -d "$TARGET_DB" \
    --exit-on-error \
    "$BACKUP_FILE"

echo "Restore command completed successfully"
```

This example assumes the target database does not already exist.

A production script should additionally handle:

* Existing target database checks.
* Safe database naming.
* Cleanup after partial failure.
* Logging.
* Notification.
* Backup verification.
* Application validation.
* Secure credential handling.

Avoid automatic deletion of a target database unless the operation has been explicitly approved.

# 🗁 Verify Restored Database Schema

After restoration, inspect tables and database objects.

For PostgreSQL:

```sql
SELECT
    table_schema,
    table_name
FROM information_schema.tables
WHERE table_type = 'BASE TABLE'
ORDER BY table_schema, table_name;
```

For MySQL:

```sql
SHOW TABLES FROM appdb_restore;
```

For SQL Server:

```sql
SELECT
    TABLE_SCHEMA,
    TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
ORDER BY TABLE_SCHEMA, TABLE_NAME;
```

Compare the restored schema with the expected application schema or backup documentation.

# 🗁 Verify Restored Data

Check important tables and record counts.

Example:

```sql
SELECT COUNT(*) AS total_users
FROM users;
```

Check the most recent records:

```sql
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 10;
```

The `LIMIT` syntax is supported by PostgreSQL and MySQL. SQL Server uses `TOP` or `OFFSET/FETCH`.

Validate:

* Critical record counts.
* Important business records.
* Recent transactions.
* Referential relationships.
* Expected date ranges.
* Application-specific data invariants.

Record counts alone do not prove data correctness. Compare representative data and business rules.

# 🗁 Verify Database Users and Permissions

A restored database may contain schema objects but lack the expected access configuration.

For PostgreSQL:

```sql
SELECT
    grantee,
    table_schema,
    table_name,
    privilege_type
FROM information_schema.role_table_grants
WHERE table_schema = 'public';
```

For MySQL:

```sql
SHOW GRANTS FOR 'appuser'@'localhost';
```

For SQL Server:

```sql
SELECT
    name,
    type_desc
FROM sys.database_principals
ORDER BY name;
```

Verify:

* Application database user exists.
* Login mapping is correct.
* Required roles are assigned.
* Schema permissions are correct.
* Application connection credentials work.
* Unnecessary administrative privileges are not granted.

# 🗁 Verify Application Connectivity

After restoring the database, test connectivity using the application's actual database configuration.

Check:

* Database hostname.
* Port.
* Database name.
* Username.
* Password or secret reference.
* TLS configuration.
* Network access.
* Connection-pool settings.

Test an application-level health endpoint or a representative database query.

A successful database restore does not automatically mean that the application can use the restored database.

# 🗁 Perform a Test Restore

A test restore validates whether backups can actually be recovered.

Recommended procedure:

1. Select a representative backup.
2. Prepare an isolated recovery environment.
3. Verify database version compatibility.
4. Restore the backup.
5. Apply required transaction logs or WAL files.
6. Run integrity checks.
7. Validate schema and data.
8. Test database permissions.
9. Run application tests.
10. Measure recovery duration.
11. Record the recovery result.

A test restore should not overwrite the production database.

# 🗁 Measure Recovery Objectives

Two important disaster recovery metrics are:

**Recovery Point Objective (RPO)**

The maximum acceptable amount of data loss measured in time.

For example, an RPO of 30 minutes means that the recovery process should be able to restore data to a point no more than 30 minutes before the incident.

**Recovery Time Objective (RTO)**

The maximum acceptable time to restore service after an incident.

For example, an RTO of 2 hours means that the database service should be restored within 2 hours.

A backup strategy should be designed and tested against these objectives.

# 🗁 Common Database Restore Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Restoring without checking the backup | Restore fails or produces incomplete data | Verify backup integrity first |
| Using an incompatible database version | Restore errors or unsupported objects | Validate compatibility |
| Ignoring backup dependencies | Recovery chain is incomplete | Identify all required backup files |
| Restoring directly over production | Existing data may be overwritten | Use an isolated target first |
| Applying transaction logs out of order | Recovery fails | Follow the correct backup sequence |
| Recovering SQL Server too early | Additional log backups cannot be applied | Use `NORECOVERY` until the final log |
| Ignoring encryption keys | Encrypted backup becomes inaccessible | Preserve and verify key material |
| Ignoring database ownership | Application permission failures | Restore or map ownership correctly |
| Assuming file existence means success | Incomplete backup may be restored | Validate backup contents and integrity |
| Skipping database integrity checks | Corruption remains undetected | Run engine-specific integrity checks |
| Skipping application testing | Runtime errors after recovery | Perform application-level validation |
| Using repair commands prematurely | Additional data loss | Preserve evidence and follow recovery procedures |

# 🗁 Restore Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Database Restore Failed"] --> B["Inspect Restore Error"]
    B --> C["Check Backup File"]
    C --> D{"Backup Accessible and Valid?"}
    D -->|No| E["Locate Another Valid Backup"]
    D -->|Yes| F["Check Database Version and Format"]
    F --> G{"Compatible?"}
    G -->|No| H["Use Compatible Environment or Migration Strategy"]
    G -->|Yes| I["Check Permissions and Storage"]
    I --> J{"Target Environment Ready?"}
    J -->|No| K["Correct Permissions or Capacity"]
    J -->|Yes| L["Inspect Backup Dependencies"]
    L --> M{"Complete Backup Chain?"}
    M -->|No| N["Locate Missing Backup or Log Files"]
    M -->|Yes| O["Retry Restore in Isolated Environment"]
    O --> P{"Restore Completed?"}
    P -->|No| Q["Investigate Engine-Specific Error"]
    P -->|Yes| R["Run Integrity Checks"]
    R --> S{"Database Consistent?"}
    S -->|No| T["Investigate Corruption or Recovery State"]
    S -->|Yes| U["Validate Schema, Data, and Permissions"]
    U --> V["Test Application Connectivity"]
    V --> W["Record Recovery Result"]
```

# 🗁 Verification Checklist

After resolving a database restore failure, verify:

* [ ] The correct backup file has been selected.
* [ ] The backup file is accessible.
* [ ] Backup checksums match where available.
* [ ] Backup format is supported.
* [ ] Database version compatibility has been checked.
* [ ] Required backup dependencies are available.
* [ ] Transaction log, WAL, or binary log sequences are complete where required.
* [ ] Required encryption keys and certificates are available.
* [ ] Target storage has sufficient capacity.
* [ ] Restore account permissions are correct.
* [ ] Database service is available.
* [ ] Restore command completes successfully.
* [ ] No unresolved restore errors remain.
* [ ] Database recovery state is correct.
* [ ] Database integrity checks pass.
* [ ] Expected tables and objects exist.
* [ ] Important data records are present.
* [ ] Foreign-key and constraint relationships are valid.
* [ ] Database users and permissions are correct.
* [ ] Application connectivity is verified.
* [ ] Application-level tests pass.
* [ ] Recovery duration is recorded.
* [ ] Recovery Point Objective is satisfied.
* [ ] Recovery Time Objective is satisfied.
* [ ] Backup and restore logs are retained.

# 🗁 Summary

Database restore failures can result from corrupted backups, missing recovery files, incompatible database versions, insufficient permissions, storage limitations, encryption problems, or incorrect recovery procedures.

The most effective troubleshooting process is to:

1. Identify the restore error.
2. Verify backup availability and integrity.
3. Confirm database compatibility.
4. Check storage and permissions.
5. Identify all required backup dependencies.
6. Follow the correct engine-specific restoration sequence.
7. Verify database integrity and recovery state.
8. Validate schema, data, users, and permissions.
9. Test application connectivity.
10. Record recovery results and measure RPO and RTO.

The most important principle is that a backup is only useful when it can be restored successfully. Regular restoration testing is essential for a dependable database disaster recovery strategy.
