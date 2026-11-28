# Database Migrations

Database migrations are version-controlled changes that modify a database schema over time.

As an application evolves, its database structure must evolve with it. New features may require additional tables, columns, indexes, constraints, relationships, or changes to existing data.

Migrations provide a controlled and repeatable way to apply these changes across development, testing, staging, and production environments.

Instead of manually modifying database structures, developers define migration scripts that describe how the database should change.

### 🖆 What You Will Learn

* Understand database migration fundamentals.
* Learn why migrations are important.
* Understand migration files and version history.
* Create, apply, and roll back migrations.
* Manage schema changes safely.
* Work with Sequelize, Prisma, TypeORM, and Drizzle migrations.
* Understand migration strategies for production.
* Handle data migrations and backfills.
* Manage migration failures and conflicts.
* Apply migration best practices.

# 🗁 Migration Fundamentals

### 🖆 What Is a Database Migration?

A database migration is a controlled modification to a database schema or its data.

Examples include:

* Creating a table.
* Adding a column.
* Removing a column.
* Renaming a column.
* Changing a column's data type.
* Adding an index.
* Adding a foreign key.
* Modifying constraints.
* Transforming existing records.
* Splitting or merging tables.

A migration represents a specific database change that can be applied in a known sequence.

### 🖆 Why Are Migrations Necessary?

Consider an application that initially contains a users table:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

Later, the application needs email addresses.

A migration adds the new column:

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(150);
```

Later, email addresses become mandatory:

```sql
ALTER TABLE users
ALTER COLUMN email SET NOT NULL;
```

Each modification represents a separate schema change.

Without migrations, developers may manually execute SQL in different environments, making it difficult to determine which changes have been applied.

### 🖆 Problems Without Migrations

| Problem | Consequence |
| --- | --- |
| Manual schema changes | Environments become inconsistent |
| No change history | Difficult to identify previous modifications |
| Missing deployment steps | Application code may expect nonexistent columns |
| Uncontrolled SQL execution | Higher risk of accidental data loss |
| Difficult rollback | Recovery becomes complicated |
| Team coordination problems | Developers may use different schemas |

Migrations address these problems by making database changes explicit and repeatable.

### 🖆 Schema Migration vs Data Migration

These are related but different activities.

**Schema migration** changes the database structure.

Example:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(30);
```

**Data migration** transforms existing records.

Example:

```sql
UPDATE users
SET phone = ''
WHERE phone IS NULL;
```

A single migration may contain both schema and data operations.

For large datasets, data transformations often require a separate deployment process rather than one long-running schema migration.

# 🗁 Migration Architecture

### 🖆 How Migration Systems Work

Most migration frameworks maintain migration files and a database table that records which migrations have been executed.

```text
Application Repository
        |
        v
Migration Files
        |
        v
Migration Runner
        |
        v
Database
        |
        +----------------------+
        |                      |
        v                      v
Schema Changes          Migration History
                               |
                               v
                       Executed Migrations
```

The migration runner reads migration files and compares them with the database migration history.

It applies migrations that have not yet been recorded as executed.

### 🖆 Migration History Table

A migration framework usually creates an internal table.

Example:

```text
SequelizeMeta
-------------
name

20260101090000-create-users.js
20260102100000-add-email.js
20260103120000-create-posts.js
```

Other tools use different table names and metadata structures.

The history table helps the migration system determine which changes have already been applied.

### 🖆 Migration File Structure

A migration file commonly contains:

* A unique identifier.
* A descriptive name.
* An `up` operation.
* A `down` operation or equivalent rollback strategy.

Example:

```javascript
module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.createTable("users", {
      id: {
        type: Sequelize.INTEGER,
        primaryKey: true,
        autoIncrement: true
      },

      name: {
        type: Sequelize.STRING,
        allowNull: false
      }
    });
  },

  async down(queryInterface) {
    await queryInterface.dropTable("users");
  }
};
```

### 🖆 Migration Ordering

Migrations must execute in a predictable order.

Example:

```text
20260101090000-create-users.js
20260102100000-add-email.js
20260103120000-create-posts.js
20260104130000-add-user-foreign-key.js
```

The timestamp-based naming convention provides a natural ordering mechanism.

A migration that creates a table must generally run before a migration that references that table.

### 🖆 Migration Immutability

Once a migration has been applied in a shared environment, treat it as immutable.

Do not silently modify an already executed migration because:

* Other environments may have already applied the original version.
* Migration checksums or deployment assumptions may change.
* Replaying the migration may produce different results.
* Team members may have different database histories.

Create a new migration to correct or extend an existing schema change.

# 🗁 Types of Database Migrations

### 🖆 Schema Migrations

Schema migrations modify database structures.

Common operations:

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2) NOT NULL
);
```

Add a column:

```sql
ALTER TABLE products
ADD COLUMN description TEXT;
```

Add an index:

```sql
CREATE INDEX products_name_idx
ON products(name);
```

Add a foreign key:

```sql
ALTER TABLE products
ADD COLUMN category_id BIGINT;

ALTER TABLE products
ADD CONSTRAINT products_category_fk
FOREIGN KEY (category_id)
REFERENCES categories(id);
```

### 🖆 Data Migrations

Data migrations transform existing records.

Example:

```sql
UPDATE users
SET status = 'active'
WHERE status IS NULL;
```

Another example:

```sql
UPDATE users
SET full_name = CONCAT(first_name, ' ', last_name)
WHERE full_name IS NULL;
```

Data migrations require careful handling because they may affect large amounts of existing information.

### 🖆 Reference Data Migrations

Reference data migrations insert relatively stable application data.

Examples:

* User roles.
* Country codes.
* Permission definitions.
* System configuration.
* Product categories.

Example:

```sql
INSERT INTO roles (name)
VALUES
    ('admin'),
    ('manager'),
    ('user');
```

Use unique constraints and appropriate conflict-handling strategies when reference data may be seeded more than once.

### 🖆 Index Migrations

Indexes are frequently introduced to improve query performance.

```sql
CREATE INDEX users_email_idx
ON users(email);
```

For PostgreSQL, a concurrent index build can reduce write blocking:

```sql
CREATE INDEX CONCURRENTLY users_email_idx
ON users(email);
```

However, `CREATE INDEX CONCURRENTLY` cannot execute inside a normal transaction block.

Some migration frameworks wrap migrations in transactions by default. Configure the migration appropriately before using concurrent index creation.

### 🖆 Constraint Migrations

Constraints enforce data integrity.

Example:

```sql
ALTER TABLE products
ADD CONSTRAINT products_price_check
CHECK (price >= 0);
```

Before adding a constraint to an existing table, verify that existing records satisfy it.

# 🗁 Creating Migrations

### 🖆 Migration Naming Conventions

Migration names should describe the intended change.

Good examples:

```text
create-users-table
add-email-to-users
add-user-email-index
create-posts-table
add-post-author-foreign-key
remove-legacy-status-column
```

Avoid vague names:

```text
update-database
fix-table
change-schema
migration-1
```

A descriptive name makes the migration history easier to understand.

### 🖆 Creating a Migration with SQL

Suppose a project needs a new products table.

Migration SQL:

```sql
CREATE TABLE products (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Rollback SQL:

```sql
DROP TABLE products;
```

The rollback operation should reverse the intended change when doing so is safe.

### 🖆 Migration Transactions

Many databases support transactional DDL for common schema operations.

A migration can group operations into a transaction:

```sql
BEGIN;

CREATE TABLE categories (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE INDEX categories_name_idx
ON categories(name);

COMMIT;
```

If an operation fails before commit, PostgreSQL can roll back the transaction.

However, transactional DDL support varies by database and operation. Some operations, such as PostgreSQL concurrent index creation, cannot run inside a transaction block.

### 🖆 Migration Dependencies

Migration order matters when tables depend on one another.

Example:

```text
001-create-users
        |
        v
002-create-posts
        |
        v
003-add-post-user-foreign-key
```

A migration runner generally executes migrations sequentially according to its ordering rules.

Do not rely on arbitrary filesystem ordering or assume that two migration files can execute concurrently.

# 🗁 Running and Rolling Back Migrations

### 🖆 Apply Pending Migrations

Migration frameworks provide commands to apply unapplied migrations.

Examples:

```bash
# Sequelize
npx sequelize-cli db:migrate
```

```bash
# Prisma
npx prisma migrate deploy
```

```bash
# TypeORM
npx typeorm migration:run
```

```bash
# Drizzle
npx drizzle-kit migrate
```

Each framework maintains its own migration history and execution behavior.

### 🖆 Roll Back a Migration

Rollback reverses a previously applied migration.

Examples:

```bash
# Sequelize
npx sequelize-cli db:migrate:undo
```

```bash
# TypeORM
npx typeorm migration:revert
```

```bash
# Prisma
```

Prisma Migrate does not provide a standard automatic `down` migration command. Reversal generally requires a new forward migration that restores the desired schema state.

Drizzle similarly uses forward migrations rather than providing a general automatic down-migration workflow.

### 🖆 Migration Rollback Limitations

Not every migration is safely reversible.

Consider:

```sql
ALTER TABLE users
DROP COLUMN phone;
```

If the column contained important information, dropping it destroys that data.

A rollback such as:

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(30);
```

restores the column structure but cannot restore its previous values.

Therefore, schema rollback and data recovery are different concerns.

### 🖆 Forward Fixes

In production, creating a new migration that corrects an earlier change is often safer than attempting to reverse a destructive migration.

Example:

```text
001-create-users
002-add-phone
003-remove-phone
004-restore-phone-with-new-format
```

The history remains explicit and auditable.

# 🗁 Migration Workflow with Sequelize

### 🖆 Install Sequelize CLI

For a Sequelize v6 project:

```bash
npm install sequelize@^6
npm install --save-dev sequelize-cli
```

Install the database driver separately.

### 🖆 Initialize Migration Structure

```bash
npx sequelize-cli init
```

This creates directories such as:

```text
config/
models/
migrations/
seeders/
```

### 🖆 Generate a Migration

```bash
npx sequelize-cli migration:generate --name create-users
```

### 🖆 Define the Migration

```javascript
"use strict";

module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.createTable("users", {
      id: {
        type: Sequelize.INTEGER,
        primaryKey: true,
        autoIncrement: true,
        allowNull: false
      },

      name: {
        type: Sequelize.STRING(100),
        allowNull: false
      },

      email: {
        type: Sequelize.STRING(150),
        allowNull: false,
        unique: true
      },

      createdAt: {
        type: Sequelize.DATE,
        allowNull: false
      },

      updatedAt: {
        type: Sequelize.DATE,
        allowNull: false
      }
    });
  },

  async down(queryInterface) {
    await queryInterface.dropTable("users");
  }
};
```

### 🖆 Apply the Migration

```bash
npx sequelize-cli db:migrate
```

### 🖆 Undo the Latest Migration

```bash
npx sequelize-cli db:migrate:undo
```

### 🖆 Check Migration Status

Sequelize CLI provides migration execution commands and stores executed migration names in its metadata table.

For reliable environment inspection, check the migration history table and the CLI output.

### 🖆 Sequelize Migration Best Practices

* Use `queryInterface` for schema changes.
* Keep migrations separate from model definitions.
* Avoid relying on `sequelize.sync()` in production.
* Review generated SQL.
* Avoid destructive rollback operations when data must be preserved.
* Keep migration files in version control.

# 🗁 Migration Workflow with Prisma

### 🖆 Prisma Migration Fundamentals

Prisma uses a declarative schema file, usually `schema.prisma`, to describe database models.

Example:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
}
```

Prisma Migrate compares schema changes and generates SQL migration files.

### 🖆 Create a Development Migration

```bash
npx prisma migrate dev --name create-users
```

This command:

* Detects schema changes.
* Generates a migration.
* Applies pending migrations to the development database.
* Updates Prisma's migration history.

### 🖆 Apply Production Migrations

```bash
npx prisma migrate deploy
```

This applies pending migrations without creating new migration files from the current schema.

It is intended for deployment environments.

### 🖆 Generate Prisma Client

```bash
npx prisma generate
```

The generated client provides typed database operations based on the Prisma schema.

### 🖆 Inspect Migration History

```bash
npx prisma migrate status
```

### 🖆 Reset a Development Database

```bash
npx prisma migrate reset
```

This command resets the development database and replays migrations, normally followed by seed execution when configured.

It is destructive and should not be used against a production database.

### 🖆 Prisma Migration Best Practices

* Use `migrate dev` for development.
* Use `migrate deploy` for production.
* Commit migration directories to version control.
* Review generated SQL before deployment.
* Use a new migration to correct an applied migration.
* Avoid using development reset commands against important databases.
* Keep Prisma Client generation aligned with schema changes.

# 🗁 Migration Workflow with TypeORM

### 🖆 TypeORM Migration Fundamentals

TypeORM supports migration classes with `up()` and `down()` methods.

Example:

```typescript
import {
  MigrationInterface,
  QueryRunner
} from "typeorm";

export class CreateUsers1700000000000
  implements MigrationInterface {

  async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      CREATE TABLE users (
        id SERIAL PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        email VARCHAR(150) NOT NULL UNIQUE
      )
    `);
  }

  async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      DROP TABLE users
    `);
  }
}
```

### 🖆 Generate a Migration

A typical TypeORM CLI workflow can generate a migration based on entity differences:

```bash
npx typeorm migration:generate \
  src/migrations/CreateUsers \
  -d src/data-source.ts
```

The exact command and runtime loader depend on whether the project uses CommonJS, ESM, or TypeScript execution helpers.

### 🖆 Run Migrations

```bash
npx typeorm migration:run -d src/data-source.ts
```

### 🖆 Revert a Migration

```bash
npx typeorm migration:revert -d src/data-source.ts
```

### 🖆 Show Migration Status

```bash
npx typeorm migration:show -d src/data-source.ts
```

### 🖆 TypeORM Migration Best Practices

* Use `DataSource` configuration.
* Disable automatic schema synchronization in production.
* Review generated migrations.
* Keep entity definitions aligned with migrations.
* Use `QueryRunner` for controlled schema operations.
* Test both migration execution and rollback where rollback is supported.

# 🗁 Migration Workflow with Drizzle

### 🖆 Drizzle Migration Fundamentals

Drizzle uses TypeScript schema declarations and Drizzle Kit to manage schema migrations.

Example schema:

```typescript
import {
  pgTable,
  serial,
  varchar
} from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),

  name: varchar("name", {
    length: 100
  }).notNull(),

  email: varchar("email", {
    length: 150
  }).notNull().unique()
});
```

### 🖆 Configure Drizzle Kit

```typescript
import "dotenv/config";

import {
  defineConfig
} from "drizzle-kit";

export default defineConfig({
  dialect: "postgresql",
  schema: "./src/db/schema/**/*.ts",
  out: "./drizzle",

  dbCredentials: {
    url: process.env.DATABASE_URL!
  }
});
```

### 🖆 Generate a Migration

```bash
npx drizzle-kit generate
```

### 🖆 Apply Migrations

```bash
npx drizzle-kit migrate
```

### 🖆 Push Schema Changes

```bash
npx drizzle-kit push
```

`push` applies schema changes directly based on the current schema and database state. It is useful for development workflows, while generated and reviewed migrations are generally more suitable for controlled production deployments.

### 🖆 Drizzle Migration Best Practices

* Use `generate` to create migration files.
* Review generated SQL.
* Use `migrate` to apply committed migrations.
* Avoid treating `push` as a substitute for reviewed production migration history.
* Keep schema files and migration files in version control.
* Plan data backfills separately when necessary.

# 🗁 Comparing Migration Tools

Different ORM and database toolchains provide different migration workflows.

| Feature | Sequelize | Prisma | TypeORM | Drizzle |
| --- | --- | --- | --- | --- |
| Migration definition | JavaScript | SQL generated from Prisma schema | TypeScript classes | SQL generated from TypeScript schema |
| Migration CLI | Sequelize CLI | Prisma CLI | TypeORM CLI | Drizzle Kit |
| Apply migrations | `db:migrate` | `migrate deploy` | `migration:run` | `migrate` |
| Rollback support | `down` method | Forward corrective migration | `down` method | Forward corrective migration |
| Schema source | Models and migration scripts | Prisma schema | Entities and migration scripts | TypeScript schema |
| Migration history | Metadata table | `_prisma_migrations` | Migration metadata table | Migration metadata table |

### 🖆 Choosing a Migration Tool

Consider:

* Existing ORM and database architecture.
* TypeScript requirements.
* SQL review requirements.
* Rollback strategy.
* Production deployment process.
* Migration execution behavior.
* Team familiarity.
* Database-specific features.

The migration tool should fit the application's deployment and operational requirements.

# 🗁 Production Migration Strategies

### 🖆 The Expand-and-Contract Strategy

Expand-and-contract is a deployment strategy for making database changes safely while old and new application versions may run simultaneously.

Suppose an application needs to rename a column:

```text
users.full_name
```

to:

```text
users.display_name
```

Renaming it immediately can break application instances that still expect `full_name`.

Instead, use multiple deployment stages.

### 🖆 Expand Phase

Add the new column while preserving the old one.

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

Both columns exist.

### 🖆 Compatibility Phase

Deploy application code that can read from the new column and temporarily supports both representations.

For a rolling deployment, old and new application versions must remain compatible with the expanded schema.

### 🖆 Backfill Phase

Copy existing values:

```sql
UPDATE users
SET display_name = full_name
WHERE display_name IS NULL;
```

For large tables, perform the backfill in controlled batches.

### 🖆 Switch Phase

Deploy application code that writes to and reads from `display_name`.

Verify that no active application instance still depends on `full_name`.

### 🖆 Contract Phase

Remove the old column in a later migration:

```sql
ALTER TABLE users
DROP COLUMN full_name;
```

The old column should be removed only after all application dependencies have been eliminated.

### 🖆 Why Expand-and-Contract Matters

It reduces the risk of:

* Application downtime.
* Incompatible deployments.
* Failed rolling updates.
* Immediate destructive changes.
* Data loss during schema transitions.

# 🗁 Zero-Downtime Migrations

### 🖆 What Is a Zero-Downtime Migration?

A zero-downtime migration is a schema change designed to avoid interrupting normal application operations.

It is particularly important for systems that must remain available during deployments.

Not every migration can be made completely non-blocking. The database engine, table size, lock behavior, workload, and operation determine the actual impact.

### 🖆 Adding a Nullable Column

A nullable column is often easier to introduce than a mandatory column requiring an immediate data backfill.

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(30);
```

### 🖆 Adding a NOT NULL Constraint

Before adding a mandatory constraint, ensure existing records contain valid values.

A staged PostgreSQL approach can use a check constraint:

```sql
ALTER TABLE users
ADD CONSTRAINT users_phone_not_null
CHECK (phone IS NOT NULL) NOT VALID;
```

Then validate it:

```sql
ALTER TABLE users
VALIDATE CONSTRAINT users_phone_not_null;
```

Afterward, the column can be changed to `NOT NULL`:

```sql
ALTER TABLE users
ALTER COLUMN phone SET NOT NULL;
```

Exact locking and validation behavior depends on the PostgreSQL version and operation.

### 🖆 Creating Indexes Concurrently

For large PostgreSQL tables:

```sql
CREATE INDEX CONCURRENTLY users_email_idx
ON users(email);
```

This reduces the blocking associated with ordinary index creation, but takes longer and has operational constraints.

A failed concurrent index build may leave an invalid index that needs inspection and cleanup.

### 🖆 Avoid Long-Running Transactions

Long-running transactions can:

* Retain locks.
* Delay vacuum cleanup.
* Increase table bloat.
* Interfere with DDL operations.
* Increase deployment risk.

Keep schema migrations and data backfills appropriately scoped.

# 🗁 Data Backfills

### 🖆 What Is a Backfill?

A backfill populates or transforms data in existing records.

Example: An application introduces a `normalized_email` column.

First, add the column:

```sql
ALTER TABLE users
ADD COLUMN normalized_email VARCHAR(150);
```

Then populate existing records:

```sql
UPDATE users
SET normalized_email = LOWER(email)
WHERE normalized_email IS NULL;
```

### 🖆 Batch Processing

For a large table, updating every record in one transaction may be expensive.

A PostgreSQL batch approach can use a limited set of IDs:

```sql
WITH batch AS (
    SELECT id
    FROM users
    WHERE normalized_email IS NULL
    ORDER BY id
    LIMIT 1000
)
UPDATE users
SET normalized_email = LOWER(email)
FROM batch
WHERE users.id = batch.id;
```

Run the operation repeatedly until no eligible records remain.

### 🖆 Backfill Best Practices

* Process records in manageable batches.
* Use stable ordering.
* Make operations idempotent where possible.
* Monitor database load.
* Avoid unnecessarily large transactions.
* Track progress.
* Make the operation restartable.
* Ensure application writes remain compatible during the backfill.
* Verify the resulting data before enforcing new constraints.

### 🖆 Idempotent Backfills

An idempotent backfill can safely run again without producing incorrect results.

Example:

```sql
UPDATE users
SET normalized_email = LOWER(email)
WHERE normalized_email IS NULL;
```

The `IS NULL` condition avoids repeatedly modifying already populated rows.

However, if source values can change during the backfill, a more complete synchronization strategy may be required.

# 🗁 Migration Failures and Recovery

### 🖆 Common Migration Failures

| Failure | Possible Cause |
| --- | --- |
| Duplicate column | Migration already partially applied |
| Missing table | Migration ordering problem |
| Foreign key violation | Existing data violates relationship |
| Unique violation | Duplicate existing values |
| Lock timeout | Another transaction holds conflicting locks |
| Permission denied | Migration account lacks privileges |
| Connection failure | Database unavailable |
| Timeout | Long-running operation or insufficient timeout |
| Invalid SQL | Incorrect generated or handwritten SQL |

### 🖆 Inspect the Database Before Retrying

Never blindly rerun a failed migration.

First determine:

* Whether the migration transaction rolled back.
* Whether some statements committed.
* Whether the migration history was updated.
* Whether schema objects were partially created.
* Whether data was modified.
* Whether the migration runner supports safe retries.

Some database operations are transactional, while others are not.

### 🖆 Failed Migration Example

Suppose a migration executes:

```sql
CREATE TABLE orders (
    id BIGSERIAL PRIMARY KEY
);

CREATE INDEX CONCURRENTLY orders_id_idx
ON orders(id);
```

If the migration system wraps both operations in a transaction, PostgreSQL rejects the concurrent index creation.

The migration design must account for this limitation by running the concurrent index operation outside a transaction block.

### 🖆 Recovery Procedure

1. Stop repeated migration attempts.
2. Inspect the database schema.
3. Inspect migration history.
4. Identify completed and incomplete operations.
5. Determine whether data was changed.
6. Restore the database if required.
7. Create a corrective migration or repair the migration state using the framework's supported procedure.
8. Test the recovery procedure in a non-production environment.

Migration history should accurately represent the database state. Never mark a migration as complete merely to bypass an error.

# 🗁 Migration Conflicts in Team Development

### 🖆 What Is a Migration Conflict?

Migration conflicts occur when multiple developers create database changes independently.

Example:

Developer A:

```text
001-create-users
002-add-user-email
```

Developer B:

```text
001-create-users
002-add-user-phone
```

Both developers may generate migrations with overlapping names or assumptions.

### 🖆 Preventing Migration Conflicts

* Coordinate changes to shared database structures.
* Use descriptive migration names.
* Keep migrations small and focused.
* Merge migration files carefully.
* Review ordering after merging branches.
* Test the complete migration sequence.
* Avoid modifying migrations already shared or applied.

### 🖆 Branch Integration

After merging a feature branch, verify that all migrations work from a clean database.

A useful integration check is:

```text
Empty Database
      |
      v
Apply All Migrations
      |
      v
Validate Schema
      |
      v
Run Automated Tests
      |
      v
Build Application
```

This helps identify missing dependencies and ordering issues before deployment.

# 🗁 Database Migration Testing

### 🖆 Why Test Migrations?

Migration testing ensures that schema changes work with the expected database state.

A migration can be syntactically valid but still fail because:

* Existing records violate new constraints.
* An index takes too long to build.
* The application expects a different column type.
* A foreign key references invalid data.
* The migration order is incorrect.

### 🖆 Testing a Fresh Database

Start with an empty database and apply all migrations.

Verify:

* All tables exist.
* Primary keys are correct.
* Foreign keys are correct.
* Indexes exist.
* Defaults are correct.
* Constraints are enforced.

### 🖆 Testing an Existing Database

Test migrations against a database containing representative existing data.

This catches failures that do not appear in an empty database.

### 🖆 Testing Application Compatibility

During rolling deployments, test both:

* The old application version against the expanded schema.
* The new application version against the expanded schema.

For expand-and-contract migrations, compatibility between application versions is an important part of the deployment plan.

### 🖆 Migration Test Checklist

* Can the migration run successfully?
* Does the resulting schema match expectations?
* Does existing data remain valid?
* Are indexes and constraints correct?
* Can the application operate with the new schema?
* Are concurrent application operations safe?
* Is the rollback or recovery plan understood?
* Does the migration work in a clean environment?

# 🗁 Migration Security and Permissions

### 🖆 Separate Application and Migration Credentials

Production applications generally should not have unrestricted schema modification privileges.

A useful separation is:

```text
Application Database User
        |
        v
SELECT / INSERT / UPDATE / DELETE
        |
        v
Application Runtime

Migration Database User
        |
        v
CREATE / ALTER / DROP / INDEX
        |
        v
Deployment Migration Process
```

The migration account receives the privileges needed for schema changes.

The application account receives only the privileges needed at runtime.

### 🖆 PostgreSQL Example

Create an application role:

```sql
CREATE ROLE app_user
LOGIN
PASSWORD 'application-secret';
```

Grant schema usage:

```sql
GRANT USAGE ON SCHEMA public
TO app_user;
```

Grant table permissions:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO app_user;
```

Grant sequence permissions:

```sql
GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public
TO app_user;
```

Configure default privileges for future objects according to the role that creates them:

```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES TO app_user;
```

The migration role and object ownership arrangement should be designed so that migrations can create and modify the intended objects.

### 🖆 Security Best Practices

* Use separate runtime and migration credentials.
* Store credentials in a secret manager or secure environment configuration.
* Restrict migration privileges.
* Audit production schema changes.
* Avoid exposing database credentials in logs.
* Review migration SQL before deployment.

# 🗁 Migration Deployment Strategies

### 🖆 Manual Deployment

An operator executes migration commands during a release.

Advantages:

* Direct operational control.
* Easy to inspect individual steps.
* Useful for complex maintenance windows.

Disadvantages:

* Manual mistakes.
* Inconsistent execution.
* Difficult coordination across environments.

### 🖆 CI/CD-Based Deployment

A deployment pipeline applies migrations automatically.

Example:

```text
Code Commit
    |
    v
Automated Tests
    |
    v
Build Application
    |
    v
Migration Validation
    |
    v
Deploy Migrations
    |
    v
Deploy Application
    |
    v
Health Checks
```

The exact ordering depends on schema compatibility requirements.

For expand-and-contract changes, schema expansion may happen before the application deployment, while destructive contract changes should happen only after old application versions no longer depend on the previous schema.

### 🖆 Migration Job

In containerized deployments, run migrations as a dedicated one-off job rather than allowing every application replica to run them independently.

This reduces the risk of concurrent migration execution.

### 🖆 Deployment Best Practices

* Run migrations through a controlled deployment process.
* Prevent multiple migration runners from operating concurrently unless the framework safely coordinates them.
* Verify database connectivity.
* Review potentially blocking operations.
* Monitor migration duration.
* Capture logs.
* Keep a recovery plan.
* Deploy compatible application code.
* Verify the application after migration.

# 🗁 Database Migration Best Practices

### 🖆 General Practices

* Treat migrations as application source code.
* Use descriptive filenames.
* Keep each migration focused.
* Maintain predictable execution order.
* Commit migration files to version control.
* Never silently modify shared applied migrations.
* Test migrations before deployment.
* Review generated SQL.

### 🖆 Data Safety

* Back up critical data before risky changes.
* Understand destructive operations.
* Avoid unnecessary column drops.
* Use backfills for data transformations.
* Preserve data when rollback is impossible.
* Validate existing records before adding constraints.

### 🖆 Production Reliability

* Prefer expand-and-contract for incompatible schema changes.
* Avoid long-running transactions.
* Use concurrent index creation where appropriate.
* Monitor lock contention.
* Plan large backfills separately.
* Use dedicated migration jobs.
* Separate migration and runtime database credentials.

### 🖆 Framework-Specific Practices

| Framework | Recommended Production Workflow |
| --- | --- |
| Sequelize | Reviewed migration files with `db:migrate` |
| Prisma | Committed migration files with `migrate deploy` |
| TypeORM | Migration classes with `migration:run` |
| Drizzle | Reviewed SQL files with `drizzle-kit migrate` |

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Users Table Migration

Create a migration that:

* Creates a `users` table.
* Adds an auto-generated primary key.
* Adds a required name.
* Adds a unique email.
* Adds a creation timestamp.
* Creates an email index if the database design requires one.
* Includes an appropriate rollback strategy.

Apply the migration and verify the resulting schema.

### 🖆 Exercise: Add a Foreign Key

Create a `posts` table.

Requirements:

* Add a `user_id` column.
* Reference `users.id`.
* Decide whether the relationship is mandatory.
* Define the appropriate delete behavior.
* Add an index on the referencing column when query patterns justify it.
* Test invalid foreign key values.

### 🖆 Exercise: Perform a Data Backfill

A database contains:

```text
users
-----
id
first_name
last_name
```

The application needs a `full_name` column.

Requirements:

* Add the new column.
* Populate it from existing columns.
* Process large datasets in batches.
* Make the operation restartable.
* Validate the resulting values.
* Update application code to use the new column.

### 🖆 Exercise: Perform an Expand-and-Contract Migration

Rename a `username` column to `display_name`.

Requirements:

* Add the new column.
* Keep the old column temporarily.
* Deploy compatible application code.
* Backfill existing values.
* Switch application reads and writes.
* Verify old-column usage has stopped.
* Remove the old column in a later migration.

### 🖆 Exercise: Build a Migration Pipeline

Create a CI/CD workflow that:

* Runs automated tests.
* Validates migration files.
* Starts a test database.
* Applies all migrations.
* Runs database integration tests.
* Executes production migrations through a controlled deployment job.
* Deploys the application.
* Performs health checks.

# 🗁 Knowledge Check

1. What is a database migration?
2. Why are migrations necessary?
3. What is the difference between schema migration and data migration?
4. What is a migration history table?
5. What are `up` and `down` migration operations?
6. Why should applied migrations generally be immutable?
7. What is the difference between a migration and a database backup?
8. Why are some migrations difficult to reverse?
9. How does Sequelize manage migrations?
10. What is the difference between Prisma `migrate dev` and `migrate deploy`?
11. How does TypeORM execute migration classes?
12. What is the purpose of Drizzle Kit?
13. What is the difference between Drizzle `generate`, `migrate`, and `push`?
14. What is expand-and-contract migration?
15. Why can adding a NOT NULL column be risky?
16. What is a data backfill?
17. Why should large backfills be processed in batches?
18. What is a zero-downtime migration?
19. Why can concurrent index creation be useful?
20. Why should migration credentials be separated from application credentials?
21. How should migration failures be investigated?
22. Why is migration testing against existing data important?
23. How can migration conflicts occur during team development?
24. Why should destructive production migrations have a recovery plan?

# 🗁 Key Takeaways

* Database migrations provide version-controlled schema and data changes.
* Migration files describe database modifications.
* Migration history tracks executed changes.
* Schema migrations modify database structures.
* Data migrations transform existing records.
* Migration tools include Sequelize CLI, Prisma Migrate, TypeORM CLI, and Drizzle Kit.
* Migration ordering and dependencies matter.
* Applied migrations should generally remain immutable.
* Rollbacks cannot automatically restore destroyed data.
* Production schema changes should be carefully reviewed and tested.
* Expand-and-contract helps maintain compatibility during deployments.
* Large data backfills should be controlled and restartable.
* Zero-downtime migration strategies depend on database behavior and application compatibility.
* Migration failures require inspection before retrying.
* Migration jobs should be controlled and coordinated.
* Runtime and migration database permissions should be separated.

# 🗁 Further Reading

* [PostgreSQL ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
* [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [Sequelize Migrations](https://sequelize.org/docs/v6/other-topics/migrations/)
* [Prisma Migrate](https://www.prisma.io/docs/orm/prisma-migrate)
* [TypeORM Migrations](https://typeorm.io/migrations)
* [Drizzle Migrations](https://orm.drizzle.team/docs/migrations)
* [Flyway Documentation](https://documentation.red-gate.com/flyway)
* [Liquibase Documentation](https://docs.liquibase.com/)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
