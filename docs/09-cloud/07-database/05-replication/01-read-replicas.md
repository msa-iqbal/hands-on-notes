# Database Read Replicas

A read replica is a copy of a primary database that receives replicated data and can serve read queries independently.

Read replicas are commonly used in cloud database architectures to improve read scalability, distribute database workloads, and reduce pressure on the primary database.

In a typical architecture, the primary database handles write operations while one or more read replicas handle read operations.

This approach is particularly useful for applications with significantly more reads than writes, such as e-commerce platforms, reporting systems, content platforms, and SaaS applications.

# 🗁 What Is a Read Replica?

A read replica is a database instance that receives changes from a primary database through a replication mechanism.

The primary database is generally responsible for accepting write operations.

Read replicas receive replicated changes and make the data available for read queries.

```mermaid
flowchart TB
    A[Application] --> B{Database Operation}sss
    B -->|Write| C[Primary Database]
    B -->|Read| D[Read Replica]
    C --> E[Replication]
    E --> D
```

For example, an e-commerce application may receive thousands of product browsing requests but only a smaller number of product updates.

Instead of sending every read request to the primary database, the application can distribute eligible read queries across read replicas.

# 🗁 Primary Database and Read Replica

| Feature | Primary database | Read replica |
|---|---|---|
| Main responsibility | Read and write operations | Read operations |
| Write handling | Accepts writes | Usually read-only |
| Data source | Authoritative database state | Replicated copy |
| Replication role | Source of changes | Receives changes |
| Scaling purpose | Write capacity and authoritative transactions | Read capacity |
| Failure handling | May require promotion or recovery | May be promoted in supported configurations |

The exact write restrictions and promotion capabilities depend on the database engine and managed service.

# 🗁 Why Use Read Replicas?

**Read scalability**

Read replicas distribute query workloads across multiple database instances.

**Reduced primary database load**

The primary database can focus on writes and transactions rather than serving every read request.

**Improved application throughput**

Multiple database instances can process independent read workloads concurrently.

**Geographical distribution**

Replicas in different regions can serve users closer to their locations when supported by the database service.

**Reporting workload isolation**

Analytics and reporting queries can run on replicas instead of competing directly with transactional workloads.

**Operational flexibility**

Read replicas can support migration, testing, reporting, and certain recovery workflows.

# 🗁 Read Replica Architecture

A basic architecture uses one primary database and multiple read replicas.

```mermaid
flowchart TB
    A[Application] --> B[Read Write Router]

    B -->|Writes| C[Primary Database]
    B -->|Reads| D[Read Replica 1]
    B -->|Reads| E[Read Replica 2]
    B -->|Reads| F[Read Replica 3]

    C --> G[Replication Stream]
    G --> D
    G --> E
    G --> F
```

The application or a database proxy determines where each query should be executed.

The primary database remains responsible for authoritative writes.

Read replicas serve queries that can tolerate the consistency characteristics of replicated data.

# 🗁 Synchronous and Asynchronous Replication

Read replicas may receive changes using synchronous or asynchronous replication, depending on the database engine and configuration.

**Synchronous replication**

The primary waits for acknowledgment from one or more replicas or standby systems before considering a transaction committed, according to the configured synchronization mode.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant R as Replica

    A->>P: Write Transaction
    P->>R: Replicate Changes
    R-->>P: Acknowledge
    P-->>A: Commit Response
```

Advantages:

* Can provide stronger durability or consistency guarantees.
* Reduces the risk of losing acknowledged changes under supported failure assumptions.

Disadvantages:

* Increases write latency.
* Replication delays can affect transaction completion.
* Availability may be reduced if required replicas become unavailable.

**Asynchronous replication**

The primary commits transactions without waiting for replicas to confirm that every change has been received.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant R as Replica

    A->>P: Write Transaction
    P-->>A: Commit Response
    P->>R: Replicate Changes
    R-->>P: Apply Changes
```

Advantages:

* Lower write latency.
* Primary writes can continue without waiting for replica acknowledgment.
* Suitable for many read-scaling architectures.

Disadvantages:

* Replicas may temporarily contain stale data.
* Replication lag can affect read correctness.
* Recent acknowledged writes may be lost if the primary fails before changes are durably replicated, depending on the recovery configuration.

# 🗁 Replication Lag

Replication lag is the delay between a change being committed on the primary database and becoming visible on a replica.

Example:

```text
Primary database:
  account.balance = 500

Read replica:
  account.balance = 450
```

If the replica has not yet applied the latest transaction, a read query may return the older balance.

Replication lag can be caused by:

* High write throughput.
* Network latency.
* Slow replica storage.
* Insufficient replica resources.
* Long-running transactions.
* Large replication backlogs.
* Database maintenance operations.
* Replication interruptions.

Monitor replication lag to understand whether replicas are suitable for particular application queries.

# 🗁 Read-After-Write Consistency

Read-after-write consistency means a client can observe its own successful write when it performs a subsequent read.

Consider this sequence:

1. A user updates their profile.
2. The primary database confirms the transaction.
3. The application immediately queries a read replica.
4. The replica has not yet received the update.
5. The application returns outdated information.

This behavior is possible with asynchronous replication.

A common solution is to send the immediate follow-up read to the primary database.

```mermaid
flowchart TD
    A[User Updates Profile] --> B[Write to Primary]
    B --> C[Write Confirmed]
    C --> D{Immediate Read?}
    D -->|Yes| E[Read from Primary]
    D -->|No| F[Read from Replica]
```

Other approaches include:

* Session-based primary routing.
* Waiting for a replication position to be applied.
* Using database consistency tokens where supported.
* Temporarily pinning a session to the primary.
* Using synchronous replication where its guarantees and performance characteristics are appropriate.

# 🗁 Read and Write Splitting

Read/write splitting routes database operations to different database instances.

A common policy is:

* `INSERT` operations go to the primary.
* `UPDATE` operations go to the primary.
* `DELETE` operations go to the primary.
* Eligible `SELECT` operations go to read replicas.
* Transactions requiring read-your-writes behavior use the primary.

```mermaid
flowchart TD
    A[Application Query] --> B[Query Router]
    B --> C{Query Type}
    C -->|INSERT| D[Primary]
    C -->|UPDATE| D
    C -->|DELETE| D
    C -->|Eligible SELECT| E[Read Replica Pool]
    C -->|Strong Consistency Required| D
```

SQL statement type alone is not always sufficient to determine routing.

For example, a `SELECT` statement inside a transaction that follows a write may require the primary database.

Stored procedures, locking reads, temporary tables, and session-specific database state also require careful routing.

# 🗁 Load Balancing Across Read Replicas

When several read replicas are available, read requests can be distributed among them.

Common strategies include:

**Round robin**

Distributes requests sequentially across available replicas.

**Least connections**

Selects a replica with fewer active connections.

**Weighted routing**

Assigns more requests to replicas with greater capacity.

**Latency-based routing**

Prefers replicas with lower observed response latency.

**Health-based routing**

Excludes unhealthy replicas from request distribution.

```mermaid
flowchart TB
    A[Application] --> B[Read Load Balancer]
    B --> C[Replica 1]
    B --> D[Replica 2]
    B --> E[Replica 3]

    C --> F[Health Monitoring]
    D --> F
    E --> F
```

Routing decisions should also consider replication lag and consistency requirements, not just connection count or response time.

# 🗁 Read Replica Connection Management

Applications should use separate database connection configurations for primary and replica endpoints when the database architecture requires it.

Example environment configuration:

```env
DATABASE_PRIMARY_URL=postgresql://app:secret@primary.internal:5432/appdb
DATABASE_REPLICA_URL=postgresql://app:secret@replica.internal:5432/appdb
```

Example using Node.js and PostgreSQL:

```javascript
const { Pool } = require("pg");

const primaryPool = new Pool({
  connectionString: process.env.DATABASE_PRIMARY_URL,
  max: 20
});

const replicaPool = new Pool({
  connectionString: process.env.DATABASE_REPLICA_URL,
  max: 40
});

async function createUser(name, email) {
  return primaryPool.query(
    `INSERT INTO users (name, email)
     VALUES ($1, $2)
     RETURNING *`,
    [name, email]
  );
}

async function getUsers() {
  return replicaPool.query(
    "SELECT id, name, email FROM users"
  );
}

module.exports = {
  createUser,
  getUsers
};
```

The example demonstrates separate connection pools.

Production applications should also implement:

* Secure secret management.
* Connection and query timeouts.
* Pool lifecycle management.
* Error handling.
* Retry policies.
* Health checks.
* Safe routing during failover.
* Consistency-aware query selection.

# 🗁 Read Replicas in PostgreSQL

PostgreSQL supports physical streaming replication and logical replication.

Physical streaming replication transfers database changes at the storage and WAL level.

A standby server can continuously receive and replay WAL records from a primary server.

Typical architecture:

```mermaid
flowchart TB
    A[PostgreSQL Primary] --> B[Write Ahead Log]
    B --> C[Streaming Replication]
    C --> D[Standby 1]
    C --> E[Standby 2]
    D --> F[Read Queries]
    E --> G[Read Queries]
```

A physical standby configured for hot standby can accept read-only queries while replaying WAL records.

Common PostgreSQL replication concepts include:

* Write-Ahead Logging (WAL).
* WAL sender processes.
* WAL receiver processes.
* Replication slots.
* Streaming replication.
* Hot standby.
* Recovery configuration.
* Replication lag.

Useful SQL commands:

Check whether the server is in recovery:

```sql
SELECT pg_is_in_recovery();
```

On a primary, inspect replication connections:

```sql
SELECT
    application_name,
    client_addr,
    state,
    sync_state,
    write_lag,
    flush_lag,
    replay_lag
FROM pg_stat_replication;
```

On a standby, inspect received and replayed WAL positions:

```sql
SELECT
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn(),
    pg_last_xact_replay_timestamp();
```

The exact monitoring interpretation depends on replication activity and server version. A timestamp-based lag calculation can be misleading when the primary is idle.

# 🗁 Read Replicas in MySQL

MySQL supports source-replica replication, commonly implemented using binary logs.

The source records database changes in its binary log.

The replica retrieves and applies those changes.

```mermaid
flowchart TB
    A[MySQL Source] --> B[Binary Log]
    B --> C[Replication Receiver]
    C --> D[Relay Log]
    D --> E[Replication Applier]
    E --> F[MySQL Replica]
```

Important concepts include:

* Binary logging.
* Replication source and replica.
* GTIDs.
* Relay logs.
* Replication channels.
* Parallel replication.
* Replication filters.
* Replica lag.

Example command to inspect replica status in supported MySQL versions:

```sql
SHOW REPLICA STATUS;
```

Older MySQL versions used:

```sql
SHOW SLAVE STATUS;
```

Check the server version and documentation before using version-specific commands.

# 🗁 Read Replicas in Cloud Databases

Managed database services often provide read replica capabilities.

| Cloud provider | Database service | Read scaling capability |
|---|---|---|
| AWS | Amazon RDS | Read replicas for supported engines and configurations |
| AWS | Amazon Aurora | Aurora Replicas and reader endpoints |
| Google Cloud | Cloud SQL | Read replicas for supported engines |
| Google Cloud | AlloyDB | Read pool instances |
| Microsoft Azure | Azure Database for PostgreSQL | Read replicas for supported configurations |
| Microsoft Azure | Azure SQL Database | Read scale-out capabilities in supported tiers |

The implementation differs between services.

Some platforms use asynchronous replication, while others offer additional consistency or availability options.

Always verify supported engines, regions, replica limits, endpoint behavior, and failover capabilities before deployment.

# 🗁 Amazon RDS Read Replicas

Amazon RDS supports read replicas for several database engines.

A read replica receives changes from its source database and can serve read traffic.

Common characteristics include:

* Separate database instance capacity.
* Replication monitoring.
* Independent read connections.
* Cross-Availability Zone or cross-Region configurations where supported.
* Promotion capabilities for supported engines and configurations.

Example architecture:

```mermaid
flowchart TB
    A[Application] --> B[Primary RDS Instance]
    A --> C[Read Replica Endpoint]

    B --> D[Read Replica 1]
    B --> E[Read Replica 2]

    C --> D
    C --> E
```

AWS CLI example for creating a read replica:

```bash
aws rds create-db-instance-read-replica \
  --db-instance-identifier app-read-replica \
  --source-db-instance-identifier app-primary
```

This command is illustrative. The source and target must satisfy the engine, Region, permissions, identifier, and configuration requirements of the selected deployment.

# 🗁 Amazon Aurora Read Replicas

Amazon Aurora provides a distributed storage architecture shared by the primary DB instance and Aurora Replicas in a DB cluster.

Aurora Replicas can serve read traffic and provide failover targets.

A cluster reader endpoint distributes connections across available reader instances.

```mermaid
flowchart TB
    A[Application Writes] --> B[Cluster Writer Endpoint]
    C[Application Reads] --> D[Cluster Reader Endpoint]

    B --> E[Writer Instance]
    D --> F[Reader Instance 1]
    D --> G[Reader Instance 2]

    E --> H[Shared Aurora Cluster Storage]
    F --> H
    G --> H
```

Aurora Replicas are not equivalent to independently managed traditional RDS read replicas.

Their storage architecture and replication behavior are specific to Aurora.

# 🗁 Google Cloud SQL Read Replicas

Cloud SQL supports read replicas for supported database engines and configurations.

Read replicas can help distribute read workloads away from the primary instance.

Common capabilities include:

* Read-only database access.
* Separate replica instance resources.
* Replication monitoring.
* Cross-region replication where supported.
* Promotion workflows for supported configurations.

A typical architecture:

```mermaid
flowchart TB
    A[Application] --> B[Cloud SQL Primary]
    A --> C[Read Replica 1]
    A --> D[Read Replica 2]

    B --> E[Replication]
    E --> C
    E --> D
```

When deploying Cloud SQL read replicas, evaluate:

* Supported database engine.
* Region and zone configuration.
* Replication lag.
* Instance sizing.
* Network access.
* Connection limits.
* Failover and promotion requirements.

# 🗁 Azure Database Read Replicas

Azure database services provide different read scaling capabilities depending on the database product.

For example, Azure Database for PostgreSQL supports read replicas in supported configurations.

A read replica can serve read-only traffic while receiving changes from its primary server.

Example architecture:

```mermaid
flowchart TB
    A[Application] --> B[Primary PostgreSQL Server]
    A --> C[Read Replica 1]
    A --> D[Read Replica 2]

    B --> E[Replication]
    E --> C
    E --> D
```

Azure SQL Database also provides read scale-out capabilities in supported service tiers and configurations. This is not identical to creating independent PostgreSQL-style read replica servers.

# 🗁 Read Replica Promotion

Promotion converts a read replica into an independent writable database or a new primary, when supported by the database platform.

Promotion may be required when:

* The primary database fails.
* A replica is selected for disaster recovery.
* A regional migration is performed.
* A planned database topology change occurs.

```mermaid
flowchart TD
    A[Primary Database Failure] --> B[Select Healthy Replica]
    B --> C[Verify Replication State]
    C --> D[Promote Replica]
    D --> E[Configure Application Connections]
    E --> F[New Primary Database]
```

Before promotion, evaluate:

* Replication lag.
* Last successfully replicated transaction.
* Potential data loss.
* Database engine recovery state.
* Application connection configuration.
* Network and DNS changes.
* Remaining replicas and replication topology.

Promotion does not guarantee zero data loss, especially when replication is asynchronous.

# 🗁 Read Replica vs High Availability Standby

A read replica and a high availability standby may use similar replication mechanisms, but their intended roles can differ.

| Characteristic | Read replica | HA standby |
|---|---|---|
| Primary purpose | Read scalability | Availability and failover |
| Read traffic | Commonly supported | Depends on service and configuration |
| Promotion | May be supported | Usually designed for failover |
| Workload | Read queries | Primarily redundancy |
| Architecture | One or more replicas | Primary and standby arrangement |

Some managed database products allow replicas to serve both read scaling and failover roles.

Do not assume that every standby can serve application reads.

# 🗁 Read Replica Limitations

Read replicas introduce additional architectural considerations.

**Replication lag**

A replica may return outdated data.

**Additional infrastructure cost**

Each replica consumes compute, storage, and network resources.

**Read routing complexity**

Applications must distinguish between queries that can safely use replicas and queries requiring the primary.

**Replica overload**

A heavily loaded replica may become slower than the primary.

**Failover complexity**

Promotion and application reconnection require carefully designed procedures.

**Replication constraints**

Some database engines restrict operations or configurations when replication is enabled.

**Long-running queries**

Reporting workloads can consume resources and interfere with replication replay or query performance, depending on the engine.

# 🗁 Practical Lab: PostgreSQL Primary and Read Replica

Build a local PostgreSQL streaming replication environment using Docker.

**Requirements**

* Docker.
* Docker Compose.
* PostgreSQL.
* Basic SQL knowledge.

Create a project directory:

```bash
mkdir postgres-replication-lab
cd postgres-replication-lab
```

Create `docker-compose.yml`:

```yaml
services:
  primary:
    image: postgres:17
    container_name: pg-primary
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: change-this-password
      POSTGRES_DB: appdb
    command:
      - postgres
      - -c
      - wal_level=replica
      - -c
      - max_wal_senders=10
      - -c
      - max_replication_slots=10
    ports:
      - "5432:5432"
    volumes:
      - primary_data:/var/lib/postgresql/data

  replica:
    image: postgres:17
    container_name: pg-replica
    depends_on:
      - primary
    environment:
      PGPASSWORD: change-this-password
    entrypoint:
      - /bin/bash
      - -c
      - |
        until pg_isready -h primary -U admin; do
          sleep 2
        done

        if [ ! -s /var/lib/postgresql/data/PG_VERSION ]; then
          rm -rf /var/lib/postgresql/data/*

          pg_basebackup \
            -h primary \
            -D /var/lib/postgresql/data \
            -U replicator \
            -Fp \
            -Xs \
            -P \
            -R
        fi

        exec postgres
    ports:
      - "5433:5432"
    volumes:
      - replica_data:/var/lib/postgresql/data

volumes:
  primary_data:
  replica_data:
```

The replica service requires a replication user to be created on the primary before the initial base backup succeeds. The following setup sequence creates that user.

Start only the primary:

```bash
docker compose up -d primary
```

Create a replication user:

```bash
docker exec -it pg-primary \
  psql -U admin -d appdb
```

Run:

```sql
CREATE ROLE replicator
WITH REPLICATION LOGIN
PASSWORD 'change-this-password';
```

For this local lab, configure the primary's `pg_hba.conf` to permit replication connections from the Docker network.

A simple local lab rule can be added with:

```bash
docker exec pg-primary bash -c \
  "echo 'host replication replicator all scram-sha-256' >> /var/lib/postgresql/data/pg_hba.conf"
```

Reload the configuration:

```bash
docker exec pg-primary \
  psql -U admin -d appdb \
  -c "SELECT pg_reload_conf();"
```

Start the replica:

```bash
docker compose up -d replica
```

Verify replica status on the primary:

```bash
docker exec pg-primary \
  psql -U admin -d appdb \
  -c "SELECT application_name, state, sync_state FROM pg_stat_replication;"
```

Create a table on the primary:

```bash
docker exec -it pg-primary \
  psql -U admin -d appdb
```

```sql
CREATE TABLE products (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    price NUMERIC(10, 2)
);

INSERT INTO products (name, price)
VALUES
    ('Laptop', 1200.00),
    ('Keyboard', 75.00);
```

Read the data from the replica:

```bash
docker exec pg-replica \
  psql -U admin -d appdb \
  -c "SELECT * FROM products;"
```

Check that the replica is read-only:

```bash
docker exec pg-replica \
  psql -U admin -d appdb \
  -c "CREATE TABLE replica_test (id INT);"
```

The write should fail because the standby is in recovery mode.

Verify:

```sql
SELECT pg_is_in_recovery();
```

The result should be `true` on the standby.

**Lab tasks**

1. Insert additional rows on the primary and verify replication.
2. Monitor replication state on the primary.
3. Inspect WAL receive and replay positions on the replica.
4. Compare query response times between primary and replica.
5. Simulate replica interruption and observe recovery behavior.
6. Investigate how a replication slot affects WAL retention.
7. Explore replica promotion in a separate disposable environment.

**Expected outcome**

A working PostgreSQL primary and streaming standby environment that demonstrates replicated data and read-only replica behavior.

# 🗁 Best Practices

* Use read replicas for read-heavy workloads.
* Keep writes and consistency-sensitive operations on the primary.
* Monitor replication lag continuously.
* Use connection pools for primary and replica connections.
* Route reporting queries to appropriately sized replicas.
* Avoid assuming that every `SELECT` statement is safe to send to a replica.
* Evaluate synchronous and asynchronous replication according to workload requirements.
* Test replica promotion and failover procedures.
* Consider regional latency when deploying geographically distributed replicas.
* Monitor replica resource utilization and query performance.
* Protect database connections using private networking and encryption.
* Document the application's read/write routing rules.

# 🗁 Knowledge Check

1. What is a database read replica?
2. How does a read replica reduce primary database workload?
3. What is the difference between synchronous and asynchronous replication?
4. What is replication lag?
5. Why can a read replica return stale data?
6. What is read-after-write consistency?
7. How does read/write splitting work?
8. Why is SQL statement type alone insufficient for query routing?
9. What is the purpose of a database reader endpoint?
10. How does PostgreSQL streaming replication work?
11. What is the role of WAL in PostgreSQL replication?
12. How does MySQL binary log replication work?
13. What is replica promotion?
14. How does a read replica differ from an HA standby?
15. Which metrics should be monitored in a read replica architecture?

# 🗁 Key Takeaways

* Read replicas are copies of primary databases used to serve read workloads.
* They improve read scalability and reduce pressure on primary database instances.
* Replication can be synchronous or asynchronous.
* Asynchronous replication introduces the possibility of replication lag and stale reads.
* Read/write splitting directs queries to appropriate database endpoints.
* PostgreSQL and MySQL support different replication mechanisms.
* Cloud database platforms provide managed read replica capabilities.
* Replica promotion can support recovery and topology changes.
* Monitoring, consistency-aware routing, and failover testing are essential.

# 🗁 Further Reading

* [Amazon RDS Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
* [Amazon Aurora Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Replication.html)
* [Google Cloud SQL Read Replicas](https://cloud.google.com/sql/docs)
* [Azure Database for PostgreSQL Documentation](https://learn.microsoft.com/azure/postgresql/)
* [PostgreSQL Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html)
* [MySQL Replication Documentation](https://dev.mysql.com/doc/refman/8.4/en/replication.html)
