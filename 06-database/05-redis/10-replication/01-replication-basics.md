# Redis Replication Basics

Redis Replication is a mechanism that allows data from one Redis server to be copied to one or more other Redis servers.

It is primarily used to improve:

* Read scalability.
* Data availability.
* Redundancy.
* Workload distribution.
* Recovery options after server failures.

Redis replication follows a primary-replica architecture.

The primary server accepts writes and propagates changes to its replicas. Replicas maintain copies of the primary's dataset and can serve read requests.

Redis uses asynchronous replication by default.

This means the primary does not normally wait for every replica to apply a write before responding to the client.

# 🗁 Understanding Redis Replication

Without replication, an application may depend on a single Redis server.

```text
          Application
               |
               v
          Redis Server
```

If that server becomes unavailable, the application may lose access to cached data and other Redis workloads.

With replication, multiple Redis servers maintain copies of the same dataset.

```text
             Application
                  |
                  v
             Primary Redis
               /       \
              /         \
             v           v
        Replica 1    Replica 2
```

The primary receives write operations and propagates the resulting changes to its replicas.

Replicas maintain copies of the primary's data.

# 🗁 Primary and Replica

### 🖆 Primary

The primary Redis server is the main writable instance in a replication group.

Its responsibilities include:

* Accepting write commands.
* Processing client requests.
* Maintaining the authoritative dataset for the replication group.
* Sending replication data to replicas.
* Managing replication offsets and synchronization.

Example:

```redis
SET user:101:name "Alice"
```

The primary processes the command and propagates the resulting change to its replicas.

### 🖆 Replica

A replica maintains a copy of the primary's dataset.

Its responsibilities include:

* Receiving replication data.
* Applying replicated changes.
* Maintaining synchronization with the primary.
* Serving read-only requests by default.

Example:

```redis
GET user:101:name
```

A replica can return the replicated value.

By default, replicas reject write commands.

# 🗁 How Redis Replication Works

Redis replication uses a combination of initial synchronization and ongoing command propagation.

There are two important stages:

* Initial synchronization.
* Ongoing replication.

### 🖆 Initial Synchronization

When a replica connects to a primary for the first time, it must obtain the primary's dataset.

The general process is:

* The replica connects to the primary.
* The replica requests synchronization.
* The primary prepares a dataset snapshot.
* The primary transfers the snapshot to the replica.
* The replica loads the dataset.
* The replica applies buffered changes that occurred during synchronization.
* Replication continues incrementally.

```text
       Replica
          |
          v
     Connect to Primary
          |
          v
     Request Synchronization
          |
          v
     Primary Creates Snapshot
          |
          v
     Transfer Dataset
          |
          v
     Replica Loads Dataset
          |
          v
     Apply Buffered Changes
          |
          v
     Replication Continues
```

This process can consume significant network bandwidth, memory, and CPU resources when the dataset is large.

### 🖆 Ongoing Replication

After synchronization, the primary propagates new changes to replicas.

For example:

```redis
SET product:501:price 70
INCR product:501:views
DEL session:expired
```

The primary processes these operations and sends the corresponding replication stream to connected replicas.

Replicas apply the changes to their local datasets.

```text
       Primary
          |
          | Write Operations
          |
     +----+----+
     |         |
     v         v
  Replica 1  Replica 2
     |         |
     v         v
   Updated   Updated
    Data      Data
```

Replication is continuous while the connection remains healthy.

# 🗁 Full Synchronization and Partial Resynchronization

Redis supports different synchronization mechanisms to reduce unnecessary data transfers.

### 🖆 Full Synchronization

Full synchronization transfers a complete dataset snapshot to a replica.

It is typically required when:

* A replica connects for the first time.
* The replication history is unavailable.
* The replica's replication offset is outside the retained history.
* The replication identity has changed in a way that prevents partial synchronization.

A full synchronization can be expensive for large datasets.

### 🖆 Partial Resynchronization

Partial resynchronization allows a replica to catch up using replication data retained by the primary.

For example:

```text
Replica disconnects
       |
       v
Primary continues processing writes
       |
       v
Replica reconnects
       |
       v
Requests partial synchronization
       |
       v
Primary checks replication history
       |
       v
Missing changes are transferred
```

Redis uses replication IDs and offsets to determine whether partial synchronization is possible.

A replication backlog stores a rolling history of replication data.

If the required history is still available, Redis can send only the missing changes.

This reduces synchronization time and network usage.

# 🗁 Replication IDs and Offsets

Redis uses replication IDs and offsets to track replication progress.

### 🖆 Replication ID

A replication ID identifies a particular replication history.

Redis maintains a current replication ID and can retain a secondary replication ID to support partial resynchronization after certain changes, such as a primary transition.

Inspect replication information:

```redis
INFO replication
```

Example output:

```text
role:master
master_replid:abc123...
master_replid2:def456...
```

The actual identifiers are long hexadecimal strings.

### 🖆 Replication Offset

The replication offset represents the position in the replication stream.

As the primary processes write operations, the offset advances.

Replicas track how much replication data they have processed.

Example:

```text
Primary offset:   15000
Replica offset:   14800
```

The replica is approximately 200 bytes behind in the replication stream.

The difference is not necessarily equal to the number of commands or the number of database records.

# 🗁 Asynchronous Replication

Redis replication is asynchronous by default.

When a client sends a write command to the primary, the primary normally responds without waiting for all replicas to apply that write.

```text
          Client
             |
             v
          Primary
             |
       Process Write
             |
       Return Response
             |
             v
       Replication Stream
          /       \
         v         v
     Replica 1  Replica 2
```

This improves write performance and reduces dependence on replica network latency.

However, it introduces a replication lag window.

### 🖆 Understanding Replication Lag

Replication lag is the delay between a change being processed by the primary and that change becoming available on a replica.

Example:

```text
Primary:
user:101:balance = 500

Replica:
user:101:balance = 450
```

The replica has not yet applied the latest update.

If an application reads from that replica, it may receive an older value.

Replication lag can be influenced by:

* Network latency.
* Dataset size.
* Primary write throughput.
* Replica processing capacity.
* Full synchronization activity.
* Resource contention.

### 🖆 Consequences of Asynchronous Replication

* A replica may return stale data.
* A primary failure may cause recent writes to be lost during failover.
* Different replicas may temporarily contain different states.
* Applications must account for eventual consistency when reading replicas.

# 🗁 Redis Replication Is Not a Backup

Replication and backup solve different problems.

Replication creates additional copies of the current dataset.

Backup creates recoverable historical copies of data.

Consider an accidental deletion:

```redis
FLUSHDB
```

The deletion is replicated to connected replicas.

All replicas can end up with the same empty dataset.

Replication does not protect against every logical mistake.

| Feature | Replication | Backup |
| --- | --- | --- |
| Purpose | Availability and redundancy | Data recovery |
| Data copy | Live replica | Stored recovery copy |
| Replicates accidental deletion | Yes | Existing backup remains |
| Historical recovery | Not its primary purpose | Yes, depending on backup strategy |
| Helps read scaling | Yes | No |
| Protects against all server failures | No | Depends on recovery design |

For production systems, use replication alongside an appropriate RDB or AOF backup strategy.

# 🗁 Redis Replication Architecture

A Redis replication group can contain one primary and multiple replicas.

```text
                 Application
                      |
                      v
                Primary Redis
                 /    |    \
                /     |     \
               v      v      v
          Replica 1 Replica 2 Replica 3
```

This architecture supports read distribution and data redundancy.

However, replicas are not independent writable databases by default.

The primary remains the write endpoint.

### 🖆 Read Scaling

Applications can distribute suitable read requests across replicas.

For example:

```text
          Application
           /       \
          v         v
     Primary      Replica
      Writes       Reads
```

This reduces read pressure on the primary.

However, applications must tolerate possible replication lag.

### 🖆 High Availability

A replica provides another copy of the dataset if the primary becomes unavailable.

Redis Sentinel or Redis Cluster can provide automated failover mechanisms.

Replication by itself does not automatically promote a replica or guarantee application reconnection.

# 🗁 Redis Replication Commands

Redis provides commands and configuration directives for inspecting and managing replication.

### 🖆 ROLE

Displays the current replication role.

```redis
ROLE
```

A primary may return:

```text
1) "master"
2) (integer) 15000
3) 1) 1) "192.168.1.20"
      2) (integer) 6379
      3) (integer) 14800
```

A replica may return:

```text
1) "slave"
2) "192.168.1.10"
3) (integer) 6379
4) "connected"
5) (integer) 15000
```

The command retains the historical `master` and `slave` terminology in its output.

### 🖆 INFO REPLICATION

Displays replication-related information.

```redis
INFO replication
```

Important fields include:

| Field | Description |
| --- | --- |
| `role` | Current replication role |
| `connected_slaves` | Number of connected replicas on a primary |
| `master_host` | Configured primary address on a replica |
| `master_port` | Configured primary port |
| `master_link_status` | Replica connection status |
| `master_last_io_seconds_ago` | Time since the last interaction with the primary |
| `master_sync_in_progress` | Whether synchronization is in progress |
| `master_replid` | Current replication ID |
| `master_repl_offset` | Primary replication offset |
| `repl_backlog_size` | Replication backlog size |

The exact fields depend on the server role and Redis version.

### 🖆 REPLICAOF

Configures a Redis server to replicate another Redis server.

```redis
REPLICAOF 192.168.1.10 6379
```

The current server becomes a replica of the specified primary.

To stop replication and promote the server to an independent primary:

```redis
REPLICAOF NO ONE
```

This command changes replication topology. It should not be used casually on production instances.

### 🖆 WAIT

Waits for acknowledgments from a specified number of replicas for writes previously issued by the current client connection.

```redis
WAIT 1 1000
```

This waits for one replica acknowledgment, with a timeout of 1,000 milliseconds.

The returned value indicates how many replicas acknowledged the relevant replication offset before the command completed.

`WAIT` can reduce the probability of losing recent writes during certain failures.

However, it does not make Redis strongly consistent or guarantee that acknowledged data has been durably persisted to disk.

# 🗁 Redis Replication Configuration

Replication can be configured through runtime commands or Redis configuration.

### 🖆 Configure a Replica

In the replica's configuration file:

```conf
replicaof 192.168.1.10 6379
```

This instructs Redis to replicate the specified primary.

### 🖆 Configure Primary Authentication

If the primary requires authentication, configure the replica with the credentials it should use.

```conf
masteruser replication-user
masterauth strong-replication-password
```

The primary must have an appropriate ACL user configured for replication access.

### 🖆 Replication Backlog

The replication backlog retains recent replication data for partial resynchronization.

Example:

```conf
repl-backlog-size 64mb
```

A larger backlog can help replicas recover from longer disconnections without requiring a full synchronization.

The appropriate size depends on write throughput and the expected disconnection duration.

### 🖆 Read-Only Replicas

Replicas are read-only by default.

```conf
replica-read-only yes
```

This prevents ordinary clients from modifying the replica's dataset.

Changing this setting to allow writes does not turn a replica into a safe independent writable node. Such writes can diverge from the primary and may be overwritten during synchronization.

# 🗁 Replication and Read Consistency

Because Redis replication is asynchronous, reading immediately from a replica after writing to the primary may return an older value.

Example:

```redis
SET user:101:name "Alice"
GET user:101:name
```

The write is processed by the primary.

If the next read goes to a replica before the update has been applied, the replica may return an older result.

### 🖆 Read-After-Write Strategy

For operations requiring immediate visibility of a recent write:

* Read from the primary after writing.
* Keep related reads and writes on the same primary connection where appropriate.
* Use replica acknowledgment mechanisms when they match the application's durability requirements.
* Avoid routing consistency-sensitive reads to lagging replicas.

A successful `WAIT` response does not guarantee that a subsequent read from every replica will observe the write.

# 🗁 Replication Limitations

Redis replication provides useful redundancy, but it has important limitations.

### 🖆 Asynchronous Data Propagation

Replicas may temporarily contain older data.

### 🖆 Potential Data Loss During Failover

A primary may fail before recent writes have reached a replica that becomes the new primary.

### 🖆 Additional Resource Consumption

Replicas require memory, CPU, and network bandwidth.

### 🖆 Full Synchronization Cost

A full synchronization can require substantial resources and transfer a large dataset.

### 🖆 Replication Is Not Automatic Failover

A replication group alone does not provide automatic primary election and application endpoint management.

### 🖆 Replication Is Not Backup

Accidental deletions and corrupt writes can propagate to replicas.

# 🗁 When to Use Redis Replication

Replication is useful when:

* Applications need additional copies of Redis data.
* Read traffic exceeds the capacity of one Redis instance.
* Redundancy is required.
* Applications can tolerate replica lag for selected reads.
* A high-availability architecture is being designed.
* Redis workloads need to be distributed across primary and replica roles.

Common use cases include:

* Session storage.
* Frequently accessed application data.
* Product catalog caching.
* Read-heavy workloads.
* Temporary application state.
* Distributed application caches.

# 🗁 Hands-on Practice

### 🖆 Exercise: Create a Primary Redis Server

Start a Redis server on port `6379`.

Verify its role:

```redis
ROLE
```

Inspect replication information:

```redis
INFO replication
```

Confirm that the server is operating as a primary.

### 🖆 Exercise: Create a Replica

Start another Redis server on port `6380`.

Configure it to replicate the primary:

```redis
REPLICAOF 127.0.0.1 6379
```

Verify:

```redis
ROLE
INFO replication
```

### 🖆 Exercise: Test Data Replication

On the primary:

```redis
SET user:101:name "Alice"
```

On the replica:

```redis
GET user:101:name
```

Verify that the replicated value is available.

### 🖆 Exercise: Test Read-Only Behavior

Attempt a write on the replica:

```redis
SET user:102:name "Bob"
```

Observe the default read-only behavior.

### 🖆 Exercise: Observe Replication Lag

Generate repeated writes on the primary while monitoring both servers.

Compare replication offsets:

```redis
INFO replication
```

Observe how replicas catch up.

### 🖆 Exercise: Test Partial Resynchronization

Disconnect the replica temporarily.

Continue writing to the primary.

Reconnect the replica and inspect the synchronization process.

Observe whether partial resynchronization is possible.

### 🖆 Exercise: Test Replica Promotion

On the replica:

```redis
REPLICAOF NO ONE
```

Verify its new role:

```redis
ROLE
```

Observe that it becomes an independent primary.

This is a topology change, not a complete automated failover system.

### 🖆 Exercise: Test WAIT

On the primary:

```redis
SET order:1001:status "created"
WAIT 1 1000
```

Inspect the returned acknowledgment count.

Compare the behavior with a write that does not use `WAIT`.

# 🗁 Knowledge Check

* What is Redis replication?
* What are primary and replica servers?
* How does initial synchronization work?
* What is ongoing replication?
* What is the difference between full and partial synchronization?
* What are replication IDs?
* What is a replication offset?
* What is replication lag?
* Why is Redis replication asynchronous by default?
* Can replicas accept writes by default?
* Does replication provide automatic failover?
* Why is replication not a replacement for backup?
* What does `REPLICAOF` do?
* What does `REPLICAOF NO ONE` do?
* What is the purpose of the replication backlog?
* What does the `WAIT` command guarantee, and what does it not guarantee?
* Why can a read from a replica return stale data?

# 🗁 Key Takeaways

* Redis replication copies data from a primary to one or more replicas.
* The primary normally handles writes, while replicas serve read-only requests by default.
* Initial synchronization transfers the primary's dataset to a replica.
* Partial resynchronization can transfer missing changes without a complete dataset copy.
* Replication IDs and offsets track replication history and progress.
* Redis replication is asynchronous by default.
* Replication lag can cause stale reads.
* `INFO replication` and `ROLE` help inspect replication status.
* `REPLICAOF` configures replication relationships.
* `WAIT` can improve write acknowledgment guarantees but does not provide strong consistency or durable persistence.
* Replication improves redundancy and read scalability but does not replace backup.
* Redis Sentinel and Redis Cluster provide additional high-availability and failover capabilities.

# 🗁 Further Reading

* [Redis Replication Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
* [Redis ROLE](https://redis.io/docs/latest/commands/role/)
* [Redis INFO](https://redis.io/docs/latest/commands/info/)
* [Redis REPLICAOF](https://redis.io/docs/latest/commands/replicaof/)
* [Redis WAIT](https://redis.io/docs/latest/commands/wait/)
* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
