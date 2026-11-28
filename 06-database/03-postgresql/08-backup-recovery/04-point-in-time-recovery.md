# PostgreSQL Point-in-Time Recovery (PITR)

Point-in-Time Recovery (PITR) is a PostgreSQL recovery technique that allows a database cluster to be restored to a specific point in time.

Instead of recovering only to the moment of a backup, PostgreSQL can replay archived Write-Ahead Log (WAL) records to reconstruct database changes up to a selected recovery target.

PITR is especially useful when:

* A developer accidentally deletes important records.
* An application executes an incorrect UPDATE or DELETE statement.
* A database administrator drops an important table.
* A software bug corrupts logical application data.
* A database must be recovered to a precise historical moment.
* A production database needs recovery after an operational incident.

PITR combines a physical base backup with archived WAL files.

# 🗁 Understanding Point-in-Time Recovery

PostgreSQL uses Write-Ahead Logging (WAL) to record database changes before the corresponding data pages are written to their permanent data files.

WAL allows PostgreSQL to recover database consistency after a crash and supports replication and continuous archiving.

A physical base backup provides an initial copy of the database cluster.

Archived WAL files contain subsequent changes needed to advance that backup to a later recovery point.

The recovery process works conceptually as follows:

```text
          Physical Base Backup
                   |
                   v
             Restore Files
                   |
                   v
              Start Server
                   |
                   v
          Replay Archived WAL
                   |
                   v
           Reach Recovery Target
                   |
                   v
          Complete Recovery
                   |
                   v
          Database Available
```

Without the required WAL files, PostgreSQL cannot replay changes beyond the recovery point covered by the available backup data.

# 🗁 PITR Architecture

A typical PITR architecture contains these components:

| Component | Purpose |
| --- | --- |
| Primary PostgreSQL server | Generates database changes and WAL |
| Physical base backup | Provides the initial recoverable cluster state |
| WAL archive | Stores WAL segments for recovery |
| Backup storage | Stores base backups and archived WAL |
| Recovery server | Restores and replays the backup |
| Recovery target | Defines the desired recovery endpoint |

Example:

```text
                  Primary Server
                       |
                       v
                  WAL Generation
                       |
                       v
                 archive_command
                       |
                       v
                WAL Archive Storage
                       |
                       |
          +------------+------------+
          |                         |
          v                         v
    Base Backup A              Base Backup B
          |                         |
          +------------+------------+
                       |
                       v
               Recovery Server
                       |
                       v
                 WAL Replay
                       |
                       v
                Recovery Target
```

The base backup and archived WAL must be available together for the required recovery period.

# 🗁 WAL Archiving Configuration

WAL archiving must be enabled before a physical backup is taken if the backup is intended to support PITR using archived WAL.

Important PostgreSQL configuration settings include:

```conf
wal_level = replica

archive_mode = on

archive_command = 'test ! -f /var/lib/postgresql/archive/%f && cp %p /var/lib/postgresql/archive/%f'
```

Explanation:

* `wal_level = replica` enables the WAL information needed for physical replication and archiving.
* `archive_mode = on` enables WAL archiving.
* `archive_command` defines how completed WAL segments are copied to the archive destination.

Create the archive directory before enabling the configuration:

```bash
mkdir -p /var/lib/postgresql/archive
```

The PostgreSQL operating-system account must have appropriate write permissions.

The example command avoids overwriting an existing archive file.

If the destination file already exists, the command fails. This is intentional protection against silently replacing an archived WAL segment.

For production environments, use a reliable archival mechanism with appropriate error handling, storage monitoring, and independent backup storage.

**Important:** `archive_mode` requires a server restart to take effect. Other configuration settings may have different reload or restart requirements.

# 🗁 archive_command

PostgreSQL executes `archive_command` when a completed WAL segment is ready for archiving.

The command receives two important placeholders:

| Placeholder | Meaning |
| --- | --- |
| `%p` | Path of the WAL file to archive |
| `%f` | WAL filename |

Example:

```conf
archive_command = 'cp %p /var/lib/postgresql/archive/%f'
```

When archiving a file, PostgreSQL substitutes these placeholders with the actual source path and WAL filename.

The command must return a successful exit status only when the file has been safely archived.

If the command fails, PostgreSQL retries the archival operation.

This behavior is important because an archived WAL file must not be reported as successfully stored when the copy has failed.

A successful command should also ensure that the archived file is complete and safely persisted according to the storage system's guarantees.

# 🗁 archive_timeout

PostgreSQL normally archives a WAL segment after it becomes full or when a WAL switch occurs.

For low-traffic databases, a WAL segment might take a long time to fill.

`archive_timeout` can force a WAL segment switch after a configured period.

Example:

```conf
archive_timeout = 60s
```

This can reduce the time before recent WAL becomes available in the archive.

It does not guarantee that every transaction is archived exactly at that interval. Actual archival completion also depends on WAL switching, archiver activity, and storage availability.

Very short values can increase archive volume because partially filled WAL segments may be archived more frequently.

# 🗁 Verify WAL Archiving

PostgreSQL provides the `pg_stat_archiver` view for monitoring the archiver process.

Example:

```sql
SELECT
    archived_count,
    last_archived_wal,
    last_archived_time,
    failed_count,
    last_failed_wal,
    last_failed_time,
    stats_reset
FROM pg_stat_archiver;
```

Important columns:

| Column | Description |
| --- | --- |
| `archived_count` | Successfully archived WAL files |
| `last_archived_wal` | Most recently archived WAL filename |
| `last_archived_time` | Time of the latest successful archival |
| `failed_count` | Failed archival attempts |
| `last_failed_wal` | Most recently failed WAL filename |
| `last_failed_time` | Time of the latest failed attempt |

A growing `failed_count` or an old `last_archived_time` may indicate an archival problem.

These statistics should be interpreted alongside the current WAL activity and the expected archive frequency.

# 🗁 Create a Physical Base Backup

Use `pg_basebackup` to create a physical backup suitable for PITR.

Example:

```bash
pg_basebackup \
    -h localhost \
    -p 5432 \
    -U backup_user \
    -D /var/backups/postgresql/base \
    -F plain \
    -X stream \
    -P
```

Explanation:

* `-h`: PostgreSQL server hostname.
* `-p`: PostgreSQL port.
* `-U`: Backup replication role.
* `-D`: Destination directory.
* `-F plain`: Write a regular directory-format physical backup.
* `-X stream`: Stream WAL required for the backup.
* `-P`: Display progress.

The backup role requires appropriate replication privileges.

The target directory must be empty or otherwise suitable for the selected backup operation.

`pg_basebackup` can create a backup while PostgreSQL is running.

The backup must be stored safely and retained together with the archived WAL needed to reach the desired recovery targets.

# 🗁 Understanding Recovery Targets

PostgreSQL supports several recovery target types.

| Target | Purpose |
| --- | --- |
| `recovery_target_time` | Recover to a specified timestamp |
| `recovery_target_xid` | Recover to a transaction ID |
| `recovery_target_lsn` | Recover to a WAL Log Sequence Number |
| `recovery_target_name` | Recover to a named restore point |
| `recovery_target = immediate` | Stop as soon as a consistent state is reached |

These targets help control how far PostgreSQL replays archived WAL.

For many operational recovery tasks, `recovery_target_time` is the most convenient option.

# 🗁 Recovery Configuration

PostgreSQL uses recovery settings to control WAL replay.

For PostgreSQL 12 and later, recovery configuration is normally stored in `postgresql.conf`, an included configuration file, or another supported configuration source.

The `recovery.signal` file tells PostgreSQL to enter recovery mode and perform recovery using the configured recovery settings.

Example configuration:

```conf
restore_command = 'cp /var/lib/postgresql/archive/%f %p'

recovery_target_time = '2026-11-24 08:30:00+06'

recovery_target_action = 'promote'
```

Explanation:

* `restore_command` retrieves archived WAL files.
* `recovery_target_time` identifies the requested recovery timestamp.
* `recovery_target_action` controls what happens after reaching the target.

Create the recovery signal file in the restored data directory:

```bash
touch /var/lib/postgresql/recovery/recovery.signal
```

The data directory must contain a valid physical base backup.

The recovery settings and signal file must be in place before starting the recovery server.

# 🗁 restore_command

`restore_command` tells PostgreSQL how to retrieve an archived WAL file during recovery.

Example:

```conf
restore_command = 'cp /var/lib/postgresql/archive/%f %p'
```

The placeholders are:

| Placeholder | Meaning |
| --- | --- |
| `%f` | Requested archived WAL filename |
| `%p` | Destination path where PostgreSQL expects the file |

PostgreSQL invokes this command when it needs a WAL file.

If the requested file is unavailable, the command should return a nonzero exit status.

For a remote archive, the command may retrieve files from network storage or object storage through an appropriate archive-retrieval utility.

The recovery process also needs access to the archived files required by the base backup.

# 🗁 recovery_target_time

Use `recovery_target_time` to recover to a specific timestamp.

Example:

```conf
recovery_target_time = '2026-11-24 08:30:00+06'
```

PostgreSQL replays WAL until it reaches the requested recovery point.

Use an explicit timezone offset or another unambiguous timestamp representation.

A recovery timestamp is interpreted in relation to transaction commit records and the available WAL. It should not be treated as a guarantee that every operation occurring at exactly that wall-clock instant can be reconstructed independently.

# 🗁 recovery_target_inclusive

The `recovery_target_inclusive` setting controls whether recovery includes the transaction identified by a recovery target.

Example:

```conf
recovery_target_inclusive = on
```

With `on`, recovery includes the transaction associated with the target where applicable.

With `off`, recovery stops before that transaction.

This setting is relevant to transaction-oriented recovery targets, including timestamp and transaction ID targets.

Choose the setting deliberately when recovering around a known destructive transaction.

# 🗁 recovery_target_action

After PostgreSQL reaches the requested recovery target, `recovery_target_action` determines what happens next.

Supported actions include:

| Action | Behavior |
| --- | --- |
| `pause` | Pause recovery after reaching the target |
| `promote` | Complete recovery and allow the server to accept writes |
| `shutdown` | Shut down the server after reaching the target |

Example:

```conf
recovery_target_action = 'pause'
```

Using `pause` can be useful when an administrator wants to inspect the recovered database before allowing normal application access.

The default behavior and available settings should be checked against the PostgreSQL version in use.

# 🗁 Create a Named Restore Point

PostgreSQL provides `pg_create_restore_point()` to create a named recovery marker in WAL.

Example:

```sql
SELECT pg_create_restore_point('before_schema_migration');
```

The function returns an LSN associated with the restore point.

A named restore point can be used as a recovery target:

```conf
recovery_target_name = 'before_schema_migration'
```

Named restore points are useful before risky operations such as:

* Schema migrations.
* Bulk updates.
* Data imports.
* Application releases.
* Large maintenance operations.

A restore point is not a backup by itself.

A suitable base backup and the required archived WAL must still exist.

# 🗁 PostgreSQL 12+ Recovery Files

PostgreSQL 12 changed the way recovery configuration is handled.

Older PostgreSQL versions used recovery-specific configuration files such as:

* `recovery.conf`
* `recovery.done`

PostgreSQL 12 and later use:

* `postgresql.conf` or included configuration files for recovery parameters.
* `recovery.signal` to request archive recovery.
* `standby.signal` to request standby mode.

For modern PostgreSQL installations, do not create `recovery.conf`.

Always verify the recovery procedure for the specific major version being used.

# 🗁 Complete PITR Example

Consider a database that receives an accidental destructive SQL command.

Example incident:

```sql
DELETE FROM public.orders;
```

The application team discovers the problem and wants to recover the database to a point shortly before the deletion.

Assume the following:

* A valid physical base backup exists.
* WAL archiving was enabled before that backup.
* All required archived WAL files are available.
* The recovery is performed on an isolated server.
* The target recovery time is known.

**Prepare the recovery directory**

Restore the physical base backup into a separate data directory.

For a plain-format base backup, copy its contents into the recovery data directory while preserving required ownership and permissions.

**Configure WAL retrieval**

Add the recovery settings to the restored cluster's configuration:

```conf
restore_command = 'cp /var/lib/postgresql/archive/%f %p'

recovery_target_time = '2026-11-24 08:25:00+06'

recovery_target_action = 'pause'
```

**Create the recovery signal**

```bash
touch /var/lib/postgresql/recovery/recovery.signal
```

**Start the recovery server**

Start PostgreSQL using the restored data directory and an isolated port.

For example:

```bash
pg_ctl \
    -D /var/lib/postgresql/recovery \
    -o "-p 5433" \
    -l /var/log/postgresql/recovery.log \
    start
```

**Inspect recovery**

Connect to the recovery server:

```bash
psql -h localhost -p 5433 -U postgres -d company_db
```

Validate:

* Expected tables exist.
* Important records are present.
* The destructive operation has not been replayed.
* Data relationships and constraints are intact.
* Application queries behave as expected.

**Complete recovery**

If the recovered state is correct, complete the recovery process using the configured recovery action or the appropriate administrative promotion procedure.

With `recovery_target_action = 'pause'`, an administrator can inspect the paused recovery state and then promote the server using the supported recovery-control procedure.

Once promoted, the server becomes a writable primary and begins a new WAL history.

**Reconnect the application**

Only after validation and the required operational checks should applications be redirected to the recovered database.

# 🗁 PITR Recovery Timeline

Example:

```text
08:00  Base Backup
  |
  v
08:05  Normal Database Activity
  |
  v
08:15  Application Migration
  |
  v
08:20  Accidental DELETE
  |
  v
08:25  Desired Recovery Target
  |
  v
08:30  Incident Discovered
  |
  v
08:45  Recovery Started
  |
  v
09:00  Database Validated
```

The recovery process restores the base backup and replays archived WAL only up to the requested recovery point.

The resulting database excludes transactions that committed after the selected target.

# 🗁 Recovery to a New Timeline

After PITR recovery is completed and the server is promoted, PostgreSQL creates a new timeline.

A timeline represents a particular history of WAL records.

Timelines allow PostgreSQL to distinguish different database histories that originate from a common point.

For example:

```text
                 Timeline 1
                      |
                      |
                Recovery Target
                      |
              +-------+-------+
              |               |
              v               v
         Timeline 1      Timeline 2
         Old History     New History
                              |
                              v
                       New Transactions
```

The original primary history and the recovered server's new history can diverge.

This matters when managing WAL archives and subsequent backups.

Use timeline-aware WAL archival and recovery procedures.

Do not assume that WAL from one timeline can be substituted freely for WAL from another.

# 🗁 PITR Limitations

PITR is powerful, but it has operational requirements and limitations.

* A valid physical base backup is required.
* Required WAL files must be available.
* WAL archiving must be configured and functioning.
* Recovery can take considerable time for large databases.
* Missing WAL segments can prevent recovery to the requested target.
* Recovery targets must be selected carefully.
* The restored database may require application-level validation.
* Recovery to a historical point does not automatically merge later transactions.
* A promoted recovery server starts a new timeline.
* Configuration and external dependencies may require separate restoration.

A PITR strategy should always be tested before a production incident occurs.

# 🗁 Common PITR Problems

**Missing WAL Segment**

Example:

```text
FATAL: could not restore file "00000001000000000000000A"
```

Possible causes:

* WAL file was never archived.
* Archive storage is unavailable.
* WAL retention deleted a required file.
* Incorrect restore command.
* Incorrect archive location.

**Archive Command Failure**

Possible causes:

* Insufficient filesystem permissions.
* Full archive disk.
* Network storage outage.
* Incorrect command syntax.
* Archive destination unavailable.

Inspect:

```sql
SELECT *
FROM pg_stat_archiver;
```

**Recovery Target Not Reached**

Possible causes:

* Requested timestamp is outside available WAL history.
* Required WAL files are missing.
* Recovery configuration is incorrect.
* The recovery target is beyond the available recovery range.

**Incorrect Recovery Directory**

Possible causes:

* Invalid base backup.
* Wrong data directory.
* Incorrect file ownership.
* Incomplete restoration of physical files.

**Timeline Problems**

Possible causes:

* Incorrect timeline history files.
* Missing archived WAL from the required timeline.
* Mixing archive files from different database histories.

# 🗁 PITR Security and Operational Best Practices

* Store base backups separately from the production database.
* Archive WAL to independent storage.
* Encrypt backup and archive data.
* Restrict archive access.
* Monitor archival failures.
* Monitor archive storage capacity.
* Retain WAL for the complete required recovery window.
* Preserve timeline history files.
* Document recovery timestamps and timezone conventions.
* Test recovery using isolated infrastructure.
* Validate restored application data.
* Avoid promoting an unverified recovery server.
* Maintain a tested recovery runbook.
* Coordinate backup retention with WAL retention.

# 🗁 Practical Exercises

**Exercise: Enable WAL Archiving**

* Configure `archive_mode`.
* Configure `archive_command`.
* Create the archive directory.
* Set correct filesystem permissions.
* Restart PostgreSQL.
* Verify that WAL files are archived.

**Exercise: Create a Base Backup**

* Create a physical backup using `pg_basebackup`.
* Inspect its contents.
* Verify the backup.
* Store it outside the database data directory.

**Exercise: Create a Restore Point**

* Create a test database.
* Insert sample records.
* Call `pg_create_restore_point()`.
* Record the returned LSN.
* Verify that the restore point appears in the WAL history.

**Exercise: Perform Time-Based Recovery**

* Create a base backup.
* Insert sample data.
* Record a recovery target timestamp.
* Perform additional transactions.
* Restore the base backup.
* Replay WAL to the target.
* Verify the recovered data.

**Exercise: Recover from Accidental Deletion**

* Create a test table.
* Insert several records.
* Create a restore point.
* Delete records.
* Recover to the earlier restore point.
* Verify that the records are available.

**Exercise: Simulate Archive Failure**

* Temporarily make the archive destination unavailable.
* Observe archiver statistics.
* Restore archive availability.
* Verify that pending WAL files are archived.

**Exercise: Document Recovery Procedures**

* Define RPO and RTO.
* Document base backup locations.
* Document WAL archive locations.
* Record recovery commands.
* Define validation steps.
* Measure recovery duration.

# 🗁 Knowledge Check

* What is Point-in-Time Recovery?
* What is the role of a physical base backup?
* What is WAL archiving?
* Why must WAL archiving be enabled before the backup used for PITR?
* What does `archive_mode` do?
* What is the purpose of `archive_command`?
* What do `%p` and `%f` represent?
* What is the purpose of `archive_timeout`?
* How can archiving activity be monitored?
* What does `pg_basebackup` do?
* What is `restore_command`?
* What does `recovery_target_time` do?
* What is the purpose of `recovery.signal`?
* What is the difference between `recovery.signal` and `standby.signal`?
* What does `recovery_target_action` control?
* What is a named restore point?
* What does `pg_create_restore_point()` return?
* Why does PITR create a new timeline after promotion?
* What happens when a required WAL segment is missing?
* Why should recovery be tested on an isolated server?

# 🗁 Key Takeaways

* PITR restores a PostgreSQL cluster to a selected historical recovery point.
* It combines a physical base backup with archived WAL.
* WAL archiving must be configured and monitored.
* `pg_basebackup` creates physical backups.
* `restore_command` retrieves archived WAL during recovery.
* Recovery targets can be specified by time, transaction ID, LSN, or named restore point.
* `recovery.signal` initiates archive recovery in PostgreSQL 12 and later.
* Recovery settings and file requirements differ between PostgreSQL versions.
* Promotion after PITR creates a new timeline.
* Missing WAL files can prevent successful recovery.
* Recovery must be validated before applications are redirected.
* Regular recovery testing is essential for reliable disaster recovery.

# 🗁 Further Reading

* [PostgreSQL Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html)
* [PostgreSQL WAL Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html)
* [PostgreSQL pg_basebackup](https://www.postgresql.org/docs/current/app-pgbasebackup.html)
* [PostgreSQL pg_verifybackup](https://www.postgresql.org/docs/current/app-pgverifybackup.html)
* [PostgreSQL Recovery Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html)
* [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html)
