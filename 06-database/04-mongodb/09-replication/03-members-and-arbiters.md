# Replica Set Members and Arbiters

A MongoDB replica set consists of multiple `mongod` instances that maintain the same dataset through replication.

Each member has a specific role in the replica set. Members can store data, participate in elections, serve read operations, or provide specialized replication behavior.

Understanding member roles is important when designing replica set topology, planning fault tolerance, and configuring elections.

# 🗁 Replica Set Member Types

MongoDB replica sets support several member configurations:

* **Primary:** Receives write operations.
* **Secondary:** Replicates data from the primary and can optionally serve read operations.
* **Arbiter:** Participates in elections but does not store data.
* **Hidden member:** Stores data but is not visible to ordinary client read-preference selection.
* **Delayed member:** Applies replicated operations after a configured delay.
* **Non-voting member:** Stores data but does not participate in elections.

These are not all mutually exclusive categories. For example, a secondary can also be hidden or delayed.

# 🗁 Primary Member

The primary is the replica set member that accepts write operations.

Applications normally send writes to the primary. The primary records changes in its operation log, called the oplog, and secondaries replicate those operations.

Example:

```javascript
db.orders.insertOne({
  customer: "Alice",
  total: 250
});
```

When connected to the replica set through an appropriate connection string, MongoDB routes the write to the primary.

Important characteristics:

* Only one primary normally exists at a time.
* The primary coordinates replication by recording operations in the oplog.
* The primary can step down during an election or administrative operation.
* A primary must have sufficient voting support to remain elected.

Inspect the current primary:

```javascript
db.hello();
```

The response includes the `isWritablePrimary` field, which indicates whether the connected member is currently the writable primary.

# 🗁 Secondary Members

Secondaries maintain copies of the primary's data by replicating oplog entries.

A secondary continuously fetches and applies operations from another member, normally the primary.

Example:

```text
Primary
   |
   | Oplog replication
   |
   +------> Secondary A
   |
   +------> Secondary B
```

Important characteristics:

* Secondaries maintain replicated copies of data.
* They can serve read operations when the client uses an appropriate read preference.
* They can become primary if eligible and elected.
* Replication is generally asynchronous.
* Replication lag can cause secondary reads to return older data.

Inspect replication status:

```javascript
rs.status();
```

Connect to a secondary and inspect its replication information:

```javascript
rs.printSecondaryReplicationInfo();
```

# 🗁 Voting and Non-Voting Members

Voting members participate in replica set elections.

A voting member contributes one vote toward electing a primary. A replica set needs a majority of its voting members to elect and maintain a primary.

For example, a replica set with three voting members requires two votes for a majority.

```text
Voting Members: 3
Majority Required: 2
```

A non-voting member stores data but does not contribute a vote.

Example member configuration:

```javascript
{
  host: "mongo4.example.com:27017",
  votes: 0,
  priority: 0
}
```

Important considerations:

* A replica set can have no more than seven voting members.
* Non-voting members still count toward the replica set's total member limit.
* A non-voting member cannot become primary because it must have `priority: 0`.
* Voting configuration should be designed around failure tolerance and election behavior.

Use non-voting members when additional data-bearing capacity is needed without increasing the number of election votes.

# 🗁 Member Priority

The `priority` setting influences which eligible members are preferred during elections.

A member with a higher priority is generally preferred over one with a lower priority.

Example:

```javascript
{
  host: "mongo1.example.com:27017",
  priority: 2
}
```

A member with:

```javascript
{
  host: "mongo2.example.com:27017",
  priority: 0
}
```

cannot become primary.

Important considerations:

* Default priority is `1`.
* Priority can be configured between `0` and `1000`.
* A priority of `0` makes a member ineligible to become primary.
* Priority does not guarantee immediate election.
* A member must be eligible, sufficiently up to date, and supported by an election majority.

Priority is useful when certain servers have better hardware or are located in preferred data centers.

# 🗁 Hidden Members

A hidden member is a secondary that is not normally selected by clients using standard read preferences.

Hidden members still replicate data and participate in replica set operations according to their voting and priority configuration.

Example configuration:

```javascript
{
  host: "mongo3.example.com:27017",
  hidden: true,
  priority: 0,
  votes: 1
}
```

A hidden member:

* Stores a copy of the dataset.
* Replicates oplog operations.
* Cannot become primary because its priority must be zero.
* Is excluded from ordinary client read-preference selection.
* Can participate in elections if configured as a voting member.

Common use cases:

* Dedicated reporting workloads.
* Administrative operations.
* Backup-related workloads.
* Isolating specialized reads from application-facing secondaries.

Hidden members are not a security boundary. Applications with direct access and appropriate permissions may still connect to them.

# 🗁 Delayed Members

A delayed member intentionally applies replicated operations after a configured delay.

This allows the member to retain an older version of the dataset for a period of time.

Example configuration:

```javascript
{
  host: "mongo4.example.com:27017",
  priority: 0,
  secondaryDelaySecs: 3600
}
```

This member applies operations approximately one hour after they are available for replication.

Delayed members are useful when an accidental operation affects the primary dataset.

For example:

```javascript
db.users.deleteMany({});
```

If this operation is replicated, an appropriately configured delayed member may still retain the earlier data before applying the deletion.

Important considerations:

* Delayed members must have priority zero.
* Their delay should be configured according to the recovery objective.
* A delayed member can still experience replication problems.
* Delayed replication is not a replacement for independent backups.
* Delayed members can consume storage and operational resources.

A delayed member can also be configured as hidden:

```javascript
{
  host: "mongo4.example.com:27017",
  hidden: true,
  priority: 0,
  secondaryDelaySecs: 3600
}
```

# 🗁 Arbiters

An arbiter is a replica set member that participates in elections but does not store application data.

Its primary purpose is to contribute a vote when a replica set needs an election majority.

Consider a replica set with two data-bearing members:

```text
Primary
   |
   +------ Secondary
   |
   +------ Arbiter
```

The arbiter does not replicate documents or maintain an application-data copy.

Example configuration:

```javascript
{
  host: "mongo3.example.com:27017",
  arbiterOnly: true
}
```

An arbiter:

* Participates in elections.
* Stores no application data.
* Does not become primary.
* Does not provide a data-bearing secondary for reads.
* Contributes one election vote.

# 🗁 Why Use an Arbiter?

Consider a replica set with only two voting data-bearing members.

```text
Primary:   1 vote
Secondary: 1 vote

Total votes: 2
Majority:   2
```

If one member becomes unavailable, the remaining member cannot obtain a majority.

Adding an arbiter provides a third vote:

```text
Primary:   1 vote
Secondary: 1 vote
Arbiter:   1 vote

Total votes: 3
Majority:   2
```

Now either the primary or secondary can potentially obtain a majority when the other data-bearing member is unavailable, provided the arbiter remains available.

# 🗁 Limitations of Arbiters

Arbiters improve election availability in certain topologies, but they do not provide additional data redundancy.

For example:

* An arbiter cannot serve application reads.
* An arbiter cannot become primary.
* An arbiter does not preserve application data.
* Losing an arbiter can affect election availability when another voting member is unavailable.
* Arbiters do not increase the number of data-bearing copies.

For production environments, three data-bearing members are generally preferable when infrastructure allows.

# 🗁 Comparing Replica Set Members

| Member configuration | Stores data | Votes | Can become primary |
| --- | --- | --- | --- |
| Primary | Yes | Usually yes | Already primary |
| Normal secondary | Yes | Usually yes | Yes, if eligible |
| Non-voting secondary | Yes | No | No |
| Hidden secondary | Yes | Configurable | No |
| Delayed secondary | Yes | Configurable | No |
| Arbiter | No | Yes | No |

The table describes common configurations. Voting behavior can be customized, subject to MongoDB configuration constraints.

# 🗁 Inspecting Replica Set Members

Use `rs.status()` to inspect the current state of replica set members.

```javascript
rs.status();
```

A member's status can include:

* `name`: Member hostname and port.
* `state`: Current member state.
* `stateStr`: Human-readable state.
* `health`: Member health indicator.
* `optime`: Replication progress information.
* `syncSourceHost`: Member currently used as a replication source.

Inspect the replica set configuration:

```javascript
rs.conf();
```

This returns the configuration document, including member settings such as:

```javascript
{
  _id: 1,
  host: "mongo2.example.com:27017",
  priority: 1,
  votes: 1
}
```

# 🗁 Adding and Removing Members

Add a secondary member:

```javascript
rs.add("mongo2.example.com:27017");
```

Add an arbiter:

```javascript
rs.addArb("mongo3.example.com:27017");
```

Remove a member:

```javascript
rs.remove("mongo3.example.com:27017");
```

These operations should be performed with an understanding of the current voting configuration.

Removing a voting member can change the election majority. Adding members can also affect quorum and replication behavior.

Always inspect the replica set configuration and status before changing its membership.

# 🗁 Practical Example: Three Data-Bearing Members

A common production topology contains three data-bearing members.

```text
              Application
                   |
                   v
             MongoDB Driver
                   |
                   v
             Replica Set
                   |
          +--------+--------+
          |        |        |
          v        v        v
       Primary  Secondary Secondary
       Node A    Node B    Node C
          |        ^        ^
          +--------+--------+
             Replication
```

Each member stores application data.

Benefits:

* Three data-bearing copies.
* Election majority of two votes.
* One member can become unavailable while the other two maintain a majority.
* A secondary can be elected primary when eligible.

This topology is generally more useful for production fault tolerance than a two-data-bearing-member topology that relies on an arbiter.

# 🗁 Best Practices

* Prefer three data-bearing members for production replica sets when practical.
* Place members across independent failure domains when possible.
* Use hidden members only for specialized workloads.
* Configure delayed members according to recovery requirements.
* Avoid unnecessary voting members.
* Keep non-voting members at priority zero.
* Monitor replication lag and member health.
* Review election majority before adding or removing members.
* Do not treat an arbiter as a data backup.
* Maintain independent backups even when replication is healthy.

# 🗁 Common Mistakes

**Assuming an arbiter stores data**

An arbiter stores no application data. It only participates in elections.

**Assuming every secondary can become primary**

Hidden and delayed members must have priority zero, making them ineligible for primary election.

**Assuming hidden members are inaccessible**

Hidden members are excluded from ordinary read-preference selection, not protected by an access-control boundary.

**Using an arbiter instead of a third data-bearing member**

An arbiter provides an additional election vote but does not provide another copy of the dataset.

**Ignoring voting majority when changing membership**

Changes to voting membership can affect whether the replica set can elect a primary.

# 🗁 Hands-on Practice

Use a MongoDB replica set in a local lab or development environment.

* Inspect the current members using `rs.status()`.
* Read the member configuration using `rs.conf()`.
* Identify the primary and secondary members.
* Examine the `votes` and `priority` values.
* Add a secondary member to a test replica set.
* Configure a hidden secondary in a test environment.
* Examine how hidden members differ from ordinary secondaries.
* Configure a delayed member in a disposable test environment.
* Add an arbiter to a test replica set and inspect its state.
* Observe how the voting majority changes when a member becomes unavailable.

# 🗁 Knowledge Check

* What is the difference between a primary and a secondary?
* Why does a replica set use voting members?
* What is the maximum number of voting members?
* Can a non-voting member become primary?
* What makes a hidden member different from an ordinary secondary?
* Why would you configure a delayed member?
* Does an arbiter store application data?
* Why are three data-bearing members generally preferable to two data-bearing members and an arbiter?
* What happens to election availability when a replica set loses its voting majority?

# 🗁 Key Takeaways

* Replica set members can have different responsibilities.
* Primary members accept writes, while secondaries replicate data.
* Voting members participate in elections and determine the election majority.
* Hidden members are excluded from normal client read-preference selection.
* Delayed members retain older data temporarily by applying replication operations after a configured delay.
* Arbiters participate in elections without storing application data.
* Three data-bearing members provide stronger data redundancy than a topology that uses an arbiter.
* Replica set membership and voting configuration directly affect availability and fault tolerance.

# 🗁 Further Reading

* [MongoDB Replica Set Members](https://www.mongodb.com/docs/manual/core/replica-set-members/)
* [MongoDB Replica Set Configuration](https://www.mongodb.com/docs/manual/reference/replica-configuration/)
* [MongoDB Replica Set Elections](https://www.mongodb.com/docs/manual/core/replica-set-elections/)
* [MongoDB Hidden Members](https://www.mongodb.com/docs/manual/core/replica-set-hidden-member/)
* [MongoDB Delayed Members](https://www.mongodb.com/docs/manual/core/replica-set-delayed-member/)
* [MongoDB Arbiter Members](https://www.mongodb.com/docs/manual/core/replica-set-arbiter/)
