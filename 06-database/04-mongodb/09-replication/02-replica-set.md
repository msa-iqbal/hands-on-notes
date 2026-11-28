# MongoDB Replica Set

A MongoDB replica set is a group of MongoDB instances that maintain the same dataset and coordinate replication, elections, and automatic failover.

Replica sets are the foundation of MongoDB high availability.

A typical production replica set contains three data-bearing members:

* One primary.
* Two secondaries.

The primary accepts writes, while secondary members replicate its operations through the oplog.

If the primary becomes unavailable, eligible members participate in an election to select a new primary.

This document explains replica set architecture, configuration, initialization, member management, monitoring, and operational practices.

# 🗁 Replica Set Architecture

A replica set consists of multiple `mongod` instances connected through a network.

Example:

```text
                    Application
                         |
                         v
                 MongoDB Driver
                         |
                         v
                 Replica Set (rs0)
                         |
              +----------+----------+
              |          |          |
              v          v          v
          Primary    Secondary  Secondary
          mongo1      mongo2     mongo3
              |          ^          ^
              |          |          |
              +----------+----------+
                 Oplog Replication
```

Each member has its own database files and maintains a copy of the replica set's data.

Members communicate through heartbeats and replication protocols.

# 🗁 Replica Set Components

**Primary**

The primary accepts normal write operations and records changes in its oplog.

**Secondary**

Secondaries replicate operations from the primary and maintain their own copies of the data.

**Arbiter**

An optional member that participates in elections but does not store the replicated dataset.

**Oplog**

A special capped collection that records operations used for replication.

**Replica Set Configuration**

A configuration document that defines members and their behavior.

**Election Protocol**

A mechanism that selects a primary when necessary.

# 🗁 Replica Set Member States

MongoDB members transition through different states during startup, synchronization, elections, and normal operation.

| State | Description |
| --- | --- |
| `STARTUP` | Member is starting |
| `STARTUP2` | Member is performing initial synchronization |
| `PRIMARY` | Member is the current primary |
| `SECONDARY` | Member is replicating data |
| `RECOVERING` | Member is recovering and not eligible for normal reads |
| `ARBITER` | Member participates in elections without storing data |
| `ROLLBACK` | Member is reconciling divergent data |
| `DOWN` | Member is unavailable |
| `UNKNOWN` | State cannot currently be determined |
| `REMOVED` | Member has been removed from the replica set configuration |

A healthy three-member replica set commonly has one `PRIMARY` and two `SECONDARY` members.

# 🗁 Replica Set Configuration

Replica set configuration defines the replica set name and its members.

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

Important properties:

| Property | Purpose |
| --- | --- |
| `_id` | Replica set name |
| `members` | Array of replica set members |
| `members._id` | Unique member identifier |
| `members.host` | Member hostname and port |
| `members.priority` | Influences election preference |
| `members.votes` | Controls voting participation |
| `members.arbiterOnly` | Configures an arbiter |
| `members.hidden` | Hides a member from normal application discovery |
| `members.secondaryDelaySecs` | Configures delayed replication |

The configuration can include additional properties for specialized deployment requirements.

# 🗁 Requirements Before Configuration

Before creating a replica set, prepare the MongoDB servers.

For a three-member deployment, you need:

* Three MongoDB server instances.
* Network connectivity between all members.
* Unique hostnames or resolvable addresses.
* The same replica set name on every member.
* A consistent MongoDB version.
* Compatible replica set configuration.
* Appropriate storage directories.
* Authentication and TLS configuration for production.

Each member must be able to communicate with the other members using their configured hostnames and ports.

Avoid relying on `localhost` addresses for members distributed across different machines.

# 🗁 Enable Replica Set Mode

MongoDB must start with replica set configuration enabled.

You can configure replica set mode through the MongoDB configuration file.

Example `mongod.conf`:

```yaml
storage:
  dbPath: /var/lib/mongodb

net:
  port: 27017
  bindIp: 127.0.0.1,mongo1.example.com

replication:
  replSetName: rs0
```

The important setting is:

```yaml
replication:
  replSetName: rs0
```

Every member must use the same replica set name.

For a Linux system using systemd, restart MongoDB after changing the configuration:

```bash
sudo systemctl restart mongod
```

Check the service:

```bash
sudo systemctl status mongod
```

For a local development environment, you can also start an instance directly:

```bash
mongod \
  --dbpath /data/db1 \
  --port 27017 \
  --replSet rs0 \
  --bind_ip localhost
```

Each MongoDB instance requires its own data directory and port.

# 🗁 Initialize a Replica Set

After starting the MongoDB instances with the same replica set name, connect to one member using `mongosh`.

For example:

```bash
mongosh --host localhost --port 27017
```

Initialize the replica set:

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    {
      _id: 0,
      host: "localhost:27017"
    },
    {
      _id: 1,
      host: "localhost:27018"
    },
    {
      _id: 2,
      host: "localhost:27019"
    }
  ]
});
```

This example assumes three local MongoDB instances are already running with replica set name `rs0`.

MongoDB begins replica set initialization and an election.

The first member will normally become primary if it is eligible and the election succeeds.

Check the status:

```javascript
rs.status();
```

Check the current primary:

```javascript
db.hello().primary;
```

Initialization should be performed once for a new replica set, not independently on every member.

# 🗁 Verify Replica Set Configuration

Inspect the active configuration:

```javascript
rs.conf();
```

Example output:

```javascript
{
  _id: "rs0",
  version: 1,
  members: [
    {
      _id: 0,
      host: "localhost:27017"
    },
    {
      _id: 1,
      host: "localhost:27018"
    },
    {
      _id: 2,
      host: "localhost:27019"
    }
  ]
}
```

Inspect the replica set status:

```javascript
rs.status();
```

The status output contains member information, health, state, heartbeat details, and replication-related timestamps.

# 🗁 Add a Member

You can add a new MongoDB instance to an existing replica set.

First, start the new instance with the existing replica set name.

For example:

```yaml
replication:
  replSetName: rs0
```

Connect to the current primary and execute:

```javascript
rs.add("mongo4.example.com:27017");
```

Alternatively, specify a member configuration:

```javascript
rs.add({
  host: "mongo4.example.com:27017",
  priority: 0,
  votes: 0
});
```

A member configured with `priority: 0` cannot become primary.

A member configured with `votes: 0` does not participate in elections.

This combination is useful for certain read-only or specialized members.

The new member must complete initial synchronization before it becomes fully operational.

Verify the updated configuration:

```javascript
rs.conf();
```

# 🗁 Remove a Member

To remove a member, execute the following command on the primary:

```javascript
rs.remove("mongo4.example.com:27017");
```

The member is removed from the replica set configuration.

Verify the result:

```javascript
rs.status();
```

Removing a member does not automatically erase its local database files.

If the removed server is no longer needed, manage its local data and services separately.

# 🗁 Replace a Member

Sometimes a server must be replaced because of hardware failure, infrastructure changes, or maintenance.

A common replacement workflow is:

* Prepare a new server.
* Install a compatible MongoDB version.
* Configure networking and security.
* Start MongoDB with the replica set name.
* Remove the old member when appropriate.
* Add the new member using its reachable hostname.
* Allow initial synchronization to complete.
* Verify replica set health.

Example:

```javascript
rs.remove("mongo-old.example.com:27017");

rs.add("mongo-new.example.com:27017");
```

Member replacement should be planned carefully to preserve voting majority and avoid unnecessary downtime.

# 🗁 Modify Replica Set Configuration

Use `rs.reconfig()` to modify an existing replica set configuration.

First, retrieve the current configuration:

```javascript
const config = rs.conf();
```

Change a member's priority:

```javascript
config.members[1].priority = 2;
```

Apply the configuration:

```javascript
rs.reconfig(config);
```

A configuration change may trigger an election or alter member behavior.

Avoid changing several important election settings without understanding their combined effects.

For certain maintenance situations, MongoDB also provides a forced reconfiguration mechanism:

```javascript
rs.reconfig(config, {
  force: true
});
```

Forced reconfiguration is intended for exceptional recovery situations. It can create divergent replica set histories if used incorrectly.

Do not use it as a routine configuration method.

# 🗁 Member Priority

Member priority influences which eligible member is preferred during an election.

Example:

```javascript
const config = rs.conf();

config.members[0].priority = 3;
config.members[1].priority = 2;
config.members[2].priority = 1;

rs.reconfig(config);
```

A higher priority gives a member a stronger preference for becoming primary.

Priority does not guarantee that a particular member will always become primary.

A member with priority `0` cannot become primary.

Priority settings must be considered together with voting configuration and member availability.

# 🗁 Voting Members

Replica set members can participate in elections through voting.

The `votes` property determines whether a member contributes a vote.

Example:

```javascript
{
  _id: 3,
  host: "mongo4.example.com:27017",
  votes: 0,
  priority: 0
}
```

This member does not vote and cannot become primary.

MongoDB supports a maximum of seven voting members in a replica set.

A replica set can contain additional non-voting members, subject to MongoDB's overall member-count limits.

The voting configuration affects quorum and election behavior.

# 🗁 Hidden Members

A hidden member is not exposed through normal replica set discovery in the same way as ordinary members.

Hidden members cannot become primary and are not selected through normal application read preference selection.

They can be useful for specialized workloads such as backups and internal reporting.

Example configuration:

```javascript
{
  _id: 3,
  host: "mongo-hidden.example.com:27017",
  hidden: true,
  priority: 0,
  votes: 0
}
```

Hidden members still replicate data and consume storage and network resources.

Hiding a member does not automatically make it a dedicated backup server.

# 🗁 Delayed Members

A delayed member intentionally applies replicated operations after a configured delay.

This can help recover from certain accidental changes.

Example:

```javascript
{
  _id: 2,
  host: "mongo-delayed.example.com:27017",
  priority: 0,
  hidden: true,
  secondaryDelaySecs: 3600
}
```

The member is configured with a one-hour replication delay.

Delayed members:

* Maintain a copy of the dataset.
* Apply oplog operations after the configured delay.
* Can help with recovery from certain logical mistakes.
* Consume storage and operational resources.

A delayed member is not a substitute for independent backups.

# 🗁 Read from Secondary Members

Applications can direct reads to secondary members using read preference.

Example in `mongosh`:

```javascript
db.products.find().readPref("secondary");
```

Node.js driver example:

```javascript
const products = client
  .db("shop")
  .collection("products");

const result = await products.find(
  {
    category: "electronics"
  },
  {
    readPreference: "secondary"
  }
).toArray();
```

Secondary reads can distribute read workloads.

However, the application must tolerate possible replication lag.

For operations that require immediate read-your-writes behavior, prefer an appropriate consistency strategy rather than assuming every secondary has already applied the latest write.

# 🗁 Step Down the Primary

A primary can voluntarily step down.

This allows another eligible member to become primary through an election.

Run:

```javascript
rs.stepDown(60);
```

The primary attempts to step down for 60 seconds.

The command is useful for:

* Testing failover.
* Performing maintenance.
* Moving primary responsibility.
* Validating application reconnection behavior.

The command must be executed against the primary.

Applications may temporarily experience write interruptions while the election occurs.

# 🗁 Freeze a Secondary

The `rs.freeze()` helper can prevent a secondary from becoming primary for a specified period.

Example:

```javascript
rs.freeze(120);
```

This prevents the member from becoming primary for 120 seconds.

It is mainly useful for specialized maintenance and election-management scenarios.

It does not stop replication.

# 🗁 Replica Set Monitoring

Replica set monitoring is essential for detecting failures and performance problems.

Useful commands include:

```javascript
rs.status();
```

```javascript
rs.conf();
```

```javascript
rs.printReplicationInfo();
```

```javascript
rs.printSecondaryReplicationInfo();
```

```javascript
db.hello();
```

Important metrics include:

| Metric | Purpose |
| --- | --- |
| Member state | Identifies primary and secondary states |
| Health | Indicates member availability |
| Replication lag | Measures replication delay |
| Oplog window | Shows available oplog history |
| Heartbeat status | Shows communication health |
| Election events | Tracks primary changes |
| Network latency | Helps identify communication problems |
| Disk usage | Tracks database storage consumption |

MongoDB also provides server status information:

```javascript
db.serverStatus();
```

Production monitoring should use appropriate metrics collection, alerting, and dashboards.

# 🗁 Replica Set Failure Scenarios

**Primary Server Failure**

The remaining eligible voting members attempt an election.

If a voting majority is available, a new primary can be elected.

**Secondary Server Failure**

The primary and remaining members can continue operating if the required voting majority is maintained.

The failed secondary must recover and catch up with the oplog or perform synchronization if it falls too far behind.

**Network Partition**

Members may lose communication with one another.

The side that cannot maintain a voting majority cannot elect or maintain a primary.

This prevents multiple members from independently accepting normal primary writes.

**Oplog History Lost**

If a secondary falls behind beyond the available oplog history, it may require initial synchronization.

**Multiple Member Failures**

The replica set may lose its voting majority and become unable to elect a primary.

These scenarios demonstrate why replica set deployment requires careful infrastructure and failure-domain planning.

# 🗁 Local Three-Member Replica Set Lab

You can practice replica set configuration on a single development machine using three MongoDB processes.

Create separate data directories:

```bash
mkdir -p ~/mongodb/rs0/node1
mkdir -p ~/mongodb/rs0/node2
mkdir -p ~/mongodb/rs0/node3
```

Start the first member:

```bash
mongod \
  --replSet rs0 \
  --port 27017 \
  --dbpath ~/mongodb/rs0/node1 \
  --bind_ip localhost \
  --fork \
  --logpath ~/mongodb/rs0/node1/mongod.log
```

Start the second member:

```bash
mongod \
  --replSet rs0 \
  --port 27018 \
  --dbpath ~/mongodb/rs0/node2 \
  --bind_ip localhost \
  --fork \
  --logpath ~/mongodb/rs0/node2/mongod.log
```

Start the third member:

```bash
mongod \
  --replSet rs0 \
  --port 27019 \
  --dbpath ~/mongodb/rs0/node3 \
  --bind_ip localhost \
  --fork \
  --logpath ~/mongodb/rs0/node3/mongod.log
```

Connect to the first member:

```bash
mongosh --port 27017
```

Initialize the replica set:

```javascript
rs.initiate({
  _id: "rs0",
  members: [
    {
      _id: 0,
      host: "localhost:27017"
    },
    {
      _id: 1,
      host: "localhost:27018"
    },
    {
      _id: 2,
      host: "localhost:27019"
    }
  ]
});
```

Wait for the members to become healthy.

Check:

```javascript
rs.status();
```

Insert a test document:

```javascript
use replication_lab;

db.messages.insertOne({
  message: "Hello from the primary",
  createdAt: new Date()
});
```

Connect to a secondary:

```bash
mongosh --port 27018
```

Enable secondary reads for the shell session:

```javascript
rs.secondaryOk();
```

Read the document:

```javascript
use replication_lab;

db.messages.find();
```

This lab demonstrates basic replication between local MongoDB instances.

All three instances share the same physical machine, so this setup is for learning rather than production fault tolerance.

# 🗁 Troubleshooting Replica Sets

**Replica Set Has No Primary**

Check:

```javascript
rs.status();
```

Investigate:

* Member availability.
* Voting majority.
* Network connectivity.
* Authentication configuration.
* Member hostname resolution.
* Election errors.

**Member Cannot Join Replica Set**

Verify:

* Replica set name.
* Member hostname.
* Network connectivity.
* MongoDB version compatibility.
* Authentication and TLS configuration.
* Data directory permissions.

**Secondary Is Too Far Behind**

Inspect:

```javascript
rs.printSecondaryReplicationInfo();
```

Check the oplog window and member health.

A secondary that cannot find the required oplog history may need initial synchronization.

**Replication Lag Is Increasing**

Investigate:

* Primary write workload.
* Secondary CPU usage.
* Disk I/O.
* Network throughput.
* Long-running operations.
* Oplog processing capacity.

**Application Cannot Discover Members**

Check the replica set connection string, DNS resolution, advertised member hostnames, and network accessibility from the application environment.

# 🗁 Production Best Practices

* Deploy multiple data-bearing members across independent failure domains.
* Use stable DNS hostnames.
* Enable authentication and TLS.
* Restrict database network access.
* Use an appropriate write concern.
* Monitor member health and replication lag.
* Maintain sufficient oplog history.
* Test elections and failover behavior.
* Avoid unnecessary forced reconfiguration.
* Plan member maintenance around voting majority.
* Configure independent backups.
* Test restoration procedures.
* Monitor disk capacity and network performance.
* Document member replacement and disaster recovery procedures.

# 🗁 Practical Exercises

**Exercise: Initialize a Replica Set**

* Start three MongoDB instances.
* Configure the same replica set name.
* Initialize the replica set.
* Verify the primary and secondary members.

**Exercise: Add a Member**

* Start a fourth MongoDB instance.
* Add it to the replica set.
* Monitor initial synchronization.
* Verify its final state.

**Exercise: Remove a Member**

* Remove one secondary.
* Inspect the updated configuration.
* Verify that the remaining members continue operating.

**Exercise: Modify Member Priority**

* Change member priorities.
* Apply the configuration.
* Observe election behavior.
* Verify the new primary.

**Exercise: Test Secondary Reads**

* Insert data on the primary.
* Read from a secondary.
* Compare read preference behavior.
* Observe replication delay.

**Exercise: Test Failover**

* Identify the current primary.
* Execute `rs.stepDown()`.
* Observe the election.
* Verify the new primary.
* Test application reconnection.

**Exercise: Configure a Hidden Member**

* Add a hidden secondary.
* Set its priority to zero.
* Configure it as non-voting.
* Verify that normal application discovery does not select it.

**Exercise: Monitor Replication**

* Inspect `rs.status()`.
* Check replication lag.
* Examine oplog information.
* Identify member health problems.

# 🗁 Knowledge Check

* What is a MongoDB replica set?
* What is the purpose of a primary member?
* How do secondary members replicate data?
* What are common replica set member states?
* What does `rs.initiate()` do?
* Why must every member use the same replica set name?
* How do you add a member?
* How do you remove a member?
* What does `rs.reconfig()` do?
* What is member priority?
* What does `priority: 0` mean?
* What is the purpose of the `votes` property?
* What is a hidden member?
* What is a delayed member?
* Why might an application read from a secondary?
* What does `rs.stepDown()` do?
* What is the purpose of `rs.freeze()`?
* How can you inspect replica set health?
* What happens when a primary fails?
* Why is voting majority important?
* What happens when a secondary falls behind the oplog window?
* Why is a local three-member replica set not equivalent to a production deployment?

# 🗁 Key Takeaways

* A replica set is a group of MongoDB instances maintaining the same dataset.
* A primary handles normal writes.
* Secondary members replicate operations from the primary.
* Replica set configuration defines member behavior and election properties.
* `rs.initiate()` initializes a new replica set.
* `rs.add()` and `rs.remove()` manage replica set membership.
* `rs.reconfig()` modifies replica set configuration.
* Member priority influences election preference.
* Voting members contribute to election quorum.
* Hidden and delayed members support specialized operational requirements.
* `rs.stepDown()` can be used to test or initiate primary failover.
* Monitoring member health, replication lag, and oplog retention is essential.
* Production deployments should use independent infrastructure and backup strategies.

# 🗁 Further Reading

* Replica Set Configuration: <https://www.mongodb.com/docs/manual/reference/replica-configuration/>
* Deploy a Replica Set: <https://www.mongodb.com/docs/manual/tutorial/deploy-replica-set/>
* Replica Set Members: <https://www.mongodb.com/docs/manual/core/replica-set-members/>
* Replica Set Elections: <https://www.mongodb.com/docs/manual/core/replica-set-elections/>
* Replica Set Reconfiguration: <https://www.mongodb.com/docs/manual/tutorial/modify-replica-set/>
* Replica Set Monitoring: <https://www.mongodb.com/docs/manual/administration/monitoring/>
* MongoDB Shell Replica Set Methods: <https://www.mongodb.com/docs/manual/reference/method/js-replication/>
