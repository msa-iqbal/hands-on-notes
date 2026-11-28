# Redis Replica Configuration

Redis replica configuration defines how a Redis server connects to a primary, synchronizes data, authenticates replication connections, and handles read requests.

A properly configured replica helps distribute read workloads and maintain additional copies of Redis data.

This document covers the practical configuration of Redis replicas using configuration files, runtime commands, authentication, replication backlog settings, and monitoring.

# 🗁 Replica Configuration Overview

A Redis replica connects to a primary and receives its dataset and subsequent changes.

A basic architecture looks like this:

```text
              Application
                   |
                   v
             Primary Redis
              192.168.1.10
                 Port 6379
                /        \
               /          \
              v            v
        Replica 1      Replica 2
      192.168.1.20   192.168.1.30
        Port 6379      Port 6379
```

The primary accepts write operations and propagates changes to its replicas.

Replicas are read-only by default.

# 🗁 Configure a Replica Using redis.conf

The most common way to configure a replica permanently is through its Redis configuration file.

### 🖆 Basic Configuration

On the replica server, open `redis.conf` and configure:

```conf
replicaof 192.168.1.10 6379
```

This tells Redis to replicate the server at:

* IP address: `192.168.1.10`
* Port: `6379`

Restart Redis after changing the configuration if the service does not automatically reload it.

The replica will connect to the primary and begin synchronization.

### 🖆 Configure the Primary

The primary does not require a special setting to accept ordinary replica connections.

However, ensure that:

* The primary is reachable over the network.
* Its listening interface permits the replica connection.
* Firewall rules permit the Redis replication traffic.
* Authentication credentials are correctly configured when required.
* The primary has sufficient resources for replication.

Example primary configuration:

```conf
bind 127.0.0.1 192.168.1.10
port 6379
protected-mode yes
```

Network exposure and access controls should be configured according to the deployment environment.

### 🖆 Configure Multiple Replicas

Each replica independently points to the same primary.

Replica 1:

```conf
replicaof 192.168.1.10 6379
```

Replica 2:

```conf
replicaof 192.168.1.10 6379
```

Replica 3:

```conf
replicaof 192.168.1.10 6379
```

Each replica maintains its own connection and synchronization state.

# 🗁 Configure a Replica at Runtime

Redis supports changing the replication relationship without restarting the server.

Use `REPLICAOF`:

```redis
REPLICAOF 192.168.1.10 6379
```

The current Redis server becomes a replica of the specified primary.

Verify the role:

```redis
ROLE
```

Inspect replication information:

```redis
INFO replication
```

The runtime configuration can be useful for testing and controlled topology changes.

However, runtime changes should not be assumed to survive a restart.

For persistent configuration, update the configuration file or use an appropriate configuration-management process.

### 🖆 Stop Replication

To disconnect a replica from its primary and promote it to an independent primary:

```redis
REPLICAOF NO ONE
```

Verify:

```redis
ROLE
```

The server becomes an independent primary and can accept writes.

This operation does not automatically configure another replica or establish a complete high-availability architecture.

# 🗁 Configure Replication Authentication

When a primary requires authentication, replicas must authenticate before receiving replication data.

Redis supports ACL users and password-based authentication.

### 🖆 Configure an ACL User on the Primary

Create a dedicated replication user:

```redis
ACL SETUSER replication-user on >strong-password \
  +psync +replconf +ping
```

The user is enabled and receives the permissions needed for replication negotiation.

The exact ACL requirements can depend on Redis version and configuration. Validate the replication connection after applying the ACL.

Inspect the user:

```redis
ACL GETUSER replication-user
```

### 🖆 Configure Authentication on the Replica

In the replica's `redis.conf`:

```conf
masteruser replication-user
masterauth strong-password
```

* `masteruser` specifies the ACL username used to authenticate with the primary.
* `masterauth` specifies the corresponding password.

The replica uses these credentials when connecting to the primary.

### 🖆 Password-Based Authentication

For deployments using the legacy `requirepass` authentication model, the replica can use:

```conf
masterauth strong-password
```

The primary must be configured to require the corresponding password.

For example:

```conf
requirepass strong-password
```

Dedicated ACL users provide more granular access control and are generally preferable for new deployments.

### 🖆 Security Best Practices

* Use a dedicated replication user.
* Grant only the permissions required for replication.
* Use strong credentials.
* Protect Redis network traffic.
* Restrict access with firewall rules.
* Avoid storing production passwords in publicly accessible configuration files.
* Consider TLS for connections across untrusted networks.
* Rotate credentials through a controlled deployment process.

# 🗁 Configure Replica Read-Only Mode

Redis replicas are read-only by default.

The configuration directive is:

```conf
replica-read-only yes
```

This prevents ordinary client write commands from modifying the replica.

Example:

```redis
SET user:101:name "Alice"
```

When executed against a read-only replica, the command is rejected.

### 🖆 Why Read-Only Mode Matters

If clients independently modify replica data, the replica can diverge from the primary.

During synchronization, local changes may be discarded or overwritten.

Therefore, replicas should normally remain read-only.

### 🖆 Disabling Read-Only Mode

Redis supports:

```conf
replica-read-only no
```

This allows writes to be accepted by the replica.

However, writes made directly to a replica are not propagated back to the primary and are not a safe substitute for a multi-primary architecture.

Use this setting only when the application has a deliberate design for the consequences.

# 🗁 Configure Replication Backlog

The replication backlog is a rolling buffer of recent replication data maintained by the primary.

It helps replicas reconnect using partial resynchronization.

Example configuration:

```conf
repl-backlog-size 64mb
```

A larger backlog retains more replication history.

### 🖆 Why Backlog Size Matters

Suppose a replica disconnects temporarily.

During the disconnection, the primary continues processing writes.

When the replica reconnects, it requests the missing replication data.

If the required data is still available in the backlog, Redis can perform partial resynchronization.

Otherwise, a full synchronization may be necessary.

### 🖆 Estimating Backlog Size

A practical starting estimate is:

\[
\text{Backlog Size} =
\text{Replication Throughput}
\times
\text{Expected Disconnection Duration}
\]

Example:

* Average replication stream: 2 MB/s
* Expected disconnection: 30 seconds

\[
2 \times 30 = 60\text{ MB}
\]

A backlog of approximately 60 MB would be a starting estimate before adding an operational safety margin.

Actual sizing should account for burst traffic and the observed replication stream rate.

### 🖆 Inspect Backlog Information

Run:

```redis
INFO replication
```

Look for fields such as:

```text
repl_backlog_active:1
repl_backlog_size:67108864
repl_backlog_first_byte_offset:12000
repl_backlog_histlen:45000000
```

The actual output depends on the server's replication state.

# 🗁 Configure Replication Timeouts

Redis provides settings that influence replication connection handling.

### 🖆 repl-timeout

Example:

```conf
repl-timeout 60
```

This controls the timeout used for replication communication.

It applies to important replication interactions, including connection activity and synchronization.

The value should account for network conditions and the expected workload.

### 🖆 repl-ping-replica-period

Example:

```conf
repl-ping-replica-period 10
```

The primary periodically sends PING commands to replicas.

This setting controls the interval between those pings.

Regular communication helps Redis detect connectivity problems.

Avoid setting extremely aggressive values without understanding the network and server workload.

# 🗁 Configure Diskless Replication

During full synchronization, Redis normally creates an RDB snapshot and transfers it to replicas.

Diskless replication allows Redis to stream the RDB data directly to replicas through network connections rather than first writing the snapshot to a disk file.

Configure:

```conf
repl-diskless-sync yes
```

### 🖆 Diskless Synchronization Delay

Redis can wait briefly before starting a diskless synchronization transfer.

```conf
repl-diskless-sync-delay 5
```

This delay can allow multiple replicas requesting full synchronization to share one transfer process.

The appropriate value depends on connection patterns and synchronization requirements.

### 🖆 Diskless Sync Max Replicas

Redis also supports limiting how many replicas participate in a diskless synchronization transfer:

```conf
repl-diskless-sync-max-replicas 2
```

This controls the number of replicas served by one diskless synchronization transfer.

Check the documentation for the Redis version being deployed before relying on version-specific directives.

### 🖆 When to Use Diskless Replication

Diskless synchronization can be useful when:

* Redis datasets are large.
* Disk I/O is a bottleneck.
* Replication traffic is substantial.
* The deployment has sufficient network capacity.

It does not eliminate the CPU, memory, or network costs of full synchronization.

# 🗁 Configure Replica Priority

Replica priority is primarily relevant to Redis Sentinel failover elections.

The configuration directive is:

```conf
replica-priority 100
```

A lower positive priority value makes a replica more preferred for promotion, subject to Sentinel's eligibility and election rules.

Example:

```conf
replica-priority 50
```

A replica with priority `0` is not eligible for promotion by Sentinel.

### 🖆 Example

Consider three replicas:

| Replica | Priority |
| --- | ---: |
| Replica 1 | 50 |
| Replica 2 | 100 |
| Replica 3 | 0 |

Replica 1 is more preferred than Replica 2 based on priority.

Replica 3 is ineligible for promotion.

Priority does not control ordinary read distribution or replication speed.

# 🗁 Configure Replica Announcements

In some network environments, Redis may need to advertise a specific address and port for replicas.

This is useful when Redis runs behind NAT, containers, or network address translation.

Example:

```conf
replica-announce-ip 192.168.1.20
replica-announce-port 6379
```

These settings allow a replica to announce the address and port that other components should use to reach it.

They are particularly relevant in deployments where the address visible inside a container differs from the externally reachable address.

Incorrect announcement settings can cause connectivity problems for monitoring and high-availability components.

# 🗁 Configure Replication With Docker

Redis replication can be tested locally using Docker containers.

The following example creates one primary and one replica.

### 🖆 Start the Primary

```bash
docker run -d \
  --name redis-primary \
  -p 6379:6379 \
  redis:7
```

### 🖆 Start the Replica

```bash
docker run -d \
  --name redis-replica \
  -p 6380:6379 \
  redis:7 \
  redis-server \
  --replicaof host.docker.internal 6379
```

On Linux, `host.docker.internal` may require an explicit host-gateway mapping.

An alternative is to place both containers on the same Docker network.

### 🖆 Use a Docker Network

Create a network:

```bash
docker network create redis-network
```

Start the primary:

```bash
docker run -d \
  --name redis-primary \
  --network redis-network \
  redis:7
```

Start the replica:

```bash
docker run -d \
  --name redis-replica \
  --network redis-network \
  -p 6380:6379 \
  redis:7 \
  redis-server \
  --replicaof redis-primary 6379
```

Docker's internal DNS resolves the primary container name.

### 🖆 Verify Replication

Connect to the primary:

```bash
docker exec -it redis-primary redis-cli
```

Write a value:

```redis
SET app:message "Hello from primary"
```

Connect to the replica:

```bash
docker exec -it redis-replica redis-cli
```

Read the value:

```redis
GET app:message
```

Expected result:

```text
"Hello from primary"
```

Inspect the replica:

```redis
INFO replication
```

This is a development exercise, not a production deployment configuration.

# 🗁 Configure Replication With Docker Compose

Docker Compose makes a small replication environment easier to manage.

Create a `compose.yaml` file:

```yaml
services:
  redis-primary:
    image: redis:7
    container_name: redis-primary
    command: ["redis-server", "--port", "6379"]
    ports:
      - "6379:6379"

  redis-replica:
    image: redis:7
    container_name: redis-replica
    command:
      - redis-server
      - --port
      - "6379"
      - --replicaof
      - redis-primary
      - "6379"
    ports:
      - "6380:6379"
    depends_on:
      - redis-primary
```

Start the environment:

```bash
docker compose up -d
```

Inspect running containers:

```bash
docker compose ps
```

Check the replica:

```bash
docker exec -it redis-replica redis-cli INFO replication
```

Stop the environment:

```bash
docker compose down
```

This basic example does not configure persistent volumes, authentication, TLS, health checks, or production-grade resource limits.

# 🗁 Monitoring Replica Configuration

Replication should be monitored continuously.

A replica can be running while still being disconnected or behind the primary.

### 🖆 Check Replica Role

```redis
ROLE
```

Confirm that the server reports a replica role and the expected primary connection.

### 🖆 Inspect Replication Status

```redis
INFO replication
```

Important replica fields include:

| Field | Description |
| --- | --- |
| `role` | Current role |
| `master_host` | Configured primary address |
| `master_port` | Configured primary port |
| `master_link_status` | Whether the primary link is up |
| `master_last_io_seconds_ago` | Time since the last primary interaction |
| `master_sync_in_progress` | Whether synchronization is running |
| `slave_repl_offset` | Replica replication offset |

The exact field names and output vary by Redis version.

### 🖆 Check Logs

Redis logs can reveal:

* Connection failures.
* Authentication errors.
* Full synchronization activity.
* Partial resynchronization results.
* Network timeouts.
* Primary disconnections.
* Replication state changes.

For Docker:

```bash
docker logs redis-replica
```

### 🖆 Compare Replication Offsets

On the primary:

```redis
INFO replication
```

On the replica:

```redis
INFO replication
```

Compare the primary's replication offset with the replica's processed offset.

A difference indicates that the replica has not yet processed all replication data.

Offset differences alone do not establish the exact time-based replication lag.

# 🗁 Common Replica Configuration Problems

### 🖆 Connection Refused

Possible causes:

* Incorrect primary IP address.
* Incorrect port.
* Primary Redis is not running.
* Primary is listening only on loopback.
* Firewall blocks the connection.

Check network connectivity and the primary's listening configuration.

### 🖆 Authentication Failure

Possible causes:

* Incorrect `masteruser`.
* Incorrect `masterauth`.
* Disabled ACL user.
* Insufficient ACL permissions.
* Primary and replica authentication configurations do not match.

Inspect ACL users and Redis logs.

### 🖆 Replica Is Disconnected

Check:

```redis
INFO replication
```

Look at:

```text
master_link_status
```

A disconnected replica may reconnect automatically when the primary becomes reachable.

### 🖆 Full Synchronization Happens Repeatedly

Possible causes:

* Replication backlog is too small.
* Replica disconnects frequently.
* Required replication history is no longer available.
* Primary restarts or changes replication history.

Inspect replication offsets, backlog settings, and server logs.

### 🖆 Replica Returns Stale Data

Possible causes:

* Normal asynchronous replication lag.
* Network latency.
* Heavy primary write activity.
* Replica resource contention.
* Synchronization in progress.

Use primary reads for operations requiring immediate read-after-write consistency.

### 🖆 Replica Cannot Accept Writes

This is expected when:

```conf
replica-read-only yes
```

Replicas are read-only by default.

Send writes to the primary instead.

# 🗁 Production Configuration Considerations

A production Redis replication deployment should account for more than the `replicaof` directive.

Important considerations include:

* Network isolation and access controls.
* Authentication and ACL permissions.
* TLS where required.
* Replication backlog sizing.
* Replica synchronization resource requirements.
* Memory capacity on each node.
* Disk persistence and backup policies.
* Monitoring and alerting.
* Replica read consistency.
* Failover and recovery procedures.
* Configuration management.
* Application connection management.

Replication should be tested under realistic network failures and workload conditions before production deployment.

# 🗁 Hands-on Practice

### 🖆 Exercise: Configure a Replica With redis.conf

Create two Redis instances.

Requirements:

* Configure one primary.
* Configure one replica.
* Use the `replicaof` directive.
* Restart both servers.
* Verify the replication relationship.

### 🖆 Exercise: Configure Authentication

Requirements:

* Create a dedicated ACL replication user.
* Configure credentials on the replica.
* Verify successful synchronization.
* Test incorrect credentials.
* Inspect Redis logs.

### 🖆 Exercise: Configure the Replication Backlog

Requirements:

* Set a replication backlog size.
* Generate writes on the primary.
* Disconnect the replica.
* Reconnect it.
* Observe partial synchronization behavior.

### 🖆 Exercise: Configure Read-Only Mode

Requirements:

* Keep `replica-read-only yes`.
* Attempt a write on the replica.
* Verify that the write is rejected.
* Perform the same write on the primary.
* Verify that the replica receives it.

### 🖆 Exercise: Configure Docker Replication

Requirements:

* Create a Docker network.
* Start a primary container.
* Start a replica container.
* Verify connectivity.
* Test replicated writes.
* Inspect logs.

### 🖆 Exercise: Configure Replica Priority

Requirements:

* Configure different replica priorities.
* Set one replica's priority to `0`.
* Inspect the configuration.
* Understand how Sentinel uses these values during failover.

### 🖆 Exercise: Simulate Network Failure

Requirements:

* Disconnect the replica from the primary.
* Continue generating writes.
* Restore connectivity.
* Inspect synchronization behavior.
* Compare replication offsets.

# 🗁 Knowledge Check

* What does the `replicaof` configuration directive do?
* How can replication be configured at runtime?
* What is the difference between runtime and persistent configuration?
* What are `masteruser` and `masterauth` used for?
* Why are dedicated ACL users preferable for replication authentication?
* What does `replica-read-only` control?
* Why should replicas normally remain read-only?
* What is the purpose of the replication backlog?
* How can backlog size be estimated?
* What does `repl-timeout` control?
* What is diskless replication?
* What does `replica-priority` control?
* Why might a replica need an announced IP address and port?
* How can Docker containers communicate during replication?
* Which fields help identify replica connection problems?
* Why can a replica require full synchronization instead of partial synchronization?

# 🗁 Key Takeaways

* Replicas connect to a primary using `replicaof`.
* Replication can be configured through `redis.conf` or runtime commands.
* `masteruser` and `masterauth` configure replication authentication.
* Replicas are read-only by default.
* The replication backlog helps support partial resynchronization.
* Replication timeouts and ping intervals influence connection handling.
* Diskless replication can reduce disk I/O during full synchronization.
* Replica priority influences Sentinel promotion eligibility.
* Replica announcement settings are useful in NAT and container environments.
* `INFO replication`, `ROLE`, and Redis logs are essential troubleshooting tools.
* Production replication requires authentication, network security, monitoring, persistence, and a recovery strategy.

# 🗁 Further Reading

* [Redis Replication Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
* [Redis Configuration](https://redis.io/docs/latest/operate/oss_and_stack/management/config/)
* [Redis REPLICAOF](https://redis.io/docs/latest/commands/replicaof/)
* [Redis INFO](https://redis.io/docs/latest/commands/info/)
* [Redis ROLE](https://redis.io/docs/latest/commands/role/)
* [Redis ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/)
* [Redis TLS](https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/)
* [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
* [Redis Docker Image](https://hub.docker.com/_/redis)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
