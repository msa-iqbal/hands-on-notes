# Redis AOF Persistence

AOF (Append Only File) is a Redis persistence mechanism that records write operations in an append-only log.

Instead of periodically saving the entire dataset as a snapshot, AOF records the commands that modify Redis data.

During recovery, Redis replays the recorded operations to reconstruct the dataset.

AOF is particularly useful when an application needs a more granular recovery point than periodic RDB snapshots can provide.

Common use cases include:

* Session storage
* Shopping carts
* Application state
* Counters and statistics
* Background job queues
* Redis Streams
* Data that changes frequently

# 🗁 Understanding AOF Persistence

AOF records write operations performed against Redis.

Consider these commands:

```redis
SET user:1001 "Alice"

INCR counter:visits

HSET product:101 name "Keyboard" price 79.99

LPUSH queue:emails "email-1"
```

When AOF is enabled, Redis records the corresponding write operations in its persistence log.

Conceptually, the log contains operations that can reconstruct the dataset:

```text
SET user:1001 "Alice"
INCR counter:visits
HSET product:101 name "Keyboard" price 79.99
LPUSH queue:emails "email-1"
```

The actual AOF representation uses Redis's command serialization protocol, not necessarily the exact human-readable formatting shown above.

```text
                Application
                     |
                     v
                Redis Server
                     |
                     v
               Write Commands
                     |
                     v
                AOF Buffer
                     |
                     v
              Operating System
                 Write Buffer
                     |
                     v
                appendonly.aof
                     |
                     v
                 Disk Storage
```

AOF allows Redis to reconstruct the dataset by replaying the persisted operations.

# 🗁 How AOF Works

AOF persistence involves several stages.

### 🖆 Command Execution

A client sends a write command to Redis:

```redis
SET user:1001 "Alice"
```

Redis processes the command and updates its in-memory dataset.

### 🖆 Append to AOF Buffer

When AOF is enabled, Redis also records the write operation in its AOF buffer.

The buffer holds data before it is written to the operating system.

### 🖆 Write to Operating System

Redis writes buffered AOF data to the operating system.

The operating system may initially retain this data in its own memory buffers rather than immediately committing it to persistent storage.

### 🖆 Synchronize to Disk

Redis uses the configured `appendfsync` policy to determine when to request synchronization to disk.

The synchronization policy directly affects durability and performance.

### 🖆 Recovery

When Redis restarts, it reads the AOF persistence data and replays the operations to reconstruct its dataset.

# 🗁 AOF Synchronization Policies

Redis provides three primary AOF synchronization policies through the `appendfsync` configuration directive.

### 🖆 Always

```conf
appendfsync always
```

Redis requests an `fsync` operation after every write operation.

Advantages:

* Stronger durability against process or system failures.
* Smaller potential recovery-point gap.

Disadvantages:

* Higher disk I/O overhead.
* Increased write latency.
* Performance depends heavily on storage hardware.

This policy is useful when minimizing the loss of acknowledged writes is a high priority.

It still depends on the underlying storage system correctly honoring synchronization requests.

### 🖆 Everysec

```conf
appendfsync everysec
```

Redis synchronizes AOF data approximately once per second.

Advantages:

* Good balance between durability and performance.
* Lower synchronization overhead than `always`.
* Commonly suitable for production workloads.

Disadvantages:

* Recent writes may be lost if a failure occurs before synchronization completes.
* Actual behavior depends on operating system and storage infrastructure.

This is the commonly used default AOF synchronization policy.

### 🖆 No

```conf
appendfsync no
```

Redis does not explicitly request synchronization for each write according to a fixed schedule.

The operating system determines when buffered data is synchronized.

Advantages:

* Lower synchronization overhead for Redis.
* Potentially higher write throughput.

Disadvantages:

* Less predictable durability.
* A larger amount of recently written data may be lost during a failure.

This policy prioritizes performance over predictable persistence timing.

### 🖆 Policy Comparison

| Policy | Synchronization | Performance | Durability |
| --- | --- | --- | --- |
| `always` | After every write | Lower | Stronger |
| `everysec` | Approximately once per second | Balanced | Balanced |
| `no` | Operating-system controlled | Potentially higher | Less predictable |

The exact performance and durability characteristics depend on the workload and storage infrastructure.

# 🗁 AOF Configuration

AOF behavior is controlled through Redis configuration.

The primary configuration file is commonly:

```text
redis.conf
```

### 🖆 Enable AOF

```conf
appendonly yes
```

This enables AOF persistence.

### 🖆 Configure Synchronization

```conf
appendfsync everysec
```

This configures approximately one-second synchronization.

### 🖆 Configure AOF Directory

Modern Redis versions use a dedicated AOF directory.

```conf
appenddirname "appendonlydir"
```

### 🖆 Configure AOF Rewrite Thresholds

```conf
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

These settings control automatic AOF rewriting.

* `auto-aof-rewrite-percentage` defines the required growth relative to the previous rewrite baseline.
* `auto-aof-rewrite-min-size` defines the minimum AOF size before automatic rewriting is considered.

The rewrite is triggered when the configured conditions are met.

### 🖆 Configure AOF Rewrite During RDB Loading

```conf
aof-use-rdb-preamble yes
```

This setting enables the RDB preamble for rewritten AOF files.

It allows Redis to store the base portion in an RDB-compatible format, followed by incremental AOF data.

This can improve loading performance compared with replaying a complete history of individual commands.

# 🗁 Redis AOF File Structure

Modern Redis versions use a multipart AOF format.

Instead of relying on one continuously growing file, Redis organizes AOF persistence around multiple files and a manifest.

A typical directory may look like:

```text
appendonlydir/
│
├── appendonly.aof.manifest
│
├── appendonly.aof.1.base.rdb
│
├── appendonly.aof.1.incr.aof
│
└── appendonly.aof.2.incr.aof
```

The exact filenames and number of files vary over time.

### 🖆 Base File

The base file contains the dataset representation created during an AOF rewrite.

Depending on configuration, it can use:

* RDB format
* AOF command format

### 🖆 Incremental Files

Incremental AOF files record write operations performed after the base file was created.

Additional incremental files may be created during subsequent operations.

### 🖆 Manifest File

The manifest identifies the files that make up the active multipart AOF.

Redis uses it to determine which base and incremental files should be loaded during recovery.

Do not manually rename, delete, or edit multipart AOF files or their manifest.

# 🗁 AOF Recovery

When AOF persistence is enabled and valid, Redis uses AOF data to reconstruct the dataset during startup.

```text
                 Redis Startup
                       |
                       v
                Read Configuration
                       |
                       v
                Detect AOF Enabled
                       |
                       v
               Read AOF Manifest
                       |
                       v
                 Load Base File
                       |
                       v
             Replay Incremental Files
                       |
                       v
                Reconstruct Dataset
                       |
                       v
                  Redis Ready
```

### 🖆 Example Recovery

Suppose Redis has recorded these operations:

```redis
SET user:1001 "Alice"

INCR counter:visits

HSET product:101 price 79.99
```

During recovery, Redis replays these operations.

The reconstructed dataset contains:

```redis
GET user:1001

GET counter:visits

HGET product:101 price
```

Expected results:

```text
"Alice"
(integer) 1
"79.99"
```

The actual recovered state depends on the valid persisted operations and any configured recovery behavior.

# 🗁 AOF Rewrite

As Redis continues recording write operations, the AOF can grow significantly.

For example:

```redis
SET counter 10
SET counter 20
SET counter 30
SET counter 40
```

Only the final value is needed to reconstruct the current state:

```redis
SET counter 40
```

AOF rewriting creates a more compact representation of the current dataset.

It does not simply remove arbitrary portions of the existing log.

Instead, Redis generates a new base representation that preserves the current logical dataset.

### 🖆 Why AOF Rewrite Is Important

Without rewriting:

* The AOF can grow continuously.
* Recovery may require replaying a large number of operations.
* Disk usage can increase unnecessarily.

After rewriting:

* Redundant historical operations can be eliminated.
* The persistence representation becomes more compact.
* Recovery can become faster.

### 🖆 Manual AOF Rewrite

Redis provides the `BGREWRITEAOF` command.

```redis
BGREWRITEAOF
```

Example response:

```text
Background append only file rewriting started
```

Redis performs the rewrite in the background.

During the rewrite, new writes continue to be recorded so that they are not lost from the persistence process.

In modern multipart AOF, Redis coordinates the base file, incremental files, and manifest during this process.

### 🖆 Automatic AOF Rewrite

Redis can automatically trigger AOF rewriting when configured size conditions are satisfied.

Example:

```conf
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

A rewrite can be considered when the AOF has grown by the configured percentage relative to its previous rewrite baseline and has reached the minimum configured size.

# 🗁 AOF Commands

Redis provides several commands for inspecting and managing AOF persistence.

### 🖆 CONFIG GET

Inspect AOF configuration:

```redis
CONFIG GET appendonly

CONFIG GET appendfsync

CONFIG GET appenddirname

CONFIG GET auto-aof-rewrite-percentage

CONFIG GET auto-aof-rewrite-min-size
```

### 🖆 CONFIG SET

Enable AOF at runtime:

```redis
CONFIG SET appendonly yes
```

Redis performs the necessary persistence setup.

For durable deployment configuration, also update the configuration file or use the appropriate configuration-management mechanism.

### 🖆 BGREWRITEAOF

Request a background AOF rewrite:

```redis
BGREWRITEAOF
```

### 🖆 INFO PERSISTENCE

Inspect AOF status:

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

Field availability varies by Redis version.

# 🗁 AOF Error Handling

AOF files can become damaged due to unexpected failures, storage problems, or incomplete writes.

Redis includes mechanisms for handling certain AOF loading errors.

### 🖆 Incomplete AOF Writes

An unexpected termination can leave an incomplete final command in an AOF file.

Redis may be able to identify and handle an incomplete trailing command during startup.

The behavior depends on the type and location of the corruption and the Redis version.

### 🖆 AOF Load Errors

Redis generally reports persistence-loading errors when it encounters invalid AOF data.

For supported AOF repair scenarios, Redis provides the `redis-check-aof` utility.

Example:

```bash
redis-check-aof --fix /path/to/appendonly.aof
```

This example illustrates the traditional single-file AOF format.

For multipart AOF deployments, use the repair procedure appropriate to the Redis version and multipart AOF layout. Do not run a single-file repair command against an arbitrary component of a multipart AOF set.

Before attempting repairs:

* Stop the Redis server.
* Create a separate copy of all persistence files.
* Identify the exact file and error.
* Use the matching Redis utility and version.
* Validate the repaired data before returning the instance to service.

Repair operations can discard damaged trailing data. Always preserve the original files.

# 🗁 AOF and RDB Together

Redis supports enabling both RDB and AOF.

Example:

```conf
save 900 1
save 300 10
save 60 10000

appendonly yes
appendfsync everysec
```

With both enabled:

* RDB creates periodic snapshots.
* AOF records write operations.
* Redis uses AOF for startup recovery when AOF is enabled and usable.
* RDB remains useful for backup and migration workflows.

This combination provides flexibility for different persistence requirements.

# 🗁 AOF Advantages

### 🖆 More Granular Recovery

AOF can preserve changes made after the latest RDB snapshot.

The amount of potentially lost data depends on the synchronization policy and storage behavior.

### 🖆 Configurable Durability

Different synchronization policies allow operators to balance durability and performance.

### 🖆 Compact Representation Through Rewriting

AOF rewriting reduces unnecessary historical operations by representing the current dataset more efficiently.

### 🖆 Useful for Frequently Changing Data

AOF is valuable when Redis data changes frequently and periodic snapshots alone do not provide the desired recovery point.

# 🗁 AOF Disadvantages

### 🖆 Additional Disk Usage

AOF can consume more storage than an RDB snapshot, particularly before rewriting.

### 🖆 Write I/O Overhead

AOF introduces additional disk-related work.

The impact depends on the synchronization policy and storage performance.

### 🖆 Potentially Slower Recovery

Replaying many operations can take longer than loading an RDB snapshot.

The RDB preamble and AOF rewrite can reduce this overhead.

### 🖆 Operational Complexity

Multipart AOF, background rewriting, synchronization, and recovery procedures introduce additional operational considerations.

# 🗁 AOF Best Practices

* Enable AOF when a more granular recovery point is required.
* Choose `appendfsync` according to durability and latency requirements.
* Understand that `everysec` can lose recent unsynchronized writes.
* Monitor AOF file size and rewrite operations.
* Configure automatic rewrite thresholds appropriately.
* Ensure sufficient disk capacity.
* Monitor persistence errors and synchronization delays.
* Preserve complete multipart AOF sets during backup and recovery.
* Test AOF restoration regularly.
* Keep independent backups.
* Avoid manually editing active AOF files.
* Use Redis-supported repair procedures for damaged files.

# 🗁 Hands-on Lab

### 🖆 Lab: Enable AOF

Use an isolated development Redis instance.

Connect:

```bash
redis-cli
```

Inspect current AOF configuration:

```redis
CONFIG GET appendonly

CONFIG GET appendfsync
```

Enable AOF:

```redis
CONFIG SET appendonly yes
```

Verify:

```redis
INFO persistence
```

### 🖆 Lab: Generate Write Operations

Create sample data:

```redis
SET user:1001 "Alice"

INCR counter:visits

HSET product:101 name "Keyboard" price 79.99

LPUSH queue:tasks "task-1" "task-2"

SADD roles:user:1001 "admin" "editor"
```

Inspect the AOF directory using the configured directory and operating-system tools.

### 🖆 Lab: Test Synchronization Configuration

Inspect the current policy:

```redis
CONFIG GET appendfsync
```

Change the policy in your development environment:

```redis
CONFIG SET appendfsync always
```

Generate write operations:

```redis
INCR counter:visits

SET persistence:test "always"
```

Inspect persistence statistics:

```redis
INFO persistence
```

Compare with:

```redis
CONFIG SET appendfsync everysec
```

Observe the differences in behavior and performance under a controlled workload.

### 🖆 Lab: Rewrite AOF

Generate repeated updates:

```redis
SET product:101:price 10

SET product:101:price 20

SET product:101:price 30

SET product:101:price 40
```

Run:

```redis
BGREWRITEAOF
```

Inspect:

```redis
INFO persistence
```

Verify that the final value remains:

```redis
GET product:101:price
```

Expected result:

```text
"40"
```

### 🖆 Lab: Test AOF Recovery

In an isolated environment:

* Enable AOF.
* Create several keys and data structures.
* Confirm that AOF persistence is active.
* Allow the configured synchronization policy to operate.
* Restart Redis using the same persistence directory.
* Verify that the expected dataset is restored.
* Inspect the AOF-related statistics.

# 🗁 Knowledge Check

* What is AOF persistence?
* How does AOF differ from RDB?
* What happens when Redis executes a write command with AOF enabled?
* What is the purpose of `appendfsync`?
* What is the difference between `always`, `everysec`, and `no`?
* Why does an AOF file grow over time?
* What is AOF rewriting?
* What does `BGREWRITEAOF` do?
* What is the purpose of the AOF manifest?
* Why does Redis use incremental AOF files?
* How does Redis reconstruct data from AOF?
* Why should multipart AOF files be backed up together?

# 🗁 Key Takeaways

* AOF records Redis write operations for persistence.
* Redis reconstructs its dataset by replaying persisted operations.
* `appendfsync` controls the synchronization policy.
* `always`, `everysec`, and `no` provide different durability and performance trade-offs.
* AOF can grow significantly over time.
* AOF rewriting creates a more compact representation of the current dataset.
* `BGREWRITEAOF` performs rewriting in the background.
* Modern Redis versions use a multipart AOF format with a manifest.
* AOF recovery can be more expensive than loading an RDB snapshot.
* Independent backups and tested recovery procedures remain essential.

# 🗁 Further Reading

* [Redis Persistence Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis AOF Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#aof)
* [Redis BGREWRITEAOF Command](https://redis.io/docs/latest/commands/bgrewriteaof/)
* [Redis INFO Command](https://redis.io/docs/latest/commands/info/)
* [Redis CONFIG GET Command](https://redis.io/docs/latest/commands/config-get/)
* [Redis CONFIG SET Command](https://redis.io/docs/latest/commands/config-set/)
