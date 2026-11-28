# Backup Basics

Database backup and recovery are essential parts of MongoDB administration. A database can experience hardware failures, accidental data deletion, software errors, security incidents, or infrastructure outages.

A **backup** is a recoverable copy of database data that can be used to restore information after data loss or corruption.

MongoDB provides several backup approaches, including logical backups, filesystem snapshots, managed cloud backups, and continuous backup solutions.

Understanding these approaches helps database administrators design reliable backup strategies and meet recovery requirements.

# 🗁 Why Database Backups Are Important

Backups protect databases against different types of failures.

Common scenarios include:

* Accidental deletion of collections or documents.
* Incorrect update operations.
* Application bugs that corrupt data.
* Hardware or storage failures.
* Database corruption.
* Ransomware and security incidents.
* Infrastructure failures.
* Human errors during database administration.
* Regional outages or disaster events.

Consider an application that stores customer orders:

```javascript
{
  _id: ObjectId("..."),
  orderId: 1001,
  customerId: 501,
  total: 250,
  status: "completed"
}
```

Suppose an administrator accidentally executes:

```javascript
db.orders.deleteMany({});
```

Every document in the collection is deleted.

Without a backup or another recovery mechanism, recovering the deleted information may be impossible.

With a valid backup, the database can be restored to a recoverable state.

# 🗁 Backup vs Replication

Backup and replication are related but solve different problems.

**Replication** maintains copies of database data across multiple MongoDB replica-set members.

**Backup** creates an independent recovery copy that can be used to restore data.

| Characteristic | Replication | Backup |
| --- | --- | --- |
| Primary purpose | Availability and redundancy | Data recovery |
| Data copies | Maintained across replica-set members | Stored in backup repositories or snapshots |
| Accidental deletion | Usually replicated | Can recover from an earlier backup |
| Hardware failure | Can support failover | Can restore data |
| Historical recovery | Limited by available history and oplog | Depends on backup retention and recovery design |
| Disaster recovery | Provides some protection | Provides independent recovery capability |

For example, if an administrator deletes a collection from the primary, the deletion is replicated to secondary members.

Replication does not automatically protect against logical mistakes.

A backup taken before the deletion can provide a recovery point.

**Best practice:** Use replication and backups together rather than treating one as a replacement for the other.

# 🗁 MongoDB Backup Methods

MongoDB supports several backup approaches.

| Method | Description | Typical Use |
| --- | --- | --- |
| Logical backup | Exports database objects and documents | Portable database backups |
| Filesystem snapshot | Captures database storage files | Infrastructure-level backups |
| Volume snapshot | Captures a storage volume at a point in time | Cloud and storage-based recovery |
| Managed backup | Uses a managed backup service | Automated operational backups |
| Continuous backup | Maintains recovery history for point-in-time restoration | Low data-loss recovery objectives |

The appropriate method depends on database size, deployment architecture, recovery requirements, and operational constraints.

# 🗁 Logical Backups

A logical backup stores database data in a logical representation rather than copying the underlying database storage files.

MongoDB provides the `mongodump` utility for creating logical backups.

Example:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --out=./backups
```

This creates a backup directory containing BSON data files and metadata.

Typical structure:

```text
backups/
└── shop/
    ├── orders.bson
    ├── orders.metadata.json
    ├── customers.bson
    ├── customers.metadata.json
    ├── products.bson
    └── products.metadata.json
```

Logical backups are useful because:

* They are portable across compatible MongoDB environments.
* Individual databases or collections can be selected.
* They can be restored using `mongorestore`.
* They do not require copying the entire underlying database storage directory.

However, logical backups can take considerable time for large databases because MongoDB must read and serialize documents and indexes' supporting metadata.

A logical dump should not be treated as an atomic snapshot of a changing database unless the backup procedure provides the necessary consistency guarantees.

# 🗁 Filesystem and Storage Snapshots

A filesystem snapshot captures database storage files at a particular point in time.

Snapshots are commonly provided by:

* Cloud block storage services.
* Enterprise storage systems.
* Filesystem snapshot technologies.
* Virtual machine storage platforms.

Example architecture:

```text
MongoDB Server
      |
      v
Database Storage
      |
      v
Storage Volume
      |
      v
Snapshot
      |
      v
Backup Repository
```

Snapshots can be faster than logical backups for large databases because they operate at the storage layer.

However, copying active MongoDB data files without an appropriate consistency procedure can produce an unusable backup.

For WiredTiger deployments, a storage snapshot must be coordinated with MongoDB's supported backup procedures.

Common approaches include:

* Taking snapshots of a properly configured filesystem or storage volume.
* Using supported filesystem snapshot procedures.
* Quiescing writes when required.
* Ensuring all required database files and journal files are captured consistently.
* Following MongoDB's guidance for replica-set and sharded deployments.

A snapshot of one volume may not be sufficient if database files, journal files, or related metadata reside on separate volumes.

# 🗁 Managed MongoDB Backups

Managed MongoDB platforms can provide automated backup capabilities.

For example, MongoDB Atlas offers backup functionality depending on the cluster tier and configuration.

Managed backup features may include:

* Scheduled snapshots.
* Backup retention.
* Continuous backup capabilities.
* Point-in-time restoration.
* Cloud storage integration.
* Backup monitoring.
* Automated recovery workflows.

Managed backups reduce operational effort, but administrators must still configure retention, permissions, recovery policies, and testing procedures.

For self-managed deployments, backup automation must be designed and operated by the database team.

# 🗁 Full Backups

A **full backup** captures the complete scope of data selected for a backup operation.

For example, a full backup of the `shop` database may include:

* Collections.
* Documents.
* Collection metadata.
* Index definitions.
* Relevant database metadata.

A logical full database backup:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --out=./backups/full
```

A full backup provides a complete baseline for restoring the selected database.

Its main advantages are:

* Straightforward restoration.
* A complete baseline.
* Easier backup management.
* Less dependency on previous backup files.

Its disadvantages include:

* Larger backup size.
* Longer execution time.
* Higher storage requirements.
* Potentially greater impact on database resources.

# 🗁 Incremental and Continuous Backups

An incremental backup captures changes made since an earlier backup.

This can reduce the amount of data that must be copied repeatedly.

A conceptual backup sequence:

```text
Sunday:
  Full Backup

Monday:
  Incremental Backup

Tuesday:
  Incremental Backup

Wednesday:
  Incremental Backup
```

To restore Wednesday's state, a recovery process may require the full baseline and the subsequent incremental changes.

MongoDB's logical `mongodump` utility is not a native incremental backup system.

For incremental or continuous recovery, MongoDB deployments commonly rely on:

* Managed backup services.
* Filesystem or storage snapshot strategies.
* Oplog-based recovery mechanisms.
* Continuous backup platforms.

The oplog records replica-set operations and can support recovery to a particular point in time when the required history is available.

# 🗁 Oplog and Point-in-Time Recovery

The **operation log (oplog)** is a capped collection maintained by replica-set members.

It records operations used to replicate changes from the primary to secondary members.

The oplog is stored in the `local` database.

Inspect the oplog:

```javascript
use local;

db.oplog.rs.find().sort({
  $natural: -1
}).limit(5);
```

A simplified oplog entry may look like:

```javascript
{
  ts: Timestamp(1795000000, 1),
  t: Long("1"),
  h: Long("123456789"),
  v: 2,
  op: "i",
  ns: "shop.orders",
  o: {
    _id: ObjectId("..."),
    orderId: 1001,
    status: "completed"
  }
}
```

The fields represent replication operation metadata and the operation itself.

Oplog entries can be used as part of a recovery process when a consistent baseline backup is available.

**Point-in-time recovery (PITR)** allows a database to be restored to a specific moment within the available recovery window.

Example:

```text
10:00 AM  Full Backup
10:15 AM  Order Inserted
10:30 AM  Customer Updated
10:45 AM  Incorrect Deletion
11:00 AM  Recovery Requested
```

If the backup and required operation history are available, the database can potentially be restored to a point before the incorrect deletion.

PITR capabilities depend on the backup system and the availability of the necessary oplog history.

# 🗁 Recovery Objectives: RPO and RTO

Backup strategies should be designed around two important recovery objectives.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

```text
RPO = 15 minutes
```

This means the recovery strategy should aim to limit data loss to no more than 15 minutes of changes.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore service after an incident.

For example:

```text
RTO = 2 hours
```

This means the recovery process should aim to restore service within two hours.

| Objective | Question |
| --- | --- |
| RPO | How much data can we afford to lose? |
| RTO | How quickly must the system recover? |

These objectives influence:

* Backup frequency.
* Backup technology.
* Storage architecture.
* Retention periods.
* Recovery automation.
* Disaster recovery infrastructure.

# 🗁 Backup Consistency

A backup must represent a recoverable and sufficiently consistent database state.

This becomes especially important when MongoDB is actively processing writes.

Consider:

```text
Application Writes
        |
        v
MongoDB Database
        |
        v
Backup Process
```

If documents change while a backup is running, the backup method must account for those changes.

For a standalone deployment, logical backup consistency needs to be considered when concurrent writes occur.

For replica sets, backup procedures must account for the selected member, replication state, and oplog history.

For sharded clusters, consistency is more complicated because data is distributed across multiple shards.

A valid backup strategy must consider:

* Concurrent writes.
* Replica-set consistency.
* Oplog availability.
* Cross-shard transactions.
* Config server metadata.
* Cluster-wide recovery coordination.

A backup that captures only some shards at unrelated points in time may not represent a consistent cluster-wide state.

# 🗁 Backing Up a Replica Set

A replica set contains multiple copies of database data.

This provides options for backup operations, but a secondary member is not automatically a complete backup solution.

A backup taken from a secondary may reduce the impact on the primary.

However, the secondary can be behind the primary because replication is asynchronous.

Important considerations include:

* Replication lag.
* Oplog retention.
* Write consistency.
* Backup method compatibility.
* Recovery requirements.

Check replica-set status:

```javascript
rs.status();
```

Inspect replication information:

```javascript
rs.printReplicationInfo();

rs.printSecondaryReplicationInfo();
```

A backup procedure must verify that the selected member and backup mechanism provide the required consistency guarantees.

# 🗁 Backing Up a Sharded Cluster

Backing up a sharded cluster requires coordination across its components.

A sharded cluster contains:

* Multiple shards.
* A config server replica set.
* One or more `mongos` routers.

The shards contain application data, while the config server replica set maintains cluster metadata.

A complete recovery strategy must account for both.

```text
              Sharded Cluster
                     |
         +-----------+-----------+
         |           |           |
         v           v           v
       Shard 1     Shard 2    Config Servers
         |           |           |
         v           v           v
       Backup      Backup      Backup
         |           |           |
         +-----------+-----------+
                     |
                     v
              Backup Repository
```

Important requirements include:

* Consistent backups across shards.
* Config server metadata protection.
* Oplog coverage when required.
* Coordinated recovery procedures.
* Backup retention.
* Restore testing.

Do not assume that running `mongodump` independently against every shard produces a consistent cluster-wide backup.

For production sharded clusters, use a supported backup solution and follow MongoDB's documented consistency and recovery procedures.

# 🗁 Backup Storage and Retention

Backups should be stored independently of the production database infrastructure.

If backups exist only on the same storage system as the database, a storage failure or security incident could destroy both.

Common storage destinations include:

* Dedicated backup servers.
* Network-attached storage.
* Object storage.
* Cloud backup repositories.
* Offline or immutable backup storage.

A retention policy determines how long backup copies are preserved.

Example:

| Backup Type | Retention |
| --- | --- |
| Daily backups | 14 days |
| Weekly backups | 8 weeks |
| Monthly backups | 12 months |
| Annual backups | According to organizational requirements |

A practical retention strategy should consider:

* Storage cost.
* Compliance requirements.
* Recovery objectives.
* Historical recovery needs.
* Security requirements.
* Backup expiration policies.

# 🗁 The 3-2-1 Backup Strategy

The **3-2-1 backup strategy** is a widely used data-protection principle.

It recommends maintaining:

* Three copies of important data.
* Two different storage types or media.
* One copy stored off-site.

Example:

```text
Copy 1:
  Production MongoDB

Copy 2:
  Local Backup Storage

Copy 3:
  Remote Object Storage
```

The strategy reduces the risk of losing all copies through a single failure.

Organizations can extend this approach with immutable backups and isolated recovery environments.

# 🗁 Backup Encryption and Security

Database backups contain sensitive application information.

They should receive security protections comparable to production database data.

Important practices include:

* Encrypt backups at rest.
* Use TLS when transferring backups.
* Restrict access to backup repositories.
* Protect encryption keys separately.
* Use dedicated backup credentials.
* Monitor backup access.
* Apply retention and deletion policies.
* Consider immutable backup storage.
* Test recovery permissions and procedures.

Avoid storing database passwords directly in scripts or exposing credentials in command history.

For example, MongoDB tools support authentication options such as:

```bash
mongodump \
  --uri="mongodb://backup-user@localhost:27017/shop?authSource=admin" \
  --out=./backups/shop
```

The password can be supplied through a secure credential mechanism rather than being embedded in the URI.

# 🗁 Backup Verification

A successful backup command does not automatically guarantee that the backup can be restored.

Backup verification should include:

* Checking the command's exit status.
* Confirming expected files exist.
* Checking backup size.
* Validating backup metadata.
* Verifying storage integrity.
* Restoring into an isolated environment.
* Running application-level validation.

Example file inspection:

```bash
find ./backups -type f -maxdepth 3
```

Check backup directory size:

```bash
du -sh ./backups
```

Check the previous command's exit status in Bash:

```bash
echo $?
```

A successful restore test is one of the strongest ways to verify a backup procedure.

# 🗁 Automating Backups

Production environments should use automated and monitored backup schedules.

A simple Linux cron entry can run a logical backup every day at 02:00:

```cron
0 2 * * * /usr/bin/mongodump --uri="$MONGODB_URI" --db=shop --out="/backups/shop-$(date +\%F)" >> /var/log/mongodb-backup.log 2>&1
```

This is a basic scheduling example, not a complete production backup system.

A production automation process should also:

* Check backup command exit codes.
* Prevent overlapping backup jobs.
* Manage retention.
* Upload backups to independent storage.
* Encrypt backup files.
* Generate success and failure notifications.
* Monitor available storage.
* Verify backup completeness.
* Test restoration periodically.

Do not silently ignore backup failures.

# 🗁 Common Backup Problems

| Problem | Possible Cause | Recommended Action |
| --- | --- | --- |
| Backup command fails | Authentication or connectivity error | Verify credentials and connection |
| Backup is incomplete | Interrupted backup process | Check exit status and logs |
| Restore fails | Incompatible versions or damaged files | Validate backup and compatibility |
| Backup storage is full | Poor retention management | Implement cleanup and capacity monitoring |
| Backup takes too long | Large database or slow storage | Evaluate snapshot or managed backup options |
| Data is missing after restore | Inconsistent backup or incomplete scope | Review backup consistency and scope |
| PITR is unavailable | Missing oplog history | Improve backup frequency and history retention |
| Cluster recovery fails | Missing config server or shard backups | Use a coordinated cluster recovery plan |

# 🗁 Practical Exercise

Create a logical backup of a MongoDB database.

Create a test database:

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
    total: 250
  },
  {
    orderId: 1002,
    customer: "Bob",
    total: 400
  }
]);
```

Create a backup directory:

```bash
mkdir -p ./backups
```

Run the backup:

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=shop \
  --out=./backups
```

Inspect the backup:

```bash
find ./backups -type f
```

Check the size:

```bash
du -sh ./backups
```

Now create a separate test environment and restore the backup there.

Verify:

* The database exists.
* Both collections exist.
* The documents are present.
* Indexes have been restored.
* The application can read the restored data.

**Additional challenges:**

* Automate a daily backup using cron.
* Implement a retention policy.
* Store a copy outside the database server.
* Encrypt backup files.
* Simulate accidental document deletion.
* Restore the database from the backup.
* Document the recovery procedure and estimated recovery time.

# 🗁 Knowledge Check

* What is a database backup?
* Why is replication not a replacement for backups?
* What is the difference between logical and physical backups?
* What does `mongodump` do?
* What is a full backup?
* What is the difference between incremental and continuous backups?
* What is the purpose of the oplog?
* What is point-in-time recovery?
* What is the difference between RPO and RTO?
* Why must backup consistency be considered?
* What additional components must be included in a sharded cluster recovery plan?
* What is the 3-2-1 backup strategy?
* Why should backups be stored independently of production infrastructure?
* Why is restore testing necessary?

# 🗁 Key Takeaways

* Backups protect MongoDB data against accidental deletion, corruption, hardware failures, and disasters.
* Replication improves availability but does not replace independent backups.
* Logical backups use tools such as `mongodump`.
* Filesystem and storage snapshots operate at the storage layer.
* Managed backup services can simplify backup automation and recovery.
* The oplog can support point-in-time recovery when the required history is available.
* RPO defines acceptable data loss, while RTO defines acceptable recovery time.
* Sharded clusters require coordinated backups of application data and cluster metadata.
* Backup files should be encrypted and stored independently.
* A backup is not fully trustworthy until restoration has been tested.

# 🗁 Further Reading

* [MongoDB Backup Methods](https://www.mongodb.com/docs/manual/core/backups/)
* [MongoDB Backup and Restore Tools](https://www.mongodb.com/docs/database-tools/)
* [mongodump](https://www.mongodb.com/docs/database-tools/mongodump/)
* [MongoDB Point-in-Time Backup](https://www.mongodb.com/docs/manual/tutorial/backup-with-filesystem-snapshots/)
* [Replica Set Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [MongoDB Atlas Backup](https://www.mongodb.com/docs/atlas/backup-restore-cluster/)
* [Sharded Cluster Backup and Restore](https://www.mongodb.com/docs/manual/tutorial/backup-sharded-cluster-with-database-dumps/)
