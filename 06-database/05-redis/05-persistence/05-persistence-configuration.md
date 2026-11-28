# Redis Persistence Configuration

Redis persistence configuration determines how Redis saves its in-memory dataset to disk and how it recovers that data after a restart.

Redis provides two primary persistence mechanisms:

* **RDB:** Periodic point-in-time snapshots.
* **AOF:** Write-operation logging.

Both mechanisms can be configured independently or enabled together.

A proper persistence configuration should consider:

* Data durability requirements.
* Recovery Point Objective (RPO).
* Recovery Time Objective (RTO).
* Disk capacity.
* Memory consumption.
* CPU and I/O overhead.
* Backup and restoration requirements.

# 🗁 Understanding Redis Configuration Files

Redis persistence settings are commonly managed through the `redis.conf` configuration file.

A typical configuration may contain:

```conf
# Working directory
dir /var/lib/redis

# RDB filename
dbfilename dump.rdb

# Automatic RDB snapshots
save 900 1
save 300 10
save 60 10000

# Enable AOF
appendonly yes

# AOF synchronization policy
appendfsync everysec

# AOF directory
appenddirname "appendonlydir"
```

The actual configuration file location depends on the operating system and installation method.

Common locations include:

```text
/etc/redis/redis.conf
/etc/redis.conf
/usr/local/etc/redis.conf
```

Find the configuration file used by a running Redis process through its service configuration or process arguments.

# 🗁 Configuring RDB Persistence

RDB configuration controls automatic snapshots, snapshot file location, compression, checksums, and failure behavior.

### 🖆 Automatic Snapshot Rules

The `save` directive defines when Redis should create automatic snapshots.

```conf
save 900 1
save 300 10
save 60 10000
```

These rules mean:

| Rule | Condition |
| --- | --- |
| `save 900 1` | At least one write change within 900 seconds |
| `save 300 10` | At least ten write changes within 300 seconds |
| `save 60 10000` | At least 10,000 write changes within 60 seconds |

Redis evaluates the configured conditions and schedules a snapshot when a rule is satisfied.

Disable automatic snapshots:

```conf
save ""
```

This disables automatic RDB snapshot scheduling. Manual snapshot commands can still be used.

### 🖆 Configure RDB Filename

```conf
dbfilename dump.rdb
```

This specifies the RDB snapshot filename.

For example:

```conf
dbfilename production.rdb
```

The file is created in the configured Redis working directory.

### 🖆 Configure RDB Directory

```conf
dir /var/lib/redis
```

This defines the directory used for persistence files.

With the default filename, the resulting path is:

```text
/var/lib/redis/dump.rdb
```

Ensure the Redis process has appropriate permissions to access this directory.

### 🖆 Configure RDB Compression

```conf
rdbcompression yes
```

When enabled, Redis compresses suitable string objects in the RDB file.

Advantages:

* Smaller snapshot files.
* Reduced storage consumption.
* Potentially lower backup transfer costs.

Trade-off:

* Additional CPU consumption during snapshot creation and loading.

### 🖆 Configure RDB Checksums

```conf
rdbchecksum yes
```

This enables checksum generation for RDB files and verification during loading.

Checksums help detect corruption in persisted snapshot data.

### 🖆 Configure Snapshot Failure Behavior

```conf
stop-writes-on-bgsave-error yes
```

When enabled, Redis can stop accepting writes after a background RDB save fails.

This helps prevent applications from continuing to write when the configured snapshot operation is unsuccessful.

The behavior should be selected according to the application's durability requirements.

# 🗁 Configuring AOF Persistence

AOF configuration controls whether Redis records write operations, how frequently it synchronizes data, and when it rewrites the persistence files.

### 🖆 Enable AOF

```conf
appendonly yes
```

This enables AOF persistence.

Disable AOF:

```conf
appendonly no
```

### 🖆 Configure AOF Synchronization

```conf
appendfsync everysec
```

Available policies:

| Policy | Behavior |
| --- | --- |
| `always` | Request synchronization after every write |
| `everysec` | Request synchronization approximately once per second |
| `no` | Let the operating system control synchronization timing |

Example for stronger synchronization:

```conf
appendfsync always
```

Example for balanced durability and performance:

```conf
appendfsync everysec
```

Example prioritizing write performance:

```conf
appendfsync no
```

### 🖆 Configure AOF Directory

Modern Redis versions use a dedicated directory for multipart AOF files.

```conf
appenddirname "appendonlydir"
```

The directory is located relative to the configured Redis working directory.

Example:

```text
/var/lib/redis/
├── dump.rdb
└── appendonlydir/
    ├── appendonly.aof.manifest
    ├── appendonly.aof.1.base.rdb
    └── appendonly.aof.1.incr.aof
```

The exact file layout depends on Redis version and persistence activity.

### 🖆 Configure Automatic AOF Rewrite

```conf
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

These settings control automatic AOF rewriting.

`auto-aof-rewrite-percentage` specifies the required growth relative to the previous rewrite baseline.

`auto-aof-rewrite-min-size` specifies the minimum AOF size before automatic rewriting is considered.

For example, with a 100% threshold, Redis can consider rewriting when the AOF has approximately doubled relative to its previous rewrite baseline, provided the minimum size condition is also satisfied.

Disable automatic rewriting by setting:

```conf
auto-aof-rewrite-percentage 0
```

Manual rewriting remains available.

### 🖆 Configure RDB Preamble for AOF

```conf
aof-use-rdb-preamble yes
```

This allows rewritten AOF files to use an RDB-format base followed by incremental AOF data.

It can improve startup recovery performance compared with replaying a complete history of individual commands.

# 🗁 Configuring RDB and AOF Together

Redis supports enabling both persistence mechanisms.

Example configuration:

```conf
# Working directory
dir /var/lib/redis

# RDB settings
dbfilename dump.rdb
save 900 1
save 300 10
save 60 10000
rdbcompression yes
rdbchecksum yes

# AOF settings
appendonly yes
appenddirname "appendonlydir"
appendfsync everysec

# AOF rewrite settings
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
aof-use-rdb-preamble yes

# Snapshot failure behavior
stop-writes-on-bgsave-error yes
```

This configuration provides:

* Periodic RDB snapshots.
* AOF write-operation persistence.
* Approximately one-second AOF synchronization.
* Automatic AOF rewriting.
* RDB compression and checksum support.

When both mechanisms are enabled, Redis uses AOF for startup recovery when valid AOF persistence is available.

RDB snapshots remain useful for independent backups and recovery workflows.

# 🗁 Runtime Persistence Configuration

Redis supports changing many configuration settings while the server is running.

The primary commands are:

* `CONFIG GET`
* `CONFIG SET`
* `CONFIG REWRITE`

### 🖆 CONFIG GET

Read configuration values:

```redis
CONFIG GET save

CONFIG GET appendonly

CONFIG GET appendfsync

CONFIG GET dir

CONFIG GET dbfilename

CONFIG GET rdbcompression

CONFIG GET rdbchecksum
```

Example response:

```text
1) "appendonly"
2) "yes"
```

The response format contains configuration names and their corresponding values.

### 🖆 CONFIG SET

Change a supported configuration setting at runtime:

```redis
CONFIG SET appendfsync everysec
```

Enable AOF:

```redis
CONFIG SET appendonly yes
```

Change snapshot rules:

```redis
CONFIG SET save "900 1 300 10 60 10000"
```

Redis applies the changes according to the setting's runtime support and operational requirements.

Some settings have restrictions or side effects. Always check the documentation for the Redis version being used.

### 🖆 CONFIG REWRITE

Redis can rewrite supported runtime configuration changes into its configuration file.

```redis
CONFIG REWRITE
```

This operation updates the configuration file associated with the running Redis instance.

Important considerations:

* Redis must be able to identify the relevant configuration file.
* The process needs appropriate filesystem permissions.
* The file should be backed up before automated modification.
* Not every deployment uses a writable local configuration file.

Runtime changes are not automatically guaranteed to survive a restart unless they are persisted through the configuration file or another configuration-management mechanism.

# 🗁 Managing RDB Persistence

Redis provides commands for manually managing snapshots.

### 🖆 Create a Background Snapshot

```redis
BGSAVE
```

Redis creates an RDB snapshot using a background process.

### 🖆 Create a Synchronous Snapshot

```redis
SAVE
```

Redis creates the snapshot synchronously and blocks normal command processing while it performs the operation.

Use this only when synchronous execution is appropriate.

### 🖆 Check the Last Successful Snapshot

```redis
LASTSAVE
```

This returns the Unix timestamp of the last successful RDB save.

### 🖆 Inspect Snapshot Status

```redis
INFO persistence
```

Useful fields include:

```text
rdb_bgsave_in_progress
rdb_last_bgsave_status
rdb_last_save_time
rdb_changes_since_last_save
rdb_last_bgsave_time_sec
```

# 🗁 Managing AOF Persistence

Redis also provides commands for inspecting and managing AOF.

### 🖆 Enable AOF at Runtime

```redis
CONFIG SET appendonly yes
```

Redis performs the necessary setup for AOF persistence.

### 🖆 Change Synchronization Policy

```redis
CONFIG SET appendfsync everysec
```

### 🖆 Rewrite AOF

```redis
BGREWRITEAOF
```

Redis starts a background AOF rewrite operation.

### 🖆 Inspect AOF Status

```redis
INFO persistence
```

Useful fields include:

```text
aof_enabled
aof_rewrite_in_progress
aof_rewrite_scheduled
aof_last_bgrewrite_status
aof_last_write_status
aof_current_size
aof_base_size
aof_pending_bio_fsync
aof_delayed_fsync
```

Field availability depends on the Redis version.

# 🗁 Persistence Configuration Profiles

Different workloads require different persistence configurations.

The following examples are starting points rather than universal production settings.

### 🖆 Profile: Disposable Cache

Use this profile when Redis stores data that can be regenerated from an authoritative database.

```conf
save ""
appendonly no
```

Characteristics:

* No automatic RDB snapshots.
* AOF disabled.
* Lower persistence-related disk activity.
* Cache data can be rebuilt after data loss.

Use only when losing the Redis dataset is acceptable.

### 🖆 Profile: Periodic Snapshots

Suitable for applications that can tolerate losing changes made after the latest successful snapshot.

```conf
save 900 1
save 300 10
save 60 10000

appendonly no
```

Characteristics:

* Automatic RDB snapshots.
* Compact persistence files.
* Periodic recovery points.
* No AOF write-operation log.

### 🖆 Profile: AOF with Balanced Synchronization

Suitable when more granular recovery is required.

```conf
save 900 1
save 300 10
save 60 10000

appendonly yes
appendfsync everysec
```

Characteristics:

* RDB snapshots.
* AOF persistence.
* Approximately one-second synchronization.
* Additional storage and I/O overhead.

### 🖆 Profile: AOF with Stronger Synchronization

```conf
appendonly yes
appendfsync always
```

Characteristics:

* Synchronization requested after every write operation.
* Higher disk I/O overhead.
* Potentially higher write latency.
* Stronger durability behavior when the storage stack correctly honors synchronization requests.

Benchmark this configuration against the application's latency requirements.

### 🖆 Profile: Combined Production Persistence

```conf
dir /var/lib/redis

save 900 1
save 300 10
save 60 10000

dbfilename dump.rdb
rdbcompression yes
rdbchecksum yes

appendonly yes
appenddirname "appendonlydir"
appendfsync everysec

auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

aof-use-rdb-preamble yes

stop-writes-on-bgsave-error yes
```

This configuration combines periodic snapshots and AOF persistence.

Production deployment should also include independent backups, monitoring, storage-capacity planning, and tested recovery procedures.

# 🗁 Persistence Monitoring

Persistence configuration is only useful when its operational behavior is monitored.

### 🖆 Monitor RDB Operations

```redis
INFO persistence
```

Monitor:

* Background snapshot status.
* Last successful snapshot time.
* Snapshot duration.
* Changes since the last successful snapshot.
* Snapshot failures.

### 🖆 Monitor AOF Operations

Monitor:

* Whether AOF is enabled.
* Last AOF write status.
* Last rewrite status.
* Current AOF size.
* Rewrite activity.
* Pending synchronization operations.
* Delayed synchronization.

### 🖆 Monitor Disk Usage

On Linux:

```bash
du -sh /var/lib/redis
```

Inspect available disk space:

```bash
df -h /var/lib/redis
```

Inspect directory contents:

```bash
ls -lh /var/lib/redis
```

Use the actual persistence directory configured for your Redis instance.

### 🖆 Monitor Memory

Inspect Redis memory statistics:

```redis
INFO memory
```

Important fields include:

```text
used_memory
used_memory_peak
used_memory_rss
maxmemory
mem_fragmentation_ratio
```

Monitor operating-system memory as well, particularly during background snapshots and AOF rewrites.

# 🗁 Persistence Security and File Permissions

Redis persistence files may contain sensitive application data.

Treat RDB and AOF files as confidential database assets.

Recommended practices:

* Restrict access to persistence directories.
* Run Redis under a dedicated operating-system account.
* Avoid world-readable persistence files.
* Protect backup storage.
* Encrypt backups when required.
* Protect credentials and encryption keys.
* Avoid exposing persistence files through public web directories.
* Monitor unauthorized file access.
* Secure the network and administrative access to Redis.

Example Linux permissions:

```bash
sudo chown -R redis:redis /var/lib/redis

sudo chmod 750 /var/lib/redis
```

Actual permissions should follow the deployment's security requirements and service configuration.

# 🗁 Persistence Configuration Troubleshooting

### 🖆 RDB Snapshot Is Not Created

Inspect:

```redis
INFO persistence
CONFIG GET save
CONFIG GET dir
CONFIG GET dbfilename
```

Check:

* Whether automatic snapshot rules are configured.
* Whether a snapshot condition has been satisfied.
* Whether the Redis process can write to the persistence directory.
* Whether disk space is available.
* Whether the last background save failed.

### 🖆 AOF Is Not Enabled

Inspect:

```redis
CONFIG GET appendonly
INFO persistence
```

If appropriate:

```redis
CONFIG SET appendonly yes
```

For a durable deployment, also update the persistent configuration source.

### 🖆 AOF Rewrite Fails

Inspect:

```redis
INFO persistence
```

Check:

* Available disk space.
* Directory permissions.
* Memory pressure.
* Persistence error messages.
* Operating-system resource limits.

### 🖆 Redis Cannot Write Persistence Files

Inspect the directory:

```bash
ls -ld /var/lib/redis
```

Check ownership:

```bash
stat /var/lib/redis
```

Check available disk space:

```bash
df -h /var/lib/redis
```

Ensure the Redis process has the permissions it needs.

### 🖆 Redis Fails During Startup

Inspect:

* Redis logs.
* The active configuration file.
* The configured persistence directory.
* RDB and AOF file integrity.
* AOF manifest references.
* Available memory and disk space.

Preserve the original persistence files before attempting repairs or manual restoration.

# 🗁 Hands-on Lab

### 🖆 Lab: Inspect Existing Persistence Configuration

Connect to Redis:

```bash
redis-cli
```

Inspect:

```redis
CONFIG GET save

CONFIG GET dir

CONFIG GET dbfilename

CONFIG GET appendonly

CONFIG GET appendfsync

CONFIG GET appenddirname

INFO persistence
```

Record the current settings.

### 🖆 Lab: Configure RDB

Configure snapshot rules:

```redis
CONFIG SET save "60 1"
```

Create sample data:

```redis
SET persistence:user:1001 "Alice"

SET persistence:user:1002 "Bob"
```

Wait for the configured snapshot condition.

Inspect:

```redis
INFO persistence

LASTSAVE
```

### 🖆 Lab: Configure AOF

Enable AOF:

```redis
CONFIG SET appendonly yes
```

Set synchronization:

```redis
CONFIG SET appendfsync everysec
```

Generate write operations:

```redis
INCR persistence:counter

HSET persistence:product:101 name "Keyboard" price 79.99
```

Inspect:

```redis
INFO persistence
```

### 🖆 Lab: Rewrite AOF

Execute:

```redis
BGREWRITEAOF
```

Inspect rewrite status:

```redis
INFO persistence
```

Verify the data:

```redis
GET persistence:user:1001

GET persistence:counter

HGETALL persistence:product:101
```

### 🖆 Lab: Persist Runtime Configuration

Inspect the active configuration:

```redis
CONFIG GET appendonly

CONFIG GET appendfsync
```

If your environment uses a writable configuration file:

```redis
CONFIG REWRITE
```

Verify the configuration file and confirm that the expected settings are present.

### 🖆 Lab: Test Recovery

In a dedicated development environment:

* Configure RDB and AOF.
* Create sample data.
* Wait for persistence operations to complete.
* Preserve the complete persistence directory.
* Restart Redis.
* Verify the recovered dataset.
* Inspect persistence statistics.
* Document the recovery time and any errors.

# 🗁 Knowledge Check

* Which Redis configuration directive controls automatic RDB snapshots?
* What does `dbfilename` configure?
* What is the purpose of `dir`?
* How does `rdbcompression` affect snapshots?
* What does `rdbchecksum` provide?
* What is the purpose of `appendonly`?
* What are the differences between AOF synchronization policies?
* What does `appenddirname` configure?
* How does Redis determine when to rewrite AOF?
* What is the purpose of `CONFIG GET`?
* What does `CONFIG REWRITE` do?
* Which fields can help identify RDB and AOF failures?
* Why should persistence files have restricted permissions?
* Why should persistence settings be tested before production deployment?

# 🗁 Key Takeaways

* Redis persistence is configured primarily through `redis.conf`.
* RDB snapshots are controlled through `save` rules.
* AOF is enabled through `appendonly yes`.
* `appendfsync` controls AOF synchronization behavior.
* `dir` and `dbfilename` control the RDB storage location and filename.
* Modern Redis versions use multipart AOF files.
* Runtime configuration can be inspected and changed using `CONFIG GET` and `CONFIG SET`.
* `CONFIG REWRITE` can persist supported runtime changes to the configuration file.
* `INFO persistence` provides important operational statistics.
* Persistence requires monitoring, disk-capacity planning, and secure file permissions.
* Backup and restoration procedures should be tested regularly.

# 🗁 Further Reading

* [Redis Persistence Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis Configuration](https://redis.io/docs/latest/operate/oss_and_stack/management/config/)
* [Redis CONFIG GET](https://redis.io/docs/latest/commands/config-get/)
* [Redis CONFIG SET](https://redis.io/docs/latest/commands/config-set/)
* [Redis CONFIG REWRITE](https://redis.io/docs/latest/commands/config-rewrite/)
* [Redis INFO](https://redis.io/docs/latest/commands/info/)
* [Redis BGSAVE](https://redis.io/docs/latest/commands/bgsave/)
* [Redis BGREWRITEAOF](https://redis.io/docs/latest/commands/bgrewriteaof/)
