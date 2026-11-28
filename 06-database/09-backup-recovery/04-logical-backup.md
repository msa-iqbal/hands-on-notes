# Logical Database Backup

Logical backup is a database backup method that exports database objects and their data into a logical representation rather than copying the underlying database storage files.

The exported representation may contain SQL statements, structured records, BSON documents, or a database-specific archive format.

Logical backups are widely used for database migration, selective restoration, development environments, database cloning, and long-term data exports.

Unlike physical backups, logical backups focus on the meaning and structure of database information rather than its physical storage layout.

Understanding logical backup is important for database administrators and software engineers who need flexible ways to export, transfer, and restore database information.

# 🗁 What Is Logical Backup?

A logical backup exports database information using the database's logical objects.

Depending on the database engine and backup utility, it may include:

* Database schemas.
* Tables and records.
* Index definitions.
* Primary and foreign keys.
* Unique constraints.
* Check constraints.
* Views and materialized views.
* Functions and procedures.
* Triggers.
* Sequences.
* Database-specific metadata.

For example, a PostgreSQL logical backup may contain SQL statements that recreate tables and insert their data.

A MongoDB logical backup may contain BSON documents and collection metadata.

A logical backup does not necessarily contain database server configuration, global users, external files, or every instance-level object.

# 🗁 How Logical Backup Works

A logical backup tool connects to a running database and exports the selected database objects and data.

Typical workflow:

```text
+----------------------+
| Running Database     |
+----------------------+
           |
           v
+----------------------+
| Logical Backup Tool  |
+----------------------+
           |
           v
+----------------------+
| Export Schema        |
| Export Data          |
| Export Metadata      |
+----------------------+
           |
           v
+----------------------+
| Logical Backup File  |
+----------------------+
           |
           v
+----------------------+
| Backup Storage       |
+----------------------+
```

The exact process depends on the database engine.

Many logical backup tools use consistent database snapshots so that the exported data represents a coherent database state while normal application operations continue.

# 🗁 Logical Backup Formats

Logical backups can use several output formats.

**Plain SQL**

Contains SQL commands that recreate database objects and data.

Example:

```sql
CREATE TABLE users (
    user_id BIGINT PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

INSERT INTO users (user_id, username)
VALUES
    (1, 'alice'),
    (2, 'bob');
```

**Custom Archive**

A database-specific archive format that may support compression, selective restoration, and parallel restoration.

**Directory Format**

Stores backup contents across multiple files, which can support parallel backup and restoration.

**BSON Format**

MongoDB uses BSON files for logical database exports.

**JSON Format**

Structured JSON exports can be useful for data interchange, although they may not preserve every database-specific feature or type without additional metadata.

# 🗁 Logical Backup vs Physical Backup

| Feature | Logical backup | Physical backup |
| --- | --- | --- |
| Backup representation | Database objects and records | Physical storage files |
| Database portability | Often more portable | Usually engine and version dependent |
| Selective restoration | Often supported | More limited |
| Backup creation | May be slower for large databases | Often efficient for large databases |
| Restoration | Recreates logical objects and data | Restores physical database files |
| Migration | Useful for migrations | Useful for compatible infrastructure recovery |
| Storage format | SQL, BSON, archive, structured data | Data files, logs, storage metadata |

Logical and physical backups solve different operational problems.

A production database environment may require both.

# 🗁 Advantages of Logical Backup

**Portability**

Logical backups are often easier to move between compatible database environments.

**Selective Restoration**

Administrators can restore selected tables, schemas, or database objects when the backup format supports it.

**Database Migration**

Logical exports are useful when moving data between database servers or environments.

**Readable Formats**

Plain SQL exports can be inspected and reviewed.

**Development and Testing**

A logical backup can provide a copy of production data for testing, subject to appropriate data-protection controls.

**Object-Level Recovery**

Logical backups are useful when only selected database objects need to be restored.

# 🗁 Disadvantages of Logical Backup

* Large databases may take considerable time to export.
* Restoration can be slower than physical recovery.
* Logical exports may consume substantial CPU and I/O.
* Database-specific features may not transfer perfectly.
* Some global database objects require separate backup procedures.
* Export and restore compatibility depends on database versions and tools.
* Large SQL files can be difficult to manage manually.

# 🗁 PostgreSQL Logical Backup with pg_dump

PostgreSQL provides `pg_dump` to create a logical backup of one database.

Example database:

```sql
CREATE DATABASE company_db;
```

Create a plain SQL backup:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F p \
  -f company_db.sql
```

Explanation:

| Option | Description |
| --- | --- |
| `-U postgres` | Database user |
| `-d company_db` | Database name |
| `-F p` | Plain SQL output format |
| `-f` | Output filename |

The resulting file contains SQL commands that can recreate the selected database objects and data.

Inspect the backup:

```bash
less company_db.sql
```

A plain SQL backup is useful when administrators need a readable and editable export.

# 🗁 PostgreSQL Custom Format Backup

PostgreSQL supports a custom archive format.

Example:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F c \
  -f company_db.dump
```

The custom format provides several advantages:

* Built-in compression support.
* Selective restoration.
* Parallel restoration.
* Archive inspection.
* Flexible object-level recovery.

Inspect the archive:

```bash
pg_restore --list company_db.dump
```

Restore it:

```bash
createdb -U postgres company_restore

pg_restore \
  -U postgres \
  -d company_restore \
  company_db.dump
```

For a large database, parallel restoration may improve performance:

```bash
pg_restore \
  -U postgres \
  -d company_restore \
  -j 4 \
  company_db.dump
```

The number of jobs should be selected according to available CPU, memory, storage performance, and database constraints.

# 🗁 PostgreSQL Schema-Only Backup

Sometimes the database structure is needed without its records.

Use `--schema-only`:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  --schema-only \
  -f company_schema.sql
```

This exports schema definitions rather than table data.

Common use cases:

* Database architecture documentation.
* Schema migration planning.
* Development environment preparation.
* Structure comparison.
* Recreating an empty database environment.

# 🗁 PostgreSQL Data-Only Backup

A data-only backup exports records without the schema definitions.

Example:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  --data-only \
  -f company_data.sql
```

This is useful when the target database already has a compatible schema.

The target schema must be prepared correctly before restoration.

Data-only restoration can fail when required tables, sequences, constraints, or other dependencies are missing.

# 🗁 PostgreSQL Selective Backup

PostgreSQL supports selecting particular schemas and tables.

**Backup a Specific Schema**

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -n public \
  -F c \
  -f public_schema.dump
```

**Backup a Specific Table**

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -t public.users \
  -F c \
  -f users_table.dump
```

**Backup Multiple Tables**

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -t public.users \
  -t public.orders \
  -F c \
  -f selected_tables.dump
```

Selective backups are useful for object-level recovery and data migration.

However, selecting individual objects can omit dependencies such as referenced tables, required types, functions, or related objects.

Always verify that the selected backup scope is sufficient for restoration.

# 🗁 PostgreSQL Global Objects

`pg_dump` backs up one database.

It does not export cluster-wide roles and tablespaces.

PostgreSQL provides `pg_dumpall` for cluster-wide logical exports.

Example:

```bash
pg_dumpall \
  -U postgres \
  --globals-only \
  > postgres_globals.sql
```

The `--globals-only` option exports global objects such as roles and tablespaces.

To export all databases and global objects:

```bash
pg_dumpall \
  -U postgres \
  > postgres_cluster.sql
```

Global objects matter when restoring database ownership and permissions.

For more controlled environments, administrators may export global objects separately and restore them before individual databases.

# 🗁 PostgreSQL Backup Consistency

PostgreSQL `pg_dump` creates a consistent logical backup using a transaction snapshot.

This allows the backup operation to observe a coherent database state while other sessions continue working.

The default behavior uses transaction snapshot consistency.

For parallel dumps, `pg_dump` uses synchronized snapshots where supported by the server.

Example:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -j 4 \
  -F d \
  -f company_backup
```

The directory format is required for parallel dumping.

Concurrent database operations can continue during the backup, but long-running logical backups may retain old row versions and contribute to table bloat if they remain active for extended periods.

Avoid incompatible schema changes during backup operations.

# 🗁 MySQL Logical Backup with mysqldump

MySQL provides `mysqldump` for logical exports.

Example:

```bash
mysqldump \
  -u root \
  -p \
  company_db \
  > company_db.sql
```

For transactional InnoDB tables, a consistent snapshot can be requested:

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

Important options:

| Option | Description |
| --- | --- |
| `--single-transaction` | Uses a consistent transaction snapshot where supported |
| `--routines` | Includes stored procedures and functions |
| `--triggers` | Includes triggers |
| `--events` | Includes scheduled events |
| `--databases` | Exports database creation statements along with selected databases |

For example:

```bash
mysqldump \
  -u root \
  -p \
  --databases company_db reporting_db \
  > multiple_databases.sql
```

`--single-transaction` is particularly useful for InnoDB tables.

It does not guarantee consistent results for nontransactional tables, and concurrent DDL operations can interfere with the backup.

# 🗁 MySQL Schema-Only Backup

Export the database structure without table records:

```bash
mysqldump \
  -u root \
  -p \
  --no-data \
  company_db \
  > company_schema.sql
```

This can be useful for:

* Schema documentation.
* Migration planning.
* Creating development databases.
* Comparing database structures.

# 🗁 MySQL Data-Only Backup

Export data without table creation statements:

```bash
mysqldump \
  -u root \
  -p \
  --no-create-info \
  company_db \
  > company_data.sql
```

The destination database must already contain compatible tables and required structures.

# 🗁 MongoDB Logical Backup with mongodump

MongoDB provides `mongodump` for creating logical backups.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=company_db \
  --out=/backups/mongodb/
```

The backup contains BSON files and metadata for the selected database.

For example:

```text
/backups/mongodb/
    company_db/
        users.bson
        users.metadata.json
        orders.bson
        orders.metadata.json
```

MongoDB logical backups are useful for:

* Database migration.
* Collection restoration.
* Database cloning.
* Development environments.
* Archiving database contents.

# 🗁 MongoDB Collection-Level Backup

A specific collection can be exported:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=company_db \
  --collection=users \
  --out=/backups/mongodb/
```

This creates a backup of the selected collection.

Restore it using:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --db=company_restore \
  --collection=users \
  /backups/mongodb/company_db/users.bson
```

Collection-level restoration is useful when recovering selected collections without replacing an entire database.

# 🗁 MongoDB JSON Export

MongoDB also provides `mongoexport` for exporting collection data into JSON or CSV.

Example:

```bash
mongoexport \
  --uri="mongodb://localhost:27017" \
  --db=company_db \
  --collection=users \
  --out=users.json
```

This is a data-export utility rather than a complete database backup solution.

JSON or CSV exports do not preserve every MongoDB-specific database feature and metadata.

Use `mongodump` when a logical database backup with BSON and metadata is required.

# 🗁 Redis Logical Data Export

Redis has a different data model and persistence architecture from relational databases.

Its RDB persistence format stores a serialized representation of the dataset.

Redis also supports commands that export individual key values in serialized form.

For example:

```bash
redis-cli --raw DUMP user:1001 > user_1001.dump
```

The `DUMP` command serializes a key's value, including its Redis data type.

A corresponding `RESTORE` operation can reconstruct the key:

```bash
redis-cli -x RESTORE user:1001 0 < user_1001.dump
```

The expiration argument `0` means the restored key has no expiration.

This approach exports individual keys, not a complete Redis deployment.

For full Redis persistence and recovery, use the RDB and AOF mechanisms covered in the Redis persistence documentation.

# 🗁 Restoring Logical Backups

Logical restoration recreates database objects and loads their exported data.

The restoration tool depends on the backup format.

| Database | Backup format | Restore tool |
| --- | --- | --- |
| PostgreSQL | Plain SQL | `psql` |
| PostgreSQL | Custom archive | `pg_restore` |
| MySQL | SQL dump | `mysql` |
| MongoDB | BSON dump | `mongorestore` |
| MongoDB | JSON export | `mongoimport` |

Examples:

**PostgreSQL**

```bash
psql \
  -U postgres \
  -d company_restore \
  -f company_db.sql
```

**MySQL**

```bash
mysql \
  -u root \
  -p \
  company_restore \
  < company_db.sql
```

**MongoDB**

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --db=company_restore \
  /backups/mongodb/company_db/
```

Restoration should be tested in an isolated environment before using a backup for production recovery.

# 🗁 Backup Compression

Logical backups can be large, especially when databases contain substantial amounts of text or structured records.

Compression reduces storage and transfer requirements.

PostgreSQL custom format supports built-in compression:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  -F c \
  -Z 6 \
  -f company_db.dump
```

Plain SQL output can also be compressed using tools such as gzip:

```bash
pg_dump \
  -U postgres \
  -d company_db \
  | gzip > company_db.sql.gz
```

Restore the compressed SQL file:

```bash
gzip -dc company_db.sql.gz \
  | psql -U postgres -d company_restore
```

Compression consumes CPU resources.

Choose settings based on backup duration, storage capacity, network bandwidth, and restoration requirements.

# 🗁 Logical Backup Automation

A Bash script can automate PostgreSQL logical backups.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/backups/postgresql/logical"
DATABASE="company_db"
TIMESTAMP="$(date -u +%Y%m%d_%H%M%S)"

BACKUP_FILE="${BACKUP_DIR}/${DATABASE}_${TIMESTAMP}.dump"

mkdir -p "$BACKUP_DIR"

echo "Starting logical backup: $DATABASE"

pg_dump \
    -U backup_user \
    -d "$DATABASE" \
    -F c \
    -f "$BACKUP_FILE"

if [[ ! -s "$BACKUP_FILE" ]]; then
    echo "Backup file is missing or empty" >&2
    exit 1
fi

pg_restore --list "$BACKUP_FILE" > /dev/null

sha256sum "$BACKUP_FILE" \
    > "${BACKUP_FILE}.sha256"

echo "Logical backup completed successfully"
```

The script:

* Creates a timestamped backup.
* Exports a PostgreSQL database.
* Checks that the output file exists and is nonempty.
* Inspects the archive structure.
* Generates a checksum.

A production implementation should additionally include remote storage, access controls, retention, monitoring, alerts, and restoration tests.

# 🗁 Logical Backup Security

Logical backups often contain the same sensitive information as the original database.

Important security controls include:

* Encrypt backup files.
* Use secure transfer protocols.
* Restrict filesystem permissions.
* Protect database credentials.
* Avoid storing passwords in shell scripts.
* Use dedicated backup database accounts.
* Apply retention and deletion policies.
* Maintain audit logs.
* Mask or anonymize sensitive data before using backups in development environments.

Example file permission:

```bash
chmod 600 company_db.dump
```

This restricts file access to its owner on typical Unix-like systems.

# 🗁 Common Logical Backup Mistakes

**Backing Up Only Tables**

Important objects such as routines, triggers, views, and sequences may be omitted depending on the tool and options.

**Ignoring Global Objects**

PostgreSQL roles and tablespaces are not included in an ordinary single-database `pg_dump`.

**Assuming Logical Backup Includes Configuration**

Database server configuration and external application resources generally require separate protection.

**Using Inconsistent Backup Methods**

Exporting nontransactional data or changing schemas during a backup can affect consistency.

**Ignoring Object Dependencies**

Restoring individual tables may fail if required schemas, types, functions, or referenced objects are missing.

**Using JSON Export as a Complete MongoDB Backup**

`mongoexport` does not preserve all database metadata and BSON-specific behavior.

**Not Testing Restoration**

A successful export does not guarantee that the target database can be restored correctly.

# 🗁 Practical Exercises

**Exercise: PostgreSQL Plain SQL Backup**

Create a PostgreSQL database with several tables, indexes, constraints, and sample records.

Export it using `pg_dump` in plain SQL format.

Inspect the generated SQL file.

**Exercise: PostgreSQL Custom Archive**

Create a custom-format backup.

Inspect it using `pg_restore --list`.

Restore it into a separate database.

**Exercise: Schema-Only Backup**

Export only the schema of a PostgreSQL database.

Create a new database and restore the schema.

**Exercise: Data-Only Backup**

Export only the data and restore it into a database with an existing compatible schema.

**Exercise: MySQL Logical Backup**

Use `mysqldump` to export a database containing InnoDB tables, routines, triggers, and events.

Restore it into another database.

**Exercise: MongoDB Collection Backup**

Use `mongodump` to export one collection.

Restore it into a separate database.

**Exercise: MongoDB JSON Export**

Use `mongoexport` to export a collection into JSON.

Import the file using `mongoimport` and compare the resulting documents.

**Exercise: Backup Automation**

Write a script that creates timestamped logical backups, checks their integrity, and stores them remotely.

**Exercise: Selective Restoration**

Restore a single table or collection from a larger backup without replacing the entire target database.

# 🗁 Knowledge Check

1. What is a logical database backup?
2. How does logical backup differ from physical backup?
3. What information can a logical backup contain?
4. What is the difference between plain SQL and custom archive formats?
5. Which PostgreSQL tool creates a logical database backup?
6. What is the purpose of `pg_restore --list`?
7. How can PostgreSQL export only a database schema?
8. What is the difference between `pg_dump` and `pg_dumpall`?
9. Why is `--single-transaction` useful with MySQL InnoDB tables?
10. Which MongoDB tool creates BSON database backups?
11. What is the difference between `mongodump` and `mongoexport`?
12. Why should global database objects be backed up separately?
13. How can logical backups support database migration?
14. What are the limitations of selective restoration?
15. Why must logical backups be tested through restoration?

# 🗁 Key Takeaways

* Logical backup exports database objects and data into a logical representation.
* Logical backups are useful for migration, selective restoration, cloning, and development.
* PostgreSQL uses `pg_dump` for individual database exports and `pg_dumpall` for cluster-wide logical exports.
* PostgreSQL supports plain, custom, directory, and tar archive formats.
* MySQL provides `mysqldump` for logical exports.
* MongoDB provides `mongodump` for BSON backups.
* `mongoexport` is a data-export tool, not a complete MongoDB backup replacement.
* Redis provides key-level serialization through `DUMP`, while full persistence uses RDB and AOF.
* Logical backups are often more portable but may restore more slowly than physical backups.
* Backup scope, consistency, dependencies, and security must be considered.
* Successful restoration testing is essential for confirming recoverability.

# 🗁 Further Reading

* [PostgreSQL Documentation — pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html)
* [PostgreSQL Documentation — pg_dumpall](https://www.postgresql.org/docs/current/app-pg-dumpall.html)
* [PostgreSQL Documentation — pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
* [MySQL Documentation — mysqldump](https://dev.mysql.com/doc/refman/8.4/en/mysqldump.html)
* [MongoDB Documentation — mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
* [MongoDB Documentation — mongoexport](https://www.mongodb.com/docs/database-tools/mongoexport/)
* [MongoDB Documentation — mongorestore](https://www.mongodb.com/docs/database-tools/mongorestore/)
* [Redis Documentation — DUMP](https://redis.io/docs/latest/commands/dump/)
* [Redis Documentation — RESTORE](https://redis.io/docs/latest/commands/restore/)
