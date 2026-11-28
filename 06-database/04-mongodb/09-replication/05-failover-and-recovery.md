# MongoDB Failover and Recovery

Failover is the process of transferring the primary role to another eligible replica set member when the current primary becomes unavailable or steps down.

MongoDB replica sets use elections to maintain availability when members fail.

Recovery involves restoring normal replica set operation after a failure, including re-electing a primary, reconnecting members, catching up on replication, and performing initial synchronization when necessary.

Understanding failover and recovery is essential for building reliable MongoDB applications and production database infrastructure.

# 🗁 What Is Failover?

Failover occurs when the current primary cannot continue serving as the writable member.

Possible causes include:

* Hardware failure.
* Network interruption.
* Operating system crash.
* MongoDB process termination.
* Primary becoming unreachable.
* Administrative stepdown.
* Maintenance operations.

Consider a replica set with three data-bearing members:

```text
             Replica Set
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Primary Secondary Secondary
        Node A   Node B   Node C
```

If Node A becomes unavailable, the remaining eligible voting members can hold an election.

```text
       Before Failure

        Node A       Node B       Node C
        PRIMARY      SECONDARY    SECONDARY
           |
           X
       Node A fails

       After Election

        Node A       Node B       Node C
        DOWN         PRIMARY      SECONDARY
```

Node B becomes the new primary if it is eligible and receives sufficient votes.

# 🗁 How MongoDB Detects Failure

Replica set members continuously communicate through heartbeat messages.

Heartbeat communication allows members to monitor the availability and state of other members.

MongoDB uses this information to detect when a member becomes unreachable.

Important concepts:

* Heartbeats provide member health information.
* Members exchange replica set status information.
* A member that cannot communicate with another member may consider it unavailable.
* Network partitions can cause different members to have different views of replica set health.
* Failure detection does not immediately guarantee a successful election.

The default heartbeat interval is generally two seconds.

The default election timeout is generally ten seconds.

These values can be configured through replica set settings, but changing them requires careful consideration.

# 🗁 Replica Set Elections

An election determines which eligible replica set member becomes the new primary.

Elections are necessary when:

* The current primary becomes unavailable.
* The current primary steps down.
* Replica set configuration changes require an election.
* A member becomes eligible and an election is triggered under the applicable conditions.

### 🖆 Election Requirements

A candidate must satisfy the replica set's eligibility requirements.

Important factors include:

* The member must be eligible to become primary.
* Its priority must allow election.
* It must have sufficient replicated data to be considered eligible.
* It must be able to communicate with enough voting members to obtain a majority.

A voting majority is more than half of the configured voting members.

For example:

| Voting members | Majority required |
| ---: | ---: |
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 4 | 3 |
| 5 | 3 |
| 6 | 4 |
| 7 | 4 |

A replica set cannot elect a primary without a voting majority.

### 🖆 Election Process

A simplified election process:

```text
Primary becomes unavailable
          |
          v
Members detect failure
          |
          v
Eligible member initiates election
          |
          v
Voting members evaluate candidate
          |
          v
Candidate receives majority?
          |
      +---+---+
      |       |
     Yes      No
      |       |
      v       v
 New Primary  No Primary
      |
      v
Normal writes resume
```

Election timing depends on failure detection, network conditions, candidate eligibility, and voting-member availability.

# 🗁 Automatic Failover

MongoDB replica sets support automatic failover.

Applications should connect using a replica set connection string so the MongoDB driver can discover members and identify the current primary.

Example:

```text
mongodb://mongo1:27017,mongo2:27017,mongo3:27017/app?replicaSet=rs0
```

The driver can:

* Discover replica set members.
* Monitor member health.
* Detect primary changes.
* Update server selection.
* Route new writes to the current primary.

Avoid connecting applications directly to a single replica set member when automatic topology discovery is required.

### 🖆 Node.js Connection Example

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://mongo1:27017,mongo2:27017,mongo3:27017/app?replicaSet=rs0"
);

await client.connect();

const db = client.db("app");

const result = await db.collection("users").insertOne({
  name: "Alice",
  active: true
});

console.log(result.insertedId);
```

The driver discovers the current primary and routes the write accordingly.

Applications should still handle temporary network and server-selection errors during elections.

# 🗁 What Happens During Failover?

During a primary failure, the replica set temporarily operates without a writable primary.

Typical effects include:

* New writes cannot be accepted until a new primary is elected.
* Reads using `primary` may temporarily fail.
* Reads using eligible secondaries may continue.
* Existing connections can be interrupted.
* In-flight operations may return errors.
* The new primary begins accepting writes after election.

Applications should not assume every operation automatically succeeds after failover.

The driver may retry certain operations, depending on retryable-write support and operation eligibility.

# 🗁 Recovery After Primary Failure

When the failed primary becomes available again, it does not automatically reclaim the primary role.

It rejoins the replica set and determines whether its data is consistent with the current primary.

Consider:

```text
Before Failure:

Node A: PRIMARY
Node B: SECONDARY
Node C: SECONDARY

After Failover:

Node A: DOWN
Node B: PRIMARY
Node C: SECONDARY

After Node A Returns:

Node A: SECONDARY
Node B: PRIMARY
Node C: SECONDARY
```

The recovered member normally becomes a secondary and catches up with the current primary.

MongoDB uses replication and oplog history to bring the member up to date.

# 🗁 Oplog and Recovery

The oplog is a special capped collection that records operations used for replication.

It is stored in the `local` database:

```javascript
db.getSiblingDB("local").oplog.rs.find().sort({
  $natural: -1
}).limit(5);
```

The oplog is important during recovery because a returning secondary uses available oplog entries to catch up.

### 🖆 Oplog Window

The oplog window is the amount of time covered by the oplog's retained history.

For example:

```text
Current time:       14:00
Oldest oplog entry: 08:00

Oplog window:       6 hours
```

If a secondary is unavailable for two hours, it may be able to catch up using the retained oplog entries.

If it is unavailable for longer than the available oplog history, the required operations may no longer exist.

In that situation, the member may need initial synchronization.

Inspect oplog information:

```javascript
rs.printReplicationInfo();
```

This reports information about the oplog, including its configured size and time window.

### 🖆 Why Oplog Size Matters

An undersized oplog can cause recovery problems when members remain unavailable for extended periods.

Consider:

```text
Oplog Window:  2 hours
Member Offline: 5 hours
```

The member may no longer have access to all operations required to catch up.

Production environments should size the oplog according to:

* Write workload.
* Operation volume.
* Expected outage duration.
* Replication lag.
* Recovery requirements.

# 🗁 Initial Synchronization

Initial synchronization is the process of creating a new data-bearing replica set member's dataset from another member.

It is required when a member cannot recover using its available replication history or when it is first added to the replica set.

A simplified process:

```text
New Secondary
      |
      v
Select Sync Source
      |
      v
Copy Initial Dataset
      |
      v
Build Required Indexes
      |
      v
Apply Oplog Operations
      |
      v
Become Secondary
```

Initial synchronization can consume significant:

* Network bandwidth.
* Disk I/O.
* CPU resources.
* Storage capacity.

The exact synchronization procedure depends on MongoDB version and configuration.

Monitor member state and replication progress through:

```javascript
rs.status();
```

A member undergoing initial synchronization commonly appears in the `STARTUP2` state.

# 🗁 Rollback

Rollback is a process that can occur when a former primary contains writes that were not replicated to the new primary before the election.

After the former primary rejoins, MongoDB determines whether its divergent operations can be rolled back to match the current replica set history.

Example:

```text
Old Primary:
  Insert order-101
  Update user-25

Secondary:
  Has not received these operations

Old Primary fails

Secondary becomes new Primary

Old Primary returns
```

If the old primary's unreplicated operations conflict with the new primary's history, MongoDB may roll back those divergent operations.

Important considerations:

* Majority-committed writes are protected against ordinary replica set rollback.
* Writes acknowledged with weaker write concerns can be vulnerable to rollback.
* Rollback behavior depends on the point of divergence and available history.
* Applications should use appropriate write concern for important data.
* Rollback files and operational logs should be inspected during recovery.

Do not treat rollback as a normal data-recovery mechanism.

# 🗁 Write Concern and Failover Safety

Write concern determines the acknowledgment requirements for write operations.

It is particularly important during failover because a write acknowledged by only the primary might not have reached another voting member before the primary failed.

Example:

```javascript
db.orders.insertOne(
  {
    orderId: "ORD-1001",
    total: 500
  },
  {
    writeConcern: {
      w: "majority"
    }
  }
);
```

With `w: "majority"`, MongoDB waits for the write to be acknowledged by a calculated majority of voting data-bearing members.

The `majority` acknowledgment is an important durability guarantee, but its exact durability characteristics also depend on journaling and deployment configuration.

### 🖆 Comparing Write Concerns

| Write concern | Behavior |
| --- | --- |
| `w: 0` | Does not wait for acknowledgment |
| `w: 1` | Waits for acknowledgment from the primary |
| `w: "majority"` | Waits for acknowledgment from a voting majority of data-bearing members |

For important production data, majority write concern is commonly recommended.

# 🗁 Retryable Writes

Retryable writes allow supported write operations to be retried when certain transient network or server errors occur.

MongoDB drivers generally enable retryable writes by default when the deployment supports them.

Example connection string:

```text
mongodb://mongo1:27017,mongo2:27017,mongo3:27017/app?replicaSet=rs0&retryWrites=true&w=majority
```

Supported operations include many common single-document writes, such as:

* `insertOne()`
* `updateOne()`
* `replaceOne()`
* `deleteOne()`
* Certain supported bulk write operations.

Retryable writes use logical session and transaction-number information to help prevent a retry from applying the same write twice.

Important considerations:

* Not every write operation is retryable.
* Retryable writes do not eliminate all application-level retry requirements.
* Applications must still handle permanent errors.
* Retryable writes are not a substitute for application idempotency.
* A network timeout does not necessarily mean the write failed.

# 🗁 Handling Failover in Applications

Applications should be designed to tolerate temporary unavailability during elections.

Recommended practices:

* Use replica set connection strings.
* Configure appropriate server selection and connection timeouts.
* Enable retryable writes where supported.
* Use suitable write concern.
* Handle transient network errors.
* Make business operations idempotent where possible.
* Avoid assuming a timed-out operation was rolled back.
* Monitor replica set state and replication lag.

Example:

```javascript
import { MongoClient } from "mongodb";

const client = new MongoClient(
  "mongodb://mongo1:27017,mongo2:27017,mongo3:27017/app?replicaSet=rs0",
  {
    retryWrites: true,
    serverSelectionTimeoutMS: 5000,
    connectTimeoutMS: 10000
  }
);

async function createOrder(order) {
  const collection = client
    .db("app")
    .collection("orders");

  return collection.insertOne(order, {
    writeConcern: {
      w: "majority"
    }
  });
}
```

A production application should also implement appropriate error handling and observability around database operations.

# 🗁 Manual Primary Stepdown

An administrator can intentionally step down the current primary.

This is useful for:

* Maintenance.
* Testing automatic failover.
* Moving primary responsibilities to another member.
* Operational procedures.

Command:

```javascript
rs.stepDown();
```

The current primary steps down and triggers an election process.

You can specify a stepdown duration:

```javascript
rs.stepDown(60);
```

This requests a stepdown for 60 seconds.

During the stepdown period, the member cannot become primary.

Use this operation carefully and execute it from the primary.

# 🗁 Monitoring Failover and Recovery

MongoDB provides several commands for inspecting replica set health.

### 🖆 Replica Set Status

```javascript
rs.status();
```

Useful information includes:

* Current primary.
* Secondary members.
* Member health.
* Member states.
* Replication progress.
* Heartbeat information.

### 🖆 Replica Set Configuration

```javascript
rs.conf();
```

Inspect:

* Voting configuration.
* Member priority.
* Hidden-member settings.
* Delayed-member settings.
* Election-related configuration.

### 🖆 Replication Information

```javascript
rs.printReplicationInfo();
```

Inspect oplog size and retention window.

```javascript
rs.printSecondaryReplicationInfo();
```

Inspect secondary replication lag information.

### 🖆 Current Connection Information

```javascript
db.hello();
```

Inspect whether the connected member is currently writable and identify replica set topology information.

### 🖆 Monitoring Tools

Useful monitoring sources include:

* MongoDB logs.
* MongoDB Atlas monitoring.
* MongoDB monitoring integrations.
* Application error tracking.
* Infrastructure monitoring.
* Network monitoring.

Monitor primary changes, election frequency, replication lag, member health, and server-selection failures.

# 🗁 Failover Testing Lab

A local replica set provides a practical way to understand automatic failover.

Assume a replica set named `rs0` with three data-bearing members.

Connect to the primary:

```bash
mongosh "mongodb://localhost:27017/?replicaSet=rs0"
```

Inspect the current status:

```javascript
rs.status();
```

Check the primary:

```javascript
db.hello();
```

Insert a test document:

```javascript
db.failover_test.insertOne({
  message: "Before failover",
  createdAt: new Date()
});
```

Trigger a controlled stepdown:

```javascript
rs.stepDown(60);
```

Reconnect through the replica set connection string and inspect the new primary:

```javascript
db.hello();
```

Read the inserted document:

```javascript
db.failover_test.find();
```

Inspect the replica set again:

```javascript
rs.status();
```

Observe:

* Which member became primary.
* How long the election took.
* Whether existing connections were interrupted.
* Whether writes temporarily failed.
* How the former primary rejoined.

A local lab demonstrates election behavior, but it does not reproduce every production failure mode.

# 🗁 Failover vs Backup and Recovery

Failover and backup recovery solve different problems.

| Feature | Failover | Backup and recovery |
| --- | --- | --- |
| Primary goal | Maintain availability | Restore lost or damaged data |
| Typical trigger | Primary failure | Data loss or corruption |
| Main mechanism | Replica set election | Restore from backup |
| Recovery time | Usually shorter | Depends on backup and restore size |
| Handles accidental deletion | No, deletion can replicate | Yes, if backup predates deletion |
| Protects against disk failure | Through other data-bearing members | Through independent backups |
| Requires replica set | Yes | No |

Replication is not a backup.

If an application accidentally deletes a collection, the deletion can replicate to every secondary. Independent backups are needed to recover the earlier data.

# 🗁 Best Practices

* Use at least three data-bearing members when practical.
* Distribute members across independent failure domains.
* Configure majority write concern for important writes.
* Monitor oplog retention and replication lag.
* Use replica set connection strings in applications.
* Enable retryable writes where appropriate.
* Handle transient network and server-selection errors.
* Test failover procedures in a controlled environment.
* Maintain independent backups and regularly test restoration.
* Investigate repeated elections rather than treating them as normal.
* Keep MongoDB versions and configurations compatible across members.
* Document operational recovery procedures.

# 🗁 Common Mistakes

**Assuming failover is instantaneous**

Election and server selection take time. Applications can experience temporary write unavailability.

**Assuming the old primary automatically becomes primary again**

The recovered member normally rejoins as a secondary and catches up with the current primary.

**Assuming replication replaces backups**

Replication also copies accidental changes and deletions. Independent backups are necessary.

**Using weak write concern for critical data**

A write acknowledged only by the primary can be vulnerable if it has not replicated before a failure.

**Ignoring the oplog window**

A secondary that remains unavailable beyond the available oplog history may require initial synchronization.

**Assuming retries always make operations safe**

Applications still need to understand operation semantics, retryable-write support, and idempotency.

# 🗁 Hands-on Practice

* Create a three-member replica set.
* Insert test documents using majority write concern.
* Inspect the primary and secondary members.
* Trigger a controlled primary stepdown.
* Observe the election and identify the new primary.
* Reconnect using a replica set connection string.
* Stop and restart a secondary member.
* Observe how the secondary catches up.
* Inspect the oplog window.
* Simulate an extended secondary outage in a disposable environment.
* Investigate initial synchronization behavior.
* Study rollback scenarios using an isolated test deployment.
* Test application behavior during temporary primary unavailability.
* Compare retryable writes with application-level idempotency.
* Restore a backup independently of replica set failover.

# 🗁 Knowledge Check

* What is replica set failover?
* How do replica set members detect failures?
* What is the role of an election?
* Why does a replica set need a voting majority?
* What happens when the old primary returns?
* What is the purpose of the oplog?
* What is an oplog window?
* When does a member require initial synchronization?
* What is rollback?
* Why is majority write concern important during failover?
* What are retryable writes?
* Why is replication not a replacement for backups?
* How can an application remain resilient during primary elections?

# 🗁 Key Takeaways

* MongoDB uses elections to select a new primary when the current primary becomes unavailable.
* A voting majority is required to elect a primary.
* Drivers can discover primary changes through replica set connections.
* A recovered former primary normally rejoins as a secondary.
* Oplog history allows secondaries to catch up with replicated operations.
* Initial synchronization is required when available replication history is insufficient.
* Rollback can occur when a former primary contains unreplicated divergent writes.
* Majority write concern improves write durability across failover.
* Retryable writes help handle certain transient failures.
* Independent backups are essential for disaster recovery.

# 🗁 Further Reading

* [MongoDB Replica Set Elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/)
* [MongoDB Replication](https://www.mongodb.com/docs/manual/replication/)
* [MongoDB Oplog](https://www.mongodb.com/docs/manual/core/replica-set-oplog/)
* [MongoDB Initial Sync](https://www.mongodb.com/docs/manual/core/replica-set-sync/)
* [MongoDB Rollbacks](https://www.mongodb.com/docs/manual/core/replica-set-rollbacks/)
* [MongoDB Write Concern](https://www.mongodb.com/docs/manual/reference/write-concern/)
* [MongoDB Retryable Writes](https://www.mongodb.com/docs/manual/core/retryable-writes/)
