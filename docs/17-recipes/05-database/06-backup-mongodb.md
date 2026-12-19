# Backup MongoDB

A MongoDB backup is a recoverable copy of database data, indexes, metadata, and—when required—replica-set operation history. A reliable backup strategy protects against accidental deletion, application errors, hardware failures, corruption, and infrastructure outages.

MongoDB provides several backup approaches:

* `mongodump` and `mongorestore` for logical backups.
* MongoDB Database Tools for exporting and importing database data.
* MongoDB Atlas automated backups and point-in-time recovery.
* Filesystem snapshots and volume-level backups for physical backups.
* MongoDB Cloud Manager or Ops Manager for managed backup workflows.

This guide focuses on practical backup procedures using MongoDB Database Tools, with additional guidance for production environments.

# 🗁 Backup Strategy

Choose a backup method based on database size, recovery requirements, deployment architecture, and acceptable downtime.

| Method | Backup type | Suitable for |
|---|---|---|
| `mongodump` | Logical | Small and medium deployments |
| MongoDB Atlas Backup | Managed | Atlas clusters |
| Filesystem snapshot | Physical | Large self-managed deployments |
| Ops Manager | Managed | Enterprise self-managed deployments |
| Continuous backup | Point-in-time | Production recovery requirements |

A backup strategy should define:

* **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.
* **RTO (Recovery Time Objective):** Maximum acceptable recovery duration.
* **Retention:** How long backup copies must be preserved.
* **Storage:** Where backup copies are stored.
* **Verification:** How backup integrity and restorability are tested.

# 🗁 Install MongoDB Database Tools

`mongodump` and `mongorestore` are distributed through MongoDB Database Tools.

Check whether the tools are installed:

```bash
mongodump --version
mongorestore --version
```

If they are unavailable, install MongoDB Database Tools using the official installation instructions:

<https://www.mongodb.com/docs/database-tools/installation/>

On Ubuntu or Debian, download the package appropriate for your distribution and architecture from the MongoDB download center, then install the downloaded package:

```bash
sudo apt install ./mongodb-database-tools-*.deb
```

Verify the installation:

```bash
mongodump --version
mongorestore --version
```

# 🗁 Prepare MongoDB Connection Details

A local MongoDB instance commonly uses:

```text
mongodb://localhost:27017
```

A remote MongoDB instance may use:

```text
mongodb://username:password@hostname:27017/database
```

For a replica set:

```text
mongodb://username:password@host1:27017,host2:27017,host3:27017/database?replicaSet=rs0
```

For MongoDB Atlas:

```text
mongodb+srv://username:password@cluster.example.mongodb.net/database
```

Avoid placing production passwords directly in shell commands, scripts, or source control. Command-line arguments may be visible to other local processes or retained in shell history.

Use a protected configuration file, an approved secrets manager, or an interactive password prompt where supported.

# 🗁 Create a Backup Directory

Create a directory for MongoDB backup files:

```bash
sudo mkdir -p /var/backups/mongodb
```

Assign ownership to the account responsible for running backups:

```bash
sudo chown "$USER":"$(id -gn)" /var/backups/mongodb
```

Set restrictive permissions:

```bash
chmod 700 /var/backups/mongodb
```

Define a backup directory variable:

```bash
BACKUP_DIR="/var/backups/mongodb"
```

# 🗁 Back Up a Single Database

Use `mongodump` to create a logical backup of one database:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=application_db \
  --out="/var/backups/mongodb/backup-$(date +%F)"
```

The resulting directory structure looks like this:

```text
/var/backups/mongodb/
└── backup-2026-12-05/
    └── application_db/
        ├── users.bson
        ├── orders.bson
        ├── products.bson
        └── ...
```

Each BSON file contains documents from a collection. Metadata files preserve collection options and index definitions.

# 🗁 Back Up All Databases

To back up all databases accessible to the MongoDB account:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --out="/var/backups/mongodb/full-$(date +%F)"
```

The backup includes the databases and collections that the account is authorized to read.

System databases and deployment-specific metadata require special consideration. A logical dump is not automatically a complete replacement for a physical or deployment-aware backup.

# 🗁 Back Up a Specific Collection

To back up one collection:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=application_db \
  --collection=users \
  --out="/var/backups/mongodb/users-backup"
```

This creates a BSON file containing the selected collection.

# 🗁 Compress a Backup

MongoDB Database Tools support gzip compression during dumping:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=application_db \
  --gzip \
  --archive="/var/backups/mongodb/application-$(date +%F).archive.gz"
```

An archive is convenient because it stores the dump in one file rather than creating a directory containing separate BSON files.

To inspect the generated file:

```bash
ls -lh /var/backups/mongodb/
```

# 🗁 Create an Archive Backup

The `--archive` option creates a single archive file:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=application_db \
  --archive="/var/backups/mongodb/application-$(date +%F).archive"
```

To back up all accessible databases into one archive:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --archive="/var/backups/mongodb/full-$(date +%F).archive"
```

For compressed archives, combine `--archive` with `--gzip`.

# 🗁 Back Up a Replica Set

For replica-set deployments, use a connection string that identifies the replica set:

```bash
mongodump \
  --uri="mongodb://host1:27017,host2:27017,host3:27017/?replicaSet=rs0" \
  --db=application_db \
  --archive="/var/backups/mongodb/replica-backup.archive.gz" \
  --gzip
```

By default, `mongodump` reads from a suitable member selected by the connection configuration.

For a backup from a secondary member, use:

```bash
mongodump \
  --uri="mongodb://host1:27017,host2:27017,host3:27017/?replicaSet=rs0&readPreference=secondary" \
  --db=application_db \
  --archive="/var/backups/mongodb/secondary-backup.archive.gz" \
  --gzip
```

A secondary read can reduce backup workload on the primary, but it may contain replicated data that is behind the primary.

For deployments requiring a consistent backup across writes, evaluate `--oplog` and the deployment's write activity.

# 🗁 Create a Consistent Replica-Set Backup with Oplog

For a replica-set deployment, `mongodump --oplog` captures the oplog during a full dump so that changes occurring while the dump runs can be applied during restoration.

```bash
mongodump \
  --uri="mongodb://host1:27017,host2:27017,host3:27017/?replicaSet=rs0" \
  --oplog \
  --archive="/var/backups/mongodb/consistent-$(date +%F).archive.gz" \
  --gzip
```

The corresponding restore uses `--oplogReplay`:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --archive="/var/backups/mongodb/consistent-2026-12-05.archive.gz" \
  --gzip \
  --oplogReplay
```

Important considerations:

* `--oplog` is intended for replica-set deployments.
* It cannot be combined with a dump restricted to a single database or collection.
* The account must have the required permissions to read the databases and oplog.
* The oplog must retain the required operation history throughout the dump.
* A consistent backup must be restored using a compatible procedure.
* Do not treat a secondary read without oplog capture as an equivalent consistency guarantee.

Consult the MongoDB documentation for version-specific restrictions.

# 🗁 Back Up a MongoDB Atlas Cluster

For MongoDB Atlas, use the built-in backup functionality when available for the cluster tier and configuration.

Typical workflow:

1. Sign in to MongoDB Atlas.
2. Open the required project.
3. Select the database deployment.
4. Open the backup section.
5. Configure the backup policy.
6. Set the retention period.
7. Enable continuous backup or point-in-time recovery when supported and required.
8. Review backup status and restore procedures.

Atlas backup capabilities depend on the cluster configuration and subscription tier.

Official documentation:

<https://www.mongodb.com/docs/atlas/backup/>

For an additional logical backup, use `mongodump` with the Atlas connection string:

```bash
mongodump \
  --uri="$MONGODB_URI" \
  --db=application_db \
  --archive="/var/backups/mongodb/atlas-$(date +%F).archive.gz" \
  --gzip
```

Ensure that the database user has the necessary read privileges and that the current IP address is allowed by the Atlas network access configuration.

# 🗁 Create an Automated Backup Script

Create a script:

```bash
sudo nano /usr/local/bin/mongodb-backup.sh
```

Add the following content:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

BACKUP_DIR="/var/backups/mongodb"
DATE="$(date +%F_%H-%M-%S)"
ARCHIVE="$BACKUP_DIR/mongodb-$DATE.archive.gz"
LOG_FILE="/var/log/mongodb-backup.log"

# Load the MongoDB connection string from a protected file.
CONFIG_FILE="/etc/mongodb-backup.conf"

if [[ ! -r "$CONFIG_FILE" ]]; then
    echo "MongoDB backup configuration is missing or unreadable." >&2
    exit 1
fi

source "$CONFIG_FILE"

if [[ -z "${MONGODB_URI:-}" ]]; then
    echo "MONGODB_URI is not configured." >&2
    exit 1
fi

mkdir -p "$BACKUP_DIR"

log() {
    echo "[$(date '+%F %T')] $*" | tee -a "$LOG_FILE"
}

log "Starting MongoDB backup."

if mongodump \
    --uri="$MONGODB_URI" \
    --archive="$ARCHIVE" \
    --gzip \
    >>"$LOG_FILE" 2>&1
then
    log "Backup completed: $ARCHIVE"
else
    log "ERROR: MongoDB backup failed."
    rm -f "$ARCHIVE"
    exit 1
fi

if [[ ! -s "$ARCHIVE" ]]; then
    log "ERROR: Backup archive is missing or empty."
    exit 1
fi

log "Backup size: $(du -h "$ARCHIVE" | awk '{print $1}')"

# Remove backups older than 30 days.
find "$BACKUP_DIR" \
    -type f \
    -name 'mongodb-*.archive.gz' \
    -mtime +30 \
    -delete

log "Backup process finished."
```

The script:

* Uses a timestamped archive filename.
* Reads the connection string from a separate configuration file.
* Stops on command failures.
* Records backup activity in a log file.
* Checks that the generated archive exists and is not empty.
* Removes matching backups older than 30 days.

A non-empty archive is not proof of successful restoration. Perform periodic restore tests.

# 🗁 Configure Backup Credentials

Create the configuration file:

```bash
sudo nano /etc/mongodb-backup.conf
```

Add:

```bash
MONGODB_URI="mongodb://backup_user:YOUR_PASSWORD@localhost:27017/?authSource=admin"
```

Protect the file:

```bash
sudo chown root:root /etc/mongodb-backup.conf
sudo chmod 600 /etc/mongodb-backup.conf
```

The example script must run under an account that can read this configuration file.

For production, prefer a dedicated secrets manager or a protected credential mechanism. If credentials are placed in a URI, percent-encode reserved characters in usernames and passwords as required by MongoDB connection-string syntax.

# 🗁 Make the Backup Script Executable

Set executable permissions:

```bash
sudo chmod 750 /usr/local/bin/mongodb-backup.sh
```

Run it manually:

```bash
sudo /usr/local/bin/mongodb-backup.sh
```

Check the backup directory:

```bash
sudo ls -lh /var/backups/mongodb/
```

Review the log:

```bash
sudo tail -n 50 /var/log/mongodb-backup.log
```

# 🗁 Schedule Automatic Backups with Cron

Open the root user's crontab:

```bash
sudo crontab -e
```

Add a daily backup at 2:00 AM:

```cron
0 2 * * * /usr/local/bin/mongodb-backup.sh
```

For a backup every six hours:

```cron
0 */6 * * * /usr/local/bin/mongodb-backup.sh
```

Verify the scheduled entry:

```bash
sudo crontab -l
```

Cron runs with a limited environment. Use absolute paths, ensure the script has the correct permissions, and configure log rotation for long-running production systems.

# 🗁 Store Backups on a Remote Server

Local backups alone do not protect against disk failure, server compromise, or physical damage to the host.

Copy a backup to a remote server using SSH:

```bash
scp \
  /var/backups/mongodb/mongodb-2026-12-05_02-00-00.archive.gz \
  backup-user@backup-server:/srv/backups/mongodb/
```

For automated transfers, configure SSH key-based authentication and restrict the backup account to the required operations.

Alternatively, use `rsync`:

```bash
rsync -av \
  /var/backups/mongodb/ \
  backup-user@backup-server:/srv/backups/mongodb/
```

For cloud object storage, use an approved storage provider and its CLI or backup integration.

Remote backup storage should provide:

* Encryption in transit.
* Encryption at rest.
* Restricted access.
* Retention policies.
* Versioning or immutability where appropriate.
* Monitoring and transfer verification.

# 🗁 Verify Backup Archives

Check that the backup archive exists:

```bash
ls -lh /var/backups/mongodb/
```

Inspect the archive contents:

```bash
mongorestore \
  --archive="/var/backups/mongodb/mongodb-2026-12-05_02-00-00.archive.gz" \
  --gzip \
  --dryRun \
  --verbose
```

`--dryRun` can help inspect the archive without performing a restore, but it does not prove that the restored application will work correctly.

The strongest validation is a test restoration into an isolated MongoDB deployment, followed by collection counts, index checks, application-level tests, and data consistency checks.

# 🗁 Backup Best Practices

**Use a dedicated backup account**

Create a database account with only the privileges required for the chosen backup method.

**Encrypt backup files**

Use encrypted storage or encrypt archives before transferring them to external storage.

**Keep multiple backup copies**

Maintain independent copies across separate storage systems or failure domains.

**Follow the 3-2-1 backup principle**

* Keep at least three copies of important data.
* Store copies on at least two different storage types or systems.
* Keep at least one copy off-site.

**Monitor backup execution**

A scheduled job is not reliable merely because it exists. Monitor exit codes, archive creation, archive size, storage capacity, and backup age.

**Test restoration regularly**

A backup that has never been restored is an unverified recovery mechanism.

**Define retention policies**

Keep daily, weekly, and monthly backups according to business and compliance requirements.

**Protect backup credentials**

Never commit database credentials, SSH private keys, or cloud access keys to source control.

# 🗁 Common Backup Problems

| Problem | Possible cause | Solution |
|---|---|---|
| Authentication failed | Invalid credentials or authentication database | Check user credentials and `authSource` |
| Connection refused | MongoDB is unavailable or inaccessible | Check service status, port, and network access |
| Authorization error | Insufficient database privileges | Grant the required backup privileges |
| Disk full | Insufficient backup storage | Free space or use remote storage |
| Backup archive is empty | Dump failed or produced no data | Check command exit status and logs |
| Secondary is behind | Replication lag | Check replica-set health and backup consistency |
| Atlas connection failed | IP access or connection-string issue | Verify network access and credentials |
| Backup takes too long | Large data volume or limited resources | Review backup strategy and storage throughput |

# 🗁 Production Backup Checklist

* [ ] Identify all databases and collections that require protection.
* [ ] Select the appropriate logical or physical backup method.
* [ ] Define RPO and RTO requirements.
* [ ] Create a dedicated backup account.
* [ ] Store credentials securely.
* [ ] Configure automatic backup scheduling.
* [ ] Verify backup command exit status.
* [ ] Check archive size and integrity.
* [ ] Encrypt backup data.
* [ ] Transfer backups to remote storage.
* [ ] Configure retention and cleanup policies.
* [ ] Monitor backup failures and storage capacity.
* [ ] Perform periodic test restorations.
* [ ] Document the recovery procedure.
* [ ] Review the backup strategy after infrastructure or database changes.

# 🗁 Official Documentation

* MongoDB Database Tools: <https://www.mongodb.com/docs/database-tools/>
* `mongodump`: <https://www.mongodb.com/docs/database-tools/mongodump/>
* `mongorestore`: <https://www.mongodb.com/docs/database-tools/mongorestore/>
* MongoDB Backup Methods: <https://www.mongodb.com/docs/manual/core/backups/>
* MongoDB Atlas Backup: <https://www.mongodb.com/docs/atlas/backup/>
* MongoDB Security: <https://www.mongodb.com/docs/manual/security/>
