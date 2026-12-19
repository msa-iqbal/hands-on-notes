# PostgreSQL JSON and JSONB

PostgreSQL provides native support for storing and querying JSON data through two data types: `JSON` and `JSONB`.

These data types allow developers to work with semi-structured data while retaining the benefits of a relational database.

They are particularly useful when applications need flexible data structures, nested objects, arrays, optional attributes, or integration with JSON-based APIs.

For example, an e-commerce application might store product information with different attributes:

```json
{
  "name": "Laptop",
  "brand": "Dell",
  "specifications": {
    "ram": "16GB",
    "storage": "512GB SSD"
  },
  "tags": ["electronics", "computer"]
}
```

Instead of creating a separate database column for every possible attribute, PostgreSQL can store this structure in a JSON or JSONB column.

# 🗁 What Is JSON?

JSON stands for **JavaScript Object Notation**.

It is a lightweight data-interchange format commonly used by web applications, APIs, and distributed systems.

JSON supports the following value types:

* Object
* Array
* String
* Number
* Boolean
* Null

Example JSON object:

```json
{
  "id": 101,
  "name": "Alice",
  "email": "alice@example.com",
  "active": true,
  "salary": 5000,
  "skills": ["JavaScript", "PostgreSQL", "Node.js"],
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

JSON objects contain key-value pairs, while JSON arrays contain ordered collections of values.

# 🗁 JSON vs JSONB

PostgreSQL provides two JSON-related data types.

**JSON**

* Stores an exact copy of the input JSON text.
* Preserves whitespace.
* Preserves object key order.
* Preserves duplicate object keys in the stored text.
* Requires reparsing when processing JSON operations.
* Does not provide the same indexing capabilities as JSONB.

**JSONB**

* Stores JSON in a decomposed binary representation.
* Does not preserve whitespace.
* Does not preserve object key order.
* Does not preserve duplicate object keys; only the last value for a duplicate key is retained.
* Is generally faster for repeated JSON processing.
* Supports indexing, including GIN indexes.

Comparison:

| Feature | JSON | JSONB |
| --- | --- | --- |
| Storage | Text representation | Decomposed binary representation |
| Whitespace preservation | Yes | No |
| Object key order | Preserved | Not preserved |
| Duplicate object keys | Preserved in input text | Last value retained |
| Processing | Requires reparsing | Avoids reparsing stored text |
| Indexing | No native JSON indexing support | Supports GIN indexing |
| Input processing | Generally less overhead | Additional conversion overhead |

**Recommendation:** Use `JSONB` for most application workloads involving JSON queries, filtering, and indexing. Use `JSON` when preserving the original JSON text representation is important.

# 🗁 Create a Table with JSON and JSONB

Create a table containing both data types:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    metadata JSON,
    attributes JSONB
);
```

Here:

* `metadata` stores JSON text.
* `attributes` stores decomposed JSONB data.

In most applications, you will usually choose one representation for a particular column rather than storing the same information twice.

# 🗁 Insert JSON Data

JSON values can be inserted using JSON-formatted strings.

```sql
INSERT INTO products (name, metadata, attributes)
VALUES (
    'Laptop',
    '{"brand": "Dell", "ram": "16GB"}',
    '{"brand": "Dell", "ram": "16GB"}'
);
```

Insert a more complex JSON object:

```sql
INSERT INTO products (name, attributes)
VALUES (
    'Smartphone',
    '{
        "brand": "Samsung",
        "model": "Galaxy S24",
        "price": 799,
        "available": true,
        "colors": ["Black", "Silver", "Blue"],
        "specifications": {
            "ram": "8GB",
            "storage": "256GB"
        }
    }'
);
```

PostgreSQL validates the JSON structure when converting the input into the corresponding data type.

You can also explicitly cast a string to JSONB:

```sql
INSERT INTO products (name, attributes)
VALUES (
    'Headphones',
    '{"brand": "Sony"}'::jsonb
);
```

# 🗁 Retrieve JSON Data

You can retrieve JSON and JSONB columns using ordinary SQL queries.

```sql
SELECT
    id,
    name,
    attributes
FROM products;
```

Retrieve a JSON object as text:

```sql
SELECT attributes::text
FROM products;
```

The `::text` cast converts the JSONB value into its textual representation.

# 🗁 Extract JSON Object Values

PostgreSQL provides operators for extracting JSON values.

**The `->` operator**

Returns a JSON or JSONB value.

```sql
SELECT
    attributes -> 'brand'
FROM products;
```

Example result:

```text
"Dell"
```

Extract a nested object:

```sql
SELECT
    attributes -> 'specifications'
FROM products;
```

**The `->>` operator**

Returns the extracted value as SQL text.

```sql
SELECT
    attributes ->> 'brand'
FROM products;
```

Example result:

```text
Dell
```

Comparison:

| Operator | Result |
| --- | --- |
| `->` | JSON or JSONB |
| `->>` | Text |

Use `->` when you need to continue working with a JSON value.

Use `->>` when you need a normal SQL text value for comparison, display, or conversion.

# 🗁 Extract Nested JSON Values

Use multiple extraction operators to access nested objects.

Example JSON:

```json
{
  "brand": "Dell",
  "specifications": {
    "ram": "16GB",
    "storage": "512GB SSD"
  }
}
```

Extract RAM:

```sql
SELECT
    attributes -> 'specifications' ->> 'ram'
FROM products;
```

Extract storage:

```sql
SELECT
    attributes -> 'specifications' ->> 'storage'
FROM products;
```

You can also use the path extraction operator `#>`.

```sql
SELECT
    attributes #> '{specifications,ram}'
FROM products;
```

Use `#>>` to return the extracted value as text:

```sql
SELECT
    attributes #>> '{specifications,ram}'
FROM products;
```

These operators are useful when working with deeply nested JSON structures.

# 🗁 Extract JSON Array Elements

JSON arrays store ordered collections of values.

Example:

```json
{
  "name": "Laptop",
  "tags": ["electronics", "computer", "portable"]
}
```

Use `->` with an array index:

```sql
SELECT
    attributes -> 'tags' -> 0
FROM products;
```

PostgreSQL JSON array indexing starts at zero.

Extract an element as text:

```sql
SELECT
    attributes -> 'tags' ->> 1
FROM products;
```

Example result:

```text
computer
```

You can also use the `#>` operator:

```sql
SELECT
    attributes #> '{tags,0}'
FROM products;
```

# 🗁 Filter Records Using JSONB

JSONB supports several operators for filtering records.

**Check whether a key exists:**

```sql
SELECT *
FROM products
WHERE attributes ? 'brand';
```

The `?` operator checks whether a top-level object key or top-level array string element exists.

**Check whether any key exists:**

```sql
SELECT *
FROM products
WHERE attributes ?| ARRAY['brand', 'model'];
```

**Check whether all keys exist:**

```sql
SELECT *
FROM products
WHERE attributes ?& ARRAY['brand', 'model'];
```

**Check JSONB containment:**

```sql
SELECT *
FROM products
WHERE attributes @> '{"brand": "Dell"}';
```

The `@>` operator checks whether the left JSONB value contains the right JSONB value.

**Check JSONB key/value structure:**

```sql
SELECT *
FROM products
WHERE attributes @> '{
    "specifications": {
        "ram": "16GB"
    }
}'::jsonb;
```

These operators make it possible to filter nested JSON structures directly in SQL.

# 🗁 Compare JSON Values

You can compare extracted JSON values using ordinary SQL operators after converting them into appropriate SQL types.

For example, compare product prices:

```sql
SELECT *
FROM products
WHERE (attributes ->> 'price')::numeric > 500;
```

Compare text values:

```sql
SELECT *
FROM products
WHERE attributes ->> 'brand' = 'Dell';
```

Check Boolean values:

```sql
SELECT *
FROM products
WHERE (attributes ->> 'available')::boolean = true;
```

JSON extraction with `->>` returns text. Explicit casts are useful when you need numeric or Boolean comparisons.

# 🗁 Update JSONB Values

PostgreSQL provides JSONB functions and operators for modifying JSON documents.

**Add or replace a top-level key:**

```sql
UPDATE products
SET attributes = jsonb_set(
    attributes,
    '{brand}',
    '"Lenovo"'::jsonb
)
WHERE id = 1;
```

**Update a nested value:**

```sql
UPDATE products
SET attributes = jsonb_set(
    attributes,
    '{specifications,ram}',
    '"32GB"'::jsonb
)
WHERE id = 1;
```

**Add a new key:**

```sql
UPDATE products
SET attributes = jsonb_set(
    attributes,
    '{warranty}',
    '"2 years"'::jsonb,
    true
)
WHERE id = 1;
```

The fourth argument controls whether missing path elements can be created at the final path position. It does not automatically create missing intermediate objects.

**Merge JSONB objects:**

```sql
UPDATE products
SET attributes = attributes || '{"color": "Black"}'::jsonb
WHERE id = 1;
```

The `||` operator performs a top-level merge. It is not a recursive deep-merge operation.

# 🗁 Remove JSONB Keys

Use the `-` operator to remove a top-level key.

```sql
UPDATE products
SET attributes = attributes - 'warranty'
WHERE id = 1;
```

Remove multiple keys:

```sql
UPDATE products
SET attributes = attributes - ARRAY['color', 'warranty']
WHERE id = 1;
```

Remove a nested key using the `#-` operator:

```sql
UPDATE products
SET attributes = attributes #- '{specifications,ram}'
WHERE id = 1;
```

These operations are useful when JSON documents need to evolve over time.

# 🗁 JSONB Functions

PostgreSQL provides several functions for processing JSON and JSONB values.

| Function | Purpose |
| --- | --- |
| `jsonb_typeof()` | Returns the JSONB value type |
| `jsonb_array_length()` | Returns the number of array elements |
| `jsonb_object_keys()` | Returns top-level object keys |
| `jsonb_each()` | Expands an object into key-value rows |
| `jsonb_each_text()` | Expands an object into text key-value rows |
| `jsonb_extract_path()` | Extracts a nested JSON value |
| `jsonb_extract_path_text()` | Extracts a nested value as text |
| `jsonb_build_object()` | Constructs a JSONB object |
| `jsonb_build_array()` | Constructs a JSONB array |
| `jsonb_set()` | Replaces or creates a value at a specified path |
| `jsonb_strip_nulls()` | Removes object fields with JSON null values |
| `jsonb_pretty()` | Formats JSONB for readable display |

# 🗁 Inspect JSON Data Types

Use `jsonb_typeof()` to identify the type of a JSONB value.

```sql
SELECT
    jsonb_typeof('{"name": "Alice"}'::jsonb);
```

Result:

```text
object
```

Other examples:

```sql
SELECT jsonb_typeof('"hello"'::jsonb);

SELECT jsonb_typeof('123'::jsonb);

SELECT jsonb_typeof('true'::jsonb);

SELECT jsonb_typeof('null'::jsonb);

SELECT jsonb_typeof('[1, 2, 3]'::jsonb);
```

Possible results include:

* `object`
* `array`
* `string`
* `number`
* `boolean`
* `null`

This function is useful when processing JSON documents with different structures.

# 🗁 Count JSON Array Elements

Use `jsonb_array_length()` to count array elements.

```sql
SELECT
    jsonb_array_length(
        attributes -> 'colors'
    ) AS color_count
FROM products;
```

For a JSON array:

```sql
SELECT jsonb_array_length(
    '["Black", "Silver", "Blue"]'::jsonb
);
```

Result:

```text
3
```

The function expects an array. Passing a non-array value raises an error.

# 🗁 Extract All Object Keys

Use `jsonb_object_keys()` to retrieve the top-level keys of an object.

```sql
SELECT
    jsonb_object_keys(attributes)
FROM products
WHERE id = 1;
```

Example result:

```text
brand
model
price
available
colors
specifications
```

The function is useful for inspecting flexible JSON structures.

# 🗁 Expand JSON Objects into Rows

Use `jsonb_each()` to expand a JSONB object into key-value rows.

```sql
SELECT
    key,
    value
FROM jsonb_each(
    '{"brand": "Dell", "ram": "16GB"}'::jsonb
);
```

Use `jsonb_each_text()` when you want text values:

```sql
SELECT
    key,
    value
FROM jsonb_each_text(
    '{"brand": "Dell", "ram": "16GB"}'::jsonb
);
```

This is useful when transforming JSON objects into relational result sets.

# 🗁 Construct JSON Objects and Arrays

PostgreSQL provides functions for building JSON structures from SQL values.

**Build a JSONB object:**

```sql
SELECT jsonb_build_object(
    'id', 1,
    'name', 'Alice',
    'active', true
);
```

Result:

```json
{
  "id": 1,
  "name": "Alice",
  "active": true
}
```

**Build a JSONB array:**

```sql
SELECT jsonb_build_array(
    'JavaScript',
    'PostgreSQL',
    'Node.js'
);
```

These functions are especially useful when generating JSON responses directly from database queries.

# 🗁 Convert Relational Data into JSON

PostgreSQL provides aggregate functions for converting relational records into JSON.

**Convert a row into a JSON object:**

```sql
SELECT row_to_json(employees)
FROM employees;
```

**Build a JSON object using selected columns:**

```sql
SELECT json_build_object(
    'id', id,
    'name', name,
    'email', email
)
FROM employees;
```

**Aggregate records into a JSON array:**

```sql
SELECT json_agg(
    json_build_object(
        'id', id,
        'name', name
    )
)
FROM employees;
```

Use JSONB equivalents when you need JSONB output:

```sql
SELECT jsonb_agg(
    jsonb_build_object(
        'id', id,
        'name', name
    )
)
FROM employees;
```

These operations are useful for API development and report generation.

# 🗁 Expand JSON Arrays into Rows

Use `jsonb_array_elements()` to turn JSON array elements into individual rows.

Example:

```sql
SELECT *
FROM jsonb_array_elements(
    '["JavaScript", "PostgreSQL", "Node.js"]'::jsonb
);
```

To extract elements as text:

```sql
SELECT *
FROM jsonb_array_elements_text(
    '["JavaScript", "PostgreSQL", "Node.js"]'::jsonb
);
```

This is useful when querying or transforming arrays stored inside JSON documents.

# 🗁 Use JSONB with LATERAL Joins

A `LATERAL` join allows a subquery or set-returning function to reference columns from a preceding table.

Example:

```sql
SELECT
    p.id,
    p.name,
    tag.value AS tag
FROM products p
CROSS JOIN LATERAL
    jsonb_array_elements_text(
        p.attributes -> 'tags'
    ) AS tag(value);
```

This produces one result row per tag.

For example, a product with three tags produces three rows.

`LATERAL` is useful when expanding nested JSON data while preserving the relationship with its original table record.

# 🗁 Create JSONB Indexes

JSONB supports indexing, which can improve queries involving JSON data.

The most common approach is a GIN index.

**Create a GIN index on the entire JSONB column:**

```sql
CREATE INDEX idx_products_attributes
ON products
USING GIN (attributes);
```

This supports many JSONB containment and key-existence operations.

Example query:

```sql
SELECT *
FROM products
WHERE attributes @> '{"brand": "Dell"}';
```

**Create a GIN index using `jsonb_path_ops`:**

```sql
CREATE INDEX idx_products_attributes_path
ON products
USING GIN (attributes jsonb_path_ops);
```

The `jsonb_path_ops` operator class is optimized for containment-oriented queries using `@>`.

It does not support every operation supported by the default `jsonb_ops` operator class. In particular, it does not support the key-existence operators `?`, `?|`, and `?&`.

Choose an operator class based on the actual queries your application executes.

# 🗁 Create Expression Indexes

Sometimes an application frequently searches using a particular JSON field.

Instead of indexing the entire JSONB document, you can create an expression index.

Example:

```sql
CREATE INDEX idx_products_brand
ON products (
    (attributes ->> 'brand')
);
```

Now this query can use the expression index when the planner considers it beneficial:

```sql
SELECT *
FROM products
WHERE attributes ->> 'brand' = 'Dell';
```

Create an index on a numeric JSON field:

```sql
CREATE INDEX idx_products_price
ON products (
    ((attributes ->> 'price')::numeric)
);
```

Query using the same expression:

```sql
SELECT *
FROM products
WHERE (attributes ->> 'price')::numeric > 500;
```

Expression indexes are useful when specific JSON attributes are queried frequently.

# 🗁 JSONB Containment vs Extraction

These approaches solve different query requirements.

**Extraction:**

```sql
SELECT *
FROM products
WHERE attributes ->> 'brand' = 'Dell';
```

**Containment:**

```sql
SELECT *
FROM products
WHERE attributes @> '{"brand": "Dell"}';
```

Comparison:

| Approach | Purpose |
| --- | --- |
| `->` | Extract a JSON value |
| `->>` | Extract a text value |
| `@>` | Check JSONB containment |
| `?` | Check a top-level key or array string element |
| `#>` | Extract a nested JSON value |
| `#>>` | Extract a nested value as text |

The appropriate operation depends on the structure of the data and the available indexes.

# 🗁 JSON Path Queries

PostgreSQL supports SQL/JSON path expressions for querying nested JSON structures.

The `@?` operator checks whether a JSONB document matches a JSON path expression.

Example:

```sql
SELECT *
FROM products
WHERE attributes @? '$.specifications.ram';
```

The `@@` operator evaluates a JSON path predicate:

```sql
SELECT
    attributes @@ '$.price > 500'
FROM products;
```

You can also use `jsonb_path_exists()`:

```sql
SELECT
    jsonb_path_exists(
        attributes,
        '$.specifications.ram'
    )
FROM products;
```

JSON path expressions are useful when queries involve more complex nested structures and conditions.

# 🗁 Handle Missing Keys and JSON Null

JSON distinguishes between a missing key and a key whose value is JSON `null`.

Example documents:

```json
{
  "name": "Alice"
}
```

```json
{
  "name": "Alice",
  "email": null
}
```

Check whether a key exists:

```sql
SELECT
    attributes ? 'email'
FROM products;
```

Extract the value:

```sql
SELECT
    attributes -> 'email'
FROM products;
```

For a missing key, extraction returns SQL `NULL`.

For a key containing JSON `null`, extraction returns a JSONB value representing JSON null.

Use `jsonb_typeof()` to distinguish them:

```sql
SELECT
    CASE
        WHEN NOT (attributes ? 'email')
            THEN 'missing'
        WHEN jsonb_typeof(attributes -> 'email') = 'null'
            THEN 'JSON null'
        ELSE 'present'
    END AS email_status
FROM products;
```

This distinction matters when implementing partial updates, validation, and API response behavior.

# 🗁 JSONB Design Considerations

JSONB provides flexibility, but it should not replace relational modeling without a reason.

Use ordinary relational columns when:

* A field has a stable structure.
* The field is frequently used in joins.
* The field requires a foreign key.
* Strong type constraints are important.
* The field participates in frequent sorting or filtering.

Use JSONB when:

* Attributes vary between records.
* Data contains nested structures.
* The application stores flexible metadata.
* External JSON documents need to be retained.
* The data structure changes frequently.

A balanced design might look like this:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    category_id BIGINT,
    attributes JSONB
);
```

Here:

* `name` and `price` are relational columns.
* `category_id` represents a relational relationship.
* `attributes` stores flexible product-specific information.

This approach combines relational integrity with JSON flexibility.

# 🗁 Performance Considerations

JSONB can be efficient, but performance depends on how it is modeled and queried.

Follow these practices:

* Prefer JSONB when querying JSON frequently.
* Create indexes for frequently queried JSON attributes.
* Avoid indexing every JSON document without a workload requirement.
* Use expression indexes for frequently accessed scalar values.
* Avoid storing large, frequently updated documents when only small portions change.
* Keep frequently joined and constrained fields in relational columns.
* Use `EXPLAIN ANALYZE` to investigate query execution.
* Select only the JSON fields your application needs.
* Validate JSON structure when consistent document formats are required.

A GIN index can improve certain JSONB searches, but it also increases storage consumption and the cost of writes and index maintenance.

# 🗁 Practical Example: Product Catalog

Create a product catalog table:

```sql
CREATE TABLE product_catalog (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    price NUMERIC(12, 2) NOT NULL,
    attributes JSONB NOT NULL DEFAULT '{}'::jsonb
);
```

Insert sample products:

```sql
INSERT INTO product_catalog (name, price, attributes)
VALUES
(
    'Laptop',
    1200,
    '{
        "brand": "Dell",
        "ram": "16GB",
        "storage": "512GB SSD",
        "tags": ["computer", "electronics"]
    }'
),
(
    'Smartphone',
    800,
    '{
        "brand": "Samsung",
        "ram": "8GB",
        "storage": "256GB",
        "tags": ["mobile", "electronics"]
    }'
),
(
    'Headphones',
    150,
    '{
        "brand": "Sony",
        "wireless": true,
        "tags": ["audio", "accessories"]
    }'
);
```

Retrieve all products:

```sql
SELECT *
FROM product_catalog;
```

Find products by brand:

```sql
SELECT *
FROM product_catalog
WHERE attributes ->> 'brand' = 'Dell';
```

Find products with at least 16GB RAM:

```sql
SELECT *
FROM product_catalog
WHERE attributes @> '{"ram": "16GB"}';
```

Find products tagged as electronics:

```sql
SELECT *
FROM product_catalog
WHERE attributes -> 'tags' ? 'electronics';
```

Update a product's RAM:

```sql
UPDATE product_catalog
SET attributes = jsonb_set(
    attributes,
    '{ram}',
    '"32GB"'::jsonb
)
WHERE name = 'Laptop';
```

Add a new attribute:

```sql
UPDATE product_catalog
SET attributes = attributes || '{"color": "Silver"}'::jsonb
WHERE name = 'Laptop';
```

Create a GIN index:

```sql
CREATE INDEX idx_product_catalog_attributes
ON product_catalog
USING GIN (attributes);
```

Inspect the query plan:

```sql
EXPLAIN ANALYZE
SELECT *
FROM product_catalog
WHERE attributes @> '{"brand": "Dell"}';
```

This example demonstrates how PostgreSQL can combine structured product information with flexible JSONB attributes.

# 🗁 Practical Exercises

**Exercise: JSON and JSONB Basics**

* Create a table containing one `JSON` column and one `JSONB` column.
* Insert the same JSON document into both columns.
* Compare their textual representations.
* Experiment with object key ordering and duplicate keys.
* Inspect the differences.

**Exercise: JSON Extraction**

* Create a product table with JSONB attributes.
* Insert products containing nested specifications.
* Extract top-level properties using `->` and `->>`.
* Extract nested properties using `#>` and `#>>`.
* Retrieve array elements using zero-based indexing.

**Exercise: JSON Filtering**

* Find products by brand.
* Find products containing a particular key.
* Find products matching a nested JSONB object.
* Filter products using numeric values stored as JSON strings.
* Compare extraction-based and containment-based queries.

**Exercise: JSONB Updates**

* Add a new JSONB key.
* Replace an existing value.
* Update a nested value.
* Merge two JSONB objects.
* Remove a top-level key.
* Remove a nested key.

**Exercise: JSON Functions**

* Identify JSON value types.
* Count array elements.
* Extract object keys.
* Expand JSON objects into rows.
* Expand arrays into rows.
* Build JSON objects from relational columns.

**Exercise: JSONB Indexing**

* Create a GIN index.
* Create a `jsonb_path_ops` index.
* Create an expression index.
* Compare query plans with and without suitable indexes.
* Observe the impact of indexes on data modification.

# 🗁 Knowledge Check

* What is JSON?
* What is the difference between `JSON` and `JSONB`?
* Why is JSONB commonly preferred for application queries?
* What is the difference between `->` and `->>`?
* How do you extract nested JSON values?
* How does PostgreSQL index JSON arrays?
* What does the `@>` operator do?
* What is the difference between `?`, `?|`, and `?&`?
* How do you update a nested JSONB value?
* What is the purpose of `jsonb_set()`?
* What is the difference between SQL `NULL` and JSON `null`?
* What does `jsonb_array_elements()` do?
* What is the purpose of a GIN index on JSONB?
* What is the difference between `jsonb_ops` and `jsonb_path_ops`?
* When should you use relational columns instead of JSONB?

# 🗁 Key Takeaways

* PostgreSQL provides native `JSON` and `JSONB` data types.
* JSON preserves the original input text, while JSONB stores a decomposed representation.
* JSONB supports indexing and is generally preferable for frequently queried JSON data.
* `->` extracts JSON values, while `->>` extracts text.
* `#>` and `#>>` support nested path extraction.
* JSONB operators support containment, key existence, and updates.
* PostgreSQL provides functions for building, expanding, and processing JSON documents.
* GIN and expression indexes can improve JSONB query performance.
* JSONB is useful for flexible attributes, but relational columns remain important for structured and constrained data.
* Good database design combines relational modeling with JSONB where flexibility provides a real benefit.

# 🗁 Further Reading

* [PostgreSQL JSON Types](https://www.postgresql.org/docs/current/datatype-json.html)
* [PostgreSQL JSON Functions and Operators](https://www.postgresql.org/docs/current/functions-json.html)
* [PostgreSQL JSONB Indexing](https://www.postgresql.org/docs/current/datatype-json.html#JSON-INDEXING)
* [PostgreSQL GIN Indexes](https://www.postgresql.org/docs/current/gin.html)
* [PostgreSQL CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html)
