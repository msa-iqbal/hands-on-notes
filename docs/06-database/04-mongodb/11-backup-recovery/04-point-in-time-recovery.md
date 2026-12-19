# Point-in-Time Recovery (PITR)

Point-in-Time Recovery (PITR) is a database recovery technique that allows MongoDB to restore data to a specific moment in time.

Instead of recovering only the state captured by the latest full backup, PITR combines a baseline backup with recorded database operations to reconstruct a later state.

This is particularly useful when:

* A user accidentally deletes important documents.
* An application executes an incorrect update.
* A deployment introduces a data corruption bug.
* An administrator drops an important collection.
* A database needs to be recovered to a precise moment before an incident.

PITR helps reduce data loss by allowing recovery to a point much closer to the incident than the last full backup.

# 🗁 What Is Point-in-Time Recovery?

A normal backup captures database data at a particular time.

For example:

```text
Monday 02:00 AM
     |
     v
 Full Backup
     |
     |  Database operations continue
     |
     v
Tuesday 02:00 AM
```

If data is accidentally deleted on Tuesday at 01:45 AM, restoring Monday's backup alone loses all changes made after Monday's backup.

PITR uses additional operation history to replay changes and recover the database closer to Tuesday's incident.

```text
Monday 02:00 AM
     |
     v
 Full Backup
     |
     v
 Oplog Operations
     |
     v
 Tuesday 01:30 AM
     |
     v
 Target Recovery Time
```

The recovery process starts from a consistent baseline and applies operations up to the selected recovery point.

# 🗁 Understanding the MongoDB Oplog

The MongoDB oplog, short for operation log, is a special capped collection that records operations performed on a replica set's data.

It is stored in the `local` database:

```javascript
use local;

db.oplog.rs.find().sort({ $natural: -1 }).limit(5);
```

The oplog records operations such as:

* Document inserts.
* Document updates.
* Document deletes.
* Certain database and collection operations.

An oplog entry contains information such as:

* Operation timestamp.
* Operation type.
* Namespace.
* Operation details.
* Transaction-related metadata where applicable.

A simplified conceptual example:

```javascript
{
  ts: Timestamp(1795500000, 1),
  t: NumberLong(12),
  op: "i",
  ns: "shop.orders",
  o: {
    _id: 1001,
    total: 250
  }
}
```

This is an illustrative oplog entry, not a complete representation of every oplog format.

The `ts` field identifies the operation's position in the replication history.

MongoDB uses oplog entries to replicate changes from the primary to secondary members.

The same operation history is also an important building block for certain recovery workflows.

# 🗁 How Oplog-Based Recovery Works

A typical oplog-based recovery process involves:

* Taking a consistent baseline backup.
* Capturing the required oplog history.
* Restoring the baseline backup.
* Replaying eligible operations up to the desired recovery time.

Conceptually:

```text
         Baseline Backup
          02:00 AM
              |
              v
      Restore Database
              |
              v
       Oplog History
              |
       +------+------+
       |      |      |
       v      v      v
     03:00  04:00  05:00
       |      |      |
       +------+------+
              |
              v
      Target: 04:30 AM
              |
              v
       Recovered State
```

Operations after the target recovery point are not applied to the recovered state.

The exact process depends on the backup format and recovery tooling.

# 🗁 Oplog Retention Window

MongoDB maintains a limited amount of oplog history.

Because the oplog is a capped collection, older entries are eventually removed as new entries are written and the allocated space is reused.

The available history is called the **oplog window**.

For example:

```text
Oldest Available Entry       Newest Entry
       |                          |
       v                          v
  Monday 08:00 AM ---------- Tuesday 08:00 AM
```

If the oplog window covers only the last 24 hours, operations older than that may no longer be available.

This creates an important recovery constraint:

A backup can only be advanced to a target time when the required operation history is available.

Inspect oplog information:

```javascript
rs.printReplicationInfo();
```

Inspect the oldest and newest oplog timestamps:

```javascript
use local;

db.oplog.rs.find().sort({ $natural: 1 }).limit(1);

db.oplog.rs.find().sort({ $natural: -1 }).limit(1);
```

The actual retention period depends on oplog size, write volume, and deployment configuration.

# 🗁 Requirements for PITR

A reliable PITR implementation requires more than an ordinary database dump.

Typical requirements include:

* A consistent baseline backup.
* Continuous or sufficiently frequent oplog capture.
* A backup system that preserves the required history.
* Accurate timestamp tracking.
* Adequate backup storage and retention.
* A compatible MongoDB deployment and recovery toolchain.
* A tested recovery procedure.

For production environments, managed backup services or specialized backup systems are commonly used to automate continuous oplog capture and timestamp-based recovery.

# 🗁 mongodump and Oplog Capture

MongoDB Database Tools provide an option to capture oplog entries during a full replica-set dump.

Use `mongodump --oplog`:

```bash
mongodump \
  --uri="mongodb://mongo1:27017,mongo2:27017,mongo3:27017/?replicaSet=rs0" \
  --archive=./backup/full.archive.gz \
  --gzip \
  --oplog
```

This captures a full replica-set dump together with the oplog entries needed to account for writes occurring during the dump.

Important characteristics:

* `--oplog` is intended for full replica-set dumps.
* It cannot be combined with `--db` or `--collection`.
* It captures the oplog range associated with the dump operation.
* It does not create an unlimited historical oplog archive.
* A single dump with `--oplog` does not provide arbitrary point-in-time recovery across later hours or days.

This distinction matters:

**Oplog capture during a dump** provides consistency for that dump.

**Continuous oplog archiving** preserves operation history over time and enables recovery to later points within the retained history.

# 🗁 Restoring a Dump with Oplog Replay

A dump created with `--oplog` can be restored with `--oplogReplay`.

Example:

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --archive=./backup/full.archive.gz \
  --gzip \
  --oplogReplay
```

This restores the baseline data and replays the captured oplog operations.

It is important to understand that this restores the dump to the end of its captured oplog range.

It does not independently select an arbitrary historical recovery timestamp.

For timestamp-based recovery, the recovery system must have the necessary oplog history and support stopping replay at the requested time.

# 🗁 Selecting a Recovery Timestamp

A PITR system needs to identify the exact point to recover.

MongoDB operation timestamps use BSON `Timestamp` values.

An example timestamp:

```javascript
Timestamp(1795500000, 1)
```

A BSON timestamp consists of:

* A seconds component.
* An ordinal increment component.

The increment distinguishes operations associated with the same second.

Do not treat a BSON timestamp as an ordinary JavaScript date or assume that a Unix timestamp alone uniquely identifies an oplog position.

When a recovery system offers timestamp-based recovery, use the timestamp format and precision required by that system.

A recovery timestamp should be selected with consideration for:

* The time of the incident.
* The time when the bad operation occurred.
* The last known-good application state.
* The available oplog range.
* The consistency of the backup chain.

For example:

```text
02:00 AM  Baseline backup
03:00 AM  Normal application activity
04:00 AM  Incorrect update
04:15 AM  Incident detected
04:20 AM  Last known-good recovery target
```

The recovery target should be before the incorrect update, not simply the time the incident was discovered.

# 🗁 Managed PITR Solutions

For production MongoDB deployments, continuous backup and PITR are commonly provided by managed services.

Examples include:

* MongoDB Atlas Cloud Backup.
* MongoDB Atlas continuous cloud backup.
* Enterprise backup solutions.
* Compatible third-party MongoDB backup platforms.

These systems may provide:

* Automated snapshots.
* Continuous oplog capture.
* Retention policies.
* Timestamp-based restore selection.
* Restoring into a separate deployment.
* Recovery monitoring.

The exact features depend on the service, deployment type, subscription, and MongoDB version.

For managed backup systems, follow the provider's documented recovery workflow rather than assuming that `mongorestore --oplogReplay` alone provides full PITR.

# 🗁 PITR Recovery Workflow

A practical recovery workflow should separate the recovery environment from the affected production deployment.

**Identify the incident**

Determine:

* What operation caused the problem?
* Which database and collections were affected?
* When did the incorrect operation occur?
* What is the last known-good recovery point?

**Choose the recovery target**

Select a timestamp before the damaging operation.

**Prepare the recovery environment**

Provision a separate MongoDB deployment with compatible configuration and sufficient capacity.

**Restore the baseline**

Restore the backup closest to the desired recovery point that is compatible with the available operation history.

**Replay operations**

Apply the archived oplog entries up to the selected recovery timestamp using the supported recovery system.

**Verify the recovered data**

Check:

* Document counts.
* Important records.
* Indexes.
* Collection options.
* Application-level consistency.

**Recover production data**

Depending on the incident, either switch application traffic to the recovered deployment or selectively migrate recovered documents into the production database.

Avoid overwriting a production deployment before verifying the recovered state.

# 🗁 PITR vs Traditional Backup

| Feature | Traditional Backup | Point-in-Time Recovery |
| --- | --- | --- |
| Recovery target | Backup timestamp | Selected point within retained history |
| Data loss | Changes after backup may be lost | Can reduce loss significantly |
| Required data | Backup files | Baseline plus operation history |
| Recovery complexity | Generally simpler | More complex |
| Storage requirements | Backup storage | Backup plus oplog history |
| Automation | Optional | Usually automated in production |
| Recovery precision | Backup-level | Timestamp-level, within supported precision |

PITR does not replace traditional backups.

It extends a backup strategy with more granular recovery capabilities.

# 🗁 PITR vs Replication

Replication and PITR solve different problems.

| Feature | Replication | PITR |
| --- | --- | --- |
| Primary purpose | Availability and redundancy | Historical recovery |
| Data propagation | Ongoing | During recovery |
| Accidental deletion | Usually replicated | Can recover before deletion |
| Hardware failure | Helps maintain availability | Helps restore historical data |
| Historical versions | Not generally retained as snapshots | Available within retained recovery history |
| Recovery target | Current replicated state | Selected historical state |

An accidental deletion on the primary is normally replicated to secondaries.

PITR can recover a state from before the deletion, provided the required backup and operation history are available.

# 🗁 Recovery Point Objective and Recovery Time Objective

PITR is closely related to two disaster-recovery measurements.

**Recovery Point Objective (RPO)**

RPO defines the maximum acceptable amount of data loss measured in time.

For example:

```text
RPO = 5 minutes
```

This means the recovery strategy aims to limit data loss to approximately five minutes or less.

**Recovery Time Objective (RTO)**

RTO defines the maximum acceptable time required to restore service.

For example:

```text
RTO = 30 minutes
```

This means the service should be restored within thirty minutes of the incident.

A backup strategy should be designed around realistic RPO and RTO targets.

More frequent backup capture, continuous oplog archiving, and preplanned recovery infrastructure can improve recovery objectives, but they also increase cost and operational complexity.

# 🗁 Common PITR Problems

| Problem | Possible Cause | Solution |
| --- | --- | --- |
| Required timestamp unavailable | Oplog history expired | Increase retention and archive oplog continuously |
| Backup cannot be restored | Incomplete or corrupted backup | Verify backups and perform regular restore tests |
| Recovered data contains incorrect changes | Wrong recovery timestamp | Identify the damaging operation and select an earlier target |
| Oplog replay fails | Incompatible or incomplete oplog history | Validate the backup chain and replay requirements |
| Recovery takes too long | Large dataset or insufficient resources | Optimize backup strategy and recovery infrastructure |
| Application data is inconsistent | Recovery was not coordinated across related systems | Plan application-level consistency and recovery |
| Insufficient disk space | Backup and replay require more capacity | Estimate recovery storage before starting |
| Production remains unavailable | Recovery infrastructure was not prepared | Establish a tested failover and restoration procedure |

# 🗁 Practical Exercise

Build a small replica-set environment for learning.

**Create a replica set**

Configure a local MongoDB replica set and verify its status:

```javascript
rs.status();
```

**Create sample data**

```javascript
use shop;

db.orders.insertMany([
  {
    orderId: 1001,
    status: "pending",
    total: 250
  },
  {
    orderId: 1002,
    status: "completed",
    total: 400
  }
]);
```

**Create a full backup with oplog capture**

```bash
mongodump \
  --uri="mongodb://localhost:27017/?replicaSet=rs0" \
  --archive=./backup/shop.archive.gz \
  --gzip \
  --oplog
```

**Perform a damaging operation**

```javascript
use shop;

db.orders.deleteMany({});
```

**Restore into a separate test deployment**

```bash
mongorestore \
  --uri="mongodb://localhost:27018" \
  --archive=./backup/shop.archive.gz \
  --gzip \
  --oplogReplay
```

**Verify the recovered data**

```javascript
use shop;

db.orders.find();

db.orders.countDocuments();
```

The restored deployment should contain the data represented by the original dump and its captured oplog range.

**Additional challenges:**

* Inspect the replica-set oplog.
* Compare oplog timestamps.
* Measure the available oplog window.
* Perform multiple backups at different times.
* Research continuous oplog archiving.
* Compare managed PITR workflows.
* Document a recovery target selection procedure.
* Design an RPO and RTO strategy for a production application.

This exercise demonstrates oplog-based backup and replay. It does not implement continuous timestamp-selectable PITR by itself.

# 🗁 Knowledge Check

* What is Point-in-Time Recovery?
* What is the MongoDB oplog?
* Where is the oplog stored?
* Why does MongoDB maintain an oplog?
* What is an oplog window?
* Why can oplog history expire?
* What is the difference between `--oplog` and `--oplogReplay`?
* Why does a single `mongodump --oplog` not provide arbitrary historical PITR?
* What is required for continuous point-in-time recovery?
* Why should recovery happen in a separate environment first?
* What is the difference between PITR and replication?
* How does PITR help recover from accidental deletion?
* What is RPO?
* What is RTO?
* Why should recovery procedures be tested regularly?

# 🗁 Key Takeaways

* PITR restores MongoDB data to a selected point within available recovery history.
* The oplog records replica-set operations and provides the foundation for oplog-based recovery.
* Oplog retention determines how far back the available operation history extends.
* A baseline backup is combined with the necessary operation history.
* `mongodump --oplog` captures oplog entries associated with a full replica-set dump.
* `mongorestore --oplogReplay` replays captured operations but does not independently provide arbitrary timestamp selection.
* Continuous oplog archiving or a managed backup solution is needed for ongoing timestamp-based recovery.
* Recovery should be tested in an isolated environment before production changes.
* RPO and RTO help define the required backup and recovery strategy.

# 🗁 Further Reading

* [MongoDB Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [MongoDB Backup Methods](https://www.mongodb.com/docs/manual/core/backups/)
* [mongodump Reference](https://www.mongodb.com/docs/database-tools/mongodump/)
* [mongorestore Reference](https://www.mongodb.com/docs/database-tools/mongorestore/)
* [MongoDB Atlas Backup and Restore](https://www.mongodb.com/docs/atlas/backup-restore-cluster/)
* [MongoDB Atlas Continuous Cloud Backup](https://www.mongodb.com/docs/atlas/backup/cloud-backup/)
