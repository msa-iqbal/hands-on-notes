# API Pagination

API pagination is the technique of dividing a large collection of records into smaller, manageable groups and returning them across multiple API requests.

Instead of returning thousands or millions of records in a single response, an API provides a limited portion of the collection at a time.

For example:

```http
GET /api/v1/products?page=1&limit=20
```

This request retrieves the first 20 products.

Pagination is especially important for APIs that expose large collections, such as:

* Products.
* Users.
* Orders.
* Transactions.
* Messages.
* Logs.
* Notifications.
* Search results.

A well-designed pagination system improves performance, reduces network overhead, and provides a better experience for API consumers.

# 🗁 What Is API Pagination?

Pagination divides a collection into smaller portions called pages.

For example, consider a collection containing 100 products.

If the API returns 10 products per page, the collection is divided into 10 pages.

| Page | Records |
|---|---|
| 1 | 1–10 |
| 2 | 11–20 |
| 3 | 21–30 |
| 4 | 31–40 |
| 5 | 41–50 |
| 6 | 51–60 |
| 7 | 61–70 |
| 8 | 71–80 |
| 9 | 81–90 |
| 10 | 91–100 |

The consumer requests each page independently.

```mermaid id="p8x7vj"
flowchart TD
    A["Collection: 100 Products"] --> B["Pagination"]
    B --> C["Page 1: Products 1–10"]
    B --> D["Page 2: Products 11–20"]
    B --> E["Page 3: Products 21–30"]
    B --> F["Page 4: Products 31–40"]
    B --> G["Remaining Pages"]
```

# 🗁 Why Pagination Is Important

Returning an entire collection can create significant performance and resource problems.

Pagination addresses these problems.

**Reduced response size**

Smaller responses require less network bandwidth.

**Improved response time**

The API can return a limited number of records instead of loading an entire collection.

**Lower memory consumption**

The server and client can process smaller amounts of data at a time.

**Better user experience**

Applications can display results progressively.

**Database efficiency**

Properly implemented pagination can reduce unnecessary database processing and data transfer.

**Scalability**

Pagination helps APIs handle collections that grow over time.

# 🗁 Pagination Terminology

| Term | Description |
|---|---|
| Page | A portion of a collection |
| Page size | Maximum number of records requested per page |
| Offset | Number of records skipped before returning results |
| Limit | Maximum number of records returned |
| Cursor | A reference used to continue from a particular position |
| Token | An opaque value representing pagination state |
| Total count | Total number of matching records |
| Next page | The page following the current page |
| Previous page | The page preceding the current page |
| Continuation token | A token used to retrieve the next portion of results |

# 🗁 Pagination Strategies

Several pagination strategies are commonly used in APIs:

* Offset-based pagination.
* Page-based pagination.
* Cursor-based pagination.
* Keyset pagination.
* Token-based pagination.

The appropriate strategy depends on collection size, data mutation patterns, database capabilities, and consumer requirements.

# 🗁 Offset-Based Pagination

Offset-based pagination skips a specified number of records and returns the next limited group.

Example:

```http
GET /api/v1/products?offset=0&limit=10
```

This request retrieves the first 10 products.

The next request:

```http
GET /api/v1/products?offset=10&limit=10
```

skips the first 10 records and retrieves the next 10.

The general calculation is:

$$
\text{Offset} = \text{Page Number} \times \text{Page Size}
$$

For a one-based page number:

$$
\text{Offset} = (\text{Page Number} - 1) \times \text{Page Size}
$$

Example:

* Page number: 3
* Page size: 10
* Offset: 20

```http
GET /api/v1/products?offset=20&limit=10
```

**SQL implementation**

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY id
LIMIT 10
OFFSET 20;
```

**Advantages**

* Simple to understand.
* Easy to implement.
* Supports direct page navigation.
* Works with many relational databases.
* Convenient for administrative interfaces.

**Disadvantages**

* Large offsets can become expensive.
* Concurrent insertions and deletions can shift records between pages.
* Deep pagination may require the database to scan or skip many rows.
* Results can be inconsistent without deterministic ordering.

Offset-based pagination is suitable for relatively small or moderately sized collections where direct page navigation is useful.

# 🗁 Page-Based Pagination

Page-based pagination exposes page numbers instead of raw offsets.

Example:

```http
GET /api/v1/products?page=2&limit=20
```

The server calculates the offset internally.

$$
\text{Offset} = (\text{Page} - 1) \times \text{Limit}
$$

For page 2 with a limit of 20:

$$
\text{Offset} = (2 - 1) \times 20 = 20
$$

**SQL implementation**

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY id
LIMIT 20
OFFSET 20;
```

**Example response**

```json
{
  "data": [
    {
      "id": 21,
      "name": "Wireless Mouse",
      "price": 35.00
    },
    {
      "id": 22,
      "name": "USB Keyboard",
      "price": 25.00
    }
  ],
  "pagination": {
    "page": 2,
    "limit": 20,
    "totalItems": 150,
    "totalPages": 8
  }
}
```

Page-based pagination is convenient for applications that display numbered page controls.

# 🗁 Cursor-Based Pagination

Cursor-based pagination uses a reference to a particular position in the collection.

Instead of requesting a specific page number or offset, the client supplies a cursor representing where the next request should continue.

Example:

```http
GET /api/v1/products?limit=10
```

The response may include:

```json
{
  "data": [
    {
      "id": 101,
      "name": "Mechanical Keyboard"
    },
    {
      "id": 102,
      "name": "Wireless Mouse"
    }
  ],
  "pagination": {
    "nextCursor": "eyJpZCI6MTAyfQ"
  }
}
```

The client uses the returned cursor:

```http
GET /api/v1/products?limit=10&cursor=eyJpZCI6MTAyfQ
```

The server uses the cursor to identify the next position.

```mermaid id="q8x5ka"
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database

    C->>A: GET /products?limit=10
    A->>D: Retrieve first 10 records
    D-->>A: Records 1–10
    A-->>C: Data + nextCursor

    C->>A: GET /products?cursor=nextCursor
    A->>D: Continue after cursor
    D-->>A: Records 11–20
    A-->>C: Data + nextCursor
```

**Advantages**

* Efficient for large collections when the cursor maps to an indexed ordering.
* Avoids increasingly large offsets.
* Handles many concurrent insertion scenarios better than offset pagination.
* Well suited to feeds and continuously changing collections.

**Disadvantages**

* Direct navigation to arbitrary page numbers is difficult.
* Cursor generation and validation add complexity.
* Previous-page navigation requires additional design.
* Cursor values can become invalid if their underlying assumptions change.

Cursor-based pagination is commonly used for activity feeds, timelines, and large datasets.

# 🗁 Keyset Pagination

Keyset pagination retrieves records using the values of one or more ordered columns.

It is closely related to cursor-based pagination.

Instead of skipping records, the query asks for records after the last observed key.

Consider a products table ordered by an indexed `id` column.

First request:

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY id ASC
LIMIT 10;
```

Suppose the last returned product has ID `110`.

Next request:

```sql
SELECT
    id,
    name,
    price
FROM products
WHERE id > 110
ORDER BY id ASC
LIMIT 10;
```

The query retrieves the next 10 products after ID `110`.

**Advantages**

* Efficient for sequential traversal.
* Avoids scanning large numbers of skipped records.
* Works well with suitable indexes.
* More stable than offset pagination when new records are inserted before the current position.

**Disadvantages**

* Requires a deterministic ordering.
* Requires careful handling of non-unique sort values.
* Arbitrary page-number navigation is not straightforward.
* Cursor values must preserve the ordering position.

Keyset pagination is particularly useful for large, frequently updated collections.

# 🗁 Composite Keyset Pagination

A single ordering column is not always unique.

For example, many products may have the same creation timestamp.

Consider:

| ID | Name | Created At |
|---|---|---|
| 101 | Product A | 2026-12-01 10:00 |
| 102 | Product B | 2026-12-01 10:00 |
| 103 | Product C | 2026-12-01 10:05 |
| 104 | Product D | 2026-12-01 10:05 |

Ordering only by `created_at` can cause ambiguous cursor positions.

Use a unique tie-breaker:

```sql
SELECT
    id,
    name,
    created_at
FROM products
ORDER BY created_at ASC, id ASC
LIMIT 10;
```

For the next request, suppose the last returned record has:

```text
created_at = 2026-12-01 10:05
id = 104
```

The next query is:

```sql
SELECT
    id,
    name,
    created_at
FROM products
WHERE
    created_at > '2026-12-01 10:05:00'
    OR (
        created_at = '2026-12-01 10:05:00'
        AND id > 104
    )
ORDER BY created_at ASC, id ASC
LIMIT 10;
```

This creates a deterministic ordering based on both columns.

A composite index can support the query:

```sql
CREATE INDEX idx_products_created_id
ON products (created_at, id);
```

# 🗁 Token-Based Pagination

Token-based pagination uses an opaque continuation token to represent pagination state.

The token may encode or reference:

* Last processed record.
* Sort order.
* Applied filters.
* Snapshot information.
* Continuation position.
* Expiration metadata.

Example request:

```http
GET /api/v1/orders?pageToken=eyJvZmZzZXQiOjIwMH0
```

Example response:

```json
{
  "data": [
    {
      "id": 9001,
      "status": "pending"
    }
  ],
  "nextPageToken": "eyJvZmZzZXQiOjIxMH0"
}
```

The next request uses the returned token:

```http
GET /api/v1/orders?pageToken=eyJvZmZzZXQiOjIxMH0
```

The consumer does not need to understand the token's internal representation.

**Advantages**

* Hides implementation details.
* Supports complex pagination state.
* Can combine filtering and sorting information.
* Provides a flexible continuation mechanism.

**Disadvantages**

* Requires token generation and validation.
* Tokens can become invalid or expire.
* More difficult to debug manually.
* Requires careful protection against tampering.

Tokens should be treated as opaque values. If they contain sensitive information, use appropriate encryption or server-side state rather than exposing that information directly.

# 🗁 Pagination Strategy Comparison

| Strategy | Navigation | Large Collections | Implementation Complexity |
|---|---|---|---|
| Offset-based | Offset navigation | Can become expensive at large offsets | Low |
| Page-based | Numbered pages | Same limitations as offset-based | Low |
| Cursor-based | Sequential traversal | Good when backed by efficient ordering | Medium |
| Keyset-based | Sequential traversal | Very good with suitable indexes | Medium |
| Token-based | Continuation navigation | Depends on token implementation | Medium to High |

Choose the strategy based on the access pattern rather than assuming one approach fits every endpoint.

# 🗁 Pagination Parameters

Pagination parameters control which records an API returns.

Common parameters include:

| Parameter | Purpose | Example |
|---|---|---|
| `page` | Requested page number | `page=3` |
| `limit` | Maximum records per page | `limit=20` |
| `offset` | Number of records to skip | `offset=40` |
| `cursor` | Cursor position | `cursor=abc123` |
| `pageToken` | Continuation token | `pageToken=xyz789` |
| `sort` | Ordering field | `sort=createdAt` |
| `direction` | Sort direction | `direction=desc` |

An API should document the accepted parameters and their behavior.

Avoid supporting several competing pagination mechanisms on the same endpoint unless there is a clear requirement.

# 🗁 Page Size and Maximum Limits

The page size determines how many records the API returns in one response.

Example:

```http
GET /api/v1/products?limit=20
```

A well-designed API should define:

* Default page size.
* Maximum page size.
* Minimum allowed page size.
* Behavior when the requested size is invalid.

For example:

```text
Default limit: 20
Maximum limit: 100
Minimum limit: 1
```

If a consumer requests:

```http
GET /api/v1/products?limit=10000
```

The API can reject the request or enforce the documented maximum.

Example validation:

```javascript
function normalizeLimit(value) {
  const defaultLimit = 20;
  const maximumLimit = 100;

  const parsed = Number.parseInt(value, 10);

  if (!Number.isInteger(parsed) || parsed < 1) {
    return defaultLimit;
  }

  return Math.min(parsed, maximumLimit);
}
```

A maximum page size protects the service from unexpectedly large responses.

# 🗁 Pagination Response Structure

A consistent response structure makes pagination easier for consumers.

Example:

```json
{
  "data": [
    {
      "id": 101,
      "name": "Mechanical Keyboard"
    },
    {
      "id": 102,
      "name": "Wireless Mouse"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalItems": 150,
    "totalPages": 8,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

Common response metadata includes:

| Field | Description |
|---|---|
| `page` | Current page |
| `limit` | Requested or effective page size |
| `totalItems` | Total matching records |
| `totalPages` | Total number of pages |
| `hasNextPage` | Whether another page exists |
| `hasPreviousPage` | Whether a previous page exists |
| `nextCursor` | Cursor for the next request |
| `previousCursor` | Cursor for the previous request |

Not every pagination strategy needs every field.

For example, cursor-based pagination may omit total counts because calculating them can be expensive.

# 🗁 Pagination Links

An API can provide navigation links in its response.

Example:

```json
{
  "data": [
    {
      "id": 101,
      "name": "Mechanical Keyboard"
    }
  ],
  "links": {
    "self": "/api/v1/products?page=2&limit=20",
    "first": "/api/v1/products?page=1&limit=20",
    "previous": "/api/v1/products?page=1&limit=20",
    "next": "/api/v1/products?page=3&limit=20",
    "last": "/api/v1/products?page=8&limit=20"
  }
}
```

Links help consumers navigate without constructing every URL manually.

For cursor-based pagination, links can contain continuation cursors instead of page numbers.

# 🗁 Pagination Using HTTP Link Headers

Pagination information can also be communicated through HTTP response headers.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Link: </api/v1/products?page=1>; rel="first",
      </api/v1/products?page=3>; rel="next",
      </api/v1/products?page=8>; rel="last"
```

The `Link` header supports relationships such as:

* `first`
* `previous`
* `next`
* `last`

This approach keeps navigation metadata outside the response body.

An API may use response-body links instead. The important requirement is consistency and clear documentation.

# 🗁 Database-Level Pagination

Pagination should generally be implemented at the database query level rather than retrieving all records and slicing them in application memory.

**Inefficient approach**

```javascript
const products = await db.product.findMany();

const result = products.slice(20, 40);
```

This loads the complete collection before selecting a small portion.

**Better approach**

```javascript
const products = await db.product.findMany({
  skip: 20,
  take: 20,
  orderBy: {
    id: "asc"
  }
});
```

The database retrieves only the requested portion.

The exact syntax depends on the database library or ORM.

# 🗁 SQL Pagination

Relational databases commonly support pagination using `LIMIT` and `OFFSET`.

Example:

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY id ASC
LIMIT 20
OFFSET 40;
```

Some database systems use different syntax.

**PostgreSQL and MySQL**

```sql
SELECT *
FROM products
ORDER BY id
LIMIT 20 OFFSET 40;
```

**SQL Server**

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY id
OFFSET 40 ROWS
FETCH NEXT 20 ROWS ONLY;
```

**Oracle**

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY id
OFFSET 40 ROWS
FETCH NEXT 20 ROWS ONLY;
```

Always use a deterministic `ORDER BY` clause.

Without explicit ordering, the database does not guarantee a consistent sequence of results.

# 🗁 Pagination with MongoDB

MongoDB supports offset-style pagination through `skip()` and `limit()`.

Example:

```javascript
const products = await db
  .collection("products")
  .find({})
  .sort({ _id: 1 })
  .skip(20)
  .limit(10)
  .toArray();
```

For large collections, repeated `skip()` operations can become inefficient.

A keyset-style query can use the last observed `_id`:

```javascript
const products = await db
  .collection("products")
  .find({
    _id: {
      $gt: lastSeenId
    }
  })
  .sort({ _id: 1 })
  .limit(10)
  .toArray();
```

This example assumes that `_id` is the intended ordering key and that the cursor value is valid for the collection.

# 🗁 Pagination in Express.js

A basic Express.js endpoint can implement page-based pagination.

```javascript
import express from "express";

const app = express();

const products = Array.from(
  { length: 100 },
  (_, index) => ({
    id: index + 1,
    name: `Product ${index + 1}`
  })
);

app.get("/api/v1/products", (req, res) => {
  const page = Math.max(
    1,
    Number.parseInt(req.query.page, 10) || 1
  );

  const requestedLimit = Number.parseInt(
    req.query.limit,
    10
  );

  const limit =
    Number.isInteger(requestedLimit) && requestedLimit > 0
      ? Math.min(requestedLimit, 100)
      : 20;

  const offset = (page - 1) * limit;

  const data = products.slice(
    offset,
    offset + limit
  );

  const totalItems = products.length;
  const totalPages = Math.ceil(totalItems / limit);

  res.json({
    data,
    pagination: {
      page,
      limit,
      totalItems,
      totalPages,
      hasNextPage: page < totalPages,
      hasPreviousPage: page > 1
    }
  });
});

app.listen(3000);
```

This is an in-memory demonstration. Production applications should apply pagination at the database level.

# 🗁 Cursor Pagination in Express.js

A simplified cursor-based implementation can use an integer resource identifier.

```javascript
import express from "express";

const app = express();

const products = Array.from(
  { length: 100 },
  (_, index) => ({
    id: index + 1,
    name: `Product ${index + 1}`
  })
);

app.get("/api/v1/products", (req, res) => {
  const requestedLimit = Number.parseInt(
    req.query.limit,
    10
  );

  const limit =
    Number.isInteger(requestedLimit) && requestedLimit > 0
      ? Math.min(requestedLimit, 100)
      : 20;

  const cursor = Number.parseInt(
    req.query.cursor,
    10
  );

  const lastSeenId =
    Number.isInteger(cursor) && cursor > 0
      ? cursor
      : 0;

  const data = products
    .filter(product => product.id > lastSeenId)
    .slice(0, limit);

  const nextCursor =
    data.length === limit
      ? String(data[data.length - 1].id)
      : null;

  res.json({
    data,
    pagination: {
      limit,
      nextCursor,
      hasNextPage: nextCursor !== null
    }
  });
});

app.listen(3000);
```

This example illustrates the cursor concept. A production implementation should query the database directly and use an opaque, validated cursor rather than exposing internal pagination state unnecessarily.

# 🗁 Sorting and Pagination

Pagination requires a predictable ordering of records.

Consider:

```http
GET /api/v1/products?page=2&limit=20&sort=price&direction=asc
```

The API retrieves products ordered by price.

However, multiple products may have the same price.

To create a deterministic order, add a unique tie-breaker:

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY price ASC, id ASC
LIMIT 20
OFFSET 20;
```

For cursor pagination, the cursor should represent all ordering fields needed to continue correctly.

Sorting and pagination should be designed together.

# 🗁 Pagination with Filtering

Filtering determines which records belong to a collection before pagination is applied.

Example:

```http
GET /api/v1/products?category=electronics&page=2&limit=20
```

The logical processing order is:

1. Identify the requested collection.
2. Apply filters.
3. Apply sorting.
4. Apply pagination.
5. Construct the response.

```mermaid id="3fx5t8"
flowchart TD
    A["Product Collection"] --> B["Apply Filters"]
    B --> C["Sort Results"]
    C --> D["Apply Pagination"]
    D --> E["Build API Response"]
```

The total count, when provided, should normally represent the number of records matching the filters rather than the entire unfiltered collection.

# 🗁 Handling Concurrent Data Changes

Collections can change while consumers navigate through pages.

For example:

1. A consumer retrieves page 1.
2. A new record is inserted at the beginning.
3. The consumer requests page 2 using an offset.
4. Some records may appear again or be skipped.

This happens because offset pagination identifies positions rather than stable records.

Cursor and keyset pagination reduce this problem when the ordering keys remain stable.

However, they do not automatically provide a consistent snapshot of the entire collection.

For strict consistency, an API may need:

* Snapshot-based database transactions.
* A stable dataset revision.
* A snapshot identifier.
* Immutable ordering keys.
* Explicit consistency guarantees.

The required consistency model depends on the application.

# 🗁 Pagination Performance Optimization

Pagination can improve performance, but poor implementation can still create expensive queries.

Useful optimization techniques include:

**Index pagination columns**

Create indexes that support the ordering and filtering operations.

```sql
CREATE INDEX idx_products_id
ON products (id);
```

**Use keyset pagination for deep traversal**

Avoid large offsets when clients need to traverse huge datasets sequentially.

**Limit page size**

Prevent clients from requesting unnecessarily large collections.

**Avoid unnecessary total counts**

Exact counts can be expensive on large or heavily filtered datasets.

**Select only required columns**

Avoid returning large fields when consumers do not need them.

```sql
SELECT
    id,
    name,
    price
FROM products
ORDER BY id
LIMIT 20;
```

**Monitor query performance**

Use database query plans and execution metrics to identify expensive pagination queries.

# 🗁 Total Count Considerations

Some APIs return the total number of matching records.

Example:

```json
{
  "data": [],
  "pagination": {
    "totalItems": 1500000,
    "totalPages": 75000
  }
}
```

Calculating exact totals can be expensive, particularly when filters involve complex joins or large datasets.

Alternatives include:

* Omitting total counts.
* Returning approximate counts.
* Providing counts only when requested.
* Returning a `hasNextPage` indicator.
* Calculating totals asynchronously.

Consumers should not assume that every pagination system provides an exact total count.

# 🗁 Pagination Error Handling

Pagination parameters should be validated consistently.

Possible errors include:

* Negative page numbers.
* Zero or negative page sizes.
* Invalid cursor values.
* Expired continuation tokens.
* Unsupported sorting fields.
* Excessively large page sizes.

Example invalid request:

```http
GET /api/v1/products?page=-1&limit=10000
```

Example response:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json
```

```json
{
  "error": {
    "code": "INVALID_PAGINATION_PARAMETERS",
    "message": "The pagination parameters are invalid.",
    "details": [
      {
        "field": "page",
        "message": "Page must be greater than or equal to 1."
      },
      {
        "field": "limit",
        "message": "Limit must not exceed 100."
      }
    ]
  }
}
```

An API may also normalize certain invalid or missing values according to its documented policy.

# 🗁 Pagination Security Considerations

Pagination parameters are user-controlled input and should be validated.

Important considerations include:

* Enforce maximum page sizes.
* Reject malformed cursor tokens.
* Validate sorting fields against an allowlist.
* Prevent expensive unbounded queries.
* Avoid exposing sensitive database identifiers unnecessarily.
* Protect continuation tokens against tampering.
* Apply authorization before returning each page.
* Ensure filters cannot bypass access-control restrictions.

A cursor is not an authorization credential.

Every request must independently enforce access permissions.

# 🗁 Common Pagination Mistakes

| Mistake | Consequence |
|---|---|
| Returning every record | Excessive memory and bandwidth usage |
| No maximum page size | Resource exhaustion |
| Missing `ORDER BY` | Unpredictable result ordering |
| Large offset queries | Poor deep-pagination performance |
| Counting every record unnecessarily | Expensive database operations |
| Exposing internal cursor state | Implementation coupling |
| Incorrect cursor ordering | Duplicate or missing records |
| Ignoring concurrent changes | Inconsistent traversal |
| Applying pagination before filtering | Incorrect results |
| Returning inconsistent metadata | Difficult client integration |
| Not validating pagination parameters | Invalid or expensive queries |

# 🗁 Pagination Best Practices

Follow these principles:

* Use pagination for potentially large collections.
* Define a sensible default page size.
* Enforce a maximum page size.
* Apply pagination at the database level.
* Always use deterministic ordering.
* Use offset or page-based pagination for simple numbered navigation.
* Consider cursor or keyset pagination for large datasets.
* Design cursor values around stable ordering keys.
* Apply filtering and sorting before pagination.
* Return consistent pagination metadata.
* Avoid expensive total-count calculations when unnecessary.
* Validate all pagination parameters.
* Protect and validate continuation tokens.
* Apply authorization to every paginated request.
* Monitor database query performance.
* Document pagination behavior clearly.

# 🗁 Practical Exercises

**Exercise: Design Page-Based Pagination**

Design a product collection endpoint with:

* Default page size of 20.
* Maximum page size of 100.
* Page number support.
* Total item count.
* Total page count.
* Previous and next page indicators.

**Exercise: Implement Offset Pagination**

Write an SQL query that retrieves records 101–150 from an orders table.

Use a deterministic ordering.

**Exercise: Implement Keyset Pagination**

Assume the last retrieved product has:

```text
id = 250
```

Write an SQL query that retrieves the next 20 products using keyset pagination.

**Exercise: Compare Pagination Strategies**

A social media application contains millions of posts and receives new posts continuously.

Evaluate offset, page-based, cursor, and keyset pagination.

Select a suitable strategy and explain why.

**Exercise: Handle Concurrent Changes**

Consider an API that uses offset pagination.

Describe what can happen when records are inserted or deleted between page requests.

Suggest a more stable pagination strategy.

**Exercise: Implement Express.js Pagination**

Create an endpoint:

```http
GET /api/v1/users?page=1&limit=20
```

Return:

* User data.
* Current page.
* Page size.
* Total items.
* Total pages.
* Next-page availability.

# 🗁 Pagination Review Checklist

**API contract**

* [ ] Pagination parameters are documented.
* [ ] Default page size is defined.
* [ ] Maximum page size is enforced.
* [ ] Response metadata is consistent.

**Database implementation**

* [ ] Pagination is performed at the database level.
* [ ] Queries use deterministic ordering.
* [ ] Appropriate indexes support pagination.
* [ ] Deep pagination performance is considered.

**Data consistency**

* [ ] Filtering is applied before pagination.
* [ ] Sorting is deterministic.
* [ ] Concurrent modifications are considered.
* [ ] Cursor behavior is clearly defined.

**Security and reliability**

* [ ] Pagination input is validated.
* [ ] Continuation tokens are protected.
* [ ] Authorization is enforced on every request.
* [ ] Expensive queries are controlled.

# 🗁 Summary

API pagination divides large collections into smaller responses that can be retrieved efficiently.

Important concepts include:

* Offset-based pagination.
* Page-based pagination.
* Cursor-based pagination.
* Keyset pagination.
* Token-based pagination.
* Page size and maximum limits.
* Pagination metadata and navigation links.
* Database-level pagination.
* SQL and MongoDB pagination.
* Filtering and sorting.
* Concurrent data changes.
* Query performance and indexing.
* Pagination validation and security.

The right pagination strategy depends on collection size, ordering requirements, data mutation patterns, database performance, and consumer navigation needs.

For simple collections, page-based or offset-based pagination may be sufficient. For large and frequently changing collections, cursor or keyset pagination is often a better choice.
