# Full Database Backup

A full database backup creates a complete copy of the selected database or backup scope at a particular point in time.

It is one of the fundamental backup methods used to protect database systems against accidental data loss, hardware failures, software problems, and infrastructure disasters.

Unlike incremental and differential backups, a full backup does not depend on an earlier backup to represent the selected backup scope.

However, some database recovery workflows still require additional transaction logs or other recovery information to provide crash consistency or point-in-time recovery.

Full backups are commonly used as the foundation of database backup strategies because they provide a clear starting point for restoration.

# 🗁 What Is a Full Backup?

A full backup copies all data and required database objects within the selected backup scope.

Depending on the database engine and backup method, this may include:

* Tables and records.
* Schemas.
* Indexes.
* Constraints.
* Views.
* Functions and procedures.
* Triggers.
* Database metadata.
* Required physical storage files.
* Global objects when included by the selected tool.

Example:

```text
Production Database
        |
        v
   Full Backup
        |
        v
+----------------------+
| Database Objects     |
| Tables and Records   |
| Indexes              |
| Constraints          |
| Metadata             |
+----------------------+
        |
        v
   Backup Storage
```

A full backup provides a complete backup set for its defined scope.

It does not necessarily include every resource required to rebuild an entire application environment. Database roles, external files, configuration, encryption keys, and other dependencies may need separate protection.

# 🗁 Characteristics of Full Backups

Full backups have several important characteristics.

**Complete Backup Scope**

All selected data and objects are copied into the backup.

**Independent Restoration**

A full backup generally does not require earlier full or incremental backup files to restore its selected scope.

**Simple Recovery Chain**

Restoration is usually easier to understand because it starts with one complete backup set.

**Higher Storage Requirements**

Repeatedly copying all data can consume significant storage.

**Longer Backup Duration**

Large databases may require substantial time and resources to back up.

**Recovery Flexibility**

A full backup can serve as the starting point for more advanced recovery workflows when combined with transaction logs.

# 🗁 Full Backup Architecture

A typical full backup architecture contains a production database, a backup process, and separate storage.

```text
+----------------------+
| Production Database  |
+----------------------+
           |
           v
+----------------------+
| Backup Tool          |
+----------------------+
           |
           v
+----------------------+
| Backup File          |
+----------------------+
           |
           v
+----------------------+
| Local Backup Storage |
+----------------------+
           |
           v
+----------------------+
| Remote Backup Storage|
+----------------------+
```

A production backup system should protect the backup independently of the database server.

For important systems, maintain an additional immutable or offline copy.

# 🗁 Logical Full Backup

A logical full backup exports the logical contents of a database.

It commonly contains SQL statements or a database-specific logical dump representation.

Examples:

* PostgreSQL `pg_dump`.
* MySQL `mysqldump`.
* MongoDB `mongodump`.

Logical backups are useful for:

* Database migration.
* Database cloning.
* Selective object restoration.
* Cross-environment data transfer.
* Development and testing environments.

A logical backup does not necessarily include every instance-level configuration or global object.

Its scope depends on the selected tool and options.

# 🗁 PostgreSQL Full Logical Backup

PostgreSQL provides `pg_dump` for backing up an individual database.

Example database:

```sql
CREATE DATABASE company_db;
```

Create a full logical backup in custom format:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F c \
  -f company_db_full.dump
```

Explanation:

| Option | Description |
| --- | --- |
| `-U postgres` | Database user |
| `-d company_db` | Database name |
| `-F c` | Custom archive format |
| `-f` | Output file |

The custom format supports selective restoration and parallel restoration through `pg_restore`.

For a plain SQL backup:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F p \
  -f company_db_full.sql
```

Plain SQL backups can be restored using `psql`.

# 🗁 PostgreSQL Cluster-Wide Logical Backup

`pg_dump` backs up one database.

To export all databases and global objects in a PostgreSQL cluster, use `pg_dumpall`.

Example:

```bash
pg_dumpall \
  -U postgres \
  > postgres_cluster_backup.sql
```

This produces a SQL script containing database definitions, database contents, and global objects such as roles and tablespaces.

Global objects matter because database restoration may depend on roles and ownership information.

A cluster-wide logical dump is not the same as a physical backup of the PostgreSQL cluster.

# 🗁 PostgreSQL Full Physical Backup

A physical backup copies the database cluster's physical storage files using a PostgreSQL-supported backup mechanism.

PostgreSQL provides `pg_basebackup`.

Example:

```bash
pg_basebackup \
  -U replication_user \
  -D /backups/postgres/full \
  -Fp \
  -Xs \
  -P
```

Explanation:

| Option | Description |
| --- | --- |
| `-U` | Database connection user |
| `-D` | Destination directory |
| `-Fp` | Plain directory output format |
| `-Xs` | Include required WAL using the streaming method |
| `-P` | Display progress |

The backup user must have the required replication privileges and the server must be configured appropriately.

A physical backup is useful for rebuilding a compatible PostgreSQL cluster.

For point-in-time recovery, a suitable base backup must be combined with the required WAL files and recovery configuration.

**Important:** `pg_basebackup` is not a replacement for preserving PostgreSQL configuration, tablespace-related dependencies, backup metadata, and the WAL archive required by the recovery design.

# 🗁 MySQL Full Logical Backup

MySQL provides `mysqldump` for logical backups.

Example:

```bash
mysqldump \
  -u root \
  -p \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  company_db \
  > company_db_full.sql
```

Explanation:

| Option | Description |
| --- | --- |
| `-u root` | Database user |
| `-p` | Prompt for password |
| `--single-transaction` | Use a consistent transaction snapshot where supported |
| `--routines` | Include stored procedures and functions |
| `--triggers` | Include triggers |
| `--events` | Include scheduled events |
| `company_db` | Database to export |

For InnoDB tables, `--single-transaction` can create a consistent logical backup without locking all tables for the entire dump.

It does not guarantee the same consistency for nontransactional storage engines.

Concurrent schema changes can also affect backup reliability.

# 🗁 MongoDB Full Logical Backup

MongoDB provides `mongodump` for exporting database contents into BSON files and metadata.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=company_db \
  --out=/backups/mongodb/full/
```

This creates a logical backup of the selected database.

For a deployment with ongoing writes, consider consistency requirements carefully.

For replica sets, `mongodump --oplog` can be used to capture oplog information for a consistent dump across supported conditions. Its use has deployment and command restrictions.

For sharded clusters, use a backup procedure designed for coordinated cluster consistency rather than assuming that independent dumps of individual shards represent one consistent cluster-wide point in time.

# 🗁 Redis Full Backup

Redis provides RDB snapshots for creating point-in-time copies of its dataset.

A manual snapshot can be requested with:

```bash
redis-cli BGSAVE
```

Redis creates the RDB snapshot in the configured persistence location.

Inspect persistence information:

```bash
redis-cli INFO persistence
```

Important fields include:

* `rdb_last_save_time`
* `rdb_last_bgsave_status`
* `rdb_last_bgsave_time_sec`
* `rdb_changes_since_last_save`

A successful `BGSAVE` creates a snapshot, but a backup strategy must also copy the resulting file to independent storage.

If Redis uses AOF persistence, the backup procedure must account for its active persistence files and manifest.

# 🗁 Online Full Backup vs Offline Full Backup

A full backup can be created while the database is running or after it has been stopped, depending on the database engine and backup method.

| Feature | Online full backup | Offline full backup |
| --- | --- | --- |
| Database availability | Remains available | Database is stopped |
| Application interruption | Usually minimal | Required during backup |
| Consistency mechanism | Database-supported snapshot or backup process | Clean shutdown and complete file capture |
| Operational complexity | Can be higher | Often simpler |
| Production suitability | Common | Depends on downtime requirements |

Online backups are generally preferable for production systems that cannot tolerate significant downtime.

Offline backups can be useful for small databases, controlled maintenance windows, or specific infrastructure workflows.

Never assume that copying active database files without a supported backup procedure creates a valid full backup.

# 🗁 Backup Compression

Full backups can consume significant storage.

Compression reduces backup size and may reduce network transfer requirements.

PostgreSQL custom-format dumps support compression.

Example:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F c \
  -Z 6 \
  -f company_db_full.dump
```

The compression level trades CPU usage against backup size and processing time.

Other database tools provide their own compression options.

Compression should be measured rather than selected blindly.

Consider:

* CPU availability.
* Database workload.
* Backup duration.
* Network bandwidth.
* Storage cost.
* Restore performance.

# 🗁 Backup Naming Conventions

Consistent naming conventions make backup management easier.

Example:

```text
database-name_backup-type_timestamp.extension
```

Example backup filenames:

```text
company_db_full_20261127.dump
company_db_full_20261127.sql
postgres_cluster_full_20261127.sql
mongodb_full_20261127/
redis_full_20261127.rdb
```

A good naming convention should communicate:

* Database or cluster name.
* Backup type.
* Creation timestamp.
* Backup format.
* Environment where appropriate.

Use timestamps that include a consistent time-zone convention, preferably UTC for centralized backup systems.

Avoid including passwords, secrets, or sensitive information in filenames.

# 🗁 Full Backup Scheduling

Full backups should be scheduled according to database size, change frequency, recovery objectives, and storage capacity.

Example schedule:

| Backup | Schedule | Retention |
| --- | --- | --- |
| Full backup | Weekly | 4 weeks |
| Monthly full backup | Monthly | 12 months |
| Restore test | Monthly | Test records retained |
| Integrity verification | After each backup | According to audit policy |

A full backup can also serve as the baseline for incremental or differential backups.

The schedule must account for backup duration and avoid resource-intensive jobs overlapping with critical application workloads.

# 🗁 Full Backup Storage Management

A backup storage plan should consider both capacity and recovery performance.

Example:

```text
/backups/
    postgresql/
        full/
            company_db_20261120.dump
            company_db_20261127.dump

    mysql/
        full/
            company_db_20261127.sql

    mongodb/
        full/
            20261127/

    redis/
        full/
            dump_20261127.rdb
```

This is an illustrative directory structure.

Production backup storage should also provide:

* Restricted permissions.
* Encryption.
* Separate storage infrastructure.
* Remote or off-site copies.
* Retention automation.
* Monitoring.
* Integrity verification.

Do not assume that a directory structure alone provides backup security or resilience.

# 🗁 Automating PostgreSQL Full Backups

A simple Bash script can automate PostgreSQL logical full backups.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/backups/postgresql/full"
DATABASE="company_db"
TIMESTAMP="$(date -u +%Y%m%d_%H%M%S)"
BACKUP_FILE="${BACKUP_DIR}/${DATABASE}_${TIMESTAMP}.dump"

mkdir -p "$BACKUP_DIR"

echo "Starting backup: $DATABASE"

pg_dump \
    -U backup_user \
    -d "$DATABASE" \
    -F c \
    -f "$BACKUP_FILE"

if [[ ! -s "$BACKUP_FILE" ]]; then
    echo "Backup file is missing or empty" >&2
    exit 1
fi

sha256sum "$BACKUP_FILE" \
    > "${BACKUP_FILE}.sha256"

echo "Backup completed: $BACKUP_FILE"
```

The script:

* Creates a timestamped backup filename.
* Creates the backup directory.
* Executes `pg_dump`.
* Checks that the resulting file is nonempty.
* Generates a checksum file.
* Reports completion.

For production use, add:

* Secure credential management.
* Restricted file permissions.
* Remote storage transfer.
* Retention policies.
* Centralized logging.
* Failure alerts.
* Restore verification.

# 🗁 Scheduling with Cron

Linux cron can execute backup scripts automatically.

Edit the current user's crontab:

```bash
crontab -e
```

Example:

```cron
0 1 * * 0 /usr/local/bin/backup-postgresql.sh
```

This schedules the backup every Sunday at 01:00 according to the cron environment's local time.

Redirect output to a log file if the script does not already use centralized logging:

```cron
0 1 * * 0 /usr/local/bin/backup-postgresql.sh >> /var/log/postgresql-backup.log 2>&1
```

Ensure that the cron environment has access to the required database credentials, commands, directories, and permissions.

For more complex environments, dedicated job schedulers or backup orchestration systems may be more appropriate.

# 🗁 Restoring a Full PostgreSQL Logical Backup

A PostgreSQL custom-format backup can be restored with `pg_restore`.

Create a target database:

```bash
createdb -U postgres company_restore
```

Restore the backup:

```bash
pg_restore \
  -U postgres \
  -d company_restore \
  company_db_full.dump
```

For a plain SQL dump, use `psql`:

```bash
psql \
  -U postgres \
  -d company_restore \
  -f company_db_full.sql
```

A custom-format dump also supports selective restoration and options such as parallel jobs.

For example:

```bash
pg_restore \
  -U postgres \
  -d company_restore \
  -j 4 \
  company_db_full.dump
```

Parallel restoration can improve performance, depending on the archive structure and available resources.

# 🗁 Restoring a MySQL Full Backup

A logical SQL backup can be restored with the MySQL client.

Create the target database:

```sql
CREATE DATABASE company_restore;
```

Restore the SQL file:

```bash
mysql \
  -u root \
  -p \
  company_restore \
  < company_db_full.sql
```

After restoration, validate tables, routines, triggers, events, permissions, and representative application queries.

# 🗁 Restoring a MongoDB Full Backup

A database backup created with `mongodump` can be restored with `mongorestore`.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --db=company_restore \
  /backups/mongodb/full/company_db/
```

The restore target should be selected carefully to avoid overwriting production data unintentionally.

Options such as `--drop` can remove existing collections before restoration. Use them only when the consequences are understood.

# 🗁 Full Backup Verification

A backup should be verified before being considered operationally successful.

Useful checks include:

**File Validation**

```bash
ls -lh /backups/postgresql/full/
```

**Checksum Validation**

```bash
sha256sum -c company_db_20261127.dump.sha256
```

Use the actual checksum filename generated by the backup process.

**PostgreSQL Archive Inspection**

```bash
pg_restore --list company_db_full.dump
```

This inspects the archive's table of contents.

It does not prove that the complete database can be restored successfully.

**Restore Testing**

Restore the backup into an isolated environment.

**Data Validation**

Compare expected tables, row counts, constraints, and representative application queries.

A successful restoration test provides much stronger evidence of recoverability than checking file existence alone.

# 🗁 Full Backup Advantages

* Provides a complete copy of the selected backup scope.
* Simplifies restoration.
* Does not depend on earlier incremental backups for the same scope.
* Supports database migration and cloning.
* Provides a baseline for incremental and differential backup strategies.
* Can support point-in-time recovery when combined with required transaction logs.
* Makes backup validation and inventory management easier.

# 🗁 Full Backup Disadvantages

* Can require substantial storage capacity.
* May take a long time for large databases.
* Can increase CPU, disk I/O, and network usage.
* Repeatedly copies unchanged data.
* Large backups may take considerable time to transfer.
* A full backup alone may not meet strict RPO requirements.
* Backup and restoration performance must be planned carefully.

# 🗁 Common Full Backup Mistakes

**Backing Up Only the Main Database**

Required roles, permissions, tablespaces, configuration, and external dependencies may be omitted.

**Assuming Full Backup Means Entire Infrastructure**

A database backup does not automatically include application servers, external object storage, secrets, or deployment configuration.

**Ignoring Backup Consistency**

Copying active database files without a supported mechanism can produce an unusable backup.

**Not Protecting Backup Files**

Backups should not be readable or modifiable by unauthorized users.

**Ignoring Restore Duration**

A backup that takes too long to restore may violate the organization's RTO.

**Using Only One Backup Copy**

A single backup file on one storage device is a single point of failure.

**Never Testing Restoration**

Backup creation without restoration testing leaves recovery capability unverified.

# 🗁 Practical Exercises

**Exercise: Create a PostgreSQL Full Logical Backup**

Create a database containing multiple tables, indexes, constraints, and sample records.

Use `pg_dump` to generate a custom-format backup.

Inspect its contents using `pg_restore --list`.

**Exercise: Restore a PostgreSQL Backup**

Create a separate database and restore the custom-format backup.

Compare the restored schema and representative records with the original database.

**Exercise: Create a MySQL Full Backup**

Use `mysqldump` to export a database.

Include routines, triggers, and events where appropriate.

Restore the SQL file into another database.

**Exercise: Create a MongoDB Backup**

Use `mongodump` to export a sample database.

Restore it under a different database name.

Verify collections and document counts.

**Exercise: Automate Full Backups**

Create a Bash script that generates timestamped PostgreSQL backups and checksums.

Schedule it with cron.

**Exercise: Implement Retention**

Create a retention policy that preserves recent daily and weekly full backups.

Ensure that deletion rules cannot remove required recovery dependencies.

**Exercise: Test Backup Integrity**

Verify checksums, inspect backup archives, and perform an isolated restoration.

**Exercise: Measure Backup Performance**

Record backup duration, resulting file size, CPU usage, and restore duration.

Use the measurements to evaluate storage and recovery requirements.

# 🗁 Knowledge Check

1. What is a full database backup?
2. What is the difference between a full logical backup and a full physical backup?
3. Why is a full backup generally simpler to restore than an incremental backup chain?
4. Does a full backup always contain global database objects?
5. Which PostgreSQL tool creates a logical backup of one database?
6. Which PostgreSQL tool creates a physical base backup?
7. What is the difference between `pg_dump` and `pg_dumpall`?
8. Why is `--single-transaction` useful with MySQL InnoDB tables?
9. What is the purpose of MongoDB `mongodump`?
10. What does Redis `BGSAVE` create?
11. How can compression affect backup performance?
12. Why should backup filenames include timestamps?
13. What is the purpose of `pg_restore --list`?
14. Why is a checksum insufficient to prove database recoverability?
15. Why should a full backup be tested through an actual restoration?

# 🗁 Key Takeaways

* A full backup copies all information within a defined backup scope.
* Full backups provide a straightforward restoration starting point.
* Logical backups export database objects and data.
* Physical backups preserve database storage files through supported backup mechanisms.
* PostgreSQL provides `pg_dump`, `pg_dumpall`, and `pg_basebackup`.
* MySQL provides `mysqldump` for logical database backups.
* MongoDB provides `mongodump` for logical exports.
* Redis provides RDB snapshots through `BGSAVE`.
* Compression reduces storage requirements but consumes processing resources.
* Backup automation should include monitoring, verification, and secure storage.
* A full backup does not automatically replace transaction-log archiving.
* Successful restoration testing is the strongest practical evidence that a backup can be used.

# 🗁 Further Reading

* [PostgreSQL Documentation — pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
* [PostgreSQL Documentation — pg_dumpall](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL Documentation — pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
* [MySQL Documentation — mysqldump](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html)
* [MongoDB Documentation — mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
* [MongoDB Documentation — mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/)

* [Redis Documentation — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)# 🗁 Full Database Backup

A full database backup creates a complete copy of the selected database or backup scope at a particular point in time.

It is one of the fundamental backup methods used to protect database systems against accidental data loss, hardware failures, software problems, and infrastructure disasters.

Unlike incremental and differential backups, a full backup does not depend on an earlier backup to represent the selected backup scope.

However, some database recovery workflows still require additional transaction logs or other recovery information to provide crash consistency or point-in-time recovery.

Full backups are commonly used as the foundation of database backup strategies because they provide a clear starting point for restoration.

# 🗁 What Is a Full Backup?

A full backup copies all data and required database objects within the selected backup scope.

Depending on the database engine and backup method, this may include:

* Tables and records.
* Schemas.
* Indexes.
* Constraints.
* Views.
* Functions and procedures.
* Triggers.
* Database metadata.
* Required physical storage files.
* Global objects when included by the selected tool.

Example:

```text
Production Database
        |
        v
   Full Backup
        |
        v
+----------------------+
| Database Objects     |
| Tables and Records   |
| Indexes              |
| Constraints          |
| Metadata             |
+----------------------+
        |
        v
   Backup Storage
```

A full backup provides a complete backup set for its defined scope.

It does not necessarily include every resource required to rebuild an entire application environment. Database roles, external files, configuration, encryption keys, and other dependencies may need separate protection.

# 🗁 Characteristics of Full Backups

Full backups have several important characteristics.

**Complete Backup Scope**

All selected data and objects are copied into the backup.

**Independent Restoration**

A full backup generally does not require earlier full or incremental backup files to restore its selected scope.

**Simple Recovery Chain**

Restoration is usually easier to understand because it starts with one complete backup set.

**Higher Storage Requirements**

Repeatedly copying all data can consume significant storage.

**Longer Backup Duration**

Large databases may require substantial time and resources to back up.

**Recovery Flexibility**

A full backup can serve as the starting point for more advanced recovery workflows when combined with transaction logs.

# 🗁 Full Backup Architecture

A typical full backup architecture contains a production database, a backup process, and separate storage.

```text
+----------------------+
| Production Database  |
+----------------------+
           |
           v
+----------------------+
| Backup Tool          |
+----------------------+
           |
           v
+----------------------+
| Backup File          |
+----------------------+
           |
           v
+----------------------+
| Local Backup Storage |
+----------------------+
           |
           v
+----------------------+
| Remote Backup Storage|
+----------------------+
```

A production backup system should protect the backup independently of the database server.

For important systems, maintain an additional immutable or offline copy.

# 🗁 Logical Full Backup

A logical full backup exports the logical contents of a database.

It commonly contains SQL statements or a database-specific logical dump representation.

Examples:

* PostgreSQL `pg_dump`.
* MySQL `mysqldump`.
* MongoDB `mongodump`.

Logical backups are useful for:

* Database migration.
* Database cloning.
* Selective object restoration.
* Cross-environment data transfer.
* Development and testing environments.

A logical backup does not necessarily include every instance-level configuration or global object.

Its scope depends on the selected tool and options.

# 🗁 PostgreSQL Full Logical Backup

PostgreSQL provides `pg_dump` for backing up an individual database.

Example database:

```sql
CREATE DATABASE company_db;
```

Create a full logical backup in custom format:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F c \
  -f company_db_full.dump
```

Explanation:

| Option | Description |
| --- | --- |
| `-U postgres` | Database user |
| `-d company_db` | Database name |
| `-F c` | Custom archive format |
| `-f` | Output file |

The custom format supports selective restoration and parallel restoration through `pg_restore`.

For a plain SQL backup:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F p \
  -f company_db_full.sql
```

Plain SQL backups can be restored using `psql`.

# 🗁 PostgreSQL Cluster-Wide Logical Backup

`pg_dump` backs up one database.

To export all databases and global objects in a PostgreSQL cluster, use `pg_dumpall`.

Example:

```bash
pg_dumpall \
  -U postgres \
  > postgres_cluster_backup.sql
```

This produces a SQL script containing database definitions, database contents, and global objects such as roles and tablespaces.

Global objects matter because database restoration may depend on roles and ownership information.

A cluster-wide logical dump is not the same as a physical backup of the PostgreSQL cluster.

# 🗁 PostgreSQL Full Physical Backup

A physical backup copies the database cluster's physical storage files using a PostgreSQL-supported backup mechanism.

PostgreSQL provides `pg_basebackup`.

Example:

```bash
pg_basebackup \
  -U replication_user \
  -D /backups/postgres/full \
  -Fp \
  -Xs \
  -P
```

Explanation:

| Option | Description |
| --- | --- |
| `-U` | Database connection user |
| `-D` | Destination directory |
| `-Fp` | Plain directory output format |
| `-Xs` | Include required WAL using the streaming method |
| `-P` | Display progress |

The backup user must have the required replication privileges and the server must be configured appropriately.

A physical backup is useful for rebuilding a compatible PostgreSQL cluster.

For point-in-time recovery, a suitable base backup must be combined with the required WAL files and recovery configuration.

**Important:** `pg_basebackup` is not a replacement for preserving PostgreSQL configuration, tablespace-related dependencies, backup metadata, and the WAL archive required by the recovery design.

# 🗁 MySQL Full Logical Backup

MySQL provides `mysqldump` for logical backups.

Example:

```bash
mysqldump \
  -u root \
  -p \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  company_db \
  > company_db_full.sql
```

Explanation:

| Option | Description |
| --- | --- |
| `-u root` | Database user |
| `-p` | Prompt for password |
| `--single-transaction` | Use a consistent transaction snapshot where supported |
| `--routines` | Include stored procedures and functions |
| `--triggers` | Include triggers |
| `--events` | Include scheduled events |
| `company_db` | Database to export |

For InnoDB tables, `--single-transaction` can create a consistent logical backup without locking all tables for the entire dump.

It does not guarantee the same consistency for nontransactional storage engines.

Concurrent schema changes can also affect backup reliability.

# 🗁 MongoDB Full Logical Backup

MongoDB provides `mongodump` for exporting database contents into BSON files and metadata.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=company_db \
  --out=/backups/mongodb/full/
```

This creates a logical backup of the selected database.

For a deployment with ongoing writes, consider consistency requirements carefully.

For replica sets, `mongodump --oplog` can be used to capture oplog information for a consistent dump across supported conditions. Its use has deployment and command restrictions.

For sharded clusters, use a backup procedure designed for coordinated cluster consistency rather than assuming that independent dumps of individual shards represent one consistent cluster-wide point in time.

# 🗁 Redis Full Backup

Redis provides RDB snapshots for creating point-in-time copies of its dataset.

A manual snapshot can be requested with:

```bash
redis-cli BGSAVE
```

Redis creates the RDB snapshot in the configured persistence location.

Inspect persistence information:

```bash
redis-cli INFO persistence
```

Important fields include:

* `rdb_last_save_time`
* `rdb_last_bgsave_status`
* `rdb_last_bgsave_time_sec`
* `rdb_changes_since_last_save`

A successful `BGSAVE` creates a snapshot, but a backup strategy must also copy the resulting file to independent storage.

If Redis uses AOF persistence, the backup procedure must account for its active persistence files and manifest.

# 🗁 Online Full Backup vs Offline Full Backup

A full backup can be created while the database is running or after it has been stopped, depending on the database engine and backup method.

| Feature | Online full backup | Offline full backup |
| --- | --- | --- |
| Database availability | Remains available | Database is stopped |
| Application interruption | Usually minimal | Required during backup |
| Consistency mechanism | Database-supported snapshot or backup process | Clean shutdown and complete file capture |
| Operational complexity | Can be higher | Often simpler |
| Production suitability | Common | Depends on downtime requirements |

Online backups are generally preferable for production systems that cannot tolerate significant downtime.

Offline backups can be useful for small databases, controlled maintenance windows, or specific infrastructure workflows.

Never assume that copying active database files without a supported backup procedure creates a valid full backup.

# 🗁 Backup Compression

Full backups can consume significant storage.

Compression reduces backup size and may reduce network transfer requirements.

PostgreSQL custom-format dumps support compression.

Example:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F c \
  -Z 6 \
  -f company_db_full.dump
```

The compression level trades CPU usage against backup size and processing time.

Other database tools provide their own compression options.

Compression should be measured rather than selected blindly.

Consider:

* CPU availability.
* Database workload.
* Backup duration.
* Network bandwidth.
* Storage cost.
* Restore performance.

# 🗁 Backup Naming Conventions

Consistent naming conventions make backup management easier.

Example:

```text
database-name_backup-type_timestamp.extension
```

Example backup filenames:

```text
company_db_full_20261127.dump
company_db_full_20261127.sql
postgres_cluster_full_20261127.sql
mongodb_full_20261127/
redis_full_20261127.rdb
```

A good naming convention should communicate:

* Database or cluster name.
* Backup type.
* Creation timestamp.
* Backup format.
* Environment where appropriate.

Use timestamps that include a consistent time-zone convention, preferably UTC for centralized backup systems.

Avoid including passwords, secrets, or sensitive information in filenames.

# 🗁 Full Backup Scheduling

Full backups should be scheduled according to database size, change frequency, recovery objectives, and storage capacity.

Example schedule:

| Backup | Schedule | Retention |
| --- | --- | --- |
| Full backup | Weekly | 4 weeks |
| Monthly full backup | Monthly | 12 months |
| Restore test | Monthly | Test records retained |
| Integrity verification | After each backup | According to audit policy |

A full backup can also serve as the baseline for incremental or differential backups.

The schedule must account for backup duration and avoid resource-intensive jobs overlapping with critical application workloads.

# 🗁 Full Backup Storage Management

A backup storage plan should consider both capacity and recovery performance.

Example:

```text
/backups/
    postgresql/
        full/
            company_db_20261120.dump
            company_db_20261127.dump

    mysql/
        full/
            company_db_20261127.sql

    mongodb/
        full/
            20261127/

    redis/
        full/
            dump_20261127.rdb
```

This is an illustrative directory structure.

Production backup storage should also provide:

* Restricted permissions.
* Encryption.
* Separate storage infrastructure.
* Remote or off-site copies.
* Retention automation.
* Monitoring.
* Integrity verification.

Do not assume that a directory structure alone provides backup security or resilience.

# 🗁 Automating PostgreSQL Full Backups

A simple Bash script can automate PostgreSQL logical full backups.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/backups/postgresql/full"
DATABASE="company_db"
TIMESTAMP="$(date -u +%Y%m%d_%H%M%S)"
BACKUP_FILE="${BACKUP_DIR}/${DATABASE}_${TIMESTAMP}.dump"

mkdir -p "$BACKUP_DIR"

echo "Starting backup: $DATABASE"

pg_dump \
    -U backup_user \
    -d "$DATABASE" \
    -F c \
    -f "$BACKUP_FILE"

if [[ ! -s "$BACKUP_FILE" ]]; then
    echo "Backup file is missing or empty" >&2
    exit 1
fi

sha256sum "$BACKUP_FILE" \
    > "${BACKUP_FILE}.sha256"

echo "Backup completed: $BACKUP_FILE"
```

The script:

* Creates a timestamped backup filename.
* Creates the backup directory.
* Executes `pg_dump`.
* Checks that the resulting file is nonempty.
* Generates a checksum file.
* Reports completion.

For production use, add:

* Secure credential management.
* Restricted file permissions.
* Remote storage transfer.
* Retention policies.
* Centralized logging.
* Failure alerts.
* Restore verification.

# 🗁 Scheduling with Cron

Linux cron can execute backup scripts automatically.

Edit the current user's crontab:

```bash
crontab -e
```

Example:

```cron
0 1 * * 0 /usr/local/bin/backup-postgresql.sh
```

This schedules the backup every Sunday at 01:00 according to the cron environment's local time.

Redirect output to a log file if the script does not already use centralized logging:

```cron
0 1 * * 0 /usr/local/bin/backup-postgresql.sh >> /var/log/postgresql-backup.log 2>&1
```

Ensure that the cron environment has access to the required database credentials, commands, directories, and permissions.

For more complex environments, dedicated job schedulers or backup orchestration systems may be more appropriate.

# 🗁 Restoring a Full PostgreSQL Logical Backup

A PostgreSQL custom-format backup can be restored with `pg_restore`.

Create a target database:

```bash
createdb -U postgres company_restore
```

Restore the backup:

```bash
pg_restore \
  -U postgres \
  -d company_restore \
  company_db_full.dump
```

For a plain SQL dump, use `psql`:

```bash
psql \
  -U postgres \
  -d company_restore \
  -f company_db_full.sql
```

A custom-format dump also supports selective restoration and options such as parallel jobs.

For example:

```bash
pg_restore \
  -U postgres \
  -d company_restore \
  -j 4 \
  company_db_full.dump
```

Parallel restoration can improve performance, depending on the archive structure and available resources.

# 🗁 Restoring a MySQL Full Backup

A logical SQL backup can be restored with the MySQL client.

Create the target database:

```sql
CREATE DATABASE company_restore;
```

Restore the SQL file:

```bash
mysql \
  -u root \
  -p \
  company_restore \
  < company_db_full.sql
```

After restoration, validate tables, routines, triggers, events, permissions, and representative application queries.

# 🗁 Restoring a MongoDB Full Backup

A database backup created with `mongodump` can be restored with `mongorestore`.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --db=company_restore \
  /backups/mongodb/full/company_db/
```

The restore target should be selected carefully to avoid overwriting production data unintentionally.

Options such as `--drop` can remove existing collections before restoration. Use them only when the consequences are understood.

# 🗁 Full Backup Verification

A backup should be verified before being considered operationally successful.

Useful checks include:

**File Validation**

```bash
ls -lh /backups/postgresql/full/
```

**Checksum Validation**

```bash
sha256sum -c company_db_20261127.dump.sha256
```

Use the actual checksum filename generated by the backup process.

**PostgreSQL Archive Inspection**

```bash
pg_restore --list company_db_full.dump
```

This inspects the archive's table of contents.

It does not prove that the complete database can be restored successfully.

**Restore Testing**

Restore the backup into an isolated environment.

**Data Validation**

Compare expected tables, row counts, constraints, and representative application queries.

A successful restoration test provides much stronger evidence of recoverability than checking file existence alone.

# 🗁 Full Backup Advantages

* Provides a complete copy of the selected backup scope.
* Simplifies restoration.
* Does not depend on earlier incremental backups for the same scope.
* Supports database migration and cloning.
* Provides a baseline for incremental and differential backup strategies.
* Can support point-in-time recovery when combined with required transaction logs.
* Makes backup validation and inventory management easier.

# 🗁 Full Backup Disadvantages

* Can require substantial storage capacity.
* May take a long time for large databases.
* Can increase CPU, disk I/O, and network usage.
* Repeatedly copies unchanged data.
* Large backups may take considerable time to transfer.
* A full backup alone may not meet strict RPO requirements.
* Backup and restoration performance must be planned carefully.

# 🗁 Common Full Backup Mistakes

**Backing Up Only the Main Database**

Required roles, permissions, tablespaces, configuration, and external dependencies may be omitted.

**Assuming Full Backup Means Entire Infrastructure**

A database backup does not automatically include application servers, external object storage, secrets, or deployment configuration.

**Ignoring Backup Consistency**

Copying active database files without a supported mechanism can produce an unusable backup.

**Not Protecting Backup Files**

Backups should not be readable or modifiable by unauthorized users.

**Ignoring Restore Duration**

A backup that takes too long to restore may violate the organization's RTO.

**Using Only One Backup Copy**

A single backup file on one storage device is a single point of failure.

**Never Testing Restoration**

Backup creation without restoration testing leaves recovery capability unverified.

# 🗁 Practical Exercises

**Exercise: Create a PostgreSQL Full Logical Backup**

Create a database containing multiple tables, indexes, constraints, and sample records.

Use `pg_dump` to generate a custom-format backup.

Inspect its contents using `pg_restore --list`.

**Exercise: Restore a PostgreSQL Backup**

Create a separate database and restore the custom-format backup.

Compare the restored schema and representative records with the original database.

**Exercise: Create a MySQL Full Backup**

Use `mysqldump` to export a database.

Include routines, triggers, and events where appropriate.

Restore the SQL file into another database.

**Exercise: Create a MongoDB Backup**

Use `mongodump` to export a sample database.

Restore it under a different database name.

Verify collections and document counts.

**Exercise: Automate Full Backups**

Create a Bash script that generates timestamped PostgreSQL backups and checksums.

Schedule it with cron.

**Exercise: Implement Retention**

Create a retention policy that preserves recent daily and weekly full backups.

Ensure that deletion rules cannot remove required recovery dependencies.

**Exercise: Test Backup Integrity**

Verify checksums, inspect backup archives, and perform an isolated restoration.

**Exercise: Measure Backup Performance**

Record backup duration, resulting file size, CPU usage, and restore duration.

Use the measurements to evaluate storage and recovery requirements.

# 🗁 Knowledge Check

1. What is a full database backup?
2. What is the difference between a full logical backup and a full physical backup?
3. Why is a full backup generally simpler to restore than an incremental backup chain?
4. Does a full backup always contain global database objects?
5. Which PostgreSQL tool creates a logical backup of one database?
6. Which PostgreSQL tool creates a physical base backup?
7. What is the difference between `pg_dump` and `pg_dumpall`?
8. Why is `--single-transaction` useful with MySQL InnoDB tables?
9. What is the purpose of MongoDB `mongodump`?
10. What does Redis `BGSAVE` create?
11. How can compression affect backup performance?
12. Why should backup filenames include timestamps?
13. What is the purpose of `pg_restore --list`?
14. Why is a checksum insufficient to prove database recoverability?
15. Why should a full backup be tested through an actual restoration?

# 🗁 Key Takeaways

* A full backup copies all information within a defined backup scope.
* Full backups provide a straightforward restoration starting point.
* Logical backups export database objects and data.
* Physical backups preserve database storage files through supported backup mechanisms.
* PostgreSQL provides `pg_dump`, `pg_dumpall`, and `pg_basebackup`.
* MySQL provides `mysqldump` for logical database backups.
* MongoDB provides `mongodump` for logical exports.
* Redis provides RDB snapshots through `BGSAVE`.
* Compression reduces storage requirements but consumes processing resources.
* Backup automation should include monitoring, verification, and secure storage.
* A full backup does not automatically replace transaction-log archiving.
* Successful restoration testing is the strongest practical evidence that a backup can be used.

# 🗁 Further Reading

* [PostgreSQL Documentation — pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
* [PostgreSQL Documentation — pg_dumpall](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL Documentation — pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
* [MySQL Documentation — mysqldump](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html)
* [MongoDB Documentation — mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
* [MongoDB Documentation — mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/)
* [Redis Documentation — Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
