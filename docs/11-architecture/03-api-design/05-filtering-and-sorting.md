# Filtering and Sorting

Filtering and sorting are essential features of collection-based APIs. They allow consumers to retrieve specific subsets of resources and control the order in which those resources are returned.

Without filtering, clients may need to retrieve an entire collection and process unnecessary data themselves. Without sorting, clients cannot reliably control how results are presented.

For example, an e-commerce application may expose thousands of products. A consumer might need to retrieve:

* Products belonging to a particular category.
* Products costing less than a specified amount.
* Products currently in stock.
* Products sorted by price.
* Products matching a search term.
* Products updated within a specific date range.

A well-designed filtering and sorting interface makes these operations predictable, efficient, and consistent.

# 🗁 Learning Objectives

After completing this document, you should understand:

* Filtering and sorting fundamentals.
* Query parameter conventions.
* Exact-match and comparison filters.
* Multiple filter conditions.
* Logical operators.
* Filtering by relationships.
* Sorting by one or multiple fields.
* Ascending and descending order.
* Search versus filtering.
* Null handling and case sensitivity.
* Validation and security considerations.
* Database query implementation.
* Filtering and sorting best practices.

# 🗁 Filtering Fundamentals

Filtering means selecting resources that satisfy specified conditions.

Consider a product collection:

```json
[
  {
    "id": 1,
    "name": "Keyboard",
    "category": "electronics",
    "price": 80,
    "stock": 20
  },
  {
    "id": 2,
    "name": "Mouse",
    "category": "electronics",
    "price": 30,
    "stock": 0
  },
  {
    "id": 3,
    "name": "Office Chair",
    "category": "furniture",
    "price": 150,
    "stock": 12
  }
]
```

A client may request only electronics:

```http
GET /api/products?category=electronics
```

The server returns matching products rather than the entire collection.

Filtering should normally happen on the server, close to the data source, rather than requiring clients to download large collections.

# 🗁 Filtering with Query Parameters

Query parameters are commonly used to express filtering conditions.

General structure:

```text
GET /api/resources?field=value
```

Examples:

```http
GET /api/products?category=electronics
GET /api/products?status=active
GET /api/products?brand=logitech
GET /api/orders?customerId=105
```

Query parameters should have documented names, types, allowed values, and behavior.

# 🗁 Exact-Match Filtering

Exact-match filtering returns resources whose field values match the supplied value.

Example:

```http
GET /api/products?category=electronics
```

Equivalent SQL:

```sql
SELECT *
FROM products
WHERE category = 'electronics';
```

Other examples:

```http
GET /api/orders?status=completed
GET /api/users?role=admin
GET /api/products?brand=logitech
```

Exact-match filtering is useful for categories, statuses, roles, identifiers, and other discrete values.

# 🗁 Comparison Filtering

Comparison filters allow consumers to specify numeric, date, or other ordered conditions.

Common operators include:

| Operator | Meaning |
|---|---|
| `eq` | Equal |
| `ne` | Not equal |
| `gt` | Greater than |
| `gte` | Greater than or equal |
| `lt` | Less than |
| `lte` | Less than or equal |

A simple API convention might look like:

```http
GET /api/products?price[gt]=50
GET /api/products?price[gte]=50
GET /api/products?price[lt]=100
GET /api/products?price[lte]=100
GET /api/products?status[ne]=deleted
```

Equivalent SQL:

```sql
SELECT *
FROM products
WHERE price > 50;
```

The operator syntax is an API design choice. It should be consistent and clearly documented.

# 🗁 Range Filtering

Range filtering selects resources between two values.

Example:

```http
GET /api/products?priceMin=50&priceMax=200
```

Equivalent SQL:

```sql
SELECT *
FROM products
WHERE price BETWEEN 50 AND 200;
```

Date range example:

```http
GET /api/orders?createdAfter=2026-01-01&createdBefore=2026-12-31
```

Equivalent SQL:

```sql
SELECT *
FROM orders
WHERE created_at >= '2026-01-01'
  AND created_at < '2027-01-01';
```

For date-time ranges, define timezone handling and whether boundary values are inclusive or exclusive.

Using a half-open interval, such as `>= start` and `< end`, is often convenient for timestamp filtering.

# 🗁 Multiple Filter Conditions

An API may support several filtering conditions simultaneously.

Example:

```http
GET /api/products?category=electronics&minPrice=20&maxPrice=100&inStock=true
```

This could mean:

* Category must be electronics.
* Price must be at least 20.
* Price must not exceed 100.
* Stock must be available.

Equivalent SQL:

```sql
SELECT *
FROM products
WHERE category = 'electronics'
  AND price >= 20
  AND price <= 100
  AND stock > 0;
```

A common convention is to combine separate query parameters using logical AND.

The API must document whether multiple conditions use AND, OR, or another interpretation.

# 🗁 Logical Operators

Complex filters may require logical operators.

**AND**

All conditions must be true.

```http
GET /api/products?filter[category]=electronics&filter[inStock]=true
```

Conceptually:

```sql
WHERE category = 'electronics'
  AND stock > 0
```

**OR**

At least one condition must be true.

One possible API representation:

```http
GET /api/products?filter[category][in]=electronics,furniture
```

Conceptually:

```sql
WHERE category IN ('electronics', 'furniture')
```

**NOT**

Excludes resources matching a condition.

Example:

```http
GET /api/products?status[ne]=discontinued
```

Conceptually:

```sql
WHERE status <> 'discontinued'
```

Complex logical expressions should use a documented and unambiguous query syntax.

# 🗁 List-Based Filtering

Consumers sometimes need to filter by multiple values for the same field.

Example:

```http
GET /api/products?category=electronics,furniture
```

Another convention:

```http
GET /api/products?category=electronics&category=furniture
```

The server may interpret these values as alternatives.

Equivalent SQL:

```sql
SELECT *
FROM products
WHERE category IN ('electronics', 'furniture');
```

Repeated parameters and comma-separated values are both possible designs. Their interpretation must be explicitly documented.

# 🗁 Filtering by Relationships

Resources often need filtering based on related resources.

Example:

```http
GET /api/orders?customerId=105
```

Equivalent SQL:

```sql
SELECT *
FROM orders
WHERE customer_id = 105;
```

Filtering products by category identifier:

```http
GET /api/products?categoryId=5
```

Filtering orders by payment status:

```http
GET /api/orders?paymentStatus=completed
```

Relationship filters should expose meaningful domain concepts rather than unnecessarily exposing database join details.

# 🗁 Boolean Filtering

Boolean filters are useful for yes/no conditions.

Examples:

```http
GET /api/products?inStock=true
GET /api/users?verified=false
GET /api/orders?cancelled=true
```

Boolean values should be parsed consistently.

For example, the API may accept only `true` and `false`, rejecting ambiguous values such as `yes`, `1`, or `enabled` unless those values are explicitly supported.

# 🗁 Null and Missing Values

Null handling requires clear semantics.

Consider a product with an optional description:

```json
{
  "id": 42,
  "name": "Keyboard",
  "description": null
}
```

Possible filtering requirements include:

* Resources where description is null.
* Resources where description is not null.
* Resources where description is missing.

These conditions are not always equivalent, especially in document databases.

One possible API syntax:

```http
GET /api/products?description[isNull]=true
GET /api/products?description[isNull]=false
```

The API should distinguish between:

* A missing query parameter.
* An explicitly empty value.
* A null field value.
* A field that does not exist.

# 🗁 Sorting Fundamentals

Sorting controls the order of returned resources.

For example, a product collection can be sorted by price:

```http
GET /api/products?sort=price
```

This might return products from lowest to highest price, depending on the documented default.

Sorting is useful for:

* Price ordering.
* Alphabetical ordering.
* Recently created resources.
* Highest-rated products.
* Most popular items.
* Priority-based task lists.

# 🗁 Ascending Sorting

Ascending sorting arranges values from lowest to highest.

Examples:

```http
GET /api/products?sort=price
GET /api/users?sort=name
GET /api/orders?sort=createdAt
```

Typical ascending order:

| Price |
|---:|
| 20 |
| 50 |
| 80 |
| 120 |

For text fields, ascending order commonly follows the configured collation rules.

# 🗁 Descending Sorting

Descending sorting arranges values from highest to lowest.

A common API convention uses a minus prefix:

```http
GET /api/products?sort=-price
GET /api/orders?sort=-createdAt
```

Another convention uses an explicit direction:

```http
GET /api/products?sort=price:desc
GET /api/users?sort=name:asc
```

Equivalent SQL:

```sql
SELECT *
FROM products
ORDER BY price DESC;
```

The API should choose one convention and use it consistently.

# 🗁 Multiple-Field Sorting

Sometimes a single sorting field is insufficient.

For example, a customer list may be sorted by:

1. Customer status.
2. Registration date.
3. Customer name.

Example:

```http
GET /api/customers?sort=status,-createdAt,name
```

Equivalent SQL:

```sql
SELECT *
FROM customers
ORDER BY
    status ASC,
    created_at DESC,
    name ASC;
```

The order of sorting fields matters because later fields are used when earlier fields have equal values.

# 🗁 Stable Sorting

Stable sorting preserves the relative order of records that have equal sorting values.

In API design, deterministic ordering is particularly important when clients consume large collections across multiple requests.

Consider:

```sql
SELECT *
FROM products
ORDER BY price ASC;
```

Several products may have the same price. Their relative order may not be deterministic.

A secondary unique field solves this:

```sql
SELECT *
FROM products
ORDER BY price ASC, id ASC;
```

The unique identifier acts as a tie-breaker.

Stable ordering is especially important when combined with pagination.

# 🗁 Filtering and Sorting Together

Filtering and sorting are commonly combined in one request.

Example:

```http
GET /api/products?category=electronics&minPrice=20&maxPrice=200&sort=-price
```

This request:

1. Selects electronics products.
2. Restricts prices to the specified range.
3. Sorts matching products from highest to lowest price.

Equivalent SQL:

```sql
SELECT *
FROM products
WHERE category = 'electronics'
  AND price >= 20
  AND price <= 200
ORDER BY price DESC, id ASC;
```

A single collection endpoint can support many useful queries without creating a separate endpoint for every combination.

# 🗁 Filtering vs Searching

Filtering and searching are related but serve different purposes.

**Filtering**

Selects resources using explicit field conditions.

Example:

```http
GET /api/products?category=electronics&price[lt]=100
```

**Searching**

Finds resources based on a search term or matching strategy.

Example:

```http
GET /api/products?search=mechanical%20keyboard
```

Filtering generally works with known structured fields, while searching may involve:

* Partial text matching.
* Multiple fields.
* Full-text indexes.
* Relevance scoring.
* Tokenization.
* Fuzzy matching.

A system may support both:

```http
GET /api/products?search=keyboard&category=electronics&sort=-rating
```

Search behavior should specify which fields are searchable and whether matching is case-sensitive.

# 🗁 Case Sensitivity

Text filtering must define case-sensitivity behavior.

For example:

```http
GET /api/products?name=keyboard
```

Should this match:

```text
Keyboard
KEYBOARD
keyboard
```

Possible approaches include:

* Case-sensitive matching.
* Case-insensitive matching.
* Database collation-based matching.
* Explicit case-insensitive operators.

The behavior may depend on the database, collation, or search engine.

Avoid promising case-insensitive behavior unless the implementation actually guarantees it.

# 🗁 Filtering and Sorting with Pagination

Filtering and sorting are commonly combined with pagination.

Example:

```http
GET /api/products?category=electronics&sort=-price&page=2&limit=20
```

A predictable processing sequence is:

1. Validate query parameters.
2. Apply filtering.
3. Apply sorting.
4. Apply pagination.
5. Return the selected records and pagination metadata.

Conceptual SQL:

```sql
SELECT *
FROM products
WHERE category = 'electronics'
ORDER BY price DESC, id ASC
LIMIT 20
OFFSET 20;
```

Pagination has its own detailed design considerations, including cursor-based and keyset pagination.

# 🗁 Filtering Implementation with SQL

A backend should translate validated filter parameters into safe database queries.

Example:

```sql
SELECT
    id,
    name,
    category,
    price,
    stock
FROM products
WHERE category = $1
  AND price >= $2
  AND price <= $3
  AND stock > 0
ORDER BY price DESC, id ASC;
```

Parameterized queries help prevent SQL injection by separating query structure from user-supplied values.

Avoid directly concatenating untrusted input into SQL.

# 🗁 Filtering Implementation with Node.js and Express

A simplified Express endpoint:

```javascript
app.get("/api/products", async (req, res) => {
  const {
    category,
    minPrice,
    maxPrice,
    inStock
  } = req.query;

  const filters = [];

  if (category !== undefined) {
    filters.push({
      category
    });
  }

  if (minPrice !== undefined) {
    filters.push({
      price: {
        $gte: Number(minPrice)
      }
    });
  }

  if (maxPrice !== undefined) {
    filters.push({
      price: {
        $lte: Number(maxPrice)
      }
    });
  }

  if (inStock === "true") {
    filters.push({
      stock: {
        $gt: 0
      }
    });
  }

  const query = filters.length
    ? { $and: filters }
    : {};

  const products = await Product.find(query);

  res.json({
    data: products
  });
});
```

This example demonstrates the basic idea. A production implementation should validate parameter types, reject invalid values, enforce allowed filter fields, and handle database errors.

# 🗁 Sorting Implementation with Node.js and Express

A simple sorting implementation using Mongoose:

```javascript
app.get("/api/products", async (req, res) => {
  const allowedSortFields = [
    "name",
    "price",
    "createdAt",
    "rating"
  ];

  const sortParameter = req.query.sort || "name";

  const descending = sortParameter.startsWith("-");

  const field = descending
    ? sortParameter.slice(1)
    : sortParameter;

  if (!allowedSortFields.includes(field)) {
    return res.status(400).json({
      error: {
        code: "INVALID_SORT_FIELD",
        message: "Unsupported sorting field"
      }
    });
  }

  const sort = {
    [field]: descending ? -1 : 1,
    _id: 1
  };

  const products = await Product.find()
    .sort(sort);

  res.json({
    data: products
  });
});
```

The allowlist prevents consumers from selecting arbitrary fields for sorting.

A complete implementation should combine filtering, sorting, and pagination while sharing validation and query-building logic.

# 🗁 Filtering with MongoDB

MongoDB supports filtering through query operators.

Examples:

**Equality**

```javascript
db.products.find({
  category: "electronics"
});
```

**Greater Than**

```javascript
db.products.find({
  price: {
    $gt: 50
  }
});
```

**Range**

```javascript
db.products.find({
  price: {
    $gte: 50,
    $lte: 200
  }
});
```

**Multiple Conditions**

```javascript
db.products.find({
  category: "electronics",
  stock: {
    $gt: 0
  }
});
```

**OR Conditions**

```javascript
db.products.find({
  $or: [
    {
      category: "electronics"
    },
    {
      category: "furniture"
    }
  ]
});
```

# 🗁 Sorting with MongoDB

MongoDB provides the `sort()` method.

Ascending:

```javascript
db.products.find().sort({
  price: 1
});
```

Descending:

```javascript
db.products.find().sort({
  price: -1
});
```

Multiple fields:

```javascript
db.products.find().sort({
  category: 1,
  price: -1,
  _id: 1
});
```

The numeric values represent sorting direction:

* `1`: Ascending.
* `-1`: Descending.

# 🗁 Filtering with PostgreSQL

PostgreSQL supports flexible filtering through SQL conditions.

Exact match:

```sql
SELECT *
FROM products
WHERE category = 'electronics';
```

Comparison:

```sql
SELECT *
FROM products
WHERE price >= 50;
```

Multiple conditions:

```sql
SELECT *
FROM products
WHERE category = 'electronics'
  AND price BETWEEN 50 AND 200
  AND stock > 0;
```

Case-insensitive matching:

```sql
SELECT *
FROM products
WHERE name ILIKE '%keyboard%';
```

# 🗁 Sorting with PostgreSQL

PostgreSQL supports ordering with `ORDER BY`.

Ascending:

```sql
SELECT *
FROM products
ORDER BY price ASC;
```

Descending:

```sql
SELECT *
FROM products
ORDER BY price DESC;
```

Multiple fields:

```sql
SELECT *
FROM products
ORDER BY category ASC, price DESC, id ASC;
```

Explicit null ordering:

```sql
SELECT *
FROM products
ORDER BY rating DESC NULLS LAST;
```

Explicit null ordering is useful when missing values must appear consistently.

# 🗁 Filtering Validation

Filtering parameters are untrusted input and must be validated.

Important validation rules include:

* Allowed filter fields.
* Supported comparison operators.
* Correct data types.
* Valid dates and timezones.
* Numeric ranges.
* Maximum number of filter conditions.
* Maximum query complexity.
* Allowed values for enumerated fields.

For example:

```http
GET /api/products?price[gt]=invalid
```

Should not silently become an unexpected database query.

A suitable response might be:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "error": {
    "code": "INVALID_FILTER_VALUE",
    "message": "The price filter must contain a valid number"
  }
}
```

# 🗁 Sorting Validation

Never allow arbitrary client input to become an unrestricted database field expression.

For example, this is unsafe design:

```javascript
const sort = {
  [req.query.sort]: 1
};
```

Instead, define an allowlist:

```javascript
const allowedFields = [
  "name",
  "price",
  "createdAt"
];

const field = req.query.sort;

if (!allowedFields.includes(field)) {
  throw new Error("Unsupported sorting field");
}
```

Also validate:

* Sorting direction.
* Number of sorting fields.
* Duplicate sorting fields.
* Unsupported expressions.
* Fields that are expensive to sort.

# 🗁 Performance Considerations

Filtering and sorting can significantly affect database performance.

Important considerations include:

**Database Indexes**

Indexes can accelerate frequently used filter and sort operations.

Example:

```sql
CREATE INDEX idx_products_category_price
ON products (category, price);
```

**Composite Indexes**

Composite indexes can support queries involving multiple fields.

Index column order matters and should reflect actual query patterns.

**Avoid Unnecessary Fields**

Select only the columns needed by the API.

```sql
SELECT id, name, price
FROM products
WHERE category = 'electronics';
```

**Control Query Complexity**

Restrict expensive filters, excessive conditions, and unbounded searches.

**Analyze Query Plans**

Use database query-planning tools to identify slow operations.

PostgreSQL example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM products
WHERE category = 'electronics'
ORDER BY price DESC;
```

**Use Appropriate Indexes**

Indexes should be based on measured query workloads rather than created for every possible filter.

# 🗁 Security Considerations

Filtering and sorting features can introduce security and resource-exhaustion risks.

Important practices:

* Use parameterized database queries.
* Allowlist filterable fields.
* Allowlist sortable fields.
* Validate comparison operators.
* Limit filter complexity.
* Limit expensive text searches.
* Enforce authorization before returning filtered records.
* Avoid exposing internal or sensitive fields.
* Apply request-size and execution-time limits.
* Monitor unusually expensive queries.

A valid filter does not imply that the requesting user is authorized to access the matching records.

For example, a customer should not be able to retrieve another customer's orders merely by changing a `customerId` query parameter.

# 🗁 Common Filtering and Sorting Anti-Patterns

**Unrestricted Field Filtering**

Allowing clients to filter by every internal database field exposes implementation details and can create expensive queries.

**Unrestricted Sorting**

Allowing arbitrary sort expressions can create security and performance problems.

**Inconsistent Parameter Names**

Using `minPrice` in one endpoint and `priceFrom` in another creates unnecessary complexity.

**Ambiguous Logical Behavior**

Failing to document whether multiple filters use AND or OR leads to unexpected results.

**Unstable Ordering**

Sorting without a deterministic tie-breaker can produce inconsistent collection ordering.

**Client-Side Filtering of Large Collections**

Retrieving thousands of records just to filter them in the browser wastes bandwidth and resources.

**Ignoring Null Values**

Unclear null behavior produces inconsistent results.

**Unbounded Search**

Allowing expensive search operations without appropriate limits can degrade service availability.

# 🗁 API Design Best Practices

1. Use query parameters for collection filtering.
2. Keep filter names consistent across related endpoints.
3. Document supported fields and operators.
4. Define AND and OR behavior explicitly.
5. Validate values and types.
6. Use allowlists for filterable and sortable fields.
7. Support multi-field sorting where useful.
8. Use deterministic sorting with a tie-breaker.
9. Define case-sensitivity and null behavior.
10. Apply filtering before pagination.
11. Use database indexes based on query patterns.
12. Protect queries against injection and excessive complexity.
13. Return consistent validation errors.
14. Monitor expensive filter and sort operations.
15. Keep public API behavior independent of internal database naming.

# 🗁 Example: Complete Product Collection Request

Consider an e-commerce API supporting filtering, sorting, and pagination.

Request:

```http
GET /api/products?category=electronics&price[gte]=50&price[lte]=500&inStock=true&sort=-price,name&page=1&limit=20
```

The request asks for:

* Electronics products.
* Price between 50 and 500.
* Products currently in stock.
* Price descending.
* Name ascending as the secondary sort.
* First page.
* Maximum 20 records.

Conceptual SQL:

```sql
SELECT
    id,
    name,
    category,
    price,
    stock
FROM products
WHERE category = 'electronics'
  AND price >= 50
  AND price <= 500
  AND stock > 0
ORDER BY
    price DESC,
    name ASC,
    id ASC
LIMIT 20
OFFSET 0;
```

Example response:

```json
{
  "data": [
    {
      "id": 42,
      "name": "Mechanical Keyboard",
      "category": "electronics",
      "price": 199.99,
      "stock": 15
    },
    {
      "id": 43,
      "name": "Wireless Mouse",
      "category": "electronics",
      "price": 79.99,
      "stock": 30
    }
  ],
  "meta": {
    "page": 1,
    "limit": 20
  }
}
```

The example illustrates how collection filtering and sorting work together with pagination. A production response should also provide pagination metadata appropriate to its pagination strategy.

# 🗁 Filtering and Sorting Workflow

```mermaid
flowchart TD
    A[Receive Collection Request] --> B[Parse Query Parameters]
    B --> C[Validate Filter Fields and Values]
    C --> D{Filters Valid?}
    D -- No --> E[Return Validation Error]
    D -- Yes --> F[Build Filter Conditions]
    F --> G[Validate Sorting Fields]
    G --> H{Sorting Valid?}
    H -- No --> E
    H -- Yes --> I[Build Deterministic Sort]
    I --> J[Apply Pagination]
    J --> K[Execute Database Query]
    K --> L[Build API Response]
    L --> M[Return Collection]
```

# 🗁 Practical Exercises

**Exercise: Product Filtering API**

Design filters for an online store supporting:

* Category.
* Brand.
* Minimum price.
* Maximum price.
* Stock availability.
* Rating.
* Creation date.

Define query parameters, accepted values, and expected behavior.

**Exercise: Multi-Field Sorting**

Design a customer API that supports:

* Name ascending.
* Registration date descending.
* Customer status ascending.
* Unique identifier as a tie-breaker.

Write the equivalent SQL query.

**Exercise: Build an Express Endpoint**

Implement an endpoint:

```http
GET /api/products
```

Requirements:

* Filter by category.
* Filter by price range.
* Filter by stock availability.
* Sort by price or name.
* Support ascending and descending order.
* Validate all supplied parameters.
* Reject unsupported fields.
* Return consistent errors.

**Exercise: Query Optimization**

Create a database table containing at least 100,000 products.

Compare query performance:

* Without indexes.
* With an index on category.
* With a composite index on category and price.

Use `EXPLAIN ANALYZE` to compare execution plans and query performance.

# 🗁 Summary

Filtering and sorting allow API consumers to retrieve relevant resources in a predictable order.

Filtering determines which resources match specified conditions, while sorting determines the order of those resources.

A well-designed implementation should provide:

* Consistent query parameter conventions.
* Clear comparison and logical operators.
* Predictable sorting behavior.
* Deterministic ordering.
* Strict input validation.
* Efficient database queries.
* Appropriate indexing.
* Protection against expensive and unauthorized queries.

Together with pagination, filtering and sorting form the foundation of efficient collection APIs.
