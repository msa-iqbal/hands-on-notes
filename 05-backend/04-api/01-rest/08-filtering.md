# REST API Filtering

Filtering is the process of retrieving only the resources that match specific conditions.

A REST API often exposes collections containing many records. Clients rarely need every record. They usually want a subset based on properties such as category, status, price, date, availability, or ownership.

For example:

```http
GET /api/products?category=electronics&status=active
```

This request asks the API to return products that belong to the `electronics` category and have an `active` status.

Filtering improves API usability because clients can retrieve relevant data without downloading an entire collection and filtering it themselves.

# 🗁 Why API Filtering Is Important

Imagine an application that manages 100,000 products.

Without server-side filtering, a client might need to retrieve all products and filter them locally:

```javascript
const response = await fetch("/api/products");
const products = await response.json();

const filteredProducts = products.filter(
  (product) => product.category === "electronics"
);
```

This approach creates unnecessary network traffic and client-side processing.

With server-side filtering:

```http
GET /api/products?category=electronics
```

The server retrieves only matching products.

Benefits include:

* Reduced response payload size.
* Lower network bandwidth consumption.
* Less client-side processing.
* More efficient database queries.
* Better user experience.
* Improved scalability for large collections.
* Consistent filtering behavior across different clients.

# 🗁 Filtering Fundamentals

Filtering is usually implemented through query parameters.

Consider this collection:

```json
[
  {
    "id": 1,
    "name": "Mechanical Keyboard",
    "category": "electronics",
    "price": 2500,
    "status": "active"
  },
  {
    "id": 2,
    "name": "JavaScript Handbook",
    "category": "books",
    "price": 450,
    "status": "active"
  },
  {
    "id": 3,
    "name": "Wireless Mouse",
    "category": "electronics",
    "price": 1200,
    "status": "inactive"
  }
]
```

A category filter:

```http
GET /api/products?category=electronics
```

A status filter:

```http
GET /api/products?status=active
```

Multiple filters:

```http
GET /api/products?category=electronics&status=active
```

The API should define how multiple filters interact. A common convention is that different filter parameters are combined using logical AND.

In that convention, the last request means:

```text
category = electronics
AND
status = active
```

The response contains only products satisfying both conditions.

# 🗁 Common Filtering Patterns

Different applications require different filtering capabilities.

**Exact matching**

Find resources with an exact property value.

```http
GET /api/products?category=books
```

Conceptual SQL:

```sql
SELECT *
FROM products
WHERE category = ?;
```

**Multiple conditions**

Combine multiple filters.

```http
GET /api/products?category=books&status=active
```

Conceptual SQL:

```sql
SELECT *
FROM products
WHERE category = ?
  AND status = ?;
```

**Range filtering**

Retrieve records within a numeric range.

```http
GET /api/products?minPrice=100&maxPrice=1000
```

Conceptual SQL:

```sql
SELECT *
FROM products
WHERE price >= ?
  AND price <= ?;
```

**Date filtering**

Retrieve resources created within a date range.

```http
GET /api/orders?createdAfter=2026-01-01&createdBefore=2026-01-31
```

Conceptual SQL:

```sql
SELECT *
FROM orders
WHERE created_at >= ?
  AND created_at < ?;
```

For date-only boundaries, an exclusive upper bound at the beginning of the following day is often easier to reason about than an inclusive end-of-day timestamp.

**Boolean filtering**

Retrieve resources based on a boolean property.

```http
GET /api/products?inStock=true
```

The API should explicitly accept supported boolean representations rather than relying on JavaScript truthiness.

# 🗁 Designing Filter Parameter Names

Consistent parameter naming makes APIs easier to understand.

Common conventions include:

| Parameter | Example | Meaning |
| --- | --- | --- |
| `category` | `category=books` | Exact category |
| `status` | `status=active` | Exact status |
| `minPrice` | `minPrice=100` | Minimum price |
| `maxPrice` | `maxPrice=1000` | Maximum price |
| `createdAfter` | `createdAfter=2026-01-01` | Lower date boundary |
| `createdBefore` | `createdBefore=2026-02-01` | Upper date boundary |
| `inStock` | `inStock=true` | Availability |
| `search` | `search=keyboard` | Text search |

Choose one naming convention and use it consistently across endpoints.

For example, avoid mixing:

```text
?minPrice=100
?max_price=100
?price-min=100
```

unless there is a deliberate compatibility requirement.

# 🗁 Multiple Values for a Filter

An API may allow clients to filter by several values of the same property.

For example:

```http
GET /api/products?category=books&category=electronics
```

The API might interpret this as:

```text
category = books
OR
category = electronics
```

Another convention is comma-separated values:

```http
GET /api/products?category=books,electronics
```

An API should document its chosen format.

In JavaScript, repeated query parameters can be read with `URLSearchParams.getAll()`:

```javascript
const params = new URLSearchParams(
  "category=books&category=electronics"
);

const categories = params.getAll("category");

console.log(categories);
```

Output:

```javascript
["books", "electronics"]
```

The following example parses a comma-separated list:

```javascript
const categories = "books,electronics"
  .split(",")
  .map((value) => value.trim())
  .filter(Boolean);
```

Do not assume repeated keys, comma-separated values, and bracket notation are interchangeable. Define one convention for each endpoint.

# 🗁 AND and OR Filtering

When multiple filters are provided, the API must define how they are combined.

**AND filtering**

Every condition must match.

```http
GET /api/products?category=electronics&status=active
```

Conceptual SQL:

```sql
SELECT *
FROM products
WHERE category = 'electronics'
  AND status = 'active';
```

**OR filtering**

At least one condition must match.

A possible API convention:

```http
GET /api/products?status=active,pending
```

Conceptual SQL:

```sql
SELECT *
FROM products
WHERE status IN ('active', 'pending');
```

**Combining AND and OR**

Consider:

```http
GET /api/products?category=electronics&status=active,pending
```

This could mean:

```text
category = electronics
AND
(status = active OR status = pending)
```

The equivalent SQL:

```sql
SELECT *
FROM products
WHERE category = ?
  AND status IN (?, ?);
```

Explicitly document the grouping behavior. Ambiguous filter semantics make APIs difficult to use correctly.

# 🗁 Filtering with Comparison Operators

Some APIs support comparison operators.

For example:

```http
GET /api/products?price[gte]=100&price[lte]=1000
```

This can represent:

```text
price >= 100
AND
price <= 1000
```

Common comparison operators include:

| Operator | Meaning | Example |
| --- | --- | --- |
| `eq` | Equal | `price[eq]=500` |
| `ne` | Not equal | `status[ne]=inactive` |
| `gt` | Greater than | `price[gt]=100` |
| `gte` | Greater than or equal | `price[gte]=100` |
| `lt` | Less than | `price[lt]=1000` |
| `lte` | Less than or equal | `price[lte]=1000` |
| `in` | Matches one of several values | `status[in]=active,pending` |

Another possible convention uses explicit parameter names:

```http
GET /api/products?priceGte=100&priceLte=1000
```

Both approaches can work. The important thing is to keep the contract consistent and avoid accepting arbitrary database operators from clients.

# 🗁 Filtering in Express

Express exposes parsed query parameters through `req.query`.

Consider a simple product collection:

```javascript
const products = [
  {
    id: 1,
    name: "Mechanical Keyboard",
    category: "electronics",
    price: 2500,
    status: "active",
  },
  {
    id: 2,
    name: "JavaScript Handbook",
    category: "books",
    price: 450,
    status: "active",
  },
  {
    id: 3,
    name: "Wireless Mouse",
    category: "electronics",
    price: 1200,
    status: "inactive",
  },
];
```

Create an endpoint:

```javascript
import express from "express";

const app = express();

app.get("/api/products", (req, res) => {
  const { category, status } = req.query;

  let result = products;

  if (category !== undefined) {
    if (typeof category !== "string") {
      return res.status(400).json({
        message: "Category must be a single value",
      });
    }

    result = result.filter(
      (product) => product.category === category
    );
  }

  if (status !== undefined) {
    if (typeof status !== "string") {
      return res.status(400).json({
        message: "Status must be a single value",
      });
    }

    result = result.filter(
      (product) => product.status === status
    );
  }

  return res.json({
    data: result,
  });
});

app.listen(3000);
```

Request:

```http
GET /api/products?category=electronics&status=active
```

Response:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Mechanical Keyboard",
      "category": "electronics",
      "price": 2500,
      "status": "active"
    }
  ]
}
```

This example uses an in-memory collection. In a production application, filtering should generally be performed by the database rather than loading the entire collection into application memory.

# 🗁 Filtering with Range Conditions in Express

The next example adds minimum and maximum price filters.

```javascript
app.get("/api/products", (req, res) => {
  const { minPrice, maxPrice } = req.query;

  let minimum;
  let maximum;

  if (minPrice !== undefined) {
    minimum = Number(minPrice);

    if (!Number.isFinite(minimum) || minimum < 0) {
      return res.status(400).json({
        message: "Invalid minimum price",
      });
    }
  }

  if (maxPrice !== undefined) {
    maximum = Number(maxPrice);

    if (!Number.isFinite(maximum) || maximum < 0) {
      return res.status(400).json({
        message: "Invalid maximum price",
      });
    }
  }

  if (
    minimum !== undefined &&
    maximum !== undefined &&
    minimum > maximum
  ) {
    return res.status(400).json({
      message: "Minimum price cannot exceed maximum price",
    });
  }

  let result = products;

  if (minimum !== undefined) {
    result = result.filter(
      (product) => product.price >= minimum
    );
  }

  if (maximum !== undefined) {
    result = result.filter(
      (product) => product.price <= maximum
    );
  }

  return res.json({
    data: result,
  });
});
```

This endpoint validates the supplied values before using them.

For monetary values, production systems should also define a consistent precision and currency representation. Integer minor units, such as cents or paisa, are often preferable to floating-point arithmetic.

# 🗁 Filtering with a Database

For large collections, filtering should happen at the database level.

A parameterized query:

```javascript
const [rows] = await db.execute(
  `
    SELECT id, name, category, price, status
    FROM products
    WHERE category = ?
      AND status = ?
      AND price >= ?
      AND price <= ?
  `,
  [category, status, minPrice, maxPrice],
);
```

This example assumes all four filters are required.

For optional filters, construct the SQL conditions dynamically using trusted SQL fragments while keeping every user-supplied value parameterized.

```javascript
const conditions = [];
const values = [];

if (category !== undefined) {
  conditions.push("category = ?");
  values.push(category);
}

if (status !== undefined) {
  conditions.push("status = ?");
  values.push(status);
}

if (minPrice !== undefined) {
  conditions.push("price >= ?");
  values.push(minPrice);
}

if (maxPrice !== undefined) {
  conditions.push("price <= ?");
  values.push(maxPrice);
}

const whereClause = conditions.length
  ? `WHERE ${conditions.join(" AND ")}`
  : "";

const sql = `
  SELECT id, name, category, price, status
  FROM products
  ${whereClause}
  ORDER BY id ASC
`;

const [rows] = await db.execute(sql, values);
```

The SQL fragments are defined by the application. Only values are supplied by the client.

This pattern supports optional filters without concatenating untrusted values into SQL.

# 🗁 Filtering with NestJS DTOs

NestJS applications can define filter parameters using DTOs and validation decorators.

```typescript
import { Type } from "class-transformer";
import {
  IsEnum,
  IsNumber,
  IsOptional,
  IsString,
  Max,
  Min,
} from "class-validator";

export enum ProductStatus {
  ACTIVE = "active",
  INACTIVE = "inactive",
}

export class FilterProductsDto {
  @IsOptional()
  @IsString()
  category?: string;

  @IsOptional()
  @IsEnum(ProductStatus)
  status?: ProductStatus;

  @IsOptional()
  @Type(() => Number)
  @IsNumber()
  @Min(0)
  @Max(1000000)
  minPrice?: number;

  @IsOptional()
  @Type(() => Number)
  @IsNumber()
  @Min(0)
  @Max(1000000)
  maxPrice?: number;
}
```

Use the DTO in a controller:

```typescript
import { Controller, Get, Query } from "@nestjs/common";

@Controller("products")
export class ProductsController {
  constructor(
    private readonly productsService: ProductsService,
  ) {}

  @Get()
  findAll(@Query() filters: FilterProductsDto) {
    return this.productsService.findAll(filters);
  }
}
```

Configure validation globally:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true,
  }),
);
```

The service should apply the validated filters to a database query.

For example, with a query builder:

```typescript
async findAll(filters: FilterProductsDto) {
  const query = this.productRepository
    .createQueryBuilder("product");

  if (filters.category) {
    query.andWhere(
      "product.category = :category",
      {
        category: filters.category,
      },
    );
  }

  if (filters.status) {
    query.andWhere(
      "product.status = :status",
      {
        status: filters.status,
      },
    );
  }

  if (filters.minPrice !== undefined) {
    query.andWhere(
      "product.price >= :minPrice",
      {
        minPrice: filters.minPrice,
      },
    );
  }

  if (filters.maxPrice !== undefined) {
    query.andWhere(
      "product.price <= :maxPrice",
      {
        maxPrice: filters.maxPrice,
      },
    );
  }

  return query.getMany();
}
```

The example uses TypeORM-style query-builder syntax. Other database libraries provide their own equivalent APIs.

Notice the use of named parameters rather than inserting client values directly into SQL expressions.

# 🗁 Filtering Nested and Related Resources

Sometimes filtering depends on related resources.

Consider an API with users and orders.

A client might request:

```http
GET /api/orders?userId=42&status=completed
```

This means:

```text
user_id = 42
AND
status = completed
```

For more complex relationships, an API may expose filters such as:

```http
GET /api/orders?customer.country=BD
```

or:

```http
GET /api/orders?customerId=42
```

The simpler parameter is often easier to document and validate.

Avoid exposing unrestricted database relationship paths as public query parameters. Define supported filters explicitly.

# 🗁 Filtering and Search Are Different

Filtering and searching are related but distinct operations.

**Filtering**

Filtering selects resources based on structured conditions.

```http
GET /api/products?category=electronics&status=active
```

**Searching**

Searching finds resources using text or a search expression.

```http
GET /api/products?search=mechanical%20keyboard
```

A search may match several fields, such as product name, description, or tags.

An API can support both:

```http
GET /api/products?search=keyboard&category=electronics
```

This might mean:

```text
Search matches keyboard
AND
category = electronics
```

Define how search and structured filters interact.

# 🗁 Filtering and Pagination

Filtering is normally applied before pagination.

Consider:

```http
GET /api/products?category=books&page=2&limit=20
```

The correct processing sequence is:

* Apply the category filter.
* Determine the matching collection.
* Apply deterministic ordering.
* Calculate pagination.
* Retrieve the requested page.
* Return pagination metadata.

Conceptual SQL:

```sql
SELECT id, name, category, price
FROM products
WHERE category = ?
ORDER BY id ASC
LIMIT ? OFFSET ?;
```

The total count must use the same filtering condition:

```sql
SELECT COUNT(*) AS total
FROM products
WHERE category = ?;
```

Otherwise, the pagination metadata will describe a different collection from the one being returned.

# 🗁 Filtering Security

Filter parameters are untrusted client input. They should never be treated as trusted database instructions.

**Validate supported fields**

Only allow filters explicitly supported by the API.

For example:

```javascript
const allowedFilters = [
  "category",
  "status",
  "minPrice",
  "maxPrice",
];

for (const key of Object.keys(req.query)) {
  if (!allowedFilters.includes(key)) {
    return res.status(400).json({
      message: `Unsupported filter: ${key}`,
    });
  }
}
```

This is a strict unknown-parameter policy. Some APIs may intentionally ignore unknown parameters instead, but the behavior should be documented.

**Validate values**

Check:

* Data types.
* Numeric ranges.
* Allowed enum values.
* String lengths.
* Date formats.
* Array sizes.
* Number of supplied filters.

**Prevent SQL injection**

Never interpolate raw filter values into SQL.

Unsafe:

```javascript
const sql = `
  SELECT *
  FROM products
  WHERE category = '${req.query.category}'
`;
```

Safe:

```javascript
const sql = `
  SELECT *
  FROM products
  WHERE category = ?
`;

const [rows] = await db.execute(sql, [
  req.query.category,
]);
```

**Restrict expensive filters**

Some filters can create expensive database queries.

For example:

* Searching large text columns without appropriate indexing.
* Filtering on unindexed fields in large tables.
* Applying expensive wildcard searches.
* Combining many optional conditions.
* Filtering across complex relationships.

Use database indexes, query limits, execution-time controls, and monitoring to keep these operations manageable.

**Apply authorization constraints**

A filter must never allow clients to access resources they are not authorized to see.

For example, an authenticated user requesting:

```http
GET /api/orders?userId=100
```

must not automatically gain access to another user's orders.

The application should enforce ownership or access-control conditions independently of client-supplied filters.

# 🗁 Common Filtering Mistakes

* Returning every record and filtering only in the client.
* Using inconsistent filter parameter names.
* Failing to document AND and OR behavior.
* Treating all query values as strings without conversion.
* Accepting arbitrary filter fields.
* Building SQL through string concatenation.
* Forgetting to apply filters to pagination count queries.
* Allowing expensive filters without performance controls.
* Exposing unrestricted relationship fields.
* Assuming filtering provides authorization.
* Failing to define how repeated parameters are interpreted.
* Using ambiguous date boundaries and timezone assumptions.

# 🗁 Best Practices

* Use query parameters for collection filtering.
* Choose clear and consistent parameter names.
* Document every supported filter.
* Define how multiple conditions are combined.
* Use explicit conventions for arrays and comparison operators.
* Validate all filter values at the API boundary.
* Apply filters in the database for large collections.
* Use parameterized queries or safe query builders.
* Allowlist dynamic fields and operators.
* Apply authorization independently of filtering.
* Combine filtering with pagination and deterministic sorting.
* Monitor expensive queries and optimize relevant indexes.
* Keep filter behavior consistent across related endpoints.

# 🗁 Practice Exercises

**Exercise: Exact matching**

Create a product endpoint that supports:

```http
GET /api/products?category=books
```

Return only products belonging to the requested category.

**Exercise: Multiple filters**

Support:

```http
GET /api/products?category=electronics&status=active
```

Combine the conditions using AND.

**Exercise: Range filtering**

Support:

```http
GET /api/products?minPrice=100&maxPrice=1000
```

Validate both values and reject a minimum price greater than the maximum price.

**Exercise: Multiple values**

Support:

```http
GET /api/products?status=active,pending
```

Return products matching either status.

**Exercise: Date filtering**

Create an orders endpoint that supports:

```http
GET /api/orders?createdAfter=2026-01-01&createdBefore=2026-02-01
```

Define the date format, timezone behavior, and boundary semantics.

**Exercise: NestJS filter DTO**

Create a DTO with:

* Optional category.
* Optional status enum.
* Optional minimum price.
* Optional maximum price.
* Appropriate transformation and validation.

**Exercise: Database optimization**

Create a filtered query involving category, status, and price.

Inspect the execution plan and determine which indexes improve performance.

**Exercise: Authorization-aware filtering**

Build an orders endpoint where regular users can retrieve only their own orders, even if they attempt to supply another user's ID.

# 🗁 Key Takeaways

* Filtering retrieves only resources that satisfy specified conditions.
* Query parameters are the common mechanism for expressing collection filters.
* Filters can support exact matches, ranges, dates, booleans, and multiple values.
* Multiple conditions should have clearly documented AND and OR semantics.
* Filtering should generally happen in the database for large datasets.
* Express uses `req.query`, while NestJS can use DTOs and validation pipes.
* Filter inputs must be validated and safely passed to database queries.
* Dynamic filter fields and operators should be restricted through allowlists.
* Filtering must not replace authentication or authorization.
* Apply filtering before sorting and pagination, and use consistent conditions when calculating pagination totals.
