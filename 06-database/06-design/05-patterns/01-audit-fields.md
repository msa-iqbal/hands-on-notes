# Database Audit Fields

Audit fields are database columns that record information about the creation, modification, deletion, and ownership of records.

They help applications understand when data was created, who created it, when it was modified, and who performed the modification.

Audit fields are commonly used in:

* Enterprise applications.
* E-commerce platforms.
* Content management systems.
* Financial systems.
* Human resource management systems.
* Inventory management systems.
* Multi-user business applications.
* Administrative dashboards.

For example, a users table may contain:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    created_by BIGINT,
    updated_by BIGINT
);
```

These additional columns provide a basic record of when and by whom the record was created or modified.

This document explores audit fields, their implementation in PostgreSQL, automatic timestamp management, user attribution, soft deletion, and practical design patterns.

# 🗁 Why Audit Fields Matter

Business applications frequently need to answer questions about the history of stored data.

Examples:

* When was this customer registered?
* Who created this invoice?
* When was this product last updated?
* Who changed the employee's salary?
* When was this account deactivated?
* Which administrator modified this configuration?

Without audit fields, answering these questions may require application logs, external monitoring systems, or additional database history mechanisms.

Audit fields provide useful metadata directly alongside the records they describe.

### 🖆 Benefits of Audit Fields

* **Traceability:** Identify when records were created and modified.
* **Accountability:** Associate operations with application users.
* **Debugging:** Investigate unexpected data changes.
* **Business reporting:** Analyze record creation and modification patterns.
* **Data management:** Identify old or inactive records.
* **Operational visibility:** Understand how records change over time.
* **Compliance support:** Provide useful metadata for audit and governance processes.

Audit fields provide record-level metadata. They do not, by themselves, constitute a complete immutable audit trail.

# 🗁 Common Audit Fields

A typical audit-field design includes several columns.

| Field | Purpose |
| --- | --- |
| `created_at` | When the record was created |
| `updated_at` | When the record was last modified |
| `created_by` | User who created the record |
| `updated_by` | User who last modified the record |
| `deleted_at` | When the record was soft-deleted |
| `deleted_by` | User who soft-deleted the record |

Not every table needs every audit field. Select fields according to the application's requirements.

# 🗁 Timestamp Audit Fields

Timestamp fields record when important database events occur.

### 🖆 created_at

The `created_at` column records the creation time of a record.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

PostgreSQL automatically supplies the current transaction timestamp when the column is omitted.

Example:

```sql
INSERT INTO users (username)
VALUES ('alice');
```

The database supplies `created_at`.

### 🖆 updated_at

The `updated_at` column records the most recent modification time.

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

A default value initializes `updated_at`, but PostgreSQL does not automatically change it on subsequent updates.

This requires application logic or a database trigger.

### 🖆 deleted_at

The `deleted_at` column records when a record was logically deleted.

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMPTZ
);
```

A NULL `deleted_at` indicates that the record has not been soft-deleted.

A non-NULL value indicates the deletion time.

### 🖆 TIMESTAMP vs TIMESTAMPTZ

PostgreSQL provides two commonly used timestamp types:

| Type | Meaning |
| --- | --- |
| `TIMESTAMP` | Timestamp without time-zone semantics |
| `TIMESTAMPTZ` | Timestamp with time-zone-aware instant semantics |

For application audit timestamps, `TIMESTAMPTZ` is generally preferable because it represents an absolute point in time.

PostgreSQL normalizes the stored instant and displays it according to the session time zone. It does not preserve the original time-zone name supplied by the user.

Example:

```sql
CREATE TABLE audit_events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_name TEXT NOT NULL,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

# 🗁 User Attribution Audit Fields

Timestamp fields explain when an operation occurred. User attribution fields help explain who performed it.

### 🖆 created_by

The `created_by` column identifies the user responsible for creating a record.

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,

    created_by BIGINT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT departments_created_by_fkey
        FOREIGN KEY (created_by)
        REFERENCES users(id)
        ON DELETE SET NULL
);
```

### 🖆 updated_by

The `updated_by` column identifies the user responsible for the most recent modification.

```sql
CREATE TABLE departments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,

    created_by BIGINT,
    updated_by BIGINT,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT departments_created_by_fkey
        FOREIGN KEY (created_by)
        REFERENCES users(id)
        ON DELETE SET NULL,

    CONSTRAINT departments_updated_by_fkey
        FOREIGN KEY (updated_by)
        REFERENCES users(id)
        ON DELETE SET NULL
);
```

These columns are useful for administrative applications where multiple users can create and modify the same records.

### 🖆 deleted_by

The `deleted_by` column records the user who performed a soft deletion.

```sql
CREATE TABLE documents (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,

    created_by BIGINT REFERENCES users(id),
    updated_by BIGINT REFERENCES users(id),
    deleted_by BIGINT REFERENCES users(id),

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMPTZ
);
```

When a document is deleted logically, the application can set both deletion fields.

```sql
UPDATE documents
SET
    deleted_at = CURRENT_TIMESTAMP,
    deleted_by = 10,
    updated_at = CURRENT_TIMESTAMP,
    updated_by = 10
WHERE id = 25
  AND deleted_at IS NULL;
```

The application should obtain the acting user's identity from its authenticated request context rather than trusting an arbitrary client-supplied user ID.

# 🗁 Automatically Managing updated_at

Maintaining `updated_at` consistently is important.

There are two common approaches:

* Application-level timestamp management.
* Database-level trigger management.

### 🖆 Application-Level Management

The application explicitly supplies the updated timestamp.

Example using Node.js and PostgreSQL:

```javascript
async function updateProduct(db, productId, name, price) {
    const result = await db.query(
        `
        UPDATE products
        SET
            name = $1,
            price = $2,
            updated_at = CURRENT_TIMESTAMP
        WHERE id = $3
        RETURNING *
        `,
        [name, price, productId]
    );

    return result.rows[0];
}
```

Advantages:

* Timestamp behavior is visible in application code.
* Easy to associate changes with the authenticated user.
* No trigger-specific behavior needs to be understood by every developer.

Disadvantages:

* Every update path must remember to maintain the fields.
* Background jobs and administrative scripts may omit the timestamps.
* Multiple services may implement inconsistent logic.

### 🖆 Database-Level Management with Triggers

PostgreSQL triggers can update `updated_at` automatically whenever a row is modified.

Create a reusable trigger function:

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$;
```

Create a trigger:

```sql
CREATE TRIGGER users_set_updated_at_trg
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

Now update a user:

```sql
UPDATE users
SET username = 'alice_updated'
WHERE id = 1;
```

The trigger automatically assigns the current transaction timestamp to `updated_at`.

### 🖆 Reusing the Trigger Function

The same function can be attached to multiple tables that contain an `updated_at` column.

```sql
CREATE TRIGGER products_set_updated_at_trg
BEFORE UPDATE ON products
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER orders_set_updated_at_trg
BEFORE UPDATE ON orders
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

This avoids duplicating timestamp logic.

### 🖆 CURRENT_TIMESTAMP vs clock_timestamp()

PostgreSQL provides several time functions.

| Function | Behavior |
| --- | --- |
| `CURRENT_TIMESTAMP` | Transaction start time |
| `transaction_timestamp()` | Same as `CURRENT_TIMESTAMP` |
| `statement_timestamp()` | Start time of the current statement |
| `clock_timestamp()` | Actual current wall-clock time when called |

For ordinary audit timestamps, `CURRENT_TIMESTAMP` is often appropriate.

If multiple updates happen within one transaction, they can receive the same timestamp.

Use `clock_timestamp()` when actual wall-clock time at each trigger invocation is specifically required.

# 🗁 Managing Audit Fields with a Reusable Trigger

A reusable trigger can maintain both timestamps and user attribution.

One approach is to provide the authenticated application user through a transaction-local PostgreSQL setting.

### 🖆 Create the Trigger Function

```sql
CREATE OR REPLACE FUNCTION set_audit_fields()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
DECLARE
    actor_id BIGINT;
BEGIN
    actor_id := NULLIF(
        current_setting('app.user_id', TRUE),
        ''
    )::BIGINT;

    IF TG_OP = 'INSERT' THEN
        NEW.created_at := COALESCE(
            NEW.created_at,
            CURRENT_TIMESTAMP
        );

        NEW.updated_at := COALESCE(
            NEW.updated_at,
            NEW.created_at
        );

        NEW.created_by := COALESCE(
            NEW.created_by,
            actor_id
        );

        NEW.updated_by := COALESCE(
            NEW.updated_by,
            actor_id
        );

    ELSIF TG_OP = 'UPDATE' THEN
        NEW.created_at := OLD.created_at;
        NEW.created_by := OLD.created_by;

        NEW.updated_at := CURRENT_TIMESTAMP;

        NEW.updated_by := COALESCE(
            actor_id,
            OLD.updated_by
        );
    END IF;

    RETURN NEW;
END;
$$;
```

This example preserves creation metadata during updates and maintains modification metadata.

In a production system, decide whether client-supplied creation metadata should be accepted. Many systems instead always overwrite creation fields on insertion.

### 🖆 Attach the Trigger

```sql
CREATE TRIGGER users_audit_fields_trg
BEFORE INSERT OR UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION set_audit_fields();
```

The same function can be attached to other tables that share the expected audit columns.

### 🖆 Set the Acting User in a Transaction

```sql
BEGIN;

SELECT set_config('app.user_id', '42', TRUE);

UPDATE users
SET username = 'updated_username'
WHERE id = 1;

COMMIT;
```

The third argument to `set_config` makes the setting transaction-local.

This is important when using connection pools because session state can otherwise leak between requests.

The application must establish the user context from trusted authentication information. A database setting is attribution metadata, not independent proof of identity: a database role that can set it may be able to provide a different value.

For stronger auditing, restrict database permissions and use trusted application or database-level mechanisms appropriate to the security requirements.

# 🗁 Soft Delete Audit Fields

Soft deletion marks records as deleted without physically removing them.

Instead of executing:

```sql
DELETE FROM users
WHERE id = 10;
```

The application updates the deletion metadata:

```sql
UPDATE users
SET
    deleted_at = CURRENT_TIMESTAMP,
    deleted_by = 42
WHERE id = 10
  AND deleted_at IS NULL;
```

The row remains stored in the database.

### 🖆 Query Active Records

```sql
SELECT *
FROM users
WHERE deleted_at IS NULL;
```

### 🖆 Query Deleted Records

```sql
SELECT *
FROM users
WHERE deleted_at IS NOT NULL;
```

### 🖆 Restore a Soft-Deleted Record

```sql
UPDATE users
SET
    deleted_at = NULL,
    deleted_by = NULL
WHERE id = 10
  AND deleted_at IS NOT NULL;
```

A production restore operation should also update modification metadata when required.

### 🖆 Indexing Soft-Deleted Records

If most queries retrieve active records, a partial index may improve performance.

```sql
CREATE INDEX users_active_email_idx
ON users(email)
WHERE deleted_at IS NULL;
```

This index contains only rows that have not been soft-deleted.

### 🖆 Unique Values and Soft Deletion

Suppose email addresses must be unique among active users, but deleted accounts may retain their historical email addresses.

A normal unique constraint on `email` would prevent reuse even after soft deletion.

A partial unique index can enforce uniqueness only for active records:

```sql
CREATE UNIQUE INDEX users_active_email_uidx
ON users(email)
WHERE deleted_at IS NULL;
```

This changes the business rule from global uniqueness to active-record uniqueness.

Consider account recovery, historical records, and identity requirements before adopting this approach.

### 🖆 Soft Delete Considerations

Soft deletion introduces additional complexity:

* Queries must consistently exclude deleted records.
* Unique constraints may require partial indexes.
* Relationships may reference deleted records.
* Storage usage increases.
* Restoration behavior must be defined.
* Retention and permanent deletion policies are still necessary.

Soft deletion should be used when the application has a real recovery, historical, or lifecycle requirement.

# 🗁 Audit Fields vs Audit Logs

Audit fields and audit logs serve different purposes.

### 🖆 Audit Fields

Audit fields describe the current record's lifecycle metadata.

Example:

```text
id: 100
name: Alice
created_at: 2026-01-10 08:00:00+00
updated_at: 2026-03-15 11:30:00+00
updated_by: 42
```

They answer questions such as:

* When was this record created?
* Who last modified it?
* When was it last updated?

They do not preserve every previous version.

### 🖆 Audit Logs

Audit logs record individual operations or changes over time.

Example:

```text
event_id | record_id | action | actor_id | occurred_at
---------|-----------|--------|----------|---------------------
1        | 100       | CREATE | 10       | 2026-01-10 08:00:00
2        | 100       | UPDATE | 42       | 2026-02-12 09:30:00
3        | 100       | UPDATE | 42       | 2026-03-15 11:30:00
```

Audit logs can record:

* Who performed an operation.
* What action occurred.
* Which record was affected.
* When the operation happened.
* Previous and new values.
* Request or correlation identifiers.

### 🖆 Comparison

| Feature | Audit fields | Audit logs |
| --- | --- | --- |
| Current creation time | Yes | Can record |
| Last modification time | Yes | Can derive |
| Last modifying user | Yes | Can derive |
| Complete change history | No | Yes, if designed to capture it |
| Previous values | No | Can store |
| Storage overhead | Low | Higher |
| Implementation complexity | Low to moderate | Moderate to high |

Use audit fields for basic lifecycle metadata.

Use audit logs when the application needs detailed change history, accountability, or reconstruction of previous states.

# 🗁 Creating an Audit Log Table

A separate audit log table can store historical events.

### 🖆 Basic Audit Log Schema

```sql
CREATE TABLE audit_logs (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,

    table_name VARCHAR(100) NOT NULL,
    record_id TEXT NOT NULL,

    action VARCHAR(20) NOT NULL,

    actor_id BIGINT,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    old_values JSONB,
    new_values JSONB,

    CONSTRAINT audit_logs_action_check
        CHECK (action IN ('INSERT', 'UPDATE', 'DELETE'))
);
```

`record_id` is stored as text because different tables may use different primary key types.

### 🖆 Example Audit Log Record

```sql
INSERT INTO audit_logs (
    table_name,
    record_id,
    action,
    actor_id,
    old_values,
    new_values
)
VALUES (
    'users',
    '100',
    'UPDATE',
    42,
    '{"username": "alice"}'::JSONB,
    '{"username": "alice_updated"}'::JSONB
);
```

### 🖆 Query Audit History

```sql
SELECT
    table_name,
    record_id,
    action,
    actor_id,
    occurred_at,
    old_values,
    new_values
FROM audit_logs
WHERE table_name = 'users'
  AND record_id = '100'
ORDER BY occurred_at DESC;
```

### 🖆 Audit Log Design Considerations

* Store enough information to identify the affected record.
* Use a consistent event structure.
* Record actor identity when available.
* Capture relevant before-and-after values.
* Avoid storing unnecessary sensitive information.
* Consider retention and archival policies.
* Protect audit records from unauthorized modification.
* Index frequently queried audit attributes.
* Consider partitioning for high-volume audit tables.

A table named `audit_logs` is not automatically tamper-proof. Strong audit requirements may need restricted permissions, append-only write paths, external log storage, or additional integrity mechanisms.

# 🗁 Database Audit Fields with Node.js

Applications commonly populate audit fields using authenticated request context.

Consider an Express application using PostgreSQL.

### 🖆 Database Table

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,

    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    created_by BIGINT REFERENCES users(id),
    updated_by BIGINT REFERENCES users(id)
);
```

### 🖆 Insert a Product

```javascript
async function createProduct(db, product, userId) {
    const result = await db.query(
        `
        INSERT INTO products (
            name,
            price,
            created_by,
            updated_by
        )
        VALUES ($1, $2, $3, $3)
        RETURNING *
        `,
        [
            product.name,
            product.price,
            userId
        ]
    );

    return result.rows[0];
}
```

### 🖆 Update a Product

```javascript
async function updateProduct(db, productId, product, userId) {
    const result = await db.query(
        `
        UPDATE products
        SET
            name = $1,
            price = $2,
            updated_at = CURRENT_TIMESTAMP,
            updated_by = $3
        WHERE id = $4
        RETURNING *
        `,
        [
            product.name,
            product.price,
            userId,
            productId
        ]
    );

    return result.rows[0];
}
```

The `userId` should come from the authenticated server-side request context.

Never assume a user ID supplied directly by an untrusted client represents the authenticated actor.

### 🖆 Using a Transaction-Local Database Context

A connection pool requires particular care when setting audit context.

Use the same database connection for setting the context and executing the update:

```javascript
async function updateProductWithAudit(db, productId, product, userId) {
    const client = await db.connect();

    try {
        await client.query("BEGIN");

        await client.query(
            "SELECT set_config('app.user_id', $1, TRUE)",
            [String(userId)]
        );

        const result = await client.query(
            `
            UPDATE products
            SET
                name = $1,
                price = $2,
                updated_at = CURRENT_TIMESTAMP
            WHERE id = $3
            RETURNING *
            `,
            [
                product.name,
                product.price,
                productId
            ]
        );

        await client.query("COMMIT");

        return result.rows[0];
    } catch (error) {
        await client.query("ROLLBACK");
        throw error;
    } finally {
        client.release();
    }
}
```

The transaction-local setting is reset when the transaction ends.

If a trigger reads `app.user_id`, it can populate `updated_by` automatically.

# 🗁 Common Audit Field Design Mistakes

### 🖆 Forgetting to Update updated_at

A default timestamp only initializes the column.

Use application logic or a trigger for subsequent updates.

### 🖆 Trusting Client-Supplied User IDs

A client can modify request payloads.

Derive actor identity from authenticated server-side context.

### 🖆 Using the Wrong Timestamp Type

For globally meaningful event timestamps, `TIMESTAMPTZ` is generally more appropriate than a timestamp without time-zone semantics.

### 🖆 Treating Audit Fields as a Complete History

`updated_at` and `updated_by` describe only the latest modification.

They do not preserve previous values or every operation.

### 🖆 Overusing Audit Fields

Not every column needs separate metadata, and not every table requires every audit field.

Choose fields based on actual lifecycle and accountability requirements.

### 🖆 Forgetting Connection Pool State

Session-level settings can leak between requests if connections are reused without resetting state.

Prefer transaction-local settings for request-specific audit context.

### 🖆 Ignoring Data Retention

Soft-deleted records and audit logs can grow indefinitely.

Define retention, archival, and permanent deletion policies.

### 🖆 Assuming Triggers Guarantee Complete Auditability

Database owners, privileged roles, trigger changes, and administrative operations may bypass or alter ordinary auditing mechanisms.

Design the security boundary according to the required level of assurance.

# 🗁 Best Practices

* Use `created_at` and `updated_at` for common record lifecycle tracking.
* Use `created_by` and `updated_by` when user attribution is required.
* Use `deleted_at` and `deleted_by` for soft deletion when justified.
* Prefer `TIMESTAMPTZ` for event timestamps.
* Maintain `updated_at` through a consistent application or database mechanism.
* Use transaction-local settings when passing request-specific audit context through PostgreSQL.
* Derive actor identity from trusted authentication context.
* Use foreign keys for actor references when the user lifecycle permits it.
* Use a separate audit log when historical change tracking is required.
* Avoid storing sensitive information unnecessarily in audit records.
* Define retention and archival policies.
* Consider partial indexes for active records.
* Test trigger behavior across inserts, updates, and application transactions.
* Protect audit history with suitable permissions and operational controls.

# 🗁 Exercises

### 🖆 Exercise: Add Audit Fields to Users

Design a users table containing:

* `created_at`
* `updated_at`
* `created_by`
* `updated_by`

Use suitable PostgreSQL data types, defaults, and foreign keys.

### 🖆 Exercise: Create an Automatic Timestamp Trigger

Create a reusable PostgreSQL trigger function that updates `updated_at` before every row update.

Attach it to `users` and `products`.

Verify that the timestamp changes after an update.

### 🖆 Exercise: Implement Soft Deletion

Create a `documents` table with:

* `deleted_at`
* `deleted_by`

Implement:

* Soft deletion.
* Querying active records.
* Querying deleted records.
* Restoring deleted records.
* A partial index for active records.

### 🖆 Exercise: Build an Audit Log

Design an audit log table that records:

* Table name.
* Record identifier.
* Action.
* Actor.
* Timestamp.
* Previous values.
* New values.

Write queries to retrieve the complete change history of a specific record.

### 🖆 Exercise: Node.js Audit Context

Implement a database update operation using a PostgreSQL connection pool.

Requirements:

* Begin a transaction.
* Set the authenticated user ID using `set_config`.
* Update a record.
* Commit or roll back.
* Release the connection.
* Populate `updated_by` using a database trigger.

# 🗁 Knowledge Check

### 🖆 Questions

* What are database audit fields?
* What is the purpose of `created_at`?
* Why does `updated_at` require additional maintenance?
* What is the difference between `TIMESTAMP` and `TIMESTAMPTZ`?
* What information does `created_by` store?
* What is soft deletion?
* How can PostgreSQL automatically update `updated_at`?
* What is the difference between audit fields and audit logs?
* Why should actor identity come from authenticated server-side context?
* Why are transaction-local PostgreSQL settings useful with connection pools?
* What is a partial index, and how can it help with soft deletion?
* Why are audit fields not sufficient for a complete immutable audit trail?

### 🖆 Answers

* They are columns that record record-lifecycle and modification metadata.
* It records when the record was created.
* A default only initializes the value; updates require application logic or a trigger.
* `TIMESTAMP` has no time-zone semantics, while `TIMESTAMPTZ` represents an absolute instant.
* It identifies the user responsible for creating the record.
* Soft deletion marks a record as deleted without physically removing it.
* A `BEFORE UPDATE` trigger can assign a new timestamp.
* Audit fields describe current lifecycle metadata; audit logs preserve individual historical events.
* Client-supplied identifiers can be manipulated and may not represent the authenticated user.
* Transaction-local settings prevent request-specific context from persisting across reused database connections.
* A partial index indexes only rows satisfying its predicate, such as records where `deleted_at IS NULL`.
* They do not preserve every previous value or prevent privileged users from changing the records.

# 🗁 Key Takeaways

* Audit fields provide lifecycle metadata for database records.
* `created_at` and `updated_at` are common timestamp fields.
* `created_by` and `updated_by` provide user attribution.
* `deleted_at` and `deleted_by` support soft deletion.
* PostgreSQL triggers can maintain audit timestamps automatically.
* Application-level audit logic should use trusted authentication context.
* Transaction-local settings help isolate request-specific database context.
* Audit fields and audit logs solve different problems.
* Soft deletion introduces additional query, indexing, and retention requirements.
* Strong audit requirements need appropriate security and tamper-resistance mechanisms.

# 🗁 Further Reading

* [PostgreSQL — Date and Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
* [PostgreSQL — Trigger Functions](https://www.postgresql.org/docs/current/plpgsql-trigger.html)
* [PostgreSQL — CREATE TRIGGER](https://www.postgresql.org/docs/current/sql-createtrigger.html)
* [PostgreSQL — System Information Functions](https://www.postgresql.org/docs/current/functions-info.html)
* [PostgreSQL — CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
