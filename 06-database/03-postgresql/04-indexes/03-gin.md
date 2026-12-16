# PostgreSQL GIN Indexes

GIN stands for **Generalized Inverted Index**.

A GIN index is a PostgreSQL index type designed to index values that contain multiple searchable elements.

Unlike a B-tree index, which generally indexes one complete column value per index entry, a GIN index extracts individual components from a value and creates index entries for those components.

GIN indexes are particularly useful when a column contains:

* Arrays
* JSONB documents
* Full-text search vectors
* Other composite values with searchable elements

For example, imagine a table containing articles with multiple tags:

```text
Article 1 → ["postgresql", "database", "sql"]
Article 2 → ["javascript", "web", "frontend"]
Article 3 → ["postgresql", "performance", "indexing"]
```

A GIN index can efficiently locate articles containing a particular tag without requiring PostgreSQL to inspect every article.

# 🗁 What Is an Inverted Index?

An inverted index maps individual searchable elements to the records containing those elements.

Consider the following documents:

| Document | Tags |
| --- | --- |
| Document 1 | PostgreSQL, SQL |
| Document 2 | JavaScript, Web |
| Document 3 | PostgreSQL, Performance |
| Document 4 | SQL, Database |

A conceptual inverted index looks like this:

| Element | Documents |
| --- | --- |
| PostgreSQL | 1, 3 |
| SQL | 1, 4 |
| JavaScript | 2 |
| Web | 2 |
| Performance | 3 |
| Database | 4 |

Instead of searching every document, PostgreSQL can use the index to locate documents associated with a particular element.

```mermaid
flowchart TD
    A["Documents"]

    A --> D1["Document 1<br/>The quick brown fox"]
    A --> D2["Document 2<br/>The lazy brown dog"]
    A --> D3["Document 3<br/>The quick dog"]

    D1 --> B["Text Processing"]
    D2 --> B
    D3 --> B

    B --> C["Inverted Index"]

    subgraph IDX["Term → Postings List"]
        T1["brown"] --> P1["Doc 1, Doc 2"]
        T2["dog"] --> P2["Doc 2, Doc 3"]
        T3["fox"] --> P3["Doc 1"]
        T4["quick"] --> P4["Doc 1, Doc 3"]
        T5["lazy"] --> P5["Doc 2"]
    end

    C --> IDX

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style C fill:#d1fae5,stroke:#059669,color:#064e3b
    style IDX fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
```

# 🗁 How GIN Indexes Work

A GIN index consists conceptually of two important parts:

* **Keys:** Individual searchable elements extracted from indexed values.
* **Posting lists or posting trees:** References to the table rows containing those elements.

For example:

```text
Article 1:
["postgresql", "database", "sql"]

Article 2:
["javascript", "frontend"]

Article 3:
["postgresql", "performance"]
```

The index conceptually organizes the elements as:

```text
postgresql
    ├── Article 1
    └── Article 3

database
    └── Article 1

sql
    └── Article 1

javascript
    └── Article 2

frontend
    └── Article 2

performance
    └── Article 3
```

When PostgreSQL searches for `postgresql`, it can retrieve the corresponding index entries and identify candidate table rows.

The actual GIN implementation uses a tree structure to organize keys and posting lists or posting trees. It also supports specialized operator classes that determine how values are extracted and searched.

# 🗁 Create a GIN Index

Use `CREATE INDEX` with the `USING GIN` method.

General syntax:

```sql
CREATE INDEX index_name
ON table_name
USING GIN (column_name);
```

Example:

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    tags TEXT[]
);
```

Create a GIN index on the `tags` column:

```sql
CREATE INDEX idx_articles_tags_gin
ON articles
USING GIN (tags);
```

PostgreSQL now has an inverted index for the elements of the `tags` array.

# 🗁 GIN Indexes with Arrays

PostgreSQL supports native array data types.

An array can contain multiple values in a single column.

Example:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    categories TEXT[]
);
```

Insert sample data:

```sql
INSERT INTO products (name, categories)
VALUES
    ('Laptop', ARRAY['electronics', 'computers']),
    ('Smartphone', ARRAY['electronics', 'mobile']),
    ('Desk', ARRAY['furniture', 'office']),
    ('Monitor', ARRAY['electronics', 'computers']);
```

Create a GIN index:

```sql
CREATE INDEX idx_products_categories_gin
ON products
USING GIN (categories);
```

The index extracts individual array elements.

# 🗁 Array Containment Operator

The `@>` operator checks whether the left array contains all elements of the right array.

Example:

```sql
SELECT *
FROM products
WHERE categories @> ARRAY['electronics'];
```

This finds products containing the `electronics` category.

Search for multiple elements:

```sql
SELECT *
FROM products
WHERE categories @> ARRAY['electronics', 'computers'];
```

The matching array must contain both elements.

# 🗁 Array Overlap Operator

The `&&` operator checks whether two arrays have at least one element in common.

Example:

```sql
SELECT *
FROM products
WHERE categories && ARRAY['mobile', 'furniture'];
```

This returns products containing either `mobile` or `furniture`.

GIN indexes using the built-in array operator class can support these containment and overlap operations.

# 🗁 GIN Indexes with JSONB

JSONB is a PostgreSQL data type for storing JSON documents in a binary representation.

GIN indexes are especially useful for querying JSONB documents.

Create a table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    profile JSONB
);
```

Insert sample data:

```sql
INSERT INTO users (name, profile)
VALUES
(
    'Alice',
    '{"city": "Dhaka", "skills": ["PostgreSQL", "JavaScript"]}'
),
(
    'Bob',
    '{"city": "Gazipur", "skills": ["Python", "Django"]}'
),
(
    'Charlie',
    '{"city": "Dhaka", "skills": ["PostgreSQL", "Python"]}'
);
```

Create a GIN index:

```sql
CREATE INDEX idx_users_profile_gin
ON users
USING GIN (profile);
```

PostgreSQL can now use the index for supported JSONB queries.

# 🗁 JSONB Containment Operator

The `@>` operator checks whether one JSONB value contains another JSONB value.

Example:

```sql
SELECT *
FROM users
WHERE profile @> '{"city": "Dhaka"}';
```

This finds users whose profile contains the specified city.

Search for an array element:

```sql
SELECT *
FROM users
WHERE profile @> '{"skills": ["PostgreSQL"]}';
```

Search for multiple matching properties:

```sql
SELECT *
FROM users
WHERE profile @> '{
    "city": "Dhaka",
    "skills": ["PostgreSQL"]
}';
```

The default JSONB GIN operator class supports containment queries.

# 🗁 JSONB Key Existence Operators

PostgreSQL provides operators for checking whether JSONB objects contain particular keys or values.

| Operator | Description |
| --- | --- |
| `?` | Checks whether a top-level key or array string element exists |
| `? | ` | Checks whether any supplied top-level key or array string element exists |
| `?&` | Checks whether all supplied top-level keys or array string elements exist |
| `@>` | Checks JSONB containment |
| `<@` | Checks whether the left JSONB value is contained by the right |

Example:

```sql
SELECT *
FROM users
WHERE profile ? 'city';
```

Find profiles containing either key:

```sql
SELECT *
FROM users
WHERE profile ?| ARRAY['city', 'country'];
```

Find profiles containing both keys:

```sql
SELECT *
FROM users
WHERE profile ?& ARRAY['city', 'skills'];
```

The default `jsonb_ops` operator class supports these key-existence operators.

# 🗁 JSONB GIN Operator Classes

PostgreSQL provides two important built-in GIN operator classes for JSONB:

* `jsonb_ops`
* `jsonb_path_ops`

**jsonb_ops**

This is the default operator class.

It supports:

* `@>`
* `?`
* `?|`
* `?&`
* JSONPath operators `@?` and `@@`

Create an index:

```sql
CREATE INDEX idx_users_profile_ops
ON users
USING GIN (profile jsonb_ops);
```

**jsonb_path_ops**

This operator class creates a more specialized index for JSONB containment and JSONPath searches.

It supports:

* `@>`
* `@?`
* `@@`

It does not support the key-existence operators `?`, `?|`, and `?&`.

Create an index:

```sql
CREATE INDEX idx_users_profile_path
ON users
USING GIN (profile jsonb_path_ops);
```

Comparison:

| Feature | jsonb_ops | jsonb_path_ops |
| --- | --- | --- |
| Default operator class | Yes | No |
| JSONB containment `@>` | Yes | Yes |
| Key existence `?` | Yes | No |
| Key existence `? | ` | Yes | No |
| Key existence `?&` | Yes | No |
| JSONPath `@?` | Yes | Yes |
| JSONPath `@@` | Yes | Yes |
| Index specialization | General-purpose | More specialized |

`jsonb_path_ops` can produce smaller and more selective indexes for suitable containment workloads.

However, it does not create index entries for JSON structures that contain no values, such as empty objects. Queries involving such structures may require a different indexing strategy.

Choose the operator class based on the operators your application actually uses.

# 🗁 GIN Indexes with Full-Text Search

PostgreSQL full-text search uses two important data types:

* `tsvector`: A normalized representation of searchable document text.
* `tsquery`: A representation of a search expression.

GIN indexes can efficiently index `tsvector` values.

Create a table:

```sql
CREATE TABLE blog_posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL
);
```

Create a GIN index:

```sql
CREATE INDEX idx_blog_posts_search_gin
ON blog_posts
USING GIN (
    to_tsvector('english', title || ' ' || content)
);
```

Search for matching documents:

```sql
SELECT *
FROM blog_posts
WHERE to_tsvector('english', title || ' ' || content)
      @@ plainto_tsquery('english', 'postgresql indexing');
```

The query expression must match the indexed expression for PostgreSQL to use this expression index.

For larger applications, a stored generated search column can make this easier to manage.

```sql
ALTER TABLE blog_posts
ADD COLUMN search_vector TSVECTOR
GENERATED ALWAYS AS (
    to_tsvector('english', title || ' ' || content)
) STORED;
```

Create the GIN index:

```sql
CREATE INDEX idx_blog_posts_search_vector
ON blog_posts
USING GIN (search_vector);
```

Search:

```sql
SELECT *
FROM blog_posts
WHERE search_vector @@
      plainto_tsquery('english', 'postgresql indexing');
```

GIN is commonly the preferred index type for PostgreSQL full-text search.

# 🗁 GIN Operator Classes

An operator class defines how PostgreSQL indexes a particular data type and which operators can use the index.

GIN relies on operator classes because different data types require different extraction and search behavior.

Common built-in GIN operator classes include:

| Operator Class | Data Type | Typical Use |
| --- | --- | --- |
| `array_ops` | Arrays | Array containment and overlap |
| `jsonb_ops` | JSONB | JSONB containment and key existence |
| `jsonb_path_ops` | JSONB | Specialized JSONB containment and JSONPath |
| `tsvector_ops` | TSVECTOR | Full-text search |

Example:

```sql
CREATE INDEX idx_products_categories
ON products
USING GIN (categories array_ops);
```

Example with JSONB:

```sql
CREATE INDEX idx_users_profile
ON users
USING GIN (profile jsonb_ops);
```

The default operator class is normally selected automatically when one is available and appropriate.

# 🗁 GIN Index Storage and Fast Update

GIN indexes can receive many index entries from a single inserted or updated row.

For example, inserting one JSONB document containing dozens of searchable values may require multiple index entries.

To reduce the overhead of frequent updates, PostgreSQL supports the GIN fast-update mechanism.

When fast update is enabled, new index entries can initially be stored in a pending list rather than immediately merged into the main index structure.

This can improve write performance, especially for workloads with frequent inserts.

However, pending entries must eventually be merged into the main index.

PostgreSQL performs this cleanup through mechanisms such as:

* Automatic cleanup.
* VACUUM.
* Explicit pending-list cleanup.
* Pending-list size thresholds.

Fast update is enabled by default for GIN indexes.

You can inspect or change the setting when creating an index:

```sql
CREATE INDEX idx_articles_tags_gin
ON articles
USING GIN (tags)
WITH (fastupdate = on);
```

Disable fast update:

```sql
ALTER INDEX idx_articles_tags_gin
SET (fastupdate = off);
```

Re-enable it:

```sql
ALTER INDEX idx_articles_tags_gin
SET (fastupdate = on);
```

Changing this setting does not automatically flush existing pending entries.

# 🗁 GIN Index Maintenance

GIN indexes require maintenance because their internal structures and pending lists can grow over time.

PostgreSQL automatically maintains GIN indexes during normal table operations.

Routine maintenance includes:

**VACUUM**

```sql
VACUUM articles;
```

VACUUM helps reclaim reusable space and can process GIN pending-list cleanup.

**REINDEX**

```sql
REINDEX INDEX idx_articles_tags_gin;
```

Concurrent rebuilding:

```sql
REINDEX INDEX CONCURRENTLY idx_articles_tags_gin;
```

Concurrent reindexing reduces blocking of ordinary writes but has additional operational requirements and cannot run inside a transaction block.

**Inspect index size**

```sql
SELECT
    indexrelname AS index_name,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'articles';
```

Monitoring index size and write activity helps identify maintenance requirements.

# 🗁 GIN Indexes and Query Performance

GIN indexes can significantly improve queries involving arrays, JSONB, and full-text search.

However, they are not automatically beneficial for every query.

Inspect the execution plan:

```sql
EXPLAIN
SELECT *
FROM products
WHERE categories @> ARRAY['electronics'];
```

Execute and measure:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM products
WHERE categories @> ARRAY['electronics'];
```

Look for:

* `Bitmap Index Scan`
* `Bitmap Heap Scan`
* Index conditions
* Rows removed by filters
* Shared buffer hits and reads
* Execution time

A common plan is:

```text
Bitmap Heap Scan on products
  Recheck Cond: (categories @> '{electronics}'::text[])
  -> Bitmap Index Scan on idx_products_categories_gin
       Index Cond: (categories @> '{electronics}'::text[])
```

The recheck is important: PostgreSQL may need to verify candidate rows against the original table values.

GIN indexes can be lossy in some circumstances, and the planner may use bitmap scans to combine matching tuple locations efficiently.

PostgreSQL may choose a sequential scan when the table is small or the condition matches a large proportion of rows.

# 🗁 Advantages of GIN Indexes

* Efficient searches across array elements.
* Excellent support for JSONB containment queries.
* Useful for JSONB key-existence searches with the appropriate operator class.
* Efficient PostgreSQL full-text search.
* Supports complex searchable values.
* Can reduce the need to scan every row for supported operators.
* Supports specialized operator classes for different data types.

# 🗁 Limitations of GIN Indexes

* Generally more expensive to maintain than simple B-tree indexes.
* Can require significant storage.
* Inserts and updates may generate many index entries.
* Fast-update pending lists require cleanup.
* Does not provide ordinary sorted output.
* Does not replace B-tree indexes for range queries.
* Not every operator is supported by every GIN operator class.
* Query expressions and operators must match the index's supported operator class.

# 🗁 GIN vs B-tree vs Hash

These index types solve different problems.

| Feature | B-tree | Hash | GIN |
| --- | --- | --- | --- |
| Main purpose | General-purpose indexing | Equality lookup | Inverted indexing |
| Equality search | Yes | Yes | Supported operators only |
| Range search | Yes | No | No general range support |
| Sorting | Yes | No | No |
| Array containment | Not generally | No | Yes |
| JSONB containment | Not generally | No | Yes |
| Full-text search | No specialized support | No | Yes |
| Multicolumn support | Yes | No | Yes, with appropriate operator classes |
| Unique index support | Yes | No | No |
| Typical workload | Relational queries | Exact equality | Composite searchable values |

# 🗁 When Should You Use GIN Indexes?

Use GIN when your application frequently searches individual elements inside composite values.

**Arrays**

```sql
SELECT *
FROM products
WHERE categories @> ARRAY['electronics'];
```

**JSONB**

```sql
SELECT *
FROM users
WHERE profile @> '{"city": "Dhaka"}';
```

**Full-text search**

```sql
SELECT *
FROM blog_posts
WHERE search_vector @@
      plainto_tsquery('english', 'database performance');
```

For these workloads, GIN can provide an efficient access path.

For ordinary equality searches, range queries, and sorting, B-tree is usually a more appropriate starting point.

# 🗁 Practical Example: Product Search

Create a product table:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    attributes JSONB NOT NULL,
    categories TEXT[] NOT NULL
);
```

Insert sample products:

```sql
INSERT INTO products (name, attributes, categories)
VALUES
(
    'Laptop',
    '{"brand": "Dell", "ram": 16, "storage": "512GB"}',
    ARRAY['electronics', 'computers']
),
(
    'Phone',
    '{"brand": "Samsung", "ram": 8, "storage": "256GB"}',
    ARRAY['electronics', 'mobile']
),
(
    'Desk',
    '{"material": "wood", "color": "brown"}',
    ARRAY['furniture', 'office']
);
```

Create GIN indexes:

```sql
CREATE INDEX idx_products_attributes_gin
ON products
USING GIN (attributes);

CREATE INDEX idx_products_categories_gin
ON products
USING GIN (categories);
```

Search by category:

```sql
SELECT *
FROM products
WHERE categories @> ARRAY['electronics'];
```

Search by brand:

```sql
SELECT *
FROM products
WHERE attributes @> '{"brand": "Dell"}';
```

Search by multiple attributes:

```sql
SELECT *
FROM products
WHERE attributes @> '{
    "brand": "Dell",
    "ram": 16
}';
```

Inspect the query plan:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT *
FROM products
WHERE attributes @> '{"brand": "Dell"}';
```

This example demonstrates how GIN can support flexible product filtering without requiring every possible attribute to become a separate relational column.

For frequently queried attributes requiring range comparisons, sorting, or specialized constraints, consider generated columns or expression indexes using B-tree.

# 🗁 Practical Exercises

**Exercise: Array Indexing**

* Create a table containing an array column.
* Insert several records with multiple array elements.
* Create a GIN index.
* Query using `@>`.
* Query using `&&`.
* Inspect the execution plan.

**Exercise: JSONB Indexing**

* Create a table containing JSONB documents.
* Insert documents with different properties.
* Create a default GIN index.
* Search using `@>`.
* Search using `?`.
* Compare the results.

**Exercise: JSONB Operator Classes**

* Create a `jsonb_ops` index.
* Create a `jsonb_path_ops` index on a separate test table or in a controlled experiment.
* Compare supported operators.
* Compare index sizes.
* Identify which operator class matches your query workload.

**Exercise: Full-Text Search**

* Create an articles table.
* Add a generated `tsvector` column.
* Create a GIN index.
* Search using `plainto_tsquery`.
* Inspect the query plan.

**Exercise: Performance Analysis**

* Populate a test table with a realistic amount of data.
* Run representative queries without an index.
* Create a GIN index.
* Run the same queries again.
* Compare execution plans, buffer usage, index size, and write overhead.

# 🗁 Knowledge Check

* What does GIN stand for?
* What is an inverted index?
* What are keys and posting lists?
* How does a GIN index differ from a B-tree index?
* Why are GIN indexes useful for PostgreSQL arrays?
* Which operator checks array containment?
* Which operator checks array overlap?
* Why are GIN indexes useful for JSONB?
* What is the difference between `jsonb_ops` and `jsonb_path_ops`?
* Which GIN operator class supports JSONB key-existence operators?
* Why is GIN commonly used for full-text search?
* What is a `tsvector`?
* What is the purpose of GIN fast update?
* What is a pending list?
* Why can GIN indexes increase write overhead?
* How can you inspect GIN query performance?
* When should you choose GIN instead of B-tree?

# 🗁 Key Takeaways

* GIN stands for Generalized Inverted Index.
* It indexes individual searchable elements extracted from composite values.
* GIN is particularly useful for arrays, JSONB, and full-text search.
* Array containment (`@>`) and overlap (`&&`) are important GIN-supported operations.
* JSONB provides different GIN operator classes for different query requirements.
* `jsonb_ops` supports a broader set of JSONB operators.
* `jsonb_path_ops` specializes in containment and JSONPath queries.
* PostgreSQL full-text search commonly uses GIN indexes on `tsvector`.
* Fast update uses a pending list to improve write performance.
* GIN indexes require appropriate maintenance and workload testing.
* Choose an index based on query patterns rather than assuming one index type is suitable for everything.

# 🗁 Further Reading

* [PostgreSQL GIN Indexes](https://www.postgresql.org/docs/current/gin.html)
* [PostgreSQL Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
* [PostgreSQL JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
* [PostgreSQL Array Functions and Operators](https://www.postgresql.org/docs/current/functions-array.html)
* [PostgreSQL Full-Text Search](https://www.postgresql.org/docs/current/textsearch.html)
* [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
* [PostgreSQL VACUUM](https://www.postgresql.org/docs/current/sql-vacuum.html)
