# Multi-Tenant Database

Multi-tenancy is a software architecture in which a single application serves multiple customers, organizations, or groups called tenants.

Each tenant shares the application's infrastructure while maintaining logically separated data and access boundaries.

A tenant might represent:

* A company using a SaaS platform.
* A school using a learning management system.
* A hospital using a healthcare application.
* A store using an e-commerce platform.
* A department using an internal enterprise system.

For example, a SaaS project-management application may serve hundreds of organizations. Each organization manages its own users, projects, tasks, and documents.

The database must ensure that one organization cannot access another organization's data.

Multi-tenant database design determines how tenant data is stored, isolated, queried, indexed, secured, and maintained.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What multi-tenancy means in database architecture.
* How tenant isolation works.
* The shared-database, schema-per-tenant, and database-per-tenant models.
* How to implement tenant-aware tables and relationships.
* How composite keys and foreign keys enforce tenant consistency.
* How PostgreSQL Row-Level Security (RLS) provides an additional isolation layer.
* How to handle indexes, migrations, backups, and tenant provisioning.
* How to implement multi-tenancy in Node.js applications.
* How to choose an appropriate multi-tenant architecture.

# 🗁 Understanding Multi-Tenancy

### 🖆 What Is a Tenant?

A tenant is an independently identifiable customer or organizational boundary inside a multi-tenant application.

Consider a project-management application serving three organizations:

```text
Project Management SaaS
│
├── Tenant A: Acme Corporation
│   ├── Users
│   ├── Projects
│   └── Tasks
│
├── Tenant B: Globex Corporation
│   ├── Users
│   ├── Projects
│   └── Tasks
│
└── Tenant C: Initech
    ├── Users
    ├── Projects
    └── Tasks
```

Each tenant uses the same application, but its data must remain isolated from the others.

### 🖆 Tenant Isolation

Tenant isolation means that one tenant cannot access, modify, or delete another tenant's protected data.

For example:

```text
Authenticated User
        │
        ▼
Tenant Identification
        │
        ▼
Authorization
        │
        ▼
Tenant-Scoped Database Query
        │
        ▼
Tenant-Owned Records
```

Tenant identification and authorization are separate concerns.

Knowing a tenant ID does not automatically mean the current user is authorized to access that tenant.

### 🖆 Multi-Tenancy vs Single-Tenancy

| Characteristic | Single-Tenant | Multi-Tenant |
| --- | --- | --- |
| Application deployment | Dedicated or isolated | Shared application |
| Data ownership | One customer | Multiple customers |
| Infrastructure | Often dedicated | Often shared |
| Resource utilization | Can be lower | Can be more efficient |
| Data isolation | Infrastructure or application boundary | Requires tenant-aware isolation |
| Maintenance | May be repeated per customer | Often centralized |
| Customization | Easier to isolate | Requires shared-platform design |

Multi-tenancy can reduce infrastructure costs and simplify operations, but it introduces additional security and data-modeling responsibilities.

# 🗁 Multi-Tenant Database Architecture

There are three widely used database isolation strategies.

### 🖆 Shared Database and Shared Schema

All tenants use the same database and the same tables.

Each tenant-owned record contains a `tenant_id` column.

```text
Database
│
├── users
│   ├── tenant_id
│   ├── id
│   └── name
│
├── projects
│   ├── tenant_id
│   ├── id
│   └── name
│
└── tasks
    ├── tenant_id
    ├── id
    └── title
```

Example:

| tenant_id | id | name |
| ---: | ---: | --- |
| 1 | 101 | Acme Project |
| 2 | 102 | Globex Project |
| 3 | 103 | Initech Project |

**Advantages**

* Lower infrastructure cost.
* Simple tenant provisioning.
* Shared schema migrations.
* Efficient resource utilization.
* Easier centralized reporting.

**Disadvantages**

* Every tenant-owned query must enforce tenant scope.
* A missing tenant filter can expose another tenant's data.
* Large tenants can affect other tenants' performance.
* Tenant-specific customization can become complicated.

This model is common in SaaS applications.

### 🖆 Schema Per Tenant

Each tenant receives a separate database schema within the same database.

```text
PostgreSQL Database
│
├── tenant_acme
│   ├── users
│   ├── projects
│   └── tasks
│
├── tenant_globex
│   ├── users
│   ├── projects
│   └── tasks
│
└── tenant_initech
    ├── users
    ├── projects
    └── tasks
```

Each tenant has separate tables inside its schema.

**Advantages**

* Better logical separation.
* Tenant-specific schema customization is possible.
* Queries can use tenant-specific schemas.
* Some tenant-level administration tasks become easier.

**Disadvantages**

* Migrations must be applied across many schemas.
* Schema provisioning and version tracking become more complex.
* Database-wide resource contention remains.
* Incorrect schema resolution can expose the wrong tenant's data.
* Cross-tenant reporting requires additional work.

This model can be useful when customers need stronger logical separation without separate database instances.

### 🖆 Database Per Tenant

Each tenant receives a separate database.

```text
Database Server
│
├── db_acme
│   ├── users
│   ├── projects
│   └── tasks
│
├── db_globex
│   ├── users
│   ├── projects
│   └── tasks
│
└── db_initech
    ├── users
    ├── projects
    └── tasks
```

**Advantages**

* Stronger database-level separation.
* Tenant-specific backup and restoration.
* Independent database maintenance.
* Easier resource isolation at the database-instance level.
* Greater flexibility for tenant-specific configuration.

**Disadvantages**

* Higher infrastructure and operational costs.
* More complex connection management.
* Database provisioning requires automation.
* Migrations must be coordinated across databases.
* Cross-tenant reporting becomes more difficult.

This model is useful when customers require dedicated database environments, independent recovery, or stronger operational isolation.

# 🗁 Comparing Multi-Tenant Strategies

### 🖆 Architecture Comparison

| Characteristic | Shared Schema | Schema Per Tenant | Database Per Tenant |
| --- | --- | --- | --- |
| Physical separation | Low | Logical | Higher |
| Logical separation | Application and database policies | Schema boundary | Database boundary |
| Infrastructure cost | Lower | Moderate | Higher |
| Migration complexity | Lower | High | High |
| Tenant provisioning | Simple | Moderate | More complex |
| Tenant-specific customization | Limited | Moderate | High |
| Cross-tenant reporting | Easy | More complex | More complex |
| Independent backup | Difficult at tenant level | Possible with selective tooling | Easier |

The strongest isolation is not automatically the best architecture.

Choose the model according to:

* Security requirements.
* Regulatory and contractual obligations.
* Number of tenants.
* Tenant size and workload.
* Operational budget.
* Backup and recovery requirements.
* Customization requirements.
* Expected application growth.

Hybrid architectures are also possible. For example, most customers may share a database while large enterprise customers receive dedicated databases.

# 🗁 Designing a Shared-Schema Database

The shared-schema model is a practical starting point for many SaaS applications.

### 🖆 Tenant Table

Create a table that represents each organization.

```sql
CREATE TABLE tenants (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Example data:

```sql
INSERT INTO tenants (name, slug)
VALUES
    ('Acme Corporation', 'acme'),
    ('Globex Corporation', 'globex'),
    ('Initech', 'initech');
```

The `slug` can identify a tenant in URLs or subdomains, but it must not be treated as proof of authorization.

### 🖆 Tenant-Aware Users Table

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_users_tenant_email
        UNIQUE (tenant_id, email),

    CONSTRAINT uq_users_tenant_id
        UNIQUE (tenant_id, id)
);
```

The unique constraint on `(tenant_id, email)` allows different tenants to use the same email address if the business rules permit it.

The additional unique constraint on `(tenant_id, id)` supports composite foreign keys that enforce tenant consistency.

### 🖆 Tenant-Aware Projects Table

```sql
CREATE TABLE projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(200) NOT NULL,
    description TEXT,

    created_by BIGINT,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_projects_tenant_id
        UNIQUE (tenant_id, id),

    CONSTRAINT fk_projects_creator
        FOREIGN KEY (tenant_id, created_by)
        REFERENCES users (tenant_id, id)
);
```

This design ensures that a project creator belongs to the same tenant as the project.

### 🖆 Tenant-Aware Tasks Table

```sql
CREATE TABLE tasks (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL,
    project_id BIGINT NOT NULL,
    title VARCHAR(255) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_tasks_status
        CHECK (
            status IN (
                'pending',
                'in_progress',
                'completed'
            )
        ),

    CONSTRAINT fk_tasks_project
        FOREIGN KEY (tenant_id, project_id)
        REFERENCES projects (tenant_id, id)
);
```

The composite foreign key prevents a task from referencing a project owned by a different tenant.

# 🗁 Enforcing Tenant Consistency

### 🖆 Why `tenant_id` Must Be Part of Relationships

Consider two tenants:

```text
Tenant A
    Project ID: 101

Tenant B
    Project ID: 102
```

A task belonging to Tenant A should never reference a project belonging to Tenant B.

A foreign key that checks only `project_id` verifies that the project exists, but does not necessarily verify that the task and project belong to the same tenant.

A composite foreign key solves this problem:

```sql
FOREIGN KEY (tenant_id, project_id)
REFERENCES projects (tenant_id, id)
```

The database validates both values together.

### 🖆 Example of an Invalid Relationship

Assume:

```text
tenant_id = 1
project_id = 102
```

But project `102` belongs to tenant `2`.

The insert fails because the composite reference does not match a project belonging to tenant `1`.

### 🖆 Tenant-Aware Unique Constraints

Business uniqueness often needs to be scoped to a tenant.

For example:

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(150) NOT NULL,

    CONSTRAINT uq_departments_tenant_name
        UNIQUE (tenant_id, name)
);
```

Now two tenants can each create a department named `Engineering`, while duplicate department names within the same tenant are rejected.

### 🖆 Tenant-Aware Indexes

Frequently queried tenant-owned tables should have indexes designed around tenant-scoped access patterns.

```sql
CREATE INDEX idx_projects_tenant_created
ON projects (tenant_id, created_at DESC);

CREATE INDEX idx_tasks_tenant_project
ON tasks (tenant_id, project_id);

CREATE INDEX idx_tasks_tenant_status
ON tasks (tenant_id, status);
```

The order of columns matters.

An index beginning with `tenant_id` is useful for queries that filter by tenant and then by another indexed column.

# 🗁 PostgreSQL Row-Level Security

Row-Level Security (RLS) allows PostgreSQL to control which rows a database role can access.

Instead of relying exclusively on application queries to add tenant filters, the database can enforce tenant-specific row visibility.

### 🖆 Enabling RLS

```sql
ALTER TABLE projects
ENABLE ROW LEVEL SECURITY;
```

Create a policy:

```sql
CREATE POLICY projects_tenant_policy
ON projects
USING (
    tenant_id =
    NULLIF(
        current_setting('app.current_tenant', TRUE),
        ''
    )::BIGINT
)
WITH CHECK (
    tenant_id =
    NULLIF(
        current_setting('app.current_tenant', TRUE),
        ''
    )::BIGINT
);
```

The policy has two important conditions:

* `USING` controls which existing rows can be selected, updated, or deleted.
* `WITH CHECK` controls which new or updated row values are permitted.

If the tenant setting is absent or empty, the expression evaluates to `NULL`, which does not satisfy the policy condition.

### 🖆 Applying Tenant Context

Set the tenant context inside a transaction:

```sql
BEGIN;

SELECT set_config(
    'app.current_tenant',
    '1',
    TRUE
);

SELECT *
FROM projects;

COMMIT;
```

The third argument of `set_config` is `TRUE`, meaning the setting is transaction-local.

The transaction-local setting is automatically reverted when the transaction ends.

### 🖆 RLS and Table Ownership

Table owners normally bypass RLS unless row-level security is forced.

A database superuser and roles with the `BYPASSRLS` attribute also bypass normal RLS enforcement.

For stronger enforcement:

```sql
ALTER TABLE projects FORCE ROW LEVEL SECURITY;
```

Use a dedicated application database role that does not own tenant tables and does not have `BYPASSRLS`.

### 🖆 Applying RLS to Every Tenant-Owned Table

RLS must be configured for every table that contains tenant-protected data.

For example:

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;
```

Each table needs an appropriate tenant policy.

Do not assume protecting the parent table automatically protects related child tables.

### 🖆 RLS Is Not Authentication

A setting such as:

```sql
SET LOCAL app.current_tenant = '1';
```

does not independently prove that the connected user is authorized for tenant `1`.

If an application role can freely choose any tenant setting, a compromised application path may choose another tenant.

The application must authenticate users and authorize tenant membership before setting the database context.

For stronger isolation, consider separate database roles, restricted connection capabilities, carefully designed database functions, or separate databases according to the threat model.

# 🗁 Tenant Context in Node.js

A multi-tenant application must consistently establish tenant context for every database operation.

### 🖆 Tenant Resolution

A tenant may be identified through:

* A verified session.
* An authenticated token claim.
* A tenant-specific subdomain.
* A user-to-organization membership record.

Never trust an arbitrary request parameter as sufficient authorization.

Example:

```javascript
async function resolveTenant(userId, tenantSlug) {
    const result = await pool.query(
        `
        SELECT t.id, t.slug
        FROM tenants AS t
        JOIN tenant_memberships AS tm
            ON tm.tenant_id = t.id
        WHERE tm.user_id = $1
          AND t.slug = $2
          AND tm.status = 'active'
        `,
        [userId, tenantSlug]
    );

    return result.rows[0] ?? null;
}
```

This assumes a membership table:

```sql
CREATE TABLE tenant_memberships (
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    user_id BIGINT NOT NULL REFERENCES users(id),
    status VARCHAR(30) NOT NULL DEFAULT 'active',

    PRIMARY KEY (tenant_id, user_id)
);
```

For this example, `users` must have globally unique IDs and the membership table must also enforce that the user belongs to the referenced tenant if user IDs are not globally tenant-scoped. A tenant-aware composite foreign key is another appropriate design.

### 🖆 Transaction-Scoped Tenant Context

```javascript
async function withTenant(tenantId, callback) {
    const client = await pool.connect();

    try {
        await client.query("BEGIN");

        await client.query(
            `
            SELECT set_config(
                'app.current_tenant',
                $1,
                TRUE
            )
            `,
            [String(tenantId)]
        );

        const result = await callback(client);

        await client.query("COMMIT");

        return result;
    } catch (error) {
        await client.query("ROLLBACK");
        throw error;
    } finally {
        client.release();
    }
}
```

Usage:

```javascript
const projects = await withTenant(
    authorizedTenant.id,
    async (client) => {
        const result = await client.query(
            `
            SELECT id, name, created_at
            FROM projects
            ORDER BY created_at DESC
            `
        );

        return result.rows;
    }
);
```

The tenant setting is local to the transaction, which is important when database connections are reused through a pool.

Do not set tenant context once on a pooled connection and assume it remains correct for the next request.

### 🖆 Important Implementation Detail

Every database operation that depends on tenant context must use the transaction's client.

Do not accidentally call the global pool inside the callback:

```javascript
// Incorrect inside withTenant:
await pool.query("SELECT * FROM projects");
```

Use the provided transaction client:

```javascript
// Correct:
await client.query("SELECT * FROM projects");
```

Otherwise, the query may execute on another connection without the expected transaction-local context.

# 🗁 Tenant-Aware Application Design

### 🖆 Tenant Membership

Some users belong to more than one tenant.

A global user identity with tenant membership can be modeled separately:

```sql
CREATE TABLE app_users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE tenant_memberships (
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    user_id BIGINT NOT NULL REFERENCES app_users(id),

    role VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'active',

    PRIMARY KEY (tenant_id, user_id)
);
```

This model distinguishes a global user identity from the user's membership in an organization.

A user may be:

```text
User: Alex
│
├── Tenant A: Administrator
├── Tenant B: Editor
└── Tenant C: Viewer
```

Authorization must consider the active tenant and the user's role within that tenant.

### 🖆 Tenant-Scoped API Design

An API might expose:

```text
GET    /api/tenants/:tenantId/projects
POST   /api/tenants/:tenantId/projects
GET    /api/tenants/:tenantId/projects/:projectId
PATCH  /api/tenants/:tenantId/projects/:projectId
DELETE /api/tenants/:tenantId/projects/:projectId
```

The tenant identifier in the URL is only a requested scope.

The server must verify membership and permissions before accessing the database.

For example, a user who belongs to Tenant A must not access Tenant B by changing the URL.

### 🖆 Tenant-Scoped Queries

A query should include the tenant context explicitly when RLS is not the only enforcement layer:

```sql
SELECT *
FROM projects
WHERE tenant_id = $1
  AND id = $2;
```

Even when RLS is enabled, explicit tenant predicates can improve clarity and help the query planner use suitable indexes.

### 🖆 Tenant-Aware Cache Keys

Application caches must also preserve tenant boundaries.

Avoid:

```text
projects:all
```

Prefer:

```text
tenant:1:projects:all
tenant:2:projects:all
```

For individual records:

```text
tenant:1:project:101
tenant:2:project:101
```

This prevents records from different tenants from accidentally sharing the same cache entry.

The same principle applies to background-job payloads, object-storage paths, search indexes, and generated reports.

# 🗁 Schema Per Tenant Implementation

### 🖆 Creating a Tenant Schema

```sql
CREATE SCHEMA tenant_acme;
```

Create tables inside that schema:

```sql
CREATE TABLE tenant_acme.projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Another tenant receives a separate schema:

```sql
CREATE SCHEMA tenant_globex;

CREATE TABLE tenant_globex.projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Schema Resolution

PostgreSQL uses `search_path` to resolve unqualified object names.

For example:

```sql
SET LOCAL search_path TO tenant_acme, public;
```

Then:

```sql
SELECT *
FROM projects;
```

PostgreSQL resolves the table using the configured search path.

Use transaction-local settings and ensure that the tenant schema name comes from a trusted mapping.

Schema identifiers cannot be safely supplied as ordinary SQL value parameters. When dynamically constructing SQL identifiers, use a trusted identifier-quoting mechanism and strict allowlisting.

### 🖆 Migration Management

Schema-per-tenant architecture requires migration tracking.

A tenant registry might store:

```sql
CREATE TABLE tenant_registry (
    tenant_id BIGINT PRIMARY KEY REFERENCES tenants(id),
    schema_name VARCHAR(100) NOT NULL UNIQUE,
    schema_version INTEGER NOT NULL DEFAULT 0,
    provisioned_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A migration system can track the schema version for each tenant.

Important operational requirements include:

* Provisioning new schemas.
* Applying migrations safely.
* Retrying failed migrations.
* Tracking schema versions.
* Detecting tenants with outdated schemas.
* Avoiding inconsistent application versions across tenants.

# 🗁 Database Per Tenant Implementation

### 🖆 Tenant Database Registry

A central database can store tenant connection metadata.

```sql
CREATE TABLE tenant_database_registry (
    tenant_id BIGINT PRIMARY KEY REFERENCES tenants(id),
    database_name VARCHAR(150) NOT NULL UNIQUE,
    connection_reference VARCHAR(255) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'active'
);
```

The `connection_reference` should identify a securely managed secret or connection configuration. It should not contain an exposed database password.

### 🖆 Connection Management

The application resolves the tenant's database configuration and connects to the appropriate database.

A connection manager should consider:

* Connection pooling per tenant.
* Maximum total connections.
* Idle connection cleanup.
* Database provisioning.
* Secret rotation.
* Connection health.
* Tenant suspension.
* Database migration state.

Creating an unlimited connection pool for every tenant can exhaust database server connection limits.

Use bounded pools and centralized connection management.

# 🗁 Tenant Provisioning and Lifecycle

### 🖆 Tenant Creation Workflow

A tenant provisioning process may involve:

```text
Create Tenant
      │
      ▼
Create Tenant Configuration
      │
      ▼
Provision Database or Schema
      │
      ▼
Apply Migrations
      │
      ▼
Create Initial Administrator
      │
      ▼
Initialize Tenant Settings
      │
      ▼
Activate Tenant
```

The workflow should be repeatable and recoverable.

If provisioning fails halfway through, the system should be able to resume or clean up incomplete resources.

### 🖆 Tenant Suspension

A suspended tenant may retain its data while losing access to application functionality.

Possible controls include:

* Tenant status.
* Login restrictions.
* API access restrictions.
* Background-job restrictions.
* Billing restrictions.
* Administrative access policies.

Suspension should not automatically imply permanent deletion.

### 🖆 Tenant Deletion

Tenant deletion requires a clearly defined lifecycle.

Possible stages:

* Mark tenant as pending deletion.
* Disable new access.
* Apply a retention period.
* Remove or anonymize eligible data.
* Delete tenant-specific infrastructure when applicable.
* Record the deletion operation.

A tenant may own data across relational tables, object storage, caches, search indexes, logs, and external services. A complete deletion workflow must account for all of them.

# 🗁 Performance and Scalability

### 🖆 Tenant Data Distribution

A shared database can have tenants with significantly different workloads.

For example:

```text
Tenant A: 100 users
Tenant B: 500 users
Tenant C: 100,000 users
```

The largest tenant may dominate database resources.

Potential strategies include:

* Tenant-aware indexing.
* Query optimization.
* Workload limits.
* Connection pooling.
* Partitioning.
* Read replicas.
* Moving large tenants to dedicated databases.

### 🖆 Partitioning by Tenant

PostgreSQL table partitioning can help organize large tenant-aware datasets.

For example, a task table can be partitioned by tenant identifier:

```sql
CREATE TABLE task_events (
    tenant_id BIGINT NOT NULL,
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    event_type VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
) PARTITION BY LIST (tenant_id);
```

Create partitions:

```sql
CREATE TABLE task_events_tenant_1
PARTITION OF task_events
FOR VALUES IN (1);

CREATE TABLE task_events_tenant_2
PARTITION OF task_events
FOR VALUES IN (2);
```

Partitioning is useful only when it addresses a measurable workload or operational requirement.

Creating one partition for every small tenant can introduce substantial maintenance overhead.

PostgreSQL partitioning also has uniqueness requirements: a unique or primary-key constraint on a partitioned table generally needs to include all partition-key columns.

### 🖆 Noisy Neighbor Problem

A noisy neighbor is a tenant whose workload negatively affects other tenants sharing the same infrastructure.

Examples:

* Large report generation.
* Heavy background processing.
* Expensive database queries.
* Excessive API requests.
* Large file uploads.

Mitigation strategies include:

* Per-tenant rate limits.
* Query timeouts.
* Background-job concurrency limits.
* Workload prioritization.
* Tenant-level monitoring.
* Dedicated infrastructure for exceptionally large tenants.

# 🗁 Backup and Recovery Strategies

### 🖆 Shared Database Backup

A shared database backup normally contains data belonging to all tenants.

Restoring one tenant independently can be difficult.

A tenant-specific recovery process may require:

* Restoring a full backup into an isolated environment.
* Extracting the tenant's records.
* Preserving related foreign-key dependencies.
* Restoring associated files and external resources.
* Validating the recovered tenant data.
* Importing the data safely into production.

### 🖆 Schema-Per-Tenant Backup

Separate schemas can make selective export and restoration easier, although dependencies across schemas must be considered.

### 🖆 Database-Per-Tenant Backup

Each tenant database can have an independent backup and recovery schedule.

This provides operational flexibility but increases backup-management overhead.

### 🖆 Recovery Requirements

Define recovery objectives:

* **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.
* **RTO (Recovery Time Objective):** Maximum acceptable time to restore service.

A backup strategy should be tested through actual restoration exercises, not merely validated by the presence of backup files.

# 🗁 Security Best Practices

### 🖆 Tenant Isolation

* Identify tenants from authenticated and authorized context.
* Never trust an arbitrary client-supplied tenant ID.
* Enforce tenant scope in every data-access path.
* Use composite foreign keys for tenant-aware relationships.
* Consider PostgreSQL RLS as defense in depth.
* Test for cross-tenant data access.

### 🖆 Database Permissions

* Use dedicated application database roles.
* Avoid using superuser connections in application code.
* Avoid table-owner roles for normal tenant-facing operations.
* Restrict `BYPASSRLS`.
* Separate administrative and application privileges.
* Control access to database schemas and objects.

### 🖆 Operational Security

* Keep database credentials in a secret manager.
* Encrypt database connections.
* Protect tenant backup files.
* Include tenant scope in logs and monitoring.
* Prevent cross-tenant leakage in caches and background jobs.
* Audit privileged tenant-switching operations.

### 🖆 Testing Tenant Isolation

Test scenarios should include:

* Tenant A cannot read Tenant B's records.
* Tenant A cannot update Tenant B's records.
* Tenant A cannot delete Tenant B's records.
* A task cannot reference another tenant's project.
* An unauthorized user cannot switch tenants.
* RLS blocks queries when tenant context is absent.
* Background jobs use the correct tenant context.
* Cache keys do not collide across tenants.

# 🗁 Common Design Mistakes

### 🖆 Missing Tenant Filters

**Problem:** A query retrieves records from every tenant.

**Solution:** Centralize tenant-aware data access and consider RLS.

### 🖆 Trusting Client-Supplied Tenant IDs

**Problem:** A user changes the tenant ID in an API request.

**Solution:** Resolve tenant membership from authenticated identity and enforce authorization.

### 🖆 Inconsistent Foreign Keys

**Problem:** A task belonging to one tenant references another tenant's project.

**Solution:** Use composite tenant-aware foreign keys.

### 🖆 Incomplete RLS Policies

**Problem:** Some tables have RLS while others remain unprotected.

**Solution:** Inventory every tenant-owned table and verify its policies.

### 🖆 Unsafe Connection Pooling

**Problem:** Tenant context leaks between requests using pooled connections.

**Solution:** Use transaction-local settings and keep tenant operations on the same transaction client.

### 🖆 Uncontrolled Schema Growth

**Problem:** Thousands of schemas make migrations and administration difficult.

**Solution:** Evaluate tenant count and migration tooling before selecting schema-per-tenant architecture.

### 🖆 Incomplete Tenant Deletion

**Problem:** Database records are removed while files, cache entries, or search documents remain.

**Solution:** Build a complete tenant lifecycle workflow covering every storage system.

# 🗁 Best Practices

* Choose the tenant isolation model according to security, operational, and business requirements.
* Use `tenant_id` consistently in shared-schema designs.
* Apply tenant-aware composite foreign keys.
* Scope unique constraints to tenants when appropriate.
* Build indexes around actual tenant query patterns.
* Centralize tenant resolution and authorization.
* Use PostgreSQL RLS as an additional database-level control where appropriate.
* Set transaction-local tenant context when using pooled connections.
* Treat tenant IDs as identifiers, not authorization credentials.
* Include tenant context in caches, background jobs, logs, and object-storage organization.
* Automate tenant provisioning and migration management.
* Define independent backup and recovery requirements.
* Monitor tenant-specific workload and resource consumption.
* Test cross-tenant access systematically.
* Plan for large tenants that may eventually require dedicated infrastructure.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a SaaS Database

Design a shared-schema database for a project-management application.

Include:

* `tenants`
* `app_users`
* `tenant_memberships`
* `projects`
* `tasks`
* `comments`

Requirements:

* Support users belonging to multiple tenants.
* Support tenant-specific roles.
* Ensure tasks reference projects within the same tenant.
* Ensure tenant-scoped uniqueness where required.
* Add appropriate indexes.

### 🖆 Exercise: Implement PostgreSQL RLS

Enable RLS on `projects` and `tasks`.

Create policies that:

* Restrict reads to the current tenant.
* Restrict inserts to the current tenant.
* Restrict updates to the current tenant.
* Restrict deletes to the current tenant.

Test the policies using different tenant contexts.

### 🖆 Exercise: Build Tenant Middleware

Create Node.js middleware that:

* Identifies the authenticated user.
* Resolves the requested tenant.
* Verifies membership.
* Loads the user's tenant-specific role.
* Passes the authorized tenant context to the application layer.

### 🖆 Exercise: Compare Isolation Strategies

Design the same SaaS system using:

* Shared database and schema.
* Schema per tenant.
* Database per tenant.

Compare infrastructure cost, migrations, backups, security, and scalability.

### 🖆 Exercise: Test Cross-Tenant Isolation

Create two tenants and populate both with users, projects, and tasks.

Write automated tests that attempt to access another tenant's records through:

* Direct SQL queries.
* API endpoints.
* Background jobs.
* Cache lookups.

Verify that unauthorized access is rejected.

# 🗁 Knowledge Check

### 🖆 Questions

* What is a tenant in a multi-tenant application?
* What are the three common database isolation models?
* Why is a `tenant_id` column important in a shared-schema design?
* Why should tenant-aware relationships use composite foreign keys?
* What is PostgreSQL Row-Level Security?
* What is the difference between `USING` and `WITH CHECK` in an RLS policy?
* Why should tenant context be transaction-local?
* Why is a tenant ID not an authorization mechanism?
* What is the noisy neighbor problem?
* When might database-per-tenant be preferable?
* Why are tenant-aware cache keys necessary?
* What do RPO and RTO represent?

### 🖆 Answers

* A tenant is an independently identifiable customer or organizational boundary within a shared application.
* Shared database and schema, schema per tenant, and database per tenant.
* It identifies which tenant owns each tenant-specific record.
* They ensure related records belong to the same tenant.
* RLS is a PostgreSQL feature that restricts which rows database roles can access or modify.
* `USING` controls visibility and eligibility of existing rows; `WITH CHECK` validates inserted or updated rows.
* It prevents tenant context from persisting across reused pooled connections.
* A client can manipulate an identifier; authorization must establish actual tenant membership and permissions.
* It occurs when one tenant consumes excessive shared resources and degrades service for others.
* It may be preferable when customers require stronger database isolation, independent recovery, or dedicated configuration.
* They prevent cached records from different tenants from sharing the same cache entry.
* RPO defines acceptable data loss; RTO defines acceptable recovery time.

# 🗁 Key Takeaways

* Multi-tenancy allows one application to serve multiple independent customers or organizations.
* Tenant isolation is a central database security requirement.
* Shared-schema architecture is efficient but requires consistent tenant-aware queries and constraints.
* Schema-per-tenant offers logical separation with more migration complexity.
* Database-per-tenant provides stronger operational isolation at higher cost.
* Composite foreign keys help prevent cross-tenant relationships.
* PostgreSQL RLS provides an additional database-level enforcement layer.
* Transaction-local tenant context is important when using connection pools.
* Tenant isolation must extend beyond database queries to caches, background jobs, files, and other services.
* Backup, recovery, provisioning, and tenant lifecycle management should be part of the architecture from the beginning.

# 🗁 Further Reading

* PostgreSQL Documentation — Row Security Policies: <https://www.postgresql.org/docs/current/ddl-rowsecurity.html>
* PostgreSQL Documentation — Constraints: <https://www.postgresql.org/docs/current/ddl-constraints.html>
* PostgreSQL Documentation — Schemas: <https://www.postgresql.org/docs/current/ddl-schemas.html>
* PostgreSQL Documentation — Table Partitioning: <https://www.postgresql.org/docs/current/ddl-partitioning.html>
* PostgreSQL Documentation — Connection Pooling Concepts: <https://www.postgresql.org/docs/current/runtime-config-connection.html>

* AWS SaaS Architecture Fundamentals: <https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html#> 🗁 Multi-Tenant Database

Multi-tenancy is a software architecture in which a single application serves multiple customers, organizations, or groups called tenants.

Each tenant shares the application's infrastructure while maintaining logically separated data and access boundaries.

A tenant might represent:

* A company using a SaaS platform.
* A school using a learning management system.
* A hospital using a healthcare application.
* A store using an e-commerce platform.
* A department using an internal enterprise system.

For example, a SaaS project-management application may serve hundreds of organizations. Each organization manages its own users, projects, tasks, and documents.

The database must ensure that one organization cannot access another organization's data.

Multi-tenant database design determines how tenant data is stored, isolated, queried, indexed, secured, and maintained.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What multi-tenancy means in database architecture.
* How tenant isolation works.
* The shared-database, schema-per-tenant, and database-per-tenant models.
* How to implement tenant-aware tables and relationships.
* How composite keys and foreign keys enforce tenant consistency.
* How PostgreSQL Row-Level Security (RLS) provides an additional isolation layer.
* How to handle indexes, migrations, backups, and tenant provisioning.
* How to implement multi-tenancy in Node.js applications.
* How to choose an appropriate multi-tenant architecture.

# 🗁 Understanding Multi-Tenancy

### 🖆 What Is a Tenant?

A tenant is an independently identifiable customer or organizational boundary inside a multi-tenant application.

Consider a project-management application serving three organizations:

```text
Project Management SaaS
│
├── Tenant A: Acme Corporation
│   ├── Users
│   ├── Projects
│   └── Tasks
│
├── Tenant B: Globex Corporation
│   ├── Users
│   ├── Projects
│   └── Tasks
│
└── Tenant C: Initech
    ├── Users
    ├── Projects
    └── Tasks
```

Each tenant uses the same application, but its data must remain isolated from the others.

### 🖆 Tenant Isolation

Tenant isolation means that one tenant cannot access, modify, or delete another tenant's protected data.

For example:

```text
Authenticated User
        │
        ▼
Tenant Identification
        │
        ▼
Authorization
        │
        ▼
Tenant-Scoped Database Query
        │
        ▼
Tenant-Owned Records
```

Tenant identification and authorization are separate concerns.

Knowing a tenant ID does not automatically mean the current user is authorized to access that tenant.

### 🖆 Multi-Tenancy vs Single-Tenancy

| Characteristic | Single-Tenant | Multi-Tenant |
| --- | --- | --- |
| Application deployment | Dedicated or isolated | Shared application |
| Data ownership | One customer | Multiple customers |
| Infrastructure | Often dedicated | Often shared |
| Resource utilization | Can be lower | Can be more efficient |
| Data isolation | Infrastructure or application boundary | Requires tenant-aware isolation |
| Maintenance | May be repeated per customer | Often centralized |
| Customization | Easier to isolate | Requires shared-platform design |

Multi-tenancy can reduce infrastructure costs and simplify operations, but it introduces additional security and data-modeling responsibilities.

# 🗁 Multi-Tenant Database Architecture

There are three widely used database isolation strategies.

### 🖆 Shared Database and Shared Schema

All tenants use the same database and the same tables.

Each tenant-owned record contains a `tenant_id` column.

```text
Database
│
├── users
│   ├── tenant_id
│   ├── id
│   └── name
│
├── projects
│   ├── tenant_id
│   ├── id
│   └── name
│
└── tasks
    ├── tenant_id
    ├── id
    └── title
```

Example:

| tenant_id | id | name |
| ---: | ---: | --- |
| 1 | 101 | Acme Project |
| 2 | 102 | Globex Project |
| 3 | 103 | Initech Project |

**Advantages**

* Lower infrastructure cost.
* Simple tenant provisioning.
* Shared schema migrations.
* Efficient resource utilization.
* Easier centralized reporting.

**Disadvantages**

* Every tenant-owned query must enforce tenant scope.
* A missing tenant filter can expose another tenant's data.
* Large tenants can affect other tenants' performance.
* Tenant-specific customization can become complicated.

This model is common in SaaS applications.

### 🖆 Schema Per Tenant

Each tenant receives a separate database schema within the same database.

```text
PostgreSQL Database
│
├── tenant_acme
│   ├── users
│   ├── projects
│   └── tasks
│
├── tenant_globex
│   ├── users
│   ├── projects
│   └── tasks
│
└── tenant_initech
    ├── users
    ├── projects
    └── tasks
```

Each tenant has separate tables inside its schema.

**Advantages**

* Better logical separation.
* Tenant-specific schema customization is possible.
* Queries can use tenant-specific schemas.
* Some tenant-level administration tasks become easier.

**Disadvantages**

* Migrations must be applied across many schemas.
* Schema provisioning and version tracking become more complex.
* Database-wide resource contention remains.
* Incorrect schema resolution can expose the wrong tenant's data.
* Cross-tenant reporting requires additional work.

This model can be useful when customers need stronger logical separation without separate database instances.

### 🖆 Database Per Tenant

Each tenant receives a separate database.

```text
Database Server
│
├── db_acme
│   ├── users
│   ├── projects
│   └── tasks
│
├── db_globex
│   ├── users
│   ├── projects
│   └── tasks
│
└── db_initech
    ├── users
    ├── projects
    └── tasks
```

**Advantages**

* Stronger database-level separation.
* Tenant-specific backup and restoration.
* Independent database maintenance.
* Easier resource isolation at the database-instance level.
* Greater flexibility for tenant-specific configuration.

**Disadvantages**

* Higher infrastructure and operational costs.
* More complex connection management.
* Database provisioning requires automation.
* Migrations must be coordinated across databases.
* Cross-tenant reporting becomes more difficult.

This model is useful when customers require dedicated database environments, independent recovery, or stronger operational isolation.

# 🗁 Comparing Multi-Tenant Strategies

### 🖆 Architecture Comparison

| Characteristic | Shared Schema | Schema Per Tenant | Database Per Tenant |
| --- | --- | --- | --- |
| Physical separation | Low | Logical | Higher |
| Logical separation | Application and database policies | Schema boundary | Database boundary |
| Infrastructure cost | Lower | Moderate | Higher |
| Migration complexity | Lower | High | High |
| Tenant provisioning | Simple | Moderate | More complex |
| Tenant-specific customization | Limited | Moderate | High |
| Cross-tenant reporting | Easy | More complex | More complex |
| Independent backup | Difficult at tenant level | Possible with selective tooling | Easier |

The strongest isolation is not automatically the best architecture.

Choose the model according to:

* Security requirements.
* Regulatory and contractual obligations.
* Number of tenants.
* Tenant size and workload.
* Operational budget.
* Backup and recovery requirements.
* Customization requirements.
* Expected application growth.

Hybrid architectures are also possible. For example, most customers may share a database while large enterprise customers receive dedicated databases.

# 🗁 Designing a Shared-Schema Database

The shared-schema model is a practical starting point for many SaaS applications.

### 🖆 Tenant Table

Create a table that represents each organization.

```sql
CREATE TABLE tenants (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Example data:

```sql
INSERT INTO tenants (name, slug)
VALUES
    ('Acme Corporation', 'acme'),
    ('Globex Corporation', 'globex'),
    ('Initech', 'initech');
```

The `slug` can identify a tenant in URLs or subdomains, but it must not be treated as proof of authorization.

### 🖆 Tenant-Aware Users Table

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_users_tenant_email
        UNIQUE (tenant_id, email),

    CONSTRAINT uq_users_tenant_id
        UNIQUE (tenant_id, id)
);
```

The unique constraint on `(tenant_id, email)` allows different tenants to use the same email address if the business rules permit it.

The additional unique constraint on `(tenant_id, id)` supports composite foreign keys that enforce tenant consistency.

### 🖆 Tenant-Aware Projects Table

```sql
CREATE TABLE projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(200) NOT NULL,
    description TEXT,

    created_by BIGINT,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT uq_projects_tenant_id
        UNIQUE (tenant_id, id),

    CONSTRAINT fk_projects_creator
        FOREIGN KEY (tenant_id, created_by)
        REFERENCES users (tenant_id, id)
);
```

This design ensures that a project creator belongs to the same tenant as the project.

### 🖆 Tenant-Aware Tasks Table

```sql
CREATE TABLE tasks (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL,
    project_id BIGINT NOT NULL,
    title VARCHAR(255) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT chk_tasks_status
        CHECK (
            status IN (
                'pending',
                'in_progress',
                'completed'
            )
        ),

    CONSTRAINT fk_tasks_project
        FOREIGN KEY (tenant_id, project_id)
        REFERENCES projects (tenant_id, id)
);
```

The composite foreign key prevents a task from referencing a project owned by a different tenant.

# 🗁 Enforcing Tenant Consistency

### 🖆 Why `tenant_id` Must Be Part of Relationships

Consider two tenants:

```text
Tenant A
    Project ID: 101

Tenant B
    Project ID: 102
```

A task belonging to Tenant A should never reference a project belonging to Tenant B.

A foreign key that checks only `project_id` verifies that the project exists, but does not necessarily verify that the task and project belong to the same tenant.

A composite foreign key solves this problem:

```sql
FOREIGN KEY (tenant_id, project_id)
REFERENCES projects (tenant_id, id)
```

The database validates both values together.

### 🖆 Example of an Invalid Relationship

Assume:

```text
tenant_id = 1
project_id = 102
```

But project `102` belongs to tenant `2`.

The insert fails because the composite reference does not match a project belonging to tenant `1`.

### 🖆 Tenant-Aware Unique Constraints

Business uniqueness often needs to be scoped to a tenant.

For example:

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    name VARCHAR(150) NOT NULL,

    CONSTRAINT uq_departments_tenant_name
        UNIQUE (tenant_id, name)
);
```

Now two tenants can each create a department named `Engineering`, while duplicate department names within the same tenant are rejected.

### 🖆 Tenant-Aware Indexes

Frequently queried tenant-owned tables should have indexes designed around tenant-scoped access patterns.

```sql
CREATE INDEX idx_projects_tenant_created
ON projects (tenant_id, created_at DESC);

CREATE INDEX idx_tasks_tenant_project
ON tasks (tenant_id, project_id);

CREATE INDEX idx_tasks_tenant_status
ON tasks (tenant_id, status);
```

The order of columns matters.

An index beginning with `tenant_id` is useful for queries that filter by tenant and then by another indexed column.

# 🗁 PostgreSQL Row-Level Security

Row-Level Security (RLS) allows PostgreSQL to control which rows a database role can access.

Instead of relying exclusively on application queries to add tenant filters, the database can enforce tenant-specific row visibility.

### 🖆 Enabling RLS

```sql
ALTER TABLE projects
ENABLE ROW LEVEL SECURITY;
```

Create a policy:

```sql
CREATE POLICY projects_tenant_policy
ON projects
USING (
    tenant_id =
    NULLIF(
        current_setting('app.current_tenant', TRUE),
        ''
    )::BIGINT
)
WITH CHECK (
    tenant_id =
    NULLIF(
        current_setting('app.current_tenant', TRUE),
        ''
    )::BIGINT
);
```

The policy has two important conditions:

* `USING` controls which existing rows can be selected, updated, or deleted.
* `WITH CHECK` controls which new or updated row values are permitted.

If the tenant setting is absent or empty, the expression evaluates to `NULL`, which does not satisfy the policy condition.

### 🖆 Applying Tenant Context

Set the tenant context inside a transaction:

```sql
BEGIN;

SELECT set_config(
    'app.current_tenant',
    '1',
    TRUE
);

SELECT *
FROM projects;

COMMIT;
```

The third argument of `set_config` is `TRUE`, meaning the setting is transaction-local.

The transaction-local setting is automatically reverted when the transaction ends.

### 🖆 RLS and Table Ownership

Table owners normally bypass RLS unless row-level security is forced.

A database superuser and roles with the `BYPASSRLS` attribute also bypass normal RLS enforcement.

For stronger enforcement:

```sql
ALTER TABLE projects FORCE ROW LEVEL SECURITY;
```

Use a dedicated application database role that does not own tenant tables and does not have `BYPASSRLS`.

### 🖆 Applying RLS to Every Tenant-Owned Table

RLS must be configured for every table that contains tenant-protected data.

For example:

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE projects ENABLE ROW LEVEL SECURITY;
ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;
```

Each table needs an appropriate tenant policy.

Do not assume protecting the parent table automatically protects related child tables.

### 🖆 RLS Is Not Authentication

A setting such as:

```sql
SET LOCAL app.current_tenant = '1';
```

does not independently prove that the connected user is authorized for tenant `1`.

If an application role can freely choose any tenant setting, a compromised application path may choose another tenant.

The application must authenticate users and authorize tenant membership before setting the database context.

For stronger isolation, consider separate database roles, restricted connection capabilities, carefully designed database functions, or separate databases according to the threat model.

# 🗁 Tenant Context in Node.js

A multi-tenant application must consistently establish tenant context for every database operation.

### 🖆 Tenant Resolution

A tenant may be identified through:

* A verified session.
* An authenticated token claim.
* A tenant-specific subdomain.
* A user-to-organization membership record.

Never trust an arbitrary request parameter as sufficient authorization.

Example:

```javascript
async function resolveTenant(userId, tenantSlug) {
    const result = await pool.query(
        `
        SELECT t.id, t.slug
        FROM tenants AS t
        JOIN tenant_memberships AS tm
            ON tm.tenant_id = t.id
        WHERE tm.user_id = $1
          AND t.slug = $2
          AND tm.status = 'active'
        `,
        [userId, tenantSlug]
    );

    return result.rows[0] ?? null;
}
```

This assumes a membership table:

```sql
CREATE TABLE tenant_memberships (
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    user_id BIGINT NOT NULL REFERENCES users(id),
    status VARCHAR(30) NOT NULL DEFAULT 'active',

    PRIMARY KEY (tenant_id, user_id)
);
```

For this example, `users` must have globally unique IDs and the membership table must also enforce that the user belongs to the referenced tenant if user IDs are not globally tenant-scoped. A tenant-aware composite foreign key is another appropriate design.

### 🖆 Transaction-Scoped Tenant Context

```javascript
async function withTenant(tenantId, callback) {
    const client = await pool.connect();

    try {
        await client.query("BEGIN");

        await client.query(
            `
            SELECT set_config(
                'app.current_tenant',
                $1,
                TRUE
            )
            `,
            [String(tenantId)]
        );

        const result = await callback(client);

        await client.query("COMMIT");

        return result;
    } catch (error) {
        await client.query("ROLLBACK");
        throw error;
    } finally {
        client.release();
    }
}
```

Usage:

```javascript
const projects = await withTenant(
    authorizedTenant.id,
    async (client) => {
        const result = await client.query(
            `
            SELECT id, name, created_at
            FROM projects
            ORDER BY created_at DESC
            `
        );

        return result.rows;
    }
);
```

The tenant setting is local to the transaction, which is important when database connections are reused through a pool.

Do not set tenant context once on a pooled connection and assume it remains correct for the next request.

### 🖆 Important Implementation Detail

Every database operation that depends on tenant context must use the transaction's client.

Do not accidentally call the global pool inside the callback:

```javascript
// Incorrect inside withTenant:
await pool.query("SELECT * FROM projects");
```

Use the provided transaction client:

```javascript
// Correct:
await client.query("SELECT * FROM projects");
```

Otherwise, the query may execute on another connection without the expected transaction-local context.

# 🗁 Tenant-Aware Application Design

### 🖆 Tenant Membership

Some users belong to more than one tenant.

A global user identity with tenant membership can be modeled separately:

```sql
CREATE TABLE app_users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE tenant_memberships (
    tenant_id BIGINT NOT NULL REFERENCES tenants(id),
    user_id BIGINT NOT NULL REFERENCES app_users(id),

    role VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'active',

    PRIMARY KEY (tenant_id, user_id)
);
```

This model distinguishes a global user identity from the user's membership in an organization.

A user may be:

```text
User: Alex
│
├── Tenant A: Administrator
├── Tenant B: Editor
└── Tenant C: Viewer
```

Authorization must consider the active tenant and the user's role within that tenant.

### 🖆 Tenant-Scoped API Design

An API might expose:

```text
GET    /api/tenants/:tenantId/projects
POST   /api/tenants/:tenantId/projects
GET    /api/tenants/:tenantId/projects/:projectId
PATCH  /api/tenants/:tenantId/projects/:projectId
DELETE /api/tenants/:tenantId/projects/:projectId
```

The tenant identifier in the URL is only a requested scope.

The server must verify membership and permissions before accessing the database.

For example, a user who belongs to Tenant A must not access Tenant B by changing the URL.

### 🖆 Tenant-Scoped Queries

A query should include the tenant context explicitly when RLS is not the only enforcement layer:

```sql
SELECT *
FROM projects
WHERE tenant_id = $1
  AND id = $2;
```

Even when RLS is enabled, explicit tenant predicates can improve clarity and help the query planner use suitable indexes.

### 🖆 Tenant-Aware Cache Keys

Application caches must also preserve tenant boundaries.

Avoid:

```text
projects:all
```

Prefer:

```text
tenant:1:projects:all
tenant:2:projects:all
```

For individual records:

```text
tenant:1:project:101
tenant:2:project:101
```

This prevents records from different tenants from accidentally sharing the same cache entry.

The same principle applies to background-job payloads, object-storage paths, search indexes, and generated reports.

# 🗁 Schema Per Tenant Implementation

### 🖆 Creating a Tenant Schema

```sql
CREATE SCHEMA tenant_acme;
```

Create tables inside that schema:

```sql
CREATE TABLE tenant_acme.projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Another tenant receives a separate schema:

```sql
CREATE SCHEMA tenant_globex;

CREATE TABLE tenant_globex.projects (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Schema Resolution

PostgreSQL uses `search_path` to resolve unqualified object names.

For example:

```sql
SET LOCAL search_path TO tenant_acme, public;
```

Then:

```sql
SELECT *
FROM projects;
```

PostgreSQL resolves the table using the configured search path.

Use transaction-local settings and ensure that the tenant schema name comes from a trusted mapping.

Schema identifiers cannot be safely supplied as ordinary SQL value parameters. When dynamically constructing SQL identifiers, use a trusted identifier-quoting mechanism and strict allowlisting.

### 🖆 Migration Management

Schema-per-tenant architecture requires migration tracking.

A tenant registry might store:

```sql
CREATE TABLE tenant_registry (
    tenant_id BIGINT PRIMARY KEY REFERENCES tenants(id),
    schema_name VARCHAR(100) NOT NULL UNIQUE,
    schema_version INTEGER NOT NULL DEFAULT 0,
    provisioned_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A migration system can track the schema version for each tenant.

Important operational requirements include:

* Provisioning new schemas.
* Applying migrations safely.
* Retrying failed migrations.
* Tracking schema versions.
* Detecting tenants with outdated schemas.
* Avoiding inconsistent application versions across tenants.

# 🗁 Database Per Tenant Implementation

### 🖆 Tenant Database Registry

A central database can store tenant connection metadata.

```sql
CREATE TABLE tenant_database_registry (
    tenant_id BIGINT PRIMARY KEY REFERENCES tenants(id),
    database_name VARCHAR(150) NOT NULL UNIQUE,
    connection_reference VARCHAR(255) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'active'
);
```

The `connection_reference` should identify a securely managed secret or connection configuration. It should not contain an exposed database password.

### 🖆 Connection Management

The application resolves the tenant's database configuration and connects to the appropriate database.

A connection manager should consider:

* Connection pooling per tenant.
* Maximum total connections.
* Idle connection cleanup.
* Database provisioning.
* Secret rotation.
* Connection health.
* Tenant suspension.
* Database migration state.

Creating an unlimited connection pool for every tenant can exhaust database server connection limits.

Use bounded pools and centralized connection management.

# 🗁 Tenant Provisioning and Lifecycle

### 🖆 Tenant Creation Workflow

A tenant provisioning process may involve:

```text
Create Tenant
      │
      ▼
Create Tenant Configuration
      │
      ▼
Provision Database or Schema
      │
      ▼
Apply Migrations
      │
      ▼
Create Initial Administrator
      │
      ▼
Initialize Tenant Settings
      │
      ▼
Activate Tenant
```

The workflow should be repeatable and recoverable.

If provisioning fails halfway through, the system should be able to resume or clean up incomplete resources.

### 🖆 Tenant Suspension

A suspended tenant may retain its data while losing access to application functionality.

Possible controls include:

* Tenant status.
* Login restrictions.
* API access restrictions.
* Background-job restrictions.
* Billing restrictions.
* Administrative access policies.

Suspension should not automatically imply permanent deletion.

### 🖆 Tenant Deletion

Tenant deletion requires a clearly defined lifecycle.

Possible stages:

* Mark tenant as pending deletion.
* Disable new access.
* Apply a retention period.
* Remove or anonymize eligible data.
* Delete tenant-specific infrastructure when applicable.
* Record the deletion operation.

A tenant may own data across relational tables, object storage, caches, search indexes, logs, and external services. A complete deletion workflow must account for all of them.

# 🗁 Performance and Scalability

### 🖆 Tenant Data Distribution

A shared database can have tenants with significantly different workloads.

For example:

```text
Tenant A: 100 users
Tenant B: 500 users
Tenant C: 100,000 users
```

The largest tenant may dominate database resources.

Potential strategies include:

* Tenant-aware indexing.
* Query optimization.
* Workload limits.
* Connection pooling.
* Partitioning.
* Read replicas.
* Moving large tenants to dedicated databases.

### 🖆 Partitioning by Tenant

PostgreSQL table partitioning can help organize large tenant-aware datasets.

For example, a task table can be partitioned by tenant identifier:

```sql
CREATE TABLE task_events (
    tenant_id BIGINT NOT NULL,
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    event_type VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
) PARTITION BY LIST (tenant_id);
```

Create partitions:

```sql
CREATE TABLE task_events_tenant_1
PARTITION OF task_events
FOR VALUES IN (1);

CREATE TABLE task_events_tenant_2
PARTITION OF task_events
FOR VALUES IN (2);
```

Partitioning is useful only when it addresses a measurable workload or operational requirement.

Creating one partition for every small tenant can introduce substantial maintenance overhead.

PostgreSQL partitioning also has uniqueness requirements: a unique or primary-key constraint on a partitioned table generally needs to include all partition-key columns.

### 🖆 Noisy Neighbor Problem

A noisy neighbor is a tenant whose workload negatively affects other tenants sharing the same infrastructure.

Examples:

* Large report generation.
* Heavy background processing.
* Expensive database queries.
* Excessive API requests.
* Large file uploads.

Mitigation strategies include:

* Per-tenant rate limits.
* Query timeouts.
* Background-job concurrency limits.
* Workload prioritization.
* Tenant-level monitoring.
* Dedicated infrastructure for exceptionally large tenants.

# 🗁 Backup and Recovery Strategies

### 🖆 Shared Database Backup

A shared database backup normally contains data belonging to all tenants.

Restoring one tenant independently can be difficult.

A tenant-specific recovery process may require:

* Restoring a full backup into an isolated environment.
* Extracting the tenant's records.
* Preserving related foreign-key dependencies.
* Restoring associated files and external resources.
* Validating the recovered tenant data.
* Importing the data safely into production.

### 🖆 Schema-Per-Tenant Backup

Separate schemas can make selective export and restoration easier, although dependencies across schemas must be considered.

### 🖆 Database-Per-Tenant Backup

Each tenant database can have an independent backup and recovery schedule.

This provides operational flexibility but increases backup-management overhead.

### 🖆 Recovery Requirements

Define recovery objectives:

* **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.
* **RTO (Recovery Time Objective):** Maximum acceptable time to restore service.

A backup strategy should be tested through actual restoration exercises, not merely validated by the presence of backup files.

# 🗁 Security Best Practices

### 🖆 Tenant Isolation

* Identify tenants from authenticated and authorized context.
* Never trust an arbitrary client-supplied tenant ID.
* Enforce tenant scope in every data-access path.
* Use composite foreign keys for tenant-aware relationships.
* Consider PostgreSQL RLS as defense in depth.
* Test for cross-tenant data access.

### 🖆 Database Permissions

* Use dedicated application database roles.
* Avoid using superuser connections in application code.
* Avoid table-owner roles for normal tenant-facing operations.
* Restrict `BYPASSRLS`.
* Separate administrative and application privileges.
* Control access to database schemas and objects.

### 🖆 Operational Security

* Keep database credentials in a secret manager.
* Encrypt database connections.
* Protect tenant backup files.
* Include tenant scope in logs and monitoring.
* Prevent cross-tenant leakage in caches and background jobs.
* Audit privileged tenant-switching operations.

### 🖆 Testing Tenant Isolation

Test scenarios should include:

* Tenant A cannot read Tenant B's records.
* Tenant A cannot update Tenant B's records.
* Tenant A cannot delete Tenant B's records.
* A task cannot reference another tenant's project.
* An unauthorized user cannot switch tenants.
* RLS blocks queries when tenant context is absent.
* Background jobs use the correct tenant context.
* Cache keys do not collide across tenants.

# 🗁 Common Design Mistakes

### 🖆 Missing Tenant Filters

**Problem:** A query retrieves records from every tenant.

**Solution:** Centralize tenant-aware data access and consider RLS.

### 🖆 Trusting Client-Supplied Tenant IDs

**Problem:** A user changes the tenant ID in an API request.

**Solution:** Resolve tenant membership from authenticated identity and enforce authorization.

### 🖆 Inconsistent Foreign Keys

**Problem:** A task belonging to one tenant references another tenant's project.

**Solution:** Use composite tenant-aware foreign keys.

### 🖆 Incomplete RLS Policies

**Problem:** Some tables have RLS while others remain unprotected.

**Solution:** Inventory every tenant-owned table and verify its policies.

### 🖆 Unsafe Connection Pooling

**Problem:** Tenant context leaks between requests using pooled connections.

**Solution:** Use transaction-local settings and keep tenant operations on the same transaction client.

### 🖆 Uncontrolled Schema Growth

**Problem:** Thousands of schemas make migrations and administration difficult.

**Solution:** Evaluate tenant count and migration tooling before selecting schema-per-tenant architecture.

### 🖆 Incomplete Tenant Deletion

**Problem:** Database records are removed while files, cache entries, or search documents remain.

**Solution:** Build a complete tenant lifecycle workflow covering every storage system.

# 🗁 Best Practices

* Choose the tenant isolation model according to security, operational, and business requirements.
* Use `tenant_id` consistently in shared-schema designs.
* Apply tenant-aware composite foreign keys.
* Scope unique constraints to tenants when appropriate.
* Build indexes around actual tenant query patterns.
* Centralize tenant resolution and authorization.
* Use PostgreSQL RLS as an additional database-level control where appropriate.
* Set transaction-local tenant context when using pooled connections.
* Treat tenant IDs as identifiers, not authorization credentials.
* Include tenant context in caches, background jobs, logs, and object-storage organization.
* Automate tenant provisioning and migration management.
* Define independent backup and recovery requirements.
* Monitor tenant-specific workload and resource consumption.
* Test cross-tenant access systematically.
* Plan for large tenants that may eventually require dedicated infrastructure.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a SaaS Database

Design a shared-schema database for a project-management application.

Include:

* `tenants`
* `app_users`
* `tenant_memberships`
* `projects`
* `tasks`
* `comments`

Requirements:

* Support users belonging to multiple tenants.
* Support tenant-specific roles.
* Ensure tasks reference projects within the same tenant.
* Ensure tenant-scoped uniqueness where required.
* Add appropriate indexes.

### 🖆 Exercise: Implement PostgreSQL RLS

Enable RLS on `projects` and `tasks`.

Create policies that:

* Restrict reads to the current tenant.
* Restrict inserts to the current tenant.
* Restrict updates to the current tenant.
* Restrict deletes to the current tenant.

Test the policies using different tenant contexts.

### 🖆 Exercise: Build Tenant Middleware

Create Node.js middleware that:

* Identifies the authenticated user.
* Resolves the requested tenant.
* Verifies membership.
* Loads the user's tenant-specific role.
* Passes the authorized tenant context to the application layer.

### 🖆 Exercise: Compare Isolation Strategies

Design the same SaaS system using:

* Shared database and schema.
* Schema per tenant.
* Database per tenant.

Compare infrastructure cost, migrations, backups, security, and scalability.

### 🖆 Exercise: Test Cross-Tenant Isolation

Create two tenants and populate both with users, projects, and tasks.

Write automated tests that attempt to access another tenant's records through:

* Direct SQL queries.
* API endpoints.
* Background jobs.
* Cache lookups.

Verify that unauthorized access is rejected.

# 🗁 Knowledge Check

### 🖆 Questions

* What is a tenant in a multi-tenant application?
* What are the three common database isolation models?
* Why is a `tenant_id` column important in a shared-schema design?
* Why should tenant-aware relationships use composite foreign keys?
* What is PostgreSQL Row-Level Security?
* What is the difference between `USING` and `WITH CHECK` in an RLS policy?
* Why should tenant context be transaction-local?
* Why is a tenant ID not an authorization mechanism?
* What is the noisy neighbor problem?
* When might database-per-tenant be preferable?
* Why are tenant-aware cache keys necessary?
* What do RPO and RTO represent?

### 🖆 Answers

* A tenant is an independently identifiable customer or organizational boundary within a shared application.
* Shared database and schema, schema per tenant, and database per tenant.
* It identifies which tenant owns each tenant-specific record.
* They ensure related records belong to the same tenant.
* RLS is a PostgreSQL feature that restricts which rows database roles can access or modify.
* `USING` controls visibility and eligibility of existing rows; `WITH CHECK` validates inserted or updated rows.
* It prevents tenant context from persisting across reused pooled connections.
* A client can manipulate an identifier; authorization must establish actual tenant membership and permissions.
* It occurs when one tenant consumes excessive shared resources and degrades service for others.
* It may be preferable when customers require stronger database isolation, independent recovery, or dedicated configuration.
* They prevent cached records from different tenants from sharing the same cache entry.
* RPO defines acceptable data loss; RTO defines acceptable recovery time.

# 🗁 Key Takeaways

* Multi-tenancy allows one application to serve multiple independent customers or organizations.
* Tenant isolation is a central database security requirement.
* Shared-schema architecture is efficient but requires consistent tenant-aware queries and constraints.
* Schema-per-tenant offers logical separation with more migration complexity.
* Database-per-tenant provides stronger operational isolation at higher cost.
* Composite foreign keys help prevent cross-tenant relationships.
* PostgreSQL RLS provides an additional database-level enforcement layer.
* Transaction-local tenant context is important when using connection pools.
* Tenant isolation must extend beyond database queries to caches, background jobs, files, and other services.
* Backup, recovery, provisioning, and tenant lifecycle management should be part of the architecture from the beginning.

# 🗁 Further Reading

* PostgreSQL Documentation — Row Security Policies: <https://www.postgresql.org/docs/current/ddl-rowsecurity.html>
* PostgreSQL Documentation — Constraints: <https://www.postgresql.org/docs/current/ddl-constraints.html>
* PostgreSQL Documentation — Schemas: <https://www.postgresql.org/docs/current/ddl-schemas.html>
* PostgreSQL Documentation — Table Partitioning: <https://www.postgresql.org/docs/current/ddl-partitioning.html>
* PostgreSQL Documentation — Connection Pooling Concepts: <https://www.postgresql.org/docs/current/runtime-config-connection.html>
* AWS SaaS Architecture Fundamentals: <https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/saas-lens.html>
