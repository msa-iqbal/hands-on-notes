# Database Migrations

Database migrations are version-controlled changes to a database schema and, when appropriate, its data.

They provide a structured way to evolve a database as an application changes.

For example, an application initially has a `users` table:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Later, the application needs an email address.

A migration adds the new column:

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(255);
```

Instead of manually modifying the production database, the change is recorded in a migration file.

The migration system tracks which changes have already been applied.

# 🗁 Why Database Migrations Are Important

Database migrations make schema changes predictable, repeatable, and manageable across development environments.

They help teams:

* Track database schema history.
* Apply changes consistently.
* Reproduce database structures across environments.
* Collaborate on schema changes.
* Deploy database updates alongside application releases.
* Review and audit database modifications.
* Manage data transformations.
* Reduce manual database administration.

Without migrations, different environments can gradually develop different database structures.

For example:

```text
Development Database
    |
    +── users.email exists
    +── orders.status exists
    +── products.stock exists

Testing Database
    |
    +── users.email missing
    +── orders.status exists
    +── products.stock exists

Production Database
    |
    +── users.email exists
    +── orders.status missing
    +── products.stock exists
```

This inconsistency can cause application failures.

Migrations help maintain a consistent schema history.

# 🗁 How Database Migrations Work

A migration system typically follows this workflow:

```text
Create Migration File
        |
        v
Write Schema Changes
        |
        v
Review Migration
        |
        v
Execute Migration
        |
        v
Update Migration History
        |
        v
Database Schema Updated
```

A migration file contains database operations such as:

* Creating tables.
* Adding columns.
* Removing columns.
* Modifying constraints.
* Creating indexes.
* Renaming database objects.
* Transforming existing data.

The migration tool records which migrations have been applied.

# 🗁 Migration Files

Migration files describe individual database changes.

A migration filename commonly contains a timestamp or sequence number.

Example:

```text
database/
└── migrations/
    ├── 20261122090000-create-users.ts
    ├── 20261122091500-add-email-to-users.ts
    ├── 20261122093000-create-products.ts
    └── 20261122100000-create-orders.ts
```

The timestamp helps determine migration execution order.

A migration should represent one logical database change.

This makes the schema history easier to understand and maintain.

# 🗁 Migration History Table

Migration tools usually maintain a database table containing migration execution history.

For example:

```sql
CREATE TABLE migrations (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    executed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

A simplified example of its contents:

| id | name | executed_at |
| --- | --- | --- |
| 1 | create-users | 2026-11-22 |
| 2 | add-email-to-users | 2026-11-22 |
| 3 | create-products | 2026-11-22 |

The migration runner checks this history before applying new migrations.

Already-applied migrations are normally skipped.

The actual tracking schema depends on the migration tool.

# 🗁 Up and Down Migrations

Many migration systems support two directions.

* **Up migration:** Applies a database change.
* **Down migration:** Attempts to reverse a database change.

Example:

```typescript
export async function up(knex) {
  await knex.schema.alterTable("users", (table) => {
    table.string("email", 255);
  });
}

export async function down(knex) {
  await knex.schema.alterTable("users", (table) => {
    table.dropColumn("email");
  });
}
```

The `up` function adds an email column.

The `down` function removes it.

A down migration is not always a true restoration of the original state.

For example, if users have entered email addresses after the column was created, dropping the column destroys that data.

Some migrations are therefore effectively irreversible.

# 🗁 Migration Strategies

Different projects use different migration strategies depending on their database, application architecture, and deployment requirements.

# 🗁 Sequential Migrations

Sequential migrations apply schema changes in a specific order.

Example:

```text
001-create-users
002-add-email
003-create-products
004-create-orders
```

The migration runner executes them in sequence.

This approach is straightforward and works well for most applications.

# 🗁 Timestamp-Based Migrations

Timestamp-based migrations use creation timestamps to establish ordering.

Example:

```text
20261122090000-create-users
20261122091500-add-email
20261122093000-create-products
```

This approach reduces naming collisions when multiple developers create migrations.

Migration tools commonly use timestamps in this format.

# 🗁 Schema Migrations and Data Migrations

There are two important categories of database migration.

**Schema migrations** modify the database structure.

Examples:

* Create a table.
* Add a column.
* Create an index.
* Add a foreign key.
* Change a column constraint.

**Data migrations** modify existing records.

Examples:

* Populate a new column.
* Convert stored values.
* Normalize existing records.
* Move data between tables.
* Replace legacy status values.

Example schema migration:

```sql
ALTER TABLE users
ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT TRUE;
```

Example data migration:

```sql
UPDATE users
SET is_active = FALSE
WHERE status = 'disabled';
```

Schema and data migrations can be combined, but large data transformations often deserve separate execution plans.

# 🗁 Creating a Migration with Knex.js

Knex.js is a SQL query builder that also provides migration management.

Install the dependencies:

```bash
npm install knex pg
```

Initialize Knex:

```bash
npx knex init
```

This creates a configuration file.

Example `knexfile.js`:

```javascript
export default {
  development: {
    client: "pg",
    connection: process.env.DATABASE_URL,
    migrations: {
      directory: "./database/migrations",
      tableName: "knex_migrations",
    },
  },
};
```

Create a migration:

```bash
npx knex migrate:make create_users
```

Example migration:

```javascript
export async function up(knex) {
  await knex.schema.createTable("users", (table) => {
    table.bigIncrements("id").primary();
    table.string("name", 100).notNullable();
    table.string("email", 255).notNullable().unique();
    table.timestamps(true, true);
  });
}

export async function down(knex) {
  await knex.schema.dropTableIfExists("users");
}
```

The migration creates a users table with:

* An auto-incrementing primary key.
* A required name.
* A unique email address.
* Creation and update timestamps.

Run migrations:

```bash
npx knex migrate:latest
```

Check migration status:

```bash
npx knex migrate:status
```

Roll back the latest migration batch:

```bash
npx knex migrate:rollback
```

Create a new migration rather than editing a migration that has already been applied to shared or production environments.

# 🗁 Knex Migration Commands

| Command | Purpose |
| --- | --- |
| `knex init` | Creates a configuration file |
| `knex migrate:make name` | Creates a migration |
| `knex migrate:latest` | Runs pending migrations |
| `knex migrate:up` | Runs the next pending migration |
| `knex migrate:down` | Reverts the latest migration |
| `knex migrate:rollback` | Rolls back the latest migration batch |
| `knex migrate:status` | Displays migration status |

Exact options can vary by Knex version and configuration.

# 🗁 Database Migrations with Prisma

Prisma provides schema-driven database migrations.

Install Prisma:

```bash
npm install prisma --save-dev
npm install @prisma/client

npx prisma init
```

Define a model in `schema.prisma`:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
}
```

Create and apply a development migration:

```bash
npx prisma migrate dev --name create_users
```

This command creates a migration based on the Prisma schema and applies it to the development database.

Apply existing migrations in production:

```bash
npx prisma migrate deploy
```

Other useful commands:

```bash
npx prisma migrate status
npx prisma migrate dev
npx prisma migrate reset
```

`migrate reset` resets the development database and reapplies migrations. It is destructive and should not be used against production data.

# 🗁 Prisma Migration Workflow

A typical Prisma workflow:

```text
Update schema.prisma
        |
        v
Create Development Migration
        |
        v
Review Generated SQL
        |
        v
Commit Schema and Migration
        |
        v
Deploy Application
        |
        v
Run prisma migrate deploy
```

The Prisma schema describes the intended database structure, while migration files record the SQL changes required to reach it.

# 🗁 Database Migrations with TypeORM

TypeORM supports migration files for database schema changes.

A typical project can generate a migration from entity metadata.

Example entity:

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
} from "typeorm";

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 100 })
  name: string;

  @Column({ unique: true })
  email: string;
}
```

Generate a migration using the configured TypeORM CLI:

```bash
npx typeorm migration:generate \
  ./src/database/migrations/CreateUsers \
  -d ./src/database/data-source.ts
```

Run migrations:

```bash
npx typeorm migration:run \
  -d ./src/database/data-source.ts
```

Revert the most recently executed migration:

```bash
npx typeorm migration:revert \
  -d ./src/database/data-source.ts
```

TypeORM migration commands depend on the project's TypeScript execution setup and CLI configuration.

# 🗁 Raw SQL Migrations

Migration tools do not require developers to use a schema builder.

Raw SQL migrations provide direct control over database-specific features.

Example:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Add an index:

```sql
CREATE INDEX idx_users_email
ON users (email);
```

Add a foreign key:

```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_users
FOREIGN KEY (user_id)
REFERENCES users(id);
```

Raw SQL is useful when working with:

* Advanced indexes.
* Database-specific constraints.
* Extensions.
* Triggers.
* Stored procedures.
* Specialized data transformations.
* Features not supported by an ORM or query builder.

# 🗁 Modifying Existing Tables

Database migrations frequently modify existing tables.

Add a column:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(30);
```

Rename a column:

```sql
ALTER TABLE users
RENAME COLUMN phone TO phone_number;
```

Change a column type:

```sql
ALTER TABLE users
ALTER COLUMN phone_number TYPE VARCHAR(50);
```

Add a constraint:

```sql
ALTER TABLE users
ADD CONSTRAINT users_email_unique
UNIQUE (email);
```

Remove a column:

```sql
ALTER TABLE users
DROP COLUMN phone_number;
```

Schema changes should be reviewed carefully because they may affect existing application code and stored data.

# 🗁 Adding Columns Safely

Adding a column to a large production table requires considering existing rows and application compatibility.

For example:

```sql
ALTER TABLE users
ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active';
```

The database must ensure existing rows satisfy the new constraint.

For a large table or a high-traffic application, a safer deployment may separate the change into stages:

**Stage A: Add a nullable column.**

```sql
ALTER TABLE users
ADD COLUMN status VARCHAR(20);
```

**Stage B: Deploy application code that understands the new column.**

**Stage C: Backfill existing rows in manageable batches.**

```sql
UPDATE users
SET status = 'active'
WHERE status IS NULL;
```

**Stage D: Add the required constraint.**

```sql
ALTER TABLE users
ALTER COLUMN status SET NOT NULL;
```

The exact strategy depends on table size, database version, lock behavior, and application compatibility.

For very large tables, avoid a single massive update when it could create excessive locking, transaction logs, or replication lag.

# 🗁 Renaming Columns Safely

Renaming a database column can break application versions that still reference the old name.

A safer approach is an expand-and-contract migration.

Suppose the existing column is:

```text
users.full_name
```

The application needs:

```text
users.display_name
```

A staged deployment can work as follows:

**Stage A: Add the new column.**

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

**Stage B: Update application code to read the new column and temporarily support both fields.**

**Stage C: Backfill existing records.**

```sql
UPDATE users
SET display_name = full_name
WHERE display_name IS NULL;
```

**Stage D: Deploy code that writes to the new column.**

**Stage E: Verify that all active application versions use the new column.**

**Stage F: Remove the old column in a later migration.**

```sql
ALTER TABLE users
DROP COLUMN full_name;
```

This approach reduces the risk of deploying an application version that expects a schema change that has not yet been applied.

# 🗁 Database Index Migrations

Indexes improve query performance but can increase storage usage and write overhead.

Example:

```sql
CREATE INDEX idx_orders_customer_id
ON orders (customer_id);
```

For PostgreSQL production systems, creating an index concurrently can reduce blocking of ordinary writes:

```sql
CREATE INDEX CONCURRENTLY idx_orders_status
ON orders (status);
```

However, PostgreSQL does not allow `CREATE INDEX CONCURRENTLY` inside a transaction block.

Some migration tools wrap migrations in transactions by default. The migration must be configured appropriately.

If concurrent index creation fails, PostgreSQL may leave an invalid index that needs to be removed before retrying:

```sql
DROP INDEX CONCURRENTLY IF EXISTS idx_orders_status;
```

Always inspect the database state before rerunning a failed migration.

# 🗁 Foreign Key Migrations

Foreign keys maintain relationships between tables.

Example:

```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_users
FOREIGN KEY (user_id)
REFERENCES users(id);
```

On a large PostgreSQL table, adding and validating a constraint can have operational implications.

A staged approach can use `NOT VALID`:

```sql
ALTER TABLE orders
ADD CONSTRAINT fk_orders_users
FOREIGN KEY (user_id)
REFERENCES users(id)
NOT VALID;
```

The constraint applies to new or modified rows, while existing rows have not yet been validated.

Validate existing rows separately:

```sql
ALTER TABLE orders
VALIDATE CONSTRAINT fk_orders_users;
```

This can reduce the impact of adding certain constraints to large tables.

# 🗁 Data Migrations

Data migrations transform existing records into a new format or structure.

Example:

A system previously stores user roles as text:

```text
admin
editor
customer
```

The application now needs numeric role identifiers.

A data migration might:

* Create a roles table.
* Insert role records.
* Add a `role_id` column.
* Populate `role_id` using existing role values.
* Update application code.
* Remove the old role column after verification.

Example:

```sql
UPDATE users
SET role_id = CASE role
    WHEN 'admin' THEN 1
    WHEN 'editor' THEN 2
    WHEN 'customer' THEN 3
END
WHERE role_id IS NULL;
```

Before performing a data migration, verify the mapping and ensure every existing value has a valid destination.

# 🗁 Large Data Migrations

Large data transformations should be planned separately from ordinary schema changes.

Consider updating ten million records.

A single large transaction may:

* Hold locks for a long time.
* Generate substantial write-ahead log volume.
* Increase replication lag.
* Increase storage pressure.
* Delay database maintenance.
* Make rollback expensive.

A batch-based approach processes a manageable number of rows at a time.

Example:

```sql
WITH batch AS (
    SELECT id
    FROM users
    WHERE status IS NULL
    ORDER BY id
    LIMIT 1000
)
UPDATE users
SET status = 'active'
WHERE id IN (
    SELECT id FROM batch
);
```

The application or migration worker can repeat the operation until no rows remain.

Batch jobs should be observable, restartable, and safe to execute more than once.

# 🗁 Transactional Migrations

Some database systems support transactional schema changes.

For example, PostgreSQL supports transactional execution of many DDL operations.

Example:

```sql
BEGIN;

CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE INDEX idx_products_name
ON products (name);

COMMIT;
```

If an operation fails before commit, the transaction can be rolled back.

However, not every database supports transactional DDL in the same way.

Even within PostgreSQL, some commands have restrictions. For example, `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block.

Migration tools may also wrap migrations in transactions automatically.

Understand the behavior of the target database and migration runner before relying on rollback.

# 🗁 Migration Rollbacks

A rollback reverses a previously applied migration when a suitable down migration exists.

Example:

Up migration:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(30);
```

Down migration:

```sql
ALTER TABLE users
DROP COLUMN phone;
```

Rollback is useful when a deployment introduces a schema problem.

However, a rollback is not always safe.

Consider a migration that deletes old records or transforms data destructively.

The original data may not be recoverable through a down migration.

For production systems, restoring from a verified backup or applying a forward corrective migration may be safer than attempting a destructive rollback.

# 🗁 Forward-Only Migrations

Some teams prefer forward-only migrations.

Instead of reverting an old migration, they create a new migration that corrects the previous change.

Example:

```text
001-create-users
002-add-phone
003-correct-phone-format
```

This approach preserves the historical sequence of changes.

It is useful when:

* Migrations have already been applied to production.
* Multiple environments have different deployment states.
* Reversing the change would destroy data.
* Application releases are difficult to roll back independently.

A forward migration should explicitly handle the state created by the previous migration.

# 🗁 Zero-Downtime Migrations

Zero-downtime migrations aim to keep an application available while its database schema changes.

They are particularly important for applications that deploy continuously or run multiple application instances.

A useful principle is:

**Expand → Migrate → Contract**

**Expand**

Add new schema structures without removing existing ones.

**Migrate**

Update application code and backfill existing data.

**Contract**

Remove obsolete schema structures after all active application versions stop using them.

Example:

```text
Existing Schema
      |
      v
Add New Column
      |
      v
Deploy Compatible Application
      |
      v
Backfill Existing Data
      |
      v
Switch Reads and Writes
      |
      v
Verify Compatibility
      |
      v
Remove Old Column
```

The expand-and-contract approach prevents old and new application instances from immediately conflicting with one another during a rolling deployment.

# 🗁 Migration Ordering and Dependencies

Migrations must execute in a valid order.

For example:

```text
Create Users Table
       |
       v
Create Orders Table
       |
       v
Add Orders Foreign Key
       |
       v
Create Order Index
```

An orders table cannot reference a users table that does not yet exist.

Migration dependencies should be represented through execution order rather than relying on developers to manually remember them.

Avoid modifying previously applied migrations to correct ordering problems.

Create a new migration that safely resolves the issue.

# 🗁 Migration Conflicts in Team Development

Multiple developers may create migrations simultaneously.

Example:

```text
Developer A:
    20261122090000-add-user-email

Developer B:
    20261122090000-add-user-phone
```

Timestamp collisions or conflicting schema changes can cause migration problems.

Good practices include:

* Use high-resolution timestamps or generated unique identifiers.
* Review migrations during code review.
* Keep migrations focused.
* Coordinate changes to shared tables.
* Rebase or regenerate conflicting migrations before they are applied to shared environments.
* Never rewrite production migration history casually.

Even migrations with different names can conflict if they make incompatible assumptions about the same table.

# 🗁 Migration Testing

Migrations should be tested before reaching production.

Important checks include:

* Fresh database migration.
* Upgrade from the previous production schema.
* Successful execution of all pending migrations.
* Data preservation.
* Constraint validation.
* Index creation.
* Rollback behavior where supported.
* Application compatibility with the new schema.
* Execution time on realistic data volumes.

A migration that succeeds on an empty development database may still fail against a production database containing millions of rows.

Test both fresh installations and upgrades from realistic existing schemas.

# 🗁 Production Migration Workflow

A production migration workflow commonly looks like this:

```text
Developer Creates Migration
          |
          v
Code Review
          |
          v
Automated Migration Tests
          |
          v
Staging Deployment
          |
          v
Production Readiness Review
          |
          v
Production Migration
          |
          v
Application Deployment
          |
          v
Monitoring and Verification
```

Depending on the schema change, the migration may need to run before or after application deployment.

For backward-compatible expand migrations, running the migration before deploying compatible application code is often appropriate.

For contract migrations, first verify that no running application version depends on the old schema.

# 🗁 Migration Security

Database migrations can modify or destroy critical data.

Use appropriate access controls.

Recommended practices:

* Store database credentials in secure environment configuration.
* Do not commit production passwords.
* Use a dedicated migration database role where practical.
* Grant only the permissions required for migration operations.
* Audit production schema changes.
* Protect migration execution in deployment pipelines.
* Restrict direct production database access.
* Review destructive SQL carefully.

Application database credentials and migration credentials do not always need identical privileges.

# 🗁 Migration Monitoring

Monitor migrations as operational deployment tasks.

Useful information includes:

* Migration name.
* Execution start time.
* Completion time.
* Success or failure.
* Rows processed.
* Lock wait duration.
* Database CPU and memory.
* Replication lag.
* Database connection usage.
* Long-running queries.

A failed migration should produce enough information to diagnose the issue without exposing sensitive database credentials or application secrets.

# 🗁 Common Migration Mistakes

* Manually changing production schemas without recording the change.
* Editing migrations that have already been applied.
* Removing columns before all application versions stop using them.
* Running large data updates in one unbounded transaction.
* Adding constraints without checking existing data.
* Creating indexes without considering lock behavior.
* Assuming every DDL operation is transactional.
* Running destructive rollback operations without a recovery plan.
* Executing migrations concurrently from multiple deployment instances.
* Testing only against empty databases.
* Ignoring migration duration and replication lag.
* Using application credentials with unnecessary schema privileges.

# 🗁 Best Practices

* Keep migrations in version control.
* Use descriptive migration names.
* Make each migration represent a logical change.
* Preserve previously applied migration history.
* Review generated SQL.
* Test migrations against realistic data.
* Separate large data transformations when appropriate.
* Use expand-and-contract for compatibility-sensitive changes.
* Understand database-specific DDL and locking behavior.
* Make long-running data migrations restartable.
* Use backups and recovery procedures for risky changes.
* Run production migrations through a controlled deployment process.
* Monitor execution and verify the resulting schema.
* Maintain compatibility between application versions and database schemas.

# 🗁 Key Takeaways

* Database migrations manage schema and data evolution.
* Migration files record database changes in version control.
* Migration history tracks which changes have been applied.
* Up migrations apply changes, while down migrations attempt to reverse them.
* Schema migrations and data migrations serve different purposes.
* Knex, Prisma, and TypeORM provide migration tooling for Node.js applications.
* Large data transformations require careful batching and monitoring.
* Transactional DDL behavior depends on the database and operation.
* Expand-and-contract migrations support safer rolling deployments.
* Production migrations require testing, review, access control, and recovery planning.

# 🗁 Practical Exercises

* Initialize Knex in a Node.js project.
* Create a users table through a migration.
* Add an email column through a separate migration.
* Add a unique constraint to the email column.
* Create a products table with an index.
* Create an orders table with a foreign key.
* Write a data migration that updates existing records.
* Implement up and down migrations.
* Practice migration status inspection.
* Roll back a development migration and reapply it.
* Initialize Prisma migrations in a sample project.
* Compare Knex and Prisma migration workflows.
* Test migrations against an existing database containing sample records.
* Implement a batched data migration.
* Design an expand-and-contract migration for renaming a column.
* Simulate a deployment where old and new application instances run simultaneously.
* Document a production migration and recovery plan.

# 🗁 Further Reading

* [PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
* [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [Knex.js Migrations](https://knexjs.org/guide/migrations.html)
* [Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate)
* [TypeORM Migrations](https://typeorm.io/migrations)
* [Martin Fowler — Evolutionary Database Design](https://martinfowler.com/articles/evodb.html)
