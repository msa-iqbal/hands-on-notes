# Primary Keys in Database Design

A **primary key** is a column or combination of columns that uniquely identifies every row in a database table.

It is one of the most important concepts in relational database design because it provides a reliable way to identify records, establish relationships, and maintain data integrity.

For example, consider a customer table:

| customer_id | name | email |
| ---: | --- | --- |
| 101 | Alice | <alice@example.com> |
| 102 | Bob | <bob@example.com> |
| 103 | Charlie | <charlie@example.com> |

The `customer_id` column uniquely identifies each customer.

Even if two customers have the same name, their primary keys distinguish them.

A primary key is therefore the foundation of entity identity in a relational database.

# 🗁 What Is a Primary Key?

A primary key is a constraint that enforces two essential properties:

* **Uniqueness:** Every row must have a unique primary key value.
* **Non-nullability:** A primary key cannot contain `NULL`.

A table can have only one primary key constraint, but that constraint can contain multiple columns.

Example:

```sql
CREATE TABLE customer (
    customer_id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL
);
```

Insert records:

```sql
INSERT INTO customer (customer_id, name, email)
VALUES
    (101, 'Alice', 'alice@example.com'),
    (102, 'Bob', 'bob@example.com');
```

Attempting to insert another customer with the same ID:

```sql
INSERT INTO customer (customer_id, name, email)
VALUES (101, 'Charlie', 'charlie@example.com');
```

The database rejects this operation because the primary key value `101` already exists.

Similarly, a primary key cannot be null:

```sql
INSERT INTO customer (customer_id, name, email)
VALUES (NULL, 'David', 'david@example.com');
```

This operation also fails.

# 🗁 Characteristics of Primary Keys

A well-designed primary key should have the following characteristics.

### 🖆 Unique

Every record must have a distinct primary key value.

```text
customer_id
-----------
101
102
103
104
```

Duplicate values are not allowed.

### 🖆 Not Null

A primary key cannot contain `NULL`.

Every record must have an identifiable key.

### 🖆 Stable

A primary key should not change frequently.

For example, using a customer's email address as a primary key is often a poor choice because customers may change their email addresses.

A stable identifier such as `customer_id` is generally preferable.

### 🖆 Minimal

A primary key should contain only the columns necessary to identify a record uniquely.

For example, if `student_id` uniquely identifies a student, combining it with the student's name is unnecessary.

### 🖆 Available for Relationships

Other tables can reference a primary key through foreign keys.

For example:

```text
Customer
-------------------------
customer_id (PK)
name

Order
-------------------------
order_id (PK)
customer_id (FK)
order_date
```

The `customer_id` in `Order` references the primary key in `Customer`.

# 🗁 Types of Primary Keys

Primary keys can be designed in several ways depending on the data model and business requirements.

### 🖆 Natural Key

A **natural key** is an existing real-world attribute or combination of attributes that uniquely identifies a record.

Examples:

* National identification number.
* ISBN for a book edition.
* Vehicle identification number (VIN).
* A globally unique business registration number.

Example:

```sql
CREATE TABLE book (
    isbn VARCHAR(20) PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(150)
);
```

Here, ISBN is used as the primary key.

Advantages:

* Represents meaningful business information.
* May eliminate the need for an additional identifier.
* Can be naturally unique within its defined domain.

Disadvantages:

* Business identifiers can change.
* Some natural identifiers are lengthy.
* Privacy or regulatory considerations may make them unsuitable.
* Their uniqueness may depend on external standards or business rules.

A natural key is appropriate when the identifier is genuinely stable and reliably unique.

### 🖆 Surrogate Key

A **surrogate key** is an artificial identifier created specifically to identify a database record.

It has no necessary business meaning.

Examples:

* Auto-incrementing integer.
* Database-generated identity.
* UUID.

Example:

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

The database generates `customer_id` automatically.

Advantages:

* Independent of changing business information.
* Usually simple to reference.
* Provides a compact identifier when using integer keys.
* Separates record identity from business attributes.

Disadvantages:

* Requires an additional column.
* Does not automatically enforce uniqueness of business attributes.
* Can introduce coordination or generation considerations in distributed systems, depending on the identifier strategy.

Surrogate keys are widely used in application database design.

### 🖆 Composite Primary Key

A **composite primary key** consists of two or more columns that together uniquely identify a record.

Example: A student can enroll in multiple courses, and a course can have multiple students.

```sql
CREATE TABLE enrollment (
    student_id BIGINT NOT NULL,
    course_id BIGINT NOT NULL,
    enrollment_date DATE NOT NULL DEFAULT CURRENT_DATE,

    PRIMARY KEY (student_id, course_id)
);
```

The combination of `student_id` and `course_id` uniquely identifies each enrollment.

Example:

| student_id | course_id | enrollment_date |
| ---: | ---: | --- |
| 101 | 10 | 2026-01-10 |
| 101 | 20 | 2026-01-12 |
| 102 | 10 | 2026-01-15 |

The same student can enroll in different courses, and the same course can have different students.

However, the same student-course combination cannot appear twice.

Advantages:

* Represents natural uniqueness of combinations.
* Avoids an unnecessary identifier in some junction tables.
* Enforces relationship-level uniqueness directly.

Disadvantages:

* Foreign keys referencing the record must include all key columns.
* Indexes and joins may involve multiple columns.
* Changing key components can be complicated.
* Some ORMs and application interfaces handle composite identifiers less conveniently.

If repeated enrollment attempts are allowed, a composite key of only `student_id` and `course_id` is insufficient. Add an attempt number or use a separate enrollment identifier.

### 🖆 UUID Primary Key

A **UUID (Universally Unique Identifier)** is a 128-bit identifier commonly represented as a hexadecimal string with hyphens.

Example:

```text
550e8400-e29b-41d4-a716-446655440000
```

UUIDs are useful when identifiers need to be generated independently by different application instances or services.

PostgreSQL supports the `UUID` data type:

```sql
CREATE TABLE customer (
    customer_id UUID PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);
```

Generate a UUID in PostgreSQL:

```sql
INSERT INTO customer (customer_id, name)
VALUES (
    gen_random_uuid(),
    'Alice'
);
```

PostgreSQL provides `gen_random_uuid()` for generating UUID version 4 values.

Advantages:

* Can be generated without a centralized database sequence.
* Useful across distributed systems.
* Difficult to guess compared with sequential identifiers.
* Makes merging independently generated records easier.

Disadvantages:

* Uses more storage than a `BIGINT`.
* Indexes are larger.
* Random UUID insertion can cause less favorable B-tree page locality and write patterns.
* UUIDs are less convenient for manual inspection.

UUID version 7 provides time-ordered identifiers and can improve index locality compared with random UUID version 4, depending on workload and implementation.

A UUID is not an authorization mechanism or a substitute for access control.

# 🗁 Primary Key vs. Unique Constraint

A primary key and a unique constraint both enforce uniqueness, but they have different roles.

| Feature | Primary Key | Unique Constraint |
| --- | --- | --- |
| Purpose | Identifies each row | Enforces uniqueness |
| Number per table | One primary key constraint | Multiple allowed |
| NULL values | Not allowed | Database-specific behavior |
| Foreign key target | Yes | Yes, when eligible |
| Main role | Entity identity | Additional uniqueness rules |

Example:

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL UNIQUE,
    username VARCHAR(100) NOT NULL UNIQUE,
    name VARCHAR(150) NOT NULL
);
```

Here:

* `customer_id` is the primary key.
* `email` is a unique business identifier.
* `username` is another unique business identifier.

The table has one primary key and two unique constraints.

**PostgreSQL note:** By default, a unique constraint permits multiple `NULL` values because nulls are treated as distinct for uniqueness. PostgreSQL also supports `UNIQUE NULLS NOT DISTINCT` when null values should be treated as equal for uniqueness purposes.

# 🗁 Creating Primary Keys in PostgreSQL

### 🖆 Primary Key During Table Creation

```sql
CREATE TABLE product (
    product_id BIGINT PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(12, 2) NOT NULL
);
```

### 🖆 Named Primary Key Constraint

Naming constraints makes database maintenance easier.

```sql
CREATE TABLE category (
    category_id BIGINT NOT NULL,
    name VARCHAR(100) NOT NULL,

    CONSTRAINT pk_category
        PRIMARY KEY (category_id)
);
```

### 🖆 Adding a Primary Key to an Existing Table

```sql
ALTER TABLE product
ADD CONSTRAINT pk_product
PRIMARY KEY (product_id);
```

This operation fails if the table contains duplicate or null values in the selected key columns.

Before adding the constraint, inspect duplicates:

```sql
SELECT
    product_id,
    COUNT(*) AS total
FROM product
GROUP BY product_id
HAVING COUNT(*) > 1;
```

Check null values:

```sql
SELECT *
FROM product
WHERE product_id IS NULL;
```

Both queries should return no problematic records before the constraint is added.

### 🖆 Removing a Primary Key

```sql
ALTER TABLE product
DROP CONSTRAINT pk_product;
```

In PostgreSQL, a primary key creates a unique B-tree index automatically.

Dropping the primary key constraint also removes its associated index unless the index is independently required or has been detached through an appropriate operation.

# 🗁 Auto-Generated Primary Keys

Many applications use automatically generated identifiers.

PostgreSQL supports identity columns:

```sql
CREATE TABLE customer (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE
);
```

Insert a customer without providing the identifier:

```sql
INSERT INTO customer (name, email)
VALUES ('Alice', 'alice@example.com');
```

Retrieve the generated ID:

```sql
INSERT INTO customer (name, email)
VALUES ('Bob', 'bob@example.com')
RETURNING customer_id;
```

### 🖆 GENERATED ALWAYS AS IDENTITY

The database normally generates the identifier and rejects explicitly supplied values unless `OVERRIDING SYSTEM VALUE` is used.

```sql
CREATE TABLE example_always (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY
);
```

### 🖆 GENERATED BY DEFAULT AS IDENTITY

The database generates an identifier when one is not provided, but explicit values can also be supplied.

```sql
CREATE TABLE example_default (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY
);
```

Identity columns are generally preferred over PostgreSQL's older `SERIAL` shorthand for new schemas.

# 🗁 Primary Keys and Indexes

A primary key is not merely a logical constraint. In PostgreSQL, defining a primary key automatically creates a unique B-tree index.

Example:

```sql
CREATE TABLE orders (
    order_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    order_date DATE NOT NULL
);
```

PostgreSQL creates an index supporting efficient lookups by `order_id`.

Example:

```sql
SELECT *
FROM orders
WHERE order_id = 1001;
```

The query planner may use the primary key index to locate the record efficiently.

Important considerations:

* Primary key indexes enforce uniqueness.
* Primary key indexes support equality lookups.
* Primary key indexes can support joins.
* Primary key indexes consume storage.
* Primary key indexes add maintenance work during inserts, updates, and deletes.

A primary key does not automatically create an index on every foreign-key column referencing it.

For example, an index on `orders.customer_id` may be useful for joins and parent deletion or update checks:

```sql
CREATE INDEX idx_orders_customer_id
ON orders(customer_id);
```

# 🗁 Choosing an Appropriate Primary Key

Selecting a primary key is an important database design decision.

Consider the following options:

| Requirement | Possible choice |
| --- | --- |
| Simple application table | BIGINT identity |
| Globally generated identifier | UUID |
| Natural business identity | Stable natural key |
| Junction table | Composite primary key |
| Distributed record creation | UUID or another distributed ID strategy |
| Historical or repeated relationship records | Dedicated surrogate key or expanded composite key |

### 🖆 Integer vs. UUID

| Feature | BIGINT | UUID |
| --- | --- | --- |
| Size | 8 bytes | 16 bytes |
| Generation | Usually database-generated | Can be generated independently |
| Index size | Generally smaller | Generally larger |
| Sequential ordering | Naturally sequential with identity | Depends on UUID version |
| Distributed generation | Requires strategy for coordination or allocation | Convenient |
| Readability | Easier to inspect | Longer identifier |

There is no universally best choice. Select based on system architecture, data volume, indexing behavior, and identifier-generation requirements.

# 🗁 Common Primary Key Mistakes

**Using mutable attributes as primary keys**

An email address or username may change. Prefer a stable identifier when the business value is mutable.

**Using duplicate or nullable columns**

A primary key must uniquely identify every row and cannot contain null values.

**Creating unnecessarily large composite keys**

Large keys increase the complexity of foreign keys and indexes.

**Assuming a surrogate key enforces business uniqueness**

An auto-generated ID does not prevent duplicate email addresses or usernames. Add appropriate unique constraints.

**Using random UUIDs without considering index behavior**

Random UUIDs can increase index page fragmentation and reduce locality in write-heavy workloads.

**Changing primary keys frequently**

Primary keys are often referenced by many tables. Changing them can require cascading updates and complicate application logic.

**Assuming every table must use a single-column key**

Composite primary keys are appropriate when the combination of attributes naturally identifies a record.

# 🗁 Best Practices

* Give every relational table a clearly defined primary key.
* Choose stable and reliable identifiers.
* Prefer surrogate keys when business identifiers are mutable or unsuitable.
* Use natural keys when they are genuinely stable and unique.
* Use composite keys when they naturally represent relationship identity.
* Add unique constraints for important business identifiers.
* Choose appropriate data types.
* Consider index size and write performance.
* Avoid exposing internal identifiers as authorization secrets.
* Document primary key decisions and their business rationale.

# 🗁 Practical Exercise

### 🖆 Exercise: E-Commerce Database

Design primary keys for these entities:

* Customer
* Product
* Category
* Order
* OrderItem
* Payment
* ProductReview

Requirements:

* Customers have unique email addresses.
* Products have unique SKUs.
* An order contains multiple products.
* A customer can review a product.
* A customer may review the same product only once.

Determine:

* Which tables should use surrogate keys?
* Which columns should have unique constraints?
* Should `OrderItem` use a composite key or a separate ID?
* What should uniquely identify a product review?

### 🖆 Exercise: Student Enrollment

Create tables for students, courses, and enrollments.

Requirements:

* Every student has a unique student ID.
* Every course has a unique course ID.
* A student can enroll in multiple courses.
* A course can have multiple students.
* The same student cannot enroll in the same course twice.

Use a composite primary key for the enrollment table.

### 🖆 Exercise: UUID vs. BIGINT

Consider an application with multiple independent services that generate records before synchronizing with a central database.

Explain:

* Why UUIDs may be useful.
* What storage and indexing trade-offs they introduce.
* Whether UUID version 4 or version 7 is more appropriate for the workload.

# 🗁 Knowledge Check

* What is a primary key?
* Why must a primary key be unique and non-null?
* What is the difference between natural and surrogate keys?
* What is a composite primary key?
* What is a UUID?
* Can a table have multiple primary key constraints?
* What is the difference between a primary key and a unique constraint?
* Does PostgreSQL automatically create an index for a primary key?
* Why might a BIGINT identity column be preferable to a random UUID?
* Why should a surrogate key be combined with business-level unique constraints where necessary?

# 🗁 Key Takeaways

* A primary key uniquely identifies each row in a table.
* A primary key must be unique and cannot contain null values.
* A table can have only one primary key constraint, which may contain multiple columns.
* Natural keys use existing business identifiers.
* Surrogate keys are artificial identifiers created for database identity.
* Composite keys use multiple columns to identify a record.
* UUIDs are useful for independently generated identifiers in distributed systems.
* PostgreSQL automatically creates a unique B-tree index for primary keys.
* Primary key design affects relationships, indexing, storage, and application architecture.

# 🗁 Further Reading

* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Identity Columns](https://www.postgresql.org/docs/current/ddl-identity-columns.html)
* [PostgreSQL Documentation — UUID Type](https://www.postgresql.org/docs/current/datatype-uuid.html)
* [PostgreSQL Documentation — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
