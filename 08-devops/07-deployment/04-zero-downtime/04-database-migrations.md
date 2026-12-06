# Database Migrations

Database migrations are controlled changes to a database schema or data structure over time.

They allow development teams to evolve database structures while maintaining application compatibility, data integrity, and deployment reliability.

In production environments, database migrations are especially important because application versions may run simultaneously during rolling deployments.

A poorly designed migration can cause application failures, data loss, table locks, or downtime.

# 🗁 Why Database Migrations Matter

Applications continuously evolve.

New features may require:

* New database tables.
* Additional columns.
* Modified data types.
* New indexes.
* Updated constraints.
* Renamed or removed columns.
* Data transformations.
* Changes to relationships.

Manually modifying production databases creates operational risks.

Database migration systems provide a repeatable and version-controlled way to apply these changes.

### 🖆 Main Benefits

**Version control**

Track database schema changes alongside application source code.

**Reproducibility**

Apply the same schema changes across development, staging, and production environments.

**Consistency**

Ensure database structures remain synchronized across environments.

**Automation**

Execute migrations through deployment pipelines.

**Traceability**

Record which migrations have been applied.

**Rollback planning**

Define recovery strategies for unsuccessful deployments.

**Team collaboration**

Coordinate database changes across multiple developers and application versions.

# 🗁 Database Migration Fundamentals

A migration represents a specific database change.

For example, an application initially contains:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

A later application version requires an email address.

A migration adds the new column:

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(255);
```

Another migration may create an index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Each migration should represent a clearly defined change.

### 🖆 Migration History

A migration system records applied migrations in a database table.

Example:

| Migration | Applied At |
|---|---|
| 001_create_users | 2026-01-10 |
| 002_add_user_email | 2026-01-15 |
| 003_add_email_index | 2026-01-20 |

The migration system checks this history to determine which changes still need to be executed.

### 🖆 Migration Lifecycle

```mermaid id="w84s1c"
flowchart TD
    A[Create Migration] --> B[Review Migration]
    B --> C[Test in Development]
    C --> D[Apply in Staging]
    D --> E[Validate Results]
    E --> F[Deploy to Production]
    F --> G[Record Migration History]
    G --> H[Monitor Application]
```

# 🗁 Migration Types

Database migrations can modify either database structure or existing data.

### 🖆 Schema Migration

Changes the database schema.

Examples:

* Creating tables.
* Adding columns.
* Removing columns.
* Creating indexes.
* Adding constraints.
* Modifying relationships.

Example:

```sql
ALTER TABLE users
ADD COLUMN phone_number VARCHAR(30);
```

### 🖆 Data Migration

Changes existing records.

Examples:

* Populating new columns.
* Transforming stored values.
* Normalizing existing data.
* Moving records between tables.
* Updating legacy formats.

Example:

```sql
UPDATE users
SET phone_number = 'Unknown'
WHERE phone_number IS NULL;
```

### 🖆 Combined Migration

Some migrations require both schema and data changes.

Example:

1. Add a new column.
2. Populate the new column from an existing field.
3. Update application code to use the new field.
4. Eventually remove the old field.

Large combined migrations should often be divided into smaller stages.

# 🗁 Migration File Structure

Migration tools commonly store migration files in a dedicated directory.

Example:

```text
project/
├── src/
│   ├── app.js
│   └── database.js
│
├── migrations/
│   ├── 001_create_users.sql
│   ├── 002_add_user_email.sql
│   ├── 003_create_orders.sql
│   └── 004_add_order_indexes.sql
│
├── package.json
└── .env
```

### 🖆 Timestamp-Based Naming

Many migration tools use timestamps to maintain ordering.

Example:

```text
20260110120000_create_users.sql
20260115130000_add_user_email.sql
20260120140000_create_orders.sql
```

Timestamp-based naming reduces naming conflicts when multiple developers create migrations.

### 🖆 Migration Naming Best Practices

Use descriptive names that explain the intended change.

Good examples:

```text
add_email_to_users
create_orders_table
add_index_to_orders
remove_legacy_status
```

Avoid vague names:

```text
update_database
fix_schema
migration_1
changes
```

# 🗁 Forward and Reverse Migrations

Migration systems may support forward and reverse operations.

### 🖆 Up Migration

An up migration applies a database change.

Example:

```sql
ALTER TABLE users
ADD COLUMN email VARCHAR(255);
```

### 🖆 Down Migration

A down migration attempts to reverse the previous change.

Example:

```sql
ALTER TABLE users
DROP COLUMN email;
```

### 🖆 Up and Down Structure

Some migration tools use separate functions.

Example:

```javascript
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

### 🖆 Important Rollback Considerations

Not every migration is safely reversible.

For example:

* Dropping a column destroys its stored values.
* Deleting records may permanently remove business data.
* Converting data types may lose precision.
* Aggregating records may discard original information.
* External side effects may not be reversible.

A down migration can restore an earlier schema shape without restoring the original data.

For this reason, production rollback planning must include data recovery considerations.

# 🗁 Database Migration Strategies

Different migration strategies support different deployment requirements.

### 🖆 Direct Migration

Apply a database change directly before deploying the new application version.

Example:

```text
1. Apply migration.
2. Deploy application version 2.
3. Verify application behavior.
```

This approach is simple but can create compatibility problems when old and new application versions cannot both work with the modified schema.

### 🖆 Expand-and-Contract Migration

Expand-and-contract is a migration strategy designed to maintain compatibility between old and new application versions.

It separates a potentially breaking database change into multiple stages.

**Expand phase**

Introduce new structures without removing existing structures.

**Migration phase**

Move data and application functionality toward the new structure.

**Contract phase**

Remove obsolete structures after all application instances have stopped using them.

### 🖆 Expand-and-Contract Example

Suppose an application stores a user's name in one column:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    full_name VARCHAR(200)
);
```

The new application requires separate first and last names.

**Step 1: Expand the schema**

```sql
ALTER TABLE users
ADD COLUMN first_name VARCHAR(100),
ADD COLUMN last_name VARCHAR(100);
```

The old column remains available.

**Step 2: Deploy compatible application code**

The application can temporarily read the old field and write both old and new fields.

```javascript
async function updateUserName(userId, firstName, lastName) {
    const fullName = `${firstName} ${lastName}`;

    await db.query(
        `UPDATE users
         SET full_name = $1,
             first_name = $2,
             last_name = $3
         WHERE id = $4`,
        [fullName, firstName, lastName, userId]
    );
}
```

**Step 3: Backfill existing records**

```sql
UPDATE users
SET
    first_name = split_part(full_name, ' ', 1),
    last_name = substring(
        full_name
        FROM position(' ' IN full_name) + 1
    )
WHERE first_name IS NULL
  AND full_name IS NOT NULL
  AND position(' ' IN full_name) > 0;
```

This example assumes names contain a meaningful space separator. Real name parsing requires domain-specific rules.

**Step 4: Deploy the new application version**

Update the application to use the new columns.

**Step 5: Verify old-column usage has stopped**

Inspect application versions, background workers, reports, and integrations.

**Step 6: Contract the schema**

Only after all old consumers are gone:

```sql
ALTER TABLE users
DROP COLUMN full_name;
```

### 🖆 Expand-and-Contract Workflow

```mermaid id="b05a2g"
flowchart TD
    A[Existing Database Schema] --> B[Expand Schema]
    B --> C[Deploy Compatible Application]
    C --> D[Backfill Existing Data]
    D --> E[Deploy Application Using New Schema]
    E --> F[Verify Old Schema Is Unused]
    F --> G[Contract Schema]
    G --> H[Migration Complete]
```

This approach is especially useful for rolling deployments because old and new application instances can coexist during the transition.

# 🗁 Zero-Downtime Migration Principles

Zero-downtime database migrations aim to change database structures without interrupting application availability.

A migration should be designed around application compatibility, database workload, and operational constraints.

### 🖆 Backward Compatibility

A new database schema should remain compatible with the currently deployed application during the transition.

For example, adding a nullable column is usually safer than immediately adding a mandatory column without a default or backfill plan.

### 🖆 Forward Compatibility

The previous application version should not break when the database schema has already been expanded.

This matters when deployment systems need to roll back application code while retaining the newer database schema.

### 🖆 Separate Deployment and Migration

Do not assume application deployment and database migration must always happen as one indivisible operation.

A safer workflow often separates:

* Schema expansion.
* Application deployment.
* Data backfill.
* Validation.
* Schema contraction.

### 🖆 Avoid Destructive Changes During Deployment

Avoid immediately dropping columns, tables, or constraints that may still be used by running application instances.

### 🖆 Use Small Changes

Small migrations are easier to test, review, monitor, and recover.

# 🗁 PostgreSQL Migration Considerations

PostgreSQL supports transactional DDL for many schema operations, but not every operation can run inside a transaction.

Migration design should account for locks, table size, index creation, and transaction duration.

### 🖆 Transactional Migrations

Many PostgreSQL schema changes can execute inside a transaction.

Example:

```sql
BEGIN;

ALTER TABLE users
ADD COLUMN email VARCHAR(255);

CREATE INDEX idx_users_email
ON users(email);

COMMIT;
```

If an operation fails before the commit, PostgreSQL can roll back the transaction.

### 🖆 Adding Columns Safely

Adding a nullable column without a default is generally a low-impact operation.

```sql
ALTER TABLE users
ADD COLUMN phone_number VARCHAR(30);
```

Adding a column with a volatile default or performing a large data update may have different performance characteristics depending on the PostgreSQL version and operation.

Evaluate the exact migration behavior for the production database version.

### 🖆 Creating Indexes Concurrently

A regular index creation can block certain concurrent operations while it runs.

PostgreSQL provides `CREATE INDEX CONCURRENTLY` to reduce interference with normal writes.

```sql
CREATE INDEX CONCURRENTLY idx_users_email
ON users(email);
```

Important characteristics:

* It permits normal inserts, updates, and deletes during most of the operation.
* It requires additional work and may take longer than a regular index build.
* It cannot run inside a transaction block.
* It may leave an invalid index if the operation fails.

Check index validity:

```sql
SELECT
    indexrelid::regclass AS index_name,
    indisvalid
FROM pg_index
WHERE indexrelid = 'idx_users_email'::regclass;
```

### 🖆 Adding Constraints Without Immediate Validation

PostgreSQL supports adding certain constraints as `NOT VALID`.

Example:

```sql
ALTER TABLE users
ADD CONSTRAINT users_email_not_empty
CHECK (email <> '')
NOT VALID;
```

The constraint is enforced for new or modified rows, while existing rows are not immediately scanned for validation.

Validate it separately:

```sql
ALTER TABLE users
VALIDATE CONSTRAINT users_email_not_empty;
```

This can reduce the impact of introducing constraints on large tables.

### 🖆 Lock Timeouts

Schema changes can wait for database locks.

Configure a lock timeout to prevent a migration from waiting indefinitely.

```sql
SET lock_timeout = '5s';

ALTER TABLE users
ADD COLUMN phone_number VARCHAR(30);
```

If the required lock cannot be acquired within the configured time, the statement fails.

The migration system should handle that failure safely and retry only when appropriate.

# 🗁 Data Backfilling

Backfilling means populating newly introduced or previously empty fields using existing database records.

It is common during expand-and-contract migrations.

### 🖆 Simple Backfill

```sql
UPDATE users
SET email_verified = false
WHERE email_verified IS NULL;
```

For a small table, a single update may be sufficient.

For a large table, updating every record in one transaction can create:

* Excessive write-ahead log generation.
* Long-running transactions.
* Table and row contention.
* Increased replication lag.
* Large rollback costs.
* Increased storage pressure.

### 🖆 Batch Backfilling

A batch approach processes a limited number of records at a time.

Example using PostgreSQL:

```sql
WITH batch AS (
    SELECT id
    FROM users
    WHERE email_verified IS NULL
    ORDER BY id
    LIMIT 1000
)
UPDATE users AS u
SET email_verified = false
FROM batch
WHERE u.id = batch.id;
```

Run the statement repeatedly until no qualifying records remain.

A production backfill should also include:

* Progress tracking.
* Retry handling.
* Rate limiting.
* Monitoring.
* A completion condition.
* Safe behavior when executed more than once.

### 🖆 Application-Level Backfill

Some transformations require application logic.

A worker can process records in batches and apply business rules that are difficult to express safely in SQL.

This approach is useful when transformations involve multiple tables, external services, or complex validation.

Avoid making a backfill depend on external side effects unless those operations are designed to be retry-safe.

# 🗁 Database Locking and Migration Performance

Schema migrations can acquire database locks that interfere with production traffic.

### 🖆 Table Locks

Some schema changes require strong table locks.

For example, operations that rewrite large tables or modify certain constraints can temporarily block concurrent activity.

### 🖆 Long-Running Transactions

Long-running transactions may prevent cleanup of obsolete row versions and contribute to database bloat.

Avoid keeping migration transactions open while performing unrelated work.

### 🖆 Migration Performance Checklist

Before executing a production migration:

* Check the table size.
* Identify required lock levels.
* Estimate execution time.
* Review index creation behavior.
* Check available disk space.
* Consider replication lag.
* Inspect active transactions.
* Test against production-like data volumes.
* Define lock and statement timeouts.
* Prepare a recovery strategy.

# 🗁 Migration Tools

Migration tools maintain schema history and automate database changes.

### 🖆 Knex.js

Knex.js provides SQL query building and migration functionality for JavaScript applications.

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
        table.string("email", 255).unique();
        table.timestamps(true, true);
    });
}

export async function down(knex) {
    await knex.schema.dropTableIfExists("users");
}
```

Run migrations:

```bash
npx knex migrate:latest
```

Roll back the latest migration batch:

```bash
npx knex migrate:rollback
```

Check migration status:

```bash
npx knex migrate:status
```

### 🖆 Prisma Migrate

Prisma Migrate manages schema changes using migration files.

Create a migration:

```bash
npx prisma migrate dev --name add_user_email
```

Apply pending migrations in production:

```bash
npx prisma migrate deploy
```

Inspect migration status:

```bash
npx prisma migrate status
```

Prisma stores migration history in the database and tracks applied migrations.

### 🖆 Sequelize Migrations

Sequelize provides migration support through Sequelize CLI.

Create a migration:

```bash
npx sequelize-cli migration:generate --name create-users
```

Run migrations:

```bash
npx sequelize-cli db:migrate
```

Undo the latest migration:

```bash
npx sequelize-cli db:migrate:undo
```

### 🖆 Flyway

Flyway is a database migration tool that supports SQL-based and programmatic migrations.

Typical SQL migration:

```text
V1__create_users.sql
V2__add_user_email.sql
V3__create_orders.sql
```

Run migrations:

```bash
flyway migrate
```

Inspect migration history:

```bash
flyway info
```

### 🖆 Liquibase

Liquibase manages database changes through structured change definitions.

It supports formats such as:

* XML.
* YAML.
* JSON.
* SQL.

Example XML changeset:

```xml
<databaseChangeLog
    xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="
      http://www.liquibase.org/xml/ns/dbchangelog
      http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-4.0.xsd">

    <changeSet id="001" author="developer">
        <createTable tableName="users">
            <column name="id" type="BIGINT" autoIncrement="true">
                <constraints primaryKey="true" nullable="false"/>
            </column>

            <column name="name" type="VARCHAR(100)">
                <constraints nullable="false"/>
            </column>
        </createTable>
    </changeSet>

</databaseChangeLog>
```

### 🖆 Migration Tool Comparison

| Tool | Ecosystem | Common Use |
|---|---|---|
| Knex.js | Node.js | SQL migrations and query building |
| Prisma Migrate | Node.js / TypeScript | Schema-driven application migrations |
| Sequelize CLI | Node.js | Sequelize model migrations |
| Flyway | Java and multiple database environments | Versioned SQL migrations |
| Liquibase | Java and multiple database environments | Structured database change management |

# 🗁 Database Migration in CI/CD

Database migrations can be integrated into automated deployment pipelines.

The pipeline should validate migrations before production execution.

### 🖆 CI/CD Migration Workflow

```mermaid id="h8n2qw"
flowchart TD
    A[Developer Creates Migration] --> B[Commit to Version Control]
    B --> C[CI Pipeline Starts]
    C --> D[Run Tests]
    D --> E[Create Test Database]
    E --> F[Apply Migrations]
    F --> G[Validate Schema and Data]
    G --> H{Validation Passed?}
    H -->|No| I[Fail Pipeline]
    H -->|Yes| J[Build Application]
    J --> K[Deploy to Staging]
    K --> L[Validate Staging]
    L --> M[Production Approval]
    M --> N[Apply Production Migration]
    N --> O[Deploy Application]
    O --> P[Monitor Production]
```

### 🖆 Example GitHub Actions Workflow

```yaml
name: Application Deployment

on:
  push:
    branches:
      - main

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Validate migrations
        run: npm run db:migrate:test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    environment: production

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 22

      - name: Install dependencies
        run: npm ci

      - name: Run production migrations
        run: npm run db:migrate:deploy
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}

      - name: Deploy application
        run: ./scripts/deploy.sh
```

The example assumes the project defines the migration scripts and deployment command.

For zero-downtime deployments, the migration must be backward-compatible with the currently running application.

A migration should not automatically be considered safe merely because it passes a test environment.

# 🗁 Migration Rollback and Recovery

Rollback planning is an important part of database deployment.

However, database rollback is more complicated than application rollback.

### 🖆 Application Rollback

Application rollback restores a previous application version.

It does not necessarily reverse database changes.

### 🖆 Schema Rollback

A schema rollback reverses a database structure change when the operation is safely reversible.

Example:

```sql
ALTER TABLE users
DROP COLUMN phone_number;
```

This is safe only if the column can be removed without losing required information.

### 🖆 Forward Fix

A forward fix introduces a new migration to correct a previous migration.

This is often preferable to reversing a destructive production change.

Example:

```sql
ALTER TABLE users
ADD COLUMN email_verified BOOLEAN NOT NULL DEFAULT false;
```

### 🖆 Recovery Strategies

| Strategy | Purpose |
|---|---|
| Down migration | Reverse a reversible schema change |
| Forward migration | Correct a previous database change |
| Backup restoration | Recover database state from a backup |
| Point-in-time recovery | Restore database to an earlier point in time |
| Application rollback | Restore compatible application code |
| Data repair | Correct inconsistent or transformed records |

### 🖆 Application and Database Compatibility

Before rolling back an application, verify that the older application version can operate with the current database schema.

A newer schema should remain compatible with the older application during the rollback window whenever possible.

# 🗁 Database Migration Testing

Migration tests verify that database changes produce the expected result.

### 🖆 Fresh Database Test

Start with an empty database and apply all migrations.

Verify:

* All tables exist.
* Columns have expected types.
* Constraints are correct.
* Indexes are present.
* Relationships are valid.

### 🖆 Existing Database Test

Start with a database containing representative existing records.

Apply the new migration and verify that:

* Existing records remain intact.
* New columns contain expected values.
* Data transformations are correct.
* Constraints are enforced.
* Existing application queries still work.

### 🖆 Rollback Test

Where a down migration exists:

1. Apply the migration.
2. Verify the result.
3. Roll back the migration.
4. Verify the previous schema.
5. Reapply the migration.

Remember that schema rollback tests do not prove that lost production data can be recovered.

### 🖆 Production-Like Testing

Use realistic data volumes and representative workloads.

A migration that completes in milliseconds on a development database may take much longer on a production table containing millions of rows.

# 🗁 Database Migration Best Practices

### 🖆 Version-Control Every Migration

Store migration files in the application repository or a dedicated database repository.

### 🖆 Make Migrations Small

Prefer multiple focused migrations over one large collection of unrelated changes.

### 🖆 Preserve Existing Data

Avoid destructive operations without a documented recovery plan.

### 🖆 Use Expand-and-Contract

Keep old and new application versions compatible during rolling deployments.

### 🖆 Test on Production-Like Data

Evaluate migration duration, locking, and resource usage before production execution.

### 🖆 Use Transactions Where Appropriate

Group compatible schema operations into transactions when supported.

### 🖆 Avoid Long-Running Locks

Use appropriate lock timeouts and operational scheduling.

### 🖆 Backfill in Batches

Avoid massive single-transaction updates on large production tables.

### 🖆 Monitor Migration Execution

Track execution time, lock waits, errors, replication lag, and database load.

### 🖆 Avoid Concurrent Migration Races

Ensure only one migration process controls a database migration sequence at a time.

### 🖆 Make Backfills Retry-Safe

Design data transformation jobs so that repeated execution does not corrupt records.

### 🖆 Plan Rollback and Recovery

Document whether a failed deployment requires a down migration, forward fix, backup restoration, or application rollback.

### 🖆 Remove Legacy Structures Last

Drop old columns and tables only after all application versions and dependent systems have stopped using them.

# 🗁 Practical Exercises

### 🖆 Exercise: Create SQL Migrations

1. Create a PostgreSQL database.
2. Create a users table using a migration.
3. Add an email column in a second migration.
4. Create an email index in a third migration.
5. Apply all migrations.
6. Inspect the schema.
7. Test migration rollback where appropriate.

### 🖆 Exercise: Knex.js Migration

1. Create a Node.js project.
2. Install Knex and PostgreSQL dependencies.
3. Configure the database connection.
4. Generate a users migration.
5. Implement the `up` function.
6. Implement the `down` function.
7. Apply the migration.
8. Inspect the migration history table.

### 🖆 Exercise: Expand-and-Contract

1. Create a users table with a `full_name` column.
2. Add `first_name` and `last_name`.
3. Deploy code that writes to both old and new fields.
4. Backfill existing records.
5. Deploy code that reads from the new fields.
6. Verify all consumers have migrated.
7. Remove the old column in a later deployment.

### 🖆 Exercise: Large Table Backfill

1. Create a table with a large number of records.
2. Add a nullable column.
3. Implement a batch update.
4. Track processing progress.
5. Monitor database resource usage.
6. Test retry behavior.
7. Verify that all eligible records are updated.

### 🖆 Exercise: Zero-Downtime Database Deployment

1. Deploy an application with multiple replicas.
2. Create a backward-compatible schema migration.
3. Apply the schema expansion.
4. Deploy the new application version gradually.
5. Monitor database and application errors.
6. Backfill existing data.
7. Verify that the old schema is no longer required.
8. Apply the contract migration.
9. Test application rollback compatibility.

### 🖆 Exercise: CI/CD Migration Pipeline

1. Create a migration script.
2. Add automated migration tests.
3. Configure a test database in GitHub Actions.
4. Apply migrations during CI.
5. Validate the resulting schema.
6. Add a production migration stage.
7. Configure protected environment approval.
8. Monitor migration execution.

# 🗁 Key Takeaways

* Database migrations manage schema and data changes over time.
* Migration files provide a version-controlled history of database changes.
* Up migrations apply changes, while down migrations attempt to reverse them.
* Not every database operation is safely reversible.
* Expand-and-contract migrations support compatibility between old and new application versions.
* Zero-downtime migrations require careful coordination between schema changes, application deployments, and data backfills.
* PostgreSQL provides transactional DDL for many operations, but some operations have special restrictions.
* `CREATE INDEX CONCURRENTLY` reduces interference with normal database writes.
* Large data transformations should often run in controlled batches.
* Migration tools such as Knex, Prisma Migrate, Flyway, and Liquibase automate migration workflows.
* CI/CD pipelines can validate and execute database migrations.
* Production migrations require monitoring, backup planning, rollback compatibility, and a documented recovery strategy.
