# REST API Query Parameters

Query parameters allow clients to pass optional information to an API through the URL. They are commonly used for filtering, searching, pagination, sorting, field selection, and controlling how resources are retrieved.

For example:

```http
GET /api/products?category=electronics&minPrice=100&maxPrice=1000
```

The endpoint identifies the resource collection (`products`), while the query parameters describe which products the client wants to retrieve.

Query parameters are an important part of REST API design because they make endpoints flexible without requiring a separate route for every possible combination of client requirements.

# 🗁 What Are Query Parameters?

Query parameters are key-value pairs included in the query string portion of a URL.

A query string begins with `?`. Multiple parameters are separated by `&`.

```text
https://api.example.com/products?category=books&limit=20&page=2
```

The query string is:

```text
?category=books&limit=20&page=2
```

It contains three parameters:

| Parameter | Value |
| --- | --- |
| `category` | `books` |
| `limit` | `20` |
| `page` | `2` |

A query parameter generally has this structure:

```text
?key=value
```

Multiple parameters:

```text
?key1=value1&key2=value2&key3=value3
```

Query parameters are optional unless an API contract explicitly requires them.

# 🗁 Anatomy of a URL

Consider this URL:

```text
https://api.example.com/v1/products/42?include=reviews&locale=en
```

Its components are:

| Component | Value | Purpose |
| --- | --- | --- |
| Scheme | `https` | Communication protocol |
| Host | `api.example.com` | API server |
| Path | `/v1/products/42` | Identifies the resource |
| Query string | `?include=reviews&locale=en` | Supplies additional request options |

The fragment identifier, when present, follows `#`:

```text
https://example.com/products/42?include=reviews#details
```

Fragments are normally handled by clients and are not sent to the server in an HTTP request.

# 🗁 Query Parameters vs Path Parameters vs Request Body

These mechanisms serve different purposes.

**Path parameters**

Path parameters identify a particular resource or a position within a resource hierarchy.

```http
GET /api/users/42
GET /api/users/42/orders/100
```

Here, `42` identifies a user and `100` identifies an order.

**Query parameters**

Query parameters modify how a resource collection or individual resource is retrieved.

```http
GET /api/users?status=active
GET /api/products?sortBy=price&order=asc
```

They commonly represent optional filters and retrieval preferences.

**Request body**

A request body carries structured data, particularly when creating or updating resources.

```http
POST /api/users
Content-Type: application/json

{
  "name": "Alice",
  "email": "alice@example.com"
}
```

A practical comparison:

| Mechanism | Primary purpose | Example |
| --- | --- | --- |
| Path parameter | Identify a resource | `/users/42` |
| Query parameter | Filter or customize retrieval | `/users?status=active` |
| Request body | Submit structured data | `POST /users` with JSON |

A useful design principle is to use path parameters for resource identity, query parameters for retrieval options, and request bodies for submitted representations.

# 🗁 Query String Encoding

URLs have reserved characters with special meanings.

For example:

* `?` begins the query string.
* `&` separates parameters.
* `=` separates a key from its value.
* `#` begins a fragment identifier.
* `+` may represent a space when using form-style query encoding.

When a value contains reserved characters, it must be encoded correctly.

Consider a search query:

```text
search=Node.js & Express
```

The ampersand could be interpreted as the beginning of another parameter if it is not encoded.

A properly encoded URL is:

```text
/api/search?q=Node.js%20%26%20Express
```

Common encoded characters:

| Character | Encoded representation |
| --- | --- |
| Space | `%20` |
| `&` | `%26` |
| `=` | `%3D` |
| `?` | `%3F` |
| `#` | `%23` |
| `+` | `%2B` |
| `/` | `%2F` |

In JavaScript, use `URLSearchParams` to construct and parse query strings safely.

```javascript
const params = new URLSearchParams({
  search: "Node.js & Express",
  page: "2",
});

const queryString = params.toString();

console.log(queryString);
```

Output:

```text
search=Node.js+%26+Express&page=2
```

The `+` represents a space in this form-style query encoding.

To parse a query string:

```javascript
const params = new URLSearchParams(
  "search=Node.js+%26+Express&page=2"
);

console.log(params.get("search"));
console.log(params.get("page"));
```

Output:

```text
Node.js & Express
2
```

Use `encodeURIComponent()` when encoding an individual component:

```javascript
const search = "Node.js & Express";

const url = `/api/search?q=${encodeURIComponent(search)}`;

console.log(url);
```

Avoid manually concatenating unencoded user input into URLs.

# 🗁 Repeated Query Parameters and Arrays

An API may accept multiple values for the same parameter.

For example:

```http
GET /api/products?category=books&category=electronics
```

There are several conventions for representing arrays in query strings.

**Repeated keys**

```text
?category=books&category=electronics
```

**Comma-separated values**

```text
?category=books,electronics
```

**Bracket notation**

```text
?category[]=books&category[]=electronics
```

All three formats can represent arrays, but they are not interchangeable automatically. The API should document which format it accepts.

Using `URLSearchParams`:

```javascript
const params = new URLSearchParams();

params.append("category", "books");
params.append("category", "electronics");

console.log(params.toString());
```

Output:

```text
category=books&category=electronics
```

Retrieve all values:

```javascript
console.log(params.getAll("category"));
```

Output:

```javascript
["books", "electronics"]
```

# 🗁 Reading Query Parameters in Node.js

The built-in Node.js `URL` API provides a convenient way to parse query parameters.

```javascript
const url = new URL(
  "https://api.example.com/products?category=books&page=2"
);

const category = url.searchParams.get("category");
const page = url.searchParams.get("page");

console.log(category);
console.log(page);
```

Output:

```text
books
2
```

For a Node.js HTTP server:

```javascript
import http from "node:http";

const server = http.createServer((req, res) => {
  const url = new URL(req.url, "http://localhost");

  const search = url.searchParams.get("search");
  const page = url.searchParams.get("page") ?? "1";

  res.writeHead(200, {
    "Content-Type": "application/json",
  });

  res.end(
    JSON.stringify({
      search,
      page,
    })
  );
});

server.listen(3000);
```

The `URL` constructor parses the request URL, and `searchParams` provides access to individual query values.

# 🗁 Reading Query Parameters in Express

Express exposes parsed query parameters through `req.query`.

```javascript
import express from "express";

const app = express();

app.get("/api/products", (req, res) => {
  const category = req.query.category;
  const page = req.query.page;

  res.json({
    category,
    page,
  });
});

app.listen(3000);
```

Request:

```http
GET /api/products?category=books&page=2
```

Example response:

```json
{
  "category": "books",
  "page": "2"
}
```

Query values are not automatically converted into numbers or booleans. They should be treated as untrusted input and validated before use.

Also, `req.query` is parser-dependent and may contain arrays or nested objects, depending on the query parser configuration and incoming URL. Do not assume every value is a simple string.

**Using destructuring**

```javascript
app.get("/api/products", (req, res) => {
  const {
    category,
    search,
    page,
    limit,
  } = req.query;

  res.json({
    category,
    search,
    page,
    limit,
  });
});
```

Destructuring improves readability, but it does not perform validation or type conversion.

# 🗁 Reading Query Parameters in NestJS

NestJS provides the `@Query()` decorator for accessing query parameters.

**Read all query parameters**

```typescript
import { Controller, Get, Query } from "@nestjs/common";

@Controller("products")
export class ProductsController {
  @Get()
  findAll(@Query() query: Record<string, unknown>) {
    return {
      query,
    };
  }
}
```

Request:

```http
GET /products?category=books&page=2
```

**Read a specific query parameter**

```typescript
@Get()
findAll(
  @Query("category") category: string,
  @Query("page") page: string,
) {
  return {
    category,
    page,
  };
}
```

**Use a query DTO**

For more complex endpoints, define a Data Transfer Object (DTO).

```typescript
import { IsOptional, IsString } from "class-validator";

export class FindProductsQueryDto {
  @IsOptional()
  @IsString()
  category?: string;

  @IsOptional()
  @IsString()
  search?: string;
}
```

Use the DTO in a controller:

```typescript
@Get()
findAll(@Query() query: FindProductsQueryDto) {
  return this.productsService.findAll(query);
}
```

For runtime validation, configure a `ValidationPipe`:

```typescript
import { ValidationPipe } from "@nestjs/common";

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true,
  }),
);
```

`whitelist` removes properties that do not have validation decorators. `transform` enables transformation based on declared DTO metadata and supported transformation behavior.

For reliable numeric, boolean, and other type conversions, use explicit transformation decorators such as `@Type()` from `class-transformer`, or a suitable parsing pipe.

# 🗁 Optional Query Parameters and Defaults

Query parameters are often optional.

For example:

```http
GET /api/products
GET /api/products?category=books
GET /api/products?category=books&page=2
```

An API should define sensible defaults for optional parameters.

Example:

```javascript
app.get("/api/products", (req, res) => {
  const category = req.query.category ?? "all";
  const page = Number(req.query.page ?? 1);
  const limit = Number(req.query.limit ?? 20);

  res.json({
    category,
    page,
    limit,
  });
});
```

The nullish coalescing operator (`??`) applies the default only when the value is `null` or `undefined`.

This differs from logical OR (`||`), which also replaces values such as `0` and an empty string.

However, defaults should be applied after determining whether the supplied value is valid. A malformed value such as `page=abc` must not silently become an acceptable pagination value.

# 🗁 Type Conversion and Validation

HTTP query parameters are textual representations. Even when a value represents a number or boolean, it arrives through the query string as text.

For example:

```http
GET /api/products?page=2&active=true
```

The raw values are:

```javascript
{
  page: "2",
  active: "true"
}
```

They need explicit conversion and validation.

**Converting numbers**

```javascript
const page = Number(req.query.page ?? 1);

if (!Number.isInteger(page) || page < 1) {
  return res.status(400).json({
    message: "Page must be a positive integer",
  });
}
```

Use `Number.isInteger()` when the API requires a whole number.

**Converting booleans**

Avoid this:

```javascript
const active = Boolean(req.query.active);
```

The string `"false"` is truthy in JavaScript, so this produces an incorrect result.

Use explicit parsing:

```javascript
function parseBoolean(value) {
  if (value === "true") return true;
  if (value === "false") return false;

  return undefined;
}
```

Then validate the result:

```javascript
const active = parseBoolean(req.query.active);

if (active === undefined && req.query.active !== undefined) {
  return res.status(400).json({
    message: "Active must be true or false",
  });
}
```

**Validating enumerated values**

Suppose an API supports these statuses:

```javascript
const allowedStatuses = [
  "pending",
  "active",
  "completed",
];
```

Validate incoming values against the allowlist:

```javascript
const status = req.query.status;

if (
  status !== undefined &&
  !allowedStatuses.includes(status)
) {
  return res.status(400).json({
    message: "Invalid status",
  });
}
```

**Validating dates**

A date parameter should have a documented format.

For example:

```http
GET /api/orders?from=2026-01-01&to=2026-01-31
```

A simple format check:

```javascript
function isValidDate(value) {
  if (typeof value !== "string") {
    return false;
  }

  if (!/^\d{4}-\d{2}-\d{2}$/.test(value)) {
    return false;
  }

  const date = new Date(`${value}T00:00:00.000Z`);

  return (
    !Number.isNaN(date.getTime()) &&
    date.toISOString().slice(0, 10) === value
  );
}
```

This checks both the expected format and whether the date represents a real calendar date.

For production APIs, use a consistent date and timezone policy. A date-only value and a timestamp representing a specific instant are different concepts.

# 🗁 Query Parameters for Filtering

Filtering allows clients to retrieve only resources matching specified conditions.

Example:

```http
GET /api/products?category=books&status=active
```

A possible API contract:

```json
{
  "data": [
    {
      "id": 1,
      "name": "JavaScript Handbook",
      "category": "books",
      "status": "active"
    }
  ]
}
```

Common filtering parameters include:

| Parameter | Example | Purpose |
| --- | --- | --- |
| `category` | `category=books` | Filter by category |
| `status` | `status=active` | Filter by status |
| `minPrice` | `minPrice=100` | Minimum price |
| `maxPrice` | `maxPrice=500` | Maximum price |
| `createdAfter` | `createdAfter=2026-01-01` | Filter by date |

Filtering is covered in more detail in the dedicated REST filtering document.

# 🗁 Query Parameters for Searching

Search parameters allow clients to find resources using text or other search criteria.

```http
GET /api/products?search=mechanical%20keyboard
```

An API may support additional search controls:

```http
GET /api/products?search=keyboard&searchIn=name,description
```

The API should define:

* Which fields are searchable.
* Whether matching is case-sensitive.
* Whether partial matches are supported.
* Whether multiple search terms use AND or OR logic.
* How empty search values are handled.

Search input should be validated and passed safely to the underlying search engine or database.

# 🗁 Query Parameters for Field Selection

Field selection allows clients to request only the fields they need.

Example:

```http
GET /api/users?fields=id,name,email
```

A possible response:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Alice",
      "email": "alice@example.com"
    }
  ]
}
```

Field selection can reduce response size and unnecessary data transfer.

However, requested fields must be checked against an allowlist. Never allow clients to select internal fields, password hashes, private tokens, or other sensitive attributes.

# 🗁 Query Parameters for Pagination

Pagination divides a large collection into smaller result sets.

Example:

```http
GET /api/products?page=2&limit=20
```

Here:

* `page` identifies the requested page.
* `limit` controls the maximum number of results.

A common offset calculation is:

```javascript
const offset = (page - 1) * limit;
```

Pagination is covered in detail in the next document.

# 🗁 Query Parameters for Sorting

Sorting controls the order in which resources are returned.

Example:

```http
GET /api/products?sortBy=price&order=asc
```

Possible parameters:

| Parameter | Example | Purpose |
| --- | --- | --- |
| `sortBy` | `sortBy=price` | Selects a sort field |
| `order` | `order=asc` | Selects sort direction |

Only supported fields and directions should be accepted.

Do not insert a user-supplied sort field directly into an SQL query. Use a predefined mapping from public API field names to trusted database column names.

Sorting is covered in detail in its dedicated document.

# 🗁 Practical Express Example

The following example combines query parsing, defaults, validation, and filtering.

```javascript
import express from "express";

const app = express();

const products = [
  {
    id: 1,
    name: "JavaScript Handbook",
    category: "books",
    price: 300,
  },
  {
    id: 2,
    name: "Mechanical Keyboard",
    category: "electronics",
    price: 2500,
  },
  {
    id: 3,
    name: "Node.js Guide",
    category: "books",
    price: 450,
  },
];

app.get("/api/products", (req, res) => {
  const category = req.query.category;

  const page = Number(req.query.page ?? 1);
  const limit = Number(req.query.limit ?? 10);

  if (
    typeof category !== "undefined" &&
    typeof category !== "string"
  ) {
    return res.status(400).json({
      message: "Category must be a single value",
    });
  }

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

  let result = products;

  if (category) {
    result = result.filter(
      (product) => product.category === category
    );
  }

  const total = result.length;
  const offset = (page - 1) * limit;

  result = result.slice(offset, offset + limit);

  return res.json({
    data: result,
    pagination: {
      page,
      limit,
      total,
    },
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Example request:

```http
GET /api/products?category=books&page=1&limit=10
```

The example uses an in-memory collection to demonstrate the API behavior. A production application would normally perform filtering and pagination in the database.

# 🗁 Practical NestJS Example

Define a query DTO with explicit transformation and validation.

```typescript
import { Type } from "class-transformer";
import {
  IsInt,
  IsOptional,
  IsString,
  Max,
  Min,
} from "class-validator";

export class FindProductsQueryDto {
  @IsOptional()
  @IsString()
  category?: string;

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
  limit = 10;
}
```

Create the controller:

```typescript
import { Controller, Get, Query } from "@nestjs/common";

@Controller("products")
export class ProductsController {
  @Get()
  findAll(@Query() query: FindProductsQueryDto) {
    return {
      filters: {
        category: query.category,
      },
      pagination: {
        page: query.page,
        limit: query.limit,
      },
    };
  }
}
```

Enable validation and transformation:

```typescript
import { ValidationPipe } from "@nestjs/common";

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true,
  }),
);
```

A request such as:

```http
GET /products?category=books&page=2&limit=20
```

produces validated values in the controller.

The DTO provides a clear contract between the HTTP layer and the application. The service can then use these validated values to construct a database query.

# 🗁 Query Parameter Security

Query parameters are client-controlled input. They must be treated as untrusted data.

**Validate and constrain values**

Reject unexpected types, invalid formats, unsupported values, and unreasonable numeric ranges.

For example, a page limit should have an upper bound:

```javascript
const limit = Number(req.query.limit ?? 20);

if (
  !Number.isInteger(limit) ||
  limit < 1 ||
  limit > 100
) {
  return res.status(400).json({
    message: "Invalid limit",
  });
}
```

**Use allowlists for dynamic fields**

A client may request:

```http
GET /api/products?sortBy=price
```

Do not directly insert the supplied field into SQL:

```javascript
// Unsafe design
const sql = `SELECT * FROM products ORDER BY ${req.query.sortBy}`;
```

SQL parameters generally cannot bind identifiers such as column names. Use an allowlist:

```javascript
const allowedSortFields = {
  name: "name",
  price: "price",
  createdAt: "created_at",
};

const sortColumn =
  allowedSortFields[req.query.sortBy] ?? "created_at";
```

The mapped column name is controlled by the application rather than supplied directly by the client.

**Use parameterized database queries**

Never build SQL by concatenating untrusted query values.

Unsafe:

```javascript
const sql =
  `SELECT * FROM users WHERE name = '${req.query.name}'`;
```

Safer:

```javascript
const sql = "SELECT * FROM users WHERE name = ?";

const [rows] = await db.execute(sql, [
  req.query.name,
]);
```

The exact placeholder syntax depends on the database driver. Parameterized queries separate SQL instructions from user-provided values and help prevent SQL injection.

**Handle repeated parameters consistently**

Consider:

```http
GET /api/users?role=user&role=admin
```

Depending on the parser, the application may receive an array instead of a string.

If an endpoint expects exactly one role, validate that requirement explicitly. Do not silently choose one value or assume the parser will always return a string.

This also helps prevent HTTP parameter pollution, where multiple values for a parameter create unexpected application behavior.

**Avoid putting secrets in query strings**

Do not send passwords, access tokens, API keys, or other sensitive credentials in URLs.

URLs can be exposed through:

* Browser history.
* Reverse-proxy and application logs.
* Monitoring systems.
* Analytics systems.
* Referrer information in some navigation contexts.

Use appropriate authentication headers or secure request bodies instead.

**Consider URL length limits**

Query strings contribute to the overall URL length. Browsers, proxies, servers, and gateways may impose different URL size limits.

For large or complex search criteria, consider a request body with a suitable method and API design rather than creating extremely long URLs.

# 🗁 API Contract Example

A well-designed API documents accepted query parameters, their types, defaults, and constraints.

Example endpoint:

```http
GET /api/products
```

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `category` | string | No | None | Filter by category |
| `search` | string | No | None | Search product names |
| `page` | integer | No | `1` | Requested page |
| `limit` | integer | No | `20` | Results per page |
| `sortBy` | string | No | `createdAt` | Sort field |
| `order` | string | No | `desc` | Sort direction |

Example request:

```http
GET /api/products?category=books&search=node&page=2&limit=10&sortBy=price&order=asc
```

A useful API contract should also specify:

* Accepted values and formats.
* Maximum and minimum numeric values.
* Whether parameters can be repeated.
* How invalid values are handled.
* Whether unknown parameters are rejected or ignored.
* Whether parameter names are case-sensitive.

Documenting these details makes APIs easier to integrate with and reduces ambiguity between clients and servers.

# 🗁 Common Mistakes

* Treating query parameter values as numbers without converting them.
* Using `Boolean()` to parse the strings `"true"` and `"false"`.
* Assuming every query parameter is a single string.
* Accepting arbitrary sorting fields from clients.
* Building SQL queries through string concatenation.
* Forgetting to define defaults for optional parameters.
* Allowing unlimited pagination limits.
* Ignoring repeated query parameters.
* Putting credentials or secrets in URLs.
* Failing to document accepted formats and parameter behavior.
* Treating query parameters as a replacement for request bodies when submitting complex data.

# 🗁 Best Practices

* Use query parameters for optional retrieval controls.
* Keep parameter names consistent and descriptive.
* Define defaults and constraints explicitly.
* Validate all incoming query values.
* Convert values into the expected application types.
* Use allowlists for sorting, field selection, and other dynamic behavior.
* Use parameterized database queries.
* Define a consistent convention for array parameters.
* Handle repeated keys deliberately.
* Keep URLs reasonably short.
* Never expose sensitive credentials through query strings.
* Document every supported parameter in the API contract.
* Return clear validation errors when parameters are invalid.

# 🗁 Practice Exercises

**Exercise: Basic query parsing**

Create a `GET /api/users` endpoint that reads:

```text
?name=Alice&status=active
```

Return both values as JSON.

**Exercise: Type conversion**

Extend the endpoint to support:

```text
?page=2&limit=20&active=true
```

Convert and validate all three values. Reject invalid numbers and boolean strings.

**Exercise: Array parameters**

Support this request:

```text
?category=books&category=electronics
```

Return all requested categories as an array.

**Exercise: Filtering**

Create a product endpoint that supports:

```text
?category=books&minPrice=100&maxPrice=500
```

Return products matching all supplied filters.

**Exercise: Query validation in NestJS**

Create a query DTO containing:

* `search` as an optional string.
* `page` as an integer greater than or equal to `1`.
* `limit` as an integer between `1` and `100`.
* `status` as an optional enum.

Configure a global `ValidationPipe` and test valid and invalid requests.

**Exercise: Secure sorting**

Implement a `sortBy` parameter that accepts only `name`, `price`, and `createdAt`.

Map each public field to a trusted database column name before constructing the query.

# 🗁 Key Takeaways

* Query parameters are key-value pairs included in a URL's query string.
* They are commonly used for filtering, searching, sorting, pagination, and field selection.
* Path parameters identify resources, query parameters control retrieval, and request bodies submit structured data.
* Query values arrive as textual input and require appropriate parsing, conversion, and validation.
* Repeated keys can represent multiple values, depending on the API's documented convention.
* Express exposes parsed parameters through `req.query`, while NestJS uses the `@Query()` decorator.
* Query input must be validated and safely handled before reaching application or database logic.
* Allowlisted dynamic fields and parameterized SQL queries help prevent injection vulnerabilities.
* A clear API contract defines parameter names, types, defaults, accepted values, and constraints.
