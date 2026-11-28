# Redis Cluster Management

Redis Cluster management involves monitoring cluster health, managing nodes, redistributing hash slots, maintaining replicas, handling failures, upgrading Redis instances, and ensuring reliable data recovery.

A Redis Cluster is a distributed system. Managing it requires understanding both individual Redis instances and the cluster-wide topology.

This document covers cluster inspection, node management, resharding, rebalancing, maintenance, backups, monitoring, security, troubleshooting, and operational best practices.

# 🗁 Redis Cluster Management Overview

A Redis Cluster distributes its dataset across multiple primary nodes.

Each primary owns a subset of the 16,384 hash slots, while replicas maintain copies of primary data.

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

Cluster management focuses on maintaining:

* Healthy cluster topology.
* Complete hash slot coverage.
* Appropriate data distribution.
* Primary-replica relationships.
* Replication health.
* Network connectivity.
* Persistence and backups.
* Application availability.
* Capacity and performance.

# 🗁 Inspect Redis Cluster Health

Redis provides commands for inspecting cluster topology and health.

### 🖆 CLUSTER INFO

```redis
CLUSTER INFO
```

Example output:

```text
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:6
cluster_size:3
cluster_current_epoch:12
```

Important fields:

| Field | Meaning |
| --- | --- |
| `cluster_state` | Overall cluster state |
| `cluster_slots_assigned` | Number of assigned hash slots |
| `cluster_slots_ok` | Number of healthy slots |
| `cluster_slots_pfail` | Slots associated with possibly failing nodes |
| `cluster_slots_fail` | Slots associated with failed nodes |
| `cluster_known_nodes` | Number of known cluster nodes |
| `cluster_size` | Number of primary nodes serving slots |
| `cluster_current_epoch` | Current cluster configuration epoch |

A healthy cluster normally reports:

```text
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
```

### 🖆 CLUSTER NODES

```redis
CLUSTER NODES
```

This command displays detailed information about every known node.

Example:

```text
node-a 127.0.0.1:6379@16379 master - 0 0 1 connected 0-5460

node-b 127.0.0.1:6380@16380 master - 0 0 2 connected 5461-10922

node-c 127.0.0.1:6381@16381 master - 0 0 3 connected 10923-16383

node-d 127.0.0.1:6382@16382 slave node-a 0 0 4 connected

node-e 127.0.0.1:6383@16383 slave node-b 0 0 5 connected

node-f 127.0.0.1:6384@16384 slave node-c 0 0 6 connected
```

Important fields include:

* Node ID.
* Node address.
* Node flags.
* Primary ID for replicas.
* Ping and pong timestamps.
* Configuration epoch.
* Connection state.
* Assigned hash slots.

### 🖆 CLUSTER SHARDS

```redis
CLUSTER SHARDS
```

Displays structured information about shards and their nodes.

Use it when inspecting:

* Primary nodes.
* Replica nodes.
* Slot ranges.
* Shard topology.

It is generally preferable to older topology interfaces when supported by the installed Redis version.

### 🖆 CLUSTER SLOTS

```redis
CLUSTER SLOTS
```

Displays hash slot ranges and the nodes responsible for them.

This is an older topology inspection interface. Newer clients and administration tools may prefer `CLUSTER SHARDS`.

### 🖆 CLUSTER MYID

```redis
CLUSTER MYID
```

Returns the ID of the current Redis Cluster node.

Node IDs are important when adding, removing, or identifying specific nodes.

# 🗁 Redis Cluster Command-Line Management

Redis provides cluster management functionality through `redis-cli --cluster`.

Connect to a cluster seed node:

```bash
redis-cli -c -p 6379
```

For administrative operations, use the cluster management subcommands.

### 🖆 Available Management Commands

| Command | Purpose |
| --- | --- |
| `check` | Check cluster consistency and topology |
| `info` | Display cluster information |
| `fix` | Attempt to repair certain cluster inconsistencies |
| `reshard` | Move hash slots between primary nodes |
| `rebalance` | Redistribute slots across primary nodes |
| `add-node` | Add a node to the cluster |
| `del-node` | Remove a node from the cluster |
| `call` | Execute a command on cluster nodes |
| `set-timeout` | Configure cluster node timeout through the management tool |

The exact options available can vary by Redis CLI version.

Inspect command usage:

```bash
redis-cli --cluster help
```

# 🗁 Check Cluster Consistency

The cluster check command inspects cluster topology and slot assignment consistency.

```bash
redis-cli --cluster check 127.0.0.1:6379
```

It can help identify:

* Missing slots.
* Slot ownership inconsistencies.
* Unreachable nodes.
* Incomplete topology information.
* Cluster configuration problems.

A healthy cluster should have all 16,384 slots assigned and available.

Run cluster checks regularly and after significant topology changes.

# 🗁 Get Cluster Information

The cluster information command displays cluster-level information.

```bash
redis-cli --cluster info 127.0.0.1:6379
```

For detailed node-level information, use:

```bash
redis-cli -p 6379 INFO
```

For replication information:

```bash
redis-cli -p 6379 INFO replication
```

These commands help administrators understand the current topology and replication state.

# 🗁 Add a New Node

Redis Cluster supports adding new primary or replica nodes.

Adding a node increases the available cluster capacity, but it does not automatically redistribute existing data.

### 🖆 Prepare the New Node

Start a new Redis instance with cluster mode enabled.

Example:

```conf
port 6385

cluster-enabled yes

cluster-config-file nodes.conf

cluster-node-timeout 5000

appendonly yes

dir /var/lib/redis/6385
```

Ensure the new node has:

* A unique client port.
* A unique data directory.
* Cluster bus connectivity.
* Correct advertised network addresses.
* Appropriate authentication.
* Persistent configuration.

### 🖆 Add a New Primary

Run:

```bash
redis-cli --cluster add-node \
192.168.1.20:6385 \
192.168.1.10:6379
```

The first address is the new node.

The second address is an existing cluster node used for discovery.

Adding the node makes it a cluster member, but it initially owns no hash slots.

### 🖆 Verify the New Node

```bash
redis-cli --cluster check 192.168.1.10:6379
```

Inspect topology:

```redis
CLUSTER NODES
```

The new node should appear as a primary without assigned slots.

# 🗁 Add a Replica Node

A new replica can be added to an existing primary.

First, identify the primary node ID:

```redis
CLUSTER NODES
```

Then add the new Redis instance:

```bash
redis-cli --cluster add-node \
192.168.1.20:6385 \
192.168.1.10:6379 \
--cluster-replica \
--cluster-master-id <PRIMARY_NODE_ID>
```

The new node joins as a replica of the specified primary.

The `--cluster-replica` option is the modern terminology used by current Redis CLI versions. Older versions may use `--cluster-slave`.

Verify the relationship:

```redis
CLUSTER NODES
```

The new node should reference its primary's node ID.

# 🗁 Remove a Node

Redis Cluster supports removing nodes through `redis-cli --cluster del-node`.

Before removing a primary, its hash slots must be transferred to other primaries.

### 🖆 Remove a Replica

Identify the replica node ID:

```redis
CLUSTER NODES
```

Remove it:

```bash
redis-cli --cluster del-node \
192.168.1.10:6379 \
<REPLICA_NODE_ID>
```

This removes the replica from the cluster.

### 🖆 Remove a Primary

A primary cannot be safely removed while it still owns hash slots.

The correct process is:

* Identify the primary.
* Transfer its hash slots to other primaries.
* Verify that the primary owns no slots.
* Remove the node.
* Verify cluster health.

Remove the primary:

```bash
redis-cli --cluster del-node \
192.168.1.10:6379 \
<PRIMARY_NODE_ID>
```

Verify:

```bash
redis-cli --cluster check 192.168.1.10:6379
```

Do not remove a primary before its data has been redistributed.

# 🗁 Redis Cluster Resharding

Resharding is the process of moving hash slots from one primary node to another.

It is commonly performed when:

* A new primary is added.
* A node is removed.
* Data distribution becomes uneven.
* Capacity requirements change.
* A primary needs to be replaced.

Example:

```text
Before Resharding:

Primary A: 0-5460
Primary B: 5461-10922
Primary C: 10923-16383
```

Suppose a new primary D is added.

After resharding:

```text
Primary A: 0-4095
Primary B: 4096-8191
Primary C: 8192-12287
Primary D: 12288-16383
```

The example illustrates balanced slot ranges, not a mandatory distribution strategy.

### 🖆 Reshard Command

Run:

```bash
redis-cli --cluster reshard 127.0.0.1:6379
```

The tool asks for:

* Number of slots to move.
* Destination node ID.
* Source node IDs.
* Confirmation of the proposed migration.

For example, move 1,000 slots to a new primary.

```text
How many slots do you want to move?
1000
```

Select the destination node ID and source nodes as prompted.

Review the proposed slot movement before confirming.

### 🖆 Resharding Process

Redis Cluster migrates keys between nodes using slot migration operations.

The process involves:

* Marking a slot as importing on the destination.
* Marking a slot as migrating on the source.
* Moving keys to the destination.
* Updating slot ownership.
* Propagating the new topology.

During migration, clients may receive `ASK` redirections.

After slot ownership changes, clients may receive `MOVED` redirections.

A cluster-aware client handles these redirections.

### 🖆 Important Resharding Considerations

* Resharding moves data and consumes network resources.
* Large migrations can affect application latency.
* Monitor memory and CPU on source and destination nodes.
* Ensure the destination has sufficient capacity.
* Avoid running multiple disruptive maintenance operations simultaneously.
* Verify slot ownership after migration.

# 🗁 Redis Cluster Rebalancing

Rebalancing redistributes hash slots across primary nodes to achieve a more balanced slot distribution.

It is useful after adding or removing primary nodes.

### 🖆 Rebalance Command

```bash
redis-cli --cluster rebalance 127.0.0.1:6379
```

Redis CLI calculates a proposed distribution and can migrate slots to improve balance.

Review the proposed changes before applying them.

### 🖆 Rebalance Options

Common options include:

```bash
redis-cli --cluster rebalance 127.0.0.1:6379 \
--cluster-use-empty-masters
```

This allows empty primary nodes to participate in rebalancing.

Another useful option is:

```bash
redis-cli --cluster rebalance 127.0.0.1:6379 \
--cluster-threshold 5
```

The threshold influences how much imbalance is tolerated before rebalancing is performed.

Exact options and behavior should be checked with:

```bash
redis-cli --cluster help
```

### 🖆 Slot Balance vs Data Balance

Equal slot counts do not guarantee equal data distribution.

For example:

| Primary | Slots | Stored Data |
| --- | ---: | ---: |
| A | 5,461 | 20 GB |
| B | 5,461 | 8 GB |
| C | 5,462 | 12 GB |

Even though slot counts are almost identical, the amount of stored data differs.

Workload distribution can also differ because some keys receive significantly more traffic than others.

Consider:

* Slot distribution.
* Memory consumption.
* Key sizes.
* Request volume.
* CPU utilization.
* Network traffic.
* Hot keys.

# 🗁 Cluster Repair

Redis CLI provides a `fix` command for certain cluster inconsistencies.

Example:

```bash
redis-cli --cluster fix 127.0.0.1:6379
```

The tool may attempt to repair issues such as inconsistent or unassigned slot ownership.

However, it should not be treated as a universal recovery command.

Before using it:

* Inspect the cluster state.
* Identify affected nodes.
* Determine whether data is available elsewhere.
* Take appropriate backups.
* Understand the proposed repair.
* Review the tool's output.

Do not use automatic repair as a substitute for understanding the underlying failure.

# 🗁 Redis Cluster Maintenance

Maintenance operations should minimize service disruption and preserve data availability.

### 🖆 Planned Node Maintenance

A typical primary maintenance procedure is:

* Verify cluster health.
* Identify its replica.
* Confirm the replica is synchronized.
* Perform a coordinated manual failover from the replica.
* Verify the new primary.
* Maintain or upgrade the former primary.
* Rejoin the recovered node as a replica.
* Verify replication.
* Confirm cluster health.

This reduces the risk of unnecessarily losing availability during planned maintenance.

### 🖆 Restarting a Replica

A replica can generally be restarted without transferring primary ownership.

Before restarting:

* Check its primary's health.
* Confirm other replicas or redundancy are available where required.
* Record current replication status.
* Restart the replica.
* Verify that it reconnects and synchronizes.

### 🖆 Restarting a Primary

Restarting a primary requires more care.

If the primary is unavailable long enough, automatic failover may promote its replica.

After restart, the former primary may rejoin as a replica.

Always inspect the current topology before assuming that a restarted node has retained its previous role.

# 🗁 Redis Cluster Backup and Recovery

Redis Cluster stores data across multiple primary nodes.

Backing up only one primary does not capture the entire dataset.

A backup strategy must account for every shard and the consistency requirements of the application.

### 🖆 Persistence on Every Node

Configure persistence on each primary and replica according to recovery requirements.

Example:

```conf
appendonly yes

appendfsync everysec

save 900 1

save 300 10

save 60 10000
```

RDB and AOF have different recovery characteristics.

AOF records write operations, while RDB stores point-in-time snapshots.

### 🖆 Back Up Redis Data

Identify each node's persistence directory:

```redis
CONFIG GET dir

CONFIG GET dbfilename

CONFIG GET appenddirname
```

Back up the relevant RDB and AOF files according to a tested backup procedure.

For multipart AOF, preserve the complete AOF directory and its manifest relationships.

Do not copy actively changing files as though they automatically represent a consistent snapshot.

Use a coordinated snapshot or another supported backup procedure appropriate to the deployment.

### 🖆 Backup Considerations

A useful Redis Cluster backup plan should include:

* Data from every primary shard.
* Appropriate persistence files.
* Cluster topology information.
* Redis configuration files.
* Authentication and access configuration.
* Backup timestamps.
* Recovery procedures.
* Off-host or independent backup storage.

Replicas can provide additional copies of data, but they do not replace independent backups.

### 🖆 Recovery Planning

A recovery procedure should define:

* Which node or shard is being restored.
* Whether the cluster is operational.
* How slot ownership will be restored.
* How replicas will be synchronized.
* How application traffic will be restored.
* How data consistency will be validated.

Test recovery regularly rather than assuming that successful backups guarantee successful restoration.

# 🗁 Redis Cluster Monitoring

Monitoring helps identify capacity problems, replication lag, node failures, and performance degradation.

### 🖆 Cluster Health Metrics

Monitor:

| Metric | Purpose |
| --- | --- |
| Cluster state | Overall cluster health |
| Assigned slots | Slot coverage |
| Failed slots | Unavailable hash slots |
| Known nodes | Cluster membership |
| Primary count | Number of active primaries |
| Replica count | Replication redundancy |
| Replication lag | Replica synchronization delay |
| Memory usage | Capacity planning |
| CPU usage | Processing capacity |
| Command latency | Application performance |
| Network throughput | Inter-node and client traffic |
| Connection count | Connection pressure |
| Evicted keys | Memory pressure and eviction behavior |

### 🖆 Useful Redis Commands

Inspect general server statistics:

```redis
INFO
```

Inspect memory:

```redis
INFO memory
```

Inspect replication:

```redis
INFO replication
```

Inspect command statistics:

```redis
INFO commandstats
```

Inspect client connections:

```redis
CLIENT LIST
```

Inspect slow commands:

```redis
SLOWLOG GET 20
```

Inspect latency monitoring:

```redis
LATENCY LATEST
```

These commands provide useful diagnostic information.

### 🖆 Monitoring Tools

Common monitoring options include:

* Redis Insight.
* Prometheus with a Redis exporter.
* Grafana.
* Datadog.
* New Relic.
* Redis Cloud monitoring where applicable.

For production deployments, monitoring should cover every node rather than only a single seed node.

# 🗁 Redis Cluster Performance Management

Cluster performance depends on data distribution, key design, node capacity, and application access patterns.

### 🖆 Identify Hot Keys

A hot key receives significantly more requests than other keys.

For example:

```text
global:visitor-count
```

If thousands of clients repeatedly access one key, the node responsible for that key can become overloaded.

Potential strategies include:

* Application-level aggregation.
* Local caching.
* Key partitioning.
* Sharded counters.
* Reducing unnecessary reads and writes.

Partitioning a key requires careful handling of aggregation and consistency.

### 🖆 Identify Hot Slots

A hot slot contains keys that collectively receive disproportionate traffic.

Redis Cluster distributes slots across primaries, but it cannot automatically guarantee equal request distribution.

Inspect slot ownership:

```redis
CLUSTER SLOTS
```

Inspect keys on a specific slot owner:

```redis
CLUSTER COUNTKEYSINSLOT 1234

CLUSTER GETKEYSINSLOT 1234 10
```

These commands operate on the node handling the command. To inspect a remote slot owner, connect to that owner.

Use `SCAN` for incremental key inspection rather than running `KEYS *` on a production node.

### 🖆 Memory Management

Inspect memory usage:

```redis
INFO memory
```

Inspect memory for a particular key:

```redis
MEMORY USAGE user:101:profile
```

Important considerations:

* Key count.
* Average key size.
* Memory fragmentation.
* Replication overhead.
* Persistence operations.
* Eviction policy.
* Available system memory.

Redis Cluster nodes need sufficient memory for their own data and operational overhead.

### 🖆 Eviction Policy

Example configuration:

```conf
maxmemory 4gb

maxmemory-policy allkeys-lru
```

The selected eviction policy affects how Redis handles memory pressure.

Redis Cluster does not create one global memory limit across all nodes. Each Redis instance manages its own memory.

# 🗁 Redis Cluster Security Management

Cluster security should cover both client access and internal node communication.

### 🖆 Authentication

Use Redis ACL users with narrowly scoped permissions.

Inspect users:

```redis
ACL LIST
```

Inspect the current user:

```redis
ACL WHOAMI
```

Avoid giving application users unrestricted administrative access.

### 🖆 Network Security

* Restrict client ports to authorized application networks.
* Restrict cluster bus ports to cluster members.
* Use private network connectivity.
* Avoid exposing Redis directly to the public internet.
* Configure correct advertised addresses.

### 🖆 TLS

Redis supports TLS configurations for encrypted client connections and cluster communication when built and configured appropriately.

Relevant settings include:

```conf
tls-port 6379

port 0

tls-cluster yes

tls-replication yes
```

TLS certificate, key, and CA configuration must also be supplied.

The example disables the plaintext port and enables TLS on the configured client port.

Verify the TLS capabilities and configuration requirements of the installed Redis release.

### 🖆 Audit and Access Management

Regularly review:

* ACL users.
* User permissions.
* Password rotation.
* Network access rules.
* TLS certificate expiration.
* Administrative access.
* Redis configuration changes.

# 🗁 Redis Cluster Upgrade Strategy

Redis Cluster upgrades should be planned carefully to maintain compatibility and availability.

### 🖆 Upgrade Preparation

Before upgrading:

* Inspect the current cluster state.
* Verify all slots are healthy.
* Confirm replication health.
* Back up every shard.
* Review release notes.
* Check configuration compatibility.
* Test the upgrade in a staging environment.

### 🖆 Rolling Upgrade

A rolling upgrade updates nodes gradually rather than restarting the entire cluster simultaneously.

A typical strategy is:

* Upgrade one replica.
* Verify that it rejoins and synchronizes.
* Coordinate a failover if upgrading its primary.
* Upgrade the former primary.
* Verify the new replica relationship.
* Continue with the remaining shards.
* Confirm cluster health after completion.

The exact sequence depends on the Redis version, deployment architecture, and availability requirements.

Avoid upgrading every primary and replica at the same time.

# 🗁 Redis Cluster Troubleshooting

### 🖆 Cluster State Is FAIL

Inspect:

```redis
CLUSTER INFO
```

Check:

* Slot coverage.
* Primary availability.
* Replica status.
* Cluster bus connectivity.
* Node failure reports.

### 🖆 Missing Hash Slots

Inspect:

```redis
CLUSTER INFO

CLUSTER SLOTS

CLUSTER NODES
```

Determine why the slots are unassigned or unavailable.

Do not manually assign slots until the existing data ownership and recovery implications are understood.

### 🖆 Node Cannot Join the Cluster

Check:

* `cluster-enabled yes`.
* Client port availability.
* Cluster bus connectivity.
* Advertised IP and port.
* Authentication compatibility.
* Existing cluster state.
* Unique node identity and data directory.

### 🖆 Resharding Is Slow

Potential causes:

* Large keys.
* High network latency.
* Heavy application traffic.
* Insufficient destination memory.
* CPU contention.
* Too many concurrent operations.

Reduce migration pressure where possible and monitor both source and destination nodes.

### 🖆 Replication Lag

Inspect:

```redis
INFO replication
```

Check:

* Replica link status.
* Primary and replica offsets.
* Network throughput.
* CPU utilization.
* Disk activity.
* Replication backlog.

### 🖆 MOVED and ASK Responses

`MOVED` indicates that the slot's current owner is another node.

`ASK` indicates a temporary redirection during slot migration.

Cluster-aware clients should handle both responses.

### 🖆 Memory Imbalance

Inspect:

```redis
INFO memory
```

Compare memory usage across primary nodes.

Remember that balanced slot counts do not guarantee balanced memory consumption.

# 🗁 Redis Cluster Operational Checklist

### 🖆 Daily Operations

* Check cluster state.
* Check slot coverage.
* Verify all expected nodes are connected.
* Inspect replication health.
* Monitor memory and CPU.
* Review error logs.
* Check application latency.
* Review failed connections and timeouts.

### 🖆 Weekly Operations

* Review capacity trends.
* Inspect hot keys and hot slots.
* Review slow commands.
* Check persistence health.
* Review backup completion.
* Verify monitoring alerts.
* Investigate unusual eviction activity.

### 🖆 Monthly Operations

* Test backup restoration.
* Review security configuration.
* Review ACL permissions.
* Check Redis version and upgrade requirements.
* Test failover procedures.
* Review capacity plans.
* Validate disaster recovery documentation.

# 🗁 Practical Redis Cluster Administration Lab

This lab combines the major management operations.

### 🖆 Initial Environment

Create a six-node cluster:

```text
Primary A: 6379
Primary B: 6380
Primary C: 6381

Replica A: 6382
Replica B: 6383
Replica C: 6384
```

Create the cluster:

```bash
redis-cli --cluster create \
127.0.0.1:6379 \
127.0.0.1:6380 \
127.0.0.1:6381 \
127.0.0.1:6382 \
127.0.0.1:6383 \
127.0.0.1:6384 \
--cluster-replicas 1
```

### 🖆 Verify Cluster Health

```bash
redis-cli --cluster check 127.0.0.1:6379
```

Inspect:

```redis
CLUSTER INFO

CLUSTER NODES

CLUSTER SHARDS
```

### 🖆 Add a New Primary

Start another Redis instance on port `6385`.

Add it:

```bash
redis-cli --cluster add-node \
127.0.0.1:6385 \
127.0.0.1:6379
```

Verify the node appears in the cluster.

### 🖆 Rebalance Slots

```bash
redis-cli --cluster rebalance 127.0.0.1:6379
```

Review the proposed distribution and confirm the operation when appropriate.

### 🖆 Add a Replica

Start another Redis instance on port `6386`.

Identify a primary node ID:

```redis
CLUSTER NODES
```

Add the new replica:

```bash
redis-cli --cluster add-node \
127.0.0.1:6386 \
127.0.0.1:6379 \
--cluster-replica \
--cluster-master-id <PRIMARY_NODE_ID>
```

Verify the relationship.

### 🖆 Test Failover

Connect to a replica:

```bash
redis-cli -c -p 6382
```

Run:

```redis
CLUSTER FAILOVER
```

Verify the new topology.

### 🖆 Remove a Replica

Identify the replica node ID:

```redis
CLUSTER NODES
```

Remove it:

```bash
redis-cli --cluster del-node \
127.0.0.1:6379 \
<REPLICA_NODE_ID>
```

Verify the cluster again.

### 🖆 Final Health Check

```bash
redis-cli --cluster check 127.0.0.1:6379
```

Confirm:

* All 16,384 slots are assigned.
* All expected primaries are available.
* Replica relationships are correct.
* No unexpected failed nodes exist.
* Application connectivity works.

# 🗁 Knowledge Check

* What is the purpose of Redis Cluster management?
* What information does `CLUSTER INFO` provide?
* What is the difference between `CLUSTER NODES` and `CLUSTER SHARDS`?
* How can you add a primary node?
* Why does adding a primary not automatically redistribute existing data?
* How can you add a replica?
* Why must slots be migrated before removing a primary?
* What is Redis Cluster resharding?
* What is the purpose of rebalancing?
* Why do equal slot counts not guarantee equal data distribution?
* What does `redis-cli --cluster fix` attempt to do?
* Why should cluster backups cover every shard?
* What metrics should be monitored in a production cluster?
* What is a hot key?
* What is a hot slot?
* How should Redis Cluster nodes be upgraded?
* Why should Redis Cluster maintenance include failover testing?

# 🗁 Key Takeaways

* Redis Cluster management covers topology, nodes, slots, replicas, performance, and recovery.
* `CLUSTER INFO`, `CLUSTER NODES`, and `CLUSTER SHARDS` are essential inspection commands.
* `redis-cli --cluster` provides tools for checking, adding, removing, rebalancing, and resharding nodes.
* Adding a node does not automatically move existing data.
* Primary nodes must have their slots migrated before removal.
* Resharding moves slots, while rebalancing aims to distribute them more evenly.
* Balanced slot counts do not guarantee balanced memory or workload.
* Backups must account for every primary shard.
* Monitoring should cover all nodes and replication relationships.
* Security requires authentication, network restrictions, and appropriate TLS configuration.
* Planned maintenance and upgrades should preserve redundancy.
* Regular failover and restore testing are essential operational practices.

# 🗁 Further Reading

* [Redis Cluster Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Redis CLI Cluster Management](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [CLUSTER INFO](https://redis.io/docs/latest/commands/cluster-info/)
* [CLUSTER NODES](https://redis.io/docs/latest/commands/cluster-nodes/)
* [CLUSTER SHARDS](https://redis.io/docs/latest/commands/cluster-shards/)
* [CLUSTER ADDSLOTS](https://redis.io/docs/latest/commands/cluster-addslots/)
* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
* [Redis Monitoring](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)
