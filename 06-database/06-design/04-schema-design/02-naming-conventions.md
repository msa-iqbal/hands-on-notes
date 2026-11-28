# Database Naming Conventions

Consistent database naming conventions make schemas easier to understand, maintain, query, review, and evolve. A well-designed naming system helps developers identify tables, columns, constraints, indexes, relationships, and database objects without repeatedly inspecting their definitions.

Naming conventions are especially important in collaborative projects where multiple developers, services, and teams interact with the same database.

This document covers practical naming conventions for relational databases, with PostgreSQL examples.

# 🗁 Why Naming Conventions Matter

Database names are part of the schema's interface. They appear in SQL queries, application code, migrations, reports, monitoring tools, and administrative scripts.

Consistent naming provides several benefits:

* **Readability:** Object names communicate their purpose.
* **Consistency:** Developers can predict names without searching.
* **Maintainability:** Schema changes are easier to understand.
* **Collaboration:** Teams follow a shared vocabulary.
* **Tool compatibility:** Predictable names simplify ORM mappings and migration scripts.
* **Reduced ambiguity:** Clear names distinguish identifiers, timestamps, relationships, and business concepts.

Consider two schemas:

```sql
-- Inconsistent naming
CREATE TABLE UserInfo (
    UserID SERIAL PRIMARY KEY,
    user_name VARCHAR(100),
    CreatedAt TIMESTAMP
);

-- Consistent naming
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

The second example follows a predictable naming style and uses descriptive column names.

# 🗁 General Naming Principles

### 🖆 Use Descriptive Names

Choose names that communicate an object's purpose.

```sql
-- Unclear
CREATE TABLE data (
    x INTEGER,
    y TEXT
);

-- Descriptive
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    price NUMERIC(10, 2) NOT NULL
);
```

Avoid names that require developers to inspect application code to understand their meaning.

### 🖆 Be Consistent

Use one naming style throughout the database.

For example, do not mix:

```text
user_profiles
OrderItems
productCategories
payment_methods
```

Prefer one consistent convention:

```text
user_profiles
order_items
product_categories
payment_methods
```

Consistency is generally more valuable than choosing a particular naming style.

### 🖆 Prefer Meaningful Singular or Plural Forms

Tables commonly use either singular or plural nouns.

Singular:

```text
user
product
order
payment
```

Plural:

```text
users
products
orders
payments
```

Both approaches are valid. Choose one and apply it consistently.

This curriculum uses plural table names because they naturally describe collections of records.

### 🖆 Avoid Unnecessary Abbreviations

Abbreviations can make names difficult to interpret.

```text
-- Unclear
usr_addr
prod_cat
ord_dt

-- Clear
user_address
product_category
order_date
```

Common, widely understood abbreviations such as `id`, `url`, and `ip` are generally acceptable.

### 🖆 Avoid Reserved Keywords

Do not use SQL reserved words as object names.

Problematic examples include:

```sql
CREATE TABLE user (
    order INTEGER,
    select TEXT
);
```

Some names may be accepted by a particular database version or require quoting, but relying on quoted reserved identifiers makes queries harder to maintain.

Prefer:

```sql
CREATE TABLE users (
    display_order INTEGER,
    selection TEXT
);
```

### 🖆 Keep Names Reasonably Short

Names should be descriptive without becoming unnecessarily long.

```text
-- Excessively long
customer_transaction_payment_confirmation_records

-- More manageable
payment_confirmations
```

PostgreSQL identifiers are limited to 63 bytes by default. Longer identifiers are truncated, which can cause unexpected collisions or confusion.

Use concise names that preserve their meaning.

# 🗁 Table Naming Conventions

### 🖆 Use Consistent Table Names

This curriculum uses lowercase plural nouns with snake_case.

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(200) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL
);
```

### 🖆 Name Junction Tables Clearly

For many-to-many relationships, combine the names of the participating entities.

```sql
CREATE TABLE students (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE courses (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL
);

CREATE TABLE student_courses (
    student_id BIGINT NOT NULL REFERENCES students(id),
    course_id BIGINT NOT NULL REFERENCES courses(id),
    enrolled_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (student_id, course_id)
);
```

For relationship tables with substantial business meaning, use an entity-oriented name such as `enrollments`, `subscriptions`, or `order_items`.

### 🖆 Avoid Generic Table Names

Names such as `data`, `records`, `information`, and `details` rarely communicate enough context.

Prefer domain-specific names:

```text
customer_addresses
invoice_items
shipment_events
employee_profiles
```

# 🗁 Column Naming Conventions

### 🖆 Use Snake Case

Snake case separates words using underscores.

```sql
CREATE TABLE customer_profiles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email_address VARCHAR(255),
    phone_number VARCHAR(30)
);
```

Avoid mixing naming styles:

```text
firstName
last_name
EMAIL
phoneNumber
```

PostgreSQL folds unquoted identifiers to lowercase. Using lowercase snake_case avoids unnecessary quoting.

### 🖆 Use Consistent Primary Key Names

A common convention is to name the primary key column `id`.

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id)
);
```

Another valid convention is entity-specific identifiers:

```text
customer_id
order_id
product_id
```

Both are acceptable. A database can use `id` as each table's primary key while using entity-specific names for foreign keys.

### 🖆 Name Foreign Keys After Referenced Entities

Use the referenced entity name followed by `_id`.

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL REFERENCES customers(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

For multiple references to the same table, use role-specific names:

```sql
CREATE TABLE tasks (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    created_by_id BIGINT REFERENCES users(id),
    assigned_to_id BIGINT REFERENCES users(id)
);
```

This makes the meaning of each relationship explicit.

### 🖆 Use Boolean Names That Express Meaning

Boolean columns should communicate a clear yes-or-no condition.

Common prefixes include:

* `is_`
* `has_`
* `can_`
* `should_`

Examples:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    is_verified BOOLEAN NOT NULL DEFAULT FALSE,
    has_completed_profile BOOLEAN NOT NULL DEFAULT FALSE
);
```

Avoid ambiguous names such as `status_flag`, `active_value`, or `enabled_data`.

For more complex lifecycle states, use a descriptive status column rather than several unrelated booleans.

### 🖆 Use Consistent Timestamp Names

Timestamp columns should describe the event they represent.

Common conventions:

| Column | Meaning |
| --- | --- |
| `created_at` | Record creation time |
| `updated_at` | Last modification time |
| `deleted_at` | Soft-deletion time |
| `published_at` | Publication time |
| `expires_at` | Expiration time |
| `last_login_at` | Most recent login time |
| `verified_at` | Verification time |

Example:

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(250) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMPTZ
);
```

A default value does not automatically update `updated_at` when a row changes. Maintain it through application logic or a database trigger.

### 🖆 Use Consistent Date and Time Types

Choose column names and data types that accurately describe the stored value.

```sql
CREATE TABLE events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    event_date DATE NOT NULL,
    starts_at TIMESTAMPTZ NOT NULL,
    duration_minutes INTEGER NOT NULL
);
```

Use:

* `DATE` for calendar dates.
* `TIME` for time of day without a date.
* `TIMESTAMP` for a timestamp without time-zone semantics.
* `TIMESTAMPTZ` for an absolute point in time.

The suffix `_at` commonly indicates a timestamp, while `_date` indicates a calendar date.

### 🖆 Avoid Ambiguous Generic Column Names

Names such as `value`, `type`, `name`, and `status` can be acceptable when their meaning is obvious within the table. Otherwise, make them more specific.

```sql
-- Less descriptive
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    type TEXT,
    value NUMERIC(12, 2),
    status TEXT
);

-- More descriptive
CREATE TABLE payments (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    payment_method TEXT,
    amount NUMERIC(12, 2),
    payment_status TEXT
);
```

Do not add redundant prefixes mechanically. A column named `product_name` inside `products` may be unnecessary when `name` is already unambiguous.

# 🗁 Constraint Naming Conventions

Explicit, predictable constraint names make schema maintenance easier.

A common pattern is:

```text
<table>_<column(s)>_<constraint_type>
```

Typical suffixes:

| Constraint | Suggested suffix |
| --- | --- |
| Primary key | `pkey` |
| Foreign key | `fkey` |
| Unique | `key` or `uq` |
| Check | `check` or `chk` |
| Not null | Usually implicit in PostgreSQL |

These are conventions, not mandatory database rules.

### 🖆 Primary Key Naming

Example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    username VARCHAR(100) NOT NULL,

    CONSTRAINT users_pkey PRIMARY KEY (id)
);
```

### 🖆 Foreign Key Naming

Example:

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,

    CONSTRAINT orders_customer_id_fkey
        FOREIGN KEY (customer_id)
        REFERENCES customers(id)
);
```

### 🖆 Unique Constraint Naming

Example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(255) NOT NULL,

    CONSTRAINT users_email_key UNIQUE (email)
);
```

### 🖆 Check Constraint Naming

Example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    price NUMERIC(12, 2) NOT NULL,

    CONSTRAINT products_price_check
        CHECK (price >= 0)
);
```

Explicit names make future changes easier:

```sql
ALTER TABLE products
DROP CONSTRAINT products_price_check;
```

### 🖆 Default Constraint Names in PostgreSQL

PostgreSQL generates names for constraints when explicit names are omitted.

For example, a primary key on `users.id` may receive the name `users_pkey`.

Generated names are often predictable, but explicit names are useful when a project requires a consistent convention across environments and migrations.

# 🗁 Index Naming Conventions

Indexes should have names that identify their table, indexed columns, and purpose.

A common pattern is:

```text
<table>_<column(s)>_idx
```

Examples:

```sql
CREATE INDEX users_email_idx
ON users(email);

CREATE INDEX orders_customer_id_idx
ON orders(customer_id);

CREATE INDEX orders_customer_id_created_at_idx
ON orders(customer_id, created_at);
```

### 🖆 Unique Index Names

Use a distinct suffix such as `_uidx` for manually created unique indexes.

```sql
CREATE UNIQUE INDEX users_username_uidx
ON users(username);
```

A unique constraint also creates a unique index automatically. When uniqueness is a business rule, prefer a `UNIQUE` constraint unless you need a specialized index definition.

### 🖆 Partial Index Names

Include a meaningful indication of the indexed subset when it improves clarity.

```sql
CREATE INDEX orders_pending_created_at_idx
ON orders(created_at)
WHERE status = 'pending';
```

### 🖆 Functional Index Names

Include the indexed expression's purpose.

```sql
CREATE INDEX users_lower_email_idx
ON users(LOWER(email));
```

### 🖆 Index Naming Considerations

* Keep names unique within the relevant PostgreSQL schema.
* Avoid names that imply an index type unless that information is useful.
* Use predictable suffixes.
* Include multiple columns in their actual index order.
* Do not create duplicate indexes simply to follow a naming convention.

# 🗁 Schema Naming Conventions

Schemas organize database objects into logical namespaces.

Use names that represent business domains or application modules.

Examples:

```sql
CREATE SCHEMA sales;
CREATE SCHEMA inventory;
CREATE SCHEMA accounting;
CREATE SCHEMA reporting;
```

A schema can contain related tables, views, functions, and other database objects.

Reference objects explicitly when appropriate:

```sql
SELECT *
FROM sales.orders;
```

Avoid creating schemas merely to mirror every application folder. Database schemas should represent useful organizational and security boundaries.

# 🗁 View and Materialized View Naming

Views should have descriptive names that communicate their purpose.

A common convention is to use a domain-oriented name, optionally with a suffix.

Examples:

```sql
CREATE VIEW active_customers AS
SELECT id, name, email
FROM customers
WHERE is_active = TRUE;
```

For materialized views, a `_mv` suffix can distinguish them from ordinary views:

```sql
CREATE MATERIALIZED VIEW monthly_sales_mv AS
SELECT
    DATE_TRUNC('month', created_at) AS sales_month,
    SUM(total_amount) AS total_sales
FROM orders
GROUP BY DATE_TRUNC('month', created_at);
```

Other teams prefer names such as `mv_monthly_sales`. Either convention works when consistently applied.

# 🗁 Function, Procedure, and Trigger Naming

### 🖆 Function Names

Use verbs or verb phrases that describe the operation or returned information.

```text
calculate_order_total
get_customer_balance
normalize_email
```

Example:

```sql
CREATE FUNCTION calculate_tax(amount NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
IMMUTABLE
AS $$
    SELECT amount * 0.15;
$$;
```

### 🖆 Procedure Names

Procedure names should communicate the business operation being performed.

```text
process_payment
close_account
archive_old_orders
```

### 🖆 Trigger Names

A common pattern is:

```text
<triggered_table>_<timing>_<event>_<purpose>_trg
```

Example:

```sql
CREATE TRIGGER users_before_update_updated_at_trg
BEFORE UPDATE ON users
FOR EACH ROW
EXECUTE FUNCTION update_updated_at_column();
```

The trigger name communicates:

* Table: `users`
* Timing: `before`
* Event: `update`
* Purpose: `updated_at`

Use a consistent convention that makes triggers easy to identify and maintain.

# 🗁 Naming Conventions Across Database Systems

Different database systems have different identifier rules. A naming convention should account for the database engine being used.

| Feature | PostgreSQL | MySQL | SQL Server |
| --- | --- | --- | --- |
| Common naming style | snake_case | snake_case | snake_case or PascalCase |
| Case behavior | Unquoted names folded to lowercase | Depends on platform and configuration for table names | Usually case-insensitive under common collations |
| Identifier quoting | Double quotes | Backticks | Square brackets or double quotes |
| Identifier length | 63 bytes by default | Generally 64 characters for table and column names | Generally 128 characters |

These are broad defaults; actual behavior can depend on database version, configuration, and object type.

For applications that may support multiple database engines, simple lowercase identifiers with underscores are a practical portability choice.

# 🗁 Complete Naming Convention Example

The following example combines consistent table, column, constraint, and index names for a small e-commerce database.

### 🖆 Create Customers

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT customers_pkey PRIMARY KEY (id),
    CONSTRAINT customers_email_key UNIQUE (email)
);
```

### 🖆 Create Products

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    name VARCHAR(200) NOT NULL,
    sku VARCHAR(80) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    stock_quantity INTEGER NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT products_pkey PRIMARY KEY (id),
    CONSTRAINT products_sku_key UNIQUE (sku),
    CONSTRAINT products_price_check CHECK (price >= 0),
    CONSTRAINT products_stock_quantity_check
        CHECK (stock_quantity >= 0)
);
```

### 🖆 Create Orders

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    customer_id BIGINT NOT NULL,
    order_number VARCHAR(50) NOT NULL,
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    total_amount NUMERIC(12, 2) NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT orders_pkey PRIMARY KEY (id),
    CONSTRAINT orders_order_number_key UNIQUE (order_number),
    CONSTRAINT orders_customer_id_fkey
        FOREIGN KEY (customer_id)
        REFERENCES customers(id)
        ON DELETE RESTRICT,
    CONSTRAINT orders_status_check
        CHECK (status IN ('pending', 'paid', 'shipped', 'cancelled')),
    CONSTRAINT orders_total_amount_check
        CHECK (total_amount >= 0)
);
```

### 🖆 Create Order Items

```sql
CREATE TABLE order_items (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    order_id BIGINT NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INTEGER NOT NULL,
    unit_price NUMERIC(12, 2) NOT NULL,

    CONSTRAINT order_items_pkey PRIMARY KEY (id),
    CONSTRAINT order_items_order_id_fkey
        FOREIGN KEY (order_id)
        REFERENCES orders(id)
        ON DELETE CASCADE,
    CONSTRAINT order_items_product_id_fkey
        FOREIGN KEY (product_id)
        REFERENCES products(id)
        ON DELETE RESTRICT,
    CONSTRAINT order_items_quantity_check CHECK (quantity > 0),
    CONSTRAINT order_items_unit_price_check CHECK (unit_price >= 0),
    CONSTRAINT order_items_order_product_key UNIQUE (order_id, product_id)
);
```

### 🖆 Create Supporting Indexes

```sql
CREATE INDEX orders_customer_id_created_at_idx
ON orders(customer_id, created_at DESC);

CREATE INDEX order_items_product_id_idx
ON order_items(product_id);
```

The primary key and unique constraints already create their supporting unique indexes. The additional indexes support common lookup and join patterns.

# 🗁 Naming Conventions Checklist

Use this checklist when designing a new database schema or reviewing an existing one.

* [ ] Table names use one consistent naming style.
* [ ] Column names use lowercase snake_case.
* [ ] Table names are descriptive and domain-oriented.
* [ ] Primary key columns follow a consistent convention.
* [ ] Foreign key columns identify their referenced entities.
* [ ] Boolean columns express clear yes-or-no conditions.
* [ ] Timestamp columns use meaningful suffixes such as `_at`.
* [ ] Constraint names follow a predictable pattern.
* [ ] Index names communicate indexed columns and purpose.
* [ ] View and materialized view names are distinguishable.
* [ ] Function and procedure names describe their operations.
* [ ] Trigger names identify timing, event, and purpose.
* [ ] Reserved keywords and unnecessary abbreviations are avoided.
* [ ] Identifiers remain within database-specific limits.
* [ ] Naming rules are documented and consistently enforced.

# 🗁 Common Naming Mistakes

### 🖆 Mixing Naming Styles

Using `userName`, `user_email`, and `USER_STATUS` in the same schema makes the database inconsistent.

Choose one style and enforce it.

### 🖆 Using Unclear Abbreviations

Names such as `usr`, `addr`, `qty`, and `txn` may be familiar to some developers but confusing to others.

Use full words unless the abbreviation is widely understood within the project.

### 🖆 Reusing the Same Meaning for Different Names

For example, using `created_on`, `created_at`, and `creation_date` for equivalent timestamps creates unnecessary variation.

Standardize equivalent concepts.

### 🖆 Using Different Names for the Same Concept

A database might use `customer_id` in one table, `client_id` in another, and `buyer_id` in a third even though all represent the same business entity.

Choose terminology that reflects the actual domain model.

### 🖆 Overusing Table Prefixes

Columns such as `users.user_id`, `users.user_name`, and `users.user_email` repeat information already communicated by the table name.

Prefer `users.id`, `users.name`, and `users.email` when the shorter names are unambiguous.

### 🖆 Renaming Objects Without Considering Dependencies

Renaming a table or column can affect:

* Application queries and ORM mappings.
* Views and database functions.
* Triggers and stored procedures.
* Reports and analytics.
* Migration scripts and deployment processes.
* External integrations.

Treat database renames as schema migrations and coordinate dependent application changes.

# 🗁 Exercises

### 🖆 Exercise: Standardize an Inconsistent Schema

Consider this schema:

```sql
CREATE TABLE UserData (
    UserID SERIAL PRIMARY KEY,
    UserName VARCHAR(100),
    emailAddress VARCHAR(255),
    Active BOOLEAN,
    CreatedAt TIMESTAMP
);

CREATE TABLE OrderInfo (
    OrderID SERIAL PRIMARY KEY,
    UserID INTEGER,
    OrderStatus VARCHAR(30),
    OrderDate TIMESTAMP
);
```

Rewrite it using the conventions covered in this document.

Your revised schema should include:

* Lowercase plural table names.
* Snake_case column names.
* Consistent primary and foreign key names.
* Explicit constraint names.
* Appropriate timestamp types.
* Meaningful Boolean column names.

### 🖆 Exercise: Design an Index Naming Strategy

Given these query patterns:

* Find users by email.
* Find orders belonging to a customer.
* Retrieve a customer's latest orders.
* Find products by SKU.

Create suitable indexes and name them consistently.

### 🖆 Exercise: Document Your Team Convention

Create a short database naming standard that defines:

* Table naming.
* Column naming.
* Primary and foreign key naming.
* Constraint naming.
* Index naming.
* Function and trigger naming.
* Identifier length and reserved-word rules.

Apply the standard to a small application schema.

# 🗁 Knowledge Check

### 🖆 Questions

* Why are consistent naming conventions important in database design?
* What is snake_case, and why is it commonly used with PostgreSQL?
* Why should foreign key columns have meaningful names?
* What naming pattern can be used for primary key and foreign key constraints?
* Why should Boolean columns use descriptive prefixes?
* What is the purpose of an index naming convention?
* Why should reserved SQL keywords be avoided as object names?
* What is PostgreSQL's default maximum identifier length?
* Why is it important to consider application dependencies before renaming a column?

### 🖆 Answers

* They improve readability, maintainability, collaboration, and consistency.
* Snake case separates words using underscores and avoids PostgreSQL's quoted-identifier case behavior.
* Meaningful foreign key names make relationships and query intent easier to understand.
* Patterns such as `<table>_pkey` and `<table>_<column>_fkey` are common.
* Prefixes such as `is_` and `has_` make Boolean meaning explicit.
* It makes indexes easier to identify, review, and maintain.
* Reserved keywords may require quoting and can make SQL harder to read and maintain.
* PostgreSQL uses a default maximum of 63 bytes for identifiers.
* Application queries, ORM mappings, views, functions, reports, and integrations may depend on the existing name.

# 🗁 Key Takeaways

* Database naming conventions are an important part of schema design.
* Use descriptive, consistent, and predictable identifiers.
* Lowercase snake_case is a practical convention for PostgreSQL.
* Use consistent names for tables, columns, primary keys, and foreign keys.
* Boolean and timestamp columns should communicate their meaning.
* Explicit constraint and index names simplify maintenance.
* Avoid reserved keywords, unclear abbreviations, and unnecessary prefixes.
* Document naming rules and enforce them through code reviews and migrations.
* Consider database dependencies before renaming existing objects.

# 🗁 Further Reading

* [PostgreSQL — SQL Syntax: Identifiers and Key Words](https://www.postgresql.org/docs/current/sql-syntax-lexical.html)
* [PostgreSQL — CREATE TABLE](https://www.postgresql.org/docs/current/sql-createtable.html)
* [PostgreSQL — CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [PostgreSQL — ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html)
