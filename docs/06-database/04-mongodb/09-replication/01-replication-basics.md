# MongoDB Replication Basics

MongoDB replication is the process of maintaining multiple copies of the same data across different MongoDB server instances.

It provides high availability, fault tolerance, and data redundancy.

MongoDB implements replication through a structure called a **replica set**.

A replica set consists of multiple MongoDB instances that maintain the same dataset. One member acts as the primary, while other members act as secondaries.

If the primary becomes unavailable, eligible secondary members can participate in an election to select a new primary.

Replication is an essential part of designing reliable MongoDB deployments.

# 🗁 What Is Database Replication?

Database replication means copying and maintaining data across multiple database servers.

Instead of depending on a single database server, replication distributes copies of data across multiple instances.

Consider a database with three servers:

```text
          Application
               |
               v
        MongoDB Replica Set
               |
       +-------+-------+
       |       |       |
       v       v       v
    Server 1 Server 2 Server 3
    Primary  Secondary Secondary
```

The primary accepts normal writes.

Secondary members replicate changes from the primary and maintain copies of its data.

If the primary fails, an election can select an eligible secondary as the new primary.

# 🗁 Why Replication Is Important

A single database server creates a single point of failure.

If that server becomes unavailable, applications may lose access to the database.

Replication reduces this risk by maintaining multiple copies of the dataset.

Major benefits include:

**High Availability**

Applications can continue operating after an eligible replica set member is elected primary.

**Fault Tolerance**

The database can tolerate certain server failures without losing availability.

**Data Redundancy**

Multiple members maintain copies of the database.

**Automatic Failover**

The replica set can elect a new primary when the existing primary becomes unavailable.

**Read Scaling**

Secondary members can serve eligible read operations when applications use appropriate read preferences.

**Maintenance Flexibility**

Members can be maintained individually while the remaining replica set continues operating, provided voting and availability requirements are maintained.

# 🗁 What Is a Replica Set?

A replica set is a group of MongoDB processes that maintain the same dataset.

A typical replica set contains:

* One primary member.
* Multiple secondary members.
* Optionally, an arbiter.

Example:

```text
             Replica Set
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Primary Secondary Secondary
          |       ^       ^
          |       |       |
          +-------+-------+
           Replication
```

The primary receives writes and records changes in its operation log.

Secondary members replicate those changes and apply them to their own datasets.

A replica set provides the foundation for MongoDB's automatic failover mechanism.

# 🗁 Primary Member

The primary is the replica set member responsible for accepting normal write operations.

Applications generally send write requests to the primary.

Example:

```javascript
db.users.insertOne({
  name: "Alex",
  email: "alex@example.com"
});
```

The primary:

* Accepts writes.
* Records changes in the oplog.
* Participates in replica set heartbeats.
* Coordinates replication through its oplog.
* Can be replaced through an election if it becomes unavailable.

A replica set normally has only one primary at a time.

# 🗁 Secondary Members

Secondary members replicate data from the primary.

They continuously retrieve and apply eligible operations from the primary's oplog.

Example:

```text
Primary
   |
   | Oplog Entries
   |
   +----------+
   |          |
   v          v
Secondary  Secondary
```

Secondary members can:

* Maintain replicated copies of data.
* Participate in elections when eligible.
* Provide reads when the application's read preference allows it.
* Support certain backup and reporting workloads.

Secondary members do not accept ordinary writes directly.

They can have different replication lag depending on network conditions, workload, and server performance.

# 🗁 Arbiter Member

An arbiter is a replica set member that participates in elections but does not maintain a copy of the dataset.

Its primary responsibility is to contribute a vote.

Example:

```text
Replica Set
     |
  +--+--+
  |  |  |
  v  v  v
  P  S  A

P = Primary
S = Secondary
A = Arbiter
```

An arbiter does not:

* Store the replicated dataset.
* Become primary.
* Replicate application data.
* Serve normal application reads.

Arbiters are generally unnecessary in well-designed production deployments because they do not provide data redundancy.

A three-data-bearing-member replica set is usually preferable to a two-data-bearing-member replica set with an arbiter.

# 🗁 How Replication Works

MongoDB replication is based on the operation log, commonly called the **oplog**.

The oplog records data-modification operations performed on the primary.

Secondary members retrieve and apply these operations to maintain their copies of the dataset.

The general replication process is:

* An application sends a write to the primary.
* The primary applies the write.
* The primary records the operation in its oplog.
* Secondary members retrieve oplog entries.
* Secondary members apply the operations.
* Their datasets gradually converge with the primary's dataset.

Conceptual workflow:

```text
Application
     |
     v
Primary
     |
     +------> Apply Write
     |
     +------> Record in Oplog
                    |
              +-----+-----+
              |           |
              v           v
          Secondary   Secondary
              |           |
              v           v
          Apply Oplog  Apply Oplog
```

Replication is generally asynchronous.

Therefore, a secondary may temporarily contain older data than the primary.

# 🗁 Understanding the Oplog

The oplog is a special capped collection named `local.oplog.rs` on replica set members.

It stores a rolling history of replication operations.

Example structure of an oplog entry:

```javascript
{
  ts: Timestamp(...),
  t: NumberLong(...),
  h: NumberLong(...),
  v: 2,
  op: "i",
  ns: "shop.products",
  o: {
    _id: "product-001",
    name: "Laptop",
    price: 1200
  }
}
```

Important fields include:

| Field | Meaning |
| --- | --- |
| `ts` | Operation timestamp |
| `t` | Election term |
| `h` | Operation hash |
| `v` | Oplog version |
| `op` | Operation type |
| `ns` | Namespace |
| `o` | Operation object |

Common operation types include:

| Operation | Meaning |
| --- | --- |
| `i` | Insert |
| `u` | Update |
| `d` | Delete |
| `c` | Command |
| `n` | No-op |

Oplog entries are internal replication records.

Applications should use normal database collections and APIs rather than depending on the internal oplog format.

# 🗁 Oplog Replication Process

Secondary members continuously retrieve operations from the primary's oplog.

The process involves several stages:

**Fetch**

The secondary retrieves available oplog entries.

**Apply**

The secondary applies the retrieved operations to its local dataset.

**Progress Tracking**

The member tracks its replication progress using operation timestamps and related metadata.

**Synchronization**

The secondary continues fetching and applying new operations.

This process is commonly called replication synchronization.

MongoDB uses internal replication mechanisms to coordinate these activities.

# 🗁 Asynchronous Replication

MongoDB replication is generally asynchronous.

This means a primary does not normally wait for every secondary to apply each write before returning a successful response.

Example:

```text
Application
     |
     v
Primary
     |
     +------ Write Applied
     |
     +------ Write Acknowledged
     |
     v
Secondaries
     |
     +------ Apply Later
```

This improves write availability and reduces the latency associated with waiting for every secondary.

However, asynchronous replication introduces the possibility of replication lag.

A secondary may temporarily return older data than the primary.

The write concern determines how much acknowledgment the application requires before a write is considered successful.

# 🗁 Replication Lag

Replication lag is the delay between an operation being applied on the primary and becoming visible on a secondary.

Example:

```text
Primary:
10:00:00  Insert User
          |
          |
          v
Secondary:
10:00:03  Apply Insert
```

In this example, the secondary has approximately three seconds of replication delay.

Replication lag can be caused by:

* High write workloads.
* Network latency.
* Slow secondary storage.
* CPU or memory pressure.
* Large replication batches.
* Long-running operations.
* Secondary maintenance.
* Initial synchronization.

Replication lag matters when applications read from secondary members.

A secondary read may return stale data.

# 🗁 Replication and Write Concern

Write concern controls the acknowledgment required for a write operation.

For example:

```javascript
db.orders.insertOne(
  {
    orderId: "order-001",
    status: "created"
  },
  {
    writeConcern: {
      w: "majority"
    }
  }
);
```

The `w: "majority"` setting requests acknowledgment from a majority of voting members according to the replica set's write concern rules.

Common write concern settings:

| Setting | Meaning |
| --- | --- |
| `w: 0` | Do not wait for acknowledgment |
| `w: 1` | Wait for acknowledgment from the primary |
| `w: "majority"` | Wait for acknowledgment from a calculated majority of voting members |
| `j: true` | Request acknowledgment after the write is committed to the journal, subject to storage-engine behavior |
| `wtimeout` | Limit how long the operation waits for the requested write concern |

A write concern timeout does not necessarily mean that the write was rolled back.

The write may have been applied even if the requested acknowledgment was not received in time.

# 🗁 Majority Acknowledgment

A majority is more than half of the voting members.

For example:

| Voting Members | Majority |
| --- | ---: |
| 1 | 1 |
| 2 | 2 |
| 3 | 2 |
| 4 | 3 |
| 5 | 3 |

In a three-member voting replica set, a majority requires two votes.

Majority write concern helps provide stronger durability and consistency guarantees.

It does not mean every secondary must have applied the operation before the write is acknowledged.

# 🗁 Replication and Read Preference

Read preference determines which replica set members can serve read operations.

Common modes include:

| Read Preference | Behavior |
| --- | --- |
| `primary` | Reads only from the primary |
| `primaryPreferred` | Prefer primary, use secondary when necessary |
| `secondary` | Read from eligible secondaries |
| `secondaryPreferred` | Prefer secondaries, use primary when necessary |
| `nearest` | Select an eligible member with low network latency |

Example:

```javascript
db.products.find({
  category: "electronics"
}).readPref("secondary");
```

Reading from secondaries can distribute read workloads.

However, secondary reads may return stale data because replication is asynchronous.

Read preference does not determine write acknowledgment. That is controlled by write concern.

# 🗁 Replication and Data Consistency

Replication maintains copies of data across replica set members.

However, all members do not necessarily have identical data at every instant.

Consistency depends on:

* Write concern.
* Read concern.
* Read preference.
* Replication progress.
* Failover behavior.
* Application requirements.

For example, an application may write an order to the primary and immediately read from a secondary.

If the secondary has not applied the write, the application may not see the newly created order.

For read-your-writes behavior, the application can use the primary or an appropriate session with causal consistency and the required read and write concerns.

# 🗁 Initial Synchronization

When a new member joins a replica set, it must obtain the existing dataset before it can fully participate in normal replication.

This process is called initial synchronization.

The general process includes:

* Selecting a suitable synchronization source.
* Copying databases and collections.
* Building required indexes.
* Fetching and applying oplog entries generated during synchronization.
* Catching up with the replica set's current replication position.

Initial synchronization can take considerable time for large datasets.

The process depends on network bandwidth, disk performance, source workload, and dataset size.

# 🗁 Replication and Failover

Failover occurs when the current primary becomes unavailable or steps down.

Eligible replica set members detect the problem through heartbeat communication.

An election is then conducted to select a new primary.

Conceptual example:

```text
Before Failure:

Primary A
   |
   +------ Secondary B
   |
   +------ Secondary C

After Primary Failure:

Primary A  X

Secondary B
   |
   +------ Election

New Primary B
   |
   +------ Secondary C
```

During the election, the replica set may temporarily have no primary.

Applications with retryable operations and appropriate connection configuration can recover automatically after a new primary is elected.

# 🗁 Replication Does Not Replace Backups

Replication and backup solve different problems.

Replication maintains copies of current database state.

Backups preserve recoverable historical data.

Consider an accidental deletion:

```javascript
db.users.deleteMany({});
```

If the operation is successfully replicated, secondary members also apply the deletion.

Replication does not protect against this logical mistake.

A backup or point-in-time recovery strategy is needed to recover the deleted information.

| Feature | Replication | Backup |
| --- | --- | --- |
| Main purpose | Availability and redundancy | Recovery |
| Maintains current data copies | Yes | Not necessarily |
| Protects against server failure | Yes, within deployment guarantees | Helps restore |
| Protects against accidental deletion | No | Yes, if a suitable recovery point exists |
| Supports automatic failover | Yes | No |
| Preserves historical versions | No, not by itself | Depends on backup strategy |

A production database should have both replication and an independent backup strategy.

# 🗁 Common Replication Topologies

MongoDB replica sets can use different member configurations.

**Three-Member Replica Set**

```text
       Primary
          |
     +----+----+
     |         |
     v         v
 Secondary  Secondary
```

This is a common production topology.

It provides three data-bearing members and can tolerate one member failure while maintaining a voting majority, assuming the remaining members are healthy and eligible.

**Primary with Two Arbiters or Secondary Configurations**

Arbiters can contribute votes without storing data, but they do not improve data redundancy.

A configuration with two data-bearing members and one arbiter can be useful in specific circumstances, but it has different data redundancy characteristics from three data-bearing members.

**Geographically Distributed Replica Set**

```text
Region A
  |
  Primary
  |
Region B
  |
  Secondary
  |
Region C
  |
  Secondary
```

Geographic distribution can improve disaster resilience, but network latency and election design must be considered carefully.

# 🗁 Replica Set Configuration Basics

MongoDB replica sets are configured using replica set configuration documents.

Example:

```javascript
{
  _id: "rs0",
  members: [
    {
      _id: 0,
      host: "mongo1.example.com:27017"
    },
    {
      _id: 1,
      host: "mongo2.example.com:27017"
    },
    {
      _id: 2,
      host: "mongo3.example.com:27017"
    }
  ]
}
```

Important configuration fields include:

| Field | Purpose |
| --- | --- |
| `_id` | Replica set name |
| `members` | Defines replica set members |
| `members._id` | Unique member identifier |
| `members.host` | Member hostname and port |
| `members.priority` | Influences election eligibility and preference |
| `members.votes` | Determines voting participation |
| `members.arbiterOnly` | Configures an arbiter |
| `members.hidden` | Prevents a member from being advertised through normal discovery behavior |

The complete configuration supports additional settings for member behavior, replication, and elections.

# 🗁 Checking Replica Set Status

MongoDB provides commands for monitoring replica set state.

Check the current replica set status:

```javascript
rs.status();
```

Check the replica set configuration:

```javascript
rs.conf();
```

Check the current primary:

```javascript
db.hello().primary;
```

Check the current member's role:

```javascript
db.hello().isWritablePrimary;
```

Check replication information:

```javascript
rs.printReplicationInfo();
```

Check secondary replication status:

```javascript
rs.printSecondaryReplicationInfo();
```

These commands are useful for understanding replica set health and replication progress.

# 🗁 Replication Limitations

Replication improves availability but introduces operational complexity.

Important considerations include:

* Replication is generally asynchronous.
* Secondary members can lag behind the primary.
* Elections can temporarily interrupt write availability.
* Replication does not protect against logical data corruption.
* Initial synchronization can consume significant resources.
* Network partitions can affect quorum and availability.
* Additional members increase infrastructure costs.
* Secondary reads may return stale data.
* Oplog history is finite and must be monitored.
* Backups remain necessary.

Replication should be designed around application availability and durability requirements.

# 🗁 Replication Best Practices

**Use Multiple Data-Bearing Members**

A three-member replica set with three data-bearing members is a common production design.

**Deploy Members Independently**

Place members on separate machines or failure domains where practical.

**Monitor Replication Lag**

Investigate members that fall significantly behind the primary.

**Use Appropriate Write Concern**

Choose write concern based on the required durability guarantees.

**Use Read Preference Carefully**

Do not use secondary reads for workflows that require immediately current data unless the consistency requirements are otherwise satisfied.

**Monitor Oplog Window**

Ensure the oplog retains enough history for members to catch up after temporary outages.

**Configure Backups Separately**

Replication does not replace backup and recovery procedures.

**Monitor Replica Set Health**

Track member states, elections, heartbeats, replication lag, and storage usage.

**Protect Replica Set Communication**

Use authentication, network restrictions, and TLS where appropriate.

**Test Failover Procedures**

Understand how applications behave when the primary changes.

# 🗁 Practical Exercises

**Exercise: Understand Replica Set Architecture**

* Draw a three-member replica set.
* Identify the primary and secondary members.
* Explain how the oplog is used.
* Describe what happens when the primary fails.

**Exercise: Inspect Replica Set Status**

Run:

```javascript
rs.status();
```

Identify:

* Current primary.
* Secondary members.
* Member states.
* Replication progress.
* Heartbeat information.

**Exercise: Inspect the Oplog**

On a replica set member, inspect the local database:

```javascript
use local;

db.oplog.rs.find().sort({
  $natural: -1
}).limit(10);
```

Identify operation timestamps, namespaces, and operation types.

**Exercise: Compare Read Preferences**

Execute queries using:

```javascript
db.products.find().readPref("primary");
```

```javascript
db.products.find().readPref("secondary");
```

Observe how read preferences influence member selection.

**Exercise: Test Write Concern**

Insert documents using:

```javascript
db.logs.insertOne(
  {
    message: "Test write"
  },
  {
    writeConcern: {
      w: "majority"
    }
  }
);
```

Compare the behavior with primary-only acknowledgment.

**Exercise: Observe Replication Lag**

* Generate writes on the primary.
* Inspect replication status.
* Observe secondary replication progress.
* Understand how lag affects secondary reads.

**Exercise: Plan a Production Replica Set**

Design a deployment with:

* Three data-bearing members.
* Separate failure domains.
* Majority write concern.
* Monitoring.
* Backup infrastructure.
* Secure network communication.

Explain why each design choice matters.

# 🗁 Knowledge Check

* What is database replication?
* What is a MongoDB replica set?
* What is the primary member responsible for?
* What do secondary members do?
* What is an arbiter?
* Why are arbiters generally unnecessary in modern production designs?
* What is the oplog?
* Where is the replica set oplog stored?
* How do secondary members replicate data?
* What is asynchronous replication?
* What is replication lag?
* What can cause replication lag?
* What is write concern?
* What does `w: "majority"` mean?
* Does majority acknowledgment mean every secondary has applied the write?
* What is read preference?
* Why can secondary reads return stale data?
* What is initial synchronization?
* What happens during replica set failover?
* Why does replication not replace backups?
* What is the difference between replication and backup?
* Which commands can inspect replica set health?

# 🗁 Key Takeaways

* MongoDB replication maintains multiple copies of a dataset.
* Replica sets provide high availability and fault tolerance.
* The primary accepts normal writes.
* Secondary members replicate operations from the primary's oplog.
* Arbiters participate in elections without storing application data.
* Replication is generally asynchronous.
* Replication lag can cause secondary reads to return stale data.
* Write concern determines the acknowledgment required for writes.
* Read preference determines eligible read targets.
* Initial synchronization prepares new replica set members.
* Elections allow an eligible secondary to become the new primary.
* Replication does not replace independent backups.
* Production deployments should monitor replication health, lag, and oplog retention.

# 🗁 Further Reading

* MongoDB Replication: <https://www.mongodb.com/docs/manual/replication/>
* Replica Set Members: <https://www.mongodb.com/docs/manual/core/replica-set-members/>
* Replica Set Oplog: <https://www.mongodb.com/docs/manual/core/replica-set-oplog/>
* Replica Set Elections: <https://www.mongodb.com/docs/manual/core/replica-set-elections/>
* Replication Lag: <https://www.mongodb.com/docs/manual/replication/#replication-lag>
* Write Concern: <https://www.mongodb.com/docs/manual/reference/write-concern/>
* Read Preference: <https://www.mongodb.com/docs/manual/core/read-preference/>
* Replica Set Monitoring: <https://www.mongodb.com/docs/manual/administration/monitoring/>
