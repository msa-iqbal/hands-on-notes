# Redis Cluster Configuration

Redis Cluster configuration involves preparing Redis instances, enabling cluster mode, configuring network communication, creating the cluster, assigning hash slots, and verifying cluster health.

A properly configured cluster distributes data across multiple primary nodes and uses replicas to provide high availability.

This document covers Redis Cluster configuration files, cluster creation, authentication, networking, Docker deployment, Node.js connectivity, troubleshooting, and operational best practices.

# 🗁 Redis Cluster Configuration Overview

A Redis Cluster consists of multiple Redis instances communicating through a cluster bus.

A practical development environment can use six Redis instances:

* Three primary nodes.
* Three replica nodes.
* One replica for each primary.

Example topology:

```text
                  Redis Cluster
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       Primary A     Primary B     Primary C
       Port 6379     Port 6380     Port 6381
          |             |             |
          v             v             v
       Replica A     Replica B     Replica C
       Port 6382     Port 6383     Port 6384
```

Each primary owns a portion of the 16,384 hash slots.

Each replica follows one primary and maintains a copy of its assigned dataset.

# 🗁 Requirements Before Configuration

Before creating a Redis Cluster, prepare the following:

* Redis installed on all participating servers.
* Multiple Redis instances with unique ports.
* Cluster mode enabled on every instance.
* Network connectivity between cluster nodes.
* Cluster bus ports accessible between nodes.
* Persistent configuration and data directories.
* Appropriate authentication and access controls.
* A cluster-aware Redis client.

For a production environment, distribute nodes across independent machines or failure domains.

Running all six instances on one machine is useful for learning but does not provide protection against machine failure.

# 🗁 Redis Cluster Configuration File

Redis Cluster uses the normal Redis configuration file with additional cluster-related settings.

Example configuration:

```conf
port 6379

bind 0.0.0.0

protected-mode yes

daemonize yes

dir /var/lib/redis/6379

dbfilename dump.rdb

appendonly yes

appenddirname appendonlydir

cluster-enabled yes

cluster-config-file nodes-6379.conf

cluster-node-timeout 5000

cluster-require-full-coverage yes

cluster-allow-reads-when-down no

cluster-replica-validity-factor 10

cluster-migration-barrier 1
```

The exact settings should reflect the deployment environment.

### 🖆 Configuration Explanation

| Directive | Purpose |
| --- | --- |
| `port` | Redis client listening port |
| `bind` | Network interfaces Redis listens on |
| `protected-mode` | Provides additional protection against unintended exposure |
| `daemonize` | Runs Redis as a background process |
| `dir` | Working directory for persistence and related files |
| `dbfilename` | RDB snapshot filename |
| `appendonly` | Enables AOF persistence |
| `appenddirname` | Directory used for multipart AOF files |
| `cluster-enabled` | Enables Redis Cluster mode |
| `cluster-config-file` | Stores automatically maintained cluster node configuration |
| `cluster-node-timeout` | Node timeout used for cluster failure detection |
| `cluster-require-full-coverage` | Controls whether the cluster accepts queries when some slots are unavailable |
| `cluster-allow-reads-when-down` | Controls reads when the cluster is marked down |
| `cluster-replica-validity-factor` | Influences replica eligibility for automatic failover |
| `cluster-migration-barrier` | Controls replica migration behavior when a primary lacks sufficient replicas |

### 🖆 Important Configuration Notes

`cluster-config-file` is maintained by Redis.

It is not an ordinary application configuration file. Redis updates it automatically to store cluster state.

Do not manually edit this file while Redis is running.

The configuration file and the cluster node configuration file serve different purposes.

# 🗁 Cluster Node Ports

Each Redis instance requires a client port and a cluster bus port.

By default, the cluster bus port is calculated as:

\[
\text{Cluster Bus Port} = \text{Redis Port} + 10000
\]

Example:

| Node | Client Port | Cluster Bus Port |
| --- | ---: | ---: |
| Primary A | 6379 | 16379 |
| Primary B | 6380 | 16380 |
| Primary C | 6381 | 16381 |
| Replica A | 6382 | 16382 |
| Replica B | 6383 | 16383 |
| Replica C | 6384 | 16384 |

The client port handles application and administrative connections.

The cluster bus port handles internal cluster communication.

Cluster nodes must be able to communicate with one another over the required network paths.

### 🖆 Network Connectivity

A production cluster needs:

* Client port connectivity from authorized application networks.
* Cluster bus connectivity between cluster nodes.
* Replication connectivity between primaries and replicas.
* Administrative connectivity from trusted management systems.

Restrict cluster bus ports to trusted cluster members.

Do not expose Redis cluster communication ports indiscriminately to public networks.

# 🗁 Configure Multiple Redis Instances

For a local development environment, create separate directories for each Redis instance.

Example:

```bash
mkdir -p ~/redis-cluster/6379
mkdir -p ~/redis-cluster/6380
mkdir -p ~/redis-cluster/6381
mkdir -p ~/redis-cluster/6382
mkdir -p ~/redis-cluster/6383
mkdir -p ~/redis-cluster/6384
```

Each instance needs its own configuration file.

### 🖆 Primary A Configuration

Create `6379/redis.conf`:

```conf
port 6379

bind 127.0.0.1

protected-mode yes

daemonize yes

dir /home/user/redis-cluster/6379

dbfilename dump.rdb

appendonly yes

appenddirname appendonlydir

cluster-enabled yes

cluster-config-file nodes.conf

cluster-node-timeout 5000
```

### 🖆 Primary B Configuration

Create `6380/redis.conf`:

```conf
port 6380

bind 127.0.0.1

protected-mode yes

daemonize yes

dir /home/user/redis-cluster/6380

dbfilename dump.rdb

appendonly yes

appenddirname appendonlydir

cluster-enabled yes

cluster-config-file nodes.conf

cluster-node-timeout 5000
```

### 🖆 Primary C Configuration

Create `6381/redis.conf`:

```conf
port 6381

bind 127.0.0.1

protected-mode yes

daemonize yes

dir /home/user/redis-cluster/6381

dbfilename dump.rdb

appendonly yes

appenddirname appendonlydir

cluster-enabled yes

cluster-config-file nodes.conf

cluster-node-timeout 5000
```

### 🖆 Replica Configurations

Create similar configuration files for ports `6382`, `6383`, and `6384`.

Each instance must have:

* Its own port.
* Its own working directory.
* Its own cluster configuration file.
* Its own persistence files.

The cluster creation process will assign primary and replica relationships.

The examples use `127.0.0.1` because they are intended for a local development environment. Production nodes need appropriate private network addresses and advertised addresses.

# 🗁 Start Redis Cluster Nodes

Start all six instances:

```bash
redis-server ~/redis-cluster/6379/redis.conf

redis-server ~/redis-cluster/6380/redis.conf

redis-server ~/redis-cluster/6381/redis.conf

redis-server ~/redis-cluster/6382/redis.conf

redis-server ~/redis-cluster/6383/redis.conf

redis-server ~/redis-cluster/6384/redis.conf
```

Verify each instance:

```bash
redis-cli -p 6379 PING

redis-cli -p 6380 PING

redis-cli -p 6381 PING

redis-cli -p 6382 PING

redis-cli -p 6383 PING

redis-cli -p 6384 PING
```

Expected response:

```text
PONG
```

At this stage, the Redis instances are running independently.

They have not yet been joined into a cluster.

# 🗁 Create Redis Cluster

Redis provides the `redis-cli --cluster create` command to create a cluster from existing Redis instances.

For the six-node local environment:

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

The option:

```text
--cluster-replicas 1
```

requests one replica for every primary.

Redis CLI proposes a primary-replica assignment and asks for confirmation.

Review the proposed topology before entering:

```text
yes
```

Redis then:

* Creates the cluster configuration.
* Assigns hash slots.
* Establishes primary-replica relationships.
* Updates cluster node metadata.
* Verifies the resulting topology.

### 🖆 Expected Topology

```text
Primary A: 6379
    |
    v
Replica A: 6382


Primary B: 6380
    |
    v
Replica B: 6383


Primary C: 6381
    |
    v
Replica C: 6384
```

The exact replica assignments are determined by the cluster creation process.

# 🗁 Verify Redis Cluster

After cluster creation, verify that the cluster is healthy.

### 🖆 CLUSTER INFO

Connect to any cluster node:

```bash
redis-cli -p 6379
```

Run:

```redis
CLUSTER INFO
```

A healthy cluster should report:

```text
cluster_state:ok
cluster_slots_assigned:16384
cluster_slots_ok:16384
cluster_slots_pfail:0
cluster_slots_fail:0
cluster_known_nodes:6
cluster_size:3
```

The values above represent an example healthy six-node cluster.

### 🖆 CLUSTER NODES

```redis
CLUSTER NODES
```

This command displays:

* Node IDs.
* Addresses.
* Node flags.
* Primary-replica relationships.
* Connection status.
* Slot ownership.

### 🖆 CLUSTER SHARDS

```redis
CLUSTER SHARDS
```

This provides structured information about shards, their slot ranges, and participating nodes.

### 🖆 redis-cli Cluster Check

Run:

```bash
redis-cli --cluster check 127.0.0.1:6379
```

This inspects cluster topology and slot assignment consistency.

# 🗁 Connect to Redis Cluster

A Redis Cluster requires a cluster-aware client.

A normal standalone Redis connection does not automatically provide cluster-wide key routing.

### 🖆 Connect Using redis-cli

Use the `-c` option:

```bash
redis-cli -c -p 6379
```

The `-c` option enables cluster mode in redis-cli.

Test:

```redis
SET user:101:name "Alice"

GET user:101:name
```

The client follows cluster redirections when the key belongs to another primary.

### 🖆 Connect Using Node.js

Install the Redis package:

```bash
npm install redis
```

Example:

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

await cluster.set("user:{101}:name", "Alice");

const name = await cluster.get("user:{101}:name");

console.log(name);

await cluster.close();
```

The client discovers the topology and routes commands to the appropriate primary.

Production deployments should configure authentication, TLS, connection recovery, and node addresses according to the actual network environment.

# 🗁 Redis Cluster Authentication

Production Redis Cluster deployments should use authentication and network restrictions.

Redis ACLs provide user-based authentication and command and key permissions.

### 🖆 Configure an ACL User

Example:

```redis
ACL SETUSER app-user on >strong-password ~* +@all
```

This creates an enabled user with a password and broad command and key permissions.

For production, replace broad permissions with the minimum commands and key patterns required by the application.

### 🖆 Configure Replication Authentication

Replicas need credentials to authenticate with their primary.

One approach is to configure the replication user on the primary and provide the credentials to replicas.

Example replica configuration:

```conf
masteruser replication-user

masterauth replication-password
```

### 🖆 Cluster Authentication

Cluster nodes also need compatible authentication configuration for node-to-node communication and replication.

Use the appropriate settings:

```conf
requirepass strong-password

masteruser replication-user

masterauth replication-password
```

If using a separate ACL user for replication, configure the user on every relevant node.

Also ensure that cluster nodes can authenticate when communicating with one another.

### 🖆 Connect with Authentication

Using redis-cli:

```bash
redis-cli \
  --user app-user \
  --pass strong-password \
  -c \
  -p 6379
```

Avoid placing real production passwords directly in shell history or shared configuration files.

Use protected secret-management mechanisms.

# 🗁 Redis Cluster Network Configuration

Redis Cluster nodes need to advertise addresses that other nodes and clients can reach.

This becomes especially important when Redis runs inside:

* Docker containers.
* Virtual machines.
* Kubernetes pods.
* Cloud private networks.
* NAT environments.

### 🖆 Cluster Announce Settings

Redis provides configuration directives for advertised addresses and ports.

Example:

```conf
cluster-announce-ip 192.168.1.10

cluster-announce-port 6379

cluster-announce-bus-port 16379
```

These settings help nodes advertise reachable addresses when automatic address detection is insufficient.

Each node must advertise its own correct address and ports.

### 🖆 Cluster Networking Problems

Common problems include:

* Containers advertising unreachable private addresses.
* Firewall rules blocking cluster bus traffic.
* Incorrect NAT configuration.
* Duplicate advertised addresses.
* Applications unable to reach nodes discovered through the cluster topology.

A cluster may appear healthy from one machine but remain inaccessible to applications on another network.

Always test connectivity from the actual application environment.

# 🗁 Docker Redis Cluster Configuration

Docker makes it easier to create repeatable Redis Cluster development environments.

A local cluster can run six Redis containers.

The following Compose example uses one container per Redis instance and a shared bridge network.

<text></text>

```yaml
services:
  redis-1:
    image: redis:7
    container_name: redis-1
    command: >
      redis-server
      --port 6379
      --cluster-enabled yes
      --cluster-config-file nodes.conf
      --cluster-node-timeout 5000
      --appendonly yes
      --cluster-announce-ip redis-1
      --cluster-announce-port 6379
      --cluster-announce-bus-port 16379
    ports:
      - "6379:6379"
      - "16379:16379"
    networks:
      - redis-network

  redis-2:
    image: redis:7
    container_name: redis-2
    command: >
      redis-server
      --port 6379
      --cluster-enabled yes
      --cluster-config-file nodes.conf
      --cluster-node-timeout 5000
      --appendonly yes
      --cluster-announce-ip redis-2
      --cluster-announce-port 6379
      --cluster-announce-bus-port 16379
    ports:
      - "6380:6379"
      - "16380:16379"
    networks:
      - redis-network

  redis-3:
    image: redis:7
    container_name: redis-3
    command: >
      redis-server
      --port 6379
      --cluster-enabled yes
      --cluster-config-file nodes.conf
      --cluster-node-timeout 5000
      --appendonly yes
      --cluster-announce-ip redis-3
      --cluster-announce-port 6379
      --cluster-announce-bus-port 16379
    ports:
      - "6381:6379"
      - "16381:16379"
    networks:
      - redis-network

  redis-4:
    image: redis:7
    container_name: redis-4
    command: >
      redis-server
      --port 6379
      --cluster-enabled yes
      --cluster-config-file nodes.conf
      --cluster-node-timeout 5000
      --appendonly yes
      --cluster-announce-ip redis-4
      --cluster-announce-port 6379
      --cluster-announce-bus-port 16379
    ports:
      - "6382:6379"
      - "16382:16379"
    networks:
      - redis-network

  redis-5:
    image: redis:7
    container_name: redis-5
    command: >
      redis-server
      --port 6379
      --cluster-enabled yes
      --cluster-config-file nodes.conf
      --cluster-node-timeout 5000
      --appendonly yes
      --cluster-announce-ip redis-5
      --cluster-announce-port 6379
      --cluster-announce-bus-port 16379
    ports:
      - "6383:6379"
      - "16383:16379"
    networks:
      - redis-network

  redis-6:
    image: redis:7
    container_name: redis-6
    command: >
      redis-server
      --port 6379
      --cluster-enabled yes
      --cluster-config-file nodes.conf
      --cluster-node-timeout 5000
      --appendonly yes
      --cluster-announce-ip redis-6
      --cluster-announce-port 6379
      --cluster-announce-bus-port 16379
    ports:
      - "6384:6379"
      - "16384:16379"
    networks:
      - redis-network

networks:
  redis-network:
    driver: bridge
```

The example demonstrates the network and cluster settings. For persistence across container recreation, add separate persistent volumes for each instance's data directory.

The Redis container entrypoint must receive the intended Redis server arguments. Test the Compose configuration with the selected image before using it in a larger deployment.

### 🖆 Start Containers

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

### 🖆 Create the Cluster

Run the cluster creation command from a container that can reach all six nodes.

For example:

```bash
docker exec -it redis-1 redis-cli --cluster create \
redis-1:6379 \
redis-2:6379 \
redis-3:6379 \
redis-4:6379 \
redis-5:6379 \
redis-6:6379 \
--cluster-replicas 1
```

Review the proposed topology and confirm it.

### 🖆 Verify the Cluster

```bash
docker exec -it redis-1 redis-cli CLUSTER INFO
```

Inspect nodes:

```bash
docker exec -it redis-1 redis-cli CLUSTER NODES
```

The advertised container names must resolve for other cluster nodes and for any application that uses the topology information.

For applications running outside Docker, configure externally reachable advertised addresses rather than relying on internal container names.

# 🗁 Redis Cluster Persistence

Each Redis Cluster node manages its own data and persistence files.

RDB and AOF persistence should be configured independently on every node according to recovery requirements.

Example:

```conf
appendonly yes

appendfsync everysec

save 900 1

save 300 10

save 60 10000
```

These settings enable AOF and several RDB snapshot conditions.

### 🖆 Important Considerations

* Every node has its own persistence directory.
* Each node stores only its assigned dataset partition.
* Replicas maintain copies of their corresponding primaries.
* Backups should cover every shard.
* A complete recovery strategy must preserve cluster topology and configuration.
* Replication is not a substitute for independent backups.

A backup procedure should account for the consistency requirements of a distributed dataset.

# 🗁 Redis Cluster Configuration Management

Redis Cluster configuration involves more than editing `redis.conf`.

Some cluster state is maintained dynamically by Redis.

### 🖆 Static Configuration

Examples include:

```conf
cluster-enabled yes

cluster-node-timeout 5000

appendonly yes
```

These settings are configured in the Redis configuration file or passed as startup arguments.

### 🖆 Dynamic Cluster State

Examples include:

* Node IDs.
* Node membership.
* Slot assignments.
* Primary-replica relationships.
* Cluster configuration epochs.

Redis maintains this state and communicates updates between nodes.

### 🖆 CONFIG GET

Inspect supported runtime configuration:

```redis
CONFIG GET cluster-node-timeout
```

### 🖆 CONFIG SET

Change a runtime configuration parameter where the parameter supports runtime modification:

```redis
CONFIG SET cluster-node-timeout 6000
```

Runtime changes may not survive a restart unless persisted through the configuration-management process.

### 🖆 CONFIG REWRITE

```redis
CONFIG REWRITE
```

This asks Redis to rewrite its configuration file with applicable configuration changes.

Cluster-generated state in `nodes.conf` is managed separately.

# 🗁 Troubleshooting Redis Cluster Configuration

### 🖆 Cluster State Is Fail

Inspect:

```redis
CLUSTER INFO
```

Look for:

```text
cluster_state:fail
```

Possible causes:

* Missing hash slot assignments.
* Unreachable primary nodes.
* Failed cluster bus communication.
* Inconsistent cluster topology.
* Unavailable shards.

Inspect:

```redis
CLUSTER NODES
```

### 🖆 Nodes Cannot Communicate

Possible causes:

* Incorrect bind address.
* Firewall restrictions.
* Incorrect cluster bus port.
* Wrong advertised IP address.
* Docker network configuration problems.

Verify network connectivity between all cluster nodes.

### 🖆 Cluster Creation Fails

Possible causes:

* Redis instances are not running.
* Cluster mode is disabled.
* Nodes already contain incompatible cluster state.
* Authentication is incorrect.
* Cluster bus communication is blocked.
* Nodes advertise unreachable addresses.

Check each instance before attempting cluster creation again.

### 🖆 CLUSTERDOWN Error

Example:

```text
CLUSTERDOWN The cluster is down
```

Possible causes:

* Cluster slots are unavailable.
* A required primary is unreachable.
* The cluster cannot satisfy full-coverage requirements.
* Cluster failure detection has marked a critical node unavailable.

Inspect cluster health and slot assignments.

### 🖆 MOVED Errors

A `MOVED` response is normally part of cluster routing.

A cluster-aware client or `redis-cli -c` should follow the redirection.

If an application cannot handle it, verify that the application uses a cluster-aware client.

### 🖆 Application Cannot Connect

Possible causes:

* Incorrect seed node addresses.
* Incorrect credentials.
* Unreachable advertised node addresses.
* DNS resolution failures.
* Firewall restrictions.
* TLS configuration mismatches.

Test connectivity from the application host, not only from inside the Redis cluster.

# 🗁 Redis Cluster Best Practices

### 🖆 Use Multiple Failure Domains

Distribute primary and replica nodes across independent machines or availability zones.

### 🖆 Use Replicas for High Availability

A common production starting point is one replica per primary.

Higher redundancy may be appropriate depending on availability requirements.

### 🖆 Configure Network Security

Restrict client and cluster bus access to authorized systems.

Use authentication and TLS where appropriate.

### 🖆 Monitor Cluster Health

Monitor:

* Cluster state.
* Assigned slots.
* Node availability.
* Replication status.
* Memory consumption.
* CPU utilization.
* Network throughput.
* Command latency.

### 🖆 Use Cluster-Aware Applications

Applications must understand cluster routing and topology changes.

### 🖆 Plan Persistence and Backups

Configure persistence on every node and maintain independent backups.

### 🖆 Test Failover

Verify that replicas can be promoted and applications recover after primary failures.

### 🖆 Avoid Manual State Editing

Do not manually modify `nodes.conf` while Redis is running.

Use supported cluster management commands and tools.

### 🖆 Plan Capacity Before Scaling

Consider memory, CPU, network bandwidth, replica overhead, and data growth.

### 🖆 Test Upgrades Carefully

Redis version upgrades should account for cluster compatibility, rolling procedures, persistence, and failover behavior.

# 🗁 Hands-on Practice

### 🖆 Exercise: Configure Six Redis Instances

Requirements:

* Create six Redis directories.
* Assign unique ports.
* Enable cluster mode.
* Configure persistence.
* Start all instances.
* Verify each instance responds.

### 🖆 Exercise: Create a Redis Cluster

Requirements:

* Use three primaries.
* Use three replicas.
* Create the cluster with one replica per primary.
* Confirm the slot distribution.
* Verify cluster health.

### 🖆 Exercise: Connect with redis-cli

Requirements:

* Connect using `redis-cli -c`.
* Write keys with different hash slots.
* Read the keys.
* Observe cluster redirection.

### 🖆 Exercise: Configure Node.js

Requirements:

* Install the Redis Node.js package.
* Create a cluster client.
* Connect using multiple seed nodes.
* Execute reads and writes.
* Close the client gracefully.

### 🖆 Exercise: Configure Authentication

Requirements:

* Create an application ACL user.
* Create a replication user.
* Configure appropriate permissions.
* Test application authentication.
* Verify replication connectivity.

### 🖆 Exercise: Test Network Restrictions

Requirements:

* Inspect client and cluster bus ports.
* Restrict access using firewall rules.
* Verify that cluster nodes can still communicate.
* Test application access from an authorized network.

### 🖆 Exercise: Deploy with Docker Compose

Requirements:

* Start six Redis containers.
* Create a shared network.
* Configure cluster announcements.
* Create the cluster.
* Verify topology.
* Test application connectivity from inside and outside Docker.

### 🖆 Exercise: Test Persistence

Requirements:

* Write data across multiple slots.
* Restart selected nodes.
* Verify recovery.
* Inspect persistence files.
* Confirm cluster topology and data availability.

# 🗁 Knowledge Check

* What is Redis Cluster configuration?
* Why does every cluster node need `cluster-enabled yes`?
* What is the purpose of `cluster-config-file`?
* What is the difference between the client port and cluster bus port?
* How is the cluster bus port calculated by default?
* Why should cluster nodes use unique data directories?
* What does `redis-cli --cluster create` do?
* What does `--cluster-replicas 1` mean?
* How can you verify cluster health?
* Why does Redis Cluster require cluster-aware clients?
* What does `cluster-announce-ip` control?
* Why are Docker network addresses important?
* How should authentication be configured between cluster nodes?
* Why should every shard have its own persistence configuration?
* What can cause `CLUSTERDOWN`?
* Why should `nodes.conf` not be edited manually?
* What is the difference between static Redis configuration and dynamic cluster state?

# 🗁 Key Takeaways

* Redis Cluster requires multiple Redis instances with cluster mode enabled.
* Every instance needs unique ports, directories, and cluster configuration files.
* The default cluster bus port is the Redis client port plus 10,000.
* Cluster nodes must communicate over the required network paths.
* `redis-cli --cluster create` creates the cluster and assigns slots.
* `--cluster-replicas 1` requests one replica for each primary.
* `CLUSTER INFO`, `CLUSTER NODES`, and `CLUSTER SHARDS` help inspect cluster health and topology.
* Applications need cluster-aware clients.
* Correct advertised addresses are essential in Docker and distributed environments.
* Authentication, persistence, monitoring, and backups must be configured across all nodes.
* Production deployments should distribute nodes across independent failure domains.

# 🗁 Further Reading

* [Redis Cluster Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Redis Configuration](https://redis.io/docs/latest/operate/oss_and_stack/management/config/)
* [Redis CLI Cluster Management](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [Redis ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)
* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [CLUSTER INFO](https://redis.io/docs/latest/commands/cluster-info/)
* [CLUSTER NODES](https://redis.io/docs/latest/commands/cluster-nodes/)
* [CLUSTER SHARDS](https://redis.io/docs/latest/commands/cluster-shards/)
* [Node Redis](https://github.com/redis/node-redis)
