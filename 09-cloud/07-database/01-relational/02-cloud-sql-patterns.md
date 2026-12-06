# Cloud SQL Patterns

Cloud SQL patterns describe common architectural approaches for designing, connecting, scaling, securing, and operating relational databases in cloud environments.

A cloud database is not simply a database server moved to a virtual machine. Cloud environments provide managed endpoints, private networking, connection proxies, automated backups, read replicas, high-availability configurations, and integration with application platforms.

Understanding these patterns helps engineers build applications that remain reliable as traffic grows, infrastructure changes, and database workloads become more demanding.

This document focuses on practical relational database patterns, particularly those applicable to PostgreSQL and MySQL managed services such as Amazon RDS, Google Cloud SQL, and Azure Database for PostgreSQL.

# 🗁 Learning Objectives

After completing this document, you should understand:

* Direct database connectivity.
* Private database connectivity.
* Connection pooling and database proxies.
* Primary and replica access patterns.
* Read/write separation.
* Transaction management.
* Database-per-service architecture.
* Multi-tenant database patterns.
* Database migration and schema evolution.
* Resilience and retry patterns.
* Cloud SQL security and performance practices.

# 🗁 Direct Database Connection

The simplest application architecture connects directly to a managed database endpoint.

```mermaid id="csp001"
flowchart TD
    A[Client Request] --> B[Application Server]
    B --> C[Database Driver]
    C --> D[Managed Database Endpoint]
    D --> E[Database Engine]
```

The application uses a database driver such as:

* `pg` for Node.js PostgreSQL.
* `mysql2` for Node.js MySQL.
* `Npgsql` for .NET PostgreSQL.
* `psycopg` for Python PostgreSQL.
* JDBC drivers for Java applications.

Example PostgreSQL connection using Node.js:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  host: process.env.DB_HOST,
  port: 5432,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  ssl: {
    rejectUnauthorized: true,
  },
  max: 10,
  connectionTimeoutMillis: 5000,
});

module.exports = pool;
```

This pattern is suitable for simple applications with predictable connection requirements.

However, direct connections can become difficult to manage when an application has many instances or creates excessive connections.

# 🗁 Private Database Connectivity

Production databases should generally communicate with applications through private network paths when public access is unnecessary.

```mermaid id="csp002"
flowchart TD
    A[Internet] --> B[Public Load Balancer]
    B --> C[Application Tier]
    C --> D[Private Network]
    D --> E[Database Subnet]
    E --> F[Managed Database]
    G[Administrator VPN] --> D
```

Important design considerations:

* Place database resources in private subnets or equivalent private network configurations.
* Allow database traffic only from authorized application environments.
* Restrict administrative access through VPN or approved private access mechanisms.
* Use TLS for database connections.
* Avoid unrestricted inbound rules.
* Monitor network configuration changes.

Private networking reduces exposure, but it does not replace database authentication or authorization.

# 🗁 Connection Pooling Pattern

Database connections consume resources.

Opening a new connection for every HTTP request introduces unnecessary overhead and can exhaust the database connection limit.

Connection pooling maintains a controlled set of reusable database connections.

```mermaid id="csp003"
flowchart TD
    A[Application Requests] --> B[Connection Pool]
    B --> C[Connection 1]
    B --> D[Connection 2]
    B --> E[Connection 3]
    C --> F[Database]
    D --> F
    E --> F
```

A pool manages:

* Connection creation.
* Connection reuse.
* Maximum concurrent connections.
* Idle connections.
* Connection timeouts.
* Connection cleanup.

Example:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
  max: 15,
  min: 2,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000,
});

async function getUsers() {
  const result = await pool.query(
    "SELECT id, email FROM users LIMIT 20"
  );

  return result.rows;
}

module.exports = {
  pool,
  getUsers,
};
```

The pool size must be considered across all application instances.

For example, if 10 application instances each create a pool with a maximum of 15 connections, the application could request up to 150 database connections.

# 🗁 Database Proxy Pattern

A database proxy sits between applications and the database.

It can provide connection management, connection multiplexing, authentication integration, and other service-specific capabilities.

```mermaid id="csp004"
flowchart TD
    A[Application Instance 1] --> D[Database Proxy]
    B[Application Instance 2] --> D
    C[Application Instance 3] --> D
    D --> E[Managed Database]
```

Examples include:

* Amazon RDS Proxy.
* Google Cloud SQL connectors and Auth Proxy.
* Azure database connectivity and pooling solutions.

These products do not all provide identical functionality. Some primarily simplify secure connectivity and authentication, while others provide database connection pooling or multiplexing.

**Advantages**

* Centralized connection management.
* Reduced connection establishment overhead in supported configurations.
* Better handling of application connection spikes.
* Improved integration with managed identity or credential systems where supported.
* Reduced direct database exposure.

**Limitations**

* Additional infrastructure and configuration.
* Possible additional latency.
* Proxy-specific connection limits.
* Session and transaction compatibility considerations.
* Additional cost for some services.

A proxy should be selected according to the required functionality, not simply because the architecture contains a database.

# 🗁 Primary Database Pattern

A primary database handles the authoritative write workload.

Applications send insert, update, and delete operations to the primary database.

```mermaid id="csp005"
flowchart TD
    A[Application] --> B[Database Endpoint]
    B --> C[Primary Database]
    C --> D[Persistent Storage]
    C --> E[Transaction Log]
```

Typical use cases include:

* Order processing.
* Payment records.
* Inventory updates.
* User account management.
* Financial transactions.

A primary database is generally the authoritative source for writes, although some distributed database systems use different write architectures.

Applications should not assume that every managed relational service has the same failover or write-routing behavior.

# 🗁 Read Replica Pattern

Read replicas receive replicated data from a primary database and serve eligible read operations.

```mermaid id="csp006"
flowchart TD
    A[Application] --> B[Write Operations]
    B --> C[Primary Database]
    C --> D[Replication]
    D --> E[Read Replica 1]
    D --> F[Read Replica 2]
    G[Read Operations] --> H[Read Routing]
    H --> E
    H --> F
```

Read replicas are useful for:

* Reporting.
* Product catalog reads.
* Analytics queries.
* Read-heavy API endpoints.
* Geographic read distribution where supported.

Replica behavior depends on the database engine and service configuration.

A replica may lag behind the primary database because replication is asynchronous or because the service uses a particular replication mechanism.

# 🗁 Read/Write Separation

Read/write separation routes write operations to the primary database and selected read operations to replicas.

This can reduce load on the primary database.

Example application structure:

```text
src/
├── database/
│   ├── primary.js
│   ├── replica.js
│   └── index.js
├── repositories/
│   ├── user.repository.js
│   └── order.repository.js
└── services/
    └── order.service.js
```

Example PostgreSQL connection pools:

```javascript
const { Pool } = require("pg");

const primaryPool = new Pool({
  connectionString: process.env.DB_PRIMARY_URL,
  max: 10,
});

const replicaPool = new Pool({
  connectionString: process.env.DB_REPLICA_URL,
  max: 20,
});

module.exports = {
  primaryPool,
  replicaPool,
};
```

A repository can select the appropriate pool:

```javascript
const {
  primaryPool,
  replicaPool,
} = require("../database");

async function findUserById(id) {
  const result = await replicaPool.query(
    "SELECT id, email FROM users WHERE id = $1",
    [id]
  );

  return result.rows[0] ?? null;
}

async function updateUserEmail(id, email) {
  const result = await primaryPool.query(
    `
      UPDATE users
      SET email = $1
      WHERE id = $2
      RETURNING id, email
    `,
    [email, id]
  );

  return result.rows[0] ?? null;
}

module.exports = {
  findUserById,
  updateUserEmail,
};
```

This is a simplified example. A production implementation must consider read-after-write consistency, replica availability, transaction boundaries, and fallback behavior.

# 🗁 Read-After-Write Consistency

A common problem with read replicas occurs when an application writes data to the primary and immediately reads from a replica.

The replica may not have received the latest change.

Example:

```mermaid id="csp007"
sequenceDiagram
    participant App as Application
    participant P as Primary Database
    participant R as Read Replica

    App->>P: UPDATE user profile
    P-->>App: Update successful
    App->>R: SELECT user profile
    R-->>App: Previous profile version
    P->>R: Replicate updated data
```

This can produce surprising application behavior.

Consider a user changing their email address:

1. The application updates the primary database.
2. The database confirms the transaction.
3. The application redirects the user to a profile page.
4. The page reads from a replica.
5. The replica returns the previous email address.

The update succeeded, but the application displays stale data.

Possible solutions:

* Route immediate post-write reads to the primary.
* Use session-aware read routing.
* Use database-specific consistency mechanisms.
* Wait for a suitable replication position where supported.
* Design the application to tolerate temporary stale reads.

Do not assume that a successful write guarantees immediate visibility on every replica.

# 🗁 Transaction Management Pattern

Transactions group related database operations into a single logical unit.

A transaction should preserve ACID properties when supported by the database engine and transaction configuration.

* Atomicity.
* Consistency.
* Isolation.
* Durability.

Example PostgreSQL transaction using Node.js:

```javascript
const pool = require("./database");

async function transferFunds(
  sourceAccount,
  destinationAccount,
  amount
) {
  const client = await pool.connect();

  try {
    await client.query("BEGIN");

    const debit = await client.query(
      `
        UPDATE accounts
        SET balance = balance - $1
        WHERE id = $2
          AND balance >= $1
        RETURNING id, balance
      `,
      [amount, sourceAccount]
    );

    if (debit.rowCount !== 1) {
      throw new Error("Insufficient funds or account not found");
    }

    const credit = await client.query(
      `
        UPDATE accounts
        SET balance = balance + $1
        WHERE id = $2
        RETURNING id, balance
      `,
      [amount, destinationAccount]
    );

    if (credit.rowCount !== 1) {
      throw new Error("Destination account not found");
    }

    await client.query("COMMIT");

    return {
      debit: debit.rows[0],
      credit: credit.rows[0],
    };
  } catch (error) {
    await client.query("ROLLBACK");
    throw error;
  } finally {
    client.release();
  }
}
```

This example assumes the application validates the amount and account identifiers before execution. A production implementation should also consider concurrent transfers, transaction isolation, authorization, and idempotency.

# 🗁 Database-per-Service Pattern

In a microservices architecture, each service can own its database.

```mermaid id="csp008"
flowchart TD
    A[API Gateway] --> B[User Service]
    A --> C[Order Service]
    A --> D[Payment Service]
    B --> E[User Database]
    C --> F[Order Database]
    D --> G[Payment Database]
```

Each service controls its own data model and database operations.

**Advantages**

* Independent service development.
* Reduced schema coupling.
* Independent scaling.
* Clear ownership.
* Easier service-specific optimization.

**Challenges**

* Cross-service queries.
* Distributed transactions.
* Data duplication.
* Eventual consistency.
* Data synchronization.
* Operational complexity.

A service should not directly modify another service's database. Cross-service communication should use APIs, events, or other explicit integration contracts.

# 🗁 Multi-Tenant Database Patterns

Multi-tenancy allows multiple customers or organizations to use the same application platform.

Common database patterns include:

**Shared database and shared schema**

All tenants use the same tables. Tenant identity is stored in each relevant record.

```text
users
------------------------------------------------
id | tenant_id | email
1  | tenant_a  | a@example.com
2  | tenant_b  | b@example.com
```

**Shared database with separate schemas**

Each tenant has a separate database schema.

```text
database
├── tenant_a
├── tenant_b
└── tenant_c
```

**Separate database per tenant**

Each tenant receives an independent database.

```mermaid id="csp009"
flowchart TD
    A[Multi-Tenant Application] --> B[Database Router]
    B --> C[Tenant A Database]
    B --> D[Tenant B Database]
    B --> E[Tenant C Database]
```

| Pattern | Isolation | Operational complexity |
|---|---|---|
| Shared schema | Lower by default; requires strong tenant enforcement | Lower |
| Separate schemas | Greater logical separation | Medium |
| Separate databases | Stronger database-level separation | Higher |

The correct model depends on security requirements, tenant count, customization, compliance, workload isolation, and cost.

For shared-schema designs, tenant isolation must be enforced consistently in application queries and, where appropriate, database row-level security.

# 🗁 Database Caching Pattern

Caching stores frequently accessed data in a faster storage layer to reduce database workload.

```mermaid id="csp010"
flowchart TD
    A[Application Request] --> B[Cache Lookup]
    B --> C{Cache Hit?}
    C -->|Yes| D[Return Cached Data]
    C -->|No| E[Query Database]
    E --> F[Store Result in Cache]
    F --> D
```

Common cloud caching services include:

* Amazon ElastiCache.
* Google Cloud Memorystore.
* Azure Managed Redis.

Common caching patterns:

**Cache-aside**

The application checks the cache first and queries the database on a cache miss.

**Read-through**

The cache system loads missing data from the database through an integrated loader.

**Write-through**

Data is written to the cache and underlying data store through a coordinated write mechanism.

**Write-behind**

The cache accepts writes and persists them to the underlying database asynchronously.

Each pattern has different consistency and failure considerations.

# 🗁 Database Connection Resilience

Cloud databases may experience temporary connection failures because of:

* Network interruptions.
* Database maintenance.
* Failover.
* Connection limits.
* Proxy restarts.
* Infrastructure changes.
* Authentication or certificate expiration.

Applications should implement controlled retry behavior.

A useful retry strategy includes:

* Bounded retry attempts.
* Exponential backoff.
* Randomized jitter.
* Connection timeout.
* Query timeout.
* Circuit breaking where appropriate.

```mermaid id="csp011"
flowchart TD
    A[Database Request] --> B[Execute Operation]
    B --> C{Successful?}
    C -->|Yes| D[Return Result]
    C -->|No| E{Retryable Error?}
    E -->|No| F[Return Error]
    E -->|Yes| G{Attempts Remaining?}
    G -->|No| F
    G -->|Yes| H[Wait with Backoff and Jitter]
    H --> B
```

Not every failed query should be retried.

For example, a validation error or permission failure is not normally resolved by retrying.

Retrying writes also requires special care. A network failure after a write may leave the application uncertain whether the database committed the operation.

Use idempotency keys, unique constraints, transaction identifiers, or other application-level techniques where appropriate.

# 🗁 Idempotent Database Operations

An idempotent operation can be repeated without producing unintended additional effects.

For example, an application may receive a timeout while creating an order. It does not know whether the database committed the order before the connection failed.

Blindly repeating the insert may create duplicate orders.

A common solution is to use a unique idempotency key.

Example table:

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY,
    idempotency_key UUID NOT NULL UNIQUE,
    customer_id BIGINT NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A repeated request using the same idempotency key cannot create another row with the same key.

The application can retrieve the existing result and return it to the caller.

# 🗁 Schema Migration Pattern

Database schema changes should be managed through version-controlled migration files.

Example project structure:

```text
database/
├── migrations/
│   ├── 001-create-users.sql
│   ├── 002-create-orders.sql
│   └── 003-add-user-status.sql
└── seeds/
    └── development-data.sql
```

A migration process:

```mermaid id="csp012"
flowchart TD
    A[Developer Creates Migration] --> B[Code Review]
    B --> C[Automated Tests]
    C --> D[Apply to Staging]
    D --> E[Validate Application]
    E --> F[Deploy Migration]
    F --> G[Deploy Compatible Application]
    G --> H[Monitor Database]
```

For zero-downtime deployments, prefer backward-compatible schema evolution.

A common expand-and-contract strategy:

1. Add the new column or table.
2. Deploy application code that supports both old and new structures.
3. Backfill existing data.
4. Switch application reads and writes.
5. Remove obsolete fields in a later deployment.

Avoid combining destructive schema changes with application releases that still depend on the old schema.

# 🗁 Database Failover Pattern

High-availability database services can promote a standby or replica after a primary failure.

```mermaid id="csp013"
sequenceDiagram
    participant App as Application
    participant EP as Database Endpoint
    participant P as Primary
    participant S as Standby

    App->>EP: Database request
    EP->>P: Forward request
    P-->>EP: Primary failure
    EP->>S: Initiate or recognize failover
    S-->>EP: New primary available
    App->>EP: Reconnect and retry safely
    EP->>S: Forward request
    S-->>App: Response
```

Applications should not assume existing connections will survive failover.

Recommended behavior:

* Detect connection loss.
* Discard broken connections.
* Re-establish connections.
* Apply bounded retry policies.
* Protect write operations against duplicate execution.
* Monitor failover events.
* Test the application's behavior during planned failover exercises.

The exact failover mechanism and endpoint behavior vary by cloud provider and database service.

# 🗁 Database Backup and Recovery Pattern

Database recovery should be designed before production deployment.

A practical protection architecture combines automated backups, transaction-log recovery where supported, and independent backup copies.

```mermaid id="csp014"
flowchart TD
    A[Production Database] --> B[Automated Backups]
    A --> C[Transaction Logs]
    A --> D[Manual Snapshots]
    B --> E[Backup Storage]
    C --> E
    D --> F[Independent Backup Copy]
    E --> G[Recovery Process]
    F --> G
    G --> H[Restored Database]
    H --> I[Application Validation]
```

Define:

* Recovery Point Objective.
* Recovery Time Objective.
* Backup frequency.
* Backup retention.
* Cross-region recovery requirements.
* Access controls.
* Encryption requirements.
* Restoration procedures.

A backup is not proven useful until a restoration test succeeds.

# 🗁 Database Security Patterns

A secure cloud database architecture combines multiple controls.

**Identity-based access**

Use dedicated application identities and database roles.

**Private connectivity**

Restrict access to approved network environments.

**Encryption**

Require TLS for client connections and encryption at rest.

**Secret management**

Use a secure secret store or managed authentication mechanism.

**Least privilege**

Grant only the database permissions required by each application component.

**Audit logging**

Record important administrative and data access events.

**Data isolation**

Use suitable tenant isolation and row-level access controls.

```mermaid id="csp015"
flowchart TD
    A[Application Identity] --> B[Authentication]
    B --> C[Network Authorization]
    C --> D[Database Authorization]
    D --> E[Encrypted Database Session]
    E --> F[Protected Data]
    G[Audit Logging] --> H[Monitoring]
    B --> G
    C --> G
    D --> G
```

Security should be reviewed at the cloud identity, network, database, and application layers.

# 🗁 Practical Lab: Implement Read/Write Routing

This lab demonstrates how a Node.js application can use separate PostgreSQL connection pools for primary and replica endpoints.

**Prerequisites**

* Node.js and npm.
* A PostgreSQL primary database.
* A PostgreSQL read replica, or two test database endpoints.
* Network access to both endpoints.
* Appropriate database credentials.

**Step 1: Create the project**

```bash
mkdir cloud-sql-patterns
cd cloud-sql-patterns

npm init -y
npm install pg dotenv
```

**Step 2: Configure environment variables**

Create `.env`:

```env
DB_PRIMARY_URL=postgresql://appuser:password@primary.example.internal:5432/appdb
DB_REPLICA_URL=postgresql://appuser:password@replica.example.internal:5432/appdb
```

For this lab, the connection strings are illustrative. Use TLS configuration and securely managed credentials appropriate to your environment. Do not commit `.env` to source control.

**Step 3: Create the connection pools**

Create `database.js`:

```javascript
require("dotenv").config();

const { Pool } = require("pg");

const primary = new Pool({
  connectionString: process.env.DB_PRIMARY_URL,
  max: 10,
  connectionTimeoutMillis: 5000,
});

const replica = new Pool({
  connectionString: process.env.DB_REPLICA_URL,
  max: 15,
  connectionTimeoutMillis: 5000,
});

module.exports = {
  primary,
  replica,
};
```

**Step 4: Create a repository**

Create `user.repository.js`:

```javascript
const { primary, replica } = require("./database");

async function createUser(email) {
  const result = await primary.query(
    `
      INSERT INTO users (email)
      VALUES ($1)
      RETURNING id, email
    `,
    [email]
  );

  return result.rows[0];
}

async function findUser(id, options = {}) {
  const pool = options.readFromPrimary
    ? primary
    : replica;

  const result = await pool.query(
    `
      SELECT id, email
      FROM users
      WHERE id = $1
    `,
    [id]
  );

  return result.rows[0] ?? null;
}

module.exports = {
  createUser,
  findUser,
};
```

Create the corresponding table:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email TEXT NOT NULL UNIQUE
);
```

**Step 5: Test a write operation**

```javascript
const { createUser } = require("./user.repository");

async function main() {
  const user = await createUser("developer@example.com");

  console.log("Created user:", user);
}

main().catch(console.error);
```

**Step 6: Read from the primary after writing**

```javascript
const {
  createUser,
  findUser,
} = require("./user.repository");

async function main() {
  const user = await createUser("another@example.com");

  const confirmed = await findUser(user.id, {
    readFromPrimary: true,
  });

  console.log("Confirmed user:", confirmed);
}

main().catch(console.error);
```

**Step 7: Test replica reads**

Read the same record from the replica:

```javascript
const user = await findUser(1);

console.log("Replica result:", user);
```

Observe whether the replica has received the latest change.

**Step 8: Analyze the architecture**

Consider:

* What happens when the replica is unavailable?
* Which reads require immediate consistency?
* How should the application handle replication lag?
* How many connections can the application create?
* What happens when the primary database fails over?
* How will database credentials be rotated?

# 🗁 Common Cloud SQL Design Mistakes

**Using one endpoint for every workload**

Reporting queries can compete with transactional operations. Consider read replicas or workload isolation where appropriate.

**Creating excessive connections**

Large numbers of application instances can exhaust database connection limits.

**Reading immediately from a lagging replica**

Read-after-write behavior must be explicitly designed.

**Retrying every database failure**

Non-retryable errors and unsafe write retries can create additional problems.

**Ignoring transaction boundaries**

Related operations should be grouped into appropriate transactions.

**Deploying incompatible schema changes**

Application and database changes should support a safe deployment sequence.

**Assuming private networking provides complete security**

Database authentication, authorization, encryption, and auditing are still required.

**Treating replicas as backups**

Replication does not protect against every form of accidental deletion or logical corruption.

**Ignoring connection behavior during failover**

Applications must recover from broken connections and uncertain transaction outcomes.

# 🗁 Best Practices

* Use private database connectivity.
* Apply connection pooling.
* Consider a database proxy when its features solve a real connection or authentication problem.
* Route writes to the authoritative primary.
* Use read replicas for suitable read workloads.
* Account for replication lag.
* Keep consistency-sensitive reads on an appropriate endpoint.
* Use explicit transaction boundaries.
* Implement bounded retries with exponential backoff and jitter.
* Make important write operations idempotent.
* Manage schema changes through version-controlled migrations.
* Prefer backward-compatible database deployments.
* Define tenant isolation rules.
* Separate application and database identities.
* Enable encryption and audit logging.
* Test backup restoration and failover behavior.
* Monitor connections, latency, storage, CPU, and query performance.

# 🗁 Knowledge Check

1. What is the difference between direct database connectivity and proxy-based connectivity?
2. Why is connection pooling important in cloud applications?
3. What is the purpose of a read replica?
4. What is read-after-write inconsistency?
5. Why should writes generally go to the authoritative primary database?
6. What is the database-per-service pattern?
7. What are the differences between shared-schema and database-per-tenant architectures?
8. Why are idempotency keys useful for database writes?
9. What is the expand-and-contract migration strategy?
10. Why must applications handle database connection failures during failover?

# 🗁 Summary

Cloud SQL patterns provide reusable approaches for building reliable and scalable relational database architectures.

Direct connections work for simple applications, while connection pools and database proxies help manage connection overhead. Primary and read-replica architectures distribute workloads, but require careful handling of replication lag and read consistency.

Transactions protect related database operations, database-per-service designs support independent service ownership, and multi-tenant patterns determine how customer data is isolated.

Reliable cloud database systems also require secure private networking, idempotent operations, compatible schema migrations, tested recovery procedures, and application resilience during maintenance and failover.

# 🗁 Official Documentation

* [Amazon RDS Proxy](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html)
* [Amazon RDS Read Replicas](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.html)
* [Amazon Aurora Endpoints](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Overview.Endpoints.html)
* [Google Cloud SQL Documentation](https://cloud.google.com/sql/docs)
* [Google Cloud SQL Auth Proxy](https://cloud.google.com/sql/docs/postgres/sql-proxy)
* [Google Cloud SQL High Availability](https://cloud.google.com/sql/docs/postgres/high-availability)
* [Azure Database for PostgreSQL Documentation](https://learn.microsoft.com/en-us/azure/postgresql/)
* [PostgreSQL Documentation: Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
* [PostgreSQL Documentation: Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html)
* [PostgreSQL Documentation: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
