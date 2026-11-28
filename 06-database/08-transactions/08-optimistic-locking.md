# Optimistic Locking

Optimistic locking is a concurrency-control strategy that allows multiple transactions to access the same data without acquiring long-lived exclusive locks during the initial read operation.

Instead of preventing concurrent modifications in advance, optimistic locking detects whether another transaction has modified the data before an update is committed.

If the data has changed since it was read, the application detects the conflict and decides whether to retry, reject, or resolve the operation.

Optimistic locking is particularly useful in applications where concurrent updates are relatively uncommon and transactions should not hold database locks while users interact with the application.

# 🗁 What Is Optimistic Locking?

Optimistic locking assumes that concurrent conflicts are relatively uncommon.

An application reads a record and remembers its current version.

When it later updates the record, it checks whether the version is still the same.

If the version matches, the update succeeds and increments the version.

If the version differs, another transaction has modified the record, so the update affects no rows.

Example:

```text
Initial record:
    Product price = 100
    Version = 1

Transaction A reads:
    Price = 100
    Version = 1

Transaction B reads:
    Price = 100
    Version = 1

Transaction A updates:
    Price = 120
    Version = 2

Transaction B attempts:
    Update using Version = 1

Database:
    Current version = 2
    Expected version = 1

Result:
    Update rejected
    Conflict detected
```

The database does not silently overwrite Transaction A's changes with Transaction B's outdated data.

# 🗁 How Optimistic Locking Works

Optimistic locking generally follows these steps:

* Read the record and its version.
* Allow the application to perform its calculations.
* Submit an update containing the expected version.
* Check whether the update affected exactly one row.
* Increment the version when the update succeeds.
* Handle the conflict when no row is updated.

<text weight="semibold" size="sm">Optimistic locking lifecycle</text>

```text
Read record and version
          |
          v
Perform application work
          |
          v
Submit conditional update
          |
          v
Does the version match?
       /       \
     Yes        No
      |          |
      v          v
Update row    Conflict
Increment     detected
version          |
      |          v
      v       Retry or reject
   Success
```

# 🗁 Version Column Strategy

The most common implementation uses a dedicated version column.

Create a sample table:

```sql
CREATE TABLE products (
    product_id BIGINT PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    version BIGINT NOT NULL DEFAULT 1
);
```

Insert a record:

```sql
INSERT INTO products (
    product_id,
    product_name,
    price
)
VALUES (
    101,
    'Mechanical Keyboard',
    100.00
);
```

The initial version is automatically set to `1`.

Read the record:

```sql
SELECT
    product_id,
    product_name,
    price,
    version
FROM products
WHERE product_id = 101;
```

Example result:

```text
product_id | product_name        | price  | version
-----------+---------------------+--------+--------
101        | Mechanical Keyboard | 100.00 | 1
```

The application stores the returned version alongside the data it intends to update.

# 🗁 Conditional UPDATE

The core optimistic-locking operation is a conditional update.

```sql
UPDATE products
SET
    price = 120.00,
    version = version + 1
WHERE product_id = 101
  AND version = 1
RETURNING
    product_id,
    price,
    version;
```

If the current version is still `1`, the update succeeds.

The new version becomes `2`.

Example result:

```text
product_id | price  | version
-----------+--------+--------
101        | 120.00 | 2
```

If another transaction has already changed the version, the update returns no rows.

The application should interpret that result as a concurrency conflict, provided the record was expected to exist and the operation was otherwise valid.

# 🗁 Detecting Conflicts with Row Count

Applications often use the affected-row count to determine whether an optimistic update succeeded.

Example using PostgreSQL:

```sql
UPDATE products
SET
    price = 120.00,
    version = version + 1
WHERE product_id = 101
  AND version = 1;
```

In Node.js using the `pg` package:

```javascript
const result = await client.query(
  `
  UPDATE products
  SET
      price = $1,
      version = version + 1
  WHERE product_id = $2
    AND version = $3
  RETURNING product_id, price, version
  `,
  [120, 101, 1]
);

if (result.rowCount === 0) {
  throw new Error(
    "Record was modified or no longer exists"
  );
}

console.log(result.rows[0]);
```

The application should distinguish between a missing record and a version conflict when the business workflow needs that distinction.

# 🗁 Optimistic Locking with PostgreSQL Transactions

An optimistic update does not always require a separate explicit transaction.

A single conditional `UPDATE` statement is atomic.

For example:

```sql
UPDATE products
SET
    price = 120.00,
    version = version + 1
WHERE product_id = 101
  AND version = 1;
```

PostgreSQL coordinates concurrent updates to the row.

If another transaction updates the same row first, PostgreSQL waits when necessary and re-evaluates the update condition against the current row version under `READ COMMITTED`.

If the expected version no longer matches, the second update affects no rows.

For a workflow involving multiple database statements, use an explicit transaction:

```sql
BEGIN;

UPDATE products
SET
    price = 120.00,
    version = version + 1
WHERE product_id = 101
  AND version = 1
RETURNING product_id, price, version;

-- Application validates the returned row.

COMMIT;
```

If validation fails, the application can roll back the transaction.

# 🗁 Optimistic Locking with Multiple Users

Consider an administrative application where two users edit the same product.

Both users load the product at version `5`.

<text weight="semibold" size="sm">Concurrent editing scenario</text>

```text
User A                         User B
  |                              |
  v                              v
Reads version 5              Reads version 5
  |                              |
  v                              v
Changes price                Changes product name
  |                              |
  v                              v
Saves update                 Saves update
  |                              |
  v                              |
Version becomes 6               |
  |                              v
  |                         Expected version 5
  |                         Current version 6
  |                              |
  |                              v
  |                         Update rejected
  |                              |
  v                              v
Successful save              Conflict response
```

The second user should receive a meaningful message indicating that the record has changed since it was loaded.

The application can then allow the user to reload the latest version, compare changes, or merge their edits.

# 🗁 Optimistic Locking with Timestamps

A timestamp can sometimes be used as a concurrency token instead of an integer version.

Example schema:

```sql
CREATE TABLE documents (
    document_id BIGINT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    content TEXT,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Read the record:

```sql
SELECT
    document_id,
    title,
    content,
    updated_at
FROM documents
WHERE document_id = 101;
```

Perform a conditional update:

```sql
UPDATE documents
SET
    title = 'Updated Title',
    updated_at = NOW()
WHERE document_id = 101
  AND updated_at = TIMESTAMPTZ '2026-11-27 10:00:00+06';
```

The update succeeds only when the timestamp still matches.

**Limitations of timestamp-based concurrency tokens:**

* Timestamp precision may be insufficient for some workloads.
* Timestamp values can be affected by application-generated time and clock differences.
* A timestamp must change whenever the protected data changes.
* Timestamp equality is more difficult to manage across systems with different precision rules.

An integer version column is usually simpler and more reliable for database-managed optimistic concurrency.

# 🗁 Optimistic Locking with PostgreSQL System Columns

PostgreSQL exposes a system column called `xmin`.

It identifies the transaction that created a particular row version.

Applications can sometimes use `xmin` as a concurrency token.

Example:

```sql
SELECT
    product_id,
    price,
    xmin
FROM products
WHERE product_id = 101;
```

A conditional update can compare the previously observed value:

```sql
UPDATE products
SET price = 150.00
WHERE product_id = 101
  AND xmin = '12345'::xid;
```

However, `xmin` is a PostgreSQL implementation detail, not a general-purpose application version column.

Important limitations:

* It is transaction metadata rather than an application-managed version.
* Transaction ID wraparound and freezing complicate long-term assumptions.
* It does not provide a stable cross-database version contract.
* Applications should not treat it as a permanent unique identifier for a row version.

For most application designs, an explicit version column is preferable.

# 🗁 Optimistic Locking in REST APIs

Optimistic concurrency control is useful for REST APIs where clients retrieve and later update resources.

HTTP provides entity tags (ETags) and conditional requests to support this pattern.

A server can return an ETag:

```http
HTTP/1.1 200 OK
ETag: "product-101-v5"
Content-Type: application/json
```

The client submits an update with `If-Match`:

```http
PUT /api/products/101
If-Match: "product-101-v5"
Content-Type: application/json

{
  "productName": "Mechanical Keyboard",
  "price": 120
}
```

The server checks whether the supplied ETag matches the current resource version.

If the version matches, the update can proceed.

If the version does not match, the server can respond:

```http
HTTP/1.1 412 Precondition Failed
```

`412 Precondition Failed` is the appropriate HTTP response when an `If-Match` precondition evaluates to false.

A `409 Conflict` can also be used for application-level conflicts that are not specifically failed HTTP preconditions.

# 🗁 Optimistic Locking in Node.js and Express

A simplified Express endpoint can implement version-based updates.

```javascript
import express from "express";
import pg from "pg";

const { Pool } = pg;

const app = express();
const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

app.use(express.json());

app.put("/api/products/:id", async (req, res, next) => {
  const productId = Number(req.params.id);
  const { price, version } = req.body;

  if (
    !Number.isSafeInteger(productId) ||
    !Number.isSafeInteger(version) ||
    !Number.isFinite(price) ||
    price < 0
  ) {
    return res.status(400).json({
      message: "Invalid request data",
    });
  }

  try {
    const result = await pool.query(
      `
      UPDATE products
      SET
          price = $1,
          version = version + 1
      WHERE product_id = $2
        AND version = $3
      RETURNING product_id, price, version
      `,
      [price, productId, version]
    );

    if (result.rowCount === 0) {
      const existing = await pool.query(
        `
        SELECT product_id
        FROM products
        WHERE product_id = $1
        `,
        [productId]
      );

      if (existing.rowCount === 0) {
        return res.status(404).json({
          message: "Product not found",
        });
      }

      return res.status(409).json({
        message: "Product was modified by another user",
      });
    }

    return res.status(200).json(result.rows[0]);
  } catch (error) {
    next(error);
  }
});
```

This example demonstrates:

* Version-based conditional updates.
* Atomic version increments.
* Conflict detection.
* Missing-record handling.
* HTTP conflict responses.

The example uses `409 Conflict` for an application-level version conflict. An implementation using `ETag` and `If-Match` should normally use `412 Precondition Failed` when the HTTP precondition fails.

# 🗁 Optimistic Locking in ORM Tools

Many Object-Relational Mapping (ORM) libraries support optimistic concurrency through version columns or equivalent mechanisms.

Common approaches include:

**Prisma**

Prisma supports optimistic concurrency patterns using a version field in an update condition.

Example model:

```prisma
model Product {
  id      Int     @id @default(autoincrement())
  name    String
  price   Decimal
  version Int     @default(1)
}
```

Conditional update:

```javascript
const result = await prisma.product.updateMany({
  where: {
    id: 101,
    version: 1,
  },
  data: {
    price: 120,
    version: {
      increment: 1,
    },
  },
});

if (result.count !== 1) {
  throw new Error("Concurrent modification detected");
}
```

**TypeORM**

TypeORM provides version columns through `@VersionColumn()`.

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  VersionColumn,
} from "typeorm";

@Entity()
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column("decimal")
  price: number;

  @VersionColumn()
  version: number;
}
```

The existence of a version column alone does not guarantee that every update path implements optimistic concurrency validation.

Verify the behavior of the specific ORM operation and version.

**Sequelize**

Sequelize supports optimistic locking through its version option.

```javascript
const Product = sequelize.define(
  "Product",
  {
    name: DataTypes.STRING,
    price: DataTypes.DECIMAL,
  },
  {
    version: true,
  }
);
```

With optimistic locking enabled, Sequelize can detect stale instance updates and raise an `OptimisticLockError`.

ORM behavior varies by operation and version. Review the documentation for the exact API being used.

# 🗁 Optimistic Locking vs Pessimistic Locking

Optimistic and pessimistic locking solve concurrency problems using different strategies.

**Optimistic locking**

* Allows concurrent reads without long-lived exclusive locks.
* Detects conflicts when updates are submitted.
* Uses version numbers or other concurrency tokens.
* Requires conflict handling.
* Works well when conflicts are relatively uncommon.

**Pessimistic locking**

* Acquires locks before modifying protected data.
* Prevents conflicting operations from proceeding while locks are held.
* Can cause waiting and lock contention.
* Works well when conflicts are frequent or the operation requires exclusive coordination.

| Feature | Optimistic locking | Pessimistic locking |
| --- | --- | --- |
| Main strategy | Detect conflicts | Prevent conflicting modifications |
| Typical mechanism | Version column | Database locks |
| Initial read | Usually no explicit row lock | Explicit lock when required |
| Conflict handling | Reject, merge, or retry | Wait, timeout, or reject |
| Lock duration | Usually limited to update statement | Until transaction ends |
| Best suited for | Low-conflict workloads | High-conflict workloads |

# 🗁 When to Use Optimistic Locking

Optimistic locking is useful in systems where records are frequently read but comparatively rarely modified by multiple users at the same time.

Typical use cases include:

* Content management systems.
* Product management dashboards.
* Administrative applications.
* Document editing systems.
* Configuration management.
* Profile updates.
* Inventory administration.
* Collaborative business applications.
* REST APIs with concurrent resource updates.

It is especially useful when users may spend considerable time editing a record before submitting an update.

Holding a database transaction open while a user edits a form would be inefficient and risky.

A version token allows the application to detect whether the record changed during that editing period.

# 🗁 When Optimistic Locking Is Not Ideal

Optimistic locking may be less appropriate when many transactions frequently update the same records.

Examples:

* Highly contested inventory counters.
* Popular product stock records during flash sales.
* Financial accounts with heavy concurrent activity.
* Shared resource allocation.
* Extremely high-contention counters.

In these situations, frequent conflicts may cause excessive retries and poor application performance.

Consider alternatives such as:

* Atomic conditional updates.
* Pessimistic row locking.
* Queue-based processing.
* Partitioning workloads.
* Redesigning hot records.

# 🗁 Optimistic Locking and Database Constraints

Optimistic locking protects against stale updates to a versioned record.

It does not replace database constraints.

For example:

```sql
CREATE TABLE inventory (
    product_id BIGINT PRIMARY KEY,
    stock_quantity INTEGER NOT NULL
        CHECK (stock_quantity >= 0),
    version BIGINT NOT NULL DEFAULT 1
);
```

An optimistic update:

```sql
UPDATE inventory
SET
    stock_quantity = stock_quantity - 1,
    version = version + 1
WHERE product_id = 101
  AND version = 5
  AND stock_quantity > 0
RETURNING product_id, stock_quantity, version;
```

This combines:

* Version validation.
* Business-rule validation.
* Atomic modification.
* Database constraint enforcement.

If no row is returned, the application must determine whether the record is missing, the version is stale, or stock is insufficient when that distinction matters.

# 🗁 Optimistic Locking and Multi-Row Transactions

A version column on each row protects individual records, but some business rules involve several records.

For example:

A booking application must ensure that no more than five seats are reserved for a particular event.

Checking and updating different reservation rows independently may not protect the total-capacity invariant.

Possible solutions include:

* Maintaining a single capacity row and conditionally decrementing it.
* Using a suitable unique or exclusion constraint.
* Locking the shared resource.
* Using `SERIALIZABLE` isolation with retry handling.

Optimistic locking should not be mistaken for complete protection against every multi-row concurrency anomaly.

# 🗁 Optimistic Locking and Version Management

Version numbers should be updated whenever a change affects the data protected by the concurrency token.

A common implementation is:

```sql
UPDATE products
SET
    product_name = $1,
    price = $2,
    version = version + 1
WHERE product_id = $3
  AND version = $4;
```

Good version-management practices:

* Use a non-null integer version column.
* Initialize the version consistently.
* Increment the version atomically.
* Validate the expected version during updates.
* Ensure every relevant update path changes the version.
* Avoid allowing application code to set arbitrary versions.
* Keep the version within a suitable numeric range.
* Return the new version to the client after successful updates.

If some update paths modify a record without incrementing its version, stale updates may go undetected.

# 🗁 Common Optimistic Locking Mistakes

**Reading Without Validating the Version**

An application reads a version but performs an update without including it in the `WHERE` clause.

This defeats optimistic concurrency control.

**Forgetting to Increment the Version**

The version must change after a successful update.

Otherwise, another client using the old version may incorrectly succeed.

**Ignoring Affected-Row Counts**

A conditional update that affects zero rows must be treated as a conflict or another failed condition.

**Using Timestamps Without Understanding Precision**

Timestamp-based concurrency tokens can produce false matches or unexpected conflicts if precision is inadequate.

**Retrying Without Refreshing Data**

Repeating the same stale update with the same expected version will not resolve the conflict.

The application must retrieve current data and recalculate or ask the user to resolve the changes.

**Applying Optimistic Locking to Every Operation**

Not every database operation needs version-based concurrency control.

Use it where stale updates could overwrite important changes.

**Assuming Version Columns Prevent Write Skew**

Version columns protect the rows whose versions are checked. They do not automatically enforce business invariants involving other rows.

**Ignoring Alternative Update Paths**

Direct SQL, background jobs, and other services must follow the same versioning rules when they modify protected records.

# 🗁 Practical Exercises

**Exercise: Basic Versioning**

Create a products table with a version column.

Read a product and update its price using the expected version.

Verify that the version increments.

**Exercise: Concurrent Updates**

Open two sessions.

Read the same product in both sessions.

Update it from Session A.

Attempt an update from Session B using the old version.

Verify that the second update affects zero rows.

**Exercise: Express API**

Implement an Express endpoint that accepts a product ID, price, and expected version.

Return a conflict response when the version does not match.

**Exercise: HTTP ETag**

Implement a GET endpoint that returns an ETag based on the resource version.

Require `If-Match` for updates and return `412 Precondition Failed` when the condition is not satisfied.

**Exercise: ORM Versioning**

Implement optimistic concurrency using Prisma, TypeORM, or Sequelize.

Verify the behavior of both successful and stale updates.

**Exercise: Inventory Reservation**

Design an inventory update using a version column and a non-negative stock constraint.

Test concurrent reservations.

**Exercise: Multi-Row Invariant**

Design an event-booking system with limited capacity.

Explain why individual row version checks may be insufficient and choose an appropriate concurrency-control strategy.

# 🗁 Knowledge Check

1. What is optimistic locking?
2. Why is optimistic locking called optimistic?
3. How does a version column detect stale updates?
4. Why must the version increment after a successful update?
5. What does an affected-row count of zero indicate?
6. Can optimistic locking work without an explicit multi-statement transaction?
7. What are the limitations of timestamp-based concurrency tokens?
8. Why is PostgreSQL `xmin` not generally recommended as a permanent application version?
9. How can HTTP ETags support optimistic concurrency?
10. What is the difference between HTTP `409` and `412` in this context?
11. How does optimistic locking differ from pessimistic locking?
12. Why should stale data be refreshed before retrying?
13. Can optimistic locking prevent every write-skew anomaly?
14. When is optimistic locking less suitable?
15. Why must background jobs and other services follow the same versioning rules?

# 🗁 Key Takeaways

* Optimistic locking detects concurrent modifications rather than preventing them during the initial read.
* A version column is a common and reliable implementation.
* Conditional updates compare the expected version with the current database version.
* Successful updates increment the version atomically.
* An update affecting zero rows indicates that the expected update did not occur.
* A single conditional SQL statement can implement optimistic locking atomically.
* HTTP ETags and `If-Match` support optimistic concurrency in REST APIs.
* ORM libraries provide different optimistic-locking capabilities.
* Optimistic locking works well when concurrent modification conflicts are relatively uncommon.
* Frequent conflicts can make pessimistic locking or alternative designs more appropriate.
* Version checks do not replace database constraints or protect unrelated rows automatically.
* Every relevant update path must follow the same version-management rules.

# 🗁 Further Reading

* [PostgreSQL Documentation — UPDATE](https://www.postgresql.org/docs/current/sql-update.html)
* [PostgreSQL Documentation — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [HTTP Semantics — Conditional Requests](https://www.rfc-editor.org/rfc/rfc9110.html#name-conditional-requests)
* [Prisma Documentation — Optimistic Concurrency Control](https://www.prisma.io/docs/orm/prisma-client/queries/transactions#optimistic-concurrency-control)
* [TypeORM Documentation — Version Columns](https://typeorm.io/entities#special-columns)
* [Sequelize Documentation — Optimistic Locking](https://sequelize.org/docs/v6/other-topics/optimistic-locking/)
