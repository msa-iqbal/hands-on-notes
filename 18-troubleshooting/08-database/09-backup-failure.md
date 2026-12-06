# Database Backup Failure

A database backup failure occurs when a database backup process cannot complete successfully or produces an incomplete, corrupted, inaccessible, or unusable backup.

Database backups are essential for disaster recovery, data protection, migration, auditing, and business continuity.

A backup operation may fail before it starts, during execution, or after the backup file has been created.

Common symptoms include:

* Backup commands return errors.
* Scheduled backups do not execute.
* Backup files are missing.
* Backup files have unexpectedly small sizes.
* Backup processes terminate before completion.
* Database backup jobs remain running indefinitely.
* Backup storage becomes full.
* Backup files cannot be accessed.
* Backup files are corrupted or incomplete.
* Cloud backup uploads fail.
* Backup jobs report success but produce unusable files.
* Database transaction logs or binary logs grow unexpectedly.
* Backup duration increases significantly.
* Backup retention jobs fail to remove expired backups.

Common causes include:

* Insufficient disk space.
* Incorrect database credentials.
* Missing database permissions.
* Network interruptions.
* Backup destination unavailable.
* Storage permission problems.
* Database server resource exhaustion.
* Backup process termination.
* Incorrect backup configuration.
* Expired cloud credentials.
* Unsupported backup options.
* Database corruption.
* Backup software incompatibility.
* Concurrent backup operations.
* Filesystem or storage failures.
* Incorrect retention policies.

A successful backup command does not automatically guarantee recoverability. Backup integrity and restoration must be verified independently.

# 🗁 Understand Database Backup Types

Database backup strategies commonly include several backup types.

# 🗁 Full Backup

A full backup captures the complete database or the database objects selected by the backup operation.

Advantages:

* Provides a complete backup baseline.
* Simplifies restoration.
* Can be used independently in many backup strategies.

Disadvantages:

* Requires more storage.
* May take longer for large databases.
* Can consume significant I/O and network bandwidth.

# 🗁 Incremental Backup

An incremental backup captures changes made since a previous backup.

Advantages:

* Reduces backup size.
* Reduces backup duration in many workloads.
* Can reduce storage consumption.

Disadvantages:

* Restoration may require multiple backup sets.
* Missing incremental files can interrupt the recovery chain.
* Backup management becomes more complex.

# 🗁 Differential Backup

A differential backup captures changes made since the most recent full backup.

Advantages:

* Restoration generally requires a full backup and the latest differential backup.
* Often simpler to restore than a long incremental chain.

Disadvantages:

* Differential backup size grows between full backups.
* Backup duration can increase over time.

# 🗁 Transaction Log Backup

Transaction log backups capture database transaction log records for supported database systems.

They are used for point-in-time recovery and log-chain management.

Examples include:

* PostgreSQL continuous archiving and WAL archiving.
* Microsoft SQL Server transaction log backups.
* MySQL binary log archival.

The backup strategy must match the database engine and recovery requirements.

# 🗁 Understand the Backup Workflow

```mermaid
flowchart TD
    A["Start Backup Job"] --> B["Load Backup Configuration"]
    B --> C["Connect to Database"]
    C --> D{"Connection Successful?"}
    D -->|No| E["Report Connection Failure"]
    D -->|Yes| F["Check Permissions and Storage"]
    F --> G{"Destination Available?"}
    G -->|No| H["Report Storage or Permission Error"]
    G -->|Yes| I["Execute Backup"]
    I --> J{"Backup Completed?"}
    J -->|No| K["Record Failure and Inspect Partial Output"]
    J -->|Yes| L["Verify Backup Artifact"]
    L --> M{"Integrity Check Passed?"}
    M -->|No| N["Mark Backup as Unverified"]
    M -->|Yes| O["Upload or Replicate Backup"]
    O --> P["Apply Retention Policy"]
    P --> Q["Record Backup Status"]
```

A reliable backup process should include:

1. Database connection verification.
2. Permission verification.
3. Destination availability checks.
4. Backup execution.
5. Exit-code validation.
6. Backup artifact verification.
7. Secure storage or transfer.
8. Retention management.
9. Monitoring and alerting.
10. Periodic restoration testing.

# 🗁 Initial Troubleshooting Procedure

Before changing the backup configuration:

1. Record the complete backup error message.
2. Identify the database engine and version.
3. Identify the backup utility and version.
4. Determine whether the backup is full, incremental, differential, or log-based.
5. Check the backup schedule.
6. Identify the backup destination.
7. Check available storage.
8. Verify database connectivity.
9. Verify the backup account's permissions.
10. Inspect database and operating-system logs.
11. Check whether an incomplete backup file was created.
12. Determine whether another backup process is running.

Do not overwrite the most recent known-good backup with an unverified backup artifact.

# 🗁 Check Backup Storage Availability

Insufficient storage is a common cause of backup failure.

On Linux, inspect available disk space:

```bash
df -h
```

Check inode availability:

```bash
df -i
```

Inspect backup directory size:

```bash
du -sh /var/backups
```

Inspect individual backup files:

```bash
ls -lh /var/backups/
```

Identify large files:

```bash
du -ah /var/backups | sort -hr | head -20
```

On Windows, inspect available disk space using PowerShell:

```powershell
Get-PSDrive -PSProvider FileSystem
```

Inspect a specific volume:

```powershell
Get-Volume
```

If storage is insufficient:

* Expand the backup volume.
* Move backups to an appropriate storage destination.
* Review retention policies.
* Remove expired backups only after confirming retention requirements.
* Avoid deleting the only valid recovery copy.
* Monitor temporary storage used during backup operations.

# 🗁 Check Backup Directory Permissions

On Linux:

```bash
ls -ld /var/backups
```

Inspect file ownership:

```bash
ls -l /var/backups/
```

Check which account runs the backup process:

```bash
ps aux | grep -E 'pg_dump|mysqldump|mariadb-dump'
```

Test write access using the actual backup service account:

```bash
sudo -u backupuser test -w /var/backups
echo $?
```

A return value of `0` indicates that the account can write to the directory.

Check permissions carefully before modifying them.

Example:

```bash
sudo chown backupuser:backupuser /var/backups
sudo chmod 750 /var/backups
```

Adjust ownership and permissions to match the actual backup architecture.

Do not grant unrestricted write permissions to sensitive backup directories.

# 🗁 Check Network Backup Destinations

If backups are stored on remote systems, verify network connectivity.

Check DNS resolution:

```bash
getent hosts backup.example.com
```

Test network reachability:

```bash
ping backup.example.com
```

Test a specific TCP port:

```bash
nc -vz backup.example.com 22
```

For an SMB destination:

```bash
nc -vz backup.example.com 445
```

Check mounted filesystems:

```bash
findmnt
```

Check remote storage capacity and permissions through the appropriate storage management interface.

A network share that was available when a backup job was configured may not be mounted when the scheduled job runs.

# 🗁 Inspect Backup Process Status

Identify running backup processes:

```bash
ps aux | grep -E 'pg_dump|mysqldump|mariadb-dump|xtrabackup'
```

Inspect process resource usage:

```bash
top
```

Inspect disk I/O:

```bash
iostat -xz 1
```

Inspect system memory:

```bash
free -h
```

Check whether:

* The process is still running.
* The process is consuming CPU.
* Disk I/O is progressing.
* The process is waiting for network access.
* The process is blocked by another database operation.
* The process has stopped responding.

Do not terminate a running backup simply because it takes longer than expected. First determine whether it is making progress.

# 🗁 Inspect Linux Backup Logs

Check system logs:

```bash
sudo journalctl -xe
```

Inspect scheduled job logs:

```bash
sudo journalctl -u cron
```

Depending on the distribution, cron logs may also be available through:

```bash
sudo grep CRON /var/log/syslog
```

Inspect application-specific backup logs and the backup utility's standard error output.

For a systemd timer:

```bash
systemctl list-timers --all
```

Inspect a specific backup service:

```bash
systemctl status database-backup.service
```

Inspect its logs:

```bash
journalctl -u database-backup.service
```

# 🗁 Inspect Windows Backup Logs

For scheduled backup tasks, inspect Task Scheduler.

Using PowerShell:

```powershell
Get-ScheduledTask
```

Inspect recent task information:

```powershell
Get-ScheduledTaskInfo -TaskName "DatabaseBackup"
```

Inspect Windows Event Logs:

```powershell
Get-WinEvent -LogName Application -MaxEvents 50
```

For a specific backup application, inspect its application logs and task execution history.

# 🗁 Troubleshoot PostgreSQL Backup Failures

PostgreSQL provides `pg_dump`, `pg_dumpall`, and `pg_basebackup` for different backup requirements.

# 🗁 Check PostgreSQL Connectivity

Connect to the database:

```bash
psql -h localhost -U postgres -d appdb
```

Check server readiness:

```bash
pg_isready -h localhost -p 5432
```

If the server is unavailable, investigate the database service before troubleshooting the backup utility.

# 🗁 Check PostgreSQL Backup Permissions

PostgreSQL backup permissions depend on the backup method.

For logical backups, the database role generally needs permission to read the selected database objects.

Inspect the current user:

```sql
SELECT current_user;
```

Inspect database privileges:

```sql
SELECT
    grantee,
    privilege_type
FROM information_schema.role_table_grants
WHERE table_schema = 'public';
```

A database administrator may be required for backups involving objects or settings that the normal application role cannot access.

Use a dedicated backup role with the minimum required privileges.

# 🗁 Run a PostgreSQL Logical Backup

Use `pg_dump`:

```bash
pg_dump -h localhost -U postgres -d appdb -F c -f appdb.dump
```

Options:

* `-h`: Database server hostname.
* `-U`: Database username.
* `-d`: Database name.
* `-F c`: Custom archive format.
* `-f`: Output file.

Check the command exit status:

```bash
echo $?
```

A return value of `0` indicates successful command execution.

Do not rely only on the existence of the output file.

# 🗁 Inspect PostgreSQL Backup Output

Check file size:

```bash
ls -lh appdb.dump
```

List archive contents:

```bash
pg_restore -l appdb.dump
```

This verifies that PostgreSQL can read the archive's table of contents.

It does not prove that a complete database restoration will succeed.

For stronger verification, restore the backup into an isolated test database.

# 🗁 Back Up PostgreSQL Roles and Global Objects

`pg_dump` backs up one database. It does not include cluster-wide objects such as roles and tablespaces.

Use `pg_dumpall` for global objects:

```bash
pg_dumpall -h localhost -U postgres --globals-only -f globals.sql
```

A separate database backup may still be required:

```bash
pg_dump -h localhost -U postgres -d appdb -F c -f appdb.dump
```

Protect both files because global objects may be required during recovery.

# 🗁 Troubleshoot PostgreSQL Backup Compression

PostgreSQL custom and directory archive formats support compression.

Example:

```bash
pg_dump -U postgres -d appdb -F c -Z 6 -f appdb.dump
```

If compression causes excessive CPU usage, consider adjusting the compression level or using a different backup strategy.

Check available disk space before writing large uncompressed backups.

# 🗁 Troubleshoot PostgreSQL Physical Backups

Use `pg_basebackup` for physical backups:

```bash
pg_basebackup \
  -h localhost \
  -U replication_user \
  -D /var/backups/postgresql/base \
  -Fp \
  -Xs \
  -P
```

The backup role needs the appropriate replication privileges.

For a physical backup, verify:

* The destination directory is empty or appropriate for the selected backup method.
* The backup account has the required permissions.
* The database server permits replication connections.
* Required WAL data is included.
* The backup is compatible with the PostgreSQL version and recovery configuration.

For point-in-time recovery, configure and preserve WAL archiving correctly.

A physical base backup without the required WAL chain may not provide the expected recovery capability.

# 🗁 Check PostgreSQL WAL Archiving

Inspect the configuration:

```sql
SHOW archive_mode;
SHOW archive_command;
SHOW wal_level;
```

Check archiver statistics:

```sql
SELECT *
FROM pg_stat_archiver;
```

Important fields include:

* `archived_count`
* `last_archived_wal`
* `last_archived_time`
* `failed_count`
* `last_failed_wal`
* `last_failed_time`

A rising failure count may indicate an archive destination or command problem.

Inspect the PostgreSQL server logs for the actual archive error.

# 🗁 Troubleshoot MySQL Backup Failures

MySQL backup strategies include logical backups, physical backups, and binary log archival.

Common utilities include:

* `mysqldump`
* `mysqlpump` in supported versions
* MySQL Enterprise Backup
* Percona XtraBackup
* MySQL binary log tools

The appropriate utility depends on database size, storage engine, recovery requirements, and server version.

# 🗁 Check MySQL Connectivity

Connect to MySQL:

```bash
mysql -h localhost -u root -p
```

Check server status:

```sql
SHOW GLOBAL STATUS;
```

Check database availability:

```sql
SHOW DATABASES;
```

Confirm that the backup account can connect from the host where the backup job runs.

# 🗁 Check MySQL Backup Permissions

Inspect the backup account's grants:

```sql
SHOW GRANTS FOR 'backupuser'@'localhost';
```

Logical backup requirements vary depending on the options used and the objects being backed up.

The backup account may need privileges related to:

* `SELECT`
* `SHOW VIEW`
* `TRIGGER`
* `EVENT`
* `LOCK TABLES`, depending on backup options
* Additional privileges for routines or specific metadata operations

Grant only the privileges required by the selected backup method.

# 🗁 Run a MySQL Logical Backup

Use `mysqldump`:

```bash
mysqldump \
  -h localhost \
  -u backupuser \
  -p \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  appdb > appdb.sql
```

`--single-transaction` provides a consistent snapshot for transactional tables such as InnoDB, subject to operational limitations.

It does not guarantee a consistent snapshot for nontransactional tables.

Avoid schema-changing operations during a backup when they could interfere with consistency.

# 🗁 Check MySQL Backup Output

Inspect the file:

```bash
ls -lh appdb.sql
```

Check whether the file contains expected SQL statements:

```bash
head -20 appdb.sql
```

Inspect its ending:

```bash
tail -20 appdb.sql
```

Check the command exit status:

```bash
echo $?
```

A nonzero exit status indicates that the backup command failed.

A nonempty SQL file alone is not proof of a complete backup.

# 🗁 Troubleshoot MySQL Binary Log Backups

MySQL binary logs are important for point-in-time recovery.

Inspect binary log configuration:

```sql
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'binlog_format';
SHOW VARIABLES LIKE 'binlog_expire_logs_seconds';
```

List binary logs:

```sql
SHOW BINARY LOGS;
```

Inspect the current binary log:

```sql
SHOW MASTER STATUS;
```

The exact status command varies across MySQL versions. Newer versions use terminology such as source status.

Read a binary log:

```bash
mysqlbinlog mysql-bin.000001
```

Ensure that required binary logs are archived before expiration or purging.

Do not purge logs needed by an active point-in-time recovery strategy.

# 🗁 Troubleshoot Percona XtraBackup Failures

For environments using Percona XtraBackup, inspect the backup command output and error log.

Example:

```bash
xtrabackup \
  --backup \
  --target-dir=/var/backups/mysql/full
```

Check:

* MySQL connectivity.
* Required privileges.
* Destination directory permissions.
* Available disk space.
* Version compatibility.
* Storage-engine support.
* Backup process errors.
* Completion metadata.

For a prepared backup, use the appropriate `--prepare` operation according to the installed XtraBackup version and backup strategy.

A backup should not be considered ready for restoration until the required preparation steps have completed successfully.

# 🗁 Troubleshoot SQL Server Backup Failures

SQL Server provides native backup commands and SQL Server Agent jobs.

# 🗁 Check SQL Server Database State

```sql
SELECT
    name,
    state_desc,
    recovery_model_desc
FROM sys.databases
ORDER BY name;
```

A database in an unexpected state may prevent normal backup operations.

Investigate the database state before retrying the backup.

# 🗁 Run a SQL Server Full Backup

Example:

```sql
BACKUP DATABASE [AppDB]
TO DISK = N'D:\SQLBackups\AppDB.bak'
WITH
    INIT,
    COMPRESSION,
    CHECKSUM,
    STATS = 10;
```

Important options:

* `INIT`: Overwrites the existing backup set in the specified media.
* `COMPRESSION`: Enables backup compression when supported.
* `CHECKSUM`: Performs backup checksum validation.
* `STATS`: Reports backup progress.

Use `INIT` carefully. It can overwrite existing backup sets in the target file.

For production backups, use an appropriate destination and retention strategy rather than overwriting the only recovery copy.

# 🗁 Run a SQL Server Transaction Log Backup

For databases using the Full or Bulk-Logged recovery model:

```sql
BACKUP LOG [AppDB]
TO DISK = N'D:\SQLBackups\AppDB_Log.trn'
WITH
    CHECKSUM,
    STATS = 10;
```

A valid log backup chain is necessary for point-in-time recovery.

The first log backup in a recovery chain requires an appropriate full database backup.

Do not switch recovery models or break the log chain without understanding the recovery implications.

# 🗁 Verify SQL Server Backup Files

Use:

```sql
RESTORE VERIFYONLY
FROM DISK = N'D:\SQLBackups\AppDB.bak'
WITH CHECKSUM;
```

This checks whether SQL Server can read and verify the backup set.

It does not replace a complete test restoration.

For stronger validation, restore the backup to a separate test database.

# 🗁 Inspect SQL Server Backup History

SQL Server stores backup metadata in `msdb`.

Inspect recent backup operations:

```sql
SELECT TOP 20
    database_name,
    backup_start_date,
    backup_finish_date,
    type,
    backup_size,
    compressed_backup_size,
    is_copy_only
FROM msdb.dbo.backupset
ORDER BY backup_finish_date DESC;
```

Inspect backup destination paths:

```sql
SELECT TOP 20
    bs.database_name,
    bs.backup_start_date,
    bs.backup_finish_date,
    bmf.physical_device_name
FROM msdb.dbo.backupset AS bs
JOIN msdb.dbo.backupmediafamily AS bmf
    ON bs.media_set_id = bmf.media_set_id
ORDER BY bs.backup_finish_date DESC;
```

Use this information to determine whether the backup job actually completed and where the backup was written.

# 🗁 Troubleshoot SQL Server Agent Backup Jobs

Inspect SQL Server Agent job history in SQL Server Management Studio.

You can also query:

```sql
SELECT TOP 50
    j.name AS job_name,
    h.run_date,
    h.run_time,
    h.run_duration,
    h.run_status,
    h.message
FROM msdb.dbo.sysjobs AS j
JOIN msdb.dbo.sysjobhistory AS h
    ON j.job_id = h.job_id
ORDER BY h.instance_id DESC;
```

`run_status` values commonly include:

* `0`: Failed.
* `1`: Succeeded.
* `2`: Retry.
* `3`: Canceled.
* `4`: In progress.

Investigate failed job steps, execution accounts, destination paths, and SQL Server Agent service status.

# 🗁 Troubleshoot Database Backup Scheduling

A backup command may work manually but fail when executed by a scheduler.

Common reasons include:

* Different execution accounts.
* Missing environment variables.
* Different working directories.
* Incorrect relative paths.
* Unavailable mounted storage.
* Expired credentials.
* Missing network access.
* Incorrect shell configuration.
* Scheduler time-zone differences.

Use absolute paths in scheduled backup scripts.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/var/backups/postgresql"
DATABASE="appdb"
TIMESTAMP="$(date +%Y%m%d_%H%M%S)"
BACKUP_FILE="${BACKUP_DIR}/${DATABASE}_${TIMESTAMP}.dump"

mkdir -p "$BACKUP_DIR"

pg_dump \
  -U backupuser \
  -d "$DATABASE" \
  -F c \
  -f "$BACKUP_FILE"

test -s "$BACKUP_FILE"

pg_restore -l "$BACKUP_FILE" >/dev/null

echo "Backup completed: $BACKUP_FILE"
```

The script should also be configured with secure credential handling and appropriate ownership.

For production environments, add centralized logging, alerting, retention management, and backup destination verification.

# 🗁 Check Backup Script Exit Codes

A script must detect command failures.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_FILE="/var/backups/appdb.dump"

pg_dump -U backupuser -d appdb -F c -f "$BACKUP_FILE"

if [[ ! -s "$BACKUP_FILE" ]]; then
    echo "ERROR: Backup file is missing or empty"
    exit 1
fi

pg_restore -l "$BACKUP_FILE" >/dev/null

echo "Backup completed and archive listing verified"
```

Without error handling, a script may report success even when an earlier command failed.

For scripts involving pipelines, use `set -o pipefail` so that failures in earlier pipeline commands are not hidden by the final command's exit status.

# 🗁 Troubleshoot Cloud Backup Failures

Cloud backup destinations may fail because of:

* Invalid access keys.
* Expired credentials.
* Incorrect bucket permissions.
* Network connectivity problems.
* API throttling.
* Object-size restrictions.
* Incomplete multipart uploads.
* Storage quota limitations.
* Incorrect bucket or container names.
* Encryption key access problems.

For an S3-compatible destination, inspect bucket access:

```bash
aws s3 ls s3://database-backups/
```

Check object listing:

```bash
aws s3 ls s3://database-backups/appdb/
```

Test a small upload:

```bash
echo "backup-test" > backup-test.txt

aws s3 cp backup-test.txt s3://database-backups/backup-test.txt
```

Remove the test object when no longer required:

```bash
aws s3 rm s3://database-backups/backup-test.txt
```

Use the actual backup account and its intended permissions when testing.

Avoid storing cloud access keys directly in scripts or command history.

Prefer IAM roles, workload identities, or a secure secrets manager.

# 🗁 Troubleshoot Backup Encryption Failures

Encrypted backups depend on the availability of the required encryption keys.

Common problems include:

* Incorrect encryption password.
* Missing key files.
* Expired key access.
* Unavailable key-management service.
* Incorrect key permissions.
* Lost encryption metadata.

Verify that the backup process can access the correct encryption key.

Maintain a secure recovery procedure for encryption credentials.

A backup that cannot be decrypted is not a usable recovery asset.

Do not store encryption keys alongside the only encrypted backup copy without appropriate access controls.

# 🗁 Troubleshoot Backup Compression Failures

Compression may fail because of:

* Insufficient temporary storage.
* Excessive CPU or memory usage.
* Unsupported compression options.
* Broken compression utilities.
* Interrupted compression pipelines.

Inspect system resources:

```bash
free -h
df -h
top
```

Check compression utility availability:

```bash
gzip --version
```

Test an existing compressed file:

```bash
gzip -t backup.sql.gz
```

For a compressed backup pipeline, ensure that both the database backup command and compression command complete successfully.

Example:

```bash
set -o pipefail

pg_dump -U backupuser -d appdb | gzip > appdb.sql.gz
```

Check the resulting file and command exit status before marking the backup successful.

# 🗁 Troubleshoot Backup Retention Failures

Retention policies determine how long backup files are kept.

A broken retention process may cause:

* Storage exhaustion.
* Premature deletion of recovery points.
* Accumulation of obsolete backups.
* Loss of required transaction logs.
* Incomplete backup chains.

Define retention requirements based on:

* Recovery Point Objective (RPO).
* Recovery Time Objective (RTO).
* Regulatory requirements.
* Business retention requirements.
* Available storage.
* Backup type and dependency chains.

For example, a backup policy may retain:

* Daily backups for a defined short-term period.
* Weekly backups for a medium-term period.
* Monthly backups for long-term retention.

The actual retention duration should be determined by organizational requirements.

Do not delete individual incremental backups or transaction logs if they are required to restore a later recovery point.

# 🗁 Verify Backup Integrity

A backup file existing on disk does not guarantee that it is complete or usable.

Use the database engine's verification capabilities.

For PostgreSQL custom-format backups:

```bash
pg_restore -l appdb.dump
```

For compressed files:

```bash
gzip -t appdb.sql.gz
```

For SQL Server:

```sql
RESTORE VERIFYONLY
FROM DISK = N'D:\SQLBackups\AppDB.bak'
WITH CHECKSUM;
```

For other backup systems, use the corresponding integrity-checking utility.

A complete verification strategy should include:

1. Command exit-code validation.
2. File existence and size checks.
3. Archive or format inspection.
4. Checksums where appropriate.
5. Secure transfer verification.
6. Test restoration.
7. Application-level validation.

# 🗁 Calculate Backup Checksums

Checksums help detect unexpected file changes during storage or transfer.

Generate a SHA-256 checksum:

```bash
sha256sum appdb.dump
```

Verify it later:

```bash
sha256sum -c appdb.dump.sha256
```

Create the checksum file:

```bash
sha256sum appdb.dump > appdb.dump.sha256
```

Store checksum metadata securely and separately from the backup when appropriate.

A checksum verifies file consistency against the recorded checksum. It does not prove that the backup itself contains all required database data.

# 🗁 Monitor Backup Performance

Monitor:

* Backup duration.
* Backup size.
* Compression ratio.
* Database CPU utilization.
* Disk I/O.
* Network throughput.
* Storage consumption.
* Failed backup count.
* Backup age.
* WAL or binary log archival progress.

A sudden change in backup duration or size may indicate:

* Increased database volume.
* Network degradation.
* Storage performance problems.
* Backup configuration changes.
* Missing database objects.
* Unexpected backup exclusions.

Establish baseline measurements so that unusual behavior can be detected.

# 🗁 Implement Backup Monitoring

A monitoring system should track the last successful backup timestamp.

Example shell check:

```bash
#!/usr/bin/env bash

BACKUP_DIR="/var/backups/postgresql"

LATEST_BACKUP=$(
    find "$BACKUP_DIR" \
        -maxdepth 1 \
        -type f \
        -name "*.dump" \
        -printf '%T@ %p\n' |
    sort -nr |
    head -1
)

if [[ -z "$LATEST_BACKUP" ]]; then
    echo "CRITICAL: No backup files found"
    exit 2
fi

echo "Latest backup: $LATEST_BACKUP"
```

A production monitoring check should also validate:

* Backup completion status.
* Expected backup frequency.
* File integrity.
* Backup size thresholds.
* Remote storage availability.
* Recovery-chain completeness.

Do not treat the newest file's modification time as definitive proof of a successful backup.

# 🗁 Common Database Backup Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Checking only whether a file exists | Incomplete backups may appear successful | Validate exit codes and integrity |
| Ignoring storage capacity | Backup terminates during execution | Monitor disk space and growth |
| Running backups with unrestricted permissions | Increased security exposure | Use dedicated least-privilege accounts |
| Keeping all backups on one server | Single point of failure | Maintain an independent backup destination |
| Overwriting the only known-good backup | Loss of recovery capability | Use versioned backup files |
| Ignoring WAL or binary logs | Incomplete point-in-time recovery | Preserve required log chains |
| Storing encryption keys with no recovery plan | Backup becomes inaccessible | Maintain secure key recovery |
| Ignoring scheduled job logs | Failures remain undetected | Centralize logs and alerts |
| Never testing restoration | Undetected unusable backups | Perform regular recovery tests |
| Deleting backups without dependency checks | Broken incremental or log chains | Apply dependency-aware retention |
| Reporting success without checking exit codes | False backup status | Validate each command |
| Storing backups only on the database host | Vulnerability to host failure | Maintain off-host copies |

# 🗁 Backup Troubleshooting Decision Tree

```mermaid
flowchart TD
    A["Backup Failure Detected"] --> B["Inspect Backup Logs"]
    B --> C["Check Database Connectivity"]
    C --> D{"Database Accessible?"}
    D -->|No| E["Resolve Database or Network Problem"]
    D -->|Yes| F["Check Permissions and Destination"]
    F --> G{"Destination Writable?"}
    G -->|No| H["Resolve Storage or Permission Problem"]
    G -->|Yes| I["Check Available Capacity"]
    I --> J{"Enough Capacity?"}
    J -->|No| K["Expand or Reorganize Storage"]
    J -->|Yes| L["Inspect Backup Utility and Configuration"]
    L --> M["Retry Backup in a Controlled Manner"]
    M --> N{"Backup Completed?"}
    N -->|No| O["Investigate Database and System Errors"]
    N -->|Yes| P["Verify Backup Integrity"]
    P --> Q{"Integrity Check Passed?"}
    Q -->|No| R["Reject Backup and Investigate"]
    Q -->|Yes| S["Perform Test Restore"]
    S --> T["Record Verified Backup Status"]
```

# 🗁 Verification Checklist

After resolving a backup failure, verify:

* [ ] Database server is reachable.
* [ ] Backup utility is installed and compatible.
* [ ] Backup account has the required privileges.
* [ ] Backup destination is accessible.
* [ ] Backup directory permissions are correct.
* [ ] Sufficient storage space is available.
* [ ] Backup configuration is correct.
* [ ] Backup process completes successfully.
* [ ] Command exit codes are checked.
* [ ] Backup artifact exists and has a reasonable size.
* [ ] Backup integrity checks pass.
* [ ] Checksums are generated and verified where appropriate.
* [ ] Remote backup transfer completes successfully.
* [ ] Encryption keys and recovery credentials are available.
* [ ] Retention policies preserve required recovery points.
* [ ] Transaction log or WAL archival is functioning where required.
* [ ] Monitoring reports the latest successful backup.
* [ ] A test restoration succeeds.
* [ ] Application data is verified after restoration.
* [ ] Backup logs are retained for operational review.

# 🗁 Summary

Database backup failures can result from storage limitations, connectivity problems, insufficient permissions, configuration errors, resource exhaustion, or backup utility failures.

Troubleshooting should begin with the backup logs and continue through database connectivity, destination availability, permissions, storage capacity, and utility-specific diagnostics.

A reliable backup process must verify more than successful command execution.

The essential practices are:

1. Use an appropriate backup strategy.
2. Monitor backup execution and resource consumption.
3. Validate command exit codes.
4. Verify backup artifacts and checksums.
5. Protect backup files and encryption keys.
6. Preserve required transaction logs and recovery chains.
7. Apply dependency-aware retention policies.
8. Store independent copies outside the database host.
9. Monitor backup freshness and failures.
10. Perform regular test restorations.

A backup should be considered reliable only when its integrity has been checked and its restoration has been demonstrated successfully.
