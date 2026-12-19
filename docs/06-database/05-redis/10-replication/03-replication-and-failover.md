# Redis Replication and Failover

Redis Replication and Failover are important mechanisms for building highly available Redis deployments.

Replication maintains copies of data across multiple Redis servers, while failover allows another server to take over when the primary becomes unavailable.

Together, they help reduce downtime and improve application availability.

Redis replication alone does not automatically promote a replica when the primary fails. Automated failover requires an additional mechanism such as Redis Sentinel or Redis Cluster.

This document focuses on replication behavior, failure scenarios, manual promotion, automated failover, recovery, and operational considerations.

# 🗁 Understanding Replication and Failover

Consider a Redis deployment with one primary and two replicas.

```text
                  Application
                       |
                       v
                 Primary Redis
                  192.168.1.10
                   Port 6379
                  /          \
                 /            \
                v              v
          Replica 1        Replica 2
         192.168.1.20     192.168.1.30
          Port 6379        Port 6379
```

The primary accepts writes and propagates changes to replicas.

If the primary becomes unavailable, the replicas still contain copies of the dataset.

A failover mechanism can promote an eligible replica to become the new primary.

```text
             Before Failure

              Primary
                 |
          +------+------+
          |             |
          v             v
       Replica 1     Replica 2


             After Failover

           New Primary
           (Replica 1)
                 |
                 v
              Replica 2
```

The promoted replica becomes writable.

Other replicas must then follow the new primary.

# 🗁 What Is Failover?

Failover is the process of transferring a service's primary responsibility to another available instance after a failure.

In Redis, failover usually means promoting a replica to become the new primary.

Failover can be performed:

* Manually by an administrator.
* Automatically through Redis Sentinel.
* Automatically through Redis Cluster.

### 🖆 Manual Failover

An administrator explicitly promotes a replica.

This approach is useful for controlled maintenance and testing.

### 🖆 Automatic Failover

A monitoring and coordination mechanism detects primary failure, selects an eligible replica, and promotes it.

This reduces the need for manual intervention.

# 🗁 Common Redis Failure Scenarios

Understanding failure scenarios helps determine how a Redis deployment should recover.

### 🖆 Primary Server Failure

The primary process or server becomes unavailable.

Possible causes:

* Redis process crash.
* Operating system failure.
* Hardware failure.
* Network disconnection.
* Resource exhaustion.

Replicas may remain operational, but ordinary replication does not automatically promote one.

### 🖆 Replica Failure

A replica becomes unavailable while the primary continues running.

The primary can continue accepting writes.

Other replicas remain connected.

The failed replica may reconnect and synchronize later.

### 🖆 Network Partition

A network partition prevents some Redis instances from communicating.

For example:

```text
       Network Partition

      Primary
         |
         X
         |
      Replica
```

The replica may lose contact with the primary even though both servers are running.

Monitoring systems must distinguish an unreachable server from a failed server.

### 🖆 Replication Lag

A replica may not have received or applied the latest writes when the primary fails.

If that replica becomes the new primary, some recently acknowledged writes may be missing.

This is one of the main risks associated with asynchronous replication.

# 🗁 Manual Failover

Manual failover allows an administrator to promote a replica.

Suppose:

```text
Primary: 192.168.1.10:6379
Replica: 192.168.1.20:6379
```

The primary becomes unavailable.

The administrator connects to the replica and executes:

```redis
REPLICAOF NO ONE
```

The replica stops following the old primary and becomes an independent primary.

Verify:

```redis
ROLE
```

Inspect:

```redis
INFO replication
```

The server should report:

```text
role:master
```

The application can now direct writes to the promoted server.

### 🖆 Reconfigure Other Replicas

After promoting Replica 1, other replicas must follow it.

On Replica 2:

```redis
REPLICAOF 192.168.1.20 6379
```

The new topology becomes:

```text
        New Primary
        192.168.1.20
               |
               v
            Replica 2
          192.168.1.30
```

### 🖆 Important Considerations

Manual failover requires the administrator to coordinate:

* Primary promotion.
* Application endpoint updates.
* Reconfiguration of remaining replicas.
* Authentication and network access.
* Verification of data consistency.
* Recovery of the former primary.

Manual promotion does not automatically determine whether the selected replica contains every acknowledged write.

# 🗁 Redis Sentinel

Redis Sentinel is a distributed monitoring and failover system for Redis deployments that use primary-replica replication.

It provides:

* Primary monitoring.
* Replica monitoring.
* Failure detection.
* Automatic failover.
* Configuration discovery.
* Notification and client coordination support.

Sentinel is separate from the Redis data-serving processes.

A typical deployment uses multiple Sentinel processes to monitor the same replication group.

### 🖆 Sentinel Architecture

```text
                 Application
                      |
                      v
                Redis Primary
                      |
              +-------+-------+
              |               |
              v               v
          Replica 1       Replica 2


       +----------+----------+
       |          |          |
       v          v          v
    Sentinel 1 Sentinel 2 Sentinel 3
```

The Sentinels monitor the Redis primary and replicas.

They communicate with one another to coordinate failure detection and failover.

### 🖆 Why Multiple Sentinels?

A single Sentinel can itself become unavailable.

Multiple Sentinels provide a more reliable monitoring and coordination arrangement.

For a production deployment, an odd number of Sentinel instances is commonly used, such as three or five.

They should be distributed across independent failure domains where possible.

Running three Sentinel processes on the same machine does not provide meaningful protection against that machine failing.

# 🗁 Sentinel Failure Detection

Sentinel uses two important failure states:

* Subjectively Down (SDOWN).
* Objectively Down (ODOWN).

### 🖆 Subjectively Down

A Sentinel considers a Redis instance unavailable when it cannot receive a valid response within the configured timeout.

This local judgment is called SDOWN.

Example:

```text
Sentinel 1
    |
    v
Cannot reach Primary
    |
    v
Marks Primary SDOWN
```

One Sentinel's observation alone does not establish that the primary is objectively down.

### 🖆 Objectively Down

Sentinel uses other Sentinel instances to confirm whether the primary is unavailable.

When enough Sentinels agree according to the configured quorum, the primary is marked ODOWN.

Example:

```text
       Sentinel 1
            |
       Sentinel 2
            |
       Sentinel 3
            |
            v
    Failure Agreement
            |
            v
      Primary ODOWN
```

The quorum determines how many Sentinels must agree for objective failure detection.

Quorum and authorization to perform failover are related but distinct concepts.

# 🗁 Sentinel Quorum

Quorum is the number of Sentinels that must agree that a primary is unavailable before it is considered objectively down.

Example configuration:

```conf
sentinel monitor mymaster 192.168.1.10 6379 2
```

The final value `2` represents the quorum.

In this example, at least two Sentinels must agree that the primary is down.

However, reaching quorum does not necessarily mean a failover can immediately be authorized.

Sentinel also requires a majority of the known Sentinel processes to authorize a failover leader.

### 🖆 Quorum vs Majority

Consider three Sentinels:

| Sentinel | State |
| --- | --- |
| Sentinel 1 | Available |
| Sentinel 2 | Available |
| Sentinel 3 | Unavailable |

With quorum `2`, the two available Sentinels can agree that the primary is down.

They also represent a majority of the three known Sentinels.

Now consider five Sentinels.

A majority requires at least three Sentinels.

Quorum and majority should therefore be configured with the actual failure and network-partition requirements in mind.

# 🗁 Sentinel Automatic Failover Process

When Sentinel determines that the primary is objectively down, it can initiate an automatic failover.

The general process is:

* Sentinels detect the primary failure.
* The primary is marked SDOWN.
* Sufficient Sentinels agree and mark it ODOWN.
* A Sentinel leader is elected.
* The leader selects an eligible replica.
* The selected replica is promoted.
* Remaining replicas are reconfigured.
* Sentinel publishes the updated primary address.
* Applications discover the new primary.

```text
          Primary Failure
                 |
                 v
          Sentinel Detection
                 |
                 v
          SDOWN Detection
                 |
                 v
          ODOWN Agreement
                 |
                 v
          Sentinel Election
                 |
                 v
          Select Replica
                 |
                 v
          Promote Replica
                 |
                 v
       Reconfigure Other Replicas
                 |
                 v
          New Primary Active
```

The application must use Sentinel-aware discovery or an equivalent mechanism to find the new primary.

# 🗁 Configure Redis Sentinel

Redis Sentinel runs as a separate process.

Create a configuration file named `sentinel.conf`.

Example:

```conf
port 26379

sentinel monitor mymaster 192.168.1.10 6379 2

sentinel down-after-milliseconds mymaster 5000

sentinel failover-timeout mymaster 60000

sentinel parallel-syncs mymaster 1
```

### 🖆 Configuration Explanation

| Directive | Purpose |
| --- | --- |
| `port` | Sentinel listening port |
| `sentinel monitor` | Defines the primary to monitor and its quorum |
| `sentinel down-after-milliseconds` | Time without a valid response before a Sentinel considers an instance SDOWN |
| `sentinel failover-timeout` | Controls important failover timing and retry behavior |
| `sentinel parallel-syncs` | Limits how many replicas are reconfigured to synchronize with the new primary simultaneously |

Sentinel requires a writable configuration file because it updates its configuration during operation.

### 🖆 Start Sentinel

Using the configuration file:

```bash
redis-sentinel /path/to/sentinel.conf
```

Alternatively:

```bash
redis-server /path/to/sentinel.conf --sentinel
```

Verify Sentinel:

```bash
redis-cli -p 26379 PING
```

Expected response:

```text
PONG
```

# 🗁 Sentinel Monitoring Commands

Redis Sentinel provides commands for inspecting monitored instances and failover state.

### 🖆 SENTINEL MASTERS

Lists monitored primary groups.

```redis
SENTINEL MASTERS
```

### 🖆 SENTINEL MASTER

Returns information about one monitored primary.

```redis
SENTINEL MASTER mymaster
```

### 🖆 SENTINEL REPLICAS

Lists replicas associated with a monitored primary.

```redis
SENTINEL REPLICAS mymaster
```

### 🖆 SENTINEL SENTINELS

Lists other known Sentinels.

```redis
SENTINEL SENTINELS mymaster
```

### 🖆 SENTINEL GET-MASTER-ADDR-BY-NAME

Returns the current primary address.

```redis
SENTINEL GET-MASTER-ADDR-BY-NAME mymaster
```

Example:

```text
1) "192.168.1.20"
2) "6379"
```

The returned address may change after failover.

### 🖆 SENTINEL CKQUORUM

Checks whether the known Sentinels can reach the required quorum and authorization majority.

```redis
SENTINEL CKQUORUM mymaster
```

This is useful for diagnosing whether Sentinel can perform a failover.

### 🖆 SENTINEL FAILOVER

Requests a forced failover for a monitored primary.

```redis
SENTINEL FAILOVER mymaster
```

This is useful for controlled failover testing.

A forced failover does not wait for the normal failure-detection process.

# 🗁 Redis Sentinel Client Integration

Applications should not permanently assume that the original primary address will remain valid.

After failover, the primary may be running at a different address.

Sentinel-aware clients discover the current primary through Sentinel.

For Node.js, the Redis client can be configured with Sentinel endpoints.

The following example uses the `redis` package and its Sentinel support.

```javascript
import { createClient } from "redis";

const client = createClient({
  name: "mymaster",
  sentinelRootNodes: [
    {
      host: "192.168.1.11",
      port: 26379,
    },
    {
      host: "192.168.1.12",
      port: 26379,
    },
    {
      host: "192.168.1.13",
      port: 26379,
    },
  ],
});

client.on("error", (error) => {
  console.error("Redis connection error:", error);
});

await client.connect();
```

Sentinel support and connection options vary between Redis client versions.

Verify the API against the installed Node.js Redis client version.

The important architectural requirement is that the application discovers the current primary rather than relying on a fixed server address.

# 🗁 Redis Replication Failover and Data Loss

Redis replication is asynchronous by default.

This means a primary may acknowledge a write before every replica has received and applied it.

Consider:

```text
Primary:
SET account:101:balance 500

Replica:
account:101:balance = 450
```

If the primary fails before the replica receives the update, the replica may be promoted with the older value.

The acknowledged write can be lost.

### 🖆 Factors Affecting Data Loss

* Replication lag.
* Network latency.
* Primary write throughput.
* Replica processing capacity.
* Failure timing.
* Which replica is selected for promotion.
* Persistence and recovery state.

### 🖆 WAIT Command

Redis provides `WAIT` to wait for acknowledgments from replicas for writes previously issued by the current client connection.

Example:

```redis
SET account:101:balance 500

WAIT 1 1000
```

This waits for one replica to acknowledge the relevant replication offset, with a timeout of 1,000 milliseconds.

`WAIT` can reduce the probability of losing recent writes during certain failover scenarios.

However, it does not guarantee that:

* Every replica has received the write.
* The acknowledged replica will be promoted.
* The write is durably persisted to disk.
* The system provides strong consistency.

For workloads that require stronger guarantees, evaluate the entire persistence and failover architecture.

# 🗁 Handling the Former Primary

After failover, the former primary may become available again.

It must not automatically resume serving as the old primary.

Sentinel normally reconfigures it to follow the newly promoted primary when it rejoins the monitored topology.

Example:

```text
Before Failure:

Primary A
   |
   +---- Replica B
   |
   +---- Replica C


After Failover:

Primary B
   |
   +---- Replica C
   |
   +---- Former Primary A
```

The former primary is reconfigured as a replica.

This helps prevent two independent primaries from accepting conflicting writes.

Applications should discover the current primary through Sentinel rather than reconnecting directly to the former primary.

# 🗁 Sentinel High Availability Considerations

A reliable Sentinel deployment requires independent failure domains.

Recommended considerations:

* Use at least three Sentinel processes.
* Distribute Sentinels across different machines or availability zones.
* Monitor Sentinel connectivity.
* Configure quorum based on the deployment topology.
* Use stable network addresses.
* Protect Sentinel with authentication and network restrictions.
* Ensure clients can discover the new primary.
* Test failover under realistic failure conditions.

A Sentinel deployment with multiple processes on one physical machine does not protect against that machine failing.

Sentinel also does not eliminate asynchronous replication's potential data-loss window.

# 🗁 Replication and Failover vs Redis Cluster

Redis Sentinel and Redis Cluster both support high availability, but they solve different architectural problems.

| Feature | Redis Sentinel | Redis Cluster |
| --- | --- | --- |
| Main purpose | High availability for a primary-replica group | Data sharding and high availability |
| Data distribution | Full dataset on each replica | Dataset partitioned across shards |
| Automatic failover | Yes | Yes |
| Horizontal data sharding | No | Yes |
| Client routing | Sentinel-aware primary discovery | Cluster-aware redirection |
| Multi-key operations | Subject to normal Redis command rules | Same-slot restrictions for many multi-key operations |
| Typical use | Single dataset with replicas | Large datasets distributed across nodes |

Sentinel is suitable when one primary-replica group is sufficient.

Redis Cluster is suitable when data partitioning and horizontal scaling are required.

# 🗁 Common Failover Problems

### 🖆 No Failover Occurs

Possible causes:

* Insufficient Sentinel quorum.
* No Sentinel majority available to authorize failover.
* Sentinel processes cannot communicate.
* No eligible replicas exist.
* Replica connectivity or configuration problems.

Inspect:

```redis
SENTINEL CKQUORUM mymaster
```

### 🖆 Wrong Replica Is Promoted

Possible causes:

* Replica priority configuration.
* Replication offset differences.
* Replica eligibility.
* Sentinel's replica-selection process.

Inspect replica information and configure priorities deliberately.

### 🖆 Application Cannot Find the New Primary

Possible causes:

* Application uses a hardcoded primary address.
* Client lacks Sentinel support.
* Sentinel addresses are unreachable.
* Client does not refresh primary discovery.
* Network or authentication configuration is incorrect.

Use a Sentinel-aware client or another reliable service-discovery mechanism.

### 🖆 Former Primary Accepts Writes

Possible causes:

* The former primary has not yet been reconfigured.
* Clients connect directly to the old address.
* Failover topology changes have not propagated.
* Multiple independent Redis deployments exist.

Verify the replication topology and application endpoint configuration.

### 🖆 Data Is Missing After Failover

Possible causes:

* Replication lag.
* Asynchronous write propagation.
* Promotion of a replica that had not applied recent changes.
* Persistence or recovery problems.

Inspect replication offsets and application write acknowledgment behavior.

# 🗁 Best Practices

### 🖆 Use Multiple Sentinels

Deploy multiple Sentinels across independent failure domains.

### 🖆 Configure Quorum Carefully

Choose quorum according to the number of Sentinels and the network failure model.

### 🖆 Monitor Replication Lag

Track replication offsets, connectivity, and synchronization status.

### 🖆 Use Sentinel-Aware Clients

Applications should discover the current primary dynamically.

### 🖆 Test Failover Regularly

Simulate primary failures and verify application recovery.

### 🖆 Protect Redis Data Separately

Use RDB or AOF persistence and independent backups.

### 🖆 Plan for Write Loss

Understand the limits of asynchronous replication and choose write acknowledgment strategies according to business requirements.

### 🖆 Monitor Sentinel Events

Track primary state changes, failover attempts, and configuration updates.

### 🖆 Avoid Split-Brain Conditions

Use proper Sentinel coordination, network design, and client discovery.

### 🖆 Document Recovery Procedures

Define how to restore failed servers, verify data, and return the deployment to a healthy topology.

# 🗁 Hands-on Practice

### 🖆 Exercise: Manual Failover

Create one primary and two replicas.

Requirements:

* Write data to the primary.
* Promote one replica using `REPLICAOF NO ONE`.
* Verify its new role.
* Reconfigure the remaining replica.
* Test writes against the new primary.

### 🖆 Exercise: Configure Redis Sentinel

Create three Sentinel instances.

Requirements:

* Configure the same monitored primary on all three.
* Set the quorum.
* Start all Sentinel processes.
* Verify monitoring with `SENTINEL MASTERS`.

### 🖆 Exercise: Simulate Primary Failure

Requirements:

* Start the primary and two replicas.
* Start three Sentinels.
* Stop the primary process.
* Observe SDOWN and ODOWN states.
* Observe replica promotion.
* Verify the new primary address.

### 🖆 Exercise: Test Application Discovery

Requirements:

* Connect a Node.js application through Sentinel.
* Write data through the discovered primary.
* Trigger failover.
* Verify that the application reconnects to the new primary.

### 🖆 Exercise: Test Replication Lag

Requirements:

* Generate writes on the primary.
* Disconnect a replica temporarily.
* Observe replication offsets.
* Restore connectivity.
* Compare synchronization behavior.

### 🖆 Exercise: Test Sentinel Quorum

Requirements:

* Stop one Sentinel.
* Verify whether the remaining Sentinels can authorize failover.
* Stop another Sentinel.
* Inspect `SENTINEL CKQUORUM`.
* Restore the stopped processes.

### 🖆 Exercise: Test Recovery of the Former Primary

Requirements:

* Trigger an automatic failover.
* Restore the former primary.
* Inspect its replication role.
* Verify that it follows the new primary.
* Confirm that applications use the current primary address.

### 🖆 Exercise: Perform a Failover Drill

Document:

* Failure detection time.
* Promotion time.
* Application reconnection time.
* Data consistency observations.
* Replication lag before failure.
* Recovery steps.
* Any failed or delayed operations.

# 🗁 Knowledge Check

* What is Redis failover?
* What is the difference between manual and automatic failover?
* Why does replication alone not provide automatic failover?
* What is Redis Sentinel?
* What are SDOWN and ODOWN?
* What is Sentinel quorum?
* How does Sentinel elect a failover leader?
* How does Sentinel select a replica for promotion?
* What does `SENTINEL GET-MASTER-ADDR-BY-NAME` return?
* What is the difference between quorum and majority authorization?
* Why should Sentinels run across independent failure domains?
* How can asynchronous replication cause data loss during failover?
* What does `WAIT` do?
* Why should applications use Sentinel-aware clients?
* What happens to the former primary after failover?
* How does Redis Sentinel differ from Redis Cluster?

# 🗁 Key Takeaways

* Replication provides additional copies of Redis data.
* Failover promotes a replica when the primary becomes unavailable.
* Manual failover uses `REPLICAOF NO ONE`.
* Redis Sentinel provides monitoring, failure detection, and automatic failover.
* SDOWN represents a local failure judgment, while ODOWN requires sufficient Sentinel agreement.
* Quorum and failover authorization majority are distinct.
* Sentinel reconfigures replicas after promotion.
* Applications should discover the current primary dynamically.
* Asynchronous replication can cause recent writes to be lost during failover.
* `WAIT` can improve replica acknowledgment but does not guarantee strong consistency or disk durability.
* Redis Sentinel and Redis Cluster provide different high-availability architectures.
* Replication and failover should be combined with persistence, backups, monitoring, and recovery testing.

# 🗁 Further Reading

* [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
* [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
* [Redis Sentinel Client Specification](https://redis.io/docs/latest/develop/reference/sentinel-clients/)
* [Redis SENTINEL Commands](https://redis.io/docs/latest/commands/?group=sentinel)
* [Redis WAIT](https://redis.io/docs/latest/commands/wait/)
* [Redis ROLE](https://redis.io/docs/latest/commands/role/)
* [Redis INFO](https://redis.io/docs/latest/commands/info/)
* [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
