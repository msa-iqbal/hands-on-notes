# Restore MongoDB

Restoring MongoDB means recovering database documents, collections, indexes, and other supported metadata from a backup.

A reliable restoration procedure is essential for recovering from:

* Accidental deletion or modification of documents.
* Database corruption or storage failures.
* Failed deployments and application changes.
* Server migration and infrastructure replacement.
* Data loss caused by human error.
* Disaster recovery and business continuity events.

MongoDB provides several restoration mechanisms. The appropriate method depends on how the backup was created, the MongoDB deployment architecture, the required recovery point, and the target environment.

This guide covers logical restoration using `mongorestore`, archive restoration, selective recovery, replica-set recovery, MongoDB Atlas recovery, and practical validation procedures.

# 🗁 Understand MongoDB Restore Methods

| Method | Tool or service | Purpose |
|---|---|---|
| Logical restore | `mongorestore` | Restore BSON dumps |
| Archive restore | `mongorestore --archive` | Restore archive backups |
| Compressed archive restore | `mongorestore --gzip` | Restore gzip-compressed archives |
| Selective restore | `--nsInclude` | Restore selected databases or collections |
| Oplog replay | `--oplogReplay` | Apply captured replica-set operations |
| Atlas restore | MongoDB Atlas | Restore managed backups |
| Physical recovery | Snapshot or backup system | Recover database files or volumes |

A logical backup created by `mongodump` should normally be restored using `mongorestore`.

A filesystem-level backup requires a compatible physical recovery procedure. Do not attempt to restore physical database files by passing them to `mongorestore`.

# 🗁 Check MongoDB Database Tools

Verify that MongoDB Database Tools are installed:

```bash
mongorestore --version
mongodump --version
```

If the tools are unavailable, install the package appropriate for the operating system and architecture:

<https://www.mongodb.com/docs/database-tools/installation/>

On Ubuntu or Debian, install a downloaded package:

```bash
sudo apt install ./mongodb-database-tools-*.deb
```

Verify the installation:

```bash
mongorestore --version
```

# 🗁 Prepare the MongoDB Connection

A local MongoDB server commonly uses:

```text
mongodb://localhost:27017
```

A remote MongoDB server may use:

```text
mongodb://username:password@hostname:27017/database
```

A replica-set connection string:

```text
mongodb://host1:27017,host2:27017,host3:27017/?replicaSet=rs0
```

A MongoDB Atlas connection string:

```text
mongodb+srv://username:password@cluster.example.mongodb.net/
```

For examples in this guide, define the connection string as an environment variable:

```bash
export MONGODB_URI="mongodb://localhost:27017"
```

For production systems, load credentials through an approved secrets manager or protected configuration mechanism. Avoid exposing passwords in shell history, process arguments, or source control.

# 🗁 Inspect the Backup Before Restoring

Before starting a restore, identify the backup format.

A directory-based backup may look like this:

```text
mongodb-backup/
└── application_db/
    ├── users.bson
    ├── users.metadata.json
    ├── orders.bson
    ├── orders.metadata.json
    └── products.bson
```

An archive backup may look like this:

```text
mongodb-backup.archive
```

A compressed archive may look like this:

```text
mongodb-backup.archive.gz
```

Inspect the backup files:

```bash
ls -lah /var/backups/mongodb/
```

For a directory-based backup:

```bash
find /var/backups/mongodb/backup-2026-12-05 -maxdepth 2 -type f
```

For a gzip-compressed archive:

```bash
file /var/backups/mongodb/mongodb-2026-12-05.archive.gz
```

Confirm that the backup is complete, readable, and associated with the intended MongoDB deployment and recovery date.

# 🗁 Restore a Complete Directory Backup

Use `mongorestore` to restore a directory created by `mongodump`:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  /var/backups/mongodb/backup-2026-12-05/
```

This restores the databases and collections represented in the dump directory.

The target MongoDB deployment must be accessible, and the database account must have the required restore privileges.

By default, existing collections with matching namespaces may cause duplicate-key errors if their documents already exist. Choose an appropriate target or restoration strategy before running the command.

# 🗁 Restore a Single Database

To restore only the `application_db` database:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --nsInclude="application_db.*" \
  /var/backups/mongodb/backup-2026-12-05/
```

The namespace pattern selects collections belonging to the specified database.

This is useful when a backup contains multiple databases but only one needs recovery.

# 🗁 Restore a Single Collection

To restore only the `users` collection:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --nsInclude="application_db.users" \
  /var/backups/mongodb/backup-2026-12-05/
```

The namespace filter identifies the exact database and collection.

For collection-level recovery, consider restoring into a separate database first. This prevents the recovery process from overwriting or conflicting with live application data.

# 🗁 Restore a Compressed Archive

If the backup was created using `mongodump --archive --gzip`, restore it using the matching options:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --archive="/var/backups/mongodb/application-2026-12-05.archive.gz" \
  --gzip
```

The `--archive` option reads the dump from the specified archive file.

The `--gzip` option enables decompression of the archive contents.

# 🗁 Restore an Uncompressed Archive

For an archive created without gzip compression:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --archive="/var/backups/mongodb/application-2026-12-05.archive"
```

Do not specify `--gzip` unless the archive was compressed using gzip.

# 🗁 Restore a Complete Archive

A full archive may contain multiple databases.

Restore all namespaces contained in the archive:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --archive="/var/backups/mongodb/full-2026-12-05.archive.gz" \
  --gzip
```

Review the target deployment before restoring. A full restore may affect many databases and collections.

# 🗁 Drop Existing Collections Before Restore

By default, `mongorestore` does not remove existing collections before restoring their contents.

Use `--drop` when the intention is to replace existing collections represented in the backup:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --drop \
  --archive="/var/backups/mongodb/application-2026-12-05.archive.gz" \
  --gzip
```

`--drop` drops each target collection before restoring its corresponding backup collection.

Important considerations:

* It can destroy existing collection data.
* It does not mean that every unrelated database or collection is deleted.
* It does not automatically make the restore an atomic operation.
* Documents written after the backup may be lost for the affected collections.
* Review namespace filters and the backup contents before execution.

For production recovery, restore into an isolated environment first whenever possible.

# 🗁 Restore into a Different Database

Use namespace mapping when restoring a database under a different name.

For example, restore `application_db` as `application_recovery`:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --nsFrom="application_db.*" \
  --nsTo="application_recovery.*" \
  /var/backups/mongodb/backup-2026-12-05/
```

This is particularly useful for:

* Recovering deleted collections.
* Inspecting historical data.
* Comparing backup contents with production.
* Testing a recovery without replacing the original database.

For a single collection:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --nsFrom="application_db.users" \
  --nsTo="application_recovery.users" \
  /var/backups/mongodb/backup-2026-12-05/
```

# 🗁 Restore a Selected Collection from an Archive

Use `--nsInclude` to restore one collection from an archive:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --archive="/var/backups/mongodb/full-2026-12-05.archive.gz" \
  --gzip \
  --nsInclude="application_db.users"
```

To restore the collection under another database name:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --archive="/var/backups/mongodb/full-2026-12-05.archive.gz" \
  --gzip \
  --nsInclude="application_db.users" \
  --nsFrom="application_db.users" \
  --nsTo="application_recovery.users"
```

Namespace filters and mappings are useful when a full backup contains many databases but only a small portion of the data needs recovery.

# 🗁 Restore a Backup with Oplog Replay

A replica-set backup created with `mongodump --oplog` can include operations recorded while the dump was running.

Restore the archive and replay the captured oplog:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --archive="/var/backups/mongodb/consistent-2026-12-05.archive.gz" \
  --gzip \
  --oplogReplay
```

The oplog replay process applies the captured operations to the restored data.

Important considerations:

* The backup must contain the oplog data required for replay.
* The backup must have been created using a compatible replica-set dump procedure.
* `--oplogReplay` is intended for compatible full replica-set restores.
* Do not combine it with arbitrary selective collection restoration.
* Check MongoDB Database Tools and server version compatibility.
* Use an isolated target deployment for recovery testing.

Oplog replay is not a general-purpose method for restoring an arbitrary archive.

# 🗁 Restore Without Overwriting Existing Data

When existing data must be preserved, restore the backup into a separate database:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --nsFrom="application_db.*" \
  --nsTo="application_recovery.*" \
  --archive="/var/backups/mongodb/full-2026-12-05.archive.gz" \
  --gzip
```

Inspect the recovered data:

```bash
mongosh "$MONGODB_URI"
```

Then:

```javascript
use application_recovery

db.users.countDocuments()

db.orders.countDocuments()

show collections
```

After validating the recovery, use an application-specific migration or controlled data replacement procedure to move the required records into production.

# 🗁 Restore into a New MongoDB Instance

For disaster recovery, it may be necessary to restore data onto a newly provisioned MongoDB server.

Install and configure MongoDB on the destination server, then verify connectivity:

```bash
mongosh "mongodb://recovery-server:27017"
```

Transfer the backup:

```bash
scp \
  /var/backups/mongodb/full-2026-12-05.archive.gz \
  recovery-user@recovery-server:/var/backups/mongodb/
```

Restore the archive on the destination:

```bash
mongorestore \
  --uri="mongodb://recovery-server:27017" \
  --archive="/var/backups/mongodb/full-2026-12-05.archive.gz" \
  --gzip
```

For production deployments, also review:

* MongoDB server version compatibility.
* Authentication configuration.
* Replica-set configuration.
* Network access and firewall rules.
* Storage capacity and filesystem permissions.
* Database users and roles.
* Application connection strings.
* TLS certificates and encryption configuration.

A database restore alone does not recreate the complete application infrastructure.

# 🗁 Restore MongoDB Atlas Backups

MongoDB Atlas provides managed backup and restoration capabilities according to the cluster configuration and subscription tier.

Typical restoration workflow:

1. Sign in to MongoDB Atlas.
2. Open the required project.
3. Select the database deployment.
4. Open the backup section.
5. Select the available backup snapshot or recovery point.
6. Choose the restore destination.
7. Review the selected recovery point and target.
8. Start the restore operation.
9. Monitor its progress.
10. Verify the recovered deployment.

Atlas may support restoration to the original deployment or to a separate deployment, depending on the available features and configuration.

Official documentation:

<https://www.mongodb.com/docs/atlas/backup/restore-from-backup/>

For production systems, confirm the exact recovery point and destination before starting the operation.

# 🗁 Restore with MongoDB Shell

Connect to MongoDB:

```bash
mongosh "$MONGODB_URI"
```

List databases:

```javascript
show dbs
```

Select the restored database:

```javascript
use application_db
```

List collections:

```javascript
show collections
```

Check document counts:

```javascript
db.users.countDocuments()

db.orders.countDocuments()

db.products.countDocuments()
```

Inspect a sample document:

```javascript
db.users.findOne()
```

Inspect indexes:

```javascript
db.users.getIndexes()
```

Exit the shell:

```javascript
exit
```

These checks provide an initial view of the restored database. They should be supplemented with application-level validation and business-data consistency checks.

# 🗁 Validate Database Restoration

A successful command exit does not guarantee that the application can use the recovered database correctly.

Validate the restoration at multiple levels.

**Database availability**

```bash
mongosh "$MONGODB_URI" --eval 'db.adminCommand({ ping: 1 })'
```

**Database listing**

```bash
mongosh "$MONGODB_URI" --eval 'db.adminCommand({ listDatabases: 1 })'
```

**Collection listing**

```javascript
use application_db
show collections
```

**Document counts**

```javascript
db.users.countDocuments()
db.orders.countDocuments()
db.products.countDocuments()
```

**Index verification**

```javascript
db.users.getIndexes()
```

**Application validation**

* Confirm that the application can authenticate.
* Test read operations.
* Test expected queries and indexes.
* Verify relationships represented by application references.
* Check critical business records.
* Confirm background workers and scheduled tasks can access the database.

Compare results with the expected backup state rather than assuming current production counts must match historical backup counts.

# 🗁 Restore MongoDB Users and Roles

MongoDB database users and roles are managed through the authorization system.

A database dump does not necessarily provide a complete replacement for all deployment-level users, roles, and security configuration.

Inspect users in the relevant authentication database:

```javascript
use admin

db.getUsers()
```

Inspect roles:

```javascript
db.getRoles({ showPrivileges: true })
```

Create a user when required:

```javascript
use admin

db.createUser({
    user: "application_user",
    pwd: passwordPrompt(),
    roles: [
        {
            role: "readWrite",
            db: "application_db"
        }
    ]
})
```

Recreate users and roles according to the deployment's security policy.

Avoid granting administrative privileges to application accounts unless there is a specific operational requirement.

# 🗁 Restore a Database from a Different MongoDB Version

Restoring a logical dump into another MongoDB version requires compatibility checks.

Before restoring:

1. Identify the source MongoDB server version.
2. Identify the destination server version.
3. Review MongoDB upgrade and downgrade compatibility.
4. Check BSON and metadata compatibility.
5. Review deprecated or removed features.
6. Test restoration in a staging environment.

Check the destination version:

```bash
mongosh "$MONGODB_URI" --eval 'db.version()'
```

Check the Database Tools version:

```bash
mongorestore --version
```

MongoDB Database Tools and server versions are independently versioned. Use a supported combination and consult the compatibility documentation:

<https://www.mongodb.com/docs/database-tools/>

# 🗁 Handle Duplicate Key Errors

A restore may fail with duplicate-key errors when the destination already contains documents with conflicting unique-index values.

Example:

```text
E11000 duplicate key error collection
```

Possible causes:

* The destination already contains the same documents.
* A unique index rejects duplicate values.
* The restore is being applied to an existing collection.
* The backup and destination contain conflicting records.

Possible approaches:

**Restore into a separate database**

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --nsFrom="application_db.*" \
  --nsTo="application_recovery.*" \
  /var/backups/mongodb/backup-2026-12-05/
```

**Replace affected collections**

Use `--drop` only when replacing the target collections is intended:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --drop \
  --archive="/var/backups/mongodb/application-2026-12-05.archive.gz" \
  --gzip
```

Do not disable unique indexes or ignore duplicate-key errors without understanding the data-integrity implications.

# 🗁 Restore Performance Considerations

Large database restorations can take significant time and consume substantial disk and network resources.

Consider the following:

* Restore to storage with sufficient capacity and I/O performance.
* Ensure the destination server has adequate memory and CPU resources.
* Use a network path with sufficient bandwidth.
* Review index creation time and storage requirements.
* Monitor disk utilization and server health.
* Avoid running unnecessary production workloads during recovery.
* Test restoration time using realistic backup sizes.

`mongorestore` supports parallel restoration through worker settings.

For example:

```bash
mongorestore \
  --uri="$MONGODB_URI" \
  --archive="/var/backups/mongodb/full-2026-12-05.archive.gz" \
  --gzip \
  --numParallelCollections=4
```

Adjust concurrency according to the target server's available resources and workload. More parallelism does not always produce better performance.

# 🗁 Automate a Restore Procedure

Create a controlled restore script:

```bash
sudo nano /usr/local/bin/mongodb-restore.sh
```

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_FILE="${1:-}"
TARGET_URI="${MONGODB_URI:-}"

if [[ -z "$BACKUP_FILE" ]]; then
    echo "Usage: mongodb-restore.sh /path/to/backup.archive.gz"
    exit 1
fi

if [[ -z "$TARGET_URI" ]]; then
    echo "MONGODB_URI is not configured."
    exit 1
fi

if [[ ! -f "$BACKUP_FILE" ]]; then
    echo "Backup file does not exist: $BACKUP_FILE"
    exit 1
fi

if [[ ! -s "$BACKUP_FILE" ]]; then
    echo "Backup file is empty: $BACKUP_FILE"
    exit 1
fi

echo "MongoDB restore preparation"
echo "Backup: $BACKUP_FILE"

read -r -p "Restore this archive to the configured MongoDB target? (yes/no): " CONFIRM

if [[ "$CONFIRM" != "yes" ]]; then
    echo "Restore cancelled."
    exit 0
fi

echo "Starting MongoDB restoration..."

mongorestore \
    --uri="$TARGET_URI" \
    --archive="$BACKUP_FILE" \
    --gzip

echo "MongoDB restoration command completed."
echo "Perform database and application validation."
```

Make the script executable:

```bash
sudo chmod 750 /usr/local/bin/mongodb-restore.sh
```

Run it with the connection string configured:

```bash
export MONGODB_URI="mongodb://localhost:27017"

sudo --preserve-env=MONGODB_URI \
  /usr/local/bin/mongodb-restore.sh \
  /var/backups/mongodb/full-2026-12-05.archive.gz
```

For production, avoid passing secrets through environment variables when a protected credential mechanism is available.

The script deliberately does not use `--drop`. Destructive replacement should be an explicit, separately reviewed operation.

# 🗁 MongoDB Recovery Workflow

The following workflow summarizes a controlled logical restoration process:

```mermaid
flowchart TD
    A["Identify recovery requirement"] --> B["Locate backup"]
    B --> C["Verify backup format and integrity"]
    C --> D{"Backup readable?"}
    D -->|No| E["Locate another backup"]
    E --> C
    D -->|Yes| F["Prepare destination MongoDB"]
    F --> G["Check versions and permissions"]
    G --> H["Restore into isolated target"]
    H --> I["Validate databases and collections"]
    I --> J{"Validation successful?"}
    J -->|No| K["Investigate and retry recovery"]
    K --> H
    J -->|Yes| L["Perform application testing"]
    L --> M{"Application healthy?"}
    M -->|No| K
    M -->|Yes| N["Approve production recovery"]
    N --> O["Document recovery result"]
```

# 🗁 Common Restore Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Authentication failed | Invalid credentials or `authSource` | Verify account credentials and authentication database |
| Connection refused | MongoDB is unavailable | Check service status, hostname, port, and firewall |
| Duplicate key error | Existing conflicting documents | Restore to a separate database or deliberately replace target collections |
| Namespace not found | Incorrect database or collection filter | Check the dump structure and namespace |
| Unsupported archive format | Incorrect archive or compression option | Verify the backup format and use matching options |
| Authorization error | Insufficient restore privileges | Grant the required restore permissions |
| Disk space exhausted | Insufficient destination storage | Increase available storage or use another destination |
| Index creation failure | Invalid index definition or conflicting data | Inspect index metadata and destination data |
| Slow restoration | Resource or I/O limitations | Review concurrency, storage, and network performance |
| Oplog replay failure | Incompatible or incomplete oplog backup | Verify the original dump procedure and restore compatibility |

# 🗁 Disaster Recovery Best Practices

**Restore to an isolated environment first**

Test recovery without affecting the production deployment.

**Verify backup provenance**

Record the backup date, source deployment, MongoDB version, and backup method.

**Protect the original backup**

Keep an untouched copy before performing recovery operations.

**Use least-privilege accounts**

Give restore operators only the permissions needed for their assigned tasks.

**Document recovery procedures**

Maintain clear instructions for restoring databases, configuring access, and reconnecting applications.

**Measure recovery time**

Record the actual restore duration and compare it with the defined RTO.

**Validate recovered data**

Check document counts, indexes, critical records, and application behavior.

**Test disaster recovery regularly**

Run periodic recovery exercises rather than waiting for a real incident.

# 🗁 Production Restore Checklist

* [ ] Identify the required recovery point.
* [ ] Confirm the correct backup source.
* [ ] Verify the backup file is readable.
* [ ] Check backup integrity and available storage.
* [ ] Confirm MongoDB version compatibility.
* [ ] Verify destination connectivity.
* [ ] Confirm restore privileges.
* [ ] Protect existing production data.
* [ ] Restore to an isolated environment when possible.
* [ ] Review restore logs and command exit status.
* [ ] Verify databases and collections.
* [ ] Check document counts and indexes.
* [ ] Validate users, roles, and authentication.
* [ ] Run application-level tests.
* [ ] Measure actual recovery time.
* [ ] Obtain approval before production cutover.
* [ ] Document the recovery operation and its outcome.

# 🗁 Official Documentation

* MongoDB Database Tools: <https://www.mongodb.com/docs/database-tools/>
* `mongorestore`: <https://www.mongodb.com/docs/database-tools/mongorestore/>
* `mongodump`: <https://www.mongodb.com/docs/database-tools/mongodump/>
* MongoDB Backup and Restore: <https://www.mongodb.com/docs/manual/core/backups/>
* MongoDB Atlas Backup and Restore: <https://www.mongodb.com/docs/atlas/backup/>
* MongoDB Users and Roles: <https://www.mongodb.com/docs/manual/core/security-users/>
