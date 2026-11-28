# Synchronous Replication

Synchronous replication is a database replication method in which the primary coordinates transaction commits with acknowledgements from one or more replicas.

Unlike ordinary asynchronous replication, the primary waits for a configured replication acknowledgement before completing the commit response to the application.

This approach can provide stronger data durability guarantees and reduce the risk of losing acknowledged transactions during certain failures.

However, synchronous replication introduces additional latency and makes write availability more dependent on replica and network health.

# 🗁 What Is Synchronous Replication?

In synchronous replication, the primary sends database changes to one or more replicas and waits for the acknowledgement required by its configured synchronization policy.

A simplified workflow:

```text
          Application
               |
               v
         Primary Database
               |
          Execute Write
               |
               v
        Record Transaction
               |
               v
        Send Changes to Replica
               |
               v
          Replica Receives
               |
               v
       Required Acknowledgement
               |
               v
       Primary Completes Commit
               |
               v
       Application Gets Success
```

The important characteristic is that transaction completion depends on the required replica acknowledgement.

The exact acknowledgement point depends on the database engine and configuration. Some systems wait for receipt, others wait for durable storage, and some can wait for application of the changes.

# 🗁 Why Synchronous Replication Matters

Asynchronous replication allows the primary to confirm transactions without waiting for replica acknowledgement.

This is efficient, but a primary failure may occur before recent transactions reach a replica.

Synchronous replication reduces this risk by coordinating transaction completion with replica acknowledgement.

It is useful when:

* Data loss must be minimized.
* Financial transactions require strong durability.
* Important business records must survive primary failure.
* A replica must confirm transaction receipt or persistence.
* The business accepts additional write latency.

# 🗁 How Synchronous Replication Works

Consider an application transferring money between two accounts.

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

In a synchronous replication architecture, the primary performs the transaction and coordinates the configured acknowledgement with the replica.

A simplified sequence:

```text
Application          Primary             Replica
    |                   |                   |
    |--- BEGIN -------->|                   |
    |                   |                   |
    |--- UPDATE ------->|                   |
    |                   |                   |
    |--- UPDATE ------->|                   |
    |                   |                   |
    |--- COMMIT ------->|                   |
    |                   |                   |
    |                   |--- Send WAL ----->|
    |                   |                   |
    |                   |<-- Acknowledge ---|
    |                   |                   |
    |<-- Commit Success-|                   |
```

This illustrates one possible acknowledgement flow. The actual ordering and durability guarantees depend on the database's commit protocol.

# 🗁 Synchronous Acknowledgement Levels

An acknowledgement can represent different stages of replication.

These stages must not be confused.

**Received**

The replica has received the changes.

This does not necessarily mean the changes have been written to durable storage.

**Written**

The replica has written the changes to its operating-system or database write path.

This may still be different from a durable storage flush.

**Flushed**

The replica has flushed the relevant log records to durable storage according to the database's durability model.

**Applied**

The replica has processed and applied the changes to its database state.

An applied acknowledgement generally represents a later stage than simply receiving log records.

The precise semantics are database-specific.

# 🗁 Received vs Flushed vs Applied

Consider a PostgreSQL standby:

```text
Primary WAL
    |
    v
Network Transmission
    |
    v
Standby Receives WAL
    |
    v
Standby Writes WAL
    |
    v
Standby Flushes WAL
    |
    v
Standby Replays WAL
```

The stages have different implications.

| Stage | Meaning |
| --- | --- |
| Received | WAL reached the standby |
| Written | WAL was written by the standby |
| Flushed | WAL was flushed to durable storage |
| Applied | WAL was replayed into the standby database state |

Waiting for WAL flush provides stronger durability protection than waiting only for receipt.

Waiting for replay provides an additional guarantee about replica visibility.

# 🗁 Synchronous vs Asynchronous Replication

| Feature | Synchronous | Asynchronous |
| --- | --- | --- |
| Primary waits for acknowledgement | Yes, according to policy | No |
| Write latency | Generally higher | Generally lower |
| Replica dependency | Higher | Lower |
| Risk of losing acknowledged transactions | Reduced under configured failure assumptions | Higher during certain failures |
| Network sensitivity | Higher | Lower |
| Write availability during replica problems | Can be reduced | Usually less affected |
| Common use | Critical data | Read scaling and distributed workloads |

Neither approach is universally better.

The appropriate choice depends on data-loss tolerance, performance requirements, infrastructure reliability, and recovery design.

# 🗁 Advantages of Synchronous Replication

**Reduced data-loss risk**

When a transaction is acknowledged only after the required replica has durably received its log records, the acknowledged transaction is protected against certain primary failures.

**Improved recovery confidence**

A suitable synchronized replica can contain a recent transaction history.

**Stronger durability coordination**

The primary and replicas participate in a defined acknowledgement policy.

**Useful for critical workloads**

Financial, inventory, and other important systems may benefit from stronger replication guarantees.

# 🗁 Disadvantages of Synchronous Replication

**Higher transaction latency**

The primary must wait for replica acknowledgement.

**Network dependency**

Network delays directly affect transaction completion.

**Reduced write availability**

If required replicas become unavailable, the primary may be unable to complete synchronous commits.

**Operational complexity**

Replica health, synchronization policy, and failover procedures require careful management.

**Geographic latency**

Synchronous replication across distant regions can significantly increase commit latency.

# 🗁 Synchronous Replication and Network Latency

Network round-trip time is an important factor.

Suppose:

```text
Primary to Replica:
    Network round-trip time = 20 ms

Local transaction processing:
    5 ms

Replica acknowledgement:
    Required before commit response
```

The application may experience a commit latency that includes local processing and the required network and storage acknowledgement time.

A simplified model:

\[
T_{commit} \approx T_{local} + T_{ack}
\]

Where:

* \(T_{commit}\) = transaction commit response time.
* \(T_{local}\) = local database processing time.
* \(T_{ack}\) = time to receive the required acknowledgement.

Actual transaction latency depends on the database's concurrency, WAL behavior, network path, storage, and commit protocol.

# 🗁 Synchronous Replication and Availability

Synchronous replication creates a tradeoff between durability and write availability.

Consider a primary configured to require acknowledgement from a particular replica.

If that replica becomes unavailable, the primary may block or fail commits that require its acknowledgement.

```text
Normal:

Primary
   |
   v
Replica
   |
   v
Acknowledgement
   |
   v
Commit Success


Replica Failure:

Primary
   |
   v
No Required Acknowledgement
   |
   v
Commit Waits or Fails
```

Database systems provide different mechanisms for handling this situation.

Possible policies include:

* Wait for the required replica.
* Time out.
* Allow commits without synchronous acknowledgement after reconfiguration.
* Select another eligible synchronous replica.

Changing the acknowledgement policy can change the data-loss guarantees.

# 🗁 Synchronous Replication in PostgreSQL

PostgreSQL supports synchronous streaming replication through configuration parameters.

Important settings include:

* `synchronous_standby_names`
* `synchronous_commit`
* `wal_level`
* `max_wal_senders`

**Configure synchronous standby**

Example:

```conf
wal_level = replica
max_wal_senders = 10

synchronous_standby_names = 'FIRST 1 (standby_a, standby_b)'
```

This configuration requests synchronous acknowledgement from the first available eligible standby in the listed priority order.

The standby names must match their configured application names.

**Configure synchronous commit**

PostgreSQL supports several `synchronous_commit` settings.

| Setting | Behavior |
| --- | --- |
| `remote_write` | Waits for synchronous standby write acknowledgement |
| `on` | Waits for local WAL flush and synchronous standby WAL flush |
| `remote_apply` | Waits for synchronous standby replay acknowledgement |
| `local` | Waits for local WAL flush without waiting for synchronous standby acknowledgement |
| `off` | Does not wait for local WAL flush before reporting commit success |

`on` is the default setting.

The exact durability implications depend on the selected mode and the failure model.

**Set synchronous commit for a session**

```sql
SET synchronous_commit = 'on';
```

**Inspect replication status**

```sql
SELECT
    application_name,
    state,
    sync_state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn
FROM pg_stat_replication;
```

Important `sync_state` values include:

* `async`
* `potential`
* `sync`
* `quorum`

These values help identify the standby's synchronization role.

# 🗁 PostgreSQL Synchronous Commit Modes

PostgreSQL's `synchronous_commit` setting determines which acknowledgement is required before reporting transaction success.

**`remote_write`**

Waits until synchronous standbys have written the WAL to their operating system.

This does not provide the same remote durable-flush guarantee as `on`.

**`on`**

Waits until the synchronous standby has flushed the WAL to durable storage.

This provides stronger protection against a primary failure when the acknowledged standby remains available and the required failure assumptions hold.

**`remote_apply`**

Waits until the synchronous standby has replayed the transaction.

This can provide stronger read visibility guarantees on that standby, but may increase commit latency.

**`local`**

Waits for local WAL flush but does not wait for synchronous standby acknowledgement.

**`off`**

Does not wait for local WAL flush before returning commit success.

This can improve performance but weakens durability guarantees in the event of an operating-system or hardware failure.

# 🗁 PostgreSQL Quorum-Based Synchronous Replication

PostgreSQL supports quorum-based synchronous replication.

Example:

```conf
synchronous_standby_names = 'ANY 2 (standby_a, standby_b, standby_c)'
```

The primary requires acknowledgement from any two eligible standbys.

This provides more flexibility than requiring a fixed standby.

For example:

```text
                Primary
                   |
        +----------+----------+
        |          |          |
        v          v          v
     Standby A  Standby B  Standby C

       ANY 2 acknowledgements required
```

If one standby becomes unavailable, the primary can still satisfy the policy using the other two.

However, if fewer than two eligible standbys are available, commits requiring synchronous acknowledgement cannot complete normally.

# 🗁 PostgreSQL Synchronous Replication Example

Suppose a financial application uses:

```text
Primary:
    db-primary

Synchronous standbys:
    db-standby-1
    db-standby-2

Policy:
    ANY 1
```

Configuration:

```conf
synchronous_standby_names = 'ANY 1 (db-standby-1, db-standby-2)'
synchronous_commit = on
```

The primary waits for one eligible synchronous standby to flush the relevant WAL.

This allows one standby to become unavailable without necessarily preventing commits, provided another eligible standby can acknowledge them.

# 🗁 Synchronous Replication in MySQL

MySQL's traditional source-replica replication is asynchronous by default.

MySQL also supports semi-synchronous replication through its relevant plugins or components, depending on the server version and distribution.

Semi-synchronous replication is not identical to PostgreSQL synchronous streaming replication.

In MySQL semi-synchronous replication, the source waits for at least one replica to acknowledge receipt of the transaction's events.

The acknowledgement does not necessarily mean that the replica has executed the transaction or durably flushed it to storage.

**Conceptual workflow**

```text
Application
    |
    v
MySQL Source
    |
    v
Binary Log
    |
    v
Send Events
    |
    v
MySQL Replica
    |
    v
Acknowledgement
    |
    v
Source Completes Commit
```

If the required acknowledgement does not arrive within the configured timeout, MySQL can fall back to asynchronous behavior.

This means the effective durability guarantee changes when fallback occurs.

The exact configuration depends on the MySQL version and semi-synchronous replication implementation.

# 🗁 MongoDB Write Concern and Replication

MongoDB provides configurable write concern.

Write concern determines the acknowledgement required for a write operation.

Example:

```javascript
db.orders.insertOne(
  {
    orderId: 1001,
    total: 250
  },
  {
    writeConcern: {
      w: "majority",
      wtimeout: 5000
    }
  }
);
```

`w: "majority"` requests acknowledgement from a calculated majority of voting data-bearing replica-set members.

This is an acknowledgement policy rather than a direct equivalent of PostgreSQL's synchronous standby configuration.

MongoDB journaling, majority commit behavior, deployment configuration, and write-concern settings all affect durability guarantees.

An acknowledgement timeout does not necessarily mean that the write was not applied. The application may need to resolve an uncertain outcome.

# 🗁 Redis and Synchronous Replication Considerations

Redis replication is generally asynchronous.

Redis provides commands such as `WAIT` to wait for acknowledgements from a specified number of replicas for previous writes on the current connection.

Example:

```redis
SET account:1001 balance:500
WAIT 1 1000
```

This waits for one replica to acknowledge processing the relevant replication stream up to the connection's previous write position, subject to the timeout.

However:

* `WAIT` does not make Redis strongly consistent.
* Replica acknowledgement does not necessarily mean durable disk persistence.
* Acknowledgements do not guarantee that a replica will be promoted.
* Redis failover and persistence configuration remain important.

Redis also provides `WAITAOF` in supported versions for waiting on AOF fsync acknowledgements locally and on replicas.

These mechanisms improve durability coordination but should not be confused with a universal synchronous replication guarantee.

# 🗁 Choosing the Number of Synchronous Replicas

The number of required acknowledgements affects availability and durability.

Consider three replicas:

```text
Primary
   |
   +------ Replica A
   |
   +------ Replica B
   |
   +------ Replica C
```

Possible policies:

**Require one replica**

Advantages:

* Lower acknowledgement requirements.
* Can continue if other replicas fail.
* Often a practical balance.

**Require two replicas**

Advantages:

* More replica copies must acknowledge.
* May provide stronger resilience against individual replica failure.

Disadvantages:

* Higher dependency on network and replica health.
* More difficult to maintain write availability.

**Require every replica**

Advantages:

* All configured replicas must acknowledge.

Disadvantages:

* A single unavailable replica can block commits.
* Write availability becomes highly dependent on every replica.

The right policy depends on the failure model and business requirements.

# 🗁 Synchronous Replication and RPO

Synchronous replication can support very low RPO targets.

For example:

```text
Primary commits transaction
        |
        v
Replica durably acknowledges WAL
        |
        v
Primary reports success
```

If the primary fails afterward and the acknowledged replica is available and correctly promoted, the transaction can be preserved.

However, synchronous replication does not automatically guarantee zero data loss in every failure scenario.

Consider:

* Simultaneous failure of primary and acknowledging replica.
* Incorrect failover selection.
* Loss of storage durability guarantees.
* Network partition and split-brain.
* Administrative reconfiguration that weakens synchronization.
* Application-level data corruption.

RPO must be evaluated against the complete architecture and failure assumptions.

# 🗁 Synchronous Replication and RTO

Synchronous replication can reduce the amount of recovery work after primary failure because an eligible replica may already contain acknowledged transactions.

However, RTO also depends on:

* Failure detection.
* Replica promotion.
* Connection routing.
* Application reconnection.
* Database recovery.
* Validation.
* Infrastructure availability.

A system can have excellent replication durability but still have a long RTO if failover procedures are slow.

# 🗁 Geographic Synchronous Replication

Synchronous replication can be configured across separate geographic locations when supported by the database architecture.

Example:

```text
              Primary Region
                    |
                    v
               Primary DB
                    |
              Synchronous WAL
                    |
                    v
             Remote Region
                    |
                    v
              Standby DB
```

The major challenge is network latency.

Long-distance network communication increases transaction commit time.

Other considerations include:

* Inter-region network reliability.
* Bandwidth.
* Network partitions.
* Cloud-region failures.
* Cross-region storage durability.
* Failover orchestration.
* Availability requirements.

For many applications, synchronous replication within a local region and asynchronous replication to a distant region provides a more practical balance.

# 🗁 Common Synchronous Replication Mistakes

**Assuming every acknowledgement means durable storage**

Receipt, write, flush, and apply acknowledgements have different meanings.

**Ignoring network latency**

Synchronous commit latency depends on the acknowledgement path.

**Requiring too many replicas**

An unnecessarily strict policy can reduce write availability.

**Ignoring replica failures**

Unavailable required replicas may block or delay commits.

**Confusing acknowledgement with failover**

An acknowledged transaction does not automatically guarantee that the acknowledging replica will become the new primary.

**Assuming zero data loss under every failure**

Durability guarantees depend on the complete system and failure model.

**Ignoring asynchronous fallback**

A system that changes to asynchronous behavior after a timeout no longer has the same acknowledgement guarantees.

**Failing to test recovery**

The architecture must be tested under realistic failure scenarios.

# 🗁 Practical Exercise

Design synchronous replication for a financial database.

Requirements:

```text
Database:
    PostgreSQL

Primary:
    1 server

Standbys:
    3 servers

Commit policy:
    ANY 2 synchronous standbys

RPO:
    Very low

RTO:
    5 minutes

Monitoring:
    Replication state
    WAL flush position
    Commit latency
    Replica availability
```

Complete these tasks:

* Configure the primary for synchronous replication.
* Define the standby application names.
* Explain the difference between `on` and `remote_apply`.
* Explain how quorum-based acknowledgement works.
* Determine what happens if one standby fails.
* Determine what happens if two standbys fail.
* Measure the impact of network latency.
* Design a failover procedure.
* Explain which failure scenarios may still cause data loss.

# 🗁 Knowledge Check

* What is synchronous replication?
* Why does the primary wait for replica acknowledgement?
* What is the difference between received, written, flushed, and applied changes?
* How does synchronous replication affect transaction latency?
* Why can synchronous replication reduce write availability?
* What is quorum-based synchronous replication?
* What does PostgreSQL `synchronous_standby_names` control?
* What is the difference between PostgreSQL `on` and `remote_apply`?
* What is the role of `synchronous_commit`?
* How does MySQL semi-synchronous replication differ from PostgreSQL synchronous replication?
* What does MongoDB `w: "majority"` request?
* What does Redis `WAIT` provide?
* Why does synchronous replication not guarantee zero data loss under every failure?
* How does network distance affect synchronous replication?
* Why should synchronous replication be tested during failure scenarios?

# 🗁 Key Takeaways

* Synchronous replication coordinates transaction completion with replica acknowledgement.
* The acknowledgement level determines the durability guarantee.
* Receipt, write, flush, and apply are different replication stages.
* Synchronous replication reduces certain data-loss risks.
* It generally increases transaction latency.
* Unavailable required replicas can reduce write availability.
* PostgreSQL supports synchronous standby and quorum-based policies.
* MySQL semi-synchronous replication provides a different acknowledgement model.
* MongoDB uses configurable write concern.
* Redis offers acknowledgement-related commands but does not become strongly consistent through them.
* Synchronous replication must be designed around an explicit failure model.
* Independent backups and tested failover procedures remain necessary.

# 🗁 Further Reading

* PostgreSQL Synchronous Replication: <https://www.postgresql.org/docs/current/warm-standby.html#SYNCHRONOUS-REPLICATION>
* PostgreSQL `synchronous_commit`: <https://www.postgresql.org/docs/current/runtime-config-wal.html>
* MySQL Semisynchronous Replication: <https://dev.mysql.com/doc/refman/8.4/en/replication-semisync.html>
* MongoDB Write Concern: <https://www.mongodb.com/docs/manual/reference/write-concern/>
* Redis WAIT: <https://redis.io/docs/latest/commands/wait/>
* Redis WAITAOF: <https://redis.io/docs/latest/commands/waitaof/>
