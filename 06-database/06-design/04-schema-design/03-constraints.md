# Database Constraints

Database constraints are rules enforced by the database management system to maintain data integrity and consistency.

They prevent invalid data from being inserted, updated, or retained in database tables. Constraints ensure that stored data follows the rules defined by the application's data model and business requirements.

For example:

* A user must have a unique email address.
* An order must reference an existing customer.
* A product price cannot be negative.
* A required username cannot be NULL.
* An order quantity must be greater than zero.

Although application-level validation improves user experience, database constraints provide an essential integrity boundary. They protect data regardless of whether changes originate from an API, background worker, administrative script, or another application.

This document explores database constraints, their types, implementation, PostgreSQL behavior, and practical design considerations.

# 🗁 Why Database Constraints Matter

Without constraints, invalid data can enter a database through multiple paths.

Consider a products table:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200),
    price NUMERIC(12, 2),
    stock_quantity INTEGER
);
```

This table allows several undesirable states:

```sql
INSERT INTO products (name, price, stock_quantity)
VALUES ('Keyboard', -50, -10);

INSERT INTO products (name, price, stock_quantity)
VALUES (NULL, NULL, NULL);
```

The database accepts these records because no constraints prohibit them.

A better design defines explicit integrity rules:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    stock_quantity INTEGER NOT NULL DEFAULT 0,

    CONSTRAINT products_price_check
        CHECK (price >= 0),

    CONSTRAINT products_stock_quantity_check
        CHECK (stock_quantity >= 0)
);
```

Now the database rejects invalid values.

### 🖆 Benefits of Constraints

* **Data integrity:** Prevent invalid records.
* **Consistency:** Apply the same rules across all database clients.
* **Reliability:** Reduce dependence on application-only validation.
* **Referential integrity:** Prevent references to nonexistent records.
* **Business rule enforcement:** Protect important domain invariants.
* **Maintainability:** Make data rules visible in the schema.
* **Concurrency safety:** Enforce uniqueness and other invariants even when multiple transactions execute concurrently.

# 🗁 Types of Database Constraints

Relational databases provide several common constraint types.

| Constraint | Purpose |
| --- | --- |
| `NOT NULL` | Prevents NULL values |
| `UNIQUE` | Prevents duplicate values or combinations |
| `PRIMARY KEY` | Uniquely identifies each row |
| `FOREIGN KEY` | Enforces relationships between tables |
| `CHECK` | Validates a Boolean condition |
| `DEFAULT` | Supplies a value when an insert omits a column |

`DEFAULT` is technically a column default rather than a constraint in PostgreSQL's constraint catalog, but it is commonly discussed alongside constraints because it participates in data validation and insertion behavior.

# 🗁 NOT NULL Constraint

The `NOT NULL` constraint ensures that a column cannot contain SQL NULL.

It is useful for mandatory attributes.

### 🖆 Basic Syntax

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

Both `username` and `email` must contain non-NULL values.

### 🖆 Adding NOT NULL to an Existing Column

```sql
ALTER TABLE users
ALTER COLUMN username SET NOT NULL;
```

To remove the constraint:

```sql
ALTER TABLE users
ALTER COLUMN username DROP NOT NULL;
```

### 🖆 NULL Is Not the Same as an Empty String

These values are different:

```sql
NULL
''
' '
```

* `NULL` means the value is unknown or absent.
* `''` is an empty string.
* `' '` is a string containing a space.

`NOT NULL` rejects only NULL. It does not reject empty or whitespace-only strings.

If the application requires a nonempty value, add a check:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username TEXT NOT NULL,

    CONSTRAINT users_username_not_empty_check
        CHECK (LENGTH(TRIM(username)) > 0)
);
```

### 🖆 Important Behavior

A `NOT NULL` constraint does not automatically provide a default value.

This fails:

```sql
INSERT INTO users (email)
VALUES ('user@example.com');
```

If `username` is required and has no default, the insert is rejected.

# 🗁 UNIQUE Constraint

The `UNIQUE` constraint ensures that a column or combination of columns does not contain duplicate values.

It is useful for:

* Email addresses.
* Usernames.
* Product SKUs.
* Invoice numbers.
* External reference identifiers.
* Business-specific combinations.

### 🖆 Single-Column UNIQUE

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,

    CONSTRAINT users_email_key UNIQUE (email)
);
```

The following records cannot coexist:

```sql
INSERT INTO users (email)
VALUES ('admin@example.com');

INSERT INTO users (email)
VALUES ('admin@example.com');
```

The second insert violates the unique constraint.

### 🖆 Composite UNIQUE Constraint

A unique constraint can involve multiple columns.

```sql
CREATE TABLE enrollments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,

    CONSTRAINT enrollments_student_course_key
        UNIQUE (student_id, course_id)
);
```

This prevents the same student from enrolling in the same course more than once.

However, the following combinations are valid:

```text
student_id | course_id
-----------|----------
1          | 10
1          | 20
2          | 10
2          | 20
```

Uniqueness applies to the combination, not each column individually.

### 🖆 UNIQUE and NULL Values in PostgreSQL

By default, PostgreSQL treats NULL values as distinct for unique constraints.

For example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) UNIQUE
);
```

Multiple rows with NULL email values are permitted.

To treat NULL values as equal, PostgreSQL supports `NULLS NOT DISTINCT`:

```sql
CREATE TABLE external_accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    external_reference TEXT,

    CONSTRAINT external_accounts_reference_key
        UNIQUE NULLS NOT DISTINCT (external_reference)
);
```

This permits at most one NULL value in `external_reference`.

If the business rule requires every record to have an email, combine `UNIQUE` with `NOT NULL`.

### 🖆 Adding a UNIQUE Constraint

```sql
ALTER TABLE users
ADD CONSTRAINT users_username_key
UNIQUE (username);
```

Removing it:

```sql
ALTER TABLE users
DROP CONSTRAINT users_username_key;
```

### 🖆 UNIQUE Constraint vs Unique Index

A PostgreSQL unique constraint automatically creates a unique B-tree index.

Use a unique constraint when expressing a general business uniqueness rule.

A unique index is useful when uniqueness applies only to selected rows or to an expression.

Example:

```sql
CREATE UNIQUE INDEX users_active_email_uidx
ON users(email)
WHERE is_active = TRUE;
```

This enforces email uniqueness only among active users.

# 🗁 PRIMARY KEY Constraint

A primary key uniquely identifies each row in a table.

A primary key has two essential properties:

* It must be unique.
* Its columns cannot contain NULL.

A table can have only one primary key constraint, although that key may consist of multiple columns.

### 🖆 Single-Column Primary Key

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY,

    name VARCHAR(150) NOT NULL,

    CONSTRAINT customers_pkey PRIMARY KEY (id)
);
```

### 🖆 Composite Primary Key

A composite primary key consists of multiple columns.

```sql
CREATE TABLE student_courses (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT student_courses_pkey
        PRIMARY KEY (student_id, course_id)
);
```

The combination of `student_id` and `course_id` identifies each enrollment.

### 🖆 PRIMARY KEY vs UNIQUE

| Feature | PRIMARY KEY | UNIQUE |
| --- | --- | --- |
| Uniqueness | Required | Required |
| NULL values | Not allowed | Allowed by default |
| Number per table | One constraint | Multiple constraints |
| Composite columns | Supported | Supported |
| Automatic index | Unique B-tree | Unique B-tree |
| Typical purpose | Row identification | Additional uniqueness rules |

A primary key is generally the preferred target for foreign key relationships.

# 🗁 FOREIGN KEY Constraint

A foreign key ensures that values in one table reference existing candidate key values in another table or the same table.

It enforces referential integrity.

### 🖆 Basic Foreign Key

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,

    CONSTRAINT orders_customer_id_fkey
        FOREIGN KEY (customer_id)
        REFERENCES customers(id)
);
```

Every non-NULL `customer_id` in `orders` must reference an existing customer.

Because the column is also `NOT NULL`, every order must have a customer.

### 🖆 Foreign Key Actions

PostgreSQL supports several referential actions.

| Action | Behavior |
| --- | --- |
| `NO ACTION` | Rejects the operation if the constraint is violated |
| `RESTRICT` | Prevents the referenced operation immediately |
| `CASCADE` | Propagates the delete or update |
| `SET NULL` | Sets referencing columns to NULL |
| `SET DEFAULT` | Sets referencing columns to their default values |

Example:

```sql
CREATE TABLE order_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL,

    CONSTRAINT order_items_order_id_fkey
        FOREIGN KEY (order_id)
        REFERENCES orders(id)
        ON DELETE CASCADE
);
```

Deleting an order also deletes its order items.

Choose referential actions according to the lifecycle and ownership of related records.

### 🖆 Deferrable Foreign Keys

PostgreSQL allows certain constraints to be checked at transaction commit rather than immediately.

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    manager_id BIGINT,

    CONSTRAINT employees_manager_id_fkey
        FOREIGN KEY (manager_id)
        REFERENCES employees(id)
        DEFERRABLE INITIALLY DEFERRED
);
```

A deferrable constraint can be checked later:

```sql
BEGIN;

SET CONSTRAINTS employees_manager_id_fkey DEFERRED;

-- Perform related changes.

COMMIT;
```

Deferrability is useful for workflows involving temporarily inconsistent intermediate states that must be valid by commit time.

`RESTRICT` does not support deferred checking in the same way as `NO ACTION`.

### 🖆 Indexing Foreign Key Columns

PostgreSQL automatically creates an index for the referenced primary key or unique key.

It does not automatically create an index on the referencing foreign key column.

For frequently queried relationships, create an appropriate index:

```sql
CREATE INDEX orders_customer_id_idx
ON orders(customer_id);
```

This can improve joins, filtering, and parent deletion or update checks.

# 🗁 CHECK Constraint

A `CHECK` constraint evaluates a Boolean expression for each inserted or updated row.

It is useful for validating ranges, allowed values, and relationships between columns in the same row.

### 🖆 Basic CHECK Constraint

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,

    CONSTRAINT products_price_check
        CHECK (price >= 0)
);
```

Negative prices are rejected.

### 🖆 Range Validation

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    age INTEGER NOT NULL,

    CONSTRAINT employees_age_check
        CHECK (age BETWEEN 18 AND 100)
);
```

### 🖆 Allowed Values

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',

    CONSTRAINT orders_status_check
        CHECK (
            status IN (
                'pending',
                'paid',
                'shipped',
                'cancelled'
            )
        )
);
```

For a small, stable set of states, this approach may be sufficient. If statuses have their own metadata, lifecycle, or administration requirements, consider a reference table or an appropriate enum design.

### 🖆 Comparing Multiple Columns

A check constraint can validate relationships between columns in the same row.

```sql
CREATE TABLE reservations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT reservations_valid_period_check
        CHECK (ends_at > starts_at)
);
```

This prevents reservations with invalid time ranges.

### 🖆 Important CHECK Behavior

In PostgreSQL, a check constraint rejects rows when its expression evaluates to FALSE.

If the expression evaluates to NULL, the row passes the check.

For example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    price NUMERIC(12, 2),

    CONSTRAINT products_price_check
        CHECK (price > 0)
);
```

A NULL price passes this check.

If NULL is not allowed, use both constraints:

```sql
price NUMERIC(12, 2) NOT NULL
    CHECK (price > 0)
```

A PostgreSQL check constraint should not be used to enforce rules involving other rows or tables. Use suitable unique, foreign key, exclusion, or carefully designed trigger-based mechanisms instead.

# 🗁 DEFAULT Values

A default value is automatically assigned when an INSERT statement omits the column or explicitly uses the `DEFAULT` keyword.

### 🖆 Basic DEFAULT

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert without specifying the defaulted columns:

```sql
INSERT INTO users (username)
VALUES ('alice');
```

The database supplies:

* `is_active = TRUE`
* `created_at = CURRENT_TIMESTAMP`

### 🖆 DEFAULT Does Not Replace Explicit NULL

This statement does not use the default for `is_active`:

```sql
INSERT INTO users (username, is_active)
VALUES ('bob', NULL);
```

It attempts to insert NULL and fails because the column is `NOT NULL`.

Use `DEFAULT` explicitly when needed:

```sql
INSERT INTO users (username, is_active)
VALUES ('bob', DEFAULT);
```

### 🖆 Changing a Default

```sql
ALTER TABLE users
ALTER COLUMN is_active SET DEFAULT TRUE;
```

Removing a default:

```sql
ALTER TABLE users
ALTER COLUMN is_active DROP DEFAULT;
```

A default does not automatically validate all inserted values. Combine it with appropriate constraints.

# 🗁 Composite and Advanced Constraints

Some business rules require combinations of multiple columns or specialized database features.

### 🖆 Composite Constraints

A composite constraint applies to multiple columns.

Example:

```sql
CREATE TABLE product_variants (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id BIGINT NOT NULL,
    color VARCHAR(50) NOT NULL,
    size VARCHAR(30) NOT NULL,

    CONSTRAINT product_variants_product_color_size_key
        UNIQUE (product_id, color, size)
);
```

This prevents duplicate combinations of product, color, and size.

### 🖆 Exclusion Constraints

PostgreSQL provides exclusion constraints to prevent conflicting combinations according to specified operators.

They are useful for rules such as preventing overlapping reservations.

Example using the `btree_gist` extension:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_reservations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id BIGINT NOT NULL,
    reserved_during TSTZRANGE NOT NULL,

    CONSTRAINT room_reservations_no_overlap
        EXCLUDE USING GIST (
            room_id WITH =,
            reserved_during WITH &&
        )
);
```

The `&&` range operator checks for overlap.

The constraint prevents two reservations for the same room from having overlapping time ranges.

This is stronger than checking availability only in application code because the database enforces the rule under concurrent transactions.

### 🖆 Domain Constraints

PostgreSQL domains allow reusable validation rules for compatible column types.

```sql
CREATE DOMAIN positive_amount AS NUMERIC(12, 2)
CHECK (VALUE > 0);
```

Use the domain in multiple tables:

```sql
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount positive_amount NOT NULL
);

CREATE TABLE refunds (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount positive_amount NOT NULL
);
```

Domains can centralize reusable type-level rules, although their suitability depends on the application's requirements.

# 🗁 Adding Constraints to Existing Tables

Database schemas evolve. Constraints often need to be added after a table already contains data.

### 🖆 Add a Constraint

```sql
ALTER TABLE products
ADD CONSTRAINT products_price_check
CHECK (price >= 0);
```

PostgreSQL normally validates existing rows when adding a check constraint.

If existing data violates the rule, the operation fails.

### 🖆 Add a NOT VALID Constraint

For certain check and foreign key constraints, PostgreSQL supports `NOT VALID`.

```sql
ALTER TABLE orders
ADD CONSTRAINT orders_customer_id_fkey
FOREIGN KEY (customer_id)
REFERENCES customers(id)
NOT VALID;
```

The constraint is enforced for new or modified rows, but existing rows are not immediately scanned for validation.

Validate it separately:

```sql
ALTER TABLE orders
VALIDATE CONSTRAINT orders_customer_id_fkey;
```

This can help reduce the impact of introducing constraints on large production tables.

### 🖆 Add a UNIQUE Constraint to a Large Table

Creating a unique constraint directly may require an index build that blocks certain concurrent operations.

For a large PostgreSQL table, a common approach is:

```sql
CREATE UNIQUE INDEX CONCURRENTLY users_email_uidx
ON users(email);
```

Then attach the index as a constraint:

```sql
ALTER TABLE users
ADD CONSTRAINT users_email_key
UNIQUE USING INDEX users_email_uidx;
```

`CREATE INDEX CONCURRENTLY` cannot run inside a transaction block. It also has operational considerations, including possible invalid indexes after failures and the need to ensure existing data satisfies uniqueness.

### 🖆 Find Existing Constraint Violations

Before adding constraints, inspect the existing data.

For example, find negative product prices:

```sql
SELECT *
FROM products
WHERE price < 0;
```

Find duplicate emails:

```sql
SELECT
    email,
    COUNT(*) AS duplicate_count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

Find orders referencing nonexistent customers:

```sql
SELECT o.*
FROM orders o
LEFT JOIN customers c
    ON c.id = o.customer_id
WHERE c.id IS NULL;
```

Correct invalid records before validating the new rules.

# 🗁 Constraints and Application Validation

Application validation and database constraints solve related but different problems.

### 🖆 Application-Level Validation

Application validation can provide user-friendly messages before a database operation.

Example:

```javascript
function validateProduct(product) {
    if (!product.name || product.name.trim() === "") {
        throw new Error("Product name is required");
    }

    if (product.price < 0) {
        throw new Error("Product price cannot be negative");
    }
}
```

Advantages:

* Better error messages.
* Early feedback.
* Validation of complex business workflows.
* Integration with API request schemas.

Limitations:

* Different services may implement different rules.
* Direct database operations can bypass validation.
* Concurrent requests can invalidate pre-checks.

### 🖆 Database-Level Validation

Database constraints enforce integrity at the storage layer.

Advantages:

* Centralized enforcement.
* Protection against concurrent writes.
* Consistent behavior across database clients.
* Stronger guarantees for critical data rules.

Limitations:

* Database error messages may need translation.
* Some complex rules cannot be expressed with ordinary constraints.
* Adding constraints to large tables may require careful migration planning.

### 🖆 Recommended Approach

Use both layers.

The application should validate data early and communicate meaningful errors. The database should enforce essential integrity rules that must remain true regardless of the client.

For example, checking whether an email already exists in application code can improve user experience, but a unique database constraint is still necessary to prevent concurrent duplicate registrations.

# 🗁 Constraints and Transactions

Constraints interact closely with transaction processing.

### 🖆 Constraint Enforcement During INSERT

```sql
BEGIN;

INSERT INTO products (name, price)
VALUES ('Monitor', 250.00);

COMMIT;
```

If a constraint is violated, the statement fails.

In PostgreSQL, an error inside a transaction normally leaves the transaction in an aborted state until it is rolled back or recovered through a savepoint.

### 🖆 Recovering with SAVEPOINT

```sql
BEGIN;

SAVEPOINT before_insert;

INSERT INTO products (name, price)
VALUES ('Invalid Product', -100);

ROLLBACK TO SAVEPOINT before_insert;

INSERT INTO products (name, price)
VALUES ('Valid Product', 100);

COMMIT;
```

The invalid operation is rolled back to the savepoint, allowing the transaction to continue.

### 🖆 Deferrable Constraints

Some unique, primary key, foreign key, and exclusion constraints can be declared deferrable.

Example:

```sql
CREATE TABLE account_transfers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    reference_code VARCHAR(100) NOT NULL,

    CONSTRAINT account_transfers_reference_key
        UNIQUE (reference_code)
        DEFERRABLE INITIALLY IMMEDIATE
);
```

A deferrable constraint can be checked later within a transaction:

```sql
BEGIN;

SET CONSTRAINTS account_transfers_reference_key DEFERRED;

-- Perform related changes.

COMMIT;
```

A `NOT NULL` or `CHECK` constraint cannot be deferred in PostgreSQL.

# 🗁 Common Constraint Design Mistakes

### 🖆 Relying Only on Application Validation

An application-level uniqueness check can fail under concurrency.

Two requests may both observe that an email is available and then attempt to insert it.

A unique database constraint is the reliable final enforcement mechanism.

### 🖆 Forgetting NOT NULL

A check such as:

```sql
CHECK (price >= 0)
```

does not reject NULL.

Use `NOT NULL` when the value is mandatory.

### 🖆 Overusing CHECK Constraints

Avoid using check constraints for rules that depend on other rows or tables.

Use appropriate relational constraints or other database mechanisms.

### 🖆 Using CASCADE Without Understanding Ownership

`ON DELETE CASCADE` can remove large numbers of dependent records.

Use it when the child record's lifecycle genuinely depends on the parent.

For independently meaningful records, consider `RESTRICT` or `NO ACTION`.

### 🖆 Forgetting Foreign Key Indexes

Foreign keys do not automatically create indexes on referencing columns in PostgreSQL.

Add indexes based on query patterns and referential-action performance requirements.

### 🖆 Adding Constraints Without Checking Existing Data

Existing rows may violate newly introduced rules.

Inspect, clean, and validate data before deploying the constraint.

### 🖆 Creating Redundant Constraints

A primary key already guarantees uniqueness and non-nullability.

Adding a separate unique constraint on exactly the same key columns is usually unnecessary.

### 🖆 Treating DEFAULT as Validation

A default value applies when a column is omitted or `DEFAULT` is specified. It does not prevent an explicit invalid value.

Use appropriate constraints to validate data.

# 🗁 Practical Database Design Example

The following schema combines several constraints for a simple online learning platform.

### 🖆 Create Students

```sql
CREATE TABLE students (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    full_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT students_pkey PRIMARY KEY (id),
    CONSTRAINT students_email_key UNIQUE (email),
    CONSTRAINT students_full_name_check
        CHECK (LENGTH(TRIM(full_name)) > 0)
);
```

### 🖆 Create Courses

```sql
CREATE TABLE courses (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    title VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL DEFAULT 0,
    is_published BOOLEAN NOT NULL DEFAULT FALSE,

    CONSTRAINT courses_pkey PRIMARY KEY (id),
    CONSTRAINT courses_price_check CHECK (price >= 0),
    CONSTRAINT courses_title_check
        CHECK (LENGTH(TRIM(title)) > 0)
);
```

### 🖆 Create Enrollments

```sql
CREATE TABLE enrollments (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrollment_status VARCHAR(30) NOT NULL DEFAULT 'active',
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT enrollments_pkey PRIMARY KEY (id),

    CONSTRAINT enrollments_student_id_fkey
        FOREIGN KEY (student_id)
        REFERENCES students(id)
        ON DELETE CASCADE,

    CONSTRAINT enrollments_course_id_fkey
        FOREIGN KEY (course_id)
        REFERENCES courses(id)
        ON DELETE RESTRICT,

    CONSTRAINT enrollments_student_course_key
        UNIQUE (student_id, course_id),

    CONSTRAINT enrollments_status_check
        CHECK (
            enrollment_status IN (
                'active',
                'completed',
                'cancelled'
            )
        )
);
```

### 🖆 Create Supporting Indexes

```sql
CREATE INDEX enrollments_course_id_idx
ON enrollments(course_id);

CREATE INDEX enrollments_student_id_enrolled_at_idx
ON enrollments(student_id, enrolled_at DESC);
```

The unique constraint on `(student_id, course_id)` already creates an index whose leading column is `student_id`. The second index may be useful for queries that retrieve a student's enrollments in descending enrollment time. The separate course index supports lookups by course.

### 🖆 Test the Constraints

Valid insert:

```sql
INSERT INTO students (full_name, email)
VALUES ('Alice Johnson', 'alice@example.com');
```

Invalid email duplication:

```sql
INSERT INTO students (full_name, email)
VALUES ('Another Alice', 'alice@example.com');
```

Invalid course price:

```sql
INSERT INTO courses (title, price)
VALUES ('Database Fundamentals', -50);
```

Invalid foreign key:

```sql
INSERT INTO enrollments (student_id, course_id)
VALUES (999999, 1);
```

Duplicate enrollment:

```sql
INSERT INTO enrollments (student_id, course_id)
VALUES (1, 1);

INSERT INTO enrollments (student_id, course_id)
VALUES (1, 1);
```

The database rejects operations that violate the defined rules.

# 🗁 Best Practices

* Define integrity rules during initial schema design.
* Use primary keys for reliable row identification.
* Use unique constraints for business-level uniqueness.
* Use foreign keys to enforce relationships.
* Use `NOT NULL` for mandatory values.
* Use `CHECK` constraints for row-level validation.
* Use defaults for predictable initial values.
* Name constraints consistently.
* Index referencing foreign key columns when query patterns justify it.
* Inspect existing data before adding constraints.
* Use `NOT VALID` and separate validation when appropriate for large PostgreSQL tables.
* Prefer constraints over application-only checks for critical integrity requirements.
* Avoid duplicating rules unnecessarily.
* Consider transaction behavior and concurrent operations.
* Document complex business rules and their enforcement mechanisms.

# 🗁 Exercises

### 🖆 Exercise: User Management Constraints

Design a `users` table with:

* A primary key.
* A required username.
* A unique email address.
* An active-state Boolean column.
* A creation timestamp.
* A check constraint preventing empty usernames.

### 🖆 Exercise: E-Commerce Constraints

Design the following tables:

* `customers`
* `products`
* `orders`
* `order_items`

Requirements:

* Every order must reference an existing customer.
* Product prices cannot be negative.
* Order item quantities must be positive.
* An order cannot contain the same product more than once.
* Deleting an order should delete its order items.
* Products referenced by order items should not be deleted while those references exist.

### 🖆 Exercise: Existing Data Validation

Given a table containing existing records, write SQL queries to identify:

* Duplicate email addresses.
* Negative product prices.
* NULL values in mandatory columns.
* Foreign key values without matching parent records.
* Duplicate combinations of two business columns.

### 🖆 Exercise: Constraint Migration

Create a migration that adds a foreign key to an existing large table using `NOT VALID`, then validates it separately.

Explain why this approach may be useful during production deployment.

# 🗁 Knowledge Check

### 🖆 Questions

* What is the purpose of database constraints?
* What is the difference between `NOT NULL` and `CHECK`?
* How does a primary key differ from a unique constraint?
* Can a unique constraint allow multiple NULL values in PostgreSQL?
* What is a composite unique constraint?
* What does a foreign key enforce?
* What is the difference between `CASCADE` and `RESTRICT`?
* Does PostgreSQL automatically index referencing foreign key columns?
* Why does a check constraint not replace `NOT NULL`?
* What is the purpose of `NOT VALID`?
* Why is a database unique constraint necessary even when the application checks for duplicates?
* Which PostgreSQL constraint types can be deferred?

### 🖆 Answers

* Constraints enforce data integrity and prevent invalid database states.
* `NOT NULL` rejects NULL values; `CHECK` validates a Boolean expression and allows NULL results.
* A primary key uniquely identifies rows and cannot contain NULL; a table can have only one primary key constraint.
* Yes. By default, NULL values are considered distinct for uniqueness.
* It enforces uniqueness across a combination of columns.
* A foreign key ensures referenced values exist in the referenced table or key.
* `CASCADE` propagates changes; `RESTRICT` prevents the referenced operation.
* No. PostgreSQL does not automatically index referencing columns.
* A check expression that evaluates to NULL passes.
* It allows certain constraints to be enforced for new changes while existing records are validated separately.
* Application checks can race under concurrent requests; database uniqueness is enforced atomically.
* PostgreSQL supports deferrable primary key, unique, foreign key, and exclusion constraints. `NOT NULL` and `CHECK` constraints are not deferrable.

# 🗁 Key Takeaways

* Database constraints are fundamental to relational data integrity.
* Primary keys identify records.
* Unique constraints prevent duplicate values or combinations.
* Foreign keys enforce referential integrity.
* `NOT NULL` ensures required values are present.
* `CHECK` validates row-level conditions.
* Defaults supply values when columns are omitted.
* PostgreSQL supports advanced features such as deferrable constraints, partial unique indexes, and exclusion constraints.
* Application validation and database constraints should complement each other.
* Constraint migrations should account for existing data, table size, and production workload.

# 🗁 Further Reading

* [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
* [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
* [PostgreSQL — CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)

* [PostgreSQL — SET CONSTRAINTS](https://www.postgresql.org/docs/current/sql-set-constraints.html)# 🗁 Database Constraints

Database constraints are rules enforced by the database management system to maintain data integrity and consistency.

They prevent invalid data from being inserted, updated, or retained in database tables. Constraints ensure that stored data follows the rules defined by the application's data model and business requirements.

For example:

* A user must have a unique email address.
* An order must reference an existing customer.
* A product price cannot be negative.
* A required username cannot be NULL.
* An order quantity must be greater than zero.

Although application-level validation improves user experience, database constraints provide an essential integrity boundary. They protect data regardless of whether changes originate from an API, background worker, administrative script, or another application.

This document explores database constraints, their types, implementation, PostgreSQL behavior, and practical design considerations.

# 🗁 Why Database Constraints Matter

Without constraints, invalid data can enter a database through multiple paths.

Consider a products table:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200),
    price NUMERIC(12, 2),
    stock_quantity INTEGER
);
```

This table allows several undesirable states:

```sql
INSERT INTO products (name, price, stock_quantity)
VALUES ('Keyboard', -50, -10);

INSERT INTO products (name, price, stock_quantity)
VALUES (NULL, NULL, NULL);
```

The database accepts these records because no constraints prohibit them.

A better design defines explicit integrity rules:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    stock_quantity INTEGER NOT NULL DEFAULT 0,

    CONSTRAINT products_price_check
        CHECK (price >= 0),

    CONSTRAINT products_stock_quantity_check
        CHECK (stock_quantity >= 0)
);
```

Now the database rejects invalid values.

### 🖆 Benefits of Constraints

* **Data integrity:** Prevent invalid records.
* **Consistency:** Apply the same rules across all database clients.
* **Reliability:** Reduce dependence on application-only validation.
* **Referential integrity:** Prevent references to nonexistent records.
* **Business rule enforcement:** Protect important domain invariants.
* **Maintainability:** Make data rules visible in the schema.
* **Concurrency safety:** Enforce uniqueness and other invariants even when multiple transactions execute concurrently.

# 🗁 Types of Database Constraints

Relational databases provide several common constraint types.

| Constraint | Purpose |
| --- | --- |
| `NOT NULL` | Prevents NULL values |
| `UNIQUE` | Prevents duplicate values or combinations |
| `PRIMARY KEY` | Uniquely identifies each row |
| `FOREIGN KEY` | Enforces relationships between tables |
| `CHECK` | Validates a Boolean condition |
| `DEFAULT` | Supplies a value when an insert omits a column |

`DEFAULT` is technically a column default rather than a constraint in PostgreSQL's constraint catalog, but it is commonly discussed alongside constraints because it participates in data validation and insertion behavior.

# 🗁 NOT NULL Constraint

The `NOT NULL` constraint ensures that a column cannot contain SQL NULL.

It is useful for mandatory attributes.

### 🖆 Basic Syntax

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

Both `username` and `email` must contain non-NULL values.

### 🖆 Adding NOT NULL to an Existing Column

```sql
ALTER TABLE users
ALTER COLUMN username SET NOT NULL;
```

To remove the constraint:

```sql
ALTER TABLE users
ALTER COLUMN username DROP NOT NULL;
```

### 🖆 NULL Is Not the Same as an Empty String

These values are different:

```sql
NULL
''
' '
```

* `NULL` means the value is unknown or absent.
* `''` is an empty string.
* `' '` is a string containing a space.

`NOT NULL` rejects only NULL. It does not reject empty or whitespace-only strings.

If the application requires a nonempty value, add a check:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username TEXT NOT NULL,

    CONSTRAINT users_username_not_empty_check
        CHECK (LENGTH(TRIM(username)) > 0)
);
```

### 🖆 Important Behavior

A `NOT NULL` constraint does not automatically provide a default value.

This fails:

```sql
INSERT INTO users (email)
VALUES ('user@example.com');
```

If `username` is required and has no default, the insert is rejected.

# 🗁 UNIQUE Constraint

The `UNIQUE` constraint ensures that a column or combination of columns does not contain duplicate values.

It is useful for:

* Email addresses.
* Usernames.
* Product SKUs.
* Invoice numbers.
* External reference identifiers.
* Business-specific combinations.

### 🖆 Single-Column UNIQUE

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,

    CONSTRAINT users_email_key UNIQUE (email)
);
```

The following records cannot coexist:

```sql
INSERT INTO users (email)
VALUES ('admin@example.com');

INSERT INTO users (email)
VALUES ('admin@example.com');
```

The second insert violates the unique constraint.

### 🖆 Composite UNIQUE Constraint

A unique constraint can involve multiple columns.

```sql
CREATE TABLE enrollments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,

    CONSTRAINT enrollments_student_course_key
        UNIQUE (student_id, course_id)
);
```

This prevents the same student from enrolling in the same course more than once.

However, the following combinations are valid:

```text
student_id | course_id
-----------|----------
1          | 10
1          | 20
2          | 10
2          | 20
```

Uniqueness applies to the combination, not each column individually.

### 🖆 UNIQUE and NULL Values in PostgreSQL

By default, PostgreSQL treats NULL values as distinct for unique constraints.

For example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) UNIQUE
);
```

Multiple rows with NULL email values are permitted.

To treat NULL values as equal, PostgreSQL supports `NULLS NOT DISTINCT`:

```sql
CREATE TABLE external_accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    external_reference TEXT,

    CONSTRAINT external_accounts_reference_key
        UNIQUE NULLS NOT DISTINCT (external_reference)
);
```

This permits at most one NULL value in `external_reference`.

If the business rule requires every record to have an email, combine `UNIQUE` with `NOT NULL`.

### 🖆 Adding a UNIQUE Constraint

```sql
ALTER TABLE users
ADD CONSTRAINT users_username_key
UNIQUE (username);
```

Removing it:

```sql
ALTER TABLE users
DROP CONSTRAINT users_username_key;
```

### 🖆 UNIQUE Constraint vs Unique Index

A PostgreSQL unique constraint automatically creates a unique B-tree index.

Use a unique constraint when expressing a general business uniqueness rule.

A unique index is useful when uniqueness applies only to selected rows or to an expression.

Example:

```sql
CREATE UNIQUE INDEX users_active_email_uidx
ON users(email)
WHERE is_active = TRUE;
```

This enforces email uniqueness only among active users.

# 🗁 PRIMARY KEY Constraint

A primary key uniquely identifies each row in a table.

A primary key has two essential properties:

* It must be unique.
* Its columns cannot contain NULL.

A table can have only one primary key constraint, although that key may consist of multiple columns.

### 🖆 Single-Column Primary Key

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY,

    name VARCHAR(150) NOT NULL,

    CONSTRAINT customers_pkey PRIMARY KEY (id)
);
```

### 🖆 Composite Primary Key

A composite primary key consists of multiple columns.

```sql
CREATE TABLE student_courses (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT student_courses_pkey
        PRIMARY KEY (student_id, course_id)
);
```

The combination of `student_id` and `course_id` identifies each enrollment.

### 🖆 PRIMARY KEY vs UNIQUE

| Feature | PRIMARY KEY | UNIQUE |
| --- | --- | --- |
| Uniqueness | Required | Required |
| NULL values | Not allowed | Allowed by default |
| Number per table | One constraint | Multiple constraints |
| Composite columns | Supported | Supported |
| Automatic index | Unique B-tree | Unique B-tree |
| Typical purpose | Row identification | Additional uniqueness rules |

A primary key is generally the preferred target for foreign key relationships.

# 🗁 FOREIGN KEY Constraint

A foreign key ensures that values in one table reference existing candidate key values in another table or the same table.

It enforces referential integrity.

### 🖆 Basic Foreign Key

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,

    CONSTRAINT orders_customer_id_fkey
        FOREIGN KEY (customer_id)
        REFERENCES customers(id)
);
```

Every non-NULL `customer_id` in `orders` must reference an existing customer.

Because the column is also `NOT NULL`, every order must have a customer.

### 🖆 Foreign Key Actions

PostgreSQL supports several referential actions.

| Action | Behavior |
| --- | --- |
| `NO ACTION` | Rejects the operation if the constraint is violated |
| `RESTRICT` | Prevents the referenced operation immediately |
| `CASCADE` | Propagates the delete or update |
| `SET NULL` | Sets referencing columns to NULL |
| `SET DEFAULT` | Sets referencing columns to their default values |

Example:

```sql
CREATE TABLE order_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id BIGINT NOT NULL,

    CONSTRAINT order_items_order_id_fkey
        FOREIGN KEY (order_id)
        REFERENCES orders(id)
        ON DELETE CASCADE
);
```

Deleting an order also deletes its order items.

Choose referential actions according to the lifecycle and ownership of related records.

### 🖆 Deferrable Foreign Keys

PostgreSQL allows certain constraints to be checked at transaction commit rather than immediately.

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    manager_id BIGINT,

    CONSTRAINT employees_manager_id_fkey
        FOREIGN KEY (manager_id)
        REFERENCES employees(id)
        DEFERRABLE INITIALLY DEFERRED
);
```

A deferrable constraint can be checked later:

```sql
BEGIN;

SET CONSTRAINTS employees_manager_id_fkey DEFERRED;

-- Perform related changes.

COMMIT;
```

Deferrability is useful for workflows involving temporarily inconsistent intermediate states that must be valid by commit time.

`RESTRICT` does not support deferred checking in the same way as `NO ACTION`.

### 🖆 Indexing Foreign Key Columns

PostgreSQL automatically creates an index for the referenced primary key or unique key.

It does not automatically create an index on the referencing foreign key column.

For frequently queried relationships, create an appropriate index:

```sql
CREATE INDEX orders_customer_id_idx
ON orders(customer_id);
```

This can improve joins, filtering, and parent deletion or update checks.

# 🗁 CHECK Constraint

A `CHECK` constraint evaluates a Boolean expression for each inserted or updated row.

It is useful for validating ranges, allowed values, and relationships between columns in the same row.

### 🖆 Basic CHECK Constraint

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,

    CONSTRAINT products_price_check
        CHECK (price >= 0)
);
```

Negative prices are rejected.

### 🖆 Range Validation

```sql
CREATE TABLE employees (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    age INTEGER NOT NULL,

    CONSTRAINT employees_age_check
        CHECK (age BETWEEN 18 AND 100)
);
```

### 🖆 Allowed Values

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',

    CONSTRAINT orders_status_check
        CHECK (
            status IN (
                'pending',
                'paid',
                'shipped',
                'cancelled'
            )
        )
);
```

For a small, stable set of states, this approach may be sufficient. If statuses have their own metadata, lifecycle, or administration requirements, consider a reference table or an appropriate enum design.

### 🖆 Comparing Multiple Columns

A check constraint can validate relationships between columns in the same row.

```sql
CREATE TABLE reservations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    starts_at TIMESTAMPTZ NOT NULL,
    ends_at TIMESTAMPTZ NOT NULL,

    CONSTRAINT reservations_valid_period_check
        CHECK (ends_at > starts_at)
);
```

This prevents reservations with invalid time ranges.

### 🖆 Important CHECK Behavior

In PostgreSQL, a check constraint rejects rows when its expression evaluates to FALSE.

If the expression evaluates to NULL, the row passes the check.

For example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    price NUMERIC(12, 2),

    CONSTRAINT products_price_check
        CHECK (price > 0)
);
```

A NULL price passes this check.

If NULL is not allowed, use both constraints:

```sql
price NUMERIC(12, 2) NOT NULL
    CHECK (price > 0)
```

A PostgreSQL check constraint should not be used to enforce rules involving other rows or tables. Use suitable unique, foreign key, exclusion, or carefully designed trigger-based mechanisms instead.

# 🗁 DEFAULT Values

A default value is automatically assigned when an INSERT statement omits the column or explicitly uses the `DEFAULT` keyword.

### 🖆 Basic DEFAULT

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Insert without specifying the defaulted columns:

```sql
INSERT INTO users (username)
VALUES ('alice');
```

The database supplies:

* `is_active = TRUE`
* `created_at = CURRENT_TIMESTAMP`

### 🖆 DEFAULT Does Not Replace Explicit NULL

This statement does not use the default for `is_active`:

```sql
INSERT INTO users (username, is_active)
VALUES ('bob', NULL);
```

It attempts to insert NULL and fails because the column is `NOT NULL`.

Use `DEFAULT` explicitly when needed:

```sql
INSERT INTO users (username, is_active)
VALUES ('bob', DEFAULT);
```

### 🖆 Changing a Default

```sql
ALTER TABLE users
ALTER COLUMN is_active SET DEFAULT TRUE;
```

Removing a default:

```sql
ALTER TABLE users
ALTER COLUMN is_active DROP DEFAULT;
```

A default does not automatically validate all inserted values. Combine it with appropriate constraints.

# 🗁 Composite and Advanced Constraints

Some business rules require combinations of multiple columns or specialized database features.

### 🖆 Composite Constraints

A composite constraint applies to multiple columns.

Example:

```sql
CREATE TABLE product_variants (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id BIGINT NOT NULL,
    color VARCHAR(50) NOT NULL,
    size VARCHAR(30) NOT NULL,

    CONSTRAINT product_variants_product_color_size_key
        UNIQUE (product_id, color, size)
);
```

This prevents duplicate combinations of product, color, and size.

### 🖆 Exclusion Constraints

PostgreSQL provides exclusion constraints to prevent conflicting combinations according to specified operators.

They are useful for rules such as preventing overlapping reservations.

Example using the `btree_gist` extension:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE room_reservations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    room_id BIGINT NOT NULL,
    reserved_during TSTZRANGE NOT NULL,

    CONSTRAINT room_reservations_no_overlap
        EXCLUDE USING GIST (
            room_id WITH =,
            reserved_during WITH &&
        )
);
```

The `&&` range operator checks for overlap.

The constraint prevents two reservations for the same room from having overlapping time ranges.

This is stronger than checking availability only in application code because the database enforces the rule under concurrent transactions.

### 🖆 Domain Constraints

PostgreSQL domains allow reusable validation rules for compatible column types.

```sql
CREATE DOMAIN positive_amount AS NUMERIC(12, 2)
CHECK (VALUE > 0);
```

Use the domain in multiple tables:

```sql
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount positive_amount NOT NULL
);

CREATE TABLE refunds (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    amount positive_amount NOT NULL
);
```

Domains can centralize reusable type-level rules, although their suitability depends on the application's requirements.

# 🗁 Adding Constraints to Existing Tables

Database schemas evolve. Constraints often need to be added after a table already contains data.

### 🖆 Add a Constraint

```sql
ALTER TABLE products
ADD CONSTRAINT products_price_check
CHECK (price >= 0);
```

PostgreSQL normally validates existing rows when adding a check constraint.

If existing data violates the rule, the operation fails.

### 🖆 Add a NOT VALID Constraint

For certain check and foreign key constraints, PostgreSQL supports `NOT VALID`.

```sql
ALTER TABLE orders
ADD CONSTRAINT orders_customer_id_fkey
FOREIGN KEY (customer_id)
REFERENCES customers(id)
NOT VALID;
```

The constraint is enforced for new or modified rows, but existing rows are not immediately scanned for validation.

Validate it separately:

```sql
ALTER TABLE orders
VALIDATE CONSTRAINT orders_customer_id_fkey;
```

This can help reduce the impact of introducing constraints on large production tables.

### 🖆 Add a UNIQUE Constraint to a Large Table

Creating a unique constraint directly may require an index build that blocks certain concurrent operations.

For a large PostgreSQL table, a common approach is:

```sql
CREATE UNIQUE INDEX CONCURRENTLY users_email_uidx
ON users(email);
```

Then attach the index as a constraint:

```sql
ALTER TABLE users
ADD CONSTRAINT users_email_key
UNIQUE USING INDEX users_email_uidx;
```

`CREATE INDEX CONCURRENTLY` cannot run inside a transaction block. It also has operational considerations, including possible invalid indexes after failures and the need to ensure existing data satisfies uniqueness.

### 🖆 Find Existing Constraint Violations

Before adding constraints, inspect the existing data.

For example, find negative product prices:

```sql
SELECT *
FROM products
WHERE price < 0;
```

Find duplicate emails:

```sql
SELECT
    email,
    COUNT(*) AS duplicate_count
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

Find orders referencing nonexistent customers:

```sql
SELECT o.*
FROM orders o
LEFT JOIN customers c
    ON c.id = o.customer_id
WHERE c.id IS NULL;
```

Correct invalid records before validating the new rules.

# 🗁 Constraints and Application Validation

Application validation and database constraints solve related but different problems.

### 🖆 Application-Level Validation

Application validation can provide user-friendly messages before a database operation.

Example:

```javascript
function validateProduct(product) {
    if (!product.name || product.name.trim() === "") {
        throw new Error("Product name is required");
    }

    if (product.price < 0) {
        throw new Error("Product price cannot be negative");
    }
}
```

Advantages:

* Better error messages.
* Early feedback.
* Validation of complex business workflows.
* Integration with API request schemas.

Limitations:

* Different services may implement different rules.
* Direct database operations can bypass validation.
* Concurrent requests can invalidate pre-checks.

### 🖆 Database-Level Validation

Database constraints enforce integrity at the storage layer.

Advantages:

* Centralized enforcement.
* Protection against concurrent writes.
* Consistent behavior across database clients.
* Stronger guarantees for critical data rules.

Limitations:

* Database error messages may need translation.
* Some complex rules cannot be expressed with ordinary constraints.
* Adding constraints to large tables may require careful migration planning.

### 🖆 Recommended Approach

Use both layers.

The application should validate data early and communicate meaningful errors. The database should enforce essential integrity rules that must remain true regardless of the client.

For example, checking whether an email already exists in application code can improve user experience, but a unique database constraint is still necessary to prevent concurrent duplicate registrations.

# 🗁 Constraints and Transactions

Constraints interact closely with transaction processing.

### 🖆 Constraint Enforcement During INSERT

```sql
BEGIN;

INSERT INTO products (name, price)
VALUES ('Monitor', 250.00);

COMMIT;
```

If a constraint is violated, the statement fails.

In PostgreSQL, an error inside a transaction normally leaves the transaction in an aborted state until it is rolled back or recovered through a savepoint.

### 🖆 Recovering with SAVEPOINT

```sql
BEGIN;

SAVEPOINT before_insert;

INSERT INTO products (name, price)
VALUES ('Invalid Product', -100);

ROLLBACK TO SAVEPOINT before_insert;

INSERT INTO products (name, price)
VALUES ('Valid Product', 100);

COMMIT;
```

The invalid operation is rolled back to the savepoint, allowing the transaction to continue.

### 🖆 Deferrable Constraints

Some unique, primary key, foreign key, and exclusion constraints can be declared deferrable.

Example:

```sql
CREATE TABLE account_transfers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    reference_code VARCHAR(100) NOT NULL,

    CONSTRAINT account_transfers_reference_key
        UNIQUE (reference_code)
        DEFERRABLE INITIALLY IMMEDIATE
);
```

A deferrable constraint can be checked later within a transaction:

```sql
BEGIN;

SET CONSTRAINTS account_transfers_reference_key DEFERRED;

-- Perform related changes.

COMMIT;
```

A `NOT NULL` or `CHECK` constraint cannot be deferred in PostgreSQL.

# 🗁 Common Constraint Design Mistakes

### 🖆 Relying Only on Application Validation

An application-level uniqueness check can fail under concurrency.

Two requests may both observe that an email is available and then attempt to insert it.

A unique database constraint is the reliable final enforcement mechanism.

### 🖆 Forgetting NOT NULL

A check such as:

```sql
CHECK (price >= 0)
```

does not reject NULL.

Use `NOT NULL` when the value is mandatory.

### 🖆 Overusing CHECK Constraints

Avoid using check constraints for rules that depend on other rows or tables.

Use appropriate relational constraints or other database mechanisms.

### 🖆 Using CASCADE Without Understanding Ownership

`ON DELETE CASCADE` can remove large numbers of dependent records.

Use it when the child record's lifecycle genuinely depends on the parent.

For independently meaningful records, consider `RESTRICT` or `NO ACTION`.

### 🖆 Forgetting Foreign Key Indexes

Foreign keys do not automatically create indexes on referencing columns in PostgreSQL.

Add indexes based on query patterns and referential-action performance requirements.

### 🖆 Adding Constraints Without Checking Existing Data

Existing rows may violate newly introduced rules.

Inspect, clean, and validate data before deploying the constraint.

### 🖆 Creating Redundant Constraints

A primary key already guarantees uniqueness and non-nullability.

Adding a separate unique constraint on exactly the same key columns is usually unnecessary.

### 🖆 Treating DEFAULT as Validation

A default value applies when a column is omitted or `DEFAULT` is specified. It does not prevent an explicit invalid value.

Use appropriate constraints to validate data.

# 🗁 Practical Database Design Example

The following schema combines several constraints for a simple online learning platform.

### 🖆 Create Students

```sql
CREATE TABLE students (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    full_name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT students_pkey PRIMARY KEY (id),
    CONSTRAINT students_email_key UNIQUE (email),
    CONSTRAINT students_full_name_check
        CHECK (LENGTH(TRIM(full_name)) > 0)
);
```

### 🖆 Create Courses

```sql
CREATE TABLE courses (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    title VARCHAR(200) NOT NULL,
    price NUMERIC(12, 2) NOT NULL DEFAULT 0,
    is_published BOOLEAN NOT NULL DEFAULT FALSE,

    CONSTRAINT courses_pkey PRIMARY KEY (id),
    CONSTRAINT courses_price_check CHECK (price >= 0),
    CONSTRAINT courses_title_check
        CHECK (LENGTH(TRIM(title)) > 0)
);
```

### 🖆 Create Enrollments

```sql
CREATE TABLE enrollments (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrollment_status VARCHAR(30) NOT NULL DEFAULT 'active',
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT enrollments_pkey PRIMARY KEY (id),

    CONSTRAINT enrollments_student_id_fkey
        FOREIGN KEY (student_id)
        REFERENCES students(id)
        ON DELETE CASCADE,

    CONSTRAINT enrollments_course_id_fkey
        FOREIGN KEY (course_id)
        REFERENCES courses(id)
        ON DELETE RESTRICT,

    CONSTRAINT enrollments_student_course_key
        UNIQUE (student_id, course_id),

    CONSTRAINT enrollments_status_check
        CHECK (
            enrollment_status IN (
                'active',
                'completed',
                'cancelled'
            )
        )
);
```

### 🖆 Create Supporting Indexes

```sql
CREATE INDEX enrollments_course_id_idx
ON enrollments(course_id);

CREATE INDEX enrollments_student_id_enrolled_at_idx
ON enrollments(student_id, enrolled_at DESC);
```

The unique constraint on `(student_id, course_id)` already creates an index whose leading column is `student_id`. The second index may be useful for queries that retrieve a student's enrollments in descending enrollment time. The separate course index supports lookups by course.

### 🖆 Test the Constraints

Valid insert:

```sql
INSERT INTO students (full_name, email)
VALUES ('Alice Johnson', 'alice@example.com');
```

Invalid email duplication:

```sql
INSERT INTO students (full_name, email)
VALUES ('Another Alice', 'alice@example.com');
```

Invalid course price:

```sql
INSERT INTO courses (title, price)
VALUES ('Database Fundamentals', -50);
```

Invalid foreign key:

```sql
INSERT INTO enrollments (student_id, course_id)
VALUES (999999, 1);
```

Duplicate enrollment:

```sql
INSERT INTO enrollments (student_id, course_id)
VALUES (1, 1);

INSERT INTO enrollments (student_id, course_id)
VALUES (1, 1);
```

The database rejects operations that violate the defined rules.

# 🗁 Best Practices

* Define integrity rules during initial schema design.
* Use primary keys for reliable row identification.
* Use unique constraints for business-level uniqueness.
* Use foreign keys to enforce relationships.
* Use `NOT NULL` for mandatory values.
* Use `CHECK` constraints for row-level validation.
* Use defaults for predictable initial values.
* Name constraints consistently.
* Index referencing foreign key columns when query patterns justify it.
* Inspect existing data before adding constraints.
* Use `NOT VALID` and separate validation when appropriate for large PostgreSQL tables.
* Prefer constraints over application-only checks for critical integrity requirements.
* Avoid duplicating rules unnecessarily.
* Consider transaction behavior and concurrent operations.
* Document complex business rules and their enforcement mechanisms.

# 🗁 Exercises

### 🖆 Exercise: User Management Constraints

Design a `users` table with:

* A primary key.
* A required username.
* A unique email address.
* An active-state Boolean column.
* A creation timestamp.
* A check constraint preventing empty usernames.

### 🖆 Exercise: E-Commerce Constraints

Design the following tables:

* `customers`
* `products`
* `orders`
* `order_items`

Requirements:

* Every order must reference an existing customer.
* Product prices cannot be negative.
* Order item quantities must be positive.
* An order cannot contain the same product more than once.
* Deleting an order should delete its order items.
* Products referenced by order items should not be deleted while those references exist.

### 🖆 Exercise: Existing Data Validation

Given a table containing existing records, write SQL queries to identify:

* Duplicate email addresses.
* Negative product prices.
* NULL values in mandatory columns.
* Foreign key values without matching parent records.
* Duplicate combinations of two business columns.

### 🖆 Exercise: Constraint Migration

Create a migration that adds a foreign key to an existing large table using `NOT VALID`, then validates it separately.

Explain why this approach may be useful during production deployment.

# 🗁 Knowledge Check

### 🖆 Questions

* What is the purpose of database constraints?
* What is the difference between `NOT NULL` and `CHECK`?
* How does a primary key differ from a unique constraint?
* Can a unique constraint allow multiple NULL values in PostgreSQL?
* What is a composite unique constraint?
* What does a foreign key enforce?
* What is the difference between `CASCADE` and `RESTRICT`?
* Does PostgreSQL automatically index referencing foreign key columns?
* Why does a check constraint not replace `NOT NULL`?
* What is the purpose of `NOT VALID`?
* Why is a database unique constraint necessary even when the application checks for duplicates?
* Which PostgreSQL constraint types can be deferred?

### 🖆 Answers

* Constraints enforce data integrity and prevent invalid database states.
* `NOT NULL` rejects NULL values; `CHECK` validates a Boolean expression and allows NULL results.
* A primary key uniquely identifies rows and cannot contain NULL; a table can have only one primary key constraint.
* Yes. By default, NULL values are considered distinct for uniqueness.
* It enforces uniqueness across a combination of columns.
* A foreign key ensures referenced values exist in the referenced table or key.
* `CASCADE` propagates changes; `RESTRICT` prevents the referenced operation.
* No. PostgreSQL does not automatically index referencing columns.
* A check expression that evaluates to NULL passes.
* It allows certain constraints to be enforced for new changes while existing records are validated separately.
* Application checks can race under concurrent requests; database uniqueness is enforced atomically.
* PostgreSQL supports deferrable primary key, unique, foreign key, and exclusion constraints. `NOT NULL` and `CHECK` constraints are not deferrable.

# 🗁 Key Takeaways

* Database constraints are fundamental to relational data integrity.
* Primary keys identify records.
* Unique constraints prevent duplicate values or combinations.
* Foreign keys enforce referential integrity.
* `NOT NULL` ensures required values are present.
* `CHECK` validates row-level conditions.
* Defaults supply values when columns are omitted.
* PostgreSQL supports advanced features such as deferrable constraints, partial unique indexes, and exclusion constraints.
* Application validation and database constraints should complement each other.
* Constraint migrations should account for existing data, table size, and production workload.

# 🗁 Further Reading

* [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
* [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
* [PostgreSQL — CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [PostgreSQL — SET CONSTRAINTS](https://www.postgresql.org/docs/current/sql-set-constraints.html)
