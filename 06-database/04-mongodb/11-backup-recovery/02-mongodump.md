# mongodump

`mongodump` is a MongoDB Database Tools utility used to create logical backups of MongoDB databases, collections, or selected documents.

It exports MongoDB data into BSON files and stores collection metadata separately. These backup files can later be restored using `mongorestore`.

`mongodump` is useful for:

* Creating database backups.
* Exporting individual collections.
* Backing up selected namespaces.
* Creating portable backup files.
* Automating scheduled backups.
* Preparing data for migration.
* Supporting recovery procedures.

This document covers installation, connection options, backup commands, advanced options, automation, and practical usage.

# 🗁 What Is mongodump?

`mongodump` is a command-line utility included in MongoDB Database Tools.

It connects to a MongoDB deployment, reads the selected data, and writes a logical backup.

The basic workflow is:

```text
       MongoDB Deployment
               |
               v
           mongodump
               |
               v
        BSON Data Files
               |
               v
       Metadata JSON Files
               |
               v
         Backup Directory
```

A typical backup directory looks like this:

```text
backup/
└── shop/
    ├── customers.bson
    ├── customers.metadata.json
    ├── orders.bson
    ├── orders.metadata.json
    ├── products.bson
    └── products.metadata.json
```

The BSON files contain document data.

The metadata JSON files contain collection-related information, such as index definitions and collection options.

`mongodump` does not create a byte-for-byte copy of MongoDB's underlying storage files. It creates a logical representation of the selected data.

# 🗁 Installing MongoDB Database Tools

`mongodump` is distributed through MongoDB Database Tools.

It may be installed separately from the MongoDB server.

Download the appropriate package for your operating system:

[MongoDB Database Tools Download](https://www.mongodb.com/try/download/database-tools)

After installation, verify that the utility is available:

```bash
mongodump --version
```

Display available options:

```bash
mongodump --help
```

Verify that `mongorestore` is also installed:

```bash
mongorestore --version
```

**Windows**

If the executable directory is not included in the system `PATH`, navigate to the installation directory or add it to `PATH`.

Example:

```powershell
mongodump.exe --version
```

**Linux**

After installing the appropriate package, verify the executable:

```bash
which mongodump
```

**macOS**

After installing MongoDB Database Tools, verify:

```bash
mongodump --version
```

The exact installation procedure depends on the operating system and package manager.

# 🗁 Basic Syntax

The general syntax is:

```bash
mongodump [options]
```

A simple backup of a local MongoDB deployment:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --out=./backup
```

This command dumps all accessible databases within the selected deployment, subject to the authenticated user's permissions and the tool's database-selection rules.

The `--out` option specifies the directory where the backup files are written.

# 🗁 Backing Up a Specific Database

Use `--db` to select a database.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --out=./backup
```

The resulting directory structure:

```text
backup/
└── shop/
    ├── customers.bson
    ├── customers.metadata.json
    ├── orders.bson
    ├── orders.metadata.json
    ├── products.bson
    └── products.metadata.json
```

Only the selected database is included in the dump.

This is useful when an application uses a dedicated database and does not require a deployment-wide logical backup.

# 🗁 Backing Up a Specific Collection

Use `--collection` together with `--db` to back up one collection.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --collection=orders \
  --out=./backup
```

Directory structure:

```text
backup/
└── shop/
    ├── orders.bson
    └── orders.metadata.json
```

This is useful when only one collection needs to be exported.

A collection backup does not automatically include related collections or guarantee that application-level relationships remain consistent.

# 🗁 Backing Up Multiple Databases

To back up multiple databases, you can run separate `mongodump` commands.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --out=./backup

mongodump \
  --uri="mongodb://localhost:27017" \
  --db=analytics \
  --out=./backup
```

Both backups are stored under the same output directory:

```text
backup/
├── shop/
│   ├── orders.bson
│   └── customers.bson
└── analytics/
    ├── events.bson
    └── reports.bson
```

For more selective namespace control, modern Database Tools versions support options such as `--nsInclude` and `--nsExclude`.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --nsInclude="shop.*" \
  --nsInclude="analytics.events" \
  --out=./backup
```

This selects all namespaces in `shop` and the `events` collection in `analytics`.

# 🗁 Using a MongoDB Connection URI

The `--uri` option specifies the MongoDB deployment to connect to.

Local deployment:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --out=./backup
```

Authenticated deployment:

```bash
mongodump \
  --uri="mongodb://backup-user@localhost:27017/shop?authSource=admin" \
  --out=./backup
```

Replica-set deployment:

```bash
mongodump \
  --uri="mongodb://mongo1:27017,mongo2:27017,mongo3:27017/?replicaSet=rs0" \
  --db=shop \
  --out=./backup
```

The connection URI can specify:

* Hostnames.
* Ports.
* Authentication information.
* Authentication database.
* Replica-set name.
* TLS configuration.
* Connection and selection options.

For production environments, use secure credential management instead of placing passwords directly in scripts or shell history.

# 🗁 Authentication Options

MongoDB can require authentication before allowing a backup operation.

Common authentication options include:

| Option | Purpose |
| --- | --- |
| `--username` | Authentication username |
| `--password` | Authentication password |
| `--authenticationDatabase` | Database containing the user's credentials |
| `--authenticationMechanism` | Authentication mechanism |

Example:

```bash
mongodump \
  --host=localhost \
  --port=27017 \
  --username=backup-user \
  --authenticationDatabase=admin \
  --db=shop \
  --out=./backup
```

The utility prompts for the password when it is not supplied through an appropriate credential mechanism.

The authenticated user must have sufficient privileges to read the selected data and metadata.

For production backup accounts, grant only the privileges required by the chosen backup procedure.

# 🗁 Backing Up with TLS

Production MongoDB deployments commonly use TLS to encrypt network communication.

`mongodump` supports TLS-related connection options.

Example:

```bash
mongodump \
  --uri="mongodb://mongo.example.com:27017/?tls=true" \
  --tlsCAFile=/etc/mongodb/ca.pem \
  --db=shop \
  --out=./backup
```

If client certificate authentication is required, provide the appropriate certificate configuration:

```bash
mongodump \
  --uri="mongodb://mongo.example.com:27017/?tls=true" \
  --tlsCAFile=/etc/mongodb/ca.pem \
  --tlsCertificateKeyFile=/etc/mongodb/client.pem \
  --db=shop \
  --out=./backup
```

Use the certificate and authentication configuration required by the deployment.

Do not disable certificate validation in production merely to make a backup command succeed.

# 🗁 Archive Format

By default, `mongodump` creates separate BSON and metadata files.

The `--archive` option writes the dump into a single archive file.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --archive=./backup/shop.archive
```

Result:

```text
backup/
└── shop.archive
```

An archive is convenient because it groups the dump into one file.

It can simplify:

* Backup transfer.
* Storage management.
* Uploading to remote storage.
* Backup automation.
* Restore operations.

An archive can also be written to standard output:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --archive
```

This makes it possible to pipe the backup into another process.

# 🗁 Compressing Backups with Gzip

The `--gzip` option compresses the BSON data and metadata files.

Example using a directory:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --gzip \
  --out=./backup
```

The resulting files use gzip compression:

```text
backup/
└── shop/
    ├── customers.bson.gz
    ├── customers.metadata.json.gz
    ├── orders.bson.gz
    └── orders.metadata.json.gz
```

Compression reduces storage requirements but requires additional CPU resources.

You can also combine `--archive` and `--gzip`:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --archive=./backup/shop.archive.gz \
  --gzip
```

The archive contains compressed dump data.

The output filename is a naming choice; `--gzip` controls the compression behavior.

# 🗁 Query-Based Backups

`mongodump` supports selecting documents using `--query`.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --collection=orders \
  --query='{"status":"completed"}' \
  --out=./backup
```

This exports only documents matching the filter.

Example with a date condition:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --collection=orders \
  --query='{"createdAt":{"$gte":{"$date":"2026-01-01T00:00:00Z"}}}' \
  --out=./backup
```

The query must use Extended JSON so BSON-specific values can be represented correctly.

Query-based backups are useful for exporting subsets of data, but they should not be confused with complete database backups.

A partial backup may not contain all documents required by the application.

# 🗁 Oplog Backup

MongoDB replica sets maintain an operation log called the oplog.

The `--oplog` option allows `mongodump` to include oplog entries in a full replica-set dump.

Example:

```bash
mongodump \
  --uri="mongodb://mongo1:27017,mongo2:27017,mongo3:27017/?replicaSet=rs0" \
  --oplog \
  --out=./backup
```

The dump includes an `oplog.bson` file.

This can help capture operations that occur while the dump is running and support a more consistent recovery process when restored with oplog replay.

Restore with:

```bash
mongorestore \
  --oplogReplay \
  ./backup
```

**Important considerations:**

* `--oplog` is intended for a full replica-set dump.
* It cannot be combined with database-specific or collection-specific dump selection.
* It requires an appropriate replica-set deployment.
* The required oplog history must remain available.
* It does not automatically provide an unlimited point-in-time recovery history.
* A successful dump must be restored using a compatible recovery procedure.

Oplog-based backups are especially useful when concurrent writes must be accounted for during backup operations.

# 🗁 Read Preference

When backing up a replica set, you can specify a read preference.

Example:

```bash
mongodump \
  --uri="mongodb://mongo1:27017,mongo2:27017,mongo3:27017/?replicaSet=rs0&readPreference=secondary" \
  --db=shop \
  --out=./backup
```

This requests reads from secondary members where the read preference permits.

Potential benefits:

* Reduced read workload on the primary.
* Better workload isolation.
* More flexible backup scheduling.

However, secondary members can lag behind the primary.

A backup from a secondary may therefore reflect an earlier replication state.

Choose the read preference based on the backup consistency requirements and the deployment's replication behavior.

# 🗁 Controlling Backup Output

Several options help control the backup process.

| Option | Purpose |
| --- | --- |
| `--out` | Specifies the output directory |
| `--archive` | Writes the dump to an archive |
| `--gzip` | Compresses dump data |
| `--db` | Selects a database |
| `--collection` | Selects a collection |
| `--query` | Selects matching documents |
| `--nsInclude` | Includes matching namespaces |
| `--nsExclude` | Excludes matching namespaces |
| `--oplog` | Includes oplog entries in an eligible full replica-set dump |
| `--readPreference` | Controls read preference |
| `--numParallelCollections` | Controls parallel collection dumping where supported |
| `--verbose` | Displays detailed operation output |
| `--quiet` | Reduces output |
| `--help` | Displays command help |
| `--version` | Displays utility version |

The exact available options depend on the installed MongoDB Database Tools version.

Inspect the installed version's options:

```bash
mongodump --help
```

# 🗁 Backing Up All Databases

A deployment-wide logical backup can be created without specifying `--db`.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --out=./backup/full
```

This backs up accessible databases according to the utility's behavior and the authenticated user's privileges.

For replica sets, consider whether a full dump with `--oplog` is required for the desired consistency guarantees.

A deployment-wide dump and a full replica-set backup with oplog capture are not interchangeable concepts.

# 🗁 Backing Up a Database into One Compressed File

A common backup workflow uses archive mode with gzip compression.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --archive=./backup/shop-2026-11-24.archive.gz \
  --gzip
```

Result:

```text
backup/
└── shop-2026-11-24.archive.gz
```

This is convenient for transferring a database backup as one compressed file.

You can inspect the file:

```bash
ls -lh ./backup/
```

For an archive created with `--gzip`, use the matching options when restoring.

# 🗁 Backing Up to Remote Storage

`mongodump` writes to local filesystem paths or standard output. It does not directly manage every cloud storage provider.

A common approach is to create the backup locally and upload it using another tool.

Example:

```bash
mongodump \
  --uri="$MONGODB_URI" \
  --db=shop \
  --archive=./backup/shop.archive.gz \
  --gzip
```

Then upload the archive using an appropriate storage client.

For example, with AWS CLI:

```bash
aws s3 cp \
  ./backup/shop.archive.gz \
  s3://my-database-backups/mongodb/shop.archive.gz
```

The storage destination should be configured with appropriate encryption, access controls, retention policies, and recovery permissions.

# 🗁 Backup Automation with Bash

A backup script can automate the process.

Example:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/var/backups/mongodb"
DATABASE="shop"
TIMESTAMP="$(date +%Y-%m-%d_%H-%M-%S)"
ARCHIVE="${BACKUP_DIR}/${DATABASE}-${TIMESTAMP}.archive.gz"

mkdir -p "$BACKUP_DIR"

if mongodump \
  --uri="$MONGODB_URI" \
  --db="$DATABASE" \
  --archive="$ARCHIVE" \
  --gzip
then
  echo "Backup completed: $ARCHIVE"
else
  echo "Backup failed" >&2
  rm -f "$ARCHIVE"
  exit 1
fi
```

Save the script as:

```text
mongodb-backup.sh
```

Make it executable:

```bash
chmod +x mongodb-backup.sh
```

Run it:

```bash
./mongodb-backup.sh
```

The script uses an environment variable for the connection URI.

Set credentials through an appropriate secure configuration mechanism rather than embedding passwords in the script.

A production script should also implement retention, remote uploads, backup verification, concurrency protection, and notifications.

# 🗁 Scheduling Backups with Cron

On Linux, cron can execute a backup script automatically.

Open the current user's crontab:

```bash
crontab -e
```

Add:

```cron
0 2 * * * /usr/local/bin/mongodb-backup.sh >> /var/log/mongodb-backup.log 2>&1
```

This schedules a daily backup at 02:00 according to the server's configured timezone.

Verify the configured schedule:

```bash
crontab -l
```

Cron jobs should use absolute paths and an environment configuration that is available to the scheduled process.

# 🗁 Backup Verification

A backup should be verified before it is considered reliable.

Check that the expected archive exists:

```bash
ls -lh ./backup/shop.archive.gz
```

Check its file type:

```bash
file ./backup/shop.archive.gz
```

Check the command's exit status immediately after execution:

```bash
echo $?
```

A successful exit status indicates that the utility completed without reporting an error. It does not prove that the backup can be restored successfully.

The strongest practical verification is to restore the backup into an isolated MongoDB environment and validate its contents.

# 🗁 Restoring a mongodump Backup

`mongodump` creates backups; `mongorestore` restores them.

Restore a directory backup:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  ./backup
```

Restore a specific database directory:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  ./backup/shop
```

Restore a compressed archive:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --archive=./backup/shop.archive.gz \
  --gzip
```

Restore with oplog replay when the dump was created using the appropriate `--oplog` procedure:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --archive=./backup/full.archive.gz \
  --gzip \
  --oplogReplay
```

The exact restore procedure depends on the backup format and recovery requirements.

See the dedicated `mongorestore` documentation for namespace mapping, overwrite behavior, and restoration options.

# 🗁 Common mongodump Errors

| Error | Possible Cause | Solution |
| --- | --- | --- |
| `command not found` | Database Tools not installed or not in `PATH` | Install tools and configure `PATH` |
| Authentication failed | Incorrect credentials or authentication database | Verify user and authentication settings |
| Connection refused | MongoDB server unavailable | Check server status and port |
| Unauthorized | Insufficient database privileges | Grant appropriate backup permissions |
| Permission denied | Output directory is not writable | Check filesystem permissions |
| TLS connection error | Incorrect certificate or TLS configuration | Verify certificates and connection options |
| Backup interrupted | Network or process failure | Investigate logs and rerun the backup |
| Oplog unavailable | Incorrect deployment or insufficient oplog history | Verify replica-set configuration and oplog availability |
| Incomplete backup | Process failed or selection was incorrect | Check exit status, logs, and selected namespaces |

# 🗁 mongodump Best Practices

**Backup planning**

* Define backup frequency based on RPO.
* Choose an appropriate backup scope.
* Select a suitable backup format.
* Consider the impact of backups on database resources.
* Plan for database and deployment growth.

**Security**

* Use dedicated backup credentials.
* Encrypt backup files.
* Protect remote storage.
* Use TLS for network connections.
* Avoid exposing credentials in command history.
* Restrict access to backup repositories.

**Reliability**

* Check command exit codes.
* Monitor backup jobs.
* Verify expected output files.
* Maintain independent backup copies.
* Implement retention policies.
* Perform regular restore tests.

**Consistency**

* Understand the behavior of backups during concurrent writes.
* Use appropriate replica-set backup procedures.
* Consider `--oplog` when its requirements are satisfied.
* Do not assume independent shard dumps form a consistent cluster-wide backup.
* Follow supported procedures for sharded cluster backups.

# 🗁 Practical Exercise

Create a MongoDB database named `shop` and insert sample documents.

```javascript
use shop;

db.customers.insertMany([
  {
    name: "Alice",
    email: "alice@example.com"
  },
  {
    name: "Bob",
    email: "bob@example.com"
  }
]);

db.orders.insertMany([
  {
    orderId: 1001,
    customer: "Alice",
    total: 250,
    status: "completed"
  },
  {
    orderId: 1002,
    customer: "Bob",
    total: 400,
    status: "pending"
  }
]);
```

Create a backup directory:

```bash
mkdir -p ./backup
```

Back up the entire database:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --out=./backup
```

Back up only the `orders` collection:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --collection=orders \
  --out=./backup/orders-only
```

Create a compressed archive:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --archive=./backup/shop.archive.gz \
  --gzip
```

Back up only completed orders:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --collection=orders \
  --query='{"status":"completed"}' \
  --out=./backup/completed-orders
```

Inspect the generated files:

```bash
find ./backup -type f
```

**Additional challenges:**

* Back up multiple databases.
* Use an authenticated MongoDB connection.
* Create a compressed archive.
* Write a Bash backup script.
* Schedule the script with cron.
* Upload a backup to remote storage.
* Restore the archive into a separate test database.
* Verify the number of restored documents.
* Simulate a failed backup and implement error handling.

# 🗁 Knowledge Check

* What is `mongodump`?
* Which MongoDB package provides the utility?
* What is the purpose of `--db`?
* How do you back up an individual collection?
* What is the difference between `--out` and `--archive`?
* How does `--gzip` work?
* How can you export only documents matching a query?
* What is the purpose of `--oplog`?
* Why must `--oplog` be used with an eligible full replica-set dump?
* Why might backing up from a secondary produce an older recovery point?
* How can a backup be uploaded to remote storage?
* Why should backup scripts check exit codes?
* How do you restore a compressed archive?
* Why is a successful backup command not sufficient proof of recoverability?

# 🗁 Key Takeaways

* `mongodump` is a logical MongoDB backup utility.
* It is distributed through MongoDB Database Tools.
* It exports BSON data and collection metadata.
* `--db` selects a database, while `--collection` selects a collection.
* `--archive` creates a single dump archive.
* `--gzip` compresses dump output.
* `--query` supports selective document exports.
* `--oplog` can capture replica-set operations during an eligible full dump.
* Backup scripts should include error handling, monitoring, and retention.
* `mongorestore` is used to restore the generated backups.
* Restore testing is essential for validating backup reliability.

# 🗁 Further Reading

* [MongoDB Database Tools](https://www.mongodb.com/docs/database-tools/)
* [mongodump Reference](https://www.mongodb.com/docs/database-tools/mongodump/)
* [mongorestore Reference](https://www.mongodb.com/docs/database-tools/mongorestore/)
* [MongoDB Backup Methods](https://www.mongodb.com/docs/manual/core/backups/)
* [Replica Set Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [MongoDB Backup and Restore](https://www.mongodb.com/docs/manual/tutorial/backup-and-restore-tools/)
