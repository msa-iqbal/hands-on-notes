# Redis RDB Persistence

RDB (Redis Database) persistence is a Redis data persistence mechanism that creates point-in-time snapshots of the in-memory dataset.

A snapshot captures the Redis dataset at a particular moment and stores it in a binary file, commonly named:

```text
dump.rdb
```

When Redis restarts, it can load this snapshot to reconstruct the dataset.

RDB is particularly useful for:

* Creating compact backups.
* Restoring large datasets.
* Transferring Redis datasets between environments.
* Maintaining periodic recovery points.
* Archiving snapshots for disaster recovery.

# 🗁 How RDB Persistence Works

RDB persistence captures the state of Redis at a specific point in time.

Consider a Redis instance containing:

```redis
SET user:1001 "Alice"
SET user:1002 "Bob"

HSET product:101 name "Keyboard" price 79.99

LPUSH queue:emails "email-1" "email-2"
```

When Redis creates an RDB snapshot, it serializes the current dataset into a binary file.

```text
                 Redis Server
                      |
                      v
                In-memory Dataset
                      |
                      v
                 RDB Snapshot
                      |
                      v
                   dump.rdb
                      |
                      v
                 Disk Storage
```

The snapshot represents the dataset at the time the snapshot operation captures it.

Subsequent changes are not automatically reflected in that existing snapshot. Another snapshot is required to capture the newer state.

# 🗁 RDB Snapshot Creation Methods

Redis supports multiple ways to create RDB snapshots.

### 🖆 Automatic Snapshots

Redis can automatically create snapshots when configured conditions are satisfied.

These conditions are defined using the `save` directive.

Example:

```conf
save 900 1
save 300 10
save 60 10000
```

The rules mean:

| Configuration | Meaning |
| --- | --- |
| `save 900 1` | At least one write change within 900 seconds |
| `save 300 10` | At least ten write changes within 300 seconds |
| `save 60 10000` | At least 10,000 write changes within 60 seconds |

Redis evaluates these rules to determine when a snapshot should be created.

A snapshot is triggered when an applicable configured condition is satisfied.

### 🖆 Manual Snapshots with SAVE

The `SAVE` command creates an RDB snapshot synchronously.

```redis
SAVE
```

Redis performs the snapshot operation before returning to normal command processing.

Example response:

```text
OK
```

Because this operation can block the Redis server, it is generally unsuitable for routine snapshot creation on busy production instances.

Use it primarily for controlled development or administrative scenarios where blocking is acceptable.

### 🖆 Manual Snapshots with BGSAVE

The `BGSAVE` command creates an RDB snapshot in the background.

```redis
BGSAVE
```

Example response:

```text
Background saving started
```

Redis uses a background child process to perform the snapshot.

The main Redis process can continue handling commands while the snapshot is being written.

Inspect the operation:

```redis
INFO persistence
```

Useful fields include:

```text
rdb_bgsave_in_progress
rdb_last_bgsave_status
rdb_last_save_time
rdb_changes_since_last_save
```

The exact fields and output depend on the Redis version.

# 🗁 Redis RDB File

The RDB file is a binary representation of the Redis dataset.

The default filename is:

```text
dump.rdb
```

The file is stored in Redis's configured working directory.

Example configuration:

```conf
dir /var/lib/redis
dbfilename dump.rdb
```

The resulting file path is:

```text
/var/lib/redis/dump.rdb
```

The directory and filename can be customized.

### 🖆 RDB File Characteristics

* Binary format rather than human-readable text.
* Stores Redis data structures and their values.
* Includes expiration information for keys.
* Designed for efficient snapshot creation and loading.
* Represents a consistent point-in-time dataset.
* Can be copied to another compatible Redis environment for recovery.

RDB files should be handled as binary files. Do not manually edit their contents.

# 🗁 Background Snapshot Internals

Redis uses a background child process for normal `BGSAVE` operations.

The general process is:

```text
                 Redis Server
                      |
                      v
                   BGSAVE
                      |
                      v
                Create Child
                   Process
                      |
             +--------+--------+
             |                 |
             v                 v
       Main Process       Child Process
             |                 |
        Handles New        Serializes
        Commands           Dataset
             |                 |
             |                 v
             |             dump.rdb
             |                 |
             +--------+--------+
                      |
                      v
                Snapshot Ready
```

### 🖆 Copy-on-Write

Redis uses the operating system's `fork()` mechanism to create the background child process.

After the fork:

* The parent and child initially share memory pages.
* The parent continues processing commands.
* When either process modifies a shared page, the operating system creates a separate copy of that page.

This behavior is called **Copy-on-Write (CoW)**.

The child process can serialize its consistent snapshot while the parent continues changing the live dataset.

However, heavy write activity during snapshot creation can increase memory consumption because modified pages must be copied.

### 🖆 Memory Considerations

RDB snapshot creation requires additional operational resources.

Important considerations include:

* Memory available for the child process and Copy-on-Write pages.
* CPU usage during serialization and compression.
* Disk capacity for the snapshot.
* Disk I/O performance.
* Dataset size and write activity.

On memory-constrained servers, a background snapshot can increase memory pressure.

Monitor system memory and Redis persistence statistics when scheduling snapshots.

# 🗁 RDB Configuration

RDB behavior is controlled through `redis.conf`.

### 🖆 Configure Automatic Snapshotting

```conf
save 900 1
save 300 10
save 60 10000
```

Configure the snapshot filename:

```conf
dbfilename dump.rdb
```

Configure the working directory:

```conf
dir /var/lib/redis
```

### 🖆 Disable Automatic Snapshots

```conf
save ""
```

This disables automatic RDB snapshot scheduling.

It does not mean that RDB snapshots are impossible. Manual snapshot commands and other persistence-related operations may still be available.

### 🖆 Configure Snapshot Compression

```conf
rdbcompression yes
```

When enabled, Redis compresses suitable string objects in the RDB file.

Compression can reduce snapshot size but requires additional CPU resources.

### 🖆 Configure RDB Checksum

```conf
rdbchecksum yes
```

When enabled, Redis calculates and stores a checksum to help detect RDB file corruption.

Checksum verification introduces some processing overhead.

### 🖆 Configure Stop-on-Snapshot Failure Behavior

```conf
stop-writes-on-bgsave-error yes
```

When enabled, Redis can reject write commands if a background RDB save has failed.

This behavior helps prevent a server from continuing to accept writes when its configured snapshot operation is failing.

The setting is particularly relevant when operators depend on RDB snapshots as part of their recovery strategy.

# 🗁 Inspecting RDB Persistence

Redis provides commands and statistics for monitoring RDB operations.

### 🖆 LASTSAVE

Returns the Unix timestamp of the last successful RDB save.

```redis
LASTSAVE
```

Example:

```text
(integer) 1790000000
```

The returned timestamp can be converted into a human-readable date.

### 🖆 INFO PERSISTENCE

Inspect RDB-specific statistics:

```redis
INFO persistence
```

Important fields:

| Field | Description |
| --- | --- |
| `rdb_bgsave_in_progress` | Whether a background RDB save is running |
| `rdb_last_bgsave_status` | Status of the last background save |
| `rdb_last_save_time` | Timestamp of the last successful save |
| `rdb_changes_since_last_save` | Write changes since the last successful save |
| `rdb_last_bgsave_time_sec` | Duration of the last background save |
| `rdb_current_bgsave_time_sec` | Duration of the currently running background save |

### 🖆 CONFIG GET

Inspect RDB configuration:

```redis
CONFIG GET save
CONFIG GET dbfilename
CONFIG GET dir
CONFIG GET rdbcompression
CONFIG GET rdbchecksum
```

Some configuration settings may be restricted by deployment permissions or managed Redis services.

# 🗁 RDB Recovery

Redis automatically loads an available RDB snapshot during startup when RDB persistence is configured and no higher-priority persistence source takes precedence.

For example, if AOF is disabled, Redis can load the configured RDB file.

```text
                Redis Startup
                      |
                      v
              Read Configuration
                      |
                      v
               Locate dump.rdb
                      |
                      v
               Validate Snapshot
                      |
                      v
                Load Dataset
                      |
                      v
                 Redis Ready
```

### 🖆 Restore from an RDB File

A typical manual restoration process is:

* Stop the target Redis server.
* Identify its configured persistence directory.
* Back up any existing persistence files.
* Place the valid RDB snapshot in the configured directory.
* Ensure the Redis process has permission to read the file.
* Start Redis using the intended configuration.
* Verify the restored dataset.

Example:

```bash
sudo systemctl stop redis-server

sudo cp /backup/redis/dump.rdb /var/lib/redis/dump.rdb

sudo chown redis:redis /var/lib/redis/dump.rdb

sudo systemctl start redis-server
```

The service name, directory, and Redis system user vary by installation.

Do not overwrite existing persistence files without first preserving them.

### 🖆 Verify Restored Data

Connect to Redis:

```bash
redis-cli
```

Check the database:

```redis
DBSIZE

KEYS *
```

For production environments, prefer `SCAN` over `KEYS *` when inspecting large datasets.

Verify specific records:

```redis
GET user:1001

HGETALL product:101

LRANGE queue:emails 0 -1
```

# 🗁 RDB Advantages

### 🖆 Compact Storage

RDB snapshots are generally compact because they store a serialized representation of the current dataset rather than every historical write operation.

### 🖆 Fast Recovery

RDB can provide efficient startup recovery because Redis loads a snapshot instead of replaying a long history of commands.

Actual recovery time depends on dataset size, hardware, and storage performance.

### 🖆 Convenient Backups

RDB files are convenient for:

* Scheduled backups.
* Off-site backup storage.
* Dataset migration.
* Development environment initialization.
* Disaster recovery.

### 🖆 Reduced Continuous Disk Activity

Unlike AOF logging, RDB does not need to record every write operation continuously.

Disk activity is concentrated around snapshot operations.

# 🗁 RDB Disadvantages

### 🖆 Potential Data Loss

RDB snapshots are periodic.

If Redis crashes after a snapshot and before the next successful snapshot, recent changes may be lost.

### 🖆 Fork Overhead

Creating a background snapshot requires process creation and Copy-on-Write memory management.

Large datasets and heavy write activity can increase memory pressure.

### 🖆 Snapshot I/O

Writing a large snapshot can consume substantial disk bandwidth and CPU resources.

### 🖆 Snapshot Frequency Trade-offs

Frequent snapshots reduce the potential recovery-point gap but increase operational overhead.

Infrequent snapshots reduce snapshot overhead but can increase potential data loss.

# 🗁 RDB Persistence Best Practices

* Configure snapshot rules according to acceptable recovery-point objectives.
* Monitor background snapshot success and failure.
* Ensure sufficient disk space.
* Monitor memory pressure during `BGSAVE`.
* Store independent copies of important snapshots.
* Use appropriate file permissions.
* Test restoration procedures regularly.
* Avoid running synchronous `SAVE` on busy production servers.
* Use checksums to help detect corruption.
* Coordinate backups with replication and failover architecture.
* Keep backup retention policies appropriate for the application.

# 🗁 Hands-on Lab

### 🖆 Lab: Create an RDB Snapshot

Start a Redis server and connect:

```bash
redis-cli
```

Create sample data:

```redis
SET user:1001 "Alice"
SET user:1002 "Bob"

HSET product:101 name "Keyboard" price 79.99

LPUSH queue:tasks "task-1" "task-2"

SADD roles:user:1001 "admin" "editor"

ZADD leaderboard 1500 "player:1001"
```

Create a background snapshot:

```redis
BGSAVE
```

Inspect persistence information:

```redis
INFO persistence
```

Check the last successful save:

```redis
LASTSAVE
```

Locate the RDB file:

```redis
CONFIG GET dir
CONFIG GET dbfilename
```

### 🖆 Lab: Test RDB Recovery

In an isolated development environment:

* Confirm that the background snapshot completed successfully.
* Stop Redis cleanly.
* Preserve the generated RDB file.
* Restart Redis using the same configuration and persistence directory.
* Verify the previously created keys.
* Compare the recovered dataset with the original dataset.

### 🖆 Lab: Test Snapshot Scheduling

Use a development Redis instance and configure:

```redis
CONFIG SET save "60 1"
```

Create a key:

```redis
SET snapshot:test "RDB automatic snapshot"
```

Inspect:

```redis
INFO persistence
```

Wait for the configured condition to be satisfied and check whether a new snapshot has been created.

The actual snapshot timing depends on Redis's scheduling and server activity.

# 🗁 Knowledge Check

* What is RDB persistence?
* What is the difference between `SAVE` and `BGSAVE`?
* What does the `save` configuration directive control?
* What is the default RDB filename?
* What is Copy-on-Write?
* Why can `BGSAVE` increase memory consumption?
* What happens to changes made after an RDB snapshot?
* How can you inspect the last successful RDB save?
* What are the advantages of RDB for backup and recovery?
* Why should RDB snapshots be stored independently from the production server?

# 🗁 Key Takeaways

* RDB creates point-in-time snapshots of the Redis dataset.
* The default snapshot filename is `dump.rdb`.
* Automatic snapshots are configured through `save` rules.
* `SAVE` creates a synchronous snapshot.
* `BGSAVE` creates a background snapshot.
* Background snapshots use a child process and Copy-on-Write.
* RDB supports efficient dataset recovery and convenient backups.
* Changes made after the latest successful snapshot may be lost during a failure.
* Snapshot creation requires CPU, memory, and disk resources.
* Independent backups and restoration testing are essential.

# 🗁 Further Reading

* [Redis Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis RDB Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#rdb)
* [Redis SAVE Command](https://redis.io/docs/latest/commands/save/)
* [Redis BGSAVE Command](https://redis.io/docs/latest/commands/bgsave/)
* [Redis LASTSAVE Command](https://redis.io/docs/latest/commands/lastsave/)
* [Redis INFO Command](https://redis.io/docs/latest/commands/info/)
