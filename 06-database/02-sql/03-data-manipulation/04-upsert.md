# SQL UPSERT (INSERT ON CONFLICT)

UPSERT is a database operation that combines INSERT and UPDATE behavior.

It attempts to insert a new record into a table. If the record conflicts with an existing record because of a unique constraint or unique index, PostgreSQL can update the existing record instead of raising a duplicate-key error.

The term **UPSERT** comes from combining:

* **UPDATE:** Modify an existing record.
* **INSERT:** Add a new record.

PostgreSQL implements UPSERT through the `ON CONFLICT` clause of the INSERT statement.

Common use cases include:

* Creating or updating user profiles.
* Synchronizing application data.
* Maintaining product inventory.
* Importing external datasets.
* Updating cached database records.
* Processing repeated API requests.
* Implementing idempotent data ingestion.

# 🗁 What Is UPSERT?

Normally, inserting a record that violates a UNIQUE constraint produces an error.

Consider this table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL
);
```

Insert a user:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice');
```

Now try inserting the same email again:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice Smith');
```

PostgreSQL rejects the second insertion because the email already exists.

Using UPSERT:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice Smith')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name;
```

Now PostgreSQL:

* Inserts the record if the email does not exist.
* Updates the existing record if the email already exists.

The `name` becomes `Alice Smith`.

# 🗁 Basic UPSERT Syntax

PostgreSQL UPSERT uses the following syntax:

```sql
INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3)
ON CONFLICT (conflict_column)
DO UPDATE SET
    column2 = EXCLUDED.column2,
    column3 = EXCLUDED.column3;
```

The main components are:

| Component | Purpose |
| --- | --- |
| INSERT INTO | Specifies the target table |
| VALUES | Provides the new record |
| ON CONFLICT | Defines what happens when a conflict occurs |
| Conflict target | Identifies the unique constraint or index |
| DO UPDATE | Updates the existing record |
| EXCLUDED | References the proposed inserted record |

# 🗁 Understanding ON CONFLICT

`ON CONFLICT` handles conflicts caused by applicable unique constraints or unique indexes.

Example:

```sql
INSERT INTO users (email, name)
VALUES ('bob@example.com', 'Bob')
ON CONFLICT (email)
DO NOTHING;
```

If the email does not exist, PostgreSQL inserts the record.

If the email already exists, PostgreSQL does nothing.

The existing record remains unchanged.

You can also update the existing record:

```sql
INSERT INTO users (email, name)
VALUES ('bob@example.com', 'Bob Smith')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name;
```

This updates the existing user's name.

**Important:** ON CONFLICT does not automatically handle every possible database error. It is specifically designed to handle conflicts associated with suitable unique constraints and indexes.

# 🗁 DO NOTHING

`DO NOTHING` tells PostgreSQL to ignore the conflicting insertion.

Syntax:

```sql
INSERT INTO table_name (column1, column2)
VALUES (value1, value2)
ON CONFLICT (column1)
DO NOTHING;
```

Example:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT (email)
DO NOTHING;
```

If the email already exists, PostgreSQL skips the insertion.

If it does not exist, PostgreSQL inserts the record.

This is useful when duplicate records should be ignored rather than updated.

You can also use the conflict target with a named constraint:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT ON CONSTRAINT users_email_key
DO NOTHING;
```

The constraint name must match an existing applicable unique or exclusion constraint. For `ON CONFLICT DO UPDATE`, exclusion constraints cannot be used as arbiters.

# 🗁 DO UPDATE

`DO UPDATE` tells PostgreSQL to update the existing record when a unique conflict occurs.

Example:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice Johnson')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name;
```

If Alice already exists, her name is updated.

If she does not exist, a new record is inserted.

You can update multiple columns:

```sql
INSERT INTO users (
    email,
    name,
    phone
)
VALUES (
    'alice@example.com',
    'Alice Johnson',
    '01700000000'
)
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name,
    phone = EXCLUDED.phone;
```

This updates both the name and phone when a conflict occurs.

# 🗁 Understanding EXCLUDED

`EXCLUDED` is a special reference available inside the `DO UPDATE` action.

It represents the proposed row that PostgreSQL attempted to insert.

Consider:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice Smith')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name;
```

Here:

* `users.name` represents the existing stored value.
* `EXCLUDED.name` represents the proposed new value.

Suppose the existing record is:

| email | name |
|---|---|
| <alice@example.com> | Alice |

The proposed insertion is:

| email | name |
|---|---|
| <alice@example.com> | Alice Smith |

Because the email conflicts, PostgreSQL updates the existing row using `EXCLUDED.name`.

The result becomes:

| email | name |
|---|---|
| <alice@example.com> | Alice Smith |

You can also combine existing and proposed values:

```sql
INSERT INTO products (sku, stock)
VALUES ('KB-100', 10)
ON CONFLICT (sku)
DO UPDATE SET
    stock = products.stock + EXCLUDED.stock;
```

This adds the incoming stock quantity to the existing quantity instead of replacing it.

# 🗁 Choosing a Conflict Target

A conflict target identifies which unique constraint or index should trigger the UPSERT action.

PostgreSQL supports several forms.

**Column-based conflict target**

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT (email)
DO NOTHING;
```

The email column must have a suitable unique constraint or unique index.

**Named constraint**

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT ON CONSTRAINT users_email_key
DO NOTHING;
```

This explicitly references a named constraint.

**No conflict target with DO NOTHING**

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT
DO NOTHING;
```

Without an explicit target, PostgreSQL can handle conflicts involving all usable unique and exclusion constraints for DO NOTHING.

This form is useful when any applicable conflict should be ignored.

However, `ON CONFLICT DO UPDATE` requires a conflict target.

# 🗁 UPSERT with Multiple Columns

Sometimes uniqueness depends on a combination of columns.

Consider a table that stores product prices by country:

```sql
CREATE TABLE product_prices (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_id BIGINT NOT NULL,
    country_code VARCHAR(2) NOT NULL,
    price NUMERIC(10, 2) NOT NULL,
    UNIQUE (product_id, country_code)
);
```

The combination of `product_id` and `country_code` must be unique.

Example:

```sql
INSERT INTO product_prices (
    product_id,
    country_code,
    price
)
VALUES (
    10,
    'BD',
    2500.00
)
ON CONFLICT (product_id, country_code)
DO UPDATE SET
    price = EXCLUDED.price;
```

If a price already exists for that product and country, PostgreSQL updates it.

Otherwise, PostgreSQL inserts a new record.

This is called a composite conflict target.

# 🗁 UPSERT with WHERE

The `DO UPDATE` action can include a WHERE condition.

This allows PostgreSQL to update a conflicting record only when a specified condition is satisfied.

Example:

```sql
INSERT INTO products (sku, price)
VALUES ('KB-100', 120.00)
ON CONFLICT (sku)
DO UPDATE SET
    price = EXCLUDED.price
WHERE products.price <> EXCLUDED.price;
```

This updates the price only when the incoming price differs from the existing price.

Another example:

```sql
INSERT INTO inventory (product_id, stock)
VALUES (10, 50)
ON CONFLICT (product_id)
DO UPDATE SET
    stock = EXCLUDED.stock
WHERE inventory.stock < EXCLUDED.stock;
```

This updates inventory only when the incoming stock value is greater than the stored value.

**Important:** A conflicting row that fails the DO UPDATE WHERE condition is locked but not updated. It is also not included in the statement's RETURNING result.

# 🗁 UPSERT with RETURNING

PostgreSQL supports RETURNING with UPSERT.

This allows you to retrieve records that were inserted or updated.

Example:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice Johnson')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name
RETURNING id, email, name;
```

PostgreSQL returns the resulting record.

This is particularly useful in backend applications because the application can obtain the final record without executing a separate SELECT query.

You can also return every column:

```sql
INSERT INTO products (sku, name, price)
VALUES ('KB-100', 'Keyboard', 79.99)
ON CONFLICT (sku)
DO UPDATE SET
    price = EXCLUDED.price
RETURNING *;
```

The returned row reflects the inserted or updated result.

# 🗁 UPSERT with Multiple Rows

PostgreSQL supports UPSERT for multiple rows in one INSERT statement.

Example:

```sql
INSERT INTO products (sku, name, price)
VALUES
    ('KB-100', 'Keyboard', 79.99),
    ('MS-200', 'Mouse', 29.99),
    ('MN-300', 'Monitor', 249.99)
ON CONFLICT (sku)
DO UPDATE SET
    name = EXCLUDED.name,
    price = EXCLUDED.price;
```

PostgreSQL processes each proposed row.

* New SKUs are inserted.
* Existing SKUs are updated.

**Important:** A single INSERT ON CONFLICT DO UPDATE statement cannot affect the same existing row more than once. If the input contains duplicate conflict keys that would target the same row, PostgreSQL raises a cardinality violation.

Deduplicate incoming records before executing the statement.

# 🗁 UPSERT with Conditional Expressions

You can use expressions and functions inside DO UPDATE SET.

Example:

```sql
INSERT INTO products (sku, price)
VALUES ('KB-100', 100.00)
ON CONFLICT (sku)
DO UPDATE SET
    price = ROUND(EXCLUDED.price * 1.10, 2);
```

This stores the incoming price with an additional 10% adjustment when a conflict occurs.

Another example:

```sql
INSERT INTO users (email, login_count)
VALUES ('alice@example.com', 1)
ON CONFLICT (email)
DO UPDATE SET
    login_count = users.login_count + 1;
```

This increments the existing user's login count whenever the same email is inserted again.

Expressions make UPSERT useful for counters, statistics, and incremental data updates.

# 🗁 UPSERT with Timestamps

Applications often need to track when records are created and updated.

Consider:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(150) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

UPSERT example:

```sql
INSERT INTO users (
    email,
    name
)
VALUES (
    'alice@example.com',
    'Alice'
)
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name,
    updated_at = CURRENT_TIMESTAMP;
```

Behavior:

* New records receive default timestamps.
* Existing records receive an updated `updated_at` value.
* The original `created_at` value remains unchanged.

This is a common pattern in application databases.

# 🗁 UPSERT and Partial Unique Indexes

PostgreSQL supports partial unique indexes.

A partial unique index enforces uniqueness only for rows matching a specified condition.

Example:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(150) NOT NULL,
    deleted_at TIMESTAMPTZ
);
```

Create a unique index for active users:

```sql
CREATE UNIQUE INDEX users_active_email_unique
ON users (email)
WHERE deleted_at IS NULL;
```

Now only active users must have unique email addresses.

An UPSERT can target this index using a matching predicate:

```sql
INSERT INTO users (email, deleted_at)
VALUES ('alice@example.com', NULL)
ON CONFLICT (email) WHERE deleted_at IS NULL
DO UPDATE SET
    deleted_at = NULL;
```

This allows PostgreSQL to use the partial unique index as the conflict arbiter.

Partial unique indexes are useful for soft-delete designs where deleted records should not prevent a new active record from using the same unique value.

# 🗁 UPSERT with Data Synchronization

UPSERT is useful when importing data from external systems.

Consider an external inventory feed containing:

```text
sku       | stock
----------|------
KB-100    | 50
MS-200    | 100
MN-300    | 20
```

Create a target table:

```sql
CREATE TABLE inventory (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku VARCHAR(50) UNIQUE NOT NULL,
    stock INTEGER NOT NULL,
    updated_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Import the records:

```sql
INSERT INTO inventory (sku, stock)
VALUES
    ('KB-100', 50),
    ('MS-200', 100),
    ('MN-300', 20)
ON CONFLICT (sku)
DO UPDATE SET
    stock = EXCLUDED.stock,
    updated_at = CURRENT_TIMESTAMP;
```

PostgreSQL inserts new inventory items and updates existing items.

This makes repeated imports easier because the same statement handles both situations.

# 🗁 UPSERT and Concurrency

PostgreSQL provides atomic INSERT ON CONFLICT DO UPDATE behavior.

This is important when multiple transactions attempt to insert or update the same unique key simultaneously.

For example:

```sql
INSERT INTO inventory (sku, stock)
VALUES ('KB-100', 10)
ON CONFLICT (sku)
DO UPDATE SET
    stock = inventory.stock + EXCLUDED.stock;
```

If multiple transactions execute this operation concurrently, PostgreSQL coordinates conflicting writes through its unique indexes and locking mechanisms.

The operation avoids the common race condition associated with manually performing:

1. SELECT to check whether a record exists.
2. INSERT if it does not exist.
3. UPDATE if it does exist.

That manual sequence can fail when two transactions check simultaneously and both attempt to insert.

**Important:** Atomic UPSERT does not eliminate every concurrency problem. Transactions can still encounter deadlocks, serialization failures, or other constraint violations. Applications should handle retryable failures where appropriate.

# 🗁 UPSERT vs INSERT vs UPDATE

| Feature | INSERT | UPDATE | UPSERT |
| --- | --- | --- | --- |
| Adds new records | Yes | No | Yes |
| Modifies existing records | No | Yes | Yes, on conflict |
| Handles unique conflicts automatically | No | Not applicable | Yes |
| Requires an existing record | No | Usually | No |
| Uses ON CONFLICT | Optional | No | Yes |
| Supports RETURNING | Yes | Yes | Yes |

**INSERT**

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice');
```

Adds a new record.

**UPDATE**

```sql
UPDATE users
SET name = 'Alice Smith'
WHERE email = 'alice@example.com';
```

Modifies an existing record.

**UPSERT**

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice Smith')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name;
```

Inserts a new record or updates the existing one.

# 🗁 UPSERT vs SELECT Then INSERT or UPDATE

A common application approach is to check whether a record exists before inserting or updating it.

Example:

```sql
SELECT id
FROM users
WHERE email = 'alice@example.com';
```

Then the application decides whether to INSERT or UPDATE.

This approach can introduce a race condition when multiple transactions execute concurrently.

For example:

* Transaction A checks whether the email exists.
* Transaction B checks the same email.
* Both transactions find no record.
* Both attempt to insert.
* One succeeds while the other encounters a unique constraint violation.

UPSERT handles the unique conflict as part of a single database statement.

Example:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name;
```

For straightforward insert-or-update operations, PostgreSQL UPSERT is generally preferable to manually checking first.

# 🗁 UPSERT and Identity Columns

UPSERT can work with identity columns.

Example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(100),
    price NUMERIC(10, 2)
);
```

Insert or update:

```sql
INSERT INTO products (sku, name, price)
VALUES ('KB-100', 'Keyboard', 79.99)
ON CONFLICT (sku)
DO UPDATE SET
    name = EXCLUDED.name,
    price = EXCLUDED.price;
```

PostgreSQL generates an ID when inserting a new product.

When an existing SKU conflicts, PostgreSQL updates the existing record and preserves its original ID.

**Important:** Sequence values can be consumed during an insertion attempt even when a unique conflict results in an update or DO NOTHING. Consequently, identity values may contain gaps. Sequence values should not be treated as a gapless business numbering system.

# 🗁 Practical E-Commerce Example

Consider an e-commerce database:

```text
users
├── id
├── email
└── name

products
├── id
├── sku
├── name
└── price

inventory
├── id
├── sku
├── stock
└── updated_at
```

**Create or update a user:**

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name
RETURNING *;
```

**Create or update a product:**

```sql
INSERT INTO products (sku, name, price)
VALUES ('KB-100', 'Mechanical Keyboard', 79.99)
ON CONFLICT (sku)
DO UPDATE SET
    name = EXCLUDED.name,
    price = EXCLUDED.price
RETURNING *;
```

**Add incoming inventory:**

```sql
INSERT INTO inventory (sku, stock)
VALUES ('KB-100', 20)
ON CONFLICT (sku)
DO UPDATE SET
    stock = inventory.stock + EXCLUDED.stock,
    updated_at = CURRENT_TIMESTAMP
RETURNING *;
```

This increases existing stock by the incoming quantity.

**Ignore duplicate event records:**

```sql
CREATE TABLE processed_events (
    event_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

Insert an event:

```sql
INSERT INTO processed_events (event_id)
VALUES ('evt_10001')
ON CONFLICT (event_id)
DO NOTHING;
```

This prevents the same event ID from being inserted more than once.

# 🗁 Common Mistakes

**Missing UNIQUE constraint**

Incorrect:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email VARCHAR(150),
    name VARCHAR(100)
);
```

Then:

```sql
INSERT INTO users (email, name)
VALUES ('alice@example.com', 'Alice')
ON CONFLICT (email)
DO UPDATE SET
    name = EXCLUDED.name;
```

This fails because there is no suitable unique constraint or index on `email`.

Correct:

```sql
ALTER TABLE users
ADD CONSTRAINT users_email_unique UNIQUE (email);
```

**Using an incorrect conflict target**

The specified conflict target must identify an applicable unique constraint or index.

**Confusing EXCLUDED with the existing row**

`EXCLUDED` refers to the proposed insertion, not the existing stored record.

**Overwriting values unintentionally**

This statement replaces the stored stock value:

```sql
ON CONFLICT (sku)
DO UPDATE SET
    stock = EXCLUDED.stock;
```

If you intend to add incoming stock, use:

```sql
ON CONFLICT (sku)
DO UPDATE SET
    stock = inventory.stock + EXCLUDED.stock;
```

**Ignoring multiple unique constraints**

A conflict on another unique constraint can still cause an error if it is not handled by the selected conflict target.

**Using duplicate conflict keys in one multi-row statement**

A single UPSERT statement cannot update the same existing row more than once.

Deduplicate incoming data before insertion.

**Assuming UPSERT handles every error**

UPSERT handles applicable unique conflicts, not arbitrary errors such as invalid data types, CHECK constraint violations, or foreign key violations.

**Assuming identity values are gapless**

Failed insertion attempts and conflicts can consume sequence values.

**Ignoring concurrency errors**

UPSERT is atomic for its conflict-handling operation, but transactions can still experience deadlocks or serialization failures.

# 🗁 Practical Exercises

Use the PostgreSQL e-commerce database from the previous documents.

**Exercise: Basic UPSERT**

* Create a `users` table.
* Add an email column with a UNIQUE constraint.
* Insert a user.
* Execute UPSERT using the same email.
* Verify that the existing record is updated.

**Exercise: DO NOTHING**

* Create a table with a unique product SKU.
* Insert a product.
* Attempt to insert the same SKU using DO NOTHING.
* Verify that the existing record remains unchanged.

**Exercise: Multiple Columns**

* Create a `products` table.
* Add a UNIQUE SKU.
* Insert a product.
* UPSERT the same SKU with a new name and price.
* Verify the updated values.

**Exercise: Composite Conflict Target**

* Create a `product_prices` table.
* Add a UNIQUE constraint on `product_id` and `country_code`.
* Insert several product prices.
* UPSERT an existing product-country combination.
* Verify that only the matching price changes.

**Exercise: EXCLUDED Expressions**

* Create an inventory table.
* Insert a product with stock quantity 50.
* UPSERT the same product with incoming stock quantity 20.
* Add the incoming quantity to the existing quantity using EXCLUDED.
* Verify that the final stock is 70.

**Exercise: RETURNING**

* Insert a new product using UPSERT.
* Execute another UPSERT for the same product.
* Retrieve the resulting record using RETURNING.
* Compare the returned values.

**Exercise: Conditional UPSERT**

* Create a products table.
* Insert an existing product with a price.
* UPSERT a lower price only when it is greater than the existing price.
* Verify that the WHERE condition controls whether an update occurs.

**Exercise: Multi-Row UPSERT**

* Create a products table with unique SKUs.
* Insert several products.
* Execute one multi-row UPSERT containing both new and existing SKUs.
* Verify the final records.

**Exercise: Event Deduplication**

* Create a table with a unique event ID.
* Insert an event.
* Attempt to insert the same event again using DO NOTHING.
* Verify that only one record exists.

**Exercise: Data Synchronization**

* Create a staging table.
* Import several records into it.
* Use INSERT with SELECT and ON CONFLICT to synchronize records into a destination table.
* Verify that new records are inserted and existing records are updated.

# 🗁 Knowledge Check

* What does UPSERT mean?
* How does PostgreSQL implement UPSERT?
* What is the purpose of ON CONFLICT?
* What is the difference between DO NOTHING and DO UPDATE?
* What does EXCLUDED represent?
* Why does a conflict target require a suitable unique constraint or index?
* What is the difference between a column-based conflict target and a named constraint?
* Can a conflict target use multiple columns?
* What is the purpose of the WHERE condition inside DO UPDATE?
* How does RETURNING work with UPSERT?
* Can PostgreSQL perform UPSERT on multiple rows?
* Why must duplicate conflict keys be handled carefully?
* How can UPSERT increment an existing counter?
* How does UPSERT help prevent race conditions?
* Does UPSERT handle foreign key violations automatically?
* Can UPSERT still encounter deadlocks?
* Why can identity sequences contain gaps after UPSERT?
* What is the difference between UPSERT and SELECT followed by INSERT or UPDATE?
* When should DO NOTHING be preferred over DO UPDATE?
* How can UPSERT be used for inventory synchronization?

# 🗁 Key Takeaways

* UPSERT combines INSERT and UPDATE behavior.
* PostgreSQL implements UPSERT using INSERT ON CONFLICT.
* DO NOTHING ignores applicable unique conflicts.
* DO UPDATE modifies an existing conflicting record.
* EXCLUDED references the proposed inserted row.
* Conflict targets identify suitable unique constraints or indexes.
* Composite conflict targets support multi-column uniqueness.
* Conditional updates are supported through WHERE.
* RETURNING retrieves the resulting inserted or updated records.
* Multi-row UPSERT can process several records in one statement.
* Duplicate conflict keys must be handled carefully.
* Partial unique indexes can serve as conflict targets.
* UPSERT provides atomic conflict handling under concurrent transactions.
* UPSERT does not handle every possible database error.
* Identity sequence values may contain gaps.
* UPSERT is useful for synchronization, imports, counters, and idempotent data processing.

# 🗁 Further Reading

* [PostgreSQL Documentation — INSERT](https://www.postgresql.org/docs/current/sql-insert.html)
* [PostgreSQL Documentation — Unique Indexes](https://www.postgresql.org/docs/current/indexes-unique.html)
* [PostgreSQL Documentation — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
* [PostgreSQL Documentation — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
* [PostgreSQL Documentation — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
* [PostgreSQL Documentation — RETURNING](https://www.postgresql.org/docs/current/dml-returning.html)
