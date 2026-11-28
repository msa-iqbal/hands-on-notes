# Database Schema Evolution

Database schema evolution is the process of changing a database structure over time as application requirements, business rules, and data models develop.

Applications rarely remain unchanged. New features introduce new entities, existing attributes change, relationships become more complex, and performance requirements evolve.

A database schema must adapt without unnecessarily disrupting existing data or application functionality.

For example, an application may initially store a user's name in one column:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);
```

Later, the application may need separate first and last names:

```sql
ALTER TABLE users
ADD COLUMN first_name VARCHAR(75),
ADD COLUMN last_name VARCHAR(75);
```

This is a schema evolution operation. It changes the database structure while preserving the existing table and its records.

This document covers schema changes, migrations, backward compatibility, deployment strategies, data migrations, and production-safe schema evolution.

# 🗁 Why Schema Evolution Matters

A database schema represents the application's data model at a particular point in time.

As requirements change, the schema must evolve to support new functionality.

Common reasons include:

* Adding new application features.
* Introducing new entities and relationships.
* Changing business requirements.
* Improving query performance.
* Removing obsolete attributes.
* Supporting new data types.
* Improving data integrity.
* Integrating additional services.
* Scaling applications and databases.
* Restructuring poorly designed tables.

### 🖆 Example: Application Growth

An initial blogging application may have:

```sql
CREATE TABLE posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL
);
```

Later, requirements may introduce:

* Authors.
* Categories.
* Publication status.
* Publication timestamps.
* Comments.
* Tags.

The schema evolves accordingly:

```sql
CREATE TABLE authors (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

ALTER TABLE posts
ADD COLUMN author_id BIGINT,
ADD COLUMN status VARCHAR(30) NOT NULL DEFAULT 'draft',
ADD COLUMN published_at TIMESTAMPTZ;

ALTER TABLE posts
ADD CONSTRAINT posts_author_id_fkey
FOREIGN KEY (author_id)
REFERENCES authors(id);
```

The database now supports additional business concepts without recreating the original table.

# 🗁 Types of Schema Changes

Schema evolution includes several categories of changes.

### 🖆 Additive Changes

Additive changes introduce new database objects or attributes without removing existing structures.

Examples:

* Adding a table.
* Adding a nullable column.
* Adding an index.
* Adding a new view.
* Adding a new optional relationship.

Example:

```sql
ALTER TABLE users
ADD COLUMN profile_image_url TEXT;
```

Additive changes are generally easier to deploy safely because existing application code can often continue working.

However, adding a column with a default, adding constraints, or creating indexes on large tables may still require operational planning.

### 🖆 Destructive Changes

Destructive changes remove or alter existing structures.

Examples:

* Dropping a table.
* Dropping a column.
* Renaming a column.
* Changing a column's type.
* Removing a constraint.
* Removing an index.

Example:

```sql
ALTER TABLE users
DROP COLUMN legacy_username;
```

Destructive changes can break older application versions, reports, background workers, and external integrations.

They require careful dependency analysis and deployment coordination.

### 🖆 Data Transformations

Data transformations change existing stored values to match a new representation.

Examples:

* Splitting a full name into first and last names.
* Converting text dates into proper date values.
* Normalizing repeated values into separate tables.
* Recalculating stored totals.
* Replacing legacy status codes.

Example:

```sql
UPDATE users
SET is_active = TRUE
WHERE account_status = 'enabled';
```

Data transformations are often called data migrations.

### 🖆 Structural Refactoring

Structural refactoring changes how information is organized without necessarily changing the application's business behavior.

Examples:

* Splitting a large table into related tables.
* Combining redundant structures.
* Introducing junction tables.
* Replacing duplicated attributes with foreign keys.
* Moving data into a separate schema.

Structural refactoring requires careful preservation of relationships and existing data.

# 🗁 Database Migrations

A database migration is a version-controlled change that moves a database schema or its data from one defined state to another.

Migrations provide a repeatable history of database changes.

Instead of manually modifying production databases, teams define changes in migration files and apply them through a controlled deployment process.

### 🖆 Example Migration Structure

A project might organize migrations as follows:

```text
project/
├── src/
├── database/
│   ├── migrations/
│   │   ├── 001_create_users.sql
│   │   ├── 002_create_products.sql
│   │   ├── 003_create_orders.sql
│   │   ├── 004_add_user_status.sql
│   │   └── 005_add_orders_customer_index.sql
│   └── seeds/
│       └── development.sql
├── package.json
└── README.md
```

The numeric prefixes establish a predictable execution order.

Many migration tools use timestamps, sequential identifiers, or other versioning mechanisms instead.

### 🖆 Example: Create a Table Migration

File: `001_create_users.sql`

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Example: Add a Column Migration

File: `002_add_user_status.sql`

```sql
ALTER TABLE users
ADD COLUMN status VARCHAR(30) NOT NULL DEFAULT 'active';
```

### 🖆 Example: Add an Index Migration

File: `003_add_user_status_index.sql`

```sql
CREATE INDEX users_status_idx
ON users(status);
```

Each migration represents a specific schema change.

# 🗁 Migration Versioning

Migration versioning records which database changes have already been applied.

Migration frameworks usually maintain a migration history table.

Example:

```sql
CREATE TABLE schema_migrations (
    version VARCHAR(100) PRIMARY KEY,
    applied_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A simplified history might look like this:

| Version | Migration |
| --- | --- |
| 001 | Create users |
| 002 | Create products |
| 003 | Create orders |
| 004 | Add user status |
| 005 | Add order index |

A migration runner typically:

* Reads available migration files.
* Checks which versions have already been applied.
* Executes pending migrations in the required order.
* Records successful migrations.
* Reports failures.
* Prevents accidental duplicate execution.

The migration history table is metadata about the migration process. It does not replace database backups or migration review.

### 🖆 Immutable Migration Files

Once a migration has been applied to shared environments, avoid editing its contents.

Instead, create a new migration that corrects or extends the previous change.

For example:

```text
001_create_users.sql
002_add_user_status.sql
003_correct_user_status_default.sql
```

Editing an already-applied migration can cause different environments to have different database structures despite reporting the same migration version.

# 🗁 Schema Evolution Strategies

The deployment strategy determines how schema changes interact with running application versions.

### 🖆 Direct Migration

A direct migration changes the schema and then deploys application code that uses the new structure.

Example:

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

The application is then updated to read and write `display_name`.

This approach can work when downtime is acceptable or when the change is fully compatible with existing application versions.

It is less suitable for zero-downtime deployments involving multiple running application instances.

### 🖆 Expand-and-Contract Pattern

Expand-and-contract is a deployment strategy that separates a potentially breaking schema change into compatible stages.

It is especially useful when application instances are deployed gradually.

Consider renaming `name` to `display_name`.

Instead of immediately dropping `name`, use multiple stages.

<text color="secondary" size="sm">The sequence below shows how the application and database evolve together.</text>

```text
Initial schema
      |
      v
Expand
Add display_name
      |
      v
Compatibility
Application reads old and new formats
      |
      v
Backfill
Copy existing name values
      |
      v
Switch
Application uses display_name
      |
      v
Verify
Confirm old column is no longer needed
      |
      v
Contract
Remove the old name column
```

### 🖆 Expand Phase

Add the new column without removing the old one:

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

Both columns temporarily exist.

### 🖆 Compatibility Phase

Deploy application code that can work with both columns.

For example, during transition:

```sql
UPDATE users
SET display_name = name
WHERE display_name IS NULL;
```

A production application may temporarily write both columns or use a carefully coordinated compatibility layer.

### 🖆 Backfill Phase

Populate existing records in manageable batches when the table is large.

A simplified batch example:

```sql
WITH batch AS (
    SELECT id
    FROM users
    WHERE display_name IS NULL
    ORDER BY id
    LIMIT 1000
)
UPDATE users u
SET display_name = u.name
FROM batch
WHERE u.id = batch.id;
```

Repeat the operation until no rows remain.

Production batch processing should account for concurrent writes, transaction size, lock duration, and progress tracking.

### 🖆 Switch Phase

Deploy the application version that uses `display_name` as the authoritative field.

Stop depending on `name` after all old application versions and consumers have been retired.

### 🖆 Contract Phase

Once the old column is no longer required:

```sql
ALTER TABLE users
DROP COLUMN name;
```

The old structure is now removed.

### 🖆 Benefits of Expand-and-Contract

* Supports gradual deployments.
* Reduces application downtime.
* Allows old and new application versions to coexist temporarily.
* Makes rollback planning easier during intermediate stages.
* Separates data transformation from destructive schema changes.

It requires additional deployment steps and temporary complexity, but is highly valuable for production systems.

# 🗁 Backward and Forward Compatibility

Schema changes should consider how application versions interact with the database.

### 🖆 Backward-Compatible Changes

A backward-compatible schema change allows existing application code to continue working.

Examples often include:

* Adding a nullable column.
* Adding a new table.
* Creating an additional index.
* Adding an optional relationship.

Example:

```sql
ALTER TABLE users
ADD COLUMN bio TEXT;
```

Older application versions can usually continue operating without using the new column.

Compatibility still depends on the exact database operation and application queries.

### 🖆 Breaking Changes

A breaking change can cause older application versions to fail.

Examples:

* Renaming a frequently used column.
* Dropping a required table.
* Changing a column's data type incompatibly.
* Introducing a new NOT NULL column without a suitable default or compatible write path.
* Removing an API-facing database view.

Example:

```sql
ALTER TABLE users
DROP COLUMN email;
```

Application code that references `users.email` will fail.

### 🖆 Forward Compatibility

Forward compatibility concerns whether newer application code can operate with an older schema version.

For example, application code deployed before a migration may not be able to query a newly introduced column.

A deployment process should define the required order of schema and application changes.

### 🖆 Compatibility Matrix

| Change | Older application compatibility | Considerations |
| --- | --- | --- |
| Add nullable column | Usually compatible | Old code can ignore it |
| Add new table | Usually compatible | Existing queries remain unchanged |
| Add index | Usually compatible | Consider build and locking behavior |
| Rename column | Breaking | Old queries fail |
| Drop column | Breaking | Existing dependencies fail |
| Add NOT NULL column | Potentially breaking | Existing and new writes need a valid value |
| Change column type | Depends | Application and stored data may require conversion |

# 🗁 Data Migrations

Data migrations modify existing records to match a new data model or business requirement.

They are different from purely structural schema migrations, although a single deployment may contain both.

### 🖆 Example: Split a Full Name

Suppose the database stores a complete name:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL
);
```

The new requirement introduces separate first and last names.

Add new columns:

```sql
ALTER TABLE users
ADD COLUMN first_name VARCHAR(75),
ADD COLUMN last_name VARCHAR(75);
```

Perform an initial backfill:

```sql
UPDATE users
SET
    first_name = SPLIT_PART(full_name, ' ', 1),
    last_name = SUBSTRING(
        full_name
        FROM POSITION(' ' IN full_name) + 1
    )
WHERE full_name LIKE '% %';
```

This is only a simplified transformation. Real names can contain multiple parts, mononyms, prefixes, suffixes, and different cultural ordering conventions. A production migration should define how those cases are handled before splitting the data.

### 🖆 Example: Convert Text to Numeric

Suppose product prices were previously stored as text:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    price TEXT
);
```

First inspect values:

```sql
SELECT *
FROM products
WHERE price !~ '^[0-9]+(\.[0-9]{1,2})?$';
```

After correcting invalid records, convert the column:

```sql
ALTER TABLE products
ALTER COLUMN price TYPE NUMERIC(12, 2)
USING price::NUMERIC(12, 2);
```

Data type migrations should account for invalid values, rounding, precision, application compatibility, and table locking.

### 🖆 Large Data Migrations

Avoid unnecessarily large transactions when transforming millions of records.

Consider:

* Batch processing.
* Progress tracking.
* Idempotent updates.
* Transaction size.
* Lock contention.
* Replication lag.
* Database load.
* Failure recovery.
* Concurrent application writes.

A batch migration should be safe to resume after interruption.

# 🗁 PostgreSQL Schema Evolution Operations

PostgreSQL provides several commands for modifying database structures.

### 🖆 Add a Column

```sql
ALTER TABLE users
ADD COLUMN phone_number VARCHAR(30);
```

### 🖆 Rename a Column

```sql
ALTER TABLE users
RENAME COLUMN phone_number TO mobile_number;
```

A rename changes the schema immediately. It does not automatically update application source code, external SQL clients, or every dependent integration.

### 🖆 Change a Data Type

```sql
ALTER TABLE products
ALTER COLUMN price TYPE NUMERIC(12, 2)
USING price::NUMERIC(12, 2);
```

### 🖆 Set a Default

```sql
ALTER TABLE users
ALTER COLUMN is_active SET DEFAULT TRUE;
```

### 🖆 Remove a Default

```sql
ALTER TABLE users
ALTER COLUMN is_active DROP DEFAULT;
```

### 🖆 Add a Constraint

```sql
ALTER TABLE products
ADD CONSTRAINT products_price_check
CHECK (price >= 0);
```

### 🖆 Drop a Constraint

```sql
ALTER TABLE products
DROP CONSTRAINT products_price_check;
```

### 🖆 Add an Index Concurrently

```sql
CREATE INDEX CONCURRENTLY orders_created_at_idx
ON orders(created_at);
```

This reduces interference with ordinary writes compared with a regular index build, but it still consumes resources and has operational considerations.

It cannot run inside a transaction block.

### 🖆 Drop an Index Concurrently

```sql
DROP INDEX CONCURRENTLY orders_created_at_idx;
```

This also cannot run inside a transaction block.

# 🗁 PostgreSQL Migration Locking and Performance

Schema changes can affect production traffic.

Some operations acquire strong locks, scan entire tables, or rewrite stored data.

Understanding their operational impact is essential.

### 🖆 Table Locks

PostgreSQL uses table-level locks to coordinate concurrent operations.

For example:

```sql
ALTER TABLE users
ADD COLUMN phone_number TEXT;
```

This operation generally requires an `ACCESS EXCLUSIVE` lock, even though adding a nullable column without a default is normally a metadata-only change.

The lock may be brief, but it can still wait behind long-running transactions and block other operations while held.

### 🖆 Adding Columns with Defaults

Modern PostgreSQL versions can add a column with a constant default without rewriting every existing row in many common cases.

Example:

```sql
ALTER TABLE users
ADD COLUMN is_active BOOLEAN NOT NULL DEFAULT TRUE;
```

This behavior depends on the nature of the default and PostgreSQL version. Volatile defaults can require different handling.

### 🖆 Changing Column Types

Some type changes require a table rewrite and stronger locking.

For large tables, evaluate:

* Whether the conversion is binary-compatible.
* Whether indexes must be rebuilt.
* Whether dependent views or constraints are affected.
* Whether the operation creates substantial disk usage.
* How long the required lock may be held.

### 🖆 Lock Timeouts

Use transaction-level settings to avoid waiting indefinitely for locks.

```sql
BEGIN;

SET LOCAL lock_timeout = '5s';
SET LOCAL statement_timeout = '30min';

ALTER TABLE users
ADD COLUMN department_id BIGINT;

COMMIT;
```

If the required lock cannot be obtained within the timeout, the operation fails instead of waiting indefinitely.

Choose timeouts based on deployment requirements and workload characteristics.

### 🖆 Monitor Migration Impact

Monitor:

* Active database sessions.
* Long-running transactions.
* Lock waits.
* CPU utilization.
* Disk I/O.
* Available storage.
* Replication lag.
* Application error rates.
* Query latency.

A migration should be evaluated as a production operation, not merely as a SQL statement.

# 🗁 Database Migration Tools

Migration tools manage schema changes, versioning, execution order, and migration history.

### 🖆 Prisma Migrate

<text color="secondary" size="sm">ORM-oriented migration workflow for Prisma projects.</text>

Typical commands:

```bash
npx prisma migrate dev --name add_user_status
npx prisma migrate deploy
npx prisma migrate status
```

Common workflow:

* Update the Prisma schema.
* Generate a migration.
* Review the generated SQL.
* Apply migrations in development.
* Deploy committed migrations to production.

Official documentation:

<https://www.prisma.io/docs/orm/prisma-migrate>

### 🖆 TypeORM Migrations

TypeORM supports migration files written in TypeScript or JavaScript.

Example commands:

```bash
npx typeorm migration:generate ./src/migrations/AddUserStatus -d ./src/data-source.ts

npx typeorm migration:run -d ./src/data-source.ts

npx typeorm migration:revert -d ./src/data-source.ts
```

Official documentation:

<https://typeorm.io/migrations>

### 🖆 Sequelize Migrations

Sequelize commonly uses Sequelize CLI for migration management.

Example commands:

```bash
npx sequelize-cli migration:generate --name add-user-status

npx sequelize-cli db:migrate

npx sequelize-cli db:migrate:undo
```

Official documentation:

<https://sequelize.org/docs/v6/other-topics/migrations/>

### 🖆 Knex Migrations

Knex provides migration support for SQL-oriented JavaScript applications.

Example commands:

```bash
npx knex migrate:make add_user_status

npx knex migrate:latest

npx knex migrate:rollback
```

Official documentation:

<https://knexjs.org/guide/migrations.html>

### 🖆 Choosing a Migration Tool

| Tool | Typical use |
| --- | --- |
| Prisma Migrate | Prisma-based applications |
| TypeORM migrations | TypeORM projects |
| Sequelize migrations | Sequelize applications |
| Knex migrations | SQL-oriented Node.js projects |
| Flyway | Database-first and SQL migration workflows |
| Liquibase | Structured database change management |
| dbmate | Lightweight SQL migrations |

Choose a migration tool that fits the application's architecture, database workflow, and deployment process.

# 🗁 Migration Rollback and Recovery

A migration can fail because of invalid data, lock timeouts, deployment problems, or unexpected application behavior.

Rollback planning determines how to recover safely.

### 🖆 Reversible Migrations

Some migrations have straightforward reverse operations.

Forward migration:

```sql
ALTER TABLE users
ADD COLUMN bio TEXT;
```

Reverse migration:

```sql
ALTER TABLE users
DROP COLUMN bio;
```

A migration framework may support an explicit down migration.

However, reversing a schema change does not always restore lost data.

### 🖆 Irreversible Migrations

Consider:

```sql
ALTER TABLE users
DROP COLUMN legacy_data;
```

Once the column is dropped, its data is no longer available through the table.

Recreating the column does not restore the original values.

Other examples include:

* Deleting records.
* Merging several records into one.
* Rounding numeric values.
* Converting data into a lossy representation.
* Removing historical information.

These operations require a backup, retained source data, or a forward-recovery strategy.

### 🖆 Roll Forward

Instead of reverting a failed migration, a team may create a new migration that corrects the problem.

Example:

```text
001_create_users.sql
002_add_status.sql
003_correct_status_default.sql
```

Roll-forward deployment is often safer than attempting to reverse a destructive or partially completed operation.

### 🖆 Recovery Strategy

A production migration plan should define:

* How failure is detected.
* Whether the migration can be retried.
* Whether it is safe to rerun.
* How partial changes are handled.
* Whether a database restore is necessary.
* How application versions remain compatible.
* How to verify data integrity after recovery.

Database backups and tested restore procedures remain essential for destructive changes.

# 🗁 Idempotent Migrations

An idempotent operation can be executed multiple times without producing additional unintended changes.

Idempotency is valuable for deployment automation and recovery workflows.

### 🖆 CREATE TABLE IF NOT EXISTS

```sql
CREATE TABLE IF NOT EXISTS audit_logs (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    action TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

This avoids an error if the table already exists.

However, it does not verify that the existing table has the correct structure.

### 🖆 CREATE INDEX IF NOT EXISTS

```sql
CREATE INDEX IF NOT EXISTS users_email_idx
ON users(email);
```

This avoids creating an index when an index with that name already exists.

It does not guarantee that the existing index has the intended definition.

### 🖆 UPDATE with a Condition

```sql
UPDATE users
SET status = 'active'
WHERE status IS NULL;
```

Repeated execution produces no additional changes after the matching rows have been updated.

### 🖆 Idempotency Considerations

* Avoid assuming `IF NOT EXISTS` validates an object's definition.
* Use migration history to track completed versions.
* Write data transformations with safe retry behavior.
* Handle partial execution explicitly.
* Verify expected database state after migrations.

A migration runner should not rely exclusively on SQL idempotency. Version tracking and controlled execution remain important.

# 🗁 Schema Evolution and Version Control

Database migration files should be maintained alongside application source code.

This allows developers to review schema changes in the same way they review application changes.

Example project structure:

```text
project/
├── src/
│   ├── controllers/
│   ├── services/
│   └── repositories/
├── database/
│   ├── migrations/
│   │   ├── 001_create_users.sql
│   │   ├── 002_create_products.sql
│   │   └── 003_create_orders.sql
│   ├── seeds/
│   └── schema.sql
├── tests/
├── package.json
└── README.md
```

### 🖆 Benefits of Version-Controlled Migrations

* Reproducible database setup.
* Consistent development environments.
* Reviewable schema history.
* Controlled production deployments.
* Easier onboarding.
* Better collaboration.
* Traceability of database changes.

### 🖆 Migration Review

Before merging a migration, review:

* SQL correctness.
* Data preservation.
* Locking behavior.
* Index requirements.
* Foreign key dependencies.
* Compatibility with application versions.
* Rollback or recovery strategy.
* Performance impact.
* Migration execution order.

# 🗁 Schema Evolution Best Practices

### 🖆 Design Changes Incrementally

Prefer small, focused migrations instead of large, unrelated schema modifications.

A migration should have a clear purpose.

### 🖆 Preserve Backward Compatibility

When possible, introduce new structures before removing old ones.

Use expand-and-contract for breaking changes that require gradual application deployment.

### 🖆 Separate Schema Changes from Large Data Backfills

Adding a column and transforming millions of rows do not necessarily need to happen in the same migration transaction.

Separate them when doing so improves operational control.

### 🖆 Use Batches for Large Tables

Avoid long-running updates that hold locks and generate excessive transaction data.

Use manageable batches and track progress.

### 🖆 Test Against Production-Like Data

A migration that works on a small development database may behave differently on a production-sized table.

Test:

* Execution time.
* Lock acquisition.
* Disk usage.
* Data conversion.
* Index creation.
* Application compatibility.

### 🖆 Monitor Deployment

Observe database and application metrics during migration execution.

Have clear failure and recovery procedures.

### 🖆 Avoid Editing Applied Migrations

Create a new migration to correct a previous change.

This preserves consistent migration history across environments.

### 🖆 Maintain Backup and Restore Procedures

A migration is not a backup strategy.

Before high-risk operations, verify that backups are current and that restoration procedures have been tested.

# 🗁 Practical Scenario: Renaming a Database Column Safely

Suppose an application has a `users` table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);
```

The requirement changes to separate `first_name` and `last_name`.

Immediately dropping `name` would break old application versions.

A safer process follows.

### 🖆 Step: Add New Columns

```sql
ALTER TABLE users
ADD COLUMN first_name VARCHAR(75),
ADD COLUMN last_name VARCHAR(75);
```

### 🖆 Step: Deploy Compatible Application Code

The application temporarily supports the old and new fields.

It can read the new fields when available and maintain the legacy representation during transition.

### 🖆 Step: Backfill Existing Data

Perform a business-approved transformation, ideally in batches for a large table.

```sql
UPDATE users
SET first_name = SPLIT_PART(name, ' ', 1)
WHERE first_name IS NULL;
```

The transformation must account for names that cannot be reliably split.

### 🖆 Step: Verify the Data

```sql
SELECT COUNT(*) AS incomplete_records
FROM users
WHERE first_name IS NULL
   OR last_name IS NULL;
```

Resolve any remaining records according to the application's data requirements.

### 🖆 Step: Switch Application Reads and Writes

Deploy code that treats the new columns as authoritative.

Wait until old application instances and integrations no longer depend on `name`.

### 🖆 Step: Enforce New Constraints

After all existing data is valid:

```sql
ALTER TABLE users
ALTER COLUMN first_name SET NOT NULL;

ALTER TABLE users
ALTER COLUMN last_name SET NOT NULL;
```

### 🖆 Step: Remove the Old Column

```sql
ALTER TABLE users
DROP COLUMN name;
```

This sequence minimizes disruption by separating the structural change, data transformation, application transition, and destructive cleanup.

# 🗁 Exercises

### 🖆 Exercise: Add a New Feature

An application has a `users` table and now requires profile information.

Design migrations to add:

* `bio`.
* `profile_image_url`.
* `date_of_birth`.
* `updated_at`.

Identify which columns should be nullable and which require defaults.

### 🖆 Exercise: Rename a Column Safely

An application uses `username`, but the new requirement is `display_name`.

Design an expand-and-contract migration plan that supports old and new application versions during deployment.

### 🖆 Exercise: Data Type Migration

A product table stores prices as text.

Plan a migration to convert prices into `NUMERIC(12, 2)`.

Include:

* Invalid data detection.
* Data cleanup.
* Conversion.
* Validation.
* Application compatibility.
* Recovery strategy.

### 🖆 Exercise: Large Table Migration

A production table contains 20 million records.

You need to add a mandatory `status` column.

Describe a safe deployment strategy that considers:

* Temporary defaults.
* Backfilling.
* Batch processing.
* Constraint validation.
* Lock duration.
* Application compatibility.

### 🖆 Exercise: Migration Failure

A migration adds a new column and starts updating existing records, but the process fails halfway through.

Explain how you would determine:

* Which operations completed.
* Whether the migration is safe to rerun.
* Whether the transaction rolled back.
* Whether partial data changes remain.
* Whether to roll forward or restore a backup.

# 🗁 Knowledge Check

### 🖆 Questions

* What is database schema evolution?
* What is a database migration?
* What is the difference between a schema migration and a data migration?
* Why should applied migration files generally remain immutable?
* What is the expand-and-contract pattern?
* What makes a schema change backward-compatible?
* Why can renaming a column break a running application?
* Why should large data migrations use batches?
* What is an idempotent migration?
* Why does `IF NOT EXISTS` not guarantee that an existing object has the correct definition?
* What is the purpose of `NOT VALID` when introducing certain PostgreSQL constraints?
* Why is a rollback not always sufficient for recovering from a destructive migration?
* What is the difference between rolling back and rolling forward?
* Why should migrations be tested against production-like data?

### 🖆 Answers

* It is the controlled process of changing database structures and data over time.
* A migration is a version-controlled database change.
* Schema migrations modify database structures; data migrations transform existing records.
* Editing applied migrations can cause schema inconsistencies between environments.
* It introduces new structures, transitions application usage, and removes old structures only after dependencies are retired.
* Existing application versions can continue operating after the change.
* Old queries may still reference the original column name.
* Batching reduces transaction size, lock duration, and operational impact.
* It can be executed repeatedly without unintended additional effects.
* It checks object existence, not whether the object's definition matches expectations.
* It allows certain constraints to be enforced for new changes before existing rows are validated.
* Dropped or transformed data may not be recoverable through a reverse SQL operation.
* Rollback attempts to reverse a change; roll forward applies a new change to correct the state.
* Production-sized datasets expose performance, locking, and data-quality problems that small development datasets may not reveal.

# 🗁 Key Takeaways

* Database schemas evolve as application requirements change.
* Schema evolution includes structural changes, data transformations, and architectural refactoring.
* Version-controlled migrations make database changes repeatable and traceable.
* Applied migration files should generally remain immutable.
* Additive changes are often easier to deploy than destructive changes.
* Expand-and-contract supports gradual, backward-compatible application deployments.
* Large data migrations require batching, monitoring, and recovery planning.
* PostgreSQL schema changes can acquire locks and consume significant resources.
* Idempotency and migration history improve deployment reliability.
* Rollback is not always possible after destructive operations.
* Production migrations should be tested and monitored.
* Database backups and verified restoration procedures remain essential.

# 🗁 Further Reading

* [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
* [PostgreSQL — CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [PostgreSQL — Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
* [Prisma — Database Migrations](https://www.prisma.io/docs/orm/prisma-migrate)
* [Flyway — Database Migrations](https://documentation.red-gate.com/flyway)
* [Liquibase — Database Change Management](https://docs.liquibase.com/)
