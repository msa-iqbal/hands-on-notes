# Physical Database Backup

Physical backup is a database backup method that copies the underlying database storage files and related physical components required to reconstruct a database instance.

Unlike logical backup, which exports database objects and records, physical backup preserves database files in their storage representation.

Physical backups are especially useful for large production databases because they can support faster backup and restoration operations than exporting and recreating every database object individually.

Database administrators commonly use physical backups for disaster recovery, server migration, infrastructure replacement, and large-scale database restoration.

# 🗁 What Is Physical Backup?

A physical backup captures the physical files used by a database engine.

Depending on the database system, these may include:

* Database data files.
* Tablespace files.
* Transaction log files.
* Write-ahead log (WAL) files.
* Control and metadata files.
* Storage engine files.
* Other files required for recovery.

The exact files and backup procedures depend on the database engine.

For example:

* PostgreSQL physical backups copy the database cluster's physical storage and require appropriate WAL for recovery.
* MySQL physical backups may copy InnoDB data files and associated metadata using specialized backup utilities.
* MongoDB physical backups copy database storage files under consistency requirements.
* Redis persistence files such as RDB and AOF are not conventional database-engine physical backups, but they preserve serialized dataset state for recovery.

# 🗁 How Physical Backup Works

A physical backup captures database storage at the file level.

A simplified workflow:

```text
+------------------------+
| Running Database       |
+------------------------+
            |
            v
+------------------------+
| Physical Backup Tool   |
+------------------------+
            |
            v
+------------------------+
| Capture Storage Files  |
| Capture Required Logs  |
| Preserve Metadata     |
+------------------------+
            |
            v
+------------------------+
| Physical Backup Set    |
+------------------------+
            |
            v
+------------------------+
| Backup Storage         |
+------------------------+
```

A physical backup must represent a recoverable database state.

Copying files while the database is actively modifying them without a database-aware backup mechanism can produce an inconsistent or unusable backup.

Database engines therefore provide specialized backup procedures, filesystem snapshots, or backup utilities to coordinate physical backup operations.

# 🗁 Physical Backup vs Logical Backup

| Feature | Physical backup | Logical backup |
| --- | --- | --- |
| Backup method | Copies physical storage | Exports logical objects and data |
| Storage representation | Database files | SQL, BSON, or other logical formats |
| Restoration | Restores physical files | Recreates objects and loads data |
| Large database recovery | Often faster | Can be slower |
| Portability | More engine and version dependent | Often more portable |
| Selective restoration | Usually more difficult | Often easier |
| Configuration dependencies | May require matching storage configuration | Usually requires compatible database configuration |
| Typical use | Disaster recovery and infrastructure recovery | Migration and object-level recovery |

Neither method replaces the other.

A robust backup strategy may combine physical backups for full recovery with logical backups for selective restoration and migration.

# 🗁 Advantages of Physical Backup

**Fast Restoration**

Physical backups avoid recreating every table, index, and record through logical import operations.

**Large Database Support**

They are suitable for databases containing large amounts of data.

**Storage-Level Preservation**

They preserve the database's physical storage representation.

**Disaster Recovery**

Physical backups can be used to rebuild database environments after server or storage failures.

**Reduced Restoration Work**

The database engine can recover from a prepared physical backup using its normal recovery mechanisms and required logs.

# 🗁 Disadvantages of Physical Backup

* Physical backups are generally database-engine specific.
* Compatibility between database versions and storage formats matters.
* Selective object restoration is often more complicated.
* Backup procedures must preserve consistency.
* Required logs and metadata must be retained.
* Storage snapshots alone may not guarantee database consistency.
* Restoring to a different platform or architecture may require additional compatibility checks.

# 🗁 PostgreSQL Physical Backup

PostgreSQL stores database cluster files inside its data directory.

The data directory contains physical database storage, configuration-related files, transaction logs, and other cluster metadata.

Find the active data directory:

```sql
SHOW data_directory;
```

Typical Linux location:

```text
/var/lib/postgresql/18/main/
```

The exact path depends on the operating system, PostgreSQL version, and installation method.

A PostgreSQL physical backup must preserve a consistent copy of the cluster and provide the WAL required to make that copy recoverable.

# 🗁 PostgreSQL Base Backup

PostgreSQL provides `pg_basebackup` to create a physical backup of a running database cluster.

Example:

```bash
pg_basebackup \
  -h localhost \
  -p 5432 \
  -U replication_user \
  -D /backups/postgresql/base \
  -F plain \
  -X stream \
  -P
```

Explanation:

| Option | Description |
| --- | --- |
| `-h` | PostgreSQL server hostname |
| `-p` | Server port |
| `-U` | Database user |
| `-D` | Backup destination |
| `-F plain` | Write files in their normal directory layout |
| `-X stream` | Stream required WAL during the backup |
| `-P` | Display progress |

The backup user requires suitable replication privileges and the server must permit the required replication connection.

For example, a privileged administrator can create a dedicated backup role:

```sql
CREATE ROLE replication_user
WITH LOGIN REPLICATION PASSWORD 'replace_with_secure_secret';
```

Use secure credential management rather than embedding production passwords in scripts.

# 🗁 PostgreSQL Tar Format Backup

PostgreSQL supports tar-format physical backups.

Example:

```bash
pg_basebackup \
  -h localhost \
  -U replication_user \
  -D /backups/postgresql/base.tar \
  -F tar \
  -X stream \
  -P
```

Tar format packages the backup contents into archive files.

Depending on the cluster layout, multiple tablespaces may produce additional tar archives.

Plain format is useful when the destination should contain a normal PostgreSQL data directory.

Tar format can be useful for archiving and transferring backup files.

# 🗁 PostgreSQL WAL and Physical Backup

PostgreSQL uses Write-Ahead Logging (WAL) to record changes before corresponding data pages are written to their final storage locations.

WAL is essential for crash recovery and can also support point-in-time recovery.

A physical base backup and the WAL required to recover it must be treated as a coordinated backup set.

PostgreSQL provides several WAL handling options.

**Stream WAL During Backup**

```bash
pg_basebackup \
  -h localhost \
  -U replication_user \
  -D /backups/postgresql/base \
  -X stream \
  -P
```

`-X stream` streams WAL through a separate replication connection during the backup.

**Fetch WAL After Backup**

```bash
pg_basebackup \
  -h localhost \
  -U replication_user \
  -D /backups/postgresql/base \
  -X fetch \
  -P
```

`-X fetch` retrieves required WAL after the main backup transfer.

The required WAL must still be available when the fetch occurs.

For longer-term recovery and point-in-time recovery, configure WAL archiving and preserve archived WAL files beyond the backup operation.

# 🗁 PostgreSQL Backup Manifest

Modern PostgreSQL physical backups include a backup manifest that describes files contained in the backup and records checksum information where configured.

The manifest can be verified with:

```bash
pg_verifybackup /backups/postgresql/base
```

This checks the backup against its manifest and performs structural validation.

A successful verification does not replace an actual restoration test.

Keep the manifest with the backup files.

# 🗁 PostgreSQL Physical Backup Restoration

A physical backup is restored by placing its contents into a suitable PostgreSQL data directory and starting the database with the required recovery configuration.

A simplified restoration workflow:

```text
+--------------------------+
| Stop PostgreSQL          |
+--------------------------+
             |
             v
+--------------------------+
| Preserve Existing Files  |
+--------------------------+
             |
             v
+--------------------------+
| Restore Physical Backup  |
+--------------------------+
             |
             v
+--------------------------+
| Configure Recovery       |
+--------------------------+
             |
             v
+--------------------------+
| Start PostgreSQL         |
+--------------------------+
             |
             v
+--------------------------+
| Validate Database        |
+--------------------------+
```

Example preparation on a Linux system:

```bash
sudo systemctl stop postgresql
```

The destination data directory must be prepared according to the operating system's PostgreSQL service configuration.

After restoring files, verify ownership and permissions.

For example:

```bash
sudo chown -R postgres:postgres /var/lib/postgresql/18/main
```

The path is an example and must match the actual cluster configuration.

Start the database:

```bash
sudo systemctl start postgresql
```

The restored cluster may need WAL recovery before becoming available.

For a physical restore, do not simply overwrite an active PostgreSQL data directory.

Follow the correct procedure for the target cluster and PostgreSQL version.

# 🗁 PostgreSQL Physical Backup and Tablespaces

PostgreSQL supports tablespaces, which allow database objects to use storage locations outside the primary data directory.

A physical backup must account for all required tablespace data.

With `pg_basebackup`, tablespaces are handled as part of the backup process.

The `--tablespace-mapping` option can map tablespace paths to different destination locations.

Example:

```bash
pg_basebackup \
  -h localhost \
  -U replication_user \
  -D /backups/postgresql/base \
  -X stream \
  --tablespace-mapping=/data/pg_tablespace=/backup/pg_tablespace
```

The source and destination paths must match the actual tablespace configuration.

# 🗁 MySQL Physical Backup

MySQL physical backups preserve database storage files.

For InnoDB, important physical storage components can include:

* Tablespace data files.
* System tablespace files.
* Redo logs.
* Undo-related storage.
* Data dictionary metadata.
* Other files required by the specific MySQL configuration.

The exact backup requirements depend on the MySQL version and storage engine.

Copying only `.ibd` files is not a complete backup of an entire MySQL instance.

# 🗁 MySQL Enterprise Backup

MySQL Enterprise Backup is an official physical backup solution for supported MySQL environments.

It can perform full and incremental backups and supports recovery workflows for large databases.

A simplified example:

```bash
mysqlbackup \
  --user=backup_user \
  --password \
  --backup-dir=/backups/mysql/full \
  backup
```

The utility creates a physical backup according to its configured backup procedure.

The exact commands and options depend on the MySQL Enterprise Backup version.

# 🗁 Percona XtraBackup

Percona XtraBackup is a widely used open-source physical backup utility for supported MySQL and Percona Server environments.

It can create online physical backups without requiring a full database shutdown.

Example:

```bash
xtrabackup \
  --backup \
  --target-dir=/backups/mysql/full \
  --user=backup_user \
  --password='replace_with_secure_secret'
```

Before preparing a backup, the utility must reconcile copied data files with the transaction logs required to make the backup consistent.

Prepare the backup:

```bash
xtrabackup \
  --prepare \
  --target-dir=/backups/mysql/full
```

A prepared backup is ready for the applicable restoration procedure.

The exact compatibility and command options depend on the MySQL or Percona Server version.

Do not assume that a backup created by one utility version can be restored safely into every other server version.

# 🗁 MySQL Physical Backup Restoration

A typical physical restoration process includes:

* Stop the database server.
* Preserve or move the existing data directory.
* Restore the prepared physical backup.
* Apply correct file ownership and permissions.
* Verify configuration and storage paths.
* Start the database server.
* Validate databases and application connectivity.

Example commands:

```bash
sudo systemctl stop mysql
```

Restore the backup files using the supported backup utility and the appropriate data directory.

Then:

```bash
sudo chown -R mysql:mysql /var/lib/mysql

sudo systemctl start mysql
```

The example assumes a Linux installation with the default MySQL data directory.

Always use the restoration procedure documented for the specific backup tool and server version.

# 🗁 MongoDB Physical Backup

MongoDB stores database information in its configured storage directory.

The storage engine manages database files and internal metadata.

For WiredTiger deployments, physical backup involves copying the storage files in a manner that preserves consistency.

Simply copying a live database directory without coordinating with MongoDB can produce inconsistent files.

Possible approaches include:

* Filesystem snapshots with appropriate coordination.
* Storage-level snapshots.
* Database shutdown before copying files.
* Supported backup and snapshot procedures for the deployment architecture.

# 🗁 MongoDB Filesystem Snapshots

Filesystem snapshots can capture database storage at a particular point in time.

For production MongoDB deployments, snapshot procedures must account for storage-engine consistency and deployment topology.

A snapshot may require:

* Coordinating with MongoDB using supported locking or backup procedures.
* Ensuring all required database files are included.
* Capturing relevant storage volumes together.
* Coordinating snapshots across replica-set or sharded-cluster members where required.

A filesystem snapshot is not automatically a consistent MongoDB backup merely because it is created quickly.

Follow the documented backup procedure for the MongoDB version and deployment topology.

# 🗁 Physical Backup and Database Compatibility

Physical backups are generally less portable than logical backups.

Important compatibility factors include:

* Database engine.
* Database server version.
* Storage engine.
* Operating system.
* CPU architecture.
* Filesystem behavior.
* Tablespace configuration.
* Database configuration.
* Required transaction logs.

For example, copying PostgreSQL data files from one major version and starting them directly under another major version is not a supported substitute for a PostgreSQL major-version upgrade.

Use the appropriate upgrade or migration procedure.

# 🗁 Physical Backup Storage

Physical backups can be large because they contain database storage files.

Storage planning should consider:

* Current database size.
* Backup compression.
* Full and incremental backup frequency.
* WAL or transaction-log retention.
* Number of retained backup generations.
* Temporary space required during backup.
* Space required for restoration.
* Remote replication and archival storage.

A practical storage layout:

```text
/backups/
    postgresql/
        full/
            2026-11-25/
            2026-11-26/
        wal/
        manifests/
        checksums/

    mysql/
        full/
        incremental/

    mongodb/
        snapshots/
        metadata/
```

The directory structure should match the backup software and recovery workflow.

# 🗁 Physical Backup Security

Physical backup files contain database contents and internal storage metadata.

Apply security controls:

* Encrypt backup files at rest.
* Use encrypted network connections.
* Restrict backup storage permissions.
* Use dedicated backup service accounts.
* Protect encryption keys separately.
* Store copies in separate failure domains.
* Monitor backup access.
* Retain audit records.
* Test restoration access and credentials.

Avoid exposing database files through public web directories or unrestricted network shares.

# 🗁 Physical Backup Automation

A basic PostgreSQL physical backup script:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_ROOT="/backups/postgresql"
TIMESTAMP="$(date -u +%Y%m%d_%H%M%S)"
BACKUP_DIR="${BACKUP_ROOT}/${TIMESTAMP}"

mkdir -p "$BACKUP_DIR"

echo "Starting PostgreSQL physical backup"

pg_basebackup \
    -h localhost \
    -U replication_user \
    -D "$BACKUP_DIR" \
    -F plain \
    -X stream \
    -P

pg_verifybackup "$BACKUP_DIR"

echo "Generating backup checksum manifest"

find "$BACKUP_DIR" \
    -type f \
    -print0 \
    | sort -z \
    | xargs -0 sha256sum \
    > "${BACKUP_ROOT}/${TIMESTAMP}.sha256"

echo "Physical backup completed successfully"
```

This example assumes that the backup role, authentication, and PostgreSQL server configuration are already prepared.

A production script should also implement:

* Remote backup transfer.
* Retention management.
* Failure notifications.
* Backup duration monitoring.
* Storage capacity checks.
* Recovery testing.
* Secure credential management.

# 🗁 Common Physical Backup Mistakes

**Copying Active Database Files Directly**

Copying live database files without a supported consistency mechanism can create an unusable backup.

**Ignoring Transaction Logs**

A physical backup may require WAL or other transaction logs for recovery.

**Backing Up Only the Main Data Directory**

External tablespaces and additional storage locations may also be required.

**Ignoring Database Versions**

Physical storage formats can change between major database versions.

**Incorrect File Ownership**

Restored database files must have correct ownership and permissions.

**Assuming Snapshots Are Always Consistent**

Storage-level snapshots require appropriate database coordination.

**Not Testing Recovery**

A completed backup operation does not prove that the database can be restored successfully.

# 🗁 Practical Exercises

**Exercise: PostgreSQL Physical Backup**

Create a PostgreSQL physical backup using `pg_basebackup`.

Inspect the resulting data directory and backup manifest.

**Exercise: PostgreSQL Backup Verification**

Run `pg_verifybackup` against the backup.

Record the result and investigate any reported errors.

**Exercise: PostgreSQL Physical Restoration**

Restore the backup into an isolated PostgreSQL environment.

Start the cluster and verify that the expected databases and tables are available.

**Exercise: PostgreSQL Tablespace Backup**

Create a tablespace and database objects that use it.

Create a physical backup and verify that the tablespace data is included.

**Exercise: MySQL Physical Backup**

Use a supported physical backup utility to back up a test MySQL instance.

Prepare and restore the backup into an isolated environment.

**Exercise: MongoDB Storage Snapshot**

Create a test MongoDB deployment.

Follow the supported snapshot procedure for its storage engine and verify the restored deployment.

**Exercise: Backup Automation**

Automate physical backups and store them in a separate backup location.

Implement checksum generation and failure notifications.

**Exercise: Recovery Timing**

Measure the time required to restore a physical backup.

Record the restoration duration and compare it with a logical restoration of the same test database.

# 🗁 Knowledge Check

1. What is a physical database backup?
2. How does physical backup differ from logical backup?
3. Why must physical backup files be consistent?
4. What is the purpose of PostgreSQL `pg_basebackup`?
5. What does the `-X stream` option do?
6. Why is WAL important for PostgreSQL physical recovery?
7. What does `pg_verifybackup` check?
8. Why must PostgreSQL tablespaces be included in a physical backup?
9. What is the role of MySQL physical backup utilities?
10. Why is copying live MySQL data files manually risky?
11. What is the purpose of the `--prepare` operation in XtraBackup?
12. Why must MongoDB storage snapshots follow consistency procedures?
13. Why are physical backups generally less portable than logical backups?
14. What compatibility factors affect physical restoration?
15. Why must physical backups be tested through actual restoration?

# 🗁 Key Takeaways

* Physical backup copies the database's underlying storage files.
* It is commonly used for large databases and disaster recovery.
* Physical backups generally restore faster than logical backups for large datasets.
* Database-aware backup procedures are required to preserve consistency.
* PostgreSQL uses `pg_basebackup` for physical cluster backups.
* PostgreSQL WAL is essential for crash recovery and point-in-time recovery workflows.
* MySQL supports physical backup utilities such as MySQL Enterprise Backup and Percona XtraBackup.
* MongoDB physical backup requires storage-engine and deployment-aware consistency procedures.
* Physical backups are generally tied to compatible database versions and storage configurations.
* Backup files, transaction logs, tablespaces, and metadata must be preserved as required.
* Restoration testing is essential for verifying recoverability.

# 🗁 Further Reading

* [PostgreSQL Documentation — pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL Documentation — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [PostgreSQL Documentation — pg_verifybackup](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
* [MySQL Documentation — MySQL Enterprise Backup](https://dev.mysql.com/doc/mysql-enterprise-backup/8.4/en/)
* [Percona XtraBackup Documentation](https://docs.percona.com/percona-xtrabackup/)
* [MongoDB Documentation — Backup and Restore](https://www.mongodb.com/docs/manual/core/backups/)
* [MongoDB Documentation — Filesystem Snapshots](https://www.mongodb.com/docs/manual/tutorial/backup-with-filesystem-snapshots/)
