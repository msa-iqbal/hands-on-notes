# Restore MySQL Database

MySQL database restoration is the process of recovering database structures, records, indexes, stored procedures, functions, triggers, and other database objects from a backup.

A reliable restoration procedure is essential for disaster recovery, accidental data deletion, database migration, server replacement, application rollback, and recovery from data corruption.

This guide covers restoring logical SQL dumps, compressed backups, selected databases and tables, MySQL Shell dumps, and physical backups. It also explains validation, common errors, and production recovery practices.

# 🗁 Restoration Methods

The restoration method depends on the backup format.

| Backup format | Restoration utility | Description |
|---|---|---|
| Plain SQL dump | `mysql` | Executes SQL statements from a dump file |
| Compressed SQL dump | `gzip` and `mysql` | Decompresses and imports SQL |
| MySQL Shell dump | `mysqlsh` | Imports logical dump directories |
| MySQL Enterprise Backup | `mysqlbackup` | Restores physical database backups |
| Percona XtraBackup | `xtrabackup` | Prepares and restores physical backups |

A backup must be restored using a compatible procedure. A physical backup directory cannot simply be imported using the `mysql` command.

# 🗁 Restoration Architecture

A typical logical restoration follows this process:

```mermaid
flowchart TD
    A["Locate Backup"] --> B["Verify Backup Integrity"]
    B --> C{"Backup Valid?"}
    C -->|No| D["Locate Another Valid Backup"]
    C -->|Yes| E["Prepare MySQL Server"]
    E --> F["Create Destination Database"]
    F --> G["Import Backup"]
    G --> H["Validate Database Objects"]
    H --> I["Validate Application Data"]
    I --> J{"Validation Passed?"}
    J -->|No| K["Investigate Restoration Errors"]
    K --> G
    J -->|Yes| L["Enable Application Access"]
    L --> M["Monitor Database"]
```

# 🗁 Prerequisites

Before restoring a MySQL database, collect the following information:

* Backup file or backup directory.
* Original database name.
* Target database name.
* MySQL server hostname and port.
* MySQL username and password.
* MySQL server version.
* Backup format and creation time.
* Required database character set and collation.
* Required storage engines.
* Required routines, triggers, and events.
* Available destination disk space.

Check the installed MySQL version:

```bash
mysql --version
```

Connect to the MySQL server:

```bash
mysql -u root -p
```

Check the server version:

```sql
SELECT VERSION();
```

List available databases:

```sql
SHOW DATABASES;
```

# 🗁 Locate and Verify the Backup

Inspect the backup directory:

```bash
ls -lh /var/backups/mysql/
```

Identify the backup file:

```bash
file /var/backups/mysql/app_database.sql
```

For a compressed backup:

```bash
file /var/backups/mysql/app_database.sql.gz
```

Test gzip integrity:

```bash
gzip -t /var/backups/mysql/app_database.sql.gz
```

Verify a previously generated SHA-256 checksum:

```bash
sha256sum -c /var/backups/mysql/app_database.sql.gz.sha256
```

A successful checksum verification confirms that the file matches the checksum record. It does not prove that the SQL statements can be imported successfully.

For production recovery, verify that the backup was created successfully and corresponds to the intended recovery point.

# 🗁 Prepare the MySQL Server

Check whether the MySQL service is running:

```bash
sudo systemctl status mysql
```

Start the service if necessary:

```bash
sudo systemctl start mysql
```

Check disk space:

```bash
df -h
```

Inspect MySQL data-directory configuration:

```sql
SHOW VARIABLES LIKE 'datadir';
```

Ensure that the destination server has sufficient storage for the restored database, indexes, temporary operations, and transaction logs.

For a major-version migration, verify that the backup format, SQL syntax, character sets, collations, and application dependencies are compatible with the destination MySQL version.

# 🗁 Create the Destination Database

Connect to MySQL:

```bash
mysql -u root -p
```

Create a database:

```sql
CREATE DATABASE app_database
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_ai_ci;
```

The selected collation is available in supported MySQL 8.0 releases. For older versions or different MySQL-compatible servers, select a supported collation.

Inspect the database configuration:

```sql
SHOW CREATE DATABASE app_database;
```

List databases:

```sql
SHOW DATABASES;
```

If the SQL dump already contains `CREATE DATABASE` and `USE` statements, a separate database creation step may not be necessary. Inspect the dump before importing it.

# 🗁 Restore a Plain SQL Backup

For an uncompressed SQL dump, use the `mysql` command-line client.

```bash
mysql -u root -p app_database < /var/backups/mysql/app_database.sql
```

The command imports SQL statements into the specified database.

For a remote MySQL server:

```bash
mysql
    -h DESTINATION_HOST
    -P 3306
    -u root
    -p
    app_database
    < /var/backups/mysql/app_database.sql
```

For automated execution where a nonzero exit status must be detected:

```bash
mysql
    --host=DESTINATION_HOST
    --port=3306
    --user=backup_user
    --password
    app_database
    < /var/backups/mysql/app_database.sql
```

The client prompts for the password. Avoid placing passwords directly in command arguments or scripts.

# 🗁 Restore a Compressed SQL Backup

If the backup was created using `gzip`, decompress it and pipe the output directly into MySQL.

```bash
gunzip -c /var/backups/mysql/app_database.sql.gz
    | mysql -u root -p app_database
```

Alternatively, extract the SQL file first:

```bash
gunzip /var/backups/mysql/app_database.sql.gz
```

Then import it:

```bash
mysql -u root -p app_database < /var/backups/mysql/app_database.sql
```

To preserve the compressed archive, use `gunzip -c` rather than extracting over the original file.

# 🗁 Restore All Databases

If the backup was created using `mysqldump --all-databases`, it normally contains database creation and selection statements.

Restore the complete dump:

```bash
mysql -u root -p < /var/backups/mysql/all_databases.sql
```

For a compressed full-server backup:

```bash
gunzip -c /var/backups/mysql/all_databases.sql.gz
    | mysql -u root -p
```

A full-server dump may contain system database objects and account definitions. Review its contents and compatibility before restoring it to an existing server.

Restoring system databases over an active production environment can affect accounts, privileges, and server configuration. For a major recovery, use an appropriately prepared destination and follow the supported upgrade and recovery procedures.

# 🗁 Restore Multiple Selected Databases

A dump created using `mysqldump --databases` contains database creation and selection statements.

Restore it without specifying a database name:

```bash
mysql -u root -p < /var/backups/mysql/selected_databases.sql
```

The SQL file selects and populates the databases included in the dump.

If the backup does not contain database creation statements, create the required destination databases before importing it.

# 🗁 Restore Selected Tables

A dump containing selected tables can be imported into an existing database:

```bash
mysql -u root -p app_database
    < /var/backups/mysql/selected_tables.sql
```

Verify the restored tables:

```sql
USE app_database;

SHOW TABLES;
```

Inspect an individual table:

```sql
SHOW CREATE TABLE users\G
```

Check the number of records:

```sql
SELECT COUNT(*) FROM users;
```

A selected-table backup may not include all related foreign-key dependencies, views, routines, or application data. Validate these dependencies before using a partial restoration in production.

# 🗁 Restore into a Different Database Name

A backup may need to be restored under a new database name for testing, migration, or recovery.

For a dump that does not contain hard-coded database selection statements:

```bash
mysql -u root -p restore_database
    < /var/backups/mysql/app_database.sql
```

Create the destination first:

```sql
CREATE DATABASE restore_database
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_0900_ai_ci;
```

If the dump contains `CREATE DATABASE` or `USE app_database` statements, simply specifying a different database on the command line will not necessarily redirect all statements to the new database.

Inspect and adapt the SQL dump carefully when changing database names. Avoid blind text replacement because database names may appear in stored routines, strings, comments, or application data.

# 🗁 Restore MySQL Shell Logical Dumps

MySQL Shell provides logical dump import utilities for backups created with `util.dumpSchemas()` or `util.dumpInstance()`.

Check MySQL Shell:

```bash
mysqlsh --version
```

Connect to the destination:

```bash
mysqlsh restore_user@DESTINATION_HOST:3306
```

Switch to JavaScript mode:

```javascript
\js
```

Import a schema dump:

```javascript
util.loadDump(
    "/var/backups/mysql/app_database_dump",
    {
        threads: 4,
        showProgress: true
    }
)
```

Import an instance dump:

```javascript
util.loadDump(
    "/var/backups/mysql/instance_dump",
    {
        threads: 4,
        showProgress: true
    }
)
```

The import process may require additional options depending on the source and destination versions, account configuration, and dump metadata.

Review the dump directory and MySQL Shell documentation before executing an instance-level restore. Instance dumps can contain multiple schemas and account-related objects.

# 🗁 Restore MySQL Enterprise Backup

MySQL Enterprise Backup creates physical backups and requires its own restoration workflow.

Inspect the backup directory:

```bash
ls -lh /var/backups/mysql/enterprise-full
```

Prepare the backup if it has not already been prepared:

```bash
mysqlbackup
    --backup-dir=/var/backups/mysql/enterprise-full
    apply-log
```

Stop the MySQL service before replacing the server's data files:

```bash
sudo systemctl stop mysql
```

Restore the prepared backup:

```bash
mysqlbackup
    --backup-dir=/var/backups/mysql/enterprise-full
    --datadir=/var/lib/mysql
    copy-back
```

Ensure that the restored data directory has the correct ownership:

```bash
sudo chown -R mysql:mysql /var/lib/mysql
```

Start MySQL:

```bash
sudo systemctl start mysql
```

Check the service:

```bash
sudo systemctl status mysql
```

The exact restore commands and options depend on the MySQL Enterprise Backup release and how the backup was created. Verify the installed version's documentation before replacing a production data directory.

# 🗁 Restore Percona XtraBackup

Percona XtraBackup creates physical backups for supported MySQL and Percona Server environments.

Check the installed version:

```bash
xtrabackup --version
```

A typical prepared backup can be restored as follows.

Stop MySQL:

```bash
sudo systemctl stop mysql
```

Prepare the backup if necessary:

```bash
sudo xtrabackup
    --prepare
    --target-dir=/var/backups/mysql/full
```

Ensure the destination data directory is empty before copying back. Preserve the existing directory separately if it contains data that must be retained.

Restore the prepared backup:

```bash
sudo xtrabackup
    --copy-back
    --target-dir=/var/backups/mysql/full
```

Correct ownership:

```bash
sudo chown -R mysql:mysql /var/lib/mysql
```

Start the service:

```bash
sudo systemctl start mysql
```

Verify the server:

```bash
sudo systemctl status mysql
```

Physical restoration is version-sensitive. Use the compatibility documentation for the installed XtraBackup release and the corresponding MySQL or Percona Server version.

# 🗁 Restore Stored Procedures, Functions, Triggers, and Events

A logical backup must include required database objects beyond tables and records.

For backups created with `mysqldump`, include:

```bash
--routines --triggers --events
```

Inspect stored procedures and functions:

```sql
SHOW PROCEDURE STATUS
WHERE Db = 'app_database';
```

```sql
SHOW FUNCTION STATUS
WHERE Db = 'app_database';
```

Inspect triggers:

```sql
SHOW TRIGGERS FROM app_database;
```

Inspect scheduled events:

```sql
SHOW EVENTS FROM app_database;
```

Check whether the event scheduler is enabled:

```sql
SHOW VARIABLES LIKE 'event_scheduler';
```

If required, configure it according to the server's operational policy.

# 🗁 Restore Database Users and Privileges

Database data and account management are separate concerns in MySQL.

List accounts:

```sql
SELECT
    user,
    host
FROM mysql.user
ORDER BY user, host;
```

Create an application account when necessary:

```sql
CREATE USER 'app_user'@'localhost'
IDENTIFIED BY 'REPLACE_WITH_SECURE_PASSWORD';
```

Grant required privileges:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON app_database.*
TO 'app_user'@'localhost';
```

Inspect grants:

```sql
SHOW GRANTS FOR 'app_user'@'localhost';
```

For a remote application host, use an appropriately restricted host pattern rather than granting access from every host without a specific requirement.

Avoid copying the entire `mysql` system database between unrelated MySQL versions as a general account migration method. Prefer supported account-management statements or MySQL Shell dump options appropriate to the installed versions.

# 🗁 Validate the Restored Database

A successful import command does not guarantee a complete recovery.

List restored databases:

```sql
SHOW DATABASES;
```

Select the database:

```sql
USE app_database;
```

List tables:

```sql
SHOW TABLES;
```

Inspect table definitions:

```sql
SHOW CREATE TABLE users\G
```

Check table status:

```sql
SHOW TABLE STATUS;
```

Check exact row counts for important tables:

```sql
SELECT COUNT(*) FROM users;
SELECT COUNT(*) FROM orders;
SELECT COUNT(*) FROM products;
```

Inspect storage engines:

```sql
SELECT
    table_name,
    engine,
    table_rows
FROM information_schema.tables
WHERE table_schema = 'app_database'
ORDER BY table_name;
```

Check indexes:

```sql
SHOW INDEX FROM users;
```

Check foreign-key constraints:

```sql
SELECT
    table_name,
    constraint_name,
    referenced_table_name
FROM information_schema.key_column_usage
WHERE table_schema = 'app_database'
  AND referenced_table_name IS NOT NULL;
```

Validate:

* Required databases and tables exist.
* Important records are present.
* Table definitions match expectations.
* Indexes and constraints exist.
* Stored procedures and functions are available.
* Triggers and events are restored.
* Users and privileges are correct.
* Application queries work.
* Character sets and collations are correct.

For critical systems, compare exact record counts or application-specific checksums against the source or backup metadata.

# 🗁 Restore with Binary Logs for Point-in-Time Recovery

MySQL binary logs record database changes and can be used to recover changes made after a full backup.

Point-in-time recovery generally involves:

1. Restoring a suitable full backup.
2. Identifying the required binary log files.
3. Applying binary log events from the backup position or timestamp.
4. Stopping replay at the desired recovery point.
5. Validating the recovered database.

List binary log files:

```sql
SHOW BINARY LOGS;
```

Inspect the current binary log:

```sql
SHOW MASTER STATUS;
```

For newer MySQL releases, the corresponding source-status statement is:

```sql
SHOW BINARY LOG STATUS;
```

The availability of these statements depends on the MySQL version.

Inspect binary log events:

```bash
mysqlbinlog /var/lib/mysql/binlog.000001
```

Replay binary logs into the restored server:

```bash
mysqlbinlog
    /var/lib/mysql/binlog.000001
    /var/lib/mysql/binlog.000002
| mysql -u root -p
```

To stop replay at a specific time:

```bash
mysqlbinlog
    --stop-datetime="2026-12-05 10:30:00"
    /var/lib/mysql/binlog.000001
| mysql -u root -p
```

For reliable point-in-time recovery, use the binary log position or timestamp associated with the full backup. Ensure the required binary logs are complete and available.

Do not replay arbitrary binary logs without understanding their sequence and recovery position. Replaying the wrong events can introduce duplicate operations or move the database beyond the intended recovery point.

# 🗁 Common Restoration Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Access denied | Incorrect account privileges or authentication | Verify credentials and required privileges |
| Unknown database | Destination database does not exist | Create it or restore a dump containing database creation statements |
| Table already exists | Destination contains conflicting objects | Use a clean destination or plan object replacement |
| Duplicate entry | Existing records conflict with imported data | Restore into a clean database or investigate the conflict |
| Unknown collation | Source collation is unavailable on destination | Select a compatible collation or use a compatible server |
| Incompatible SQL syntax | MySQL versions differ | Review version compatibility and adjust the migration |
| Foreign-key constraint failure | Referenced records or tables are missing | Restore dependencies in the correct order and inspect constraints |
| Missing routine | Backup omitted stored routines | Include `--routines` in the logical backup |
| Missing events | Backup omitted scheduled events | Include `--events` and validate the event scheduler |
| Disk full | Insufficient destination storage | Free space or expand the storage volume |
| Restore process interrupted | Network, server, or client failure | Check logs and restart from a clean recovery point |
| Incorrect ownership or permissions | Accounts were not recreated | Create accounts and grant the required privileges |
| Physical backup will not start | Data files, ownership, or version mismatch | Follow the backup tool's compatible restore procedure |

# 🗁 Production Restoration Procedure

For production recovery, use a controlled sequence.

1. Identify the incident and required recovery point.
2. Confirm the selected backup and verify its integrity.
3. Identify the backup type and compatible restoration utility.
4. Prepare a recovery server or maintenance environment.
5. Preserve existing database files and logs when investigation may be required.
6. Stop application writes when necessary.
7. Restore the full backup.
8. Apply binary logs if point-in-time recovery is required.
9. Validate database objects, data, indexes, and constraints.
10. Recreate or verify application accounts and permissions.
11. Test application connectivity and critical workflows.
12. Confirm the recovered database meets the required recovery objectives.
13. Redirect application traffic.
14. Monitor errors, performance, and database health.
15. Document the incident and restoration outcome.

# 🗁 Recovery Validation Checklist

* [ ] Backup file or directory identified.
* [ ] Backup creation time confirmed.
* [ ] Backup checksum verified where available.
* [ ] Backup format identified.
* [ ] MySQL version compatibility checked.
* [ ] Destination storage checked.
* [ ] Destination database prepared.
* [ ] Restoration command completed successfully.
* [ ] Required tables and views verified.
* [ ] Important record counts checked.
* [ ] Indexes and constraints verified.
* [ ] Stored procedures and functions verified.
* [ ] Triggers and events verified.
* [ ] User accounts and privileges verified.
* [ ] Binary logs replayed when required.
* [ ] Application connectivity tested.
* [ ] Critical business workflows tested.
* [ ] Recovery point and recovery time documented.
* [ ] Monitoring enabled.
* [ ] New backup scheduled after recovery.

# 🗁 Post-Restoration Maintenance

After restoration, review server health and database performance.

Check the MySQL service:

```bash
sudo systemctl status mysql
```

Check database uptime:

```sql
SHOW GLOBAL STATUS LIKE 'Uptime';
```

Check connections:

```sql
SHOW PROCESSLIST;
```

Check important configuration values:

```sql
SHOW VARIABLES LIKE 'max_connections';
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SHOW VARIABLES LIKE 'character_set_server';
SHOW VARIABLES LIKE 'collation_server';
```

Review MySQL error logs:

```bash
sudo journalctl -u mysql -n 100 --no-pager
```

Depending on the installation, the error log may also be stored in a configured file such as:

```text
/var/log/mysql/error.log
```

After confirming recovery, create a new backup and verify that it can be restored.

# 🗁 Reference Commands

| Task | Command |
|---|---|
| Check MySQL version | `mysql --version` |
| List databases | `SHOW DATABASES;` |
| Create database | `CREATE DATABASE app_database;` |
| Restore SQL backup | `mysql -u root -p app_database < backup.sql` |
| Restore compressed backup | `gunzip -c backup.sql.gz \| mysql -u root -p app_database` |
| Restore all databases | `mysql -u root -p < all_databases.sql` |
| Inspect tables | `SHOW TABLES;` |
| Check table definition | `SHOW CREATE TABLE users\G` |
| Count records | `SELECT COUNT(*) FROM users;` |
| Inspect triggers | `SHOW TRIGGERS;` |
| Inspect events | `SHOW EVENTS;` |
| Inspect binary logs | `SHOW BINARY LOGS;` |

# 🗁 Further Reading

* MySQL documentation: [Backup and Recovery](https://dev.mysql.com/doc/refman/8.4/en/backup-and-recovery.html)
* MySQL documentation: [mysqldump](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html)
* MySQL documentation: [Restoring Backups](https://dev.mysql.com/doc/refman/8.4/en/using-mysqldump.html)
* MySQL documentation: [MySQL Shell Utilities](https://dev.mysql.com/doc/mysql-shell/8.4/en/mysql-shell-utilities.html)
* MySQL documentation: [Point-in-Time Recovery](https://dev.mysql.com/doc/refman/8.4/en/point-in-time-recovery.html)
* MySQL documentation: [mysqlbinlog](https://dev.mysql.com/doc/refman/8.4/en/mysqlbinlog.html)
* Percona documentation: [Percona XtraBackup](https://docs.percona.com/percona-xtrabackup/)

A successful MySQL restoration is a verified recovery of database structures, records, dependencies, permissions, and application functionality. Regular restoration tests are essential because a backup that has never been tested is not a proven recovery solution.
