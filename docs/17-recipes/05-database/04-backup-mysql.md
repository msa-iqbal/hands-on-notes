# Backup MySQL Database

MySQL database backup is the process of creating a recoverable copy of database structures and data. Backups protect against accidental deletion, application errors, hardware failures, data corruption, security incidents, and infrastructure migrations.

A reliable backup strategy should consider database size, storage capacity, recovery time objectives (RTO), recovery point objectives (RPO), consistency requirements, retention policies, and restoration procedures.

This guide covers practical MySQL backup methods using `mysqldump`, MySQL Shell, physical backup tools, and automated shell scripts.

# 🗁 Backup Types

MySQL supports several backup approaches. Select a method based on database size, workload, storage requirements, and recovery objectives.

| Backup type | Description | Typical use case |
|---|---|---|
| Logical backup | Exports SQL statements representing database objects and data | Small and medium databases |
| Physical backup | Copies database files or uses a physical backup utility | Large databases |
| Full backup | Captures the complete selected database or server | Baseline recovery |
| Incremental backup | Captures changes since a previous backup | Reducing backup storage and duration |
| Differential backup | Captures changes since the last full backup | Simplifying recovery compared with long incremental chains |
| Online backup | Captures data while the server remains available | Production systems |
| Offline backup | Captures data after the database server is stopped | Small systems or controlled maintenance windows |

`mysqldump` is a logical backup utility. It does not create a physical copy of the MySQL data directory.

# 🗁 Backup Architecture

A typical logical backup workflow looks like this:

```mermaid
flowchart TD
    A["MySQL Server"] --> B["Select Database or Tables"]
    B --> C["Create Logical Backup"]
    C --> D["Compress Backup"]
    D --> E["Calculate Checksum"]
    E --> F["Transfer to Backup Storage"]
    F --> G["Apply Retention Policy"]
    G --> H["Verify Backup"]
    H --> I["Test Restoration"]
```

# 🗁 Prerequisites

Before creating a backup, identify the database environment and required access.

Required information:

* MySQL server hostname or IP address.
* MySQL port, normally `3306`.
* Database name.
* Database user and required privileges.
* MySQL server version.
* Storage engine used by each table.
* Database size.
* Backup destination and available disk space.
* Backup retention requirements.
* Whether the database must remain online during backup.

Check the MySQL client version:

```bash
mysql --version
mysqldump --version
```

Connect to the MySQL server:

```bash
mysql -h localhost -P 3306 -u root -p
```

Check the server version:

```sql
SELECT VERSION();
```

# 🗁 Inspect Databases

List all databases:

```sql
SHOW DATABASES;
```

Inspect database sizes:

```sql
SELECT
    table_schema AS database_name,
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2)
        AS size_mb
FROM information_schema.tables
GROUP BY table_schema
ORDER BY size_mb DESC;
```

Inspect tables and storage engines:

```sql
SELECT
    table_schema,
    table_name,
    engine,
    table_rows,
    ROUND((data_length + index_length) / 1024 / 1024, 2)
        AS size_mb
FROM information_schema.tables
WHERE table_schema NOT IN (
    'information_schema',
    'performance_schema',
    'mysql',
    'sys'
)
ORDER BY table_schema, table_name;
```

`table_rows` is an estimate for InnoDB tables. It should not be treated as an exact row count.

Inspect the database character set and collation:

```sql
SELECT
    schema_name,
    default_character_set_name,
    default_collation_name
FROM information_schema.schemata
ORDER BY schema_name;
```

# 🗁 Prepare the Backup Directory

Create a dedicated backup directory:

```bash
sudo mkdir -p /var/backups/mysql
```

Assign ownership to the account that will perform backups:

```bash
sudo chown backup_user:backup_user /var/backups/mysql
```

Restrict directory access:

```bash
sudo chmod 700 /var/backups/mysql
```

Check available storage:

```bash
df -h /var/backups/mysql
```

Use a separate backup volume or remote storage for production systems where possible. A backup stored only on the same disk as the database may be lost if that disk fails.

# 🗁 Backup a Single Database Using mysqldump

The `mysqldump` utility creates a logical SQL backup of a MySQL database.

Basic command:

```bash
mysqldump -u root -p app_database > app_database.sql
```

MySQL prompts for the password interactively.

A more explicit command:

```bash
mysqldump
    -h localhost
    -P 3306
    -u backup_user
    -p
    app_database
    > /var/backups/mysql/app_database.sql
```

Options:

| Option | Description |
|---|---|
| `-h` | MySQL server hostname |
| `-P` | MySQL server port |
| `-u` | MySQL username |
| `-p` | Prompt for password |
| Database name | Database to export |
| `>` | Redirect output to a file |

The backup file contains SQL statements for the selected database's objects and data.

# 🗁 Create a Consistent InnoDB Backup

For databases using InnoDB, use `--single-transaction` to obtain a consistent transactional snapshot without locking tables for the entire dump.

```bash
mysqldump
    -u backup_user
    -p
    --single-transaction
    --quick
    --routines
    --triggers
    --events
    app_database
    > /var/backups/mysql/app_database.sql
```

Important options:

| Option | Description |
|---|---|
| `--single-transaction` | Starts a consistent transaction for transactional tables |
| `--quick` | Retrieves rows incrementally instead of buffering the complete result |
| `--routines` | Includes stored procedures and functions |
| `--triggers` | Includes triggers |
| `--events` | Includes scheduled events |

`--single-transaction` is especially useful for InnoDB tables. It does not guarantee a consistent backup of nontransactional storage engines such as MyISAM.

Avoid concurrent DDL operations such as `ALTER TABLE`, `DROP TABLE`, or `RENAME TABLE` while this backup is running. Such changes can invalidate the consistency assumptions of the dump.

# 🗁 Backup All Databases

To export all databases:

```bash
mysqldump
    -u root
    -p
    --all-databases
    --single-transaction
    --routines
    --triggers
    --events
    > /var/backups/mysql/all_databases.sql
```

This command includes system databases as well as application databases.

A full logical server backup may contain account and privilege definitions. Treat the output as sensitive and review compatibility requirements before restoring it to a different MySQL version or environment.

# 🗁 Backup Multiple Selected Databases

Use `--databases` to export multiple databases in one dump:

```bash
mysqldump
    -u backup_user
    -p
    --single-transaction
    --databases app_database reporting_database analytics_database
    --routines
    --triggers
    --events
    > /var/backups/mysql/selected_databases.sql
```

The generated SQL includes database creation and selection statements for the specified databases.

# 🗁 Backup Selected Tables

To back up specific tables from a database:

```bash
mysqldump
    -u backup_user
    -p
    --single-transaction
    app_database
    users orders products
    > /var/backups/mysql/selected_tables.sql
```

This is useful when only a subset of a database needs to be exported.

Remember that selected-table backups may omit related tables, views, routines, or other dependencies required by the application.

# 🗁 Exclude Tables from a Backup

To back up a database while excluding specific tables, use `--ignore-table`.

```bash
mysqldump
    -u backup_user
    -p
    --single-transaction
    --ignore-table=app_database.audit_logs
    --ignore-table=app_database.temporary_data
    app_database
    > /var/backups/mysql/app_database_without_logs.sql
```

The option format is:

```text
--ignore-table=database_name.table_name
```

This can reduce backup size when certain data can be regenerated or is stored elsewhere.

Do not exclude tables that are required for application correctness or recovery.

# 🗁 Create a Compressed Backup

SQL dumps can be compressed using `gzip`.

```bash
mysqldump
    -u backup_user
    -p
    --single-transaction
    --routines
    --triggers
    --events
    app_database
| gzip > /var/backups/mysql/app_database.sql.gz
```

Check the compressed file:

```bash
ls -lh /var/backups/mysql/app_database.sql.gz
```

Inspect the archive without extracting it:

```bash
gzip -t /var/backups/mysql/app_database.sql.gz
```

Read the beginning of the SQL dump:

```bash
zcat /var/backups/mysql/app_database.sql.gz | head -n 30
```

Compression reduces storage requirements and transfer time, although the amount of reduction depends on the data.

# 🗁 Create a Timestamped Backup

Timestamped filenames prevent backups from overwriting one another.

```bash
BACKUP_DIR="/var/backups/mysql"
DATABASE="app_database"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")

mysqldump
    -u backup_user
    -p
    --single-transaction
    --routines
    --triggers
    --events
    "$DATABASE"
| gzip > "$BACKUP_DIR/${DATABASE}_${TIMESTAMP}.sql.gz"
```

Example filename:

```text
app_database_2026-12-05_02-00-00.sql.gz
```

Use a consistent naming convention that includes the database name and backup timestamp.

# 🗁 Backup MySQL Using MySQL Shell

MySQL Shell provides additional backup and recovery capabilities, including parallel operations and physical backup support for compatible MySQL environments.

Check the installed version:

```bash
mysqlsh --version
```

Connect to MySQL Shell:

```bash
mysqlsh backup_user@localhost:3306
```

Switch to JavaScript mode if necessary:

```javascript
\js
```

Create a logical dump:

```javascript
util.dumpSchemas(
    ["app_database"],
    "/var/backups/mysql/app_database_dump",
    {
        threads: 4,
        compression: "zstd",
        consistent: true
    }
)
```

The output is a dump directory containing metadata and data files. Preserve the complete directory structure when transferring or storing the backup.

To dump all schemas:

```javascript
util.dumpInstance(
    "/var/backups/mysql/instance_dump",
    {
        threads: 4,
        compression: "zstd",
        consistent: true
    }
)
```

MySQL Shell dump utilities have version and server compatibility requirements. Check the documentation for the installed MySQL Shell release before using these options in production.

# 🗁 Physical Backup with MySQL Enterprise Backup

MySQL Enterprise Backup is a physical backup utility for MySQL Enterprise environments.

A typical full backup command is:

```bash
mysqlbackup
    --user=backup_user
    --password
    --host=localhost
    --backup-dir=/var/backups/mysql/enterprise-full
    backup
```

The utility creates a physical backup that can be prepared and restored using its supported workflow.

Physical backups can be more efficient for large databases because they work with database files rather than exporting every row as SQL.

Use the documentation for the installed MySQL Enterprise Backup version to determine the correct backup, prepare, and restore sequence.

# 🗁 Backup MySQL Using Percona XtraBackup

Percona XtraBackup is an open-source physical backup utility commonly used with supported MySQL and Percona Server versions.

Check the installed version:

```bash
xtrabackup --version
```

Create a full backup:

```bash
sudo xtrabackup
    --backup
    --target-dir=/var/backups/mysql/full
```

Prepare the backup:

```bash
sudo xtrabackup
    --prepare
    --target-dir=/var/backups/mysql/full
```

The prepare operation applies the required transaction log changes so the backup can be used for recovery.

Physical backup procedures depend on the exact MySQL, Percona Server, and XtraBackup versions. Follow the compatibility matrix and documentation for the installed release.

# 🗁 Verify Backup Files

A backup command completing successfully is not sufficient proof that a backup is usable.

Check the file exists:

```bash
ls -lh /var/backups/mysql/
```

Check the file type:

```bash
file /var/backups/mysql/app_database.sql.gz
```

Verify gzip integrity:

```bash
gzip -t /var/backups/mysql/app_database.sql.gz
```

Inspect the dump contents:

```bash
zcat /var/backups/mysql/app_database.sql.gz | head -n 50
```

Search for expected database objects:

```bash
zcat /var/backups/mysql/app_database.sql.gz
    | grep -E 'CREATE TABLE|CREATE VIEW|CREATE PROCEDURE'
```

Generate a SHA-256 checksum:

```bash
sha256sum /var/backups/mysql/app_database.sql.gz
    > /var/backups/mysql/app_database.sql.gz.sha256
```

Verify the checksum later:

```bash
sha256sum -c /var/backups/mysql/app_database.sql.gz.sha256
```

The strongest verification is a successful restoration into an isolated test environment followed by application-level validation.

# 🗁 Transfer Backups to Remote Storage

Use `rsync` to transfer backup files to another server:

```bash
rsync -avh --progress
    /var/backups/mysql/
    backup_user@BACKUP_HOST:/srv/backups/mysql/
```

Use SSH key authentication where appropriate and restrict the remote account to the required backup operations.

For an object-storage environment, use an approved storage client and configure encryption, access control, and retention policies.

A remote backup should not depend on the same credentials or administrative access as the production database wherever practical.

# 🗁 Create an Automated Backup Script

Create a script:

```bash
sudo nano /usr/local/bin/mysql-backup.sh
```

Example script:

```bash
# !/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/var/backups/mysql"
DATABASE="app_database"
TIMESTAMP=$(date +"%Y-%m-%d_%H-%M-%S")
BACKUP_FILE="${BACKUP_DIR}/${DATABASE}_${TIMESTAMP}.sql.gz"
RETENTION_DAYS=14

mkdir -p "$BACKUP_DIR"

if ! mysqldump
    --defaults-extra-file=/etc/mysql/backup.cnf
    --single-transaction
    --quick
    --routines
    --triggers
    --events
    "$DATABASE"
    | gzip > "$BACKUP_FILE"; then

    rm -f "$BACKUP_FILE"
    echo "ERROR: MySQL backup failed" >&2
    exit 1
fi

if ! gzip -t "$BACKUP_FILE"; then
    rm -f "$BACKUP_FILE"
    echo "ERROR: Backup archive verification failed" >&2
    exit 1
fi

sha256sum "$BACKUP_FILE" > "${BACKUP_FILE}.sha256"

find "$BACKUP_DIR"
    -type f
    -name "${DATABASE}_*.sql.gz"
    -mtime +"$RETENTION_DAYS"
    -delete

find "$BACKUP_DIR"
    -type f
    -name "${DATABASE}_*.sql.gz.sha256"
    -mtime +"$RETENTION_DAYS"
    -delete

echo "Backup completed: $BACKUP_FILE"
```

Make the script executable:

```bash
sudo chmod 750 /usr/local/bin/mysql-backup.sh
```

The script uses a MySQL option file instead of placing the password directly in the command.

Create the option file:

```bash
sudo nano /etc/mysql/backup.cnf
```

Example configuration:

```ini
[client]
user=backup_user
password=REPLACE_WITH_SECURE_PASSWORD
host=localhost
port=3306
```

Protect the credentials file:

```bash
sudo chown root:root /etc/mysql/backup.cnf
sudo chmod 600 /etc/mysql/backup.cnf
```

The backup process must run with an account that can read this file. If the script runs as a dedicated backup account, assign ownership and permissions accordingly.

Test the script manually:

```bash
sudo /usr/local/bin/mysql-backup.sh
```

Inspect the generated files:

```bash
ls -lh /var/backups/mysql/
```

# 🗁 Schedule Backups with Cron

Open the crontab for the account that runs the backup:

```bash
sudo crontab -e
```

Schedule a daily backup at 2:00 AM:

```cron
0 2 ** * /usr/local/bin/mysql-backup.sh >> /var/log/mysql-backup.log 2>&1
```

The schedule uses the server's configured timezone.

Verify the cron service:

```bash
systemctl status cron
```

On distributions using the `crond` service:

```bash
systemctl status crond
```

Review the backup log:

```bash
tail -n 100 /var/log/mysql-backup.log
```

For production, configure log rotation and alerting so failures are detected rather than silently accumulating.

# 🗁 Backup Retention Strategy

A retention policy determines how long backup copies are kept.

A common example is:

| Backup type | Retention |
|---|---|
| Daily backups | 14 days |
| Weekly backups | 8 weeks |
| Monthly backups | 12 months |
| Annual backups | According to organizational policy |

A simple retention command for timestamped compressed backups:

```bash
find /var/backups/mysql
    -type f
    -name "app_database_*.sql.gz"
    -mtime +14
    -delete
```

Apply matching retention rules to checksum files and related metadata.

For production systems, consider a backup strategy with multiple independent copies, different storage locations, encryption, and protection against accidental deletion or ransomware.

The 3-2-1 backup principle is a useful baseline:

* Keep at least three copies of important data.
* Store copies on at least two different types of storage.
* Keep at least one copy off-site.

Retention must also account for legal, regulatory, and business requirements.

# 🗁 Backup Security Best Practices

Database backups can contain credentials, personal information, business records, and other sensitive data.

Apply these controls:

* Use a dedicated backup account with only the required privileges.
* Avoid placing passwords directly in shell commands.
* Protect MySQL option files with restrictive permissions.
* Encrypt backups before transferring them to remote storage.
* Restrict access to backup directories.
* Use encrypted transport such as SSH or TLS.
* Separate production credentials from backup-storage credentials.
* Monitor backup access and job execution.
* Apply retention and secure deletion policies.
* Test restoration using controlled access.

For encrypted storage, use an approved encryption mechanism and securely manage its keys. A backup is not recoverable if its encryption key is lost.

# 🗁 Common Backup Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Access denied | Insufficient database privileges | Grant the required backup privileges |
| Disk full | Insufficient backup storage | Free space or use another backup destination |
| Inconsistent backup | Nontransactional tables or concurrent DDL | Use an appropriate locking or maintenance strategy |
| Missing routines | Routine export not enabled | Add `--routines` |
| Missing events | Event export not enabled | Add `--events` |
| Missing triggers | Trigger export not enabled | Add `--triggers` |
| Backup file is empty | Dump command failed or output redirection created an empty file | Check exit status and logs |
| Compression error | Interrupted or incomplete dump | Recreate the backup and verify it with `gzip -t` |
| Authentication failure | Incorrect credentials or authentication configuration | Verify the account and option file |
| Remote transfer failure | Network or SSH access issue | Check connectivity, keys, and remote permissions |
| Backup job does not run | Cron configuration or execution permissions | Inspect crontab, service status, and logs |
| Backup cannot be restored | Corrupt archive or incompatible target environment | Test restoration and verify version compatibility |

# 🗁 Backup Monitoring

Monitor backup jobs instead of relying only on the presence of backup files.

Useful monitoring fields include:

| Field | Purpose |
|---|---|
| Backup date and time | Records when the job ran |
| Database name | Identifies the backed-up database |
| Backup type | Logical, physical, full, or incremental |
| Backup status | Success or failure |
| Backup size | Helps detect unusual changes |
| Duration | Identifies performance changes |
| Destination | Records where the backup is stored |
| Checksum status | Confirms file integrity |
| Retention status | Confirms old backups are managed |
| Restore test date | Records the latest successful recovery test |

Example command to list recent backup files:

```bash
find /var/backups/mysql
    -type f
    -name "*.sql.gz"
    -printf '%TY-%Tm-%Td %TH:%TM %s %p\n'
    | sort -r
```

Alert administrators when a scheduled backup fails, produces an unexpectedly small file, or has not completed within the expected time window.

# 🗁 Test Backup Restoration

A backup is only useful when it can be restored.

Use an isolated test database or test server to validate recovery. Do not overwrite a production database during a routine restore test.

A basic restoration test for a compressed SQL dump:

```bash
mysql -u root -p -e
    "CREATE DATABASE restore_test;"
```

Restore the backup:

```bash
gunzip -c /var/backups/mysql/app_database.sql.gz
    | mysql -u root -p restore_test
```

Check the restored tables:

```bash
mysql -u root -p -D restore_test -e "SHOW TABLES;"
```

Inspect table definitions:

```bash
mysql -u root -p -D restore_test -e
    "SHOW CREATE TABLE users\G"
```

Run application-specific validation queries and confirm that important records, indexes, routines, triggers, and events are available.

After testing, remove the temporary database if it is no longer needed:

```sql
DROP DATABASE restore_test;
```

Schedule restoration tests regularly. A successful backup job does not guarantee that the backup is complete, compatible, or recoverable.

# 🗁 Production Backup Checklist

Use this checklist when implementing or reviewing a production MySQL backup process.

* [ ] MySQL version and storage engines identified.
* [ ] Database size and growth reviewed.
* [ ] Backup type selected according to recovery requirements.
* [ ] Dedicated backup account configured.
* [ ] Backup directory created with restricted permissions.
* [ ] Consistent backup method selected.
* [ ] Required routines, triggers, and events included.
* [ ] Backup files timestamped.
* [ ] Backup compression configured where appropriate.
* [ ] Backup checksums generated and verified.
* [ ] Backup transferred to separate storage.
* [ ] Encryption and access controls configured.
* [ ] Retention policy implemented.
* [ ] Automated schedule configured.
* [ ] Backup logs and failure alerts configured.
* [ ] Restoration tested in an isolated environment.
* [ ] Recovery procedures documented.
* [ ] Backup storage capacity monitored.

# 🗁 Recommended Backup Workflow

For a typical InnoDB-based application database, a practical logical backup workflow is:

1. Inspect the database, storage engines, and server version.
2. Create a dedicated backup account with appropriate privileges.
3. Prepare a secure backup directory.
4. Run `mysqldump` with `--single-transaction`, `--quick`, `--routines`, `--triggers`, and `--events`.
5. Compress the output.
6. Verify the compressed archive.
7. Generate a SHA-256 checksum.
8. Transfer the backup to independent storage.
9. Apply retention rules.
10. Monitor backup execution and storage capacity.
11. Restore a backup into an isolated test environment.
12. Record the latest successful restoration test.

For large databases or systems with strict recovery requirements, evaluate physical backup tools and a documented point-in-time recovery strategy.

# 🗁 Reference Commands

| Task | Command |
|---|---|
| Check MySQL version | `mysql --version` |
| List databases | `SHOW DATABASES;` |
| Backup one database | `mysqldump -u root -p app_database > backup.sql` |
| Backup all databases | `mysqldump -u root -p --all-databases > all.sql` |
| Consistent InnoDB backup | `mysqldump --single-transaction -u root -p app_database > backup.sql` |
| Include routines and events | `mysqldump --routines --events -u root -p app_database > backup.sql` |
| Backup selected tables | `mysqldump -u root -p app_database users orders > tables.sql` |
| Compress a backup | `gzip backup.sql` |
| Verify gzip archive | `gzip -t backup.sql.gz` |
| Generate checksum | `sha256sum backup.sql.gz` |
| Inspect backup directory | `ls -lh /var/backups/mysql/` |

# 🗁 Further Reading

* MySQL documentation: [Backup and Recovery](https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html)
* MySQL documentation: [mysqldump](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html)
* MySQL documentation: [MySQL Shell Utilities](https://dev.mysql.com/doc/mysql-shell/8.4/en/mysql-shell-utilities.html)
* MySQL documentation: [MySQL Enterprise Backup](https://dev.mysql.com/doc/mysql-enterprise-backup/8.4/en/)
* Percona documentation: [Percona XtraBackup](https://docs.percona.com/percona-xtrabackup/)
* MySQL documentation: [Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)

A dependable MySQL backup process combines consistent data capture, secure storage, integrity verification, retention management, monitoring, and regular restoration tests. The objective is not merely to create backup files, but to ensure that the database can be recovered within the required business recovery objectives.
