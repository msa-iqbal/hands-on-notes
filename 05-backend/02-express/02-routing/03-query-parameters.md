# Express.js Query Parameters

Query parameters are key-value pairs included in the query string of a URL. They allow clients to provide additional information to a server without changing the URL's resource path.

They are commonly used for:

* Filtering resources.
* Searching data.
* Sorting results.
* Pagination.
* Selecting fields.
* Configuring response behavior.

For example:

```text
GET /api/products?page=2&limit=10&category=electronics
```

Here:

* `page=2` specifies the requested page.
* `limit=10` specifies the number of results.
* `category=electronics` filters products by category.

Express provides `req.query` to access query parameters inside route handlers.

# 🗁 Understanding Query Parameters

A query parameter is a key-value pair included after the question mark (`?`) in a URL.

Example:

```text
http://localhost:3000/users?role=admin
```

The query string is:

```text
?role=admin
```

It contains one query parameter:

```text
role=admin
```

Express exposes this information through:

```javascript
req.query
```

Example:

```javascript
import express from "express";

const app = express();

app.get("/users", (req, res) => {
  res.json({
    role: req.query.role,
  });
});

app.listen(3000);
```

Request:

```text
GET /users?role=admin
```

Response:

```json
{
  "role": "admin"
}
```

# 🗁 Understanding Query String Structure

A query string begins with `?` and contains one or more parameters.

Multiple parameters are separated using `&`.

Example:

```text
/products?category=electronics&page=2&limit=10
```

Its structure is:

```text
?category=electronics&page=2&limit=10
```

| Parameter | Value |
| --- | --- |
| `category` | `electronics` |
| `page` | `2` |
| `limit` | `10` |

The order of query parameters generally does not affect their meaning.

These URLs represent equivalent parameter sets:

```text
/products?page=2&limit=10
/products?limit=10&page=2
```

# 🗁 Accessing Query Parameters with req.query

Express provides the `req.query` object for accessing parsed query parameters.

Example:

```javascript
app.get("/products", (req, res) => {
  const category = req.query.category;
  const page = req.query.page;
  const limit = req.query.limit;

  res.json({
    category,
    page,
    limit,
  });
});
```

Request:

```text
GET /products?category=books&page=2&limit=10
```

Response:

```json
{
  "category": "books",
  "page": "2",
  "limit": "10"
}
```

Query parameter values are not automatically converted into numbers or booleans.

Convert and validate them before using them in calculations or database operations.

# 🗁 Understanding Single Query Parameters

A URL can contain only one query parameter.

Example:

```text
/users?name=John
```

Access it using:

```javascript
app.get("/users", (req, res) => {
  res.json({
    name: req.query.name,
  });
});
```

Response:

```json
{
  "name": "John"
}
```

Single query parameters are useful for simple filtering and searching operations.

# 🗁 Understanding Multiple Query Parameters

A request can contain multiple query parameters.

Example:

```text
/users?name=John&role=admin&active=true
```

Access them individually:

```javascript
app.get("/users", (req, res) => {
  const { name, role, active } = req.query;

  res.json({
    name,
    role,
    active,
  });
});
```

Response:

```json
{
  "name": "John",
  "role": "admin",
  "active": "true"
}
```

You can also access the complete query object:

```javascript
console.log(req.query);
```

The exact parsed structure depends on the configured query parser and the shape of the query string.

# 🗁 Understanding Default Query Values

Clients do not always provide every optional query parameter.

You can define default values in your route handler.

Example:

```javascript
app.get("/products", (req, res) => {
  const page = Number(req.query.page) || 1;
  const limit = Number(req.query.limit) || 10;

  res.json({
    page,
    limit,
  });
});
```

Request:

```text
GET /products
```

Response:

```json
{
  "page": 1,
  "limit": 10
}
```

However, the `||` operator treats zero and other falsy values as missing.

For more precise handling, use nullish coalescing:

```javascript
const page = Number(req.query.page ?? 1);
const limit = Number(req.query.limit ?? 10);
```

You should still validate the resulting values.

# 🗁 Understanding Query Parameter Validation

Query parameters are client-controlled input.

They should be validated before being used in application logic.

Example:

```javascript
app.get("/products", (req, res) => {
  const page = Number(req.query.page ?? 1);
  const limit = Number(req.query.limit ?? 10);

  if (
    !Number.isInteger(page) ||
    page < 1 ||
    !Number.isInteger(limit) ||
    limit < 1 ||
    limit > 100
  ) {
    return res.status(400).json({
      message: "Invalid pagination parameters",
    });
  }

  res.json({
    page,
    limit,
  });
});
```

This validation ensures:

* Page is a positive integer.
* Limit is a positive integer.
* Limit does not exceed 100.

Example results:

| Query | Result |
| --- | --- |
| `?page=1&limit=10` | Valid |
| `?page=2&limit=50` | Valid |
| `?page=0&limit=10` | Invalid |
| `?page=-1&limit=10` | Invalid |
| `?page=1.5&limit=10` | Invalid |
| `?page=1&limit=500` | Invalid |

For larger applications, schema validation libraries such as Zod or Joi can centralize query validation.

# 🗁 Understanding Pagination Query Parameters

Pagination divides a large collection of records into smaller result sets.

Common pagination parameters include:

| Parameter | Purpose |
| --- | --- |
| `page` | Requested page number |
| `limit` | Number of records per page |
| `offset` | Number of records to skip |
| `cursor` | Position from which to continue retrieving records |

Example:

```text
GET /products?page=2&limit=10
```

This requests the second page with ten products per page.

The offset can be calculated using:

\[
\text{offset} = (\text{page} - 1) \times \text{limit}
\]

Example:

```javascript
app.get("/products", (req, res) => {
  const page = Number(req.query.page ?? 1);
  const limit = Number(req.query.limit ?? 10);

  if (
    !Number.isInteger(page) ||
    page < 1 ||
    !Number.isInteger(limit) ||
    limit < 1 ||
    limit > 100
  ) {
    return res.status(400).json({
      message: "Invalid pagination parameters",
    });
  }

  const offset = (page - 1) * limit;

  res.json({
    page,
    limit,
    offset,
  });
});
```

For page `3` and limit `10`:

\[
\text{offset} = (3 - 1) \times 10 = 20
\]

The database query can then retrieve records beginning at the calculated offset.

# 🗁 Understanding Filtering Query Parameters

Filtering allows clients to retrieve resources that satisfy specific conditions.

Example:

```text
GET /products?category=electronics&status=available
```

Express can read these parameters:

```javascript
app.get("/products", (req, res) => {
  const { category, status } = req.query;

  res.json({
    filters: {
      category,
      status,
    },
  });
});
```

Filtering is useful for:

* Product categories.
* User roles.
* Order statuses.
* Publication dates.
* Resource availability.
* Geographic regions.

A production application should validate filter names and values before using them to construct database queries.

# 🗁 Understanding Search Query Parameters

Search parameters allow clients to find resources based on text or other criteria.

Example:

```text
GET /products?search=keyboard
```

Implementation:

```javascript
app.get("/products", (req, res) => {
  const search = String(req.query.search ?? "").trim();

  res.json({
    search,
  });
});
```

A simple in-memory search:

```javascript
const products = [
  { id: 1, name: "Mechanical Keyboard" },
  { id: 2, name: "Wireless Mouse" },
  { id: 3, name: "Gaming Keyboard" },
];

app.get("/products", (req, res) => {
  const search = String(req.query.search ?? "").trim();

  const results = products.filter((product) =>
    product.name.toLowerCase().includes(search.toLowerCase())
  );

  res.json(results);
});
```

Request:

```text
GET /products?search=keyboard
```

Response:

```json
[
  {
    "id": 1,
    "name": "Mechanical Keyboard"
  },
  {
    "id": 3,
    "name": "Gaming Keyboard"
  }
]
```

This example demonstrates basic search behavior. Production search functionality may require database indexes or a dedicated search engine.

# 🗁 Understanding Sorting Query Parameters

Sorting allows clients to control the order of returned records.

Example:

```text
GET /products?sortBy=price&order=asc
```

Possible parameters:

* `sortBy` — Field used for sorting.
* `order` — Sorting direction.

Example:

```javascript
app.get("/products", (req, res) => {
  const sortBy = req.query.sortBy ?? "name";
  const order = req.query.order ?? "asc";

  const allowedFields = ["name", "price"];
  const allowedOrders = ["asc", "desc"];

  if (
    !allowedFields.includes(sortBy) ||
    !allowedOrders.includes(order)
  ) {
    return res.status(400).json({
      message: "Invalid sorting parameters",
    });
  }

  res.json({
    sortBy,
    order,
  });
});
```

Always validate sorting fields against an allowlist.

Never directly trust a client-provided field name when constructing database queries.

# 🗁 Understanding Boolean Query Parameters

Boolean query parameters commonly represent enabled or disabled options.

Example:

```text
GET /products?featured=true
```

Express typically exposes this value as a string.

It is not automatically converted into a JavaScript boolean.

Incorrect:

```javascript
const featured = Boolean(req.query.featured);
```

The string `"false"` is truthy, so this would produce an incorrect result.

A better approach:

```javascript
const featured = req.query.featured === "true";
```

For stricter validation:

```javascript
function parseBoolean(value) {
  if (value === "true") return true;
  if (value === "false") return false;

  return undefined;
}
```

Usage:

```javascript
app.get("/products", (req, res) => {
  const featured = parseBoolean(req.query.featured);

  if (featured === undefined && req.query.featured !== undefined) {
    return res.status(400).json({
      message: "Invalid featured value",
    });
  }

  res.json({
    featured,
  });
});
```

This ensures that only explicitly supported boolean representations are accepted.

# 🗁 Understanding Array Query Parameters

Query strings can represent multiple values for the same parameter.

Example:

```text
GET /products?category=books&category=electronics
```

Depending on the query parser, repeated keys may be represented as an array.

Example:

```javascript
app.get("/products", (req, res) => {
  const categories = req.query.category;

  res.json({
    categories,
  });
});
```

A request with repeated parameters may produce:

```json
{
  "categories": [
    "books",
    "electronics"
  ]
}
```

Another common representation uses bracket notation:

```text
GET /products?category[]=books&category[]=electronics
```

The exact parsing behavior depends on the configured query parser.

Do not assume that a query parameter always contains a single string. Validate its type and allowed values before processing it.

# 🗁 Understanding Nested Query Parameters

Some query parsers support nested query structures.

Example:

```text
GET /products?filter[category]=books&filter[status]=available
```

A parser supporting extended query syntax may produce an object resembling:

```json
{
  "filter": {
    "category": "books",
    "status": "available"
  }
}
```

Express allows the query parser to be configured through the `query parser` application setting.

For example:

```javascript
app.set("query parser", "simple");
```

Or:

```javascript
app.set("query parser", "extended");
```

The `simple` parser uses Node.js query-string parsing behavior.

The `extended` parser supports richer nested query structures.

You can also configure a custom parser function.

Avoid accepting unnecessarily complex query structures. Keep query input predictable and validate it carefully.

# 🗁 Understanding URL Encoding

Query parameter values may contain spaces, special characters, and non-ASCII characters.

These values are encoded when included in URLs.

Example:

```text
GET /search?q=web%20development
```

The encoded value:

```text
web%20development
```

represents:

```text
web development
```

JavaScript provides URL encoding functions:

```javascript
const encoded = encodeURIComponent("web development");

console.log(encoded);
```

Output:

```text
web%20development
```

To decode a URL component manually:

```javascript
const decoded = decodeURIComponent("web%20development");

console.log(decoded);
```

Output:

```text
web development
```

Express normally decodes query parameter values during parsing. Avoid decoding them a second time unless the application has a specific encoding requirement.

# 🗁 Understanding Query Parameters and Route Parameters Together

A request can contain both route parameters and query parameters.

Example:

```text
GET /users/10/orders?status=completed&page=2
```

Here:

* `10` is a route parameter.
* `status=completed` is a query parameter.
* `page=2` is another query parameter.

Implementation:

```javascript
app.get("/users/:userId/orders", (req, res) => {
  const userId = req.params.userId;

  const status = req.query.status;
  const page = req.query.page;

  res.json({
    userId,
    status,
    page,
  });
});
```

Response:

```json
{
  "userId": "10",
  "status": "completed",
  "page": "2"
}
```

This combination is common in REST APIs.

# 🗁 Understanding Query Parameters with Database Queries

Query parameters are frequently used to construct database filters and pagination options.

Example using a service layer:

```javascript
app.get("/products", async (req, res, next) => {
  try {
    const page = Number(req.query.page ?? 1);
    const limit = Number(req.query.limit ?? 10);

    if (
      !Number.isInteger(page) ||
      page < 1 ||
      !Number.isInteger(limit) ||
      limit < 1 ||
      limit > 100
    ) {
      return res.status(400).json({
        message: "Invalid pagination parameters",
      });
    }

    const result = await productService.findAll({
      page,
      limit,
      category: req.query.category,
    });

    res.json(result);
  } catch (error) {
    next(error);
  }
});
```

The controller reads and validates query parameters before passing them to the service.

The service handles the actual data retrieval.

This separation keeps HTTP request processing independent of database implementation.

# 🗁 Building a Complete Products Query API

The following example combines searching, filtering, sorting, and pagination.

```javascript
import express from "express";

const app = express();

const products = [
  { id: 1, name: "Keyboard", category: "electronics", price: 50 },
  { id: 2, name: "Mouse", category: "electronics", price: 25 },
  { id: 3, name: "Notebook", category: "stationery", price: 5 },
  { id: 4, name: "Monitor", category: "electronics", price: 200 },
  { id: 5, name: "Pen", category: "stationery", price: 2 },
];

app.get("/products", (req, res) => {
  const page = Number(req.query.page ?? 1);
  const limit = Number(req.query.limit ?? 10);

  const search = String(req.query.search ?? "").trim();
  const category = req.query.category;

  const sortBy = req.query.sortBy ?? "name";
  const order = req.query.order ?? "asc";

  const allowedFields = ["name", "price"];
  const allowedOrders = ["asc", "desc"];

  if (
    !Number.isInteger(page) ||
    page < 1 ||
    !Number.isInteger(limit) ||
    limit < 1 ||
    limit > 100
  ) {
    return res.status(400).json({
      message: "Invalid pagination parameters",
    });
  }

  if (
    !allowedFields.includes(sortBy) ||
    !allowedOrders.includes(order)
  ) {
    return res.status(400).json({
      message: "Invalid sorting parameters",
    });
  }

  let result = [...products];

  if (search) {
    result = result.filter((product) =>
      product.name.toLowerCase().includes(search.toLowerCase())
    );
  }

  if (category !== undefined) {
    if (typeof category !== "string") {
      return res.status(400).json({
        message: "Invalid category parameter",
      });
    }

    result = result.filter(
      (product) => product.category === category
    );
  }

  result.sort((a, b) => {
    const comparison =
      typeof a[sortBy] === "string"
        ? a[sortBy].localeCompare(b[sortBy])
        : a[sortBy] - b[sortBy];

    return order === "asc" ? comparison : -comparison;
  });

  const total = result.length;
  const offset = (page - 1) * limit;

  const paginatedProducts = result.slice(
    offset,
    offset + limit
  );

  res.json({
    data: paginatedProducts,
    pagination: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    },
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Example request:

```text
GET /products?search=key&category=electronics&sortBy=price&order=asc&page=1&limit=5
```

Example response:

```json
{
  "data": [
    {
      "id": 1,
      "name": "Keyboard",
      "category": "electronics",
      "price": 50
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 5,
    "total": 1,
    "totalPages": 1
  }
}
```

This example demonstrates how several query parameters can work together.

For production applications, move filtering, sorting, and pagination into a database query rather than loading every record into application memory.

# 🗁 Testing Query Parameters

You can test query parameters using curl.

Single parameter:

```bash
curl "http://localhost:3000/products?category=electronics"
```

Multiple parameters:

```bash
curl "http://localhost:3000/products?page=2&limit=10"
```

Search:

```bash
curl "http://localhost:3000/products?search=keyboard"
```

Sorting:

```bash
curl "http://localhost:3000/products?sortBy=price&order=desc"
```

Combined filtering and pagination:

```bash
curl "http://localhost:3000/products?category=electronics&page=1&limit=5"
```

When using curl, quotation marks around URLs are useful because shell characters such as `&` otherwise have special meanings.

# 🗁 Common Query Parameter Mistakes

**Assuming query values are numbers**

Express does not automatically convert query parameter strings into numbers.

Convert and validate them.

**Treating the string `"false"` as a boolean**

The string `"false"` is truthy in JavaScript.

Parse boolean values explicitly.

**Ignoring missing query parameters**

Provide appropriate defaults or return validation errors.

**Trusting arbitrary sorting fields**

Use an allowlist of permitted fields.

**Ignoring repeated query parameters**

A parameter may be represented as an array or another structure depending on the parser.

Validate the actual type.

**Building unsafe database queries**

Never concatenate untrusted query values directly into SQL statements.

Use parameterized queries and safe query-builder or ORM APIs.

**Allowing unlimited pagination limits**

Enforce a maximum page size to prevent expensive requests.

**Manually decoding already decoded values**

Express normally handles query decoding during parsing.

Avoid unnecessary additional decoding.

# 🗁 Best Practices

* Use query parameters for filtering, searching, sorting, and pagination.
* Use descriptive and consistent parameter names.
* Provide sensible defaults for optional parameters.
* Validate all query parameter values.
* Convert numeric and boolean values explicitly.
* Use allowlists for sorting fields and filter options.
* Enforce maximum pagination limits.
* Handle repeated parameters and unexpected data types.
* Use parameterized database queries.
* Keep request parsing separate from database logic.
* Use a consistent query parser configuration.
* Return predictable response structures.

# 🗁 Practical Exercises

* Read a single query parameter using `req.query`.
* Read multiple query parameters.
* Set default pagination values.
* Validate page and limit values.
* Implement a maximum page size.
* Filter products by category.
* Search products by name.
* Sort products by price.
* Validate sorting fields using an allowlist.
* Parse boolean query parameters.
* Handle repeated query parameters.
* Experiment with simple and extended query parsers.
* Combine route parameters with query parameters.
* Build a products API with filtering, sorting, searching, and pagination.
* Test valid and invalid query values using curl or Postman.

# 🗁 Key Takeaways

* Query parameters are key-value pairs included in a URL query string.
* A query string begins with `?`.
* Multiple query parameters are separated by `&`.
* Express exposes parsed query parameters through `req.query`.
* Query values are not automatically converted into numbers or booleans.
* Query parameters are commonly used for filtering, searching, sorting, and pagination.
* Route parameters identify resources, while query parameters modify how resources are retrieved.
* Query parsing behavior depends on the configured parser.
* Client-provided query values must be validated.
* Sorting fields should be restricted to an allowlist.
* Database queries should use safe parameterized operations.
* Well-designed query parameters make APIs flexible and predictable.
