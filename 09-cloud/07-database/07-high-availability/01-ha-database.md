# High-Availability Databases

Database high availability (HA) is the ability of a database system to remain accessible and operational despite infrastructure failures, hardware problems, software errors, or planned maintenance.

A highly available database architecture minimizes downtime by using redundant database instances, automated health monitoring, failover mechanisms, replication, and resilient infrastructure.

In cloud environments, high availability is commonly implemented through managed database services, multi-zone deployments, standby replicas, and automated recovery mechanisms.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain database high availability and its business importance.
* Understand database availability metrics.
* Differentiate primary, standby, and replica databases.
* Design multi-zone and multi-region database architectures.
* Understand automatic failover and database promotion.
* Compare managed database HA capabilities across cloud providers.
* Configure and test a basic high-availability database environment.
* Identify common HA design problems and operational best practices.

# 🗁 What Is Database High Availability?

High availability ensures that database services remain accessible with minimal interruption.

A traditional single-instance database has a single point of failure. If its host, storage, or database process fails, applications may lose access to the database.

A high-availability architecture introduces redundant components so another database instance can take over when the active instance becomes unavailable.

**Single-instance architecture:**

```mermaid
flowchart TD
    A["Application"] --> B["Database Server"]
    B --> C["Database Storage"]
    D["Server Failure"] -.-> B
```

**High-availability architecture:**

```mermaid
flowchart TD
    A["Application"] --> B["Database Endpoint"]
    B --> C["Primary Database"]
    C --> D["Standby Database"]
    C --> E["Replication"]
    E --> D
    F["Health Monitoring"] --> B
    F --> C
    F --> D
    G["Primary Failure"] --> H["Failover"]
    H --> D
    D --> B
```

The standby database can take over when the primary database fails, provided the failover process completes successfully.

# 🗁 Why Database High Availability Matters

Databases frequently support critical application functions, including:

* User authentication.
* Financial transactions.
* E-commerce orders.
* Inventory management.
* Business reporting.
* Customer records.
* Payment processing.
* Enterprise applications.

Database downtime can affect entire application environments.

High availability helps organizations:

* Reduce service interruption.
* Improve application reliability.
* Protect business operations.
* Support maintenance activities.
* Reduce the impact of infrastructure failures.
* Meet service-level objectives.
* Maintain access to critical data.

# 🗁 Database Availability Metrics

Database availability is commonly expressed as a percentage of time that a service remains operational.

The availability formula is:

\[
Availability = \frac{Uptime}{Total\ Time} \times 100
\]

Another useful representation is:

\[
Availability = 1 - \frac{Downtime}{Total\ Time}
\]

For example, if a database is unavailable for 30 minutes during a 30-day month:

\[
Availability = \frac{43,170}{43,200} \times 100
\]

\[
Availability \approx 99.93\%
\]

# 🗁 Availability Targets

| Availability | Approximate downtime per 30-day month |
|---|---:|
| 99% | 7 hours 12 minutes |
| 99.9% | 43 minutes 12 seconds |
| 99.95% | 21 minutes 36 seconds |
| 99.99% | 4 minutes 19 seconds |
| 99.999% | 26 seconds |

These values are mathematical availability targets, not guarantees that a particular database architecture will achieve them.

Actual availability depends on the entire service path, including networking, application behavior, database infrastructure, maintenance, and operational response.

# 🗁 High-Availability Architecture Components

A database HA architecture typically includes several components.

**Primary database**

The primary instance handles the main read and write workload.

**Standby database**

A standby instance receives replicated changes and is prepared to take over when the primary fails.

**Replication mechanism**

Replication transfers database changes from the primary to standby or replica instances.

**Health monitoring**

Monitoring checks database availability, replication status, resource utilization, and connectivity.

**Failover mechanism**

Failover changes the active database role when the primary becomes unavailable.

**Database endpoint**

An endpoint provides a stable connection target for applications. After failover, it directs connections to the new primary.

**Backup infrastructure**

Backups provide protection against data loss, corruption, and failures that replication alone cannot address.

# 🗁 Primary and Standby Databases

A primary database is the active database instance that normally accepts writes.

A standby database maintains a synchronized or near-synchronized copy of the primary database.

```mermaid
flowchart TD
    A["Application"] --> B["Primary Database"]
    B --> C["Transaction Changes"]
    C --> D["Replication"]
    D --> E["Standby Database"]
    F["Monitoring"] --> B
    F --> E
    G["Primary Failure"] --> H["Promote Standby"]
    H --> E
    E --> I["New Primary"]
```

In a typical primary-standby architecture:

* The primary processes application writes.
* Changes are replicated to the standby.
* The standby monitors or receives replication progress.
* A failover mechanism detects primary failure.
* The standby is promoted when failover conditions are satisfied.
* Applications reconnect through a stable endpoint.

The standby may be configured for read-only access or reserved exclusively for failover, depending on the database technology and service configuration.

# 🗁 Synchronous Replication

Synchronous replication waits for a configured replica or standby acknowledgment before the primary confirms a transaction commit.

A simplified sequence:

1. The application submits a transaction.
2. The primary writes the transaction.
3. The primary sends the relevant change to a synchronous standby.
4. The standby acknowledges the required persistence or receipt condition.
5. The primary confirms the commit to the application.

```mermaid
sequenceDiagram
    participant App as Application
    participant P as Primary
    participant S as Standby

    App->>P: Commit transaction
    P->>S: Replicate transaction
    S-->>P: Acknowledge
    P-->>App: Commit successful
```

**Advantages**

* Can provide very low data loss during failover.
* Improves consistency between primary and standby.
* Suitable for workloads requiring strong durability.

**Disadvantages**

* Can increase transaction latency.
* Network delays can affect write performance.
* Standby unavailability may affect commit behavior.
* Geographic distance can make synchronous replication expensive or impractical.

Synchronous replication guarantees depend on the database's acknowledgment mode and durability configuration. An acknowledgment does not necessarily mean every replica has applied the transaction and is immediately ready for promotion.

# 🗁 Asynchronous Replication

Asynchronous replication allows the primary to commit transactions without waiting for the standby to acknowledge each change.

```mermaid
sequenceDiagram
    participant App as Application
    participant P as Primary
    participant S as Standby

    App->>P: Commit transaction
    P-->>App: Commit successful
    P->>S: Replicate transaction
    S-->>P: Replication acknowledgment
```

**Advantages**

* Lower write latency.
* Better suitability for long-distance replication.
* Reduced dependency on immediate standby acknowledgment.

**Disadvantages**

* Standby replication lag may exist.
* Recent committed transactions may be missing after failover.
* Applications may observe stale data when reading from replicas.

Asynchronous replication is frequently used for cross-region disaster recovery and read scaling.

# 🗁 Synchronous vs Asynchronous Replication

| Characteristic | Synchronous | Asynchronous |
|---|---|---|
| Commit acknowledgment | Waits for configured acknowledgment | Does not wait for replica acknowledgment |
| Write latency | Usually higher | Usually lower |
| Potential data loss | Can be minimized significantly | Recent changes may be lost |
| Network dependency | More sensitive | Less sensitive |
| Geographic replication | More challenging | More practical |
| Typical use | Strong durability requirements | Read scaling and remote recovery |

The correct choice depends on the workload, latency requirements, consistency model, and recovery objectives.

# 🗁 Multi-Zone Database Architecture

A multi-zone database architecture distributes database components across multiple availability zones within a cloud region.

Availability zones are designed to provide isolated infrastructure failure domains.

A typical architecture uses:

* A primary database in one zone.
* A standby database in another zone.
* Replication between database instances.
* Automated health monitoring.
* A stable database endpoint.

```mermaid
flowchart TB
    A["Application"] --> B["Regional Database Endpoint"]

    subgraph Region["Cloud Region"]
        subgraph ZoneA["Availability Zone A"]
            C["Primary Database"]
        end

        subgraph ZoneB["Availability Zone B"]
            D["Standby Database"]
        end

        C --> E["Replication"]
        E --> D
    end

    B --> C
    F["Failover Controller"] --> C
    F --> D
    D -. "Promotion after failure" .-> B
```

# 🗁 Benefits of Multi-Zone Deployment

* Protects against certain zone-level failures.
* Reduces dependency on one physical infrastructure location.
* Supports automated database failover.
* Improves resilience during maintenance.
* Can reduce recovery time compared with restoring from backup.

Multi-zone deployment does not protect against every regional failure. A region-wide outage may affect all zones in that region.

# 🗁 Multi-Region Database Architecture

A multi-region architecture maintains database availability across geographically separate cloud regions.

It is commonly used for disaster recovery, geographic resilience, and globally distributed applications.

```mermaid
flowchart TB
    A["Global Application Traffic"] --> B["Primary Region"]

    subgraph R1["Primary Cloud Region"]
        C["Primary Database"]
    end

    subgraph R2["Secondary Cloud Region"]
        D["Secondary Database"]
    end

    C --> E["Cross-Region Replication"]
    E --> D

    F["Regional Failure"] --> G["Disaster Recovery Process"]
    G --> D
    D --> H["Secondary Region Becomes Active"]
```

Multi-region designs can use:

* Cross-region read replicas.
* Asynchronous replication.
* Database-native distributed replication.
* Managed global database services.
* Backup restoration in a secondary region.

# 🗁 Multi-Region Design Considerations

Multi-region HA introduces additional complexity.

**Replication latency**

Geographic distance increases network latency and can create replication lag.

**Data consistency**

Applications must understand whether remote reads can return stale data.

**Failover strategy**

The organization must define when and how the secondary region becomes active.

**Data conflicts**

Multi-writer architectures require conflict detection and resolution.

**Networking**

Private connectivity, DNS, routing, firewall rules, and application connectivity must work across regions.

**Cost**

Cross-region replication, storage, compute, and data transfer increase operating costs.

**Compliance**

Data residency and regulatory requirements may restrict where database copies can be stored.

A multi-region deployment should be designed around specific business recovery objectives rather than geographic distribution alone.

# 🗁 Automatic Database Failover

Automatic failover transfers database responsibilities from a failed primary to a healthy standby without requiring a complete manual restoration process.

A typical failover workflow:

1. Monitoring detects primary database failure.
2. The system evaluates the failure condition.
3. The failover mechanism confirms that promotion is appropriate.
4. The standby is promoted.
5. The database endpoint is updated or redirected.
6. Applications reconnect.
7. Monitoring verifies service recovery.

```mermaid
flowchart TD
    A["Monitor Primary Database"] --> B{"Primary Healthy?"}
    B -->|Yes| A
    B -->|No| C["Confirm Failure"]
    C --> D{"Standby Available?"}
    D -->|No| E["Escalate or Restore From Backup"]
    D -->|Yes| F["Promote Standby"]
    F --> G["Update Database Endpoint"]
    G --> H["Applications Reconnect"]
    H --> I["Validate Database Operations"]
    I --> J["Service Restored"]
```

Automatic failover can reduce recovery time, but it does not eliminate the need for incident monitoring, application retry logic, and post-failover validation.

# 🗁 Failover and Failback

Failover moves database operations from the primary to a standby or secondary database.

Failback returns database operations to the preferred primary environment after the original failure has been resolved.

| Operation | Description |
|---|---|
| Failover | Move active database responsibilities to another instance |
| Failback | Return responsibilities to the original or preferred instance |
| Switchover | Planned transfer of database roles |
| Promotion | Change a standby or replica into a writable primary |
| Demotion | Change a primary into a standby or replica, where supported |

Failback requires careful synchronization.

The old primary may contain changes that were not present in the promoted standby. It must be reconciled, rebuilt, or reconfigured before it can safely rejoin the topology.

# 🗁 Split-Brain Problem

Split-brain occurs when two database instances independently operate as writable primaries when the architecture expects only one.

This can result in conflicting transactions and inconsistent data.

Common causes include:

* Network partitions.
* Incorrect failover automation.
* Missing quorum mechanisms.
* Independent promotion of multiple replicas.
* Inadequate fencing procedures.

```mermaid
flowchart TD
    A["Original Primary"] --> B["Network Partition"]
    B --> C["Node A Promoted"]
    B --> D["Node B Promoted"]
    C --> E["Writable Primary A"]
    D --> F["Writable Primary B"]
    E --> G["Conflicting Writes"]
    F --> G
```

**Split-brain prevention techniques**

* Use quorum-based coordination where appropriate.
* Implement fencing to prevent the old primary from accepting writes.
* Maintain a clear failover authority.
* Use reliable leader-election mechanisms.
* Validate database role transitions.
* Prevent independent promotion of multiple nodes.
* Design network partition handling explicitly.

Fencing is especially important because a primary that appears unreachable may still be running and accepting writes.

# 🗁 Database Quorum

Quorum is a decision mechanism that requires sufficient participating members or votes before a cluster can make certain state changes.

It helps prevent conflicting leadership decisions during network failures.

A simplified example uses three voting members:

| Available votes | Majority reached? |
|---:|---|
| 3 | Yes |
| 2 | Yes |
| 1 | No |

A majority quorum for three voting members requires two votes.

The exact quorum design depends on the database clustering technology. Some managed database services use internal coordination mechanisms that are not directly configurable by customers.

# 🗁 Database Health Monitoring

Monitoring is essential for detecting failures and identifying conditions that could cause failover.

Important database HA metrics include:

| Metric | Purpose |
|---|---|
| Database availability | Measures service reachability |
| Replication lag | Measures delay between primary and replica |
| Connection count | Detects connection exhaustion |
| CPU utilization | Identifies compute pressure |
| Memory utilization | Detects memory constraints |
| Storage capacity | Identifies disk exhaustion risk |
| Transaction latency | Measures database response time |
| Deadlocks | Identifies transaction contention |
| Failover events | Tracks role changes |
| Backup status | Confirms recoverability |

Monitoring should cover both the active database and standby infrastructure.

# 🗁 Database Connection Management

Applications must be able to reconnect when a database failover occurs.

A stable endpoint, such as a managed database DNS endpoint or proxy, prevents applications from depending directly on an individual database host.

Applications should also implement:

* Connection retry with bounded exponential backoff.
* Connection pool health checks.
* Timeout handling.
* Transaction retry where safe.
* DNS refresh behavior where applicable.
* Idempotent operations for retryable requests.
* Graceful handling of interrupted transactions.

A database failover can terminate existing connections. Applications should expect connection resets and establish new connections to the active primary.

# 🗁 Cloud Database High Availability Services

Major cloud providers offer managed database HA capabilities.

**Amazon Web Services**

Amazon RDS provides Multi-AZ deployments for supported database engines and configurations.

Typical capabilities include:

* Standby infrastructure in another Availability Zone.
* Automated failover for supported configurations.
* Managed backup integration.
* Database monitoring.
* Stable database endpoints.

Amazon Aurora provides a distributed storage architecture and supports multiple database instances across Availability Zones.

Aurora readers can serve read traffic and may be promoted during failover.

**Google Cloud**

Cloud SQL provides high-availability configurations for supported database engines.

Typical capabilities include:

* Primary and standby instances.
* Regional availability configurations.
* Managed failover.
* Automated backups.
* Point-in-time recovery.
* Monitoring and operational integration.

Cloud Spanner provides a distributed relational database architecture with replication and high availability managed by the service.

Its availability and consistency model differs from a traditional single-primary database deployment.

**Microsoft Azure**

Azure SQL Database provides built-in high-availability capabilities through its service architecture.

Azure SQL Managed Instance and Azure SQL Database support different deployment and availability options.

Azure Database for PostgreSQL Flexible Server offers configurable high-availability deployment options for supported regions and configurations.

# 🗁 Managed HA Service Comparison

| Cloud service | HA approach |
|---|---|
| Amazon RDS Multi-AZ | Managed standby and failover |
| Amazon Aurora | Distributed storage and database instance failover |
| Google Cloud SQL HA | Regional primary and standby configuration |
| Google Cloud Spanner | Distributed database replication |
| Azure SQL Database | Built-in platform-managed availability |
| Azure Database for PostgreSQL Flexible Server | Configurable managed HA |

Specific capabilities, supported regions, failover behavior, and pricing vary by service, engine, and deployment configuration.

# 🗁 High Availability vs Disaster Recovery

High availability and disaster recovery solve related but different problems.

| Characteristic | High Availability | Disaster Recovery |
|---|---|---|
| Primary objective | Minimize service interruption | Recover from major disruption |
| Typical scope | Instance or zone failure | Regional or broader failure |
| Recovery mechanism | Failover | Failover or restoration |
| Recovery time | Usually shorter | May be longer |
| Infrastructure | Often same region | Often separate region |
| Data protection | Replication and backups | Backups and cross-region replication |

An organization may use multi-zone HA for normal infrastructure failures and a separate multi-region disaster recovery strategy for regional outages.

# 🗁 Database HA Design Patterns

**Primary-Standby**

One primary accepts writes while a standby receives replicated changes.

**Primary-Read Replicas**

A primary handles writes while replicas serve read workloads and may provide additional recovery options.

**Multi-Primary**

Multiple database nodes can accept writes. This requires conflict handling and a suitable consistency model.

**Distributed Database**

Data and processing are distributed across multiple nodes, with replication and coordination handled by the database system.

**Managed Database HA**

The cloud provider manages much of the replication, monitoring, failover, and infrastructure lifecycle.

# 🗁 High Availability and Database Performance

HA mechanisms can influence database performance.

Important considerations include:

* Replication overhead.
* Network latency.
* Synchronous commit latency.
* Standby resource consumption.
* Connection pool behavior.
* Failover duration.
* Query workload distribution.
* Storage performance.
* Cross-zone and cross-region data transfer.

A standby should have sufficient capacity to handle the expected production workload after promotion.

If the standby is significantly smaller than the primary, failover may restore connectivity but leave the application with inadequate performance.

# 🗁 Common High-Availability Problems

| Problem | Impact | Mitigation |
|---|---|---|
| Replication lag | Recent data may be unavailable on standby | Monitor lag and select appropriate replication |
| Split-brain | Conflicting writes | Quorum and fencing |
| Failed health checks | Incorrect failover decisions | Tune health checks and thresholds |
| Connection exhaustion | Applications cannot reconnect | Configure connection pools and limits |
| Insufficient standby capacity | Performance degradation after failover | Match standby capacity to workload |
| DNS caching | Clients continue using old endpoints | Use supported endpoints and reconnect logic |
| Cross-region latency | Slow replication and writes | Choose suitable replication mode |
| Unavailable standby | Failover cannot complete | Monitor standby health |
| Unplanned failback | Data inconsistency | Use a controlled rejoin procedure |

# 🗁 Practical Lab: PostgreSQL Primary and Standby

This lab introduces PostgreSQL streaming replication using two database instances.

The goal is to understand primary and standby roles, replication, and controlled promotion.

**Lab architecture**

```mermaid
flowchart TD
    A["Application or psql Client"] --> B["Primary PostgreSQL"]
    B --> C["Streaming Replication"]
    C --> D["Standby PostgreSQL"]
    E["Monitoring"] --> B
    E --> D
```

**Prerequisites**

* Two Linux virtual machines or isolated PostgreSQL environments.
* Compatible PostgreSQL major versions.
* Network connectivity between the machines.
* PostgreSQL installed on both machines.
* A dedicated replication account.
* Firewall rules permitting the required database traffic.

Example addresses:

| Server | Address | Role |
|---|---|---|
| Primary | 10.0.1.10 | Writable database |
| Standby | 10.0.1.11 | Replication standby |

Replace these example addresses with your lab addresses.

**Step 1: Configure the primary**

Edit the primary server's `postgresql.conf`.

```ini
listen_addresses = '*'

wal_level = replica

max_wal_senders = 10

max_replication_slots = 10

hot_standby = on
```

The settings and restart requirements depend on the PostgreSQL version.

**Step 2: Create a replication account**

Connect to the primary:

```bash
sudo -u postgres psql
```

Create the replication user:

```sql
CREATE ROLE replicator
WITH REPLICATION LOGIN
PASSWORD 'ChangeThisPassword';
```

Use a secret manager or another secure credential mechanism in real deployments rather than storing plaintext credentials in scripts.

**Step 3: Configure client authentication**

Edit `pg_hba.conf` on the primary:

```ini
host replication replicator 10.0.1.11/32 scram-sha-256
```

Reload PostgreSQL configuration:

```sql
SELECT pg_reload_conf();
```

**Step 4: Prepare the standby**

Stop PostgreSQL on the standby server.

```bash
sudo systemctl stop postgresql
```

Prepare an appropriate empty data directory according to the installed PostgreSQL package and service configuration.

**Step 5: Create a physical base backup**

On the standby server, run:

```bash
sudo -u postgres pg_basebackup \
  -h 10.0.1.10 \
  -D /var/lib/postgresql/data \
  -U replicator \
  -Fp \
  -Xs \
  -P \
  -R
```

The `-R` option creates standby configuration, including a `standby.signal` file and connection information for supported PostgreSQL versions.

**Step 6: Start the standby**

```bash
sudo systemctl start postgresql
```

Check that the server is accepting connections:

```bash
pg_isready
```

**Step 7: Verify replication on the primary**

Connect to the primary:

```bash
sudo -u postgres psql
```

Inspect replication status:

```sql
SELECT
    application_name,
    client_addr,
    state,
    sync_state,
    sent_lsn,
    write_lsn,
    flush_lsn,
    replay_lsn
FROM pg_stat_replication;
```

A connected standby should appear in the replication statistics.

**Step 8: Create sample data**

On the primary:

```sql
CREATE DATABASE ha_lab;
```

Connect to the database:

```bash
psql -U postgres -d ha_lab
```

Create a table:

```sql
CREATE TABLE service_status (
    id SERIAL PRIMARY KEY,
    status VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Insert a record:

```sql
INSERT INTO service_status (status)
VALUES ('primary-operational');
```

**Step 9: Verify the standby**

Connect to the standby:

```bash
psql -h 10.0.1.11 -U postgres -d ha_lab
```

Run:

```sql
SELECT *
FROM service_status;
```

The replicated record should be visible.

The standby is read-only during normal streaming replication.

**Step 10: Simulate a controlled promotion**

For a lab-only planned role transition, stop the primary and promote the standby.

On the primary:

```bash
sudo systemctl stop postgresql
```

On the standby:

```bash
sudo -u postgres pg_ctl \
  -D /var/lib/postgresql/data \
  promote
```

Alternatively, use the supported promotion mechanism for the installed PostgreSQL service.

Verify the new primary:

```sql
SELECT pg_is_in_recovery();
```

Expected result:

```text
f
```

A result of `false` indicates that the server is no longer operating in recovery mode.

**Step 11: Test writes on the promoted server**

```sql
INSERT INTO service_status (status)
VALUES ('standby-promoted');
```

Verify:

```sql
SELECT *
FROM service_status
ORDER BY id;
```

**Lab completion criteria**

* Primary and standby servers are configured.
* Streaming replication is operational.
* Data written to the primary appears on the standby.
* The standby is promoted successfully.
* The promoted server accepts writes.

This lab demonstrates manual promotion, not a production-grade automatic HA system. It does not include quorum, fencing, automated leader election, client endpoint management, or safe rejoining of the former primary. Those capabilities require additional architecture and operational controls.

# 🗁 High-Availability Best Practices

* Deploy critical databases across separate failure domains.
* Use managed HA capabilities where they meet operational requirements.
* Choose synchronous or asynchronous replication according to workload needs.
* Monitor replication lag and standby health.
* Maintain sufficient standby compute and storage capacity.
* Use stable connection endpoints.
* Implement application connection retries and transaction handling.
* Prevent split-brain through reliable coordination and fencing.
* Maintain independent backups and test recovery procedures.
* Document failover, switchover, and failback procedures.
* Test zone and regional failure scenarios.
* Measure actual availability and recovery performance.
* Review service limits, maintenance behavior, and regional support.
* Include security and compliance requirements in the HA design.

# 🗁 Knowledge Check

**Conceptual Questions**

1. What is database high availability?
2. How does a primary-standby architecture work?
3. What is the difference between synchronous and asynchronous replication?
4. Why is multi-zone deployment useful?
5. What is the purpose of automatic failover?
6. What is split-brain?
7. How does quorum help prevent conflicting leadership decisions?
8. What is the difference between failover and failback?
9. How does database HA differ from disaster recovery?
10. Why should a standby have sufficient resources to handle production workloads?

**Practical Exercises**

1. Configure a PostgreSQL primary database.
2. Create a replication account.
3. Configure a PostgreSQL standby.
4. Verify streaming replication.
5. Insert sample records on the primary.
6. Confirm that the standby receives the records.
7. Perform a controlled standby promotion.
8. Verify that the promoted database accepts writes.
9. Document the failover steps and limitations.
10. Propose a multi-region recovery architecture for the same database.

# 🗁 Summary

Database high availability minimizes downtime through redundant database instances, replication, monitoring, and failover mechanisms.

A primary-standby architecture is a common HA pattern. Synchronous replication can reduce potential data loss, while asynchronous replication offers lower write latency and greater flexibility over long distances.

Multi-zone deployments protect against certain zone-level failures, while multi-region architectures provide broader geographic resilience.

A complete HA strategy also requires connection management, split-brain prevention, independent backups, tested failover procedures, and continuous monitoring.

High availability is not simply having another database instance. It is a coordinated architecture that keeps database services reliable when individual components fail.
