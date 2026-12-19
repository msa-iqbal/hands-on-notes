# REST API Sorting

Sorting is the process of arranging resources in a specific order based on one or more properties.

A REST API often returns collections containing many records. Clients may need those records ordered by price, name, creation date, popularity, rating, or another property.

For example:

```http
GET /api/products?sortBy=price&order=asc
```

This request asks the API to return products sorted by price in ascending order.

Sorting improves API usability by allowing clients to control the presentation and order of retrieved resources without implementing sorting logic themselves.

# 🗁 Why API Sorting Is Important

Consider an online store with thousands of products.

Different users may want to view products in different orders:

* Lowest price first.
* Highest price first.
* Newest products first.
* Alphabetical order.
* Highest-rated products first.
* Most popular products first.

Without server-side sorting, clients might need to retrieve every product and sort the collection locally.

```javascript
const response = await fetch("/api/products");
const products = await response.json();

const sortedProducts = products.sort(
  (a, b) => a.price - b.price
);
```

This approach becomes inefficient when collections are large.

Server-side sorting allows the database to perform the operation and return records in the requested order.

Benefits include:

* Consistent ordering across clients.
* Reduced client-side processing.
* Better integration with pagination.
* More efficient database operations when suitable indexes exist.
* Flexible resource retrieval.
* Improved user experience.

# 🗁 Sorting Fundamentals

Sorting is commonly controlled through query parameters.

Example:

```http
GET /api/products?sortBy=price&order=asc
```

The parameters are:

| Parameter | Value | Purpose |
| --- | --- | --- |
| `sortBy` | `price` | Selects the property used for sorting |
| `order` | `asc` | Selects ascending order |

The API should define supported fields and sorting directions.

A simple sorting contract might support:

```text
sortBy=name
sortBy=price
sortBy=createdAt
```

And:

```text
order=asc
order=desc
```

# 🗁 Ascending and Descending Order

Sorting generally supports two directions.

**Ascending order**

Ascending order arranges values from lower to higher.

```http
GET /api/products?sortBy=price&order=asc
```

Example:

| Product | Price |
| --- | ---: |
| Notebook | 100 |
| Mouse | 500 |
| Keyboard | 1500 |
| Monitor | 12000 |

For numbers, ascending means smallest to largest.

For strings, it usually means alphabetical order according to the database's collation rules.

For dates, it means oldest to newest.

**Descending order**

Descending order arranges values from higher to lower.

```http
GET /api/products?sortBy=price&order=desc
```

Example:

| Product | Price |
| --- | ---: |
| Monitor | 12000 |
| Keyboard | 1500 |
| Mouse | 500 |
| Notebook | 100 |

For numbers, descending means largest to smallest.

For dates, it means newest to oldest.

# 🗁 Common Sorting Parameters

An API can expose sorting through different parameter conventions.

| Parameter | Example | Purpose |
| --- | --- | --- |
| `sortBy` | `sortBy=price` | Selects the sort field |
| `order` | `order=asc` | Selects the direction |
| `sort` | `sort=-createdAt` | Compact sorting expression |
| `sortOrder` | `sortOrder=desc` | Alternative direction parameter |

A common convention is:

```http
GET /api/products?sortBy=price&order=asc
```

Another convention uses a single parameter:

```http
GET /api/products?sort=price:asc
```

Or:

```http
GET /api/products?sort=-createdAt
```

In the last example, the minus sign indicates descending order.

Choose one convention and use it consistently throughout the API.

# 🗁 Default Sorting

An API should define a default order when the client does not specify sorting parameters.

For example:

```http
GET /api/products
```

The API might return products ordered by their creation date, newest first.

A default sort provides predictable behavior.

```sql
SELECT id, name, price, created_at
FROM products
ORDER BY created_at DESC;
```

Default sorting is particularly important when pagination is involved. Without deterministic ordering, the same page request may return records in an unpredictable order.

# 🗁 Sorting by Multiple Fields

Sometimes one field is not enough to define a stable order.

Consider products with identical prices.

```http
GET /api/products?sortBy=price&order=asc
```

If several products have the same price, their relative order is not guaranteed unless another ordering field is specified.

A better query uses a secondary field:

```sql
SELECT id, name, price
FROM products
ORDER BY price ASC, id ASC;
```

The database first sorts by price and then uses the product ID to break ties.

An API may support multiple sorting fields:

```http
GET /api/products?sort=price:asc,createdAt:desc
```

This represents:

```sql
ORDER BY price ASC, created_at DESC
```

The API must validate every requested field and direction.

# 🗁 Sorting by Different Data Types

Sorting behavior depends on the data type and database comparison rules.

**Numbers**

```http
GET /api/products?sortBy=price&order=asc
```

Numeric values are ordered by their numeric value.

**Strings**

```http
GET /api/users?sortBy=name&order=asc
```

String ordering depends on collation, case sensitivity, and language-specific comparison rules.

**Dates**

```http
GET /api/orders?sortBy=createdAt&order=desc
```

Date sorting commonly places the newest records first.

Store and compare timestamps consistently, preferably using a clearly defined timezone policy.

**Booleans**

```http
GET /api/products?sortBy=inStock&order=desc
```

Boolean ordering depends on database behavior. Some databases represent false and true as `0` and `1`, but public API behavior should not depend on undocumented assumptions.

# 🗁 Sorting in Express

Express exposes sorting parameters through `req.query`.

A basic implementation:

```javascript
import express from "express";

const app = express();

const products = [
  { id: 1, name: "Keyboard", price: 1500 },
  { id: 2, name: "Mouse", price: 500 },
  { id: 3, name: "Monitor", price: 12000 },
];

app.get("/api/products", (req, res) => {
  const sortBy = req.query.sortBy ?? "id";
  const order = req.query.order ?? "asc";

  const allowedFields = [
    "id",
    "name",
    "price",
  ];

  const allowedOrders = [
    "asc",
    "desc",
  ];

  if (
    typeof sortBy !== "string" ||
    !allowedFields.includes(sortBy)
  ) {
    return res.status(400).json({
      message: "Unsupported sorting field",
    });
  }

  if (
    typeof order !== "string" ||
    !allowedOrders.includes(order)
  ) {
    return res.status(400).json({
      message: "Sorting order must be asc or desc",
    });
  }

  const direction = order === "asc" ? 1 : -1;

  const result = [...products].sort((a, b) => {
    const first = a[sortBy];
    const second = b[sortBy];

    if (typeof first === "string") {
      return direction * first.localeCompare(second);
    }

    return direction * (first - second);
  });

  return res.json({
    data: result,
    sorting: {
      sortBy,
      order,
    },
  });
});

app.listen(3000);
```

This example supports the declared string and numeric fields.

It creates a copy of the original array before sorting because JavaScript's `sort()` mutates the array on which it is called.

For production applications, sorting should generally happen in the database rather than in application memory.

# 🗁 Sorting with SQL

SQL provides the `ORDER BY` clause for sorting query results.

**Ascending order**

```sql
SELECT id, name, price
FROM products
ORDER BY price ASC;
```

**Descending order**

```sql
SELECT id, name, price
FROM products
ORDER BY price DESC;
```

**Multiple fields**

```sql
SELECT id, name, price, created_at
FROM products
ORDER BY price ASC, created_at DESC, id ASC;
```

The database applies sorting in the order of the specified expressions.

The first expression has the highest priority. Subsequent expressions break ties.

# 🗁 Safe Dynamic Sorting in SQL

Sorting introduces a specific security concern.

SQL parameters can bind values, but they generally cannot bind identifiers such as table names or column names.

This is unsafe:

```javascript
const sql = `
  SELECT *
  FROM products
  ORDER BY ${req.query.sortBy}
`;
```

A malicious client could attempt to inject SQL syntax through the sorting parameter.

Instead, map public API fields to trusted database column names.

```javascript
const sortFields = {
  name: "name",
  price: "price",
  createdAt: "created_at",
};

const sortDirections = {
  asc: "ASC",
  desc: "DESC",
};

const sortColumn =
  sortFields[req.query.sortBy] ?? "created_at";

const sortDirection =
  sortDirections[req.query.order] ?? "DESC";

const sql = `
  SELECT id, name, price, created_at
  FROM products
  ORDER BY ${sortColumn} ${sortDirection}
`;
```

The interpolated SQL fragments come exclusively from application-controlled allowlists.

The client never supplies the actual SQL identifier or direction directly.

If the API chooses to reject unsupported values instead of applying defaults, validate them and return a `400 Bad Request` response.

# 🗁 Sorting with Multiple Fields in Express

An API may allow several sorting fields.

Example request:

```http
GET /api/products?sort=price:asc,createdAt:desc
```

A parser can convert the sorting expression into structured instructions:

```javascript
function parseSort(value, allowedFields) {
  if (typeof value !== "string") {
    return null;
  }

  const parts = value.split(",");

  if (parts.length > 3) {
    return null;
  }

  const result = [];

  for (const part of parts) {
    const [field, direction] = part.split(":");

    if (!allowedFields.includes(field)) {
      return null;
    }

    if (!["asc", "desc"].includes(direction)) {
      return null;
    }

    result.push({
      field,
      direction,
    });
  }

  return result;
}
```

Usage:

```javascript
const allowedFields = [
  "price",
  "createdAt",
  "name",
];

const sorting = parseSort(
  req.query.sort,
  allowedFields
);

if (!sorting) {
  return res.status(400).json({
    message: "Invalid sorting expression",
  });
}
```

The resulting structure can be mapped to trusted database identifiers before constructing a query.

A production parser should also handle malformed input carefully, including empty expressions, repeated fields, and extra separators.

# 🗁 Sorting in NestJS

NestJS applications can use DTOs to validate sorting parameters.

Define a DTO:

```typescript
import {
  IsIn,
  IsOptional,
} from "class-validator";

export class SortProductsDto {
  @IsOptional()
  @IsIn([
    "name",
    "price",
    "createdAt",
  ])
  sortBy = "createdAt";

  @IsOptional()
  @IsIn([
    "asc",
    "desc",
  ])
  order = "desc";
}
```

Create the controller:

```typescript
import {
  Controller,
  Get,
  Query,
} from "@nestjs/common";

@Controller("products")
export class ProductsController {
  constructor(
    private readonly productsService: ProductsService,
  ) {}

  @Get()
  findAll(@Query() query: SortProductsDto) {
    return this.productsService.findAll(query);
  }
}
```

Apply the sorting in a service:

```typescript
async findAll(query: SortProductsDto) {
  const sortFields = {
    name: "product.name",
    price: "product.price",
    createdAt: "product.createdAt",
  };

  const sortColumn = sortFields[query.sortBy];

  return this.productRepository
    .createQueryBuilder("product")
    .orderBy(sortColumn, query.order.toUpperCase() as "ASC" | "DESC")
    .addOrderBy("product.id", "ASC")
    .getMany();
}
```

The query builder uses a mapping of public field names to trusted entity properties.

The additional ID ordering provides deterministic results when the primary sort field contains duplicate values.

# 🗁 Sorting with Filtering

Sorting and filtering are commonly used together.

Example:

```http
GET /api/products?category=electronics&status=active&sortBy=price&order=asc
```

The request means:

* Retrieve products in the electronics category.
* Include only active products.
* Order matching products by price, lowest first.

Conceptual SQL:

```sql
SELECT id, name, category, price
FROM products
WHERE category = ?
  AND status = ?
ORDER BY price ASC, id ASC;
```

The database first determines which records match the filters and then returns them in the requested order.

# 🗁 Sorting with Pagination

Sorting must be applied before pagination.

Consider:

```http
GET /api/products?sortBy=price&order=asc&page=2&limit=10
```

The intended operation is:

* Retrieve the matching collection.
* Sort the collection by price.
* Skip the first 10 records.
* Return the next 10 records.

Conceptual SQL:

```sql
SELECT id, name, price
FROM products
ORDER BY price ASC, id ASC
LIMIT ? OFFSET ?;
```

Applying pagination without a deterministic ordering can result in inconsistent page contents.

A secondary unique field, such as `id`, helps stabilize the order.

# 🗁 Null Values and Sorting

Some database columns may contain `NULL` values.

For example, products might not have a rating yet.

```sql
SELECT id, name, rating
FROM products
ORDER BY rating DESC;
```

The placement of null values depends on database behavior.

Some databases support explicit null ordering:

```sql
ORDER BY rating DESC NULLS LAST;
```

If the database does not support that syntax, an expression can define the desired order:

```sql
ORDER BY
  CASE WHEN rating IS NULL THEN 1 ELSE 0 END,
  rating DESC,
  id ASC;
```

An API should define how missing values are sorted when this behavior matters to clients.

# 🗁 Sorting and Database Indexes

Sorting large datasets can be expensive when the database cannot use an appropriate index.

Consider:

```sql
SELECT id, name, price
FROM products
ORDER BY price ASC
LIMIT 20;
```

An index on `price` may help the database retrieve records in the required order.

For combined filtering and sorting:

```sql
SELECT id, name, category, price
FROM products
WHERE category = ?
ORDER BY price ASC
LIMIT 20;
```

A composite index on `(category, price)` may be useful, depending on the database engine, query plan, and workload.

Index selection should be based on actual query patterns and execution plans rather than adding an index for every possible sorting field.

# 🗁 Sorting Performance Considerations

Several factors influence sorting performance:

* Number of records.
* Size of the selected result set.
* Sort field data type.
* Index availability.
* Number of sorting fields.
* Filtering conditions.
* Database memory and execution strategy.
* Pagination depth.

Useful optimization techniques include:

* Sorting in the database.
* Using appropriate indexes.
* Selecting only required columns.
* Combining filtering and sorting efficiently.
* Applying pagination with deterministic ordering.
* Restricting supported sorting fields.
* Avoiding unnecessary expensive expressions.
* Inspecting execution plans for slow queries.

Sorting by a calculated expression or an unindexed field may require additional database work.

# 🗁 Sorting API Contract Example

A clear API contract should describe supported fields, directions, and defaults.

Endpoint:

```http
GET /api/products
```

Supported parameters:

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `sortBy` | string | No | `createdAt` | Field used for sorting |
| `order` | string | No | `desc` | Sorting direction |

Supported fields:

```text
name
price
createdAt
```

Supported directions:

```text
asc
desc
```

Example request:

```http
GET /api/products?sortBy=price&order=asc
```

Example response:

```json
{
  "data": [
    {
      "id": 2,
      "name": "Mouse",
      "price": 500
    },
    {
      "id": 1,
      "name": "Keyboard",
      "price": 1500
    }
  ],
  "sorting": {
    "sortBy": "price",
    "order": "asc"
  }
}
```

The API documentation should also explain default ordering, tie-breaking behavior, and how unsupported sorting parameters are handled.

# 🗁 Common Sorting Mistakes

* Accepting arbitrary sorting fields from clients.
* Directly interpolating user input into SQL.
* Forgetting to validate sorting directions.
* Sorting large collections in application memory.
* Using pagination without deterministic ordering.
* Ignoring duplicate sort values.
* Failing to define how null values are ordered.
* Creating unnecessary database indexes.
* Using inconsistent default sorting across endpoints.
* Returning different ordering behavior for the same API contract.
* Allowing too many sorting expressions without controlling query complexity.

# 🗁 Best Practices

* Use clear query parameters such as `sortBy` and `order`.
* Define a predictable default sorting order.
* Support only documented sorting fields.
* Validate sorting directions.
* Map public field names to trusted database identifiers.
* Never interpolate raw client input into SQL.
* Use database sorting for large collections.
* Add a unique tie-breaker for deterministic ordering.
* Define null-value ordering when necessary.
* Combine sorting with filtering and pagination consistently.
* Use indexes based on actual query patterns.
* Document supported fields, directions, and defaults.

# 🗁 Practice Exercises

**Exercise: Basic sorting**

Create a product endpoint that supports:

```http
GET /api/products?sortBy=price&order=asc
```

Return products from lowest to highest price.

**Exercise: Descending sorting**

Extend the endpoint to support:

```http
GET /api/products?sortBy=createdAt&order=desc
```

Return the newest products first.

**Exercise: Sorting validation**

Allow only:

```text
name
price
createdAt
```

Reject unsupported fields and directions.

**Exercise: Multiple sorting fields**

Implement:

```http
GET /api/products?sort=price:asc,createdAt:desc
```

Validate every field and direction.

**Exercise: Database sorting**

Write a SQL query that sorts products by category and price.

Add a unique ID as the final ordering field.

**Exercise: Sorting with pagination**

Create an endpoint supporting:

```http
GET /api/products?sortBy=price&order=asc&page=2&limit=20
```

Ensure sorting happens before pagination.

**Exercise: Null handling**

Create an endpoint that sorts products by rating while placing products without ratings at the end.

**Exercise: Performance analysis**

Compare sorting a large dataset with and without an appropriate index.

Inspect the database execution plan and identify the performance differences.

# 🗁 Key Takeaways

* Sorting arranges API resources according to specified properties.
* Query parameters commonly control sorting fields and directions.
* Ascending order moves from lower to higher values; descending order does the opposite.
* APIs should support only explicitly defined sorting fields and directions.
* SQL uses `ORDER BY` to sort query results.
* Dynamic sorting requires allowlisted database identifiers because SQL parameters generally cannot bind column names.
* Multiple sorting fields help establish a deterministic order.
* Sorting must happen before pagination.
* Database indexes can improve sorting performance.
* A clear API contract should define default sorting, supported fields, directions, and null-value behavior.
