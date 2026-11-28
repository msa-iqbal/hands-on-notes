# Failover

Failover is the process of switching database operations from a failed or unavailable primary server to another database server that can take over its responsibilities.

In a replicated database architecture, failover commonly involves promoting a replica to become the new primary.

The objective is to restore database availability while minimizing downtime, data loss, and operational disruption.

Failover is a critical part of high availability (HA), disaster recovery (DR), and database infrastructure management.

# 🗁 What Is Database Failover?

Database failover occurs when the current primary database becomes unavailable or is considered unhealthy, and another eligible database server takes over.

A typical primary-replica architecture:

```text
Before Failure:

             Application
                  |
                  v
             Primary DB
                  |
          +-------+-------+
          |               |
          v               v
       Replica A       Replica B


After Failover:

             Application
                  |
                  v
             Replica A
             (New Primary)
                  |
                  v
               Replica B
```

The new primary accepts write operations after promotion and appropriate routing changes.

# 🗁 Why Failover Is Important

Database failures can occur because of:

* Hardware failure.
* Operating-system crashes.
* Database process crashes.
* Storage failures.
* Network interruptions.
* Power outages.
* Cloud infrastructure failures.
* Accidental configuration changes.
* Resource exhaustion.
* Data-center outages.

Without a failover strategy, a primary database failure can interrupt the entire application.

Failover helps maintain service availability by allowing another database server to take over.

# 🗁 Failover vs Recovery

Failover and recovery are related but different operations.

| Concept | Meaning |
| --- | --- |
| Failover | Switching service to another database server |
| Recovery | Restoring a database to a usable state |
| Promotion | Changing a replica into a writable primary |
| Rejoin | Returning a former primary to the replication topology |
| Switchover | Planned transfer of primary responsibility |
| Failback | Returning primary responsibility to a preferred or original node |

Failover usually happens because of an unexpected failure.

Switchover is generally planned and controlled.

# 🗁 Failover Architecture

A common high-availability architecture includes:

* One primary database.
* One or more replicas.
* Health monitoring.
* Failure detection.
* Promotion orchestration.
* Connection routing.
* Split-brain prevention.
* Recovery procedures.

```text
                 Application
                      |
                      v
               Database Endpoint
                      |
                Failover Router
                      |
             +--------+--------+
             |                 |
             v                 v
          Primary           Replica
             |                 |
             +---- Replication-+
```

The application connects through a stable endpoint rather than depending on a hardcoded database server address.

The endpoint can be updated after a successful failover.

# 🗁 Types of Database Failover

**Automatic failover**

A monitoring or orchestration system detects a failure and promotes an eligible replica automatically.

Advantages:

* Faster recovery.
* Reduced manual intervention.
* Useful for production high-availability systems.

Disadvantages:

* Incorrect failure detection can cause unnecessary promotion.
* Network partitions can create split-brain risks.
* Automated decisions require careful safety controls.

**Manual failover**

An administrator evaluates the database topology and performs the promotion.

Advantages:

* Human control over recovery decisions.
* Useful when transaction history is uncertain.
* Suitable for planned maintenance.

Disadvantages:

* Slower recovery.
* Requires operational availability.
* Human mistakes can affect recovery.

**Planned switchover**

The primary is intentionally replaced by another server while both are healthy.

This is useful for:

* Database maintenance.
* Hardware replacement.
* Operating-system upgrades.
* Infrastructure migration.
* Testing disaster recovery procedures.

# 🗁 Failover Detection

Failure detection determines whether a database server is unavailable or unhealthy.

Common monitoring techniques include:

**Health checks**

Check whether the database responds to a connection or lightweight query.

**Heartbeat monitoring**

Nodes periodically exchange health signals.

**Connection monitoring**

Track replication connections and database communication.

**Replication monitoring**

Inspect whether replicas are receiving and applying changes.

**Resource monitoring**

Track CPU, memory, storage, and network health.

**Application monitoring**

Observe whether application requests can successfully use the database.

A failed health check does not always mean that the primary database has crashed.

For example, a network partition may prevent the monitoring system from reaching a healthy primary.

# 🗁 Failure Detection and False Positives

A false positive occurs when a healthy database is incorrectly considered failed.

Example:

```text
Monitoring System
       |
       v
Health Check
       |
       v
Network Timeout
       |
       v
Primary Marked Failed
       |
       v
Replica Promoted
```

The primary may still be running and accepting writes.

If the old primary is not isolated, both servers may accept writes.

This can create split-brain.

To reduce false positives:

* Use multiple health checks.
* Apply reasonable timeout values.
* Use failure thresholds.
* Consider network partitions.
* Separate database health from network reachability.
* Use a reliable coordination mechanism.
* Require safe promotion conditions.

# 🗁 Automatic Failover Workflow

A simplified automatic failover process:

```text
1. Monitor database health
          |
          v
2. Detect primary failure
          |
          v
3. Confirm failure condition
          |
          v
4. Prevent old primary writes
          |
          v
5. Select eligible replica
          |
          v
6. Promote replica
          |
          v
7. Update database routing
          |
          v
8. Reconnect applications
          |
          v
9. Verify database operations
```

The order of fencing and promotion is critical.

The old primary must not continue accepting conflicting writes.

# 🗁 Replica Promotion

Promotion changes a replica into a writable primary.

Before promotion, the selected replica should be evaluated for:

* Database health.
* Replication status.
* Latest received transaction position.
* Latest durable transaction position.
* Latest applied transaction position.
* Required recovery logs.
* Eligibility under the failover policy.

In asynchronous replication, replicas may contain different amounts of recent data.

Selecting the most appropriate replica is important.

Example:

```text
Primary Failure:

Primary:
    Last committed WAL = 1000

Replica A:
    Replayed WAL = 998

Replica B:
    Replayed WAL = 995

Replica C:
    Replayed WAL = 1000

Potential candidate:
    Replica C
```

This is a simplified example. Actual promotion decisions must account for durable transaction history, replication protocol semantics, and the database's recovery rules.

# 🗁 Split-Brain Prevention

Split-brain occurs when two or more database nodes independently operate as writable primaries.

Example:

```text
              Network Partition
                     |
           +---------+---------+
           |                   |
           v                   v
       Primary A           Primary B
           |                   |
           v                   v
        Writes A            Writes B
```

Both servers may accept transactions independently.

Their transaction histories can diverge.

Combining those histories later may be difficult or impossible without application-specific conflict resolution.

Split-brain prevention is one of the most important requirements of a failover architecture.

# 🗁 Fencing

Fencing prevents a failed or isolated primary from continuing to access shared resources or accept writes.

Common approaches include:

**Power fencing**

Use infrastructure management to power off or reset the old primary.

**Storage fencing**

Prevent the old primary from writing to shared storage.

**Network fencing**

Remove the old primary from application and replication networks.

**Lease-based coordination**

Require a valid time-limited leadership lease before accepting writes.

**STONITH**

STONITH means "Shoot The Other Node In The Head."

It is a cluster-management technique that forcibly powers off an unhealthy node to prevent it from continuing to operate as a primary.

Fencing must be reliable enough to prevent concurrent writable primaries.

Simply changing an application connection string is not a complete fencing mechanism.

# 🗁 Quorum and Leader Election

Quorum-based coordination helps distributed systems determine which node is allowed to become or remain the leader.

A quorum is the minimum number of participating voting members required for a decision.

For example, a three-voter cluster may require two votes.

```text
           3 Voting Members
                  |
          +-------+-------+
          |       |       |
          v       v       v
        Node A  Node B  Node C

          Quorum = 2 votes
```

If Node A becomes unavailable, Nodes B and C can still form a majority.

If only one voter remains, the cluster may refuse to elect a new leader.

This protects against conflicting leadership decisions.

However, database replication acknowledgement and leader-election quorum are not automatically the same thing.

The architecture must coordinate data durability, leadership, and fencing.

# 🗁 Failover and Replication Type

The replication mode affects failover data-loss risk.

| Replication mode | Failover implications |
| --- | --- |
| Asynchronous | Recent acknowledged transactions may be missing |
| Synchronous | Acknowledged transactions can be protected according to the configured acknowledgement policy |
| Quorum-based | Multiple acknowledgements may improve resilience, depending on the protocol |
| Consensus-based | Leader election and replicated log commitment are coordinated by a consensus protocol |

Synchronous replication does not automatically provide consensus.

A safe failover system must account for both transaction durability and exclusive leadership.

# 🗁 RPO and Failover

Recovery Point Objective (RPO) defines the maximum acceptable amount of data loss measured in time.

Examples:

```text
RPO = 0 seconds
    No committed data loss is acceptable
    under the defined failure model.

RPO = 5 minutes
    Up to five minutes of data loss
    may be acceptable.

RPO = 1 hour
    Up to one hour of data loss
    may be acceptable.
```

Asynchronous replication can have a non-zero RPO because replicas may lag behind the primary.

Synchronous replication can support a very low RPO, but the actual guarantee depends on acknowledgement policy, storage durability, replica survival, and failover correctness.

# 🗁 RTO and Failover

Recovery Time Objective (RTO) defines the maximum acceptable time required to restore service.

A simplified failover timeline:

```text
Primary Failure
      |
      v
Failure Detection
      |
      v
Replica Selection
      |
      v
Promotion
      |
      v
Routing Update
      |
      v
Application Reconnection
      |
      v
Service Restored
```

RTO includes the time required for the entire process, not only replica promotion.

Factors affecting RTO include:

* Failure detection intervals.
* Promotion duration.
* Database crash recovery.
* DNS or proxy updates.
* Connection pool recovery.
* Application retries.
* Infrastructure automation.
* Validation procedures.

# 🗁 PostgreSQL Failover

PostgreSQL physical standby servers can be promoted to become independent writable servers.

A common manual promotion command is:

```bash
pg_ctl promote -D /var/lib/postgresql/data
```

Alternatively, SQL can be used on a standby:

```sql
SELECT pg_promote();
```

After promotion, the standby exits recovery and accepts writes.

Inspect its role:

```sql
SELECT pg_is_in_recovery();
```

A false result indicates that the server is no longer in recovery.

Inspect replication status on the primary before failure:

```sql
SELECT
    application_name,
    state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn,
    sync_state
FROM pg_stat_replication;
```

PostgreSQL does not provide a complete automatic failover manager as part of ordinary streaming replication configuration.

External orchestration tools can provide monitoring, promotion, leader management, and routing.

Examples include Patroni and pg_auto_failover.

# 🗁 PostgreSQL Former Primary Recovery

After failover, the former primary must not simply restart as an independent writable server.

It may contain transactions that are absent from the newly promoted primary.

The former primary must be reconciled with the new timeline.

A common method is `pg_rewind`, when its prerequisites are satisfied.

Example:

```bash
pg_rewind \
    --target-pgdata=/var/lib/postgresql/data \
    --source-server="host=new-primary port=5432 user=rewind_user dbname=postgres"
```

The former primary can then be configured as a standby and restarted.

The exact procedure depends on PostgreSQL version, WAL availability, configuration, and recovery state.

# 🗁 MySQL Failover

MySQL failover promotes an eligible replica to become the new source.

A failover process should evaluate:

* Replica health.
* Replication thread status.
* Executed GTID set.
* Retrieved GTID set.
* Transaction history.
* Replication delay.
* Whether the old source is fenced.

Inspect replication state:

```sql
SHOW REPLICA STATUS\G
```

GTID-based replication makes transaction history comparison and topology changes easier than relying only on file and position coordinates.

After selecting a replica, the orchestration process can stop replication and configure the promoted server as the new source.

Example:

```sql
STOP REPLICA;
```

The exact promotion and reconfiguration commands depend on the topology and MySQL version.

For managed environments, use the database platform's supported failover mechanism.

# 🗁 MongoDB Replica Set Failover

MongoDB replica sets support automatic primary election.

When the current primary becomes unavailable, eligible voting members participate in an election.

A secondary can become the new primary if it satisfies election requirements.

```text
Before Failure:

          Primary
          /     \
         v       v
     Secondary Secondary


After Election:

        New Primary
             |
       +-----+-----+
       |           |
       v           v
    Secondary  Secondary
```

Inspect replica-set status:

```javascript
rs.status();
```

Inspect the replica-set configuration:

```javascript
rs.conf();
```

MongoDB elections depend on voting configuration, member health, and election rules.

Write concern affects which writes are acknowledged and the data durability available during failover.

Applications should use appropriate connection strings and retry behavior to discover the new primary.

# 🗁 Redis Failover

Redis failover depends on the deployment architecture.

In Redis Sentinel deployments, Sentinel monitors the primary and replicas and can coordinate promotion of a replica.

Example:

```redis
SENTINEL get-master-addr-by-name mymaster
```

A manual failover can be requested through Sentinel:

```redis
SENTINEL FAILOVER mymaster
```

Redis Cluster has its own node and replica failover mechanisms.

Inspect cluster state:

```redis
CLUSTER INFO
```

Inspect node information:

```redis
CLUSTER NODES
```

Redis failover may lose recently acknowledged writes because replication is generally asynchronous.

Commands such as `WAIT` improve acknowledgement coordination but do not provide a universal consensus-based durability guarantee.

# 🗁 DNS, Proxies, and Application Routing

After promotion, applications must connect to the new primary.

Common routing strategies include:

**DNS-based routing**

Update a database hostname to point to the new primary.

**Database proxy**

Use a proxy to direct writes to the current primary.

**Virtual IP**

Move a virtual IP address to the promoted server.

**Service discovery**

Publish the new primary endpoint through a service registry.

**Cloud-managed endpoints**

Use a managed database endpoint that follows the current primary.

DNS-based routing may be affected by client and resolver caching.

Connection pools may also retain connections to the former primary.

Applications should support connection failures, reconnection, and safe retries.

# 🗁 Application Retry and Transaction Safety

Applications often experience temporary connection errors during failover.

Retrying operations can help restore service, but retries must be designed carefully.

Consider:

```text
Application sends payment request
          |
          v
Primary commits payment
          |
          v
Connection fails before response
          |
          v
Application retries
```

The application does not know whether the first transaction committed.

Blindly retrying could create a duplicate payment.

Use idempotency keys or another application-level deduplication mechanism.

Example:

```sql
CREATE TABLE payment_requests (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    idempotency_key UUID NOT NULL UNIQUE,
    amount NUMERIC(12, 2) NOT NULL,
    status TEXT NOT NULL
);
```

The application should use the same idempotency key when retrying the same logical request.

This allows the system to recognize an already-processed operation.

Retries should also use:

* Bounded retry counts.
* Exponential backoff.
* Jitter.
* Appropriate timeouts.
* Transaction-aware error handling.

# 🗁 Planned Switchover vs Emergency Failover

A planned switchover can be safer because the current primary is available.

A typical process:

```text
1. Verify replica health.
2. Confirm replication has caught up.
3. Stop or restrict new writes.
4. Allow active transactions to finish.
5. Perform controlled role transition.
6. Update routing.
7. Verify application operations.
```

Emergency failover is different because the primary may be unavailable and transaction history may be incomplete.

The recovery procedure must account for uncertainty about the final committed transactions.

# 🗁 Failback

Failback is the process of returning primary responsibility to a preferred or original database server after the failure has been resolved.

A safe process generally includes:

* Recovering the former primary.
* Synchronizing it with the current primary.
* Verifying replication health.
* Confirming the intended failback topology.
* Performing a planned switchover.
* Updating routing.
* Verifying application behavior.

Failback should not be treated as an automatic reversal of failover.

A new primary may have accepted transactions that the old primary never received.

# 🗁 Failover Testing

A failover architecture should be tested regularly.

Testing should include:

**Database process failure**

Stop the primary database process and verify detection and promotion.

**Network partition**

Isolate the primary from selected nodes and verify that fencing and leader election prevent split-brain.

**Replica failure**

Stop a replica and verify that the remaining topology behaves as expected.

**Storage failure**

Simulate a database storage problem using an appropriate test environment.

**Application reconnection**

Verify that application connection pools recover.

**Transaction uncertainty**

Test requests where a commit succeeds but the response is lost.

**Former primary rejoin**

Verify that the former primary can safely rejoin as a replica.

**Backup restoration**

Restore backups and verify the recovery process independently of replication.

Never rely only on a successful promotion test. Test the complete recovery lifecycle.

# 🗁 Failover Monitoring Checklist

Monitor these areas:

| Category | Important metrics |
| --- | --- |
| Primary health | Availability, process status, query response |
| Replica health | Availability, replication connection |
| Replication | Lag, WAL position, log position |
| Promotion | Election state, promotion duration |
| Network | Latency, packet loss, connectivity |
| Storage | Disk capacity, I/O errors |
| Application | Connection errors, retry counts |
| Availability | Downtime, RTO |
| Durability | Transaction loss, RPO |
| Safety | Fencing status, leader uniqueness |

Alerts should identify both immediate failures and conditions that increase future failover risk.

# 🗁 Common Failover Mistakes

**Promoting a stale replica**

The selected replica may be missing important transactions.

**Failing to fence the old primary**

The old primary may continue accepting writes.

**Assuming replication means backup**

Replication can reproduce accidental changes and corruption.

**Ignoring application reconnection**

Database promotion does not automatically restore application connections.

**Using unsafe retries**

A request may have committed before the connection failed.

**Ignoring DNS caching**

Clients may continue using the former primary address.

**Failing to test failback**

A former primary may not be able to rejoin without reconciliation.

**Assuming synchronous replication guarantees zero data loss**

The actual guarantee depends on the configured acknowledgement policy and failure model.

**Relying on a single monitoring signal**

A temporary network problem can be mistaken for a database failure.

# 🗁 Practical Exercise

Design a high-availability PostgreSQL architecture.

Requirements:

```text
Primary:
    PostgreSQL

Standbys:
    2

Replication:
    Synchronous for one eligible standby

Failover:
    Automatic with safe promotion

RPO:
    Very low

RTO:
    5 minutes

Routing:
    Stable application endpoint

Monitoring:
    Database health
    Replication lag
    Promotion status
    Application connectivity
```

Complete these tasks:

* Configure physical streaming replication.
* Configure synchronous acknowledgement.
* Deploy a failover manager.
* Define failure detection thresholds.
* Implement fencing.
* Test primary process failure.
* Test a network partition.
* Promote an eligible standby.
* Update the application endpoint.
* Verify transaction consistency.
* Rejoin the former primary.
* Test failback.
* Document recovery procedures.

# 🗁 Knowledge Check

* What is database failover?
* What is the difference between failover and switchover?
* What is replica promotion?
* What is failure detection?
* Why can a network partition create false failure detection?
* What is split-brain?
* What is fencing?
* What is STONITH?
* How does quorum help with leader election?
* How does replication mode affect failover data-loss risk?
* What is RPO?
* What is RTO?
* How can PostgreSQL promote a standby?
* What is the role of `pg_rewind`?
* How does MongoDB elect a new primary?
* How does Redis Sentinel coordinate failover?
* Why should applications use idempotency keys during retries?
* What is failback?
* Why must the complete recovery lifecycle be tested?

# 🗁 Key Takeaways

* Failover switches database responsibilities to another server after a failure.
* Replica promotion creates a new writable primary.
* Automatic and manual failover have different operational tradeoffs.
* Failure detection must distinguish real failures from temporary network problems.
* Fencing prevents an old primary from continuing conflicting writes.
* Quorum helps coordinate leadership decisions.
* Replication mode influences potential data loss.
* RPO measures acceptable data loss.
* RTO measures acceptable recovery time.
* PostgreSQL, MySQL, MongoDB, and Redis use different failover mechanisms.
* Applications need stable routing, reconnection, and safe retry behavior.
* Idempotency protects operations from duplicate execution.
* Former primaries must be reconciled before rejoining.
* Failover, failback, and backup restoration should all be tested.

# 🗁 Further Reading

* PostgreSQL Warm Standby and Failover: <https://www.postgresql.org/docs/current/warm-standby.html>
* PostgreSQL `pg_rewind`: <https://www.postgresql.org/docs/current/app-pgrewind.html>
* Patroni Documentation: <https://patroni.readthedocs.io/>
* MySQL Replication: <https://dev.mysql.com/doc/refman/8.4/en/replication.html>
* MongoDB Replica Set Elections: <https://www.mongodb.com/docs/manual/core/replica-set-elections/>
* Redis Sentinel: <https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/>
* Redis Cluster: <https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/>
