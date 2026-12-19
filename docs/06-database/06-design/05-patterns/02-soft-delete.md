# Soft Delete

Soft deletion is a database design pattern that marks a record as deleted without physically removing it from the database.

Instead of executing a permanent `DELETE`, the application updates a lifecycle field such as `deleted_at` or `is_deleted`.

This approach allows applications to restore records, preserve historical references, support audit requirements, and implement controlled data-retention policies.

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What soft deletion is and how it differs from hard deletion.
* How to implement soft deletion in PostgreSQL.
* How to query active and deleted records.
* How to restore and permanently delete records.
* How to enforce uniqueness among active records.
* How to handle relationships and foreign keys.
* How to implement soft deletion in application code.
* Common performance, security, and data-integrity considerations.

# 🗁 Understanding Soft Delete

### 🖆 Hard Delete

A hard delete physically removes a database row.

```sql
DELETE FROM users
WHERE id = 101;
```

After a successful deletion, the row is no longer available through ordinary queries.

Hard deletion is appropriate when data must be permanently removed and no historical retention is required.

### 🖆 Soft Delete

A soft delete updates a field indicating that the record is no longer active.

```sql
UPDATE users
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 101;
```

The row remains in the database, but the application treats it as deleted.

A normal query excludes deleted records:

```sql
SELECT *
FROM users
WHERE deleted_at IS NULL;
```

A query that includes deleted records can retrieve them:

```sql
SELECT *
FROM users
WHERE id = 101;
```

### 🖆 Soft Delete vs Hard Delete

| Characteristic | Soft Delete | Hard Delete |
| --- | --- | --- |
| Physical row removal | No | Yes |
| Restoration | Usually possible | Not directly |
| Historical retention | Preserved in the row | Removed |
| Storage usage | Continues | Reduced |
| Query complexity | Requires filtering | Simpler |
| Foreign-key behavior | Row remains referenced | Delete rules apply |
| Compliance suitability | Depends on retention policy | Useful for permanent erasure |

Soft deletion is a lifecycle-management strategy, not a replacement for every form of data deletion.

# 🗁 Designing Soft Delete Fields

### 🖆 Using `deleted_at`

A nullable timestamp is a flexible approach.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Interpretation:

* `deleted_at IS NULL`: Active record.
* `deleted_at IS NOT NULL`: Soft-deleted record.

Example:

```sql
UPDATE users
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 101;
```

### 🖆 Using `is_deleted`

A Boolean field is another option.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    is_deleted BOOLEAN NOT NULL DEFAULT FALSE
);
```

Soft deletion:

```sql
UPDATE users
SET is_deleted = TRUE
WHERE id = 101;
```

Restoration:

```sql
UPDATE users
SET is_deleted = FALSE
WHERE id = 101;
```

The Boolean approach is simple, but it does not record when deletion occurred.

### 🖆 Choosing Between the Two

| Requirement | Recommended Field |
| --- | --- |
| Track deletion timestamp | `deleted_at` |
| Track active/deleted state only | `is_deleted` |
| Support deletion history | `deleted_at` plus audit log |
| Track who deleted a record | `deleted_at` and `deleted_by` |

For many business applications, `deleted_at` is the more informative default.

# 🗁 Implementing Soft Delete in PostgreSQL

### 🖆 Creating a Table

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    sku VARCHAR(80) NOT NULL,
    price NUMERIC(12, 2) NOT NULL CHECK (price >= 0),
    deleted_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert sample records:

```sql
INSERT INTO products (name, sku, price)
VALUES
    ('Laptop', 'LAP-001', 1200.00),
    ('Keyboard', 'KEY-001', 75.00),
    ('Mouse', 'MOU-001', 25.00);
```

### 🖆 Soft Deleting a Record

```sql
UPDATE products
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 2
  AND deleted_at IS NULL;
```

The additional condition ensures that the operation targets an active record.

Check the affected row count to determine whether a record was actually changed.

### 🖆 Querying Active Records

```sql
SELECT *
FROM products
WHERE deleted_at IS NULL;
```

This should be the default behavior for normal application-facing queries.

### 🖆 Querying Deleted Records

```sql
SELECT *
FROM products
WHERE deleted_at IS NOT NULL;
```

### 🖆 Querying All Records

```sql
SELECT *
FROM products
ORDER BY id;
```

Administrative operations may need access to both active and deleted records.

# 🗁 Restoring Soft-Deleted Records

Restoration changes the deletion marker back to `NULL`.

### 🖆 Restore a Single Record

```sql
UPDATE products
SET deleted_at = NULL
WHERE id = 2
  AND deleted_at IS NOT NULL;
```

### 🖆 Restore Multiple Records

```sql
UPDATE products
SET deleted_at = NULL
WHERE deleted_at >= CURRENT_TIMESTAMP - INTERVAL '7 days';
```

This restores records deleted during the previous seven days.

Use appropriate ownership, authorization, and business-rule checks before performing bulk restoration.

### 🖆 Restore with Validation

A restored record may conflict with an active record.

For example, a product's SKU might have been assigned to another product after the original was deleted.

A restoration workflow should validate applicable constraints before changing the record's status.

# 🗁 Soft Delete and Unique Constraints

One of the most important design considerations is uniqueness.

Suppose a product table has a unique SKU constraint:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku VARCHAR(80) NOT NULL UNIQUE,
    name VARCHAR(150) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

After soft-deleting a product, its SKU remains reserved because the row still exists.

This may prevent a new active product from using that SKU.

### 🖆 Partial Unique Index

PostgreSQL partial unique indexes solve this problem when uniqueness should apply only to active records.

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku VARCHAR(80) NOT NULL,
    name VARCHAR(150) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Create a partial unique index:

```sql
CREATE UNIQUE INDEX uq_products_active_sku
ON products (sku)
WHERE deleted_at IS NULL;
```

Now:

* Active products must have unique SKUs.
* Deleted products can retain their original SKUs.
* A new active product can reuse a SKU from a deleted product.
* Restoring the original product may fail if another active product already uses that SKU.

### 🖆 Partial Index for Active Records

A regular index may contain both active and deleted records.

If most application queries retrieve active products, a partial index can reduce index size and improve relevant queries.

```sql
CREATE INDEX idx_products_active_name
ON products (name)
WHERE deleted_at IS NULL;
```

This index is useful for queries that include the matching predicate:

```sql
SELECT *
FROM products
WHERE deleted_at IS NULL
  AND name ILIKE 'lap%';
```

PostgreSQL must be able to establish that the query predicate implies the partial-index predicate before using the index.

# 🗁 Soft Delete and Foreign-Key Relationships

Soft deletion does not activate foreign-key deletion actions.

A parent row remains physically present, so its child rows can continue referencing it.

Consider a customer and order relationship.

### 🖆 Example Schema

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    deleted_at TIMESTAMPTZ
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id),
    total NUMERIC(12, 2) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Soft-delete a customer:

```sql
UPDATE customers
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 10;
```

The customer's orders remain in the database.

### 🖆 Choosing a Relationship Policy

Different applications need different behaviors.

**Independent child lifecycle**

Keep orders active even when the customer is soft-deleted.

This is useful when financial records must remain available.

**Cascade soft deletion**

Mark related child records as deleted when the parent is deleted.

```sql
BEGIN;

UPDATE customers
SET deleted_at = CURRENT_TIMESTAMP
WHERE id = 10
  AND deleted_at IS NULL;

UPDATE orders
SET deleted_at = CURRENT_TIMESTAMP
WHERE customer_id = 10
  AND deleted_at IS NULL;

COMMIT;
```

**Restrict parent deletion**

Reject a parent soft-delete operation while active child records exist.

```sql
SELECT EXISTS (
    SELECT 1
    FROM orders
    WHERE customer_id = 10
      AND deleted_at IS NULL
);
```

The application can use this result to enforce its business rule.

### 🖆 Important Relationship Considerations

* A foreign key validates physical row existence, not active status.
* `ON DELETE CASCADE` does not execute when a row is soft-deleted with `UPDATE`.
* Cascading soft deletion requires application logic, a database trigger, or a dedicated workflow.
* Restoring a parent does not automatically restore its children.
* Historical child records may need to remain available even when their parent is inactive.

Choose lifecycle behavior according to the meaning of the relationship, not merely its foreign-key structure.

# 🗁 Application-Level Implementation

Soft deletion should be consistently applied across application operations.

### 🖆 Node.js with PostgreSQL

Using the `pg` package:

```javascript
import pg from "pg";

const pool = new pg.Pool({
    connectionString: process.env.DATABASE_URL
});

export async function deleteProduct(productId) {
    const result = await pool.query(
        `
        UPDATE products
        SET deleted_at = CURRENT_TIMESTAMP
        WHERE id = $1
          AND deleted_at IS NULL
        RETURNING id, name, deleted_at
        `,
        [productId]
    );

    return result.rows[0] ?? null;
}
```

The function:

* Uses parameterized SQL.
* Updates only active records.
* Returns the updated record.
* Returns `null` when no active matching record exists.

### 🖆 Retrieving Active Products

```javascript
export async function getProducts() {
    const result = await pool.query(
        `
        SELECT id, name, sku, price
        FROM products
        WHERE deleted_at IS NULL
        ORDER BY id
        `
    );

    return result.rows;
}
```

### 🖆 Restoring a Product

```javascript
export async function restoreProduct(productId) {
    const result = await pool.query(
        `
        UPDATE products
        SET deleted_at = NULL
        WHERE id = $1
          AND deleted_at IS NOT NULL
        RETURNING id, name
        `,
        [productId]
    );

    return result.rows[0] ?? null;
}
```

The database can reject restoration when a partial unique index or another constraint would be violated. The application should handle that error appropriately.

# 🗁 Centralizing Active-Record Filtering

A common problem is forgetting to exclude deleted records.

For example:

```sql
SELECT *
FROM products;
```

This query returns both active and deleted records.

A missing filter can expose deleted data in APIs, reports, or administrative screens.

### 🖆 Database Views

A view can provide a reusable active-record query.

```sql
CREATE VIEW active_products AS
SELECT
    id,
    name,
    sku,
    price,
    created_at
FROM products
WHERE deleted_at IS NULL;
```

Application query:

```sql
SELECT *
FROM active_products;
```

A view can improve consistency, but it is not an authorization boundary by itself. Permissions on the underlying tables and view must be configured appropriately.

### 🖆 Repository-Level Filtering

Another approach is to centralize filtering in the application's data-access layer.

```javascript
export const productRepository = {
    async findAll(client = pool) {
        const result = await client.query(
            `
            SELECT *
            FROM products
            WHERE deleted_at IS NULL
            `
        );

        return result.rows;
    },

    async findById(id, client = pool) {
        const result = await client.query(
            `
            SELECT *
            FROM products
            WHERE id = $1
              AND deleted_at IS NULL
            `,
            [id]
        );

        return result.rows[0] ?? null;
    }
};
```

Centralization reduces duplicated query conditions and makes the default behavior easier to enforce.

### 🖆 Administrative Queries

Administrative functionality may intentionally include deleted records.

Expose that capability through a separate, permission-controlled operation rather than silently changing the default repository behavior.

# 🗁 Soft Delete with Audit Information

Soft deletion often works together with audit fields.

A richer table can record who deleted a record and when.

```sql
ALTER TABLE products
ADD COLUMN deleted_by BIGINT,
ADD COLUMN deletion_reason TEXT;
```

A deletion operation:

```sql
UPDATE products
SET
    deleted_at = CURRENT_TIMESTAMP,
    deleted_by = 25,
    deletion_reason = 'Discontinued product'
WHERE id = 10
  AND deleted_at IS NULL;
```

If `deleted_by` references a users table, consider what should happen when that user account is later removed or anonymized.

A deletion timestamp and user ID provide useful metadata, but they do not create an immutable audit history.

For important business events, maintain a separate audit log.

# 🗁 Permanent Deletion and Retention Policies

Soft-deleted records can accumulate indefinitely.

A retention policy determines when records should be permanently removed.

### 🖆 Permanently Delete Old Records

```sql
DELETE FROM products
WHERE deleted_at < CURRENT_TIMESTAMP - INTERVAL '90 days';
```

This removes records that have been soft-deleted for more than 90 days.

### 🖆 Batch Deletion

For large tables, deleting everything in one transaction may cause substantial locking, WAL generation, and replication pressure.

Process records in batches:

```sql
WITH deletion_batch AS (
    SELECT id
    FROM products
    WHERE deleted_at < CURRENT_TIMESTAMP - INTERVAL '90 days'
    ORDER BY deleted_at
    LIMIT 1000
)
DELETE FROM products AS p
USING deletion_batch AS b
WHERE p.id = b.id
RETURNING p.id;
```

Run this statement repeatedly until no eligible rows remain.

### 🖆 Retention Policy Considerations

* Define how long deleted records must remain recoverable.
* Consider legal, contractual, and regulatory retention requirements.
* Decide whether child records must be permanently deleted first.
* Preserve required financial and audit records.
* Consider backups and replicas when planning permanent erasure.
* Record permanent-deletion operations when operational auditing is required.

A soft-delete mechanism must not be treated as proof that data has been permanently erased.

# 🗁 Common Soft Delete Problems

### 🖆 Forgetting the Active-Record Filter

**Problem:** Deleted records appear in ordinary API responses.

**Solution:** Centralize active-record filtering in repositories, query builders, or carefully permissioned database views.

### 🖆 Unique Constraint Conflicts

**Problem:** A deleted record prevents reuse of a unique value.

**Solution:** Use a partial unique index when uniqueness applies only to active records.

### 🖆 Restoration Conflicts

**Problem:** A record cannot be restored because another active record now uses its unique value.

**Solution:** Validate conflicts and define a restoration policy.

### 🖆 Unexpected Relationship Behavior

**Problem:** Developers expect `ON DELETE CASCADE` to run during soft deletion.

**Solution:** Implement an explicit lifecycle workflow for dependent records.

### 🖆 Unbounded Storage Growth

**Problem:** Deleted rows remain forever and increase storage and maintenance costs.

**Solution:** Define retention periods and permanent-deletion procedures.

### 🖆 Inconsistent Application Behavior

**Problem:** Some endpoints filter deleted records while others do not.

**Solution:** Centralize the policy and test every data-access path.

### 🖆 Confusing Soft Delete with Security

**Problem:** Developers assume a deleted record cannot be accessed.

**Solution:** Enforce authorization and data-access rules independently of deletion status.

# 🗁 Best Practices

* Prefer a nullable `deleted_at` timestamp when deletion time matters.
* Use `TIMESTAMPTZ` for timestamps representing real-world instants.
* Make active-record filtering the default application behavior.
* Use partial unique indexes when uniqueness applies only to active rows.
* Define how parent and child records behave during deletion and restoration.
* Perform multi-record lifecycle changes inside transactions.
* Restrict restoration and permanent deletion to authorized operations.
* Record deletion metadata when required by business rules.
* Establish an explicit retention policy.
* Monitor the size and maintenance requirements of tables containing many deleted rows.
* Test restoration conflicts and concurrent deletion operations.
* Keep audit history separate when historical event tracking is required.
* Evaluate database permissions and row-level security independently of soft-delete filtering.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a Soft-Delete Table

Create a `categories` table containing:

* `id`
* `name`
* `slug`
* `deleted_at`
* `created_at`

Requirements:

* Use an identity primary key.
* Make `name` and `slug` required.
* Use `TIMESTAMPTZ` for timestamps.
* Enforce unique slugs among active categories.

### 🖆 Exercise: Implement Lifecycle Operations

Write SQL statements to:

* Insert a category.
* Retrieve active categories.
* Soft-delete a category.
* Retrieve deleted categories.
* Restore a category.
* Permanently delete categories older than 180 days.

### 🖆 Exercise: Handle Relationships

Create `categories` and `products` tables with a one-to-many relationship.

Implement a workflow that:

* Prevents deleting a category while it has active products.
* Allows historical products to remain associated with deleted categories.
* Restores a category without automatically restoring its products.

### 🖆 Exercise: Application Integration

Build a Node.js repository containing:

* `findAllActive()`
* `findByIdActive(id)`
* `softDelete(id)`
* `restore(id)`
* `findDeleted()`
* `permanentlyDeleteExpired()`

Use parameterized SQL and handle unique-constraint violations.

# 🗁 Knowledge Check

### 🖆 Questions

* What is the difference between soft deletion and hard deletion?
* Why is `deleted_at` often more informative than `is_deleted`?
* Why does a foreign key remain valid after soft deletion?
* Why does `ON DELETE CASCADE` not execute during a soft delete?
* What problem does a partial unique index solve?
* Why can restoring a record fail?
* Why should active-record filtering be centralized?
* Why is a retention policy necessary?
* Does soft deletion guarantee permanent data removal?
* Why should soft deletion and authorization be handled separately?

### 🖆 Answers

* Soft deletion marks a record as deleted while retaining its row; hard deletion physically removes the row.
* `deleted_at` records both deletion state and deletion time.
* The referenced parent row still physically exists.
* `ON DELETE CASCADE` responds to a physical `DELETE`, not an `UPDATE`.
* It enforces uniqueness only for rows satisfying the index predicate.
* A restored record may violate a unique constraint or another business rule.
* Centralization reduces inconsistent filtering and accidental exposure.
* Deleted records otherwise accumulate indefinitely.
* No. Soft deletion retains data rather than permanently erasing it.
* Deletion status is a lifecycle property, while authorization determines who may access data.

# 🗁 Key Takeaways

* Soft deletion preserves records by marking them inactive instead of physically removing them.
* A nullable `deleted_at` column is a common implementation.
* Normal application queries should exclude deleted records by default.
* PostgreSQL partial indexes are especially useful for active-record uniqueness and query optimization.
* Foreign-key constraints do not understand soft-deletion state.
* Cascading deletion and restoration require explicit lifecycle rules.
* Application repositories and database views can help centralize filtering.
* Permanent deletion should follow a deliberate retention policy.
* Soft deletion is not a substitute for authorization, auditing, or permanent data-erasure procedures.

# 🗁 Further Reading

* PostgreSQL Documentation — Constraints: <https://www.postgresql.org/docs/current/ddl-constraints.html>
* PostgreSQL Documentation — Partial Indexes: <https://www.postgresql.org/docs/current/indexes-partial.html>
* PostgreSQL Documentation — Data Manipulation: <https://www.postgresql.org/docs/current/dml.html>
* PostgreSQL Documentation — Transactions: <https://www.postgresql.org/docs/current/tutorial-transactions.html>
* PostgreSQL Documentation — Row Security Policies: <https://www.postgresql.org/docs/current/ddl-rowsecurity.html>
