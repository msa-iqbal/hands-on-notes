# PostgreSQL Hash Indexes

A Hash index is a PostgreSQL index type designed primarily for equality comparisons.

Unlike B-tree indexes, which organize values in sorted order, Hash indexes use a hash function to convert indexed values into hash codes.

These hash codes help PostgreSQL locate matching entries efficiently.

Hash indexes are useful when queries frequently search for exact values using the equality operator (`=`).

For example:

* Finding a user by an exact username.
* Looking up a record using an exact identifier.
* Searching for a specific status value.
* Finding records with an exact text or numeric value.

Hash indexes are less versatile than B-tree indexes because they do not support range searches or ordered retrieval.

# 🗁 What Is a Hash Index?

A Hash index is an index structure that uses a hash function to map indexed values to hash codes.

A hash function takes an input value and produces a numerical hash value.

Conceptually:

```text
Input Value       Hash Function       Hash Code

"Alice"       →   hash("Alice")   →   12345
"Bob"         →   hash("Bob")     →   67890
"Charlie"     →   hash("Charlie") →   54321
```

These hash codes are used to locate entries in the index.

Unlike B-tree indexes, Hash indexes do not maintain values in sorted order.

```mermaid
flowchart TD
    A["Search Key: user_id = 105"]
    B["Hash Function<br/>hash(105)"]
    C["Bucket Index: 5"]

    subgraph H["Hash Index"]
        direction LR
        B1["Bucket 0"]
        B2["Bucket 1"]
        B3["Bucket 2"]
        B4["Bucket 3"]
        B5["Bucket 5"]
    end

    D["Record Pointer<br/>Row ID: 105"]
    E["Database Record"]

    A --> B --> C
    C --> B5
    B5 --> D --> E

    style H fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B5 fill:#d1fae5,stroke:#059669,color:#064e3b
    style E fill:#fef3c7,stroke:#d97706,color:#78350f
```

# 🗁 How Hash Indexes Work

A Hash index uses several important components:

* Hash function.
* Hash code.
* Buckets.
* Index entries.
* Tuple identifiers.

**Hash function**

The hash function converts an indexed value into a hash code.

**Buckets**

Buckets are storage locations used to organize hash entries.

**Hash code**

The hash code helps determine which bucket should contain an entry.

**Index entries**

PostgreSQL stores hash index information associated with indexed values.

**Tuple identifiers (TIDs)**

TIDs identify the corresponding table rows.

The simplified lookup process is:

```text
Search Value
     |
     v
Hash Function
     |
     v
Calculate Hash Code
     |
     v
Locate Bucket
     |
     v
Find Matching Index Entries
     |
     v
Check Table Row
```

The hash code is not guaranteed to be unique.

Different values can produce the same hash code. This is called a hash collision.

PostgreSQL handles collisions by maintaining and checking the relevant index entries.

The actual PostgreSQL implementation uses a bucket-based, dynamically managed hash index structure rather than a simple fixed-size hash table.

# 🗁 Hash Collision

A hash collision occurs when different values produce the same hash code.

For example:

```text
Value A → Hash Code 100
Value B → Hash Code 100
```

Both values may be associated with the same bucket.

PostgreSQL must distinguish the actual indexed values when processing a lookup.

This is why a Hash index does not mean that PostgreSQL can identify a matching row using only the hash code.

Hash index entries contain information needed to verify candidate matches.

# 🗁 Create a Hash Index

Use `CREATE INDEX` with the `USING HASH` method.

Example table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(200) NOT NULL,
    status VARCHAR(30) NOT NULL
);
```

Create a Hash index on `username`:

```sql
CREATE INDEX idx_users_username_hash
ON users
USING HASH (username);
```

This creates a Hash index for equality searches on the `username` column.

You can also create Hash indexes on supported numeric and other data types.

# 🗁 Query Using a Hash Index

Hash indexes are designed for equality comparisons.

Example:

```sql
SELECT *
FROM users
WHERE username = 'alice';
```

PostgreSQL may use the Hash index to locate matching entries.

Another example:

```sql
SELECT *
FROM users
WHERE status = 'active';
```

If a Hash index exists on `status`, PostgreSQL may consider it for this query.

Whether the index is selected depends on the estimated query cost, table size, data distribution, and number of matching rows.

# 🗁 Supported Hash Index Operations

The primary supported search operation is equality.

| Operation | Hash Index Support |
| --- | --- |
| `=` | Yes |
| `<` | No |
| `>` | No |
| `<=` | No |
| `>=` | No |
| `BETWEEN` | No |
| `ORDER BY` | No |
| Range filtering | No |

Example of an appropriate query:

```sql
SELECT *
FROM users
WHERE username = 'alice';
```

Example of a query that cannot use a Hash index to perform the required range lookup:

```sql
SELECT *
FROM users
WHERE id > 100;
```

For equality and range operations together, B-tree is generally more versatile.

# 🗁 Hash Index vs B-tree Index

Hash and B-tree indexes use different internal structures and support different query patterns.

| Feature | Hash Index | B-tree Index |
| --- | --- | --- |
| Internal structure | Hash-based buckets | Balanced tree |
| Equality search | Yes | Yes |
| Range search | No | Yes |
| Sorting | No | Yes |
| Greater-than / less-than | No | Yes |
| Unique index support | No | Yes |
| Multicolumn index | No | Yes |
| Index-only scan | No | Yes, when visibility permits |
| Main use | Equality lookups | General-purpose indexing |

B-tree is usually the better default choice because it supports equality searches as well as ordering and range operations.

A Hash index should be considered when its equality-only behavior matches the workload.

# 🗁 Hash Indexes and Unique Constraints

PostgreSQL Hash indexes cannot enforce uniqueness.

For example, this is not a valid way to enforce unique usernames:

```sql
CREATE UNIQUE INDEX idx_users_username_hash
ON users
USING HASH (username);
```

PostgreSQL does not support unique Hash indexes.

Use a unique B-tree index instead:

```sql
CREATE UNIQUE INDEX idx_users_username_unique
ON users (username);
```

A primary key and ordinary unique constraints also use B-tree indexes by default.

# 🗁 Hash Indexes and Composite Columns

PostgreSQL Hash indexes support only a single indexed column.

This is valid:

```sql
CREATE INDEX idx_users_username_hash
ON users
USING HASH (username);
```

This is not supported:

```sql
CREATE INDEX idx_users_username_email_hash
ON users
USING HASH (username, email);
```

If you need to index multiple columns together, consider a composite B-tree index.

```sql
CREATE INDEX idx_users_username_email
ON users (username, email);
```

# 🗁 Hash Indexes and NULL Values

Hash indexes can contain entries for `NULL` values.

For example:

```sql
CREATE TABLE customers (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email TEXT
);
```

Create an index:

```sql
CREATE INDEX idx_customers_email_hash
ON customers
USING HASH (email);
```

Query non-null values:

```sql
SELECT *
FROM customers
WHERE email = 'alice@example.com';
```

Ordinary equality comparisons with `NULL` do not evaluate to true.

Use:

```sql
SELECT *
FROM customers
WHERE email IS NULL;
```

PostgreSQL's Hash index support includes null entries, so suitable `IS NULL` searches can also use the index.

# 🗁 Inspect Hash Index Definitions

Use the `pg_indexes` system view.

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef
FROM pg_indexes
WHERE tablename = 'users';
```

Example definition:

```text
CREATE INDEX idx_users_username_hash
ON public.users USING hash (username)
```

The index definition identifies the access method as `hash`.

# 🗁 Inspect Index Access Methods

PostgreSQL stores index access method information in its system catalogs.

Query `pg_am`:

```sql
SELECT
    amname
FROM pg_am
ORDER BY amname;
```

This lists available index access methods.

To inspect an index's access method:

```sql
SELECT
    i.relname AS index_name,
    am.amname AS index_type
FROM pg_class AS i
JOIN pg_index AS ix
    ON ix.indexrelid = i.oid
JOIN pg_am AS am
    ON am.oid = i.relam
WHERE i.relkind = 'i';
```

This helps identify whether an index uses B-tree, Hash, GIN, GiST, or another access method.

# 🗁 Inspect Hash Index Usage

PostgreSQL provides the `pg_stat_user_indexes` view for monitoring index usage.

```sql
SELECT
    indexrelname AS index_name,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE relname = 'users';
```

Important columns:

| Column | Description |
| --- | --- |
| `indexrelname` | Index name |
| `idx_scan` | Number of index scans |
| `idx_tup_read` | Index entries returned by scans |
| `idx_tup_fetch` | Live table rows fetched by index scans |

These statistics help investigate whether an index is being used.

They are cumulative statistics and may reset, so interpret them over an appropriate monitoring period.

# 🗁 Analyze Hash Index Query Plans

Use `EXPLAIN` to inspect the query plan.

```sql
EXPLAIN
SELECT *
FROM users
WHERE username = 'alice';
```

A possible plan:

```text
Index Scan using idx_users_username_hash on users
  Index Cond: ((username)::text = 'alice'::text)
```

Use `EXPLAIN ANALYZE` to execute the query and inspect actual performance:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE username = 'alice';
```

Pay attention to:

* The selected scan type.
* The index name.
* Estimated row counts.
* Actual row counts.
* Execution time.
* Rows removed by filters.

PostgreSQL may choose a sequential scan even when a Hash index exists.

For example, if a query returns a large percentage of the table, scanning the table may be cheaper.

# 🗁 Hash Index Maintenance

PostgreSQL automatically maintains Hash indexes as table rows are inserted, updated, and deleted.

Hash indexes can accumulate unused space because deleted index entries are not necessarily removed immediately.

The `VACUUM` process can reclaim space from deleted entries and make it reusable within the index.

Example:

```sql
VACUUM users;
```

For more intensive maintenance, PostgreSQL supports reindexing.

```sql
REINDEX INDEX idx_users_username_hash;
```

Rebuild an index concurrently:

```sql
REINDEX INDEX CONCURRENTLY idx_users_username_hash;
```

Concurrent reindexing reduces blocking of ordinary table writes but has additional operational requirements and cannot run inside a transaction block.

Maintenance should be based on actual index condition and operational needs rather than performed automatically without measurement.

# 🗁 Hash Index Durability and WAL

Modern PostgreSQL Hash indexes are crash-safe.

Hash index modifications are recorded in PostgreSQL's write-ahead log (WAL).

This means PostgreSQL can recover Hash index changes after a crash using its normal recovery mechanisms.

Older PostgreSQL versions had different Hash index durability characteristics.

For modern PostgreSQL releases, Hash indexes are fully supported production index types.

# 🗁 Advantages of Hash Indexes

* Efficient equality-based lookup support.
* Useful for exact-value search workloads.
* Automatically maintained by PostgreSQL.
* Crash-safe in modern PostgreSQL versions.
* Supports supported equality searches on indexed columns.
* Can support suitable `IS NULL` searches.

# 🗁 Limitations of Hash Indexes

* Cannot support range searches.
* Cannot provide sorted output.
* Cannot enforce uniqueness.
* Supports only one indexed column.
* Cannot provide index-only scans.
* Hash collisions require candidate verification.
* May be less versatile than B-tree indexes.
* Do not automatically improve every equality query.
* Still consume storage and add write overhead.

# 🗁 When Should You Use Hash Indexes?

Consider a Hash index when:

* Queries frequently perform exact equality lookups.
* Range filtering and ordered retrieval are unnecessary.
* The workload has been measured and Hash indexing provides a benefit.
* The indexed data type supports the required hash operator class.

Example:

```sql
CREATE INDEX idx_sessions_token_hash
ON sessions
USING HASH (token);
```

A corresponding lookup:

```sql
SELECT *
FROM sessions
WHERE token = 'session-token-123';
```

For most ordinary application tables, B-tree remains a sensible first choice.

Use Hash indexes when workload testing demonstrates that their equality-oriented access method is appropriate.

# 🗁 Practical Example: Session Lookup

Create a session table:

```sql
CREATE TABLE sessions (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    token TEXT NOT NULL,
    user_id BIGINT NOT NULL,
    expires_at TIMESTAMPTZ NOT NULL
);
```

Insert sample records:

```sql
INSERT INTO sessions (token, user_id, expires_at)
VALUES
    ('token-a1', 1, NOW() + INTERVAL '1 hour'),
    ('token-b2', 2, NOW() + INTERVAL '2 hours'),
    ('token-c3', 3, NOW() + INTERVAL '3 hours');
```

Create a Hash index:

```sql
CREATE INDEX idx_sessions_token_hash
ON sessions
USING HASH (token);
```

Find a session using exact equality:

```sql
SELECT *
FROM sessions
WHERE token = 'token-b2';
```

Find a session that has not expired:

```sql
SELECT *
FROM sessions
WHERE token = 'token-b2'
AND expires_at > NOW();
```

The Hash index may support the token equality condition, while the expiration condition is evaluated separately unless another suitable index supports it.

Inspect the query plan:

```sql
EXPLAIN ANALYZE
SELECT *
FROM sessions
WHERE token = 'token-b2';
```

Compare the result with a B-tree index on the same column.

```sql
CREATE INDEX idx_sessions_token_btree
ON sessions (token);
```

Use the execution plans and representative workload measurements to determine which design is more appropriate.

Do not assume that a Hash index is automatically faster than B-tree for equality searches.

# 🗁 Practical Exercises

**Exercise: Create Hash Indexes**

* Create a users table.
* Insert sample records.
* Create a Hash index on `username`.
* Search using exact equality.
* Inspect the query plan.

**Exercise: Compare Index Types**

* Create a B-tree index on one column.
* Create a Hash index on another suitable test table or column.
* Run equality queries.
* Compare execution plans.
* Compare index sizes.
* Test with realistic table sizes and data distributions.

**Exercise: Understand Limitations**

* Attempt a range query on a Hash-indexed column.
* Execute an `ORDER BY` query.
* Try to create a unique Hash index.
* Try to create a multicolumn Hash index.
* Explain why these operations are unsupported by the Hash access method.

**Exercise: Monitor Indexes**

* Inspect index definitions using `pg_indexes`.
* Inspect access methods using `pg_am`.
* Review index usage statistics.
* Rebuild a test Hash index.
* Compare its size before and after maintenance.

**Exercise: Build a Session Lookup System**

* Create a sessions table.
* Store session tokens.
* Create a Hash index on the token column.
* Retrieve sessions using exact equality.
* Inspect the query plan.
* Compare the Hash index with a B-tree index.

# 🗁 Knowledge Check

* What is a Hash index?
* How does a hash function work?
* What is a hash collision?
* What is a bucket?
* Which comparison operation is primarily supported by Hash indexes?
* Can a Hash index support range searches?
* Can a Hash index provide sorted query results?
* Can a Hash index enforce uniqueness?
* Does PostgreSQL support multicolumn Hash indexes?
* Can Hash indexes contain `NULL` entries?
* How can you inspect an index's access method?
* How do you check Hash index usage statistics?
* Are modern PostgreSQL Hash indexes crash-safe?
* What is the difference between Hash and B-tree indexes?
* Why is B-tree generally the default choice?
* When might a Hash index be appropriate?

# 🗁 Key Takeaways

* Hash indexes use hash functions to map indexed values to hash codes.
* PostgreSQL stores Hash index entries in dynamically managed buckets.
* Hash collisions occur when different values produce the same hash code.
* Hash indexes are primarily designed for equality comparisons.
* They cannot support range queries or ordered retrieval.
* PostgreSQL does not support unique or multicolumn Hash indexes.
* Modern PostgreSQL Hash indexes are crash-safe and WAL-logged.
* `USING HASH` creates a Hash index.
* `EXPLAIN ANALYZE` helps determine whether PostgreSQL uses an index.
* B-tree is generally more versatile and remains the default choice.
* Choose Hash indexes based on measured workload requirements.

# 🗁 Further Reading

* [PostgreSQL Hash Indexes](https://www.postgresql.org/docs/current/hash-index.html)
* [PostgreSQL Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
* [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [PostgreSQL Index Introduction](https://www.postgresql.org/docs/current/indexes-intro.html)
* [PostgreSQL System Information Functions and Views](https://www.postgresql.org/docs/current/monitoring-stats.html)
* [PostgreSQL VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html)
