# Redis RDB vs AOF

Redis provides two primary persistence mechanisms: RDB (Redis Database) and AOF (Append Only File).

Both mechanisms protect Redis data against certain types of failures by storing information on disk.

However, they use different storage strategies, have different performance characteristics, and provide different recovery behaviors.

Understanding these differences is essential when designing Redis infrastructure for development and production environments.

# 🗁 Understanding the Core Difference

The fundamental difference is how each mechanism persists data.

### 🖆 RDB: Snapshot-Based Persistence

RDB periodically captures the current Redis dataset and saves it as a binary snapshot.

Example:

```redis
SET user:1001 "Alice"
SET user:1002 "Bob"
SET user:1003 "Charlie"

BGSAVE
```

Redis creates a snapshot containing the current state of the dataset.

```text
Redis Dataset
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

RDB preserves the state of the dataset at a particular point in time.

Changes made after the snapshot require another successful snapshot to be included in the RDB file.

### 🖆 AOF: Operation-Based Persistence

AOF records write operations that modify Redis data.

Example:

```redis
SET user:1001 "Alice"
SET user:1002 "Bob"
INCR counter:visits
```

Redis records the operations in its AOF persistence data.

```text
Redis Write Commands
        |
        v
    AOF Buffer
        |
        v
  Operating System
        |
        v
    AOF Files
        |
        v
    Disk Storage
```

During recovery, Redis replays the recorded operations to reconstruct the dataset.

# 🗁 RDB vs AOF Comparison

| Feature | RDB | AOF |
| --- | --- | --- |
| Persistence model | Point-in-time snapshots | Write-operation log |
| Storage format | Binary snapshot | Command serialization and optional RDB base |
| Default filename | `dump.rdb` | Multipart AOF files |
| Data capture | Periodic or manual | Continuous recording of writes |
| Recovery method | Load snapshot | Load base and replay incremental operations |
| Recovery speed | Generally faster | Depends on AOF size and rewrite state |
| File size | Usually compact | Can be larger before rewriting |
| Write overhead | Concentrated around snapshots | Ongoing recording and synchronization |
| Durability | Depends on snapshot frequency | Depends on synchronization policy |
| Backup suitability | Very convenient | Requires careful handling of AOF files |
| Rewrite mechanism | New snapshot | AOF rewrite |
| Memory overhead | Fork and Copy-on-Write | Rewrite can also involve fork and Copy-on-Write |

Neither mechanism guarantees zero data loss under every failure scenario.

# 🗁 Performance Comparison

Persistence introduces additional resource consumption.

The impact depends on dataset size, write workload, storage hardware, and configuration.

### 🖆 RDB Performance

RDB does not need to record every write operation continuously.

Its primary costs occur during snapshot creation.

Important considerations:

* Background snapshot creation uses a child process.
* Copy-on-Write can increase memory consumption.
* Serialization consumes CPU resources.
* Snapshot writing consumes disk bandwidth.
* Large datasets can increase snapshot duration.

RDB is often suitable when compact snapshots and efficient restoration are important.

### 🖆 AOF Performance

AOF records write operations and periodically synchronizes persistence data according to its configured policy.

Important considerations:

* Write operations introduce additional persistence work.
* `appendfsync always` can increase write latency significantly.
* `appendfsync everysec` generally offers a practical balance.
* AOF rewriting consumes CPU, memory, and disk resources.
* Large AOF datasets can increase recovery time.

AOF is useful when more granular recovery is important.

# 🗁 Durability Comparison

Durability describes how reliably acknowledged data survives failures.

### 🖆 RDB Durability

RDB saves snapshots according to configured conditions.

Example:

```conf
save 900 1
save 300 10
save 60 10000
```

Suppose the latest successful snapshot contains:

```text
user:1001 = Alice
```

After the snapshot, Redis processes:

```redis
SET user:1002 "Bob"
SET user:1003 "Charlie"
```

If Redis crashes before another successful snapshot, the two newer records may not be recovered from RDB.

The possible recovery-point gap depends on snapshot frequency and successful snapshot completion.

### 🖆 AOF Durability

AOF durability depends on its synchronization policy.

```conf
appendonly yes
appendfsync everysec
```

With `everysec`, Redis requests synchronization approximately once per second.

This usually provides a smaller potential recovery-point gap than periodic RDB snapshots.

However, the actual durability guarantee depends on the operating system and storage hardware.

### 🖆 Durability Summary

| Requirement | RDB | AOF |
| --- | --- | --- |
| Periodic recovery points | Excellent | Possible through rewrite and backup |
| More granular write recovery | Limited by snapshot frequency | Better suited |
| Stronger synchronization control | No equivalent per-write policy | Yes |
| Minimal persistence overhead between snapshots | Yes | No |
| Zero-loss guarantee | No | Not automatically |

# 🗁 Recovery Comparison

Recovery speed matters when Redis must return to service quickly.

### 🖆 RDB Recovery

Redis loads a serialized snapshot into memory.

```text
Redis Startup
     |
     v
Read dump.rdb
     |
     v
Load Dataset
     |
     v
Redis Ready
```

Recovery performance depends on:

* Snapshot size.
* Storage read speed.
* Available memory.
* CPU performance.
* Dataset complexity.

RDB generally offers efficient recovery for large datasets.

### 🖆 AOF Recovery

Redis reconstructs the dataset using the AOF base and incremental data.

```text
Redis Startup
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
Redis Ready
```

Recovery performance depends on:

* AOF size.
* Number of recorded operations.
* Base file format.
* Incremental file size.
* CPU and storage performance.

AOF rewriting and an RDB preamble can reduce recovery overhead.

# 🗁 Storage Comparison

RDB and AOF store data differently, which affects storage requirements.

### 🖆 RDB Storage

RDB stores a serialized representation of the current dataset.

Example:

```text
redis-data/
└── dump.rdb
```

RDB snapshots are generally compact because they do not preserve every historical write operation.

### 🖆 AOF Storage

Modern Redis versions use multipart AOF persistence.

Example:

```text
redis-data/
└── appendonlydir/
    ├── appendonly.aof.manifest
    ├── appendonly.aof.1.base.rdb
    └── appendonly.aof.1.incr.aof
```

AOF storage can grow as new write operations are recorded.

Rewriting reduces unnecessary historical operations.

### 🖆 Storage Summary

| Consideration | RDB | AOF |
| --- | --- | --- |
| Typical storage size | Smaller | Often larger before rewrite |
| Historical operations | Not retained | Recorded until rewritten |
| Storage growth | Periodic snapshots | Continuous write logging |
| Compression | Optional RDB compression | Depends on base format and configuration |
| Cleanup | Replace older snapshot | Managed through rewrite and multipart file lifecycle |

# 🗁 Backup and Disaster Recovery

RDB and AOF can both contribute to a recovery strategy, but their operational characteristics differ.

### 🖆 RDB for Backups

RDB is particularly convenient for scheduled backups.

A typical workflow:

```text
Redis Production
       |
       v
  BGSAVE
       |
       v
   dump.rdb
       |
       v
 Copy to Backup Storage
       |
       v
  Retention Policy
       |
       v
 Disaster Recovery
```

Advantages:

* Compact backup files.
* Convenient copying and archiving.
* Simple snapshot-based restoration.
* Suitable for retaining multiple recovery points.

### 🖆 AOF for Recovery

AOF is useful when recovering changes made after the latest RDB snapshot.

However, backing up AOF requires preserving the complete consistent set of files, including the manifest and referenced base and incremental files.

Copying only one incremental file is not a complete AOF backup.

### 🖆 Recommended Backup Strategy

A practical approach can combine:

* Periodic RDB snapshots.
* AOF persistence for more granular recovery.
* Independent backup storage.
* Multiple backup generations.
* Regular restoration testing.
* Documented recovery procedures.

Persistence files stored on the production server alone are not sufficient protection against infrastructure loss.

# 🗁 Using RDB and AOF Together

Redis supports enabling both persistence mechanisms.

Example configuration:

```conf
save 900 1
save 300 10
save 60 10000

appendonly yes
appendfsync everysec
```

With this configuration:

* Redis periodically creates RDB snapshots.
* Redis records write operations through AOF.
* RDB provides compact recovery points.
* AOF provides a more granular recovery source.
* Redis uses AOF during startup recovery when AOF is enabled and usable.

```text
                    Redis
                      |
              In-memory Dataset
                      |
             +--------+--------+
             |                 |
             v                 v
        RDB Snapshot        AOF Persistence
             |                 |
             v                 v
          dump.rdb          AOF Files
             |                 |
             +--------+--------+
                      |
                      v
                Disk Storage
```

Using both mechanisms provides flexibility, but also increases storage and operational requirements.

# 🗁 Choosing Between RDB and AOF

The right persistence strategy depends on application requirements.

### 🖆 Choose RDB When

* Periodic recovery points are sufficient.
* Compact backups are important.
* Fast dataset restoration is a priority.
* Redis is primarily used as a cache.
* Historical write operations are unnecessary.
* Snapshot-based backup workflows are preferred.

### 🖆 Choose AOF When

* More granular recovery is required.
* Redis stores important application state.
* The application changes data frequently.
* Synchronization policy needs to be configurable.
* Periodic RDB snapshots alone do not satisfy the recovery-point objective.

### 🖆 Choose Both When

* Redis stores valuable application data.
* Both compact backups and granular recovery are important.
* Additional storage and persistence overhead are acceptable.
* A more comprehensive recovery strategy is required.

# 🗁 Practical Architecture Examples

### 🖆 Cache-Only Application

Consider an application where Redis stores temporary cached database results.

```text
Application
    |
    v
 Redis Cache
    |
    v
 PostgreSQL Database
```

If the Redis cache is lost, the application can regenerate cached values from PostgreSQL.

Possible strategy:

* RDB snapshots for convenient recovery, if useful.
* AOF may be unnecessary for disposable cache data.
* Ensure the primary database remains the authoritative source.

### 🖆 Session Storage

Consider an application where Redis stores active user sessions.

```text
       Web Application
              |
              v
          Redis
              |
              v
       Session Storage
```

Losing session data can force users to authenticate again.

Possible strategy:

* Enable AOF with an appropriate synchronization policy.
* Use RDB snapshots for backup.
* Configure key expiration.
* Use replication and independent backups where required.

### 🖆 Important Application State

Consider a system that uses Redis for counters, job metadata, or other valuable state.

```text
        Application
             |
             v
           Redis
             |
       +-----+-----+
       |           |
       v           v
      RDB         AOF
       |           |
       +-----+-----+
             |
             v
       Backup Storage
```

Possible strategy:

* Enable both RDB and AOF.
* Monitor persistence health.
* Store independent backups.
* Test recovery procedures.
* Consider whether Redis is an appropriate authoritative data store for the information.

# 🗁 Important Operational Considerations

### 🖆 Persistence Does Not Replace Replication

Persistence stores data on disk.

Replication copies data to other Redis instances.

A replicated instance may also have persistence enabled, but replication alone does not provide an independent backup history.

### 🖆 Replication Does Not Replace Backups

Accidental deletion or application-level corruption can be propagated to replicas.

Independent backups help recover earlier valid states.

### 🖆 Persistence Does Not Guarantee Application-Level Consistency

Redis persistence preserves Redis state.

It does not automatically coordinate Redis writes with transactions in PostgreSQL, MongoDB, or another external database.

Distributed consistency requires application-level design.

### 🖆 Persistence Has Resource Costs

Both RDB and AOF can consume:

* CPU
* Memory
* Disk space
* Disk bandwidth
* Background processing capacity

Persistence should be tested under realistic workload conditions.

# 🗁 Hands-on Comparison Lab

### 🖆 Lab: Compare RDB and AOF

Use an isolated Redis development environment.

Inspect the current persistence configuration:

```redis
CONFIG GET save

CONFIG GET appendonly

CONFIG GET appendfsync

INFO persistence
```

Create sample data:

```redis
SET user:1001 "Alice"

SET user:1002 "Bob"

INCR counter:visits

HSET product:101 name "Keyboard" price 79.99
```

### 🖆 Lab: Create an RDB Snapshot

Execute:

```redis
BGSAVE
```

Wait until the snapshot completes.

Inspect:

```redis
INFO persistence
```

Record the latest successful snapshot time.

### 🖆 Lab: Enable AOF

Execute:

```redis
CONFIG SET appendonly yes
```

Inspect:

```redis
INFO persistence
```

Create additional data:

```redis
SET user:1003 "Charlie"

INCR counter:visits

HSET product:102 name "Mouse" price 29.99
```

### 🖆 Lab: Compare Persistence Files

Inspect the configured Redis directory and AOF directory.

Compare:

* RDB file size.
* AOF base and incremental files.
* Persistence operation status.
* Storage consumption.

### 🖆 Lab: Compare Recovery

In an isolated environment:

* Preserve the RDB snapshot.
* Preserve the complete AOF file set.
* Test recovery using RDB without AOF.
* Test recovery with AOF enabled.
* Compare the recovered dataset.
* Record startup and recovery times.

Use separate test directories or instances so that one experiment does not overwrite the other experiment's persistence files.

# 🗁 Knowledge Check

* What is the fundamental difference between RDB and AOF?
* Why is RDB generally suitable for backups?
* Why can AOF provide a more granular recovery point?
* How does `appendfsync` affect AOF durability?
* Why can AOF files grow over time?
* What is the purpose of AOF rewriting?
* Why is RDB recovery generally faster?
* What happens when both RDB and AOF are enabled?
* Which persistence mechanism does Redis prefer during startup when usable AOF persistence is enabled?
* Why should multipart AOF files be backed up together?
* Why is replication not a replacement for independent backups?
* When would you choose RDB, AOF, or both?

# 🗁 Key Takeaways

* RDB is snapshot-based persistence.
* AOF is write-operation-based persistence.
* RDB generally provides compact snapshots and efficient recovery.
* AOF offers configurable synchronization and more granular recovery.
* AOF rewriting controls unnecessary log growth.
* Redis uses AOF for startup recovery when AOF is enabled and usable.
* Both mechanisms can be enabled simultaneously.
* Persistence introduces CPU, memory, and storage overhead.
* Replication and backups solve different operational problems.
* The correct persistence strategy depends on recovery objectives and workload requirements.

# 🗁 Further Reading

* [Redis Persistence Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)
* [Redis RDB Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#rdb)
* [Redis AOF Persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/#aof)
* [Redis BGSAVE Command](https://redis.io/docs/latest/commands/bgsave/)
* [Redis BGREWRITEAOF Command](https://redis.io/docs/latest/commands/bgrewriteaof/)
* [Redis INFO Command](https://redis.io/docs/latest/commands/info/)
