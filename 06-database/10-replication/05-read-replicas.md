# Read Replicas

Read replicas are database instances that receive replicated data from a primary database and serve read-only workloads.

They allow applications to distribute read traffic across multiple database servers instead of sending every query to the primary.

Read replicas are commonly used to improve read throughput, isolate reporting workloads, distribute geographic traffic, and reduce pressure on the primary database.

Most read-replica architectures use asynchronous replication, although some database systems support synchronous replication configurations.

# 🗁 What Is a Read Replica?

A read replica is a database server that maintains a copy of data from another database and is primarily used to execute read operations.

In a typical primary-replica architecture:

* The primary handles write operations.
* The primary sends changes to replicas.
* Replicas apply those changes.
* Applications route suitable read queries to replicas.

A simplified architecture:

```text
                Application
                     |
               Database Router
                     |
             +-------+-------+
             |               |
             v               v
          Writes           Reads
             |               |
             v               v
          Primary       Read Replicas
                             |
                   +---------+---------+
                   |         |         |
                   v         v         v
                Replica A Replica B Replica C
```

The primary remains the authoritative write node in this architecture.

# 🗁 Why Read Replicas Are Needed

Many applications execute significantly more reads than writes.

For example, an e-commerce application may perform:

* Product browsing.
* Product searches.
* Category listings.
* Customer profile reads.
* Order history queries.
* Inventory checks.
* Administrative reports.
* Analytics queries.

If all these requests are sent to the primary, the primary may become overloaded.

Read replicas distribute suitable queries across multiple database servers.

# 🗁 Primary vs Read Replica

| Feature | Primary | Read Replica |
| --- | --- | --- |
| Write operations | Normally supported | Usually read-only |
| Read operations | Supported | Supported |
| Data source | Authoritative write database | Replicated copy |
| Replication role | Sends changes | Receives changes |
| Application workload | Writes and important reads | Suitable read workloads |
| Data freshness | Current committed primary state | May be delayed |
| Promotion | Already primary | May be promoted during failover |

The exact permissions and promotion capabilities depend on the database engine.

# 🗁 How Read Replicas Work

Consider an application updating a product price.

```sql
UPDATE products
SET price = 299.99
WHERE id = 1001;
```

The primary commits the update and sends the corresponding transaction log changes to replicas.

The replicas receive and apply those changes.

A simplified workflow:

```text
Application
    |
    v
Primary Database
    |
    +---- UPDATE products
    |
    +---- COMMIT
    |
    +---- Replication Stream
                 |
          +------+------+
          |             |
          v             v
       Replica A     Replica B
          |             |
          v             v
       Apply WAL     Apply WAL
          |             |
          v             v
       Serve Reads   Serve Reads
```

The primary and replicas may temporarily contain different database states while replication is in progress.

# 🗁 Read Replica Architecture Patterns

**Single primary with multiple read replicas**

```text
             Primary
                |
        +-------+-------+
        |       |       |
        v       v       v
       R1      R2      R3
```

Suitable for applications with substantial read traffic.

**Regional read replicas**

```text
          Primary Region
                |
          Primary Database
                |
        +-------+-------+
        |               |
        v               v
    Region A         Region B
    Replica          Replica
```

Suitable for geographically distributed applications.

**Dedicated reporting replicas**

```text
          Primary Database
                 |
          Replication Stream
                 |
          Reporting Replica
                 |
          Analytics Queries
```

Suitable for reporting and analytical workloads that should not compete with production queries.

**Replica chains**

```text
        Primary
           |
           v
       Replica A
           |
           v
       Replica B
```

Some database systems support cascading replication, where one replica forwards changes to another.

This can reduce direct replication connections to the primary, but introduces additional replication delay and operational complexity.

# 🗁 Read Scaling

Read scaling means distributing read workloads across multiple database servers.

Suppose one database server can handle a certain amount of read traffic.

Adding suitable replicas can increase the total read capacity of the architecture.

However, the improvement is not always linear.

Factors include:

* Query complexity.
* CPU capacity.
* Memory.
* Disk I/O.
* Network bandwidth.
* Connection limits.
* Replication overhead.
* Load-balancing efficiency.
* Cache efficiency.

Adding replicas also increases infrastructure and operational costs.

# 🗁 Read Routing

Read routing determines which database server receives a query.

A typical strategy:

| Operation | Destination |
| --- | --- |
| INSERT | Primary |
| UPDATE | Primary |
| DELETE | Primary |
| Transactional write | Primary |
| Immediate read after write | Usually primary |
| Product browsing | Read replica |
| Public catalog | Read replica |
| Reporting | Dedicated reporting replica |
| Analytics | Dedicated analytics database or replica |

Read routing must account for application consistency requirements.

Not every SELECT statement is safe to execute against a replica.

# 🗁 Read-After-Write Consistency

Read-after-write consistency means that a client can observe its own successful writes in subsequent reads.

Consider this sequence:

```text
1. User updates an account balance.
2. Primary commits the update.
3. Application receives success.
4. Application reads from a replica.
5. Replica has not applied the update.
6. Application receives the old balance.
```

This is a common issue with asynchronous read replicas.

A simple solution is to route dependent reads to the primary.

```javascript
async function updateProfile(userId, profile) {
    await primaryDb.query(
        `
        UPDATE users
        SET name = $1
        WHERE id = $2
        `,
        [profile.name, userId]
    );
}

async function getProfile(userId, recentlyUpdated = false) {
    const database = recentlyUpdated
        ? primaryDb
        : replicaDb;

    const result = await database.query(
        `
        SELECT *
        FROM users
        WHERE id = $1
        `,
        [userId]
    );

    return result.rows[0];
}
```

For a real application, the routing decision should be based on the consistency requirements of the operation or request rather than a loosely managed boolean.

# 🗁 Read Replica Consistency Strategies

**Primary reads after writes**

Route reads that depend on recent writes to the primary.

This is simple and reliable for a single primary.

**Session-based routing**

After a write, keep subsequent reads from that session on the primary for a defined period.

**Replication-position tracking**

Record the transaction's replication position and wait until a replica has applied at least that position before reading.

**Bounded staleness**

Allow reads from replicas only when their replication delay remains within an acceptable limit.

**Fallback to primary**

If a replica is too far behind or unavailable, route the query to the primary when capacity permits.

These strategies provide different consistency and performance tradeoffs.

# 🗁 PostgreSQL Read Replicas

PostgreSQL supports read-only standby servers through physical streaming replication.

A primary generates WAL records and sends them to standby servers.

The standby replays WAL and maintains a database copy.

A typical standby configuration includes:

```conf
hot_standby = on
```

This enables read-only queries while the standby is in recovery, subject to recovery conflicts and other operational limitations.

**Inspect standby status**

On the standby:

```sql
SELECT
    pg_is_in_recovery(),
    pg_last_wal_receive_lsn(),
    pg_last_wal_replay_lsn();
```

`pg_is_in_recovery()` returns true while the server is in recovery as a standby.

**Inspect primary replication connections**

On the primary:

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

**Connect to a standby**

```bash
psql -h db-replica.example.com \
     -U app_reader \
     -d shop
```

A physical standby is generally read-only while operating in recovery.

PostgreSQL also supports logical replication, which has different capabilities and limitations from physical standby replication.

# 🗁 PostgreSQL Hot Standby and Query Conflicts

PostgreSQL hot standby allows queries while WAL is being replayed.

However, standby queries can conflict with recovery operations.

For example:

* A query may need a row version that recovery wants to remove.
* A query may hold a lock that conflicts with a recovery action.
* Long-running queries may delay WAL replay or be canceled.

Relevant settings include:

```conf
max_standby_streaming_delay = 30s
hot_standby_feedback = on
```

These settings involve tradeoffs.

`max_standby_streaming_delay` influences how long recovery waits before canceling conflicting queries.

`hot_standby_feedback` can reduce certain query cancellations by informing the primary about standby query horizons, but it can contribute to table bloat on the primary.

Use these settings according to workload and vacuum requirements.

# 🗁 MySQL Read Replicas

MySQL source-replica replication allows replicas to maintain copies of source data.

The source writes changes to binary logs.

Replicas retrieve events and apply them.

A replica can be configured for read-only operation:

```ini
[mysqld]
read_only = ON
super_read_only = ON
```

`super_read_only` also prevents privileged ordinary client sessions from making writes while the server is in that mode.

Replication status can be inspected using:

```sql
SHOW REPLICA STATUS\G
```

Applications can connect directly to replicas for suitable read queries.

MySQL replication can be asynchronous, semisynchronous, or configured with other replication technologies depending on the architecture.

# 🗁 MongoDB Read Replicas

MongoDB replica sets have one primary and one or more secondary members under normal operation.

Secondary members replicate operations from the primary.

MongoDB supports read preferences that determine which replica-set members may serve a query.

Example:

```javascript
db.orders.find().readPref("secondary");
```

Common read preferences include:

| Read preference | Behavior |
| --- | --- |
| `primary` | Reads from the primary |
| `primaryPreferred` | Prefer primary, fall back to secondary |
| `secondary` | Read from secondary members |
| `secondaryPreferred` | Prefer secondary, fall back to primary |
| `nearest` | Select a suitable member based on network latency and eligibility |

Secondary reads may be stale.

Read preference does not by itself guarantee read-after-write consistency.

MongoDB applications should also consider read concern, write concern, causal consistency, and session behavior.

# 🗁 Redis Read Replicas

Redis supports primary-replica replication.

Replicas can serve read requests when configured and accessed appropriately.

Example:

```redis
REPLICAOF 192.168.1.10 6379
```

A replica normally rejects writes from ordinary clients while following its primary.

Redis also supports read-only replica configuration:

```conf
replica-read-only yes
```

Inspect replication information:

```redis
INFO replication
```

Redis replicas are generally asynchronous, so reads may return stale data.

Applications must account for replication delay when using replicas for cache reads or other workloads.

# 🗁 Application-Level Read and Write Splitting

Applications can maintain separate database connections for writes and reads.

Example using Node.js and PostgreSQL:

```javascript
import pg from "pg";

const { Pool } = pg;

export const primaryPool = new Pool({
    host: process.env.DB_PRIMARY_HOST,
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    max: 20
});

export const replicaPool = new Pool({
    host: process.env.DB_REPLICA_HOST,
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD,
    max: 30
});
```

A simple repository:

```javascript
export class UserRepository {
    constructor(primary, replica) {
        this.primary = primary;
        this.replica = replica;
    }

    async create(user) {
        const result = await this.primary.query(
            `
            INSERT INTO users (name, email)
            VALUES ($1, $2)
            RETURNING *
            `,
            [user.name, user.email]
        );

        return result.rows[0];
    }

    async findById(id, options = {}) {
        const database = options.consistent
            ? this.primary
            : this.replica;

        const result = await database.query(
            `
            SELECT *
            FROM users
            WHERE id = $1
            `,
            [id]
        );

        return result.rows[0];
    }
}
```

Usage:

```javascript
const user = await userRepository.create({
    name: "Alice",
    email: "alice@example.com"
});

const updatedUser = await userRepository.findById(
    user.id,
    { consistent: true }
);
```

This is a basic example. Production systems should also implement health checks, retry policies, timeouts, connection lifecycle management, and replica freshness controls.

# 🗁 Read Replica Load Balancing

When multiple replicas are available, an application or database proxy can distribute queries.

Common strategies include:

**Round robin**

Distributes requests sequentially across available replicas.

**Least connections**

Routes requests to a replica with fewer active connections.

**Weighted distribution**

Sends more traffic to replicas with greater capacity.

**Latency-aware routing**

Prefers replicas with lower network latency.

**Health-aware routing**

Removes unavailable or unhealthy replicas from the routing pool.

The load balancer should also consider replication lag.

A replica can be reachable but too stale to serve a particular query.

# 🗁 Connection Pooling and Read Replicas

Each database connection consumes server resources.

Applications should use connection pools instead of creating a new database connection for every request.

For example:

```javascript
const primaryPool = new Pool({
    host: "primary.internal",
    max: 20
});

const replicaPool = new Pool({
    host: "replica.internal",
    max: 40
});
```

The pool sizes must be planned across all application instances.

If an application runs ten instances and each creates a pool of forty connections, the database may receive up to four hundred connections from that application tier.

Read replicas also need connection limits and resource monitoring.

# 🗁 Read Replica Monitoring

Important metrics include:

* Replication lag.
* Replica availability.
* Query latency.
* Query throughput.
* Active connections.
* CPU utilization.
* Memory usage.
* Disk I/O.
* Replication errors.
* Replication position.
* Query cancellations.
* Connection pool saturation.

Monitoring should measure both database health and application-level read freshness.

# 🗁 Read Replica Failure Handling

A read replica can become unavailable because of:

* Network failure.
* Database process failure.
* Storage failure.
* Resource exhaustion.
* Replication interruption.
* Maintenance.
* Configuration errors.

A read-routing layer should detect unhealthy replicas and stop sending them traffic.

Example:

```text
                Application
                     |
                Read Router
                     |
             +-------+-------+
             |       |       |
             v       v       v
           R1       R2       R3
           |        |        |
         Healthy  Failed   Healthy

             |               |
             +-------+-------+
                     |
              Available Reads
```

If all replicas are unavailable, the application may route selected reads to the primary.

This fallback must be controlled to prevent overwhelming the primary.

# 🗁 Read Replicas vs Database Sharding

Read replicas and sharding solve different scaling problems.

| Feature | Read Replicas | Sharding |
| --- | --- | --- |
| Main purpose | Scale reads | Distribute data and workload |
| Data distribution | Usually full or substantial copies | Different subsets of data |
| Write scaling | Usually limited | Can increase through distributed write capacity |
| Query routing | Select replica | Select shard |
| Data duplication | Yes | Usually partitioned |
| Complexity | Moderate | Higher |

Read replicas improve read capacity by maintaining copies of data.

Sharding distributes data across multiple database nodes.

They can also be combined in a larger architecture.

# 🗁 Common Read Replica Mistakes

**Sending every SELECT to a replica**

Some SELECT statements depend on recent writes and must use the primary or a sufficiently current replica.

**Ignoring replication lag**

A healthy connection does not guarantee fresh data.

**Using replicas for writes**

Read replicas are generally configured as read-only. Write attempts may fail or create consistency problems in architectures that permit them.

**Overloading one replica**

Uneven query distribution can create bottlenecks.

**Ignoring long-running queries**

Reporting queries can consume significant CPU, memory, and disk resources.

**Failing to configure fallback**

An application should have a defined response when all replicas are unavailable.

**Assuming replicas are backups**

Replication can copy accidental deletions, corruption, and malicious changes. Independent backups remain necessary.

**Ignoring connection limits**

Too many application connections can exhaust database resources.

# 🗁 Practical Exercise

Design a read-replica architecture for an e-commerce application.

Requirements:

```text
Primary:
    PostgreSQL

Read replicas:
    3

Workloads:
    Product browsing
    Customer profiles
    Order history
    Administrative reports

Consistency:
    Strong read-after-write for order creation
    Eventual consistency for product browsing

Availability:
    Fallback to primary when replicas fail
```

Complete these tasks:

* Configure PostgreSQL streaming replication.
* Create separate primary and replica connection pools.
* Implement a read/write routing layer.
* Route order creation to the primary.
* Route immediate order confirmation reads to the primary.
* Route product browsing to replicas.
* Create a dedicated reporting workload strategy.
* Implement replica health checks.
* Monitor replication lag.
* Test replica failure and fallback.
* Measure read throughput before and after adding replicas.

# 🗁 Knowledge Check

* What is a read replica?
* Why do applications use read replicas?
* What is the difference between a primary and a read replica?
* How does read scaling work?
* What is read routing?
* Why can read replicas return stale data?
* What is read-after-write consistency?
* How can applications handle read-after-write requirements?
* What is PostgreSQL hot standby?
* What causes PostgreSQL recovery conflicts?
* How does MySQL source-replica replication support read scaling?
* What are MongoDB read preferences?
* Why should MongoDB read preference be considered alongside read concern?
* How can Redis replicas serve read traffic?
* What is the purpose of a read load balancer?
* Why are read replicas not substitutes for backups?
* How do read replicas differ from sharding?

# 🗁 Key Takeaways

* Read replicas maintain copies of primary database data.
* They distribute read workloads across multiple database servers.
* They can improve read throughput and isolate reporting workloads.
* Most read-replica architectures use asynchronous replication.
* Replication lag can cause stale reads.
* Read-after-write operations may need to use the primary.
* PostgreSQL supports read-only hot standby servers.
* MySQL uses source-replica replication.
* MongoDB provides configurable read preferences.
* Redis replicas can serve reads but may be behind the primary.
* Load balancing should consider health, capacity, latency, and freshness.
* Connection pooling is important for efficient resource usage.
* Read replicas and sharding solve different scaling problems.
* Replication does not replace independent backups.

# 🗁 Further Reading

* PostgreSQL Hot Standby: <https://www.postgresql.org/docs/current/hot-standby.html>
* PostgreSQL Streaming Replication: <https://www.postgresql.org/docs/current/warm-standby.html>
* MySQL Replication: <https://dev.mysql.com/doc/refman/8.4/en/replication.html>
* MongoDB Read Preference: <https://www.mongodb.com/docs/manual/core/read-preference/>
* MongoDB Read Concern: <https://www.mongodb.com/docs/manual/reference/read-concern/>
* Redis Replication: <https://redis.io/docs/latest/operate/oss_and_stack/management/replication/>
