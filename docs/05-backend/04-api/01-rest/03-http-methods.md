# REST API HTTP Methods

HTTP methods define the intended action that a client wants to perform on a resource.

In REST API development, HTTP methods determine how clients retrieve, create, modify, or delete resources.

For example:

```http
GET    /api/users
POST   /api/users
GET    /api/users/101
PUT    /api/users/101
PATCH  /api/users/101
DELETE /api/users/101
```

Although these requests use different HTTP methods, they can target the same resource.

The URL identifies the resource, while the HTTP method communicates the intended operation.

Understanding HTTP methods is essential for designing predictable, consistent, and standards-compliant REST APIs.

# 🗁 What Are HTTP Methods?

An HTTP method indicates the desired action to be performed on a target resource.

An HTTP request generally contains:

```http
METHOD /resource-path HTTP/1.1
Host: api.example.com
Content-Type: application/json
```

Example:

```http
GET /api/products/201 HTTP/1.1
Host: api.example.com
```

Here:

* `GET` is the HTTP method.
* `/api/products/201` is the request target.
* `HTTP/1.1` identifies the HTTP version.

The server interprets the method and request target to determine how the request should be processed.

# 🗁 Standard HTTP Methods

The HTTP specification defines several methods.

| Method | Purpose | Safe | Idempotent |
| --- | --- | --- | --- |
| GET | Retrieve a resource | Yes | Yes |
| HEAD | Retrieve response headers | Yes | Yes |
| POST | Submit data or perform processing | No | No, generally |
| PUT | Create or replace a resource at a known target URI | No | Yes |
| PATCH | Partially modify a resource | No | Not guaranteed |
| DELETE | Delete a resource | No | Yes |
| OPTIONS | Discover communication options | Yes | Yes |
| TRACE | Diagnostic request loopback | Yes | Yes |
| CONNECT | Establish a tunnel | No | No |

Safe and idempotent are different HTTP properties.

Understanding both is important when designing APIs and handling retries.

# 🗁 GET Method

The GET method requests a representation of a resource.

It is primarily used to retrieve information without intentionally changing server application state.

**Retrieve a collection**

```http
GET /api/users HTTP/1.1
Host: api.example.com
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "data": [
    {
      "id": 101,
      "name": "John Doe"
    },
    {
      "id": 102,
      "name": "Jane Doe"
    }
  ]
}
```

**Retrieve an individual resource**

```http
GET /api/users/101 HTTP/1.1
Host: api.example.com
```

Example response:

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

**GET with query parameters**

```http
GET /api/products?category=electronics&page=1&limit=20
```

Query parameters can be used for:

* Filtering.
* Pagination.
* Sorting.
* Searching.

**Important characteristics**

* GET is safe.
* GET is idempotent.
* GET responses can be cached when appropriate.
* GET requests should not be used to perform state-changing operations.
* GET request content has no generally defined semantics and should not be relied upon.

# 🗁 HEAD Method

The HEAD method is similar to GET, but the server returns response headers without the response body.

Example:

```http
HEAD /api/products/201 HTTP/1.1
Host: api.example.com
```

Possible response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 152
Last-Modified: Sun, 22 Nov 2026 08:00:00 GMT
```

The client receives metadata without downloading the representation body.

**Common use cases**

* Checking whether a resource exists.
* Inspecting resource metadata.
* Checking content length.
* Checking modification information.
* Testing cache-related metadata.

HEAD is safe and idempotent.

A successful HEAD request should provide the same relevant headers that a corresponding GET request would provide, except that the response body is omitted.

# 🗁 POST Method

The POST method asks the target resource to process the submitted representation according to its own resource-specific semantics.

It is commonly used to create resources within a collection.

Example:

```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
```

Request body:

```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

Example response:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/101
```

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

The server generates the resource identifier and returns its location.

**Common use cases**

* Creating users.
* Creating products.
* Creating orders.
* Submitting payments.
* Uploading files.
* Triggering domain operations.

**Important characteristics**

* POST is not safe.
* POST is not generally idempotent.
* Repeating a POST request can create multiple resources or trigger repeated operations.
* POST is not restricted to resource creation.

For example:

```http
POST /api/orders
```

may create a new order.

A different POST request:

```http
POST /api/orders/501/cancellation
```

may initiate an order cancellation operation.

# 🗁 PUT Method

The PUT method requests that the target resource's state be created or replaced with the supplied representation, according to the target resource's semantics.

It is commonly used to replace an existing resource.

Example:

```http
PUT /api/users/101 HTTP/1.1
Host: api.example.com
Content-Type: application/json
```

Request body:

```json
{
  "name": "John Smith",
  "email": "john.smith@example.com",
  "active": true
}
```

The server processes the representation as the desired new state of the target resource.

Possible response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "id": 101,
  "name": "John Smith",
  "email": "john.smith@example.com",
  "active": true
}
```

A successful replacement can also return:

```http
HTTP/1.1 204 No Content
```

If the target resource does not exist, PUT can create it when the server's resource model permits that behavior.

**Important characteristics**

* PUT is not safe.
* PUT is idempotent.
* PUT generally represents replacement rather than partial modification.
* Repeating the same PUT request should produce the same intended resource state.

**Example of idempotency**

Initial request:

```http
PUT /api/products/201
Content-Type: application/json
```

```json
{
  "name": "Mechanical Keyboard",
  "price": 89.99
}
```

Repeating the same request does not increase the price repeatedly.

The final intended state remains:

```json
{
  "name": "Mechanical Keyboard",
  "price": 89.99
}
```

# 🗁 PATCH Method

The PATCH method applies partial modifications to a resource.

Unlike PUT, PATCH does not generally require sending a complete replacement representation.

Example:

```http
PATCH /api/users/101 HTTP/1.1
Host: api.example.com
Content-Type: application/json
```

Request body:

```json
{
  "name": "John Smith"
}
```

Only the specified field is modified, according to the API's PATCH semantics.

Example response:

```json
{
  "id": 101,
  "name": "John Smith",
  "email": "john@example.com",
  "active": true
}
```

**Common use cases**

* Updating a user's name.
* Changing product prices.
* Updating order status.
* Modifying selected account settings.
* Changing selected resource attributes.

**Important characteristics**

* PATCH is not safe.
* PATCH is not guaranteed to be idempotent.
* PATCH applies modifications rather than necessarily replacing the complete resource.
* The patch document format defines how modifications are interpreted.

**JSON Merge Patch**

One common PATCH format is JSON Merge Patch.

Example:

```http
PATCH /api/users/101
Content-Type: application/merge-patch+json
```

```json
{
  "name": "John Smith",
  "email": null
}
```

Under JSON Merge Patch semantics, `email: null` removes the corresponding member from the target JSON representation.

**JSON Patch**

Another format is JSON Patch.

It represents changes as an ordered sequence of operations.

Example:

```http
PATCH /api/users/101
Content-Type: application/json-patch+json
```

```json
[
  {
    "op": "replace",
    "path": "/name",
    "value": "John Smith"
  },
  {
    "op": "remove",
    "path": "/email"
  }
]
```

Common JSON Patch operations include:

* `add`
* `remove`
* `replace`
* `move`
* `copy`
* `test`

A PATCH request can be designed to be idempotent, but HTTP does not guarantee that every PATCH operation is idempotent.

For example, setting a field to a fixed value is generally idempotent:

```json
{
  "active": false
}
```

Incrementing a balance is not inherently idempotent:

```json
{
  "operation": "increment",
  "amount": 100
}
```

Repeating the same increment can produce a different result.

# 🗁 DELETE Method

The DELETE method requests the removal of the association between the target resource and its current functionality.

It is commonly used to delete a resource.

Example:

```http
DELETE /api/users/101 HTTP/1.1
Host: api.example.com
```

Possible response:

```http
HTTP/1.1 204 No Content
```

Another possible response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

```json
{
  "message": "User deleted successfully"
}
```

**Common use cases**

* Deleting users.
* Removing products.
* Deleting comments.
* Removing cart items.
* Deleting stored resources.

**Important characteristics**

* DELETE is not safe.
* DELETE is idempotent.
* Repeating a DELETE request should have the same intended effect as performing it once.

For example:

```http
DELETE /api/products/201
```

The first request may remove the product.

A repeated request may return `404 Not Found`, but the intended state remains that the resource is absent.

Idempotency does not require identical response codes for repeated requests.

# 🗁 OPTIONS Method

The OPTIONS method requests information about the communication options available for a target resource.

Example:

```http
OPTIONS /api/users HTTP/1.1
Host: api.example.com
```

Possible response:

```http
HTTP/1.1 204 No Content
Allow: GET, POST, OPTIONS
```

The `Allow` header communicates supported methods for the target resource.

**Common use cases**

* Discovering supported HTTP methods.
* Browser CORS preflight requests.
* Inspecting communication capabilities.

**CORS preflight example**

A browser may send:

```http
OPTIONS /api/users HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type, Authorization
```

The server may respond:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
```

This allows the browser to determine whether the cross-origin request is permitted by the server's CORS policy.

OPTIONS is safe and idempotent.

# 🗁 TRACE Method

The TRACE method performs a message loop-back test along the request path.

It asks the recipient to reflect the received request message for diagnostic purposes.

It is rarely used in ordinary application API development.

TRACE can expose sensitive information if enabled carelessly, so production servers commonly disable it.

# 🗁 CONNECT Method

The CONNECT method establishes a tunnel to the server identified by the request target.

It is commonly used by HTTP proxies to create tunnels for HTTPS communication.

Example:

```http
CONNECT example.com:443 HTTP/1.1
Host: example.com:443
```

If the proxy successfully establishes the tunnel, it can return:

```http
HTTP/1.1 200 Connection Established
```

The client and destination can then communicate through the established tunnel.

CONNECT is primarily relevant to proxy and network infrastructure rather than ordinary REST resource operations.

# 🗁 Safe HTTP Methods

A safe method is intended to be read-only from the client's perspective.

Safe methods do not request a change to the server's application state.

HTTP defines these methods as safe:

* GET.
* HEAD.
* OPTIONS.
* TRACE.

For example:

```http
GET /api/products/201
```

should retrieve product information without intentionally changing the product.

**Important distinction**

A safe request can still cause incidental effects, such as:

* Logging.
* Metrics collection.
* Cache updates.
* Auditing.
* Operational monitoring.

Safety concerns the intended application effect of the method, not the absence of every possible internal side effect.

# 🗁 Idempotent HTTP Methods

An HTTP method is idempotent when multiple identical requests have the same intended effect on server state as a single request.

HTTP defines these methods as idempotent:

* GET.
* HEAD.
* PUT.
* DELETE.
* OPTIONS.
* TRACE.

POST is generally not idempotent.

PATCH is not guaranteed to be idempotent.

**Example: Idempotent PUT**

```http
PUT /api/products/201
Content-Type: application/json
```

```json
{
  "price": 99.99
}
```

Repeated requests set the price to the same value.

**Example: Non-idempotent POST**

```http
POST /api/orders
Content-Type: application/json
```

```json
{
  "productId": 201,
  "quantity": 1
}
```

If the server creates a new order for every request, repeating the request can create duplicate orders.

**Important distinction**

Idempotency describes the intended effect on server state, not whether repeated requests return identical responses.

For example, the first DELETE request may return `204`, while a subsequent request may return `404`.

Both can be consistent with DELETE's idempotent semantics.

# 🗁 Safe vs Idempotent

These concepts are related but not interchangeable.

| Property | Safe | Idempotent |
| --- | --- | --- |
| Meaning | Intended not to change application state | Repetition has the same intended effect |
| Focus | Read-only intent | Repeated request behavior |
| Example | GET | PUT |
| Can modify state? | Not intentionally | Yes |

Consider the following methods:

| Method | Safe | Idempotent |
| --- | --- | --- |
| GET | Yes | Yes |
| HEAD | Yes | Yes |
| POST | No | Generally no |
| PUT | No | Yes |
| PATCH | No | Not guaranteed |
| DELETE | No | Yes |
| OPTIONS | Yes | Yes |
| TRACE | Yes | Yes |

PUT and DELETE demonstrate why safety and idempotency are different.

Both can modify server state, but repeating the same request should have the same intended effect.

# 🗁 PUT vs PATCH

PUT and PATCH are frequently confused.

Both can modify a resource, but their intended semantics differ.

**PUT**

Replaces the target resource's state with the supplied representation.

Example:

Existing resource:

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com",
  "active": true
}
```

Request:

```http
PUT /api/users/101
Content-Type: application/json
```

```json
{
  "name": "John Smith",
  "email": "john.smith@example.com",
  "active": true
}
```

The supplied representation describes the desired replacement state.

**PATCH**

Applies partial modifications to the target resource.

Example:

```http
PATCH /api/users/101
Content-Type: application/merge-patch+json
```

```json
{
  "name": "John Smith"
}
```

Only the specified property is modified under JSON Merge Patch semantics.

| Feature | PUT | PATCH |
| --- | --- | --- |
| Purpose | Replace resource state | Apply partial modifications |
| Complete representation | Generally expected | Not required |
| Idempotent | Yes | Not guaranteed |
| Typical use | Full update | Partial update |

The actual behavior of PUT and PATCH should be clearly documented by the API.

# 🗁 POST vs PUT

POST and PUT can both result in resource creation, but they have different semantics.

**POST**

The target resource processes the submitted representation.

Example:

```http
POST /api/users
```

The collection typically assigns a new identifier.

**PUT**

The client identifies the target resource through its URI and requests that its state be created or replaced.

Example:

```http
PUT /api/users/101
```

The client knows the intended resource identifier.

| Feature | POST | PUT |
| --- | --- | --- |
| Target | Often a collection or processing resource | Specific target resource |
| Identifier | Commonly assigned by server | Specified by target URI |
| Typical purpose | Submit or create | Create or replace |
| Idempotent | Generally no | Yes |

# 🗁 Idempotency Keys for POST Requests

Some POST operations need protection against duplicate processing.

For example, a payment request should not charge a customer multiple times because a client retries after a network timeout.

An API can support idempotency keys.

Example:

```http
POST /api/payments HTTP/1.1
Content-Type: application/json
Idempotency-Key: 7b2c4a90-6d1f-4f12-a812-123456789abc
```

```json
{
  "orderId": 501,
  "amount": 99.99,
  "currency": "USD"
}
```

The server stores the key alongside the result of the operation.

If the same request is submitted again with the same key, the server can return the previously recorded result instead of processing the payment again.

A robust implementation should:

* Scope keys appropriately, such as by authenticated account.
* Store the result or operation state durably.
* Handle concurrent requests using the same key.
* Define key expiration.
* Detect reuse of a key with a different request payload.
* Ensure the underlying business operation is protected against duplicate execution.

An idempotency key is an application-level mechanism. It does not change POST's HTTP method semantics.

# 🗁 HTTP Method Selection Guide

Choose an HTTP method according to the intended operation.

| Requirement | Recommended Method |
| --- | --- |
| Retrieve all users | GET |
| Retrieve one user | GET |
| Check resource metadata | HEAD |
| Create a user in a collection | POST |
| Submit an order | POST |
| Replace a user representation | PUT |
| Create or replace a known resource | PUT |
| Update selected user properties | PATCH |
| Delete a user | DELETE |
| Discover supported methods | OPTIONS |
| Establish an HTTP proxy tunnel | CONNECT |

# 🗁 Implementing HTTP Methods with Express

Express provides methods for defining HTTP route handlers.

Example:

```javascript
import express from "express";

const app = express();

app.use(express.json());

let users = [
  {
    id: 1,
    name: "John Doe",
    email: "john@example.com",
  },
];

// GET
app.get("/api/users", (req, res) => {
  res.status(200).json(users);
});

// GET by ID
app.get("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const user = users.find((item) => item.id === id);

  if (!user) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  res.status(200).json(user);
});

// POST
app.post("/api/users", (req, res) => {
  const { name, email } = req.body;

  if (
    typeof name !== "string" ||
    name.trim() === "" ||
    typeof email !== "string" ||
    email.trim() === ""
  ) {
    return res.status(400).json({
      message: "Valid name and email are required",
    });
  }

  const user = {
    id: Math.max(0, ...users.map((item) => item.id)) + 1,
    name: name.trim(),
    email: email.trim(),
  };

  users.push(user);

  res
    .status(201)
    .location(`/api/users/${user.id}`)
    .json(user);
});

// PUT
app.put("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);
  const { name, email } = req.body;

  if (
    !Number.isInteger(id) ||
    typeof name !== "string" ||
    name.trim() === "" ||
    typeof email !== "string" ||
    email.trim() === ""
  ) {
    return res.status(400).json({
      message: "Valid ID, name, and email are required",
    });
  }

  const index = users.findIndex((item) => item.id === id);

  const updatedUser = {
    id,
    name: name.trim(),
    email: email.trim(),
  };

  if (index === -1) {
    users.push(updatedUser);

    return res
      .status(201)
      .location(`/api/users/${id}`)
      .json(updatedUser);
  }

  users[index] = updatedUser;

  res.status(200).json(updatedUser);
});

// PATCH
app.patch("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const user = users.find((item) => item.id === id);

  if (!user) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  const { name, email } = req.body;

  if (
    name !== undefined &&
    (typeof name !== "string" || name.trim() === "")
  ) {
    return res.status(400).json({
      message: "Name must be a non-empty string",
    });
  }

  if (
    email !== undefined &&
    (typeof email !== "string" || email.trim() === "")
  ) {
    return res.status(400).json({
      message: "Email must be a non-empty string",
    });
  }

  if (name !== undefined) {
    user.name = name.trim();
  }

  if (email !== undefined) {
    user.email = email.trim();
  }

  res.status(200).json(user);
});

// DELETE
app.delete("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const index = users.findIndex((item) => item.id === id);

  if (index === -1) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  users.splice(index, 1);

  res.status(204).end();
});

// HEAD
app.head("/api/users", (req, res) => {
  res.status(200).end();
});

// OPTIONS
app.options("/api/users", (req, res) => {
  res.set("Allow", "GET, HEAD, POST, OPTIONS");
  res.status(204).end();
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

This example uses an in-memory array to demonstrate HTTP method behavior.

The PUT handler illustrates creation or replacement at a known resource URI. The PATCH handler demonstrates partial modification.

A production API should use persistent storage, comprehensive schema validation, authentication, authorization, and centralized error handling.

# 🗁 Testing HTTP Methods with cURL

**GET**

```bash
curl -i http://localhost:3000/api/users
```

**HEAD**

```bash
curl -I http://localhost:3000/api/users
```

**POST**

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com"}'
```

**PUT**

```bash
curl -i -X PUT http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Smith","email":"jane.smith@example.com"}'
```

**PATCH**

```bash
curl -i -X PATCH http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Updated"}'
```

**DELETE**

```bash
curl -i -X DELETE http://localhost:3000/api/users/1
```

**OPTIONS**

```bash
curl -i -X OPTIONS http://localhost:3000/api/users
```

The `-i` option displays response headers alongside the response body.

The `-I` option performs a HEAD request and displays response headers.

# 🗁 HTTP Method Best Practices

* Use GET only for retrieval operations.
* Use POST for resource creation and operations that require target-specific processing.
* Use PUT for resource replacement or creation at a known target URI.
* Use PATCH for partial resource modifications.
* Use DELETE for resource removal.
* Use HEAD when response metadata is needed without the body.
* Use OPTIONS to expose supported communication options.
* Preserve safe and idempotent method semantics.
* Use idempotency keys for operations such as payment creation when appropriate.
* Validate request bodies and parameters.
* Return meaningful HTTP status codes.
* Document the expected request and response formats.
* Protect state-changing operations with appropriate authentication and authorization.

# 🗁 Common HTTP Method Mistakes

**Using GET for state-changing operations**

Avoid:

```http
GET /api/users/101/delete
```

GET requests can be triggered by browsers, crawlers, prefetching systems, and caching infrastructure.

Use DELETE instead.

**Using PUT for partial updates without clear semantics**

If the endpoint expects only selected fields, PATCH is usually more appropriate.

**Assuming PATCH is always idempotent**

PATCH operations can have different semantics. Repeated requests may produce additional changes.

**Assuming DELETE must return the same response every time**

Idempotency concerns the intended state change, not identical response messages or status codes.

**Using POST for every operation**

POST is flexible, but HTTP methods communicate important semantics. Choose the method that best describes the intended operation.

**Ignoring method support**

APIs should respond appropriately when clients use unsupported methods. HTTP 405 Method Not Allowed is generally appropriate when the method is recognized but not supported for the target resource. The response should include an `Allow` header describing supported methods.

# 🗁 Practical Exercises

**Exercise: Identify HTTP Methods**

Choose an appropriate HTTP method for each operation:

* Retrieve all products.
* Retrieve one product.
* Create a product.
* Replace a product.
* Update only a product's price.
* Delete a product.
* Check whether a resource exists.
* Discover supported methods.

**Exercise: Understand Safe and Idempotent Methods**

Classify the following methods:

* GET.
* POST.
* PUT.
* PATCH.
* DELETE.
* HEAD.

Explain why PUT and DELETE are idempotent but not safe.

**Exercise: Compare PUT and PATCH**

Create an existing user resource.

Then implement:

* A PUT endpoint that replaces the resource.
* A PATCH endpoint that modifies selected properties.

Test both endpoints with incomplete and repeated requests.

**Exercise: Implement an Order API**

Build endpoints for:

* Creating orders.
* Retrieving orders.
* Updating order details.
* Canceling orders.
* Deleting orders where permitted.

Consider which operations need idempotency protection.

**Exercise: Test HTTP Method Behavior**

Use Postman, Insomnia, or cURL to inspect:

* Request methods.
* Request headers.
* Response status codes.
* Response headers.
* Response bodies.
* Repeated request behavior.

# 🗁 Key Takeaways

* HTTP methods describe the intended operation on a target resource.
* GET retrieves resource representations.
* HEAD retrieves metadata without a response body.
* POST submits data for resource-specific processing.
* PUT creates or replaces a resource at a known target URI.
* PATCH applies partial modifications.
* DELETE requests resource removal.
* OPTIONS discovers communication options.
* CONNECT establishes a tunnel through a proxy.
* TRACE performs a diagnostic loop-back operation.
* Safe methods are intended to be read-only.
* Idempotent methods have the same intended effect when repeated.
* PUT and DELETE are idempotent but not safe.
* PATCH is not guaranteed to be idempotent.
* Correct HTTP method selection makes APIs predictable and easier to integrate with.
