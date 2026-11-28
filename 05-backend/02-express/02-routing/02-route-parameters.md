# Express.js Route Parameters

Route parameters are dynamic values embedded in URL paths. They allow Express applications to identify specific resources and process requests based on information provided in the URL.

For example, an API may use the following endpoints:

```text
GET /users/10
GET /products/25
GET /orders/100
```

Here, `10`, `25`, and `100` represent dynamic values that identify individual resources.

Express provides `req.params` to access these values inside route handlers.

Route parameters are commonly used when building REST APIs, resource-based endpoints, nested resources, and dynamic application routes.

# 🗁 Understanding Route Parameters

A route parameter is a named placeholder inside a route path.

Example:

```javascript
import express from "express";

const app = express();

app.get("/users/:id", (req, res) => {
  res.json({
    userId: req.params.id,
  });
});

app.listen(3000);
```

The `:id` portion defines a route parameter.

When a client requests:

```text
GET /users/10
```

Express extracts the value and makes it available through:

```javascript
req.params.id
```

Response:

```json
{
  "userId": "10"
}
```

The parameter name is defined by the route, and its value comes from the requested URL.

# 🗁 Understanding the Route Parameter Syntax

Route parameters are defined using a colon followed by a parameter name.

Syntax:

```javascript
app.get("/resource/:parameterName", handler);
```

Examples:

```javascript
app.get("/users/:id", handler);

app.get("/products/:productId", handler);

app.get("/categories/:categoryId", handler);

app.get("/orders/:orderId", handler);
```

Parameter names should describe the resource or value they represent.

Avoid vague parameter names when a more meaningful name is available.

# 🗁 Accessing Route Parameters with req.params

Express stores matched route parameters in the `req.params` object.

Example:

```javascript
app.get("/users/:id", (req, res) => {
  const userId = req.params.id;

  res.json({
    id: userId,
  });
});
```

Request:

```text
GET /users/25
```

Response:

```json
{
  "id": "25"
}
```

Route parameter values are strings by default.

Even if the URL contains a number, Express does not automatically convert it into a JavaScript number.

Convert the value when numeric operations are required:

```javascript
const userId = Number(req.params.id);
```

Always validate the converted value before using it.

# 🗁 Using Multiple Route Parameters

A route can contain multiple parameters.

Example:

```javascript
app.get(
  "/users/:userId/posts/:postId",
  (req, res) => {
    res.json({
      userId: req.params.userId,
      postId: req.params.postId,
    });
  }
);
```

Request:

```text
GET /users/10/posts/50
```

Response:

```json
{
  "userId": "10",
  "postId": "50"
}
```

Both values are available through the `req.params` object.

Multiple parameters are useful for representing relationships between resources.

Examples:

```text
/users/10/orders/25
/companies/5/employees/20
/categories/3/products/15
```

# 🗁 Understanding Parameter Names

Parameter names become properties of `req.params`.

Example:

```javascript
app.get("/products/:productId/reviews/:reviewId", (req, res) => {
  const {
    productId,
    reviewId,
  } = req.params;

  res.json({
    productId,
    reviewId,
  });
});
```

Request:

```text
GET /products/100/reviews/500
```

Response:

```json
{
  "productId": "100",
  "reviewId": "500"
}
```

Use descriptive names such as:

* `userId`
* `productId`
* `orderId`
* `categoryId`
* `postId`

This makes route handlers easier to understand.

# 🗁 Understanding Optional Route Parameters

Express 5 uses updated route path syntax for optional parameters.

A parameter can be made optional using braces around the parameter segment.

Example:

```javascript
app.get("/users{/:id}", (req, res) => {
  res.json({
    userId: req.params.id ?? null,
  });
});
```

This route matches:

```text
/users
/users/10
```

When the parameter is absent, `req.params.id` is undefined.

Response for `/users`:

```json
{
  "userId": null
}
```

Response for `/users/10`:

```json
{
  "userId": "10"
}
```

Optional parameters are useful when one endpoint supports both collection-level and individual-resource requests.

However, separate routes are often clearer when the two operations have significantly different behavior.

# 🗁 Understanding Wildcard Route Parameters

Express 5 supports wildcard parameters for matching multiple URL segments.

A wildcard parameter uses an asterisk followed by a name.

Example:

```javascript
app.get("/files/*filepath", (req, res) => {
  res.json({
    filepath: req.params.filepath,
  });
});
```

Request:

```text
GET /files/documents/reports/annual.pdf
```

The wildcard parameter captures the remaining path segments.

In Express 5, wildcard parameters are represented as arrays of path segments.

The response is conceptually:

```json
{
  "filepath": [
    "documents",
    "reports",
    "annual.pdf"
  ]
}
```

A wildcard route is useful for file paths and other multi-segment URL patterns.

Be careful when using wildcard routes because they can match broad portions of the URL space.

# 🗁 Understanding Route Parameters vs Query Parameters

Route parameters and query parameters both carry values through URLs, but they serve different purposes.

**Route parameters**

Identify a particular resource or resource relationship.

Example:

```text
/users/10
```

Access:

```javascript
req.params.id
```

**Query parameters**

Provide additional options or filters for a request.

Example:

```text
/users?page=2&limit=10
```

Access:

```javascript
req.query.page
req.query.limit
```

Comparison:

| Feature | Route Parameters | Query Parameters |
| --- | --- | --- |
| Location | URL path | URL query string |
| Purpose | Identify resources | Filter or modify request behavior |
| Express property | `req.params` | `req.query` |
| Example | `/users/10` | `/users?page=2` |
| Common usage | Resource identification | Search, filtering, pagination |

A combined example:

```javascript
app.get("/users/:id", (req, res) => {
  const userId = req.params.id;
  const includePosts = req.query.includePosts;

  res.json({
    userId,
    includePosts,
  });
});
```

Request:

```text
GET /users/10?includePosts=true
```

Response:

```json
{
  "userId": "10",
  "includePosts": "true"
}
```

The route parameter identifies the user, while the query parameter controls additional response behavior.

# 🗁 Validating Route Parameters

Route parameters are supplied by clients, so they must be validated before use.

Consider an endpoint that expects a numeric user ID.

Basic validation:

```javascript
app.get("/users/:id", (req, res) => {
  const userId = Number(req.params.id);

  if (!Number.isInteger(userId) || userId <= 0) {
    return res.status(400).json({
      message: "Invalid user ID",
    });
  }

  res.json({
    userId,
  });
});
```

This validation ensures that:

* The value can be converted into a number.
* The result is an integer.
* The value is positive.

Example requests:

| Request | Result |
| --- | --- |
| `/users/10` | Valid |
| `/users/25` | Valid |
| `/users/abc` | Invalid |
| `/users/-5` | Invalid |
| `/users/2.5` | Invalid |
| `/users/0` | Invalid |

For larger applications, a dedicated validation library can centralize these checks.

# 🗁 Validating UUID Parameters

Many APIs use UUIDs instead of sequential numeric identifiers.

Example UUID:

```text
550e8400-e29b-41d4-a716-446655440000
```

A simple UUID validation example:

```javascript
const UUID_PATTERN =
  /^[0-9a-f]{8}-[0-9a-f]{4}-[1-8][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;

app.get("/users/:id", (req, res) => {
  const userId = req.params.id;

  if (!UUID_PATTERN.test(userId)) {
    return res.status(400).json({
      message: "Invalid user ID format",
    });
  }

  res.json({
    userId,
  });
});
```

For production systems, prefer a well-tested UUID validation library or schema validator when appropriate.

A syntactically valid UUID does not guarantee that the resource exists.

Resource existence must be checked separately.

# 🗁 Understanding Parameter Decoding

Express decodes route parameter values before exposing them through `req.params`.

For example, a URL may contain an encoded value:

```text
/products/blue%20shirt
```

Express exposes the decoded parameter:

```javascript
app.get("/products/:name", (req, res) => {
  res.json({
    productName: req.params.name,
  });
});
```

Response:

```json
{
  "productName": "blue shirt"
}
```

Malformed percent-encoding in a route parameter can result in a request-processing error.

Do not manually decode an already decoded parameter unless there is a specific reason.

# 🗁 Understanding Parameter Name Restrictions

Route parameter names should follow valid identifier-style naming conventions supported by Express route syntax.

Good examples:

```javascript
/users/:id
/products/:productId
/orders/:orderId
```

Avoid unnecessarily complicated parameter names.

Clear names make route definitions easier to read and maintain.

# 🗁 Using Route Parameters with Database Queries

Route parameters are commonly used to retrieve individual records from a database.

Example using a service function:

```javascript
app.get("/users/:id", async (req, res, next) => {
  try {
    const userId = Number(req.params.id);

    if (!Number.isInteger(userId) || userId <= 0) {
      return res.status(400).json({
        message: "Invalid user ID",
      });
    }

    const user = await userService.findById(userId);

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.json(user);
  } catch (error) {
    next(error);
  }
});
```

This example demonstrates:

* Reading a route parameter.
* Converting and validating the value.
* Retrieving a resource.
* Handling a missing resource.
* Forwarding unexpected errors.

Express 5 automatically forwards rejected promises from async route handlers to error-handling middleware. The explicit `try/catch` and `next(error)` approach remains useful when an application wants to handle errors locally or maintain a consistent pattern.

# 🗁 Understanding Route Parameter Pre-Handlers

Express provides `router.param()` for defining processing logic associated with named route parameters.

This can help centralize parameter loading or validation.

Example:

```javascript
import express from "express";

const router = express.Router();

router.param("userId", (req, res, next, userId) => {
  const id = Number(userId);

  if (!Number.isInteger(id) || id <= 0) {
    return res.status(400).json({
      message: "Invalid user ID",
    });
  }

  req.userId = id;

  next();
});

router.get("/users/:userId", (req, res) => {
  res.json({
    userId: req.userId,
  });
});
```

When a request matches `/users/:userId`, the parameter callback executes before the route handler.

This allows parameter-related logic to be reused across routes within the router.

Use this feature carefully. Keep parameter callbacks focused on parameter-specific work rather than placing large business workflows inside them.

# 🗁 Understanding Route Parameter Security

Route parameters are untrusted input.

Never assume that a parameter is valid simply because it appears in a URL.

Important security practices include:

* Validate parameter formats.
* Enforce resource ownership and authorization.
* Use parameterized database queries.
* Avoid directly constructing SQL queries from user input.
* Avoid exposing internal database errors.
* Apply reasonable limits to values and path structures.
* Check whether requested resources actually exist.

For example, a valid user ID does not mean that the current authenticated user is allowed to access that user's data.

Authentication and authorization must be handled separately from parameter validation.

# 🗁 Complete Route Parameter Example

The following example demonstrates numeric identifiers, multiple parameters, validation, and resource lookup.

```javascript
import express from "express";

const app = express();

const users = [
  { id: 1, name: "John" },
  { id: 2, name: "Alice" },
  { id: 3, name: "Michael" },
];

app.get("/users/:id", (req, res) => {
  const userId = Number(req.params.id);

  if (!Number.isInteger(userId) || userId <= 0) {
    return res.status(400).json({
      message: "Invalid user ID",
    });
  }

  const user = users.find((item) => item.id === userId);

  if (!user) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  res.json({
    user,
  });
});

app.get("/users/:userId/posts/:postId", (req, res) => {
  const userId = Number(req.params.userId);
  const postId = Number(req.params.postId);

  if (
    !Number.isInteger(userId) ||
    userId <= 0 ||
    !Number.isInteger(postId) ||
    postId <= 0
  ) {
    return res.status(400).json({
      message: "Invalid route parameters",
    });
  }

  res.json({
    userId,
    postId,
    message: "Post resource requested",
  });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Test the endpoints:

```bash
curl http://localhost:3000/users/1
```

```bash
curl http://localhost:3000/users/abc
```

```bash
curl http://localhost:3000/users/10/posts/50
```

This demonstrates how route parameters can identify resources and how validation improves request handling.

# 🗁 Common Route Parameter Mistakes

**Assuming route parameters are numbers**

Express exposes route parameters as strings.

Convert and validate them when numeric values are expected.

**Confusing route parameters with query parameters**

`req.params` and `req.query` represent different parts of the URL.

Use each according to its purpose.

**Using unclear parameter names**

Prefer descriptive names such as `userId` and `productId`.

**Ignoring missing resources**

A valid parameter format does not mean the resource exists.

Return an appropriate `404 Not Found` response when necessary.

**Skipping authorization checks**

A client may request another user's resource by changing the URL.

Verify access permissions before returning protected data.

**Overusing optional parameters**

Optional route structures can become difficult to understand when many parameters are involved.

Prefer separate endpoints when they represent different operations.

**Manually decoding already decoded parameters**

Express normally decodes route parameter values.

Avoid unnecessary additional decoding.

# 🗁 Best Practices

* Use meaningful route parameter names.
* Keep URL structures resource-oriented.
* Use route parameters to identify specific resources.
* Use query parameters for filtering, sorting, and pagination.
* Convert parameter values to the expected data type.
* Validate all route parameters.
* Check whether requested resources exist.
* Enforce authorization independently of validation.
* Use parameterized database queries.
* Use `router.param()` for reusable parameter-specific processing when appropriate.
* Avoid excessively nested resource paths.
* Keep parameter-processing logic focused and maintainable.

# 🗁 Practical Exercises

* Create `/users/:id`.
* Read the ID using `req.params`.
* Create `/products/:productId`.
* Create a route with two parameters.
* Build `/users/:userId/posts/:postId`.
* Convert a numeric parameter using `Number()`.
* Reject invalid numeric identifiers.
* Validate a UUID route parameter.
* Create an optional route parameter using Express 5 syntax.
* Create a wildcard route parameter.
* Compare route parameters with query parameters.
* Use `router.param()` to validate a user ID.
* Retrieve a user from an in-memory array using a route parameter.
* Return `404` when a resource does not exist.
* Test valid and invalid parameters using curl or Postman.

# 🗁 Key Takeaways

* Route parameters are dynamic values embedded in URL paths.
* Express defines route parameters using colon-prefixed names.
* `req.params` provides access to matched route parameters.
* Route parameter values are strings by default.
* Multiple route parameters can be used in a single route.
* Express 5 supports updated syntax for optional and wildcard parameters.
* Route parameters identify resources, while query parameters commonly control filtering and request options.
* Parameter values must be validated before processing.
* A valid identifier does not guarantee that a resource exists.
* Authentication and authorization remain separate from parameter validation.
* `router.param()` provides reusable parameter-specific processing.
* Clear route parameter design improves API consistency and maintainability.
