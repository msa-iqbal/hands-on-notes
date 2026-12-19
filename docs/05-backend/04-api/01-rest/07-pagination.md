# REST API Pagination

Pagination is a technique for dividing a large collection of data into smaller, manageable result sets.

Instead of returning thousands of records in a single API response, an API returns a limited number of records at a time.

For example, an online store may contain 50,000 products. Returning every product in one response would increase network usage, response size, database workload, and client-side processing.

With pagination, the client can request a specific portion of the collection:

```http
GET /api/products?page=1&limit=20
```

The API returns the first 20 products.

The client can then request the next page:

```http
GET /api/products?page=2&limit=20
```

Pagination is an important API design technique for improving performance, scalability, and user experience.

# 🗁 Why Pagination Is Important

Without pagination, an endpoint might return an entire collection:

```http
GET /api/products
```

For a small collection, this may be acceptable. For a large collection, it creates several problems:

* Large response payloads consume more bandwidth.
* Database queries may process unnecessary records.
* Clients need more memory to store and process responses.
* Initial page rendering becomes slower.
* Server resources are consumed by data the client may never use.
* Mobile and low-bandwidth clients experience slower responses.

Pagination addresses these problems by limiting how much data is returned per request.

# 🗁 Pagination Terminology

| Term | Description |
| --- | --- |
| Page | A specific portion of a collection |
| Page size | Maximum number of records per page |
| Limit | Maximum number of records requested |
| Offset | Number of records skipped |
| Cursor | A position marker used to continue retrieving records |
| Total | Total number of matching records |
| Total pages | Number of pages available |
| Next page | The page following the current page |
| Previous page | The page preceding the current page |

Two widely used pagination strategies are:

* Offset-based pagination.
* Cursor-based pagination.

Each strategy has different performance characteristics and use cases.

# 🗁 Offset-Based Pagination

Offset-based pagination uses a page number or an offset and a limit.

Example:

```http
GET /api/products?page=2&limit=10
```

The API calculates the offset:

```javascript
const offset = (page - 1) * limit;
```

For page 2 with a limit of 10:

```text
offset = (2 - 1) * 10
offset = 10
```

The database skips the first 10 matching records and returns the next 10.

**SQL example**

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT 10 OFFSET 10;
```

This retrieves 10 records after skipping the first 10.

**Page calculation**

Assume there are 45 products and the page size is 10.

| Page | Offset | Returned records |
| --- | ---: | --- |
| 1 | 0 | 1–10 |
| 2 | 10 | 11–20 |
| 3 | 20 | 21–30 |
| 4 | 30 | 31–40 |
| 5 | 40 | 41–45 |

The total number of pages can be calculated using:

```javascript
const totalPages = Math.ceil(total / limit);
```

For 45 records and a limit of 10:

```text
totalPages = Math.ceil(45 / 10)
totalPages = 5
```

# 🗁 Page Number vs Offset Parameters

Offset pagination can expose either page-based or offset-based parameters.

**Page-based parameters**

```http
GET /api/products?page=3&limit=20
```

The server calculates the offset.

```javascript
const offset = (page - 1) * limit;
```

This approach is intuitive for interfaces with numbered pages.

**Offset-based parameters**

```http
GET /api/products?offset=40&limit=20
```

The client directly specifies how many records should be skipped.

```javascript
const offset = 40;
const limit = 20;
```

This approach is useful when clients already maintain a record position.

Both approaches can use the same database pagination mechanism.

# 🗁 Implementing Offset Pagination in Express

Consider an API that retrieves products from a database.

```javascript
import express from "express";

const app = express();

app.get("/api/products", async (req, res, next) => {
  try {
    const page = Number(req.query.page ?? 1);
    const limit = Number(req.query.limit ?? 20);

    if (!Number.isInteger(page) || page < 1) {
      return res.status(400).json({
        message: "Page must be a positive integer",
      });
    }

    if (
      !Number.isInteger(limit) ||
      limit < 1 ||
      limit > 100
    ) {
      return res.status(400).json({
        message: "Limit must be between 1 and 100",
      });
    }

    const offset = (page - 1) * limit;

    const products = await productRepository.findMany({
      limit,
      offset,
    });

    const total = await productRepository.count();

    const totalPages = Math.ceil(total / limit);

    return res.json({
      data: products,
      pagination: {
        page,
        limit,
        total,
        totalPages,
        hasNextPage: page < totalPages,
        hasPreviousPage: page > 1,
      },
    });
  } catch (error) {
    next(error);
  }
});

app.listen(3000);
```

The `productRepository` represents an application-specific database abstraction. Its implementation depends on the database library being used.

The endpoint performs several operations:

* Reads page and limit from the query string.
* Converts them into numbers.
* Validates their values.
* Calculates the database offset.
* Retrieves the requested records.
* Counts the matching records.
* Calculates pagination metadata.
* Returns the result.

In a real application, the count and record queries should use the same filters and appropriate consistency strategy.

# 🗁 Implementing Offset Pagination with SQL

A typical SQL query uses `LIMIT` and `OFFSET`.

```sql
SELECT id, name, price
FROM products
ORDER BY id ASC
LIMIT ? OFFSET ?;
```

The application supplies the values through parameterized query execution:

```javascript
const [products] = await db.execute(
  `
    SELECT id, name, price
    FROM products
    ORDER BY id ASC
    LIMIT ? OFFSET ?
  `,
  [limit, offset],
);
```

For total records:

```sql
SELECT COUNT(*) AS total
FROM products;
```

For a filtered collection:

```sql
SELECT COUNT(*) AS total
FROM products
WHERE category = ?;
```

The count query must apply the same filtering conditions as the data query. Otherwise, the pagination metadata will not describe the returned collection accurately.

# 🗁 Pagination Response Structure

A consistent response structure helps clients understand the current result set and navigate between pages.

Example:

```json
{
  "data": [
    {
      "id": 1,
      "name": "JavaScript Handbook",
      "price": 300
    },
    {
      "id": 2,
      "name": "Node.js Guide",
      "price": 450
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 45,
    "totalPages": 3,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

Common metadata fields:

| Field | Description |
| --- | --- |
| `page` | Current page number |
| `limit` | Requested page size |
| `total` | Total matching records |
| `totalPages` | Total available pages |
| `hasNextPage` | Whether another page exists |
| `hasPreviousPage` | Whether a previous page exists |

An API does not have to return every field. Choose metadata based on client requirements and the cost of calculating it.

# 🗁 Handling Empty Pages

A client may request a page beyond the available range.

For example:

```http
GET /api/products?page=100&limit=20
```

If only 45 products exist, the API returns an empty collection.

A valid response might be:

```json
{
  "data": [],
  "pagination": {
    "page": 100,
    "limit": 20,
    "total": 45,
    "totalPages": 3,
    "hasNextPage": false,
    "hasPreviousPage": true
  }
}
```

Returning an empty collection is generally reasonable for an out-of-range page because the collection endpoint itself is valid.

The API should document its behavior consistently. Some applications may choose to reject excessively large page values instead.

# 🗁 Cursor-Based Pagination

Cursor-based pagination uses a marker representing a position in an ordered collection.

Instead of asking for page 3, a client asks for records after a particular cursor.

Example:

```http
GET /api/products?limit=20&cursor=eyJpZCI6MjB9
```

The cursor might represent the last record returned by the previous request.

The server uses that position to retrieve the next set of records.

A simplified cursor could encode:

```json
{
  "id": 20
}
```

The actual cursor is often encoded as an opaque string so clients do not need to understand its internal structure.

**SQL example**

Assume products are ordered by their unique IDs:

```sql
SELECT id, name, price
FROM products
WHERE id > ?
ORDER BY id ASC
LIMIT ?;
```

For example:

```javascript
const products = await productRepository.findAfter({
  afterId: 20,
  limit: 20,
});
```

This retrieves records whose IDs are greater than 20.

The example assumes an ascending, unique, stable ID. More complex ordering requires a cursor containing all relevant ordering fields.

# 🗁 Implementing Cursor Pagination

A simplified Express example:

```javascript
import express from "express";

const app = express();

app.get("/api/products", async (req, res, next) => {
  try {
    const limit = Number(req.query.limit ?? 20);
    const cursor = req.query.cursor;

    if (
      !Number.isInteger(limit) ||
      limit < 1 ||
      limit > 100
    ) {
      return res.status(400).json({
        message: "Limit must be between 1 and 100",
      });
    }

    let afterId = 0;

    if (cursor !== undefined) {
      if (typeof cursor !== "string") {
        return res.status(400).json({
          message: "Invalid cursor",
        });
      }

      const decoded = Buffer.from(
        cursor,
        "base64url"
      ).toString("utf8");

      try {
        const parsed = JSON.parse(decoded);

        if (
          !Number.isSafeInteger(parsed.id) ||
          parsed.id < 0
        ) {
          throw new Error("Invalid cursor payload");
        }

        afterId = parsed.id;
      } catch {
        return res.status(400).json({
          message: "Invalid cursor",
        });
      }
    }

    const rows = await productRepository.findAfter({
      afterId,
      limit: limit + 1,
    });

    const hasNextPage = rows.length > limit;
    const data = rows.slice(0, limit);

    const lastItem = data.at(-1);

    const nextCursor =
      hasNextPage && lastItem
        ? Buffer.from(
            JSON.stringify({ id: lastItem.id })
          ).toString("base64url")
        : null;

    return res.json({
      data,
      pagination: {
        limit,
        hasNextPage,
        nextCursor,
      },
    });
  } catch (error) {
    next(error);
  }
});
```

The repository query must use the same ordering as the cursor logic:

```sql
SELECT id, name, price
FROM products
WHERE id > ?
ORDER BY id ASC
LIMIT ?;
```

The implementation fetches one additional record to determine whether another page exists.

The Base64URL encoding makes the cursor convenient to transmit, but it does not encrypt or authenticate the cursor. If cursor contents must be protected against modification or disclosure, use an appropriate signed or encrypted cursor design.

# 🗁 Cursor Pagination with Multiple Sort Fields

Real applications often sort records by a timestamp and a unique identifier.

Consider this ordering:

```sql
ORDER BY created_at DESC, id DESC
```

Multiple records can share the same `created_at` value. Therefore, using only the timestamp as a cursor can skip or duplicate records.

A cursor should contain both values:

```json
{
  "createdAt": "2026-05-20T10:30:00.000Z",
  "id": 120
}
```

The next-page query can use a composite comparison:

```sql
SELECT id, name, created_at
FROM products
WHERE
  created_at < ?
  OR (
    created_at = ?
    AND id < ?
  )
ORDER BY created_at DESC, id DESC
LIMIT ?;
```

This assumes the database supports the relevant comparison behavior and that the values use consistent precision and timezone handling.

The unique ID acts as a tie-breaker and makes the ordering deterministic.

# 🗁 Offset vs Cursor Pagination

Both strategies are useful, but they solve slightly different problems.

| Characteristic | Offset-based | Cursor-based |
| --- | --- | --- |
| Navigation | Page numbers or offsets | Position markers |
| Random page access | Easy | Usually not supported |
| Large datasets | Can become expensive | Often more efficient |
| Concurrent inserts | Can shift page boundaries | Usually more stable |
| Implementation | Simpler | More complex |
| Total count | Commonly provided | Often unnecessary |
| Infinite scrolling | Suitable | Particularly suitable |

**Offset pagination is useful when:**

* Users need numbered pages.
* Collections are relatively small.
* Random access to a particular page matters.
* Total page counts are useful.
* The database can handle the expected offset sizes.

**Cursor pagination is useful when:**

* Collections are very large.
* Users continuously load more records.
* New records may be inserted frequently.
* Consistent traversal is more important than jumping to arbitrary pages.
* The database has suitable indexes for cursor-based queries.

Cursor pagination does not automatically provide a snapshot of the collection. Updates and deletions can still affect traversal unless the application uses an appropriate consistency strategy.

# 🗁 Pagination Performance Optimization

Pagination can become expensive when the database must skip a large number of records.

Consider:

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT 20 OFFSET 100000;
```

The database may need to walk through a large portion of the ordered result before returning the requested records.

Several techniques help improve performance.

**Use indexed ordering columns**

For cursor pagination:

```sql
SELECT *
FROM products
WHERE id > ?
ORDER BY id ASC
LIMIT ?;
```

An index on `id` can make this operation efficient.

**Use deterministic ordering**

Always define a stable order when paginating.

Avoid:

```sql
SELECT *
FROM products
LIMIT 20 OFFSET 20;
```

Without an explicit `ORDER BY`, the database does not guarantee a consistent row order.

Prefer:

```sql
SELECT *
FROM products
ORDER BY id ASC
LIMIT 20 OFFSET 20;
```

**Avoid unnecessary total counts**

`COUNT(*)` can be expensive for large or complex filtered datasets.

If clients only need to know whether another page exists, fetch one extra record instead of calculating the complete total.

**Select only required columns**

Avoid returning large fields when the client does not need them.

```sql
SELECT id, name, price
FROM products
ORDER BY id ASC
LIMIT ?;
```

**Use appropriate indexes**

For a filtered, ordered query, consider a composite index that supports both the filtering conditions and ordering requirements.

Index design should be based on actual query patterns and execution plans.

# 🗁 Pagination with Filtering and Sorting

Pagination is commonly combined with filtering and sorting.

Example request:

```http
GET /api/products?category=books&status=active&sortBy=price&order=asc&page=2&limit=20
```

The API should process these concerns consistently:

* Validate filter values.
* Validate the requested sort field and direction.
* Apply filters before pagination.
* Apply deterministic ordering.
* Calculate the correct offset or cursor.
* Retrieve the requested records.
* Return pagination metadata.

A conceptual SQL query:

```sql
SELECT id, name, category, price
FROM products
WHERE category = ?
  AND status = ?
ORDER BY price ASC, id ASC
LIMIT ? OFFSET ?;
```

The extra `id` ordering provides a deterministic tie-breaker when multiple products have the same price.

The count query should use the same filters:

```sql
SELECT COUNT(*) AS total
FROM products
WHERE category = ?
  AND status = ?;
```

Filtering, sorting, and pagination should be designed as related but distinct API capabilities.

# 🗁 Pagination in NestJS

A query DTO can validate pagination inputs.

```typescript
import { Type } from "class-transformer";
import {
  IsInt,
  IsOptional,
  Max,
  Min,
} from "class-validator";

export class PaginationQueryDto {
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page = 1;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit = 20;
}
```

Create a controller:

```typescript
import { Controller, Get, Query } from "@nestjs/common";
import { PaginationQueryDto } from "./pagination-query.dto";

@Controller("products")
export class ProductsController {
  constructor(
    private readonly productsService: ProductsService,
  ) {}

  @Get()
  findAll(@Query() query: PaginationQueryDto) {
    return this.productsService.findAll(query);
  }
}
```

Implement the service:

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class ProductsService {
  async findAll(query: PaginationQueryDto) {
    const { page, limit } = query;

    const offset = (page - 1) * limit;

    const [data, total] = await Promise.all([
      this.findProducts({
        limit,
        offset,
      }),
      this.countProducts(),
    ]);

    const totalPages = Math.ceil(total / limit);

    return {
      data,
      pagination: {
        page,
        limit,
        total,
        totalPages,
        hasNextPage: page < totalPages,
        hasPreviousPage: page > 1,
      },
    };
  }

  private async findProducts(options: {
    limit: number;
    offset: number;
  }) {
    // Replace with the actual database query.
    return [];
  }

  private async countProducts() {
    // Replace with the actual database count query.
    return 0;
  }
}
```

The example separates HTTP input handling from application logic. In a real implementation, the service methods should use the application's database repository.

The `Promise.all()` approach runs independent operations concurrently. If the application requires the count and records to represent exactly the same database snapshot, use an appropriate transaction and isolation strategy.

# 🗁 Pagination Links

An API can provide navigation links in its response.

Example:

```json
{
  "data": [],
  "links": {
    "self": "/api/products?page=2&limit=20",
    "first": "/api/products?page=1&limit=20",
    "previous": "/api/products?page=1&limit=20",
    "next": "/api/products?page=3&limit=20",
    "last": "/api/products?page=5&limit=20"
  }
}
```

Links make navigation easier for clients because they do not need to construct every URL themselves.

For cursor pagination, links can include the next cursor:

```json
{
  "data": [],
  "links": {
    "next": "/api/products?limit=20&cursor=eyJpZCI6MjB9"
  }
}
```

Only include links that are valid for the current result set.

# 🗁 Pagination Security and Reliability

Pagination inputs must be validated because they influence database workload and response size.

**Enforce maximum limits**

Do not allow unlimited result sizes.

```javascript
const MAX_LIMIT = 100;

const limit = Math.min(
  requestedLimit,
  MAX_LIMIT
);
```

This is useful when the API intentionally clamps oversized requests. Another valid policy is to reject them with a `400 Bad Request` response. Document the chosen behavior.

**Validate page and offset calculations**

Extremely large values can exceed safe integer ranges or database limits.

```javascript
const page = Number(req.query.page ?? 1);
const limit = Number(req.query.limit ?? 20);

if (
  !Number.isSafeInteger(page) ||
  page < 1
) {
  throw new Error("Invalid page");
}

if (
  !Number.isSafeInteger(limit) ||
  limit < 1 ||
  limit > 100
) {
  throw new Error("Invalid limit");
}

const offset = (page - 1) * limit;

if (!Number.isSafeInteger(offset)) {
  throw new Error("Invalid pagination offset");
}
```

In production, return a structured client error rather than exposing internal exception details.

**Validate cursors**

Treat cursor values as untrusted input.

Validate their format, decoded structure, data types, and allowed range. If cursor integrity matters, sign or authenticate the cursor.

**Keep ordering stable**

A deterministic ordering prevents inconsistent traversal caused by records sharing the same sort value.

**Consider concurrent changes**

When records are inserted, deleted, or updated during pagination, offset-based page boundaries may shift.

Cursor pagination generally reduces this problem for forward traversal, but it does not eliminate every consistency issue.

# 🗁 Common Pagination Mistakes

* Returning an entire large collection without limits.
* Allowing unlimited page sizes.
* Forgetting to validate page numbers and offsets.
* Using pagination without deterministic ordering.
* Calculating total pages from an incorrect record count.
* Applying pagination before filtering.
* Using offset pagination for extremely large collections without considering its cost.
* Creating cursors from non-unique sort fields.
* Assuming Base64 encoding makes a cursor secure.
* Returning unnecessary total counts for every request.
* Ignoring concurrent inserts and deletions.
* Failing to document whether out-of-range pages return empty results or errors.

# 🗁 Best Practices

* Choose pagination based on collection size and client navigation requirements.
* Use offset pagination for straightforward page-based interfaces.
* Consider cursor pagination for large datasets and continuous traversal.
* Always use deterministic ordering.
* Add suitable database indexes.
* Validate page, limit, offset, and cursor inputs.
* Enforce a reasonable maximum page size.
* Apply filtering and sorting before pagination.
* Return consistent response metadata.
* Avoid expensive total counts when they are not needed.
* Use composite cursors when sorting by non-unique fields.
* Document pagination behavior in the API contract.
* Test pagination while records are being inserted, updated, and deleted.

# 🗁 Practice Exercises

**Exercise: Basic offset pagination**

Create a `GET /api/products` endpoint that accepts:

```text
?page=1&limit=10
```

Return the requested records and pagination metadata.

**Exercise: Input validation**

Reject requests containing:

```text
?page=0
?page=-1
?page=abc
?limit=1000
?limit=0
```

Use clear validation messages.

**Exercise: Database pagination**

Write SQL queries that retrieve 20 products per page using `LIMIT` and `OFFSET`.

Add an explicit ordering clause and explain why it is necessary.

**Exercise: Filtering with pagination**

Create an endpoint that supports:

```text
?category=books&page=2&limit=10
```

Ensure that the total count includes only matching products.

**Exercise: Cursor pagination**

Implement an endpoint that accepts:

```text
?limit=20&cursor=...
```

Return a `nextCursor` when more records exist.

**Exercise: Composite cursor**

Paginate orders using:

```sql
ORDER BY created_at DESC, id DESC
```

Design a cursor containing both `created_at` and `id`.

**Exercise: Performance comparison**

Compare offset and cursor pagination on a dataset containing one million records.

Inspect database execution plans and compare query performance at early and deep positions.

# 🗁 Key Takeaways

* Pagination divides large collections into smaller result sets.
* Offset pagination uses page numbers or offsets with a limit.
* Cursor pagination uses a position marker to retrieve subsequent records.
* Offset pagination is simple and supports numbered page navigation.
* Cursor pagination is often more efficient for large datasets and continuous traversal.
* Deterministic ordering is essential for reliable pagination.
* Filtering and sorting must be applied before pagination.
* Database indexes can significantly improve pagination performance.
* Page sizes, offsets, and cursors must be validated.
* Pagination metadata and navigation links make APIs easier to consume.
* The correct strategy depends on dataset size, query patterns, consistency requirements, and client experience.
