# Redis Persistence Basics

Redis is primarily an in-memory data store, meaning its working dataset is maintained in RAM for fast data access.

However, keeping data only in memory introduces an important challenge: **what happens when the Redis server restarts or crashes?**

Without persistence, data that exists only in memory can be lost when the process terminates.

Redis persistence provides mechanisms for saving data to disk so that it can be recovered after a restart.

Persistence is particularly important when Redis stores:

* User sessions
* Shopping carts
* Background job data
* Application state
* Cached information that is expensive to regenerate
* Counters and analytics
* Authentication-related data
* Durable event or stream data

# 🗁 Understanding Redis Persistence

Persistence is the process of storing Redis data on non-volatile storage, such as an SSD or HDD.

Redis primarily provides two persistence mechanisms:

* **RDB (Redis Database):** Creates point-in-time snapshots of the dataset.
* **AOF (Append Only File):** Records write operations so that they can be replayed during recovery.

Redis can also use both mechanisms simultaneously.

### 🖆 Without Persistence

Consider the following commands:

```redis
SET user:1001 "Alice"
SET user:1002 "Bob"
SET user:1003 "Charlie"
```

All three records exist in Redis memory.

If Redis terminates unexpectedly and no persistence mechanism has saved these changes, the records may be lost.

After restarting Redis:

```redis
GET user:1001
```

Result:

```text
(nil)
```

### 🖆 With Persistence

When persistence is enabled, Redis saves data to disk.

After a restart, Redis loads the persisted dataset and reconstructs its in-memory state.

```redis
GET user:1001
```

Possible result:

```text
"Alice"
```

The exact recovery point depends on the persistence mechanism and its configuration.

# 🗁 Redis Persistence Mechanisms

### 🖆 RDB (Redis Database)

RDB persistence creates snapshots of the Redis dataset at specific points in time.

For example:

```redis
SAVE
```

This command creates a synchronous snapshot.

Another option:

```redis
BGSAVE
```

This creates a snapshot in the background.

RDB files are generally compact and suitable for backups, transfers, and faster dataset restoration.

### 🖆 AOF (Append Only File)

AOF persistence records write operations in an append-only log.

For example, consider:

```redis
SET user:1001 "Alice"
INCR counter:visits
HSET product:101 price 79.99
```

Redis records the operations in the AOF so that they can be replayed during recovery.

AOF provides configurable durability depending on its synchronization policy.

### 🖆 RDB and AOF Together

Redis can use both persistence mechanisms simultaneously.

```text
                  Redis
                    |
             In-memory Dataset
                    |
          +---------+---------+
          |                   |
          v                   v
      RDB Snapshot         AOF Log
          |                   |
          v                   v
       dump.rdb            appendonly.aof
```

Using both can provide different operational benefits:

* RDB provides compact snapshots.
* AOF provides a write-operation recovery log.
* AOF can generally provide a more recent recovery point, depending on synchronization settings.

When both are enabled, Redis uses the AOF file during restart recovery because it generally represents the more complete version of the dataset.

# 🗁 Comparing RDB and AOF

| Feature | RDB | AOF |
| --- | --- | --- |
| Storage model | Dataset snapshots | Write-operation log |
| File format | Binary snapshot | Redis command or rewrite representation |
| Recovery | Load snapshot | Replay recorded operations |
| File size | Usually smaller | Often larger before rewriting |
| Recovery speed | Generally faster | Can be slower for large logs |
| Durability | Depends on snapshot frequency | Depends on fsync policy |
| Background operation | Supported | Supported |
| Best suited for | Backups and snapshots | More granular recovery |
| Typical file | `dump.rdb` | `appendonly.aof` |

Neither mechanism automatically guarantees zero data loss.

The actual recovery point depends on configuration, storage behavior, and the failure scenario.

# 🗁 Understanding Data Durability

Durability describes how reliably committed data survives failures.

Redis persistence settings determine how frequently data is synchronized to disk.

### 🖆 RDB Durability

RDB saves snapshots periodically.

For example:

```redis
save 900 1
save 300 10
save 60 10000
```

These rules mean:

* Save after at least one key changes within 900 seconds.
* Save after at least ten keys change within 300 seconds.
* Save after at least 10,000 keys change within 60 seconds.

If Redis crashes before the next successful snapshot, changes since the previous snapshot may be lost.

### 🖆 AOF Durability

AOF provides configurable synchronization policies.

The common policies are:

| Policy | Behavior | Durability and Performance |
| --- | --- | --- |
| `always` | Synchronize after every write operation | Stronger durability, higher I/O overhead |
| `everysec` | Synchronize approximately once per second | Balanced performance and durability |
| `no` | Let the operating system decide when to synchronize | Higher flexibility, potentially greater data loss |

The actual durability guarantee also depends on the operating system, filesystem, storage hardware, and failure type.

# 🗁 Understanding Redis Recovery

Recovery is the process of reconstructing the Redis dataset from persisted files.

### 🖆 RDB Recovery

When Redis starts, it checks for a configured RDB snapshot and loads it if applicable.

```text
Redis Startup
     |
     v
Locate RDB Snapshot
     |
     v
Load Snapshot
     |
     v
Reconstruct Dataset
     |
     v
Redis Ready
```

The restored dataset represents the state captured by the snapshot.

### 🖆 AOF Recovery

When AOF persistence is enabled, Redis reconstructs the dataset by processing the AOF data.

```text
Redis Startup
     |
     v
Locate AOF Files
     |
     v
Read AOF Data
     |
     v
Replay Operations
     |
     v
Reconstruct Dataset
     |
     v
Redis Ready
```

Modern Redis versions support a multipart AOF format consisting of a base file and incremental files, coordinated by a manifest.

Do not assume that every AOF deployment uses one simple file named `appendonly.aof`.

# 🗁 Redis Persistence Configuration

Persistence behavior is controlled through Redis configuration.

The main configuration file is commonly named:

```text
redis.conf
```

Its location depends on the installation method and operating system.

### 🖆 Enable RDB Persistence

Example configuration:

```conf
save 900 1
save 300 10
save 60 10000
```

These directives configure automatic RDB snapshot conditions.

Disable automatic RDB snapshots by clearing the save rules:

```conf
save ""
```

### 🖆 Enable AOF Persistence

```conf
appendonly yes
```

Configure the synchronization policy:

```conf
appendfsync everysec
```

### 🖆 Configure the Persistence Directory

```conf
dir /var/lib/redis
```

This defines the working directory for persistence files and related database files.

### 🖆 Configure the RDB Filename

```conf
dbfilename dump.rdb
```

### 🖆 Configure the AOF Directory

Modern Redis versions use a dedicated AOF directory:

```conf
appenddirname "appendonlydir"
```

The exact files and directory layout depend on the Redis version and persistence configuration.

# 🗁 Persistence Commands

Redis provides commands for manually controlling and inspecting persistence.

| Command | Purpose |
| --- | --- |
| `SAVE` | Create an RDB snapshot synchronously |
| `BGSAVE` | Create an RDB snapshot in the background |
| `LASTSAVE` | Retrieve the timestamp of the last successful RDB save |
| `BGREWRITEAOF` | Request an AOF rewrite in the background |
| `INFO persistence` | Inspect persistence statistics |

Example:

```redis
INFO persistence
```

This returns persistence-related information such as:

* RDB save status
* Last successful save timestamp
* AOF enabled status
* AOF rewrite status
* Pending background persistence operations

### 🖆 SAVE

Creates an RDB snapshot synchronously.

```redis
SAVE
```

The server performs the snapshot operation before processing other commands.

Because this can block Redis while writing the snapshot, avoid using it casually on production instances.

### 🖆 BGSAVE

Creates an RDB snapshot in the background.

```redis
BGSAVE
```

Redis uses a background process to perform the snapshot.

This allows the main Redis process to continue serving commands in normal circumstances.

### 🖆 LASTSAVE

Returns the Unix timestamp of the last successful RDB save.

```redis
LASTSAVE
```

Example result:

```text
(integer) 1790000000
```

### 🖆 BGREWRITEAOF

Requests a background AOF rewrite.

```redis
BGREWRITEAOF
```

A rewrite creates a more compact representation of the current dataset instead of retaining every historical write operation.

### 🖆 INFO PERSISTENCE

Inspect persistence information:

```redis
INFO persistence
```

Example fields include:

```text
loading
rdb_changes_since_last_save
rdb_last_save_time
rdb_last_bgsave_status
aof_enabled
aof_rewrite_in_progress
aof_last_bgrewrite_status
aof_last_write_status
```

The exact output varies by Redis version and configuration.

# 🗁 Persistence and Redis Data Types

Redis persistence applies to the entire dataset, not only string values.

The following data structures can be persisted:

* Strings
* Lists
* Sets
* Sorted Sets
* Hashes
* Bitmaps
* HyperLogLogs
* Streams

For example:

```redis
SET user:1001 "Alice"

LPUSH queue:emails "email-1" "email-2"

SADD user:1001:roles "admin" "editor"

ZADD leaderboard 1500 "player:1001"

HSET product:101 name "Keyboard" price 79.99
```

When persistence is configured and successfully completed, Redis can recover these data structures from its persistence files.

# 🗁 Persistence and Key Expiration

Redis persistence also preserves key expiration information.

Consider:

```redis
SET session:1001 "active" EX 3600
```

Redis stores the key together with its expiration deadline.

If Redis restarts before the deadline, the key can still be available after recovery.

If the expiration deadline passes while Redis is stopped, Redis treats the key as expired when it starts again.

This is important for:

* Session management
* Temporary tokens
* Cache entries
* Temporary reservations
* Rate-limiting counters

# 🗁 Persistence and Replication

Persistence and replication solve different problems.

**Persistence** stores data on disk so that it can be recovered after a restart.

**Replication** copies data from a primary Redis instance to one or more replicas.

| Feature | Persistence | Replication |
| --- | --- | --- |
| Main purpose | Disk recovery | Data copying and availability |
| Storage | Local or configured persistent storage | Another Redis instance |
| Protects against process restart | Yes, when configured correctly | Not necessarily |
| Protects against primary failure | Depends on recovery setup | Can support failover |
| Independent backup | Can provide backup files | Not a substitute for backups |

A replica may also have persistence configured.

For production systems, persistence, replication, and independent backups should be designed as separate but complementary mechanisms.

# 🗁 Persistence and Backup Strategy

Persistence files should not be treated as the only backup copy.

A practical backup strategy includes:

* Regular RDB snapshots or appropriate AOF-based backup procedures.
* Copying backups to separate storage.
* Retaining multiple backup generations.
* Monitoring backup failures.
* Testing restoration procedures.
* Protecting backup files with appropriate access controls.
* Documenting recovery procedures.

For example:

```text
Production Redis
       |
       v
Persistence Files
       |
       v
Scheduled Backup
       |
       v
Separate Storage
       |
       v
Recovery Environment
```

A backup that has never been restored and tested should not be considered a proven recovery solution.

# 🗁 Hands-on Practice

### 🖆 Exercise: Explore Redis Persistence

Start Redis and connect through `redis-cli`.

Inspect the current persistence configuration:

```redis
CONFIG GET save
CONFIG GET appendonly
CONFIG GET appendfsync
CONFIG GET dir
CONFIG GET dbfilename
```

Inspect persistence statistics:

```redis
INFO persistence
```

### 🖆 Exercise: Create Test Data

Create different Redis data structures:

```redis
SET user:1001 "Alice"

HSET product:101 name "Keyboard" price 79.99

LPUSH queue:tasks "task-1" "task-2"

SADD roles:user:1001 "admin" "editor"

ZADD leaderboard 1500 "player:1001"
```

### 🖆 Exercise: Create an RDB Snapshot

Execute:

```redis
BGSAVE
```

Inspect:

```redis
LASTSAVE
INFO persistence
```

Locate the configured RDB file on the server.

### 🖆 Exercise: Explore AOF

In a development environment, enable AOF:

```redis
CONFIG SET appendonly yes
```

Inspect:

```redis
INFO persistence
```

Add more data:

```redis
SET persistence:test "Hello Redis"

INCR persistence:counter
```

Inspect the AOF-related files in the configured persistence directory.

Remember that runtime configuration changes and file layout depend on the Redis version and deployment setup.

### 🖆 Exercise: Recovery Testing

In an isolated development environment:

* Create several Redis keys.
* Generate an RDB snapshot.
* Enable AOF persistence.
* Add more data.
* Restart Redis using the same configuration and persistence directory.
* Verify that the expected data is available.
* Inspect persistence statistics.
* Repeat the exercise with different persistence settings.

# 🗁 Common Mistakes

### 🖆 Assuming Redis Automatically Saves Everything

Redis is an in-memory database, and persistence behavior depends on configuration.

Do not assume that every write has already been saved to disk.

### 🖆 Confusing Persistence with Replication

Replication copies data between Redis instances.

Persistence saves data to disk.

Neither mechanism replaces a complete backup and recovery strategy.

### 🖆 Using SAVE on a Busy Production Server

`SAVE` performs a synchronous snapshot and can block normal command processing.

Prefer `BGSAVE` for manual background snapshots when appropriate.

### 🖆 Ignoring AOF Synchronization Policy

AOF durability depends heavily on its `appendfsync` configuration.

The choice between `always`, `everysec`, and `no` involves trade-offs between durability and performance.

### 🖆 Assuming AOF Means Zero Data Loss

AOF does not automatically guarantee zero data loss.

The synchronization policy and storage infrastructure determine how much recently written data may be lost.

### 🖆 Treating Persistence Files as Independent Backups

RDB and AOF files stored on the same server are not sufficient protection against disk failure, accidental deletion, or infrastructure loss.

Maintain independent backup copies.

# 🗁 Key Takeaways

* Redis persistence saves in-memory data to disk.
* RDB creates point-in-time snapshots.
* AOF records write operations for recovery.
* Redis can enable RDB and AOF simultaneously.
* AOF synchronization policy controls durability and I/O trade-offs.
* Redis recovers data from persistence files during startup.
* Expiration metadata is also preserved.
* Persistence and replication solve different problems.
* Independent backups and tested restoration procedures remain essential.

# 🗁 Further Reading

* [Redis Persistence Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis RDB Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#rdb)
* [Redis AOF Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#aof)
* [Redis SAVE Command](https://redis.io/docs/latest/commands/save/)
* [Redis BGSAVE Command](https://redis.io/docs/latest/commands/bgsave/)
* [Redis BGREWRITEAOF Command](https://redis.io/docs/latest/commands/bgrewriteaof/)
* [Redis INFO Command](https://redis.io/docs/latest/commands/info/)
