# Redis Cluster Failover

Redis Cluster failover is the process of promoting a replica to become the primary when its current primary becomes unavailable.

Failover helps maintain cluster availability and allows the cluster to continue serving requests after certain node failures.

Redis Cluster uses its own failure detection, voting, and replica promotion mechanisms. Unlike Redis Sentinel, it does not require a separate Sentinel deployment.

This document covers failure detection, automatic failover, manual failover, replica elections, network partitions, recovery, monitoring, and practical exercises.

# 🗁 Understanding Redis Cluster Failover

A Redis Cluster typically contains multiple primary nodes, each responsible for a subset of the 16,384 hash slots.

Each primary can have one or more replicas.

Example:

```text
                  Redis Cluster
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       Primary A     Primary B     Primary C
          |             |             |
          v             v             v
       Replica A     Replica B     Replica C
```

Suppose Primary A becomes unavailable.

Its replica may be promoted to become the new primary.

```text
              Before Failover

              Primary A
                  |
                  v
              Replica A


              After Failover

              Primary A (Failed)

              Replica A (Promoted)
```

The promoted replica takes ownership of the failed primary's hash slots.

The cluster can then continue serving requests for those slots.

# 🗁 Redis Cluster Failure Detection

Redis Cluster nodes continuously exchange messages through the cluster bus.

These messages help nodes monitor:

* Node availability.
* Cluster membership.
* Configuration changes.
* Hash slot ownership.
* Failure reports.
* Replica and primary relationships.

When a node stops responding, other nodes begin evaluating its availability.

### 🖆 PFAIL: Possible Failure

`PFAIL` means Possible Failure.

A node marks another node as PFAIL when it has not received an acceptable response within the configured node timeout.

Example:

```text
Primary A
    |
    | No response
    v
Primary B

Primary B marks Primary A as PFAIL
```

PFAIL is initially a local observation.

It does not automatically mean the entire cluster has agreed that the node is unavailable.

### 🖆 FAIL: Confirmed Failure

`FAIL` means the cluster has established that a node is unavailable according to its failure-detection rules.

Other nodes exchange failure reports.

When sufficient evidence is available, the failure can be confirmed and propagated through the cluster.

Example:

```text
Node B ---- PFAIL ----> Primary A
Node C ---- PFAIL ----> Primary A
                         |
                         v
                   FAIL confirmed
```

The precise failure-reporting and voting process depends on cluster membership and the availability of a voting majority.

### 🖆 PFAIL vs FAIL

| Feature | PFAIL | FAIL |
| --- | --- | --- |
| Meaning | Possible failure | Confirmed failure |
| Scope | Initially local | Propagated cluster state |
| Evidence | Timeout or missed responses | Cluster failure reports and voting rules |
| Failover | Does not by itself authorize promotion | Can trigger failover eligibility |
| Recovery | Node may simply become reachable again | Cluster can initiate recovery and promotion |

# 🗁 Cluster Node Timeout

The `cluster-node-timeout` setting controls the time Redis waits before considering an unresponsive node potentially failed.

Example:

```conf
cluster-node-timeout 5000
```

The value is expressed in milliseconds.

This example configures a timeout of five seconds.

Inspect the current setting:

```redis
CONFIG GET cluster-node-timeout
```

Change it at runtime where supported:

```redis
CONFIG SET cluster-node-timeout 6000
```

A shorter timeout can detect failures faster, but temporary network congestion may produce unnecessary failure reports.

A longer timeout can tolerate transient interruptions but increases failure detection time.

Choose the value according to network reliability and availability requirements.

# 🗁 Automatic Failover

Automatic failover allows Redis Cluster to promote an eligible replica without requiring an administrator to execute a promotion command.

The general process is:

* A primary becomes unavailable.
* Other nodes detect and confirm its failure.
* An eligible replica requests permission to perform failover.
* The replica participates in the cluster authorization process.
* The replica is promoted.
* The promoted node takes ownership of the failed primary's slots.
* Cluster topology is updated.
* Clients discover the new slot ownership.

### 🖆 Automatic Failover Example

Initial topology:

```text
Primary A
    |
    v
Replica A
```

Primary A becomes unavailable:

```text
Primary A (Failed)
    |
    v
Replica A
```

The cluster detects the failure and authorizes the replica.

After promotion:

```text
Replica A (New Primary)
```

The new primary now owns the slots previously assigned to Primary A.

### 🖆 Replica Eligibility

Not every replica is necessarily eligible for promotion.

Redis considers factors such as:

* Whether the replica has a sufficiently recent replication history.
* Whether it has a valid relationship with the failed primary.
* Whether it can participate in cluster authorization.
* Whether another failover is already in progress.

The `cluster-replica-validity-factor` setting influences how much replication disconnection time is tolerated when evaluating replica eligibility.

Example:

```conf
cluster-replica-validity-factor 10
```

A value of `0` disables the additional validity-time check based on this factor.

It does not remove the other requirements for successful failover.

# 🗁 Cluster Voting and Majority

Redis Cluster uses voting to authorize failover.

A majority of the cluster's primary nodes must be available to authorize a failover.

For example, consider a cluster with three primaries:

```text
Primary A
Primary B
Primary C
```

The majority is:

\[
\left\lfloor \frac{3}{2} \right\rfloor + 1 = 2
\]

At least two primary votes are needed.

This prevents isolated parts of a network partition from independently promoting replicas.

### 🖆 Why Majority Matters

Suppose Primary A fails.

The remaining primaries B and C are available.

They provide the required majority, allowing an eligible replica of A to be promoted.

However, if two of the three primaries become unavailable, the remaining primary cannot obtain a majority.

Automatic failover cannot proceed normally.

### 🖆 Voting Considerations

* Redis Cluster uses primary nodes as the voting participants for failover authorization.
* Replicas request failover authorization but are not additional primary votes.
* A replica promotion does not eliminate the requirement for a voting majority.
* Losing a majority of primaries can prevent failover even when replicas are running.

# 🗁 Replication and Failover Data Loss

Redis replication is asynchronous by default.

This means a primary can acknowledge a write before all replicas have received and processed it.

Consider this sequence:

```text
Application
    |
    v
Primary A
    |
    | Write acknowledged
    |
    v
Replica A
    |
    | Replication still pending
    |
    X Primary A fails
```

If the replica is promoted before receiving the latest write, that write may be missing from the new primary.

This is an important limitation of Redis Cluster failover.

### 🖆 Replication Offset

Redis tracks replication progress using replication offsets.

A replica with a more advanced offset has generally received more of the primary's replication stream.

Redis uses replication state when determining which replicas are suitable candidates for failover.

However, replication offsets do not guarantee that every acknowledged write has reached a replica.

### 🖆 WAIT Command

The `WAIT` command can improve the likelihood that recent writes have reached a specified number of replicas.

Example:

```redis
SET order:101:status paid

WAIT 1 1000
```

This waits for at least one replica to acknowledge the relevant replication offset, with a timeout of up to one second.

Check the result:

* `1` means one replica acknowledged.
* `0` means the requested number of acknowledgments was not reached before timeout.

`WAIT` does not make Redis Cluster strongly consistent or guarantee that an acknowledged write will survive every failover scenario.

Use it as an additional replication safeguard, not as a replacement for a durability strategy.

# 🗁 Manual Failover

Redis Cluster supports manual failover through the `CLUSTER FAILOVER` command.

It is useful during planned maintenance and controlled primary replacement.

Manual failover is initiated from the replica that should become the new primary.

### 🖆 Normal Manual Failover

Connect to the replica:

```bash
redis-cli -c -p 6382
```

Run:

```redis
CLUSTER FAILOVER
```

The normal coordinated failover process generally:

* Contacts the current primary.
* Requests a coordinated handover.
* Allows replication to catch up.
* Coordinates the role change.
* Promotes the replica.
* Updates cluster topology.

This approach is preferred for planned maintenance because it coordinates the handover with the primary.

### 🖆 FORCE Option

```redis
CLUSTER FAILOVER FORCE
```

`FORCE` allows the replica to proceed without completing the normal handshake with its primary.

It still requires cluster authorization.

This option is useful when the primary is unavailable but the administrator wants to initiate a controlled failover.

### 🖆 TAKEOVER Option

```redis
CLUSTER FAILOVER TAKEOVER
```

`TAKEOVER` bypasses the normal cluster authorization process.

The replica takes over the primary role without obtaining the usual majority authorization.

This is an emergency operation with significant consistency implications.

Use it only when the normal cluster coordination process cannot work and the administrator has established that takeover is appropriate.

### 🖆 Failover Options Comparison

| Command | Behavior | Typical use |
| --- | --- | --- |
| `CLUSTER FAILOVER` | Coordinated failover | Planned maintenance |
| `CLUSTER FAILOVER FORCE` | Skips primary handshake but retains cluster authorization | Primary unavailable |
| `CLUSTER FAILOVER TAKEOVER` | Bypasses normal cluster authorization | Exceptional emergency recovery |

Do not use `FORCE` and `TAKEOVER` interchangeably.

# 🗁 Replica Migration

Redis Cluster can migrate replicas between primaries to improve redundancy.

This is useful when one primary loses its replicas while another primary has multiple replicas.

Example:

```text
Before Migration:

Primary A          Primary B
    |                  |
    X                  |
                       |
                   Replica B1
                   Replica B2
```

After replica migration:

```text
Primary A          Primary B
    |                  |
    |                  |
Replica B2          Replica B1
```

The exact replica selected and migration timing depend on cluster state and migration rules.

### 🖆 Cluster Migration Barrier

The `cluster-migration-barrier` setting controls the minimum number of replicas a primary should retain before a replica can migrate away.

Example:

```conf
cluster-migration-barrier 1
```

This means a primary should retain at least one replica before one of its replicas can migrate to another primary.

Replica migration can improve cluster resilience by avoiding primaries with no replicas.

# 🗁 Failure Scenarios

Understanding different failure scenarios is important when designing a production Redis Cluster.

### 🖆 Primary Node Failure

Scenario:

```text
Primary A: Failed
Replica A: Running
Primary B: Running
Primary C: Running
```

Expected behavior:

* Failure detection begins.
* The cluster confirms the failure.
* An eligible replica requests failover authorization.
* The replica is promoted.
* The cluster assigns the failed primary's slots to the new primary.

The cluster can continue serving the affected slots after successful failover.

### 🖆 Replica Node Failure

Scenario:

```text
Primary A: Running
Replica A: Failed
```

The primary continues serving requests.

However, the primary has lost its replica redundancy.

If the primary subsequently fails, automatic recovery may be unavailable until another replica becomes available.

### 🖆 Primary and Its Replica Both Fail

Scenario:

```text
Primary A: Failed
Replica A: Failed
```

The slots assigned to Primary A become unavailable because no surviving node holds an available copy of that shard.

Other shards may remain operational.

The behavior of the entire cluster depends on `cluster-require-full-coverage`.

### 🖆 Majority of Primaries Lost

Scenario:

```text
Primary A: Running
Primary B: Failed
Primary C: Failed
```

Only one of three primary nodes remains available.

The cluster cannot obtain a majority of primary votes for normal failover authorization.

The surviving portion may be unable to perform operations requiring cluster availability.

### 🖆 Network Partition

A network partition divides cluster nodes into groups that cannot communicate.

Example:

```text
Network Partition

Group A                 Group B

Primary A               Primary B
Replica A               Primary C
```

Redis Cluster uses failure detection and majority voting to avoid uncontrolled independent promotions.

The side without a voting majority cannot normally authorize a failover.

Network partitions can also cause temporary unavailability even when the Redis processes themselves are healthy.

# 🗁 Full Coverage Configuration

Redis Cluster has a configuration setting that controls whether the cluster requires all hash slots to be available before serving queries.

### 🖆 cluster-require-full-coverage

Default configuration:

```conf
cluster-require-full-coverage yes
```

With `yes`, the cluster enters a failed state for normal cluster operations when one or more slots are unavailable.

With `no`, the cluster can continue serving requests for available slots even when some slots are unavailable.

Example:

```conf
cluster-require-full-coverage no
```

This setting affects cluster-wide availability behavior.

It does not restore missing data or make unavailable slots accessible.

### 🖆 Comparison

| Setting | Behavior |
| --- | --- |
| `yes` | Requires all slots to be covered |
| `no` | Allows operations for available slots when other slots are unavailable |

Choose the setting according to application requirements.

For applications that need complete dataset availability, full coverage may be preferable.

For applications that can tolerate partial availability, disabling full coverage may allow unaffected shards to continue serving requests.

# 🗁 Recovering a Failed Primary

After a failed primary becomes available again, it must rejoin the cluster.

Redis Cluster handles the topology transition and replication relationship.

A former primary may rejoin as a replica of the currently promoted primary.

Example:

```text
Before Failure:

Primary A
    |
    v
Replica A


During Failover:

Primary A (Failed)

Replica A (Promoted)


After Recovery:

Primary A (Rejoined Replica)
    ^
    |
Replica A (New Primary)
```

The recovered node synchronizes with its current primary.

Its old primary role is not automatically restored simply because the process has restarted.

### 🖆 Inspect the Recovered Node

Connect to the recovered node:

```bash
redis-cli -p 6379
```

Inspect its role:

```redis
ROLE
```

Inspect replication information:

```redis
INFO replication
```

Inspect cluster membership:

```redis
CLUSTER NODES
```

The node should reflect its current cluster role and replication relationship.

# 🗁 Monitor Redis Cluster Failover

Monitoring is essential for detecting failures and understanding failover behavior.

### 🖆 CLUSTER INFO

```redis
CLUSTER INFO
```

Important fields include:

```text
cluster_state
cluster_slots_assigned
cluster_slots_ok
cluster_slots_pfail
cluster_slots_fail
cluster_known_nodes
cluster_size
cluster_current_epoch
cluster_my_epoch
```

### 🖆 CLUSTER NODES

```redis
CLUSTER NODES
```

Inspect:

* Node roles.
* PFAIL and FAIL flags.
* Slot ownership.
* Replication relationships.
* Node connection state.
* Configuration epochs.

### 🖆 CLUSTER SHARDS

```redis
CLUSTER SHARDS
```

Inspect the current shard topology and node roles.

### 🖆 ROLE

```redis
ROLE
```

Displays the current instance role.

Possible roles include:

* `master`
* `slave`
* `sentinel` on Sentinel-enabled Redis processes

The command uses the historical `slave` terminology in its response for replicas.

### 🖆 INFO Replication

```redis
INFO replication
```

Useful information includes:

* Current role.
* Connected replicas.
* Replication offsets.
* Replication link status.
* Replication backlog information.

### 🖆 Redis Logs

Inspect Redis logs for:

* Node timeout events.
* PFAIL and FAIL reports.
* Replica promotion.
* Election attempts.
* Replication synchronization.
* Cluster configuration updates.

Logs provide important context that may not be visible from a single cluster inspection command.

# 🗁 Application Behavior During Failover

Applications must be prepared for temporary errors during failover.

A primary may become unavailable while the cluster changes slot ownership.

During this period, applications may encounter:

* Connection errors.
* Timeout errors.
* `CLUSTERDOWN` responses.
* `MOVED` redirections.
* `ASK` redirections.
* Temporary command failures.

### 🖆 Use Cluster-Aware Clients

A cluster-aware client discovers the cluster topology and routes commands to the correct nodes.

Example using Node.js:

```javascript
import { createCluster } from "redis";

const cluster = createCluster({
  rootNodes: [
    { url: "redis://127.0.0.1:6379" },
    { url: "redis://127.0.0.1:6380" },
    { url: "redis://127.0.0.1:6381" },
  ],
});

cluster.on("error", (error) => {
  console.error("Redis Cluster error:", error);
});

await cluster.connect();

async function getUser(userId) {
  return cluster.get(`user:{${userId}}:profile`);
}

async function updateUser(userId, profile) {
  return cluster.set(
    `user:{${userId}}:profile`,
    JSON.stringify(profile)
  );
}

await cluster.close();
```

### 🖆 Retry Strategy

Applications should implement a controlled retry strategy for transient failures.

A practical strategy includes:

* Bounded retry attempts.
* Exponential backoff.
* Randomized jitter.
* Connection recovery.
* Topology refresh through the client.
* Operation timeouts.
* Idempotent application operations.

Do not blindly retry every failed write.

A connection failure can occur after Redis executes a command but before the application receives its response.

The application may not know whether the operation succeeded.

Use idempotency keys or other application-level safeguards for operations that must not be applied twice.

### 🖆 Idempotency Example

Instead of applying an order payment repeatedly, store a unique payment operation identifier and make processing conditional on that identifier.

```text
payment:operation:payment-101
```

The application should ensure that processing the same operation again does not create another payment effect.

Redis Cluster failover alone does not provide exactly-once application processing.

# 🗁 Failover Configuration Reference

| Setting | Purpose |
| --- | --- |
| `cluster-node-timeout` | Failure detection timeout |
| `cluster-replica-validity-factor` | Replica failover eligibility timing factor |
| `cluster-migration-barrier` | Controls replica migration protection |
| `cluster-require-full-coverage` | Controls behavior when slots are unavailable |
| `cluster-allow-reads-when-down` | Controls reads when the cluster is down |
| `cluster-replica-no-failover` | Prevents a configured replica from initiating failover where supported |

Configuration availability and behavior can vary by Redis release.

Check the configuration documentation for the installed Redis version before changing production settings.

# 🗁 Hands-on Practice

### 🖆 Exercise: Observe Automatic Failover

Requirements:

* Start a six-node Redis Cluster.
* Confirm three primaries and three replicas.
* Identify the replica belonging to Primary A.
* Write sample data to Primary A's slots.
* Stop Primary A.
* Monitor cluster state.
* Observe replica promotion.
* Verify that the promoted replica owns the previous slots.

Useful commands:

```redis
CLUSTER INFO

CLUSTER NODES

CLUSTER SHARDS

ROLE

INFO replication
```

### 🖆 Exercise: Manual Failover

Requirements:

* Restart the cluster after the previous exercise.
* Connect to a replica.
* Run `CLUSTER FAILOVER`.
* Verify the role transition.
* Inspect slot ownership.
* Confirm that the former primary rejoins correctly.

### 🖆 Exercise: Test Replica Failure

Requirements:

* Stop one replica.
* Confirm that its primary remains operational.
* Inspect replication status.
* Restore the replica.
* Verify that replication resumes.

### 🖆 Exercise: Test Full Coverage

Requirements:

* Create a disposable cluster.
* Stop a primary and its replica.
* Observe the cluster state with full coverage enabled.
* Repeat with full coverage disabled.
* Compare access to unaffected slots.

### 🖆 Exercise: Test Application Recovery

Requirements:

* Connect a Node.js cluster client.
* Execute reads and writes.
* Trigger a primary failure.
* Observe connection and command errors.
* Verify client recovery and topology updates.
* Implement bounded retries with jitter.

### 🖆 Exercise: Observe Replication Lag

Requirements:

* Generate writes on a primary.
* Inspect replication offsets.
* Compare primary and replica progress.
* Experiment with `WAIT`.
* Observe the result when a replica is unavailable.

Perform failure experiments only in a disposable development environment.

# 🗁 Knowledge Check

* What is Redis Cluster failover?
* What is the difference between PFAIL and FAIL?
* What does `cluster-node-timeout` control?
* How does automatic failover work?
* Why does Redis Cluster require a voting majority?
* How many primary votes are required in a cluster with five primaries?
* Why can asynchronous replication cause data loss during failover?
* What does the `WAIT` command accomplish?
* What is the difference between normal failover and `FORCE`?
* Why is `TAKEOVER` considered an exceptional operation?
* What is replica migration?
* What does `cluster-migration-barrier` control?
* What happens if both a primary and its replica fail?
* What happens when a cluster loses its primary voting majority?
* What does `cluster-require-full-coverage` control?
* How does a recovered primary rejoin the cluster?
* Why should applications use cluster-aware clients?
* Why should failed writes not always be retried blindly?

# 🗁 Key Takeaways

* Redis Cluster performs automatic failover using its own failure detection and voting mechanisms.
* PFAIL indicates a possible failure; FAIL indicates a cluster-confirmed failure.
* An eligible replica can be promoted when its primary becomes unavailable.
* Normal failover requires authorization from a majority of primary nodes.
* Asynchronous replication means some acknowledged writes may be lost during failover.
* `WAIT` improves replication acknowledgment but does not provide strong consistency.
* `CLUSTER FAILOVER` supports normal, forced, and takeover procedures.
* Replica migration can improve redundancy across primaries.
* `cluster-require-full-coverage` determines whether unavailable slots affect overall cluster operation.
* Recovered nodes synchronize with their current primary.
* Cluster-aware clients and application-level retry strategies are essential.
* Failover improves availability but does not replace independent backups.

# 🗁 Further Reading

* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Redis Cluster Scaling and Management](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [CLUSTER FAILOVER](https://redis.io/docs/latest/commands/cluster-failover/)
* [CLUSTER INFO](https://redis.io/docs/latest/commands/cluster-info/)
* [CLUSTER NODES](https://redis.io/docs/latest/commands/cluster-nodes/)
* [WAIT](https://redis.io/docs/latest/commands/wait/)
* [ROLE](https://redis.io/docs/latest/commands/role/)
* [Redis Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
* [Redis Configuration](https://redis.io/docs/latest/operate/oss_and_stack/management/config/)
