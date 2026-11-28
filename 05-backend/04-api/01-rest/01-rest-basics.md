# REST API Basics

REST (Representational State Transfer) is an architectural style for designing network-based applications.

It provides a set of principles for building APIs that allow clients and servers to communicate through standardized interfaces.

REST APIs commonly use HTTP as their communication protocol.

For example, an e-commerce application might expose the following endpoints:

```http
GET    /api/products
GET    /api/products/101
POST   /api/products
PUT    /api/products/101
PATCH  /api/products/101
DELETE /api/products/101
```

These endpoints allow clients to retrieve, create, update, and delete products.

REST is widely used in:

* Web application backends.
* Mobile application backends.
* Public developer APIs.
* Microservices communication.
* Internal enterprise systems.
* Third-party integrations.

# 🗁 What Is REST?

REST stands for Representational State Transfer.

It was introduced by Roy Fielding in his doctoral dissertation, published in 2000.

REST is not a protocol, programming language, framework, or library. It is an architectural style that defines constraints for designing distributed systems.

A RESTful API follows REST architectural constraints to provide a consistent interface between clients and servers.

The central idea is that an application exposes resources, and clients interact with those resources through representations.

For example:

```text
Resource: User
Resource Identifier: /api/users/101

Representation:

{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

The client does not directly access the server's internal objects or database records. Instead, it interacts with representations of resources through the API.

# 🗁 Understanding Resources

A resource is any identifiable piece of information or entity that an API exposes.

Examples include:

* Users.
* Products.
* Orders.
* Categories.
* Payments.
* Comments.
* Articles.
* Files.

Each resource should have a meaningful identifier.

Example:

```http
/api/users
/api/users/101
/api/products
/api/products/201
/api/orders/501
```

A resource can have multiple representations, such as JSON or XML.

Most modern web APIs use JSON as their primary representation format.

# 🗁 Understanding Resource Representations

A representation describes the state of a resource in a format that can be transferred between a client and server.

For example, a product resource might be represented as JSON:

```json
{
  "id": 201,
  "name": "Mechanical Keyboard",
  "price": 79.99,
  "currency": "USD",
  "inStock": true
}
```

The representation contains information about the resource rather than exposing its internal implementation.

A server may change its database schema or internal business logic without necessarily changing the API representation.

This separation allows backend implementations to evolve independently of clients.

# 🗁 Understanding REST Architecture

REST follows a client-server architectural model.

The client requests resources or performs operations through an API. The server processes requests and returns responses.

```text
       Client Application
       (Browser / Mobile)
                |
                | HTTP Request
                v
          REST API Server
                |
                v
         Request Processing
                |
                v
          Business Logic
                |
                v
             Database
                |
                v
          Response Data
                |
                v
       Client Application
```

The client and server have separate responsibilities.

**Client responsibilities**

* Initiate requests.
* Provide request parameters.
* Send data when required.
* Process server responses.
* Display information to users.

**Server responsibilities**

* Receive requests.
* Validate incoming data.
* Authenticate and authorize clients.
* Execute business logic.
* Access data sources.
* Return appropriate responses.

This separation allows client and server applications to evolve independently.

# 🗁 REST Architectural Constraints

REST defines six architectural constraints.

A system that follows these constraints is considered RESTful.

# 🗁 Client-Server Architecture

The client and server must have separate responsibilities.

The client handles the user interface and user interaction, while the server manages resources and business logic.

Example:

```text
React Application
       |
       | HTTP Request
       v
Node.js REST API
       |
       v
PostgreSQL Database
```

The frontend does not need to know how the backend stores or processes data.

Similarly, the backend does not need to know how the frontend renders its interface.

**Benefits:**

* Independent development.
* Better separation of concerns.
* Easier maintenance.
* Independent deployment.
* Improved flexibility.

# 🗁 Statelessness

REST requires each request to contain all the information necessary for the server to understand and process that request.

The server must not depend on stored client session context from previous requests to interpret the current request.

For example, a client can send an access token with every protected request:

```http
GET /api/profile
Authorization: Bearer eyJhbGciOi...
```

The server validates the token and determines the client's identity and permissions.

A subsequent request must also provide the necessary authentication information.

**Important distinction:**

Statelessness does not mean the server cannot store data.

A server can maintain:

* User records.
* Orders.
* Shopping carts.
* Database transactions.
* Application configuration.
* Cached data.

It means that the server does not rely on client-specific session state stored between requests to understand their meaning.

**Benefits:**

* Easier horizontal scaling.
* Reduced server-side session dependency.
* Better request independence.
* Simplified load balancing.

# 🗁 Cacheability

REST responses should indicate whether they can be cached.

Caching allows clients, proxies, and intermediary systems to reuse previously retrieved responses instead of repeatedly requesting the same information.

Example:

```http
HTTP/1.1 200 OK
Cache-Control: public, max-age=3600
Content-Type: application/json
```

This response indicates that it may be stored by shared caches and reused for up to one hour, subject to the caching rules.

For sensitive or user-specific data:

```http
Cache-Control: private, no-store
```

This prevents storage by private and shared HTTP caches.

**Benefits:**

* Reduced server workload.
* Lower network traffic.
* Faster responses.
* Improved scalability.

Caching policies must reflect the sensitivity and freshness requirements of the resource.

# 🗁 Uniform Interface

REST requires a consistent interface between clients and servers.

The uniform interface constraint is one of the most important REST principles.

It includes four architectural concepts.

**Resource identification**

Resources are identified through URLs.

```http
/api/users/101
/api/products/201
/api/orders/501
```

**Manipulation through representations**

Clients interact with resources by exchanging representations.

For example:

```http
PATCH /api/products/201
Content-Type: application/json
```

```json
{
  "price": 89.99
}
```

**Self-descriptive messages**

Requests and responses should provide enough information to explain how they should be interpreted.

HTTP methods, status codes, headers, and media types contribute to this.

Example:

```http
HTTP/1.1 200 OK
Content-Type: application/json
```

**Hypermedia as the engine of application state (HATEOAS)**

Responses can include links that guide clients toward related resources and available actions.

Example:

```json
{
  "id": 501,
  "status": "processing",
  "links": {
    "self": "/api/orders/501",
    "customer": "/api/users/101",
    "cancel": "/api/orders/501/cancellation"
  }
}
```

The client can discover related actions through the response rather than relying entirely on predefined URLs.

HATEOAS is part of the REST architectural model, although many APIs commonly described as RESTful implement only some aspects of it.

# 🗁 Layered System

A REST architecture can contain multiple intermediary layers between the client and the origin server.

For example:

```text
       Client Application
                |
                v
          CDN / Cache
                |
                v
         Load Balancer
                |
                v
          API Gateway
                |
                v
          REST Server
                |
                v
             Database
```

The client does not necessarily need to know which intermediary components handle its request.

**Benefits:**

* Improved scalability.
* Better security boundaries.
* Centralized routing.
* Caching and traffic management.
* Easier infrastructure management.

# 🗁 Code on Demand

Code on Demand is an optional REST constraint.

It allows a server to transfer executable code to a client to extend its functionality.

For example, a server might deliver JavaScript that runs in a browser.

```html
<script src="/scripts/application.js"></script>
```

The browser downloads and executes the JavaScript.

This constraint is optional because many REST APIs do not transfer executable code as part of their normal API interactions.

# 🗁 Understanding HTTP in REST

REST APIs commonly use HTTP to exchange requests and responses.

An HTTP request contains:

* HTTP method.
* Request target.
* Headers.
* Optional message body.

Example:

```http
POST /api/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json

{
  "name": "John Doe",
  "email": "john@example.com"
}
```

The server processes the request and returns an HTTP response.

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/users/101

{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

The response contains:

* HTTP status code.
* Response headers.
* Optional response body.

# 🗁 Understanding RESTful URL Structure

REST APIs generally use resource-oriented URLs.

A common structure is:

```text
https://api.example.com/api/v1/resources/{resourceId}
```

Example:

```http
GET /api/v1/users
GET /api/v1/users/101
GET /api/v1/users/101/orders
```

Recommended naming practices:

* Use nouns to represent resources.
* Prefer plural resource collection names.
* Use consistent naming conventions.
* Use path parameters to identify individual resources.
* Use query parameters for filtering and pagination.
* Avoid exposing internal database implementation details.
* Avoid unnecessary verbs in resource URLs.

Prefer:

```http
GET /api/users
POST /api/orders
DELETE /api/products/201
```

Avoid:

```http
GET /api/getUsers
POST /api/createOrder
GET /api/deleteProduct/201
```

HTTP methods should express the intended operation rather than embedding actions into resource names.

# 🗁 Understanding REST HTTP Methods

HTTP methods describe the intended operation on a resource.

| Method | Purpose | Example |
| --- | --- | --- |
| GET | Retrieve resources | `GET /api/users` |
| POST | Create or process a resource | `POST /api/users` |
| PUT | Replace a resource | `PUT /api/users/101` |
| PATCH | Partially modify a resource | `PATCH /api/users/101` |
| DELETE | Remove a resource | `DELETE /api/users/101` |

Two important HTTP properties are:

**Safe methods**

A safe method is intended not to change the server's application state.

GET is safe. HEAD and OPTIONS are also defined as safe methods.

**Idempotent methods**

An idempotent method produces the same intended effect when the same request is performed multiple times.

GET, HEAD, PUT, DELETE, OPTIONS, and TRACE are defined as idempotent.

POST is not generally idempotent.

PATCH is not guaranteed to be idempotent, although a particular PATCH operation can be designed to be idempotent.

For example, replacing a product's price with a fixed value through PUT is idempotent:

```http
PUT /api/products/201
Content-Type: application/json

{
  "name": "Mechanical Keyboard",
  "price": 89.99
}
```

Repeating the same request does not repeatedly increase the price.

# 🗁 Understanding REST Status Codes

HTTP status codes describe the result of a request.

Common categories include:

| Category | Meaning |
| --- | --- |
| 1xx | Informational |
| 2xx | Successful |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Common examples:

| Status | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 301 | Moved Permanently |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

Selecting an appropriate status code makes an API easier to understand and integrate with.

# 🗁 Understanding REST Request and Response Formats

REST APIs can use different media types.

JSON is the most common format for modern web APIs.

Example request:

```http
POST /api/products HTTP/1.1
Content-Type: application/json
Accept: application/json

{
  "name": "Mechanical Keyboard",
  "price": 79.99
}
```

Example response:

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 201,
  "name": "Mechanical Keyboard",
  "price": 79.99
}
```

The `Content-Type` header describes the media type of the message body.

The `Accept` header indicates which response media types the client can process.

Common media types include:

| Media Type | Purpose |
| --- | --- |
| `application/json` | JSON data |
| `application/xml` | XML data |
| `text/plain` | Plain text |
| `text/html` | HTML documents |
| `multipart/form-data` | Multipart form submissions |
| `application/octet-stream` | Binary data |

# 🗁 REST API Example with Node.js and Express

The following example demonstrates a small REST API using Express.

Install Express:

```bash
npm install express
```

Create `server.js`:

```javascript
import express from "express";

const app = express();

app.use(express.json());

const users = [
  {
    id: 1,
    name: "John Doe",
    email: "john@example.com",
  },
];

// Retrieve all users
app.get("/api/users", (req, res) => {
  res.status(200).json(users);
});

// Retrieve a user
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

// Create a user
app.post("/api/users", (req, res) => {
  const { name, email } = req.body;

  if (!name || !email) {
    return res.status(400).json({
      message: "Name and email are required",
    });
  }

  const user = {
    id: users.length + 1,
    name,
    email,
  };

  users.push(user);

  res.status(201).json(user);
});

// Update a user
app.patch("/api/users/:id", (req, res) => {
  const id = Number(req.params.id);

  const user = users.find((item) => item.id === id);

  if (!user) {
    return res.status(404).json({
      message: "User not found",
    });
  }

  const { name, email } = req.body;

  if (name !== undefined) {
    user.name = name;
  }

  if (email !== undefined) {
    user.email = email;
  }

  res.status(200).json(user);
});

// Delete a user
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

app.listen(3000, () => {
  console.log("Server running on http://localhost:3000");
});
```

Because this example uses ES modules, configure the project with:

```json
{
  "type": "module",
  "scripts": {
    "start": "node server.js"
  }
}
```

Run the server:

```bash
npm start
```

Test the endpoints using Postman, Insomnia, or curl.

Retrieve users:

```bash
curl http://localhost:3000/api/users
```

Create a user:

```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com"}'
```

Update a user:

```bash
curl -X PATCH http://localhost:3000/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Smith"}'
```

Delete a user:

```bash
curl -X DELETE http://localhost:3000/api/users/1
```

This example uses an in-memory array for simplicity. Real applications should use persistent storage, proper input validation, centralized error handling, and appropriate authentication and authorization.

# 🗁 REST vs RESTful API

These terms are closely related but have slightly different meanings.

| Term | Meaning |
| --- | --- |
| REST | An architectural style |
| REST API | An API designed using REST principles |
| RESTful API | An API that conforms to REST architectural constraints |

In everyday development, REST API and RESTful API are frequently used interchangeably.

However, strict REST conformance requires more than using JSON, HTTP methods, and resource-oriented URLs.

# 🗁 REST vs GraphQL vs WebSocket

These technologies support different API communication requirements.

| Feature | REST | GraphQL | WebSocket |
| --- | --- | --- | --- |
| Communication | HTTP request-response | Usually HTTP request-response | Persistent bidirectional connection |
| Data access | Resource-oriented | Query-oriented | Message-oriented |
| Data selection | Defined by endpoints | Selected by client queries | Defined by application messages |
| Real-time support | Requires additional mechanisms | Subscriptions | Native bidirectional communication |
| Typical use | CRUD APIs | Flexible data APIs | Real-time applications |

They are not necessarily competing technologies. A single application can use REST for standard operations, GraphQL for flexible data queries, and WebSockets for real-time communication.

# 🗁 REST API Best Practices

Follow these practices when designing REST APIs:

* Use meaningful resource names.
* Use HTTP methods according to their semantics.
* Return appropriate status codes.
* Keep response structures consistent.
* Validate all incoming data.
* Use authentication and authorization where required.
* Implement pagination for large collections.
* Support filtering and sorting where useful.
* Use HTTPS in production.
* Avoid exposing sensitive information.
* Apply appropriate caching policies.
* Handle errors consistently.
* Document endpoints and request formats.
* Maintain backward compatibility.
* Test successful and unsuccessful request scenarios.

# 🗁 Common REST API Mistakes

**Using verbs in resource URLs**

Avoid:

```http
GET /api/getUsers
POST /api/createProduct
```

Prefer:

```http
GET /api/users
POST /api/products
```

**Using incorrect HTTP methods**

Avoid using GET to create, update, or delete resources.

Use methods according to their intended semantics.

**Returning success status for every request**

Do not return HTTP 200 for missing resources, invalid requests, or server failures.

Use appropriate status codes.

**Ignoring validation**

Never assume client-provided data is valid or trustworthy.

Validate request parameters, headers, and message bodies.

**Exposing internal errors**

Avoid returning database credentials, stack traces, internal paths, or implementation details to clients.

**Returning unbounded collections**

Avoid returning thousands of records without pagination or another appropriate limit.

**Mixing authentication with authorization**

A successfully authenticated user is not automatically allowed to access every resource.

# 🗁 Practical Exercises

**Exercise: Design a User API**

Design endpoints for:

* Retrieving all users.
* Retrieving one user.
* Creating a user.
* Replacing a user.
* Updating selected user fields.
* Deleting a user.

**Exercise: Design a Product API**

Create resource-oriented endpoints for:

* Product collections.
* Individual products.
* Product categories.
* Product reviews.
* Product inventory.

**Exercise: Implement an Express REST API**

Build an API with:

* GET.
* POST.
* PUT.
* PATCH.
* DELETE.
* Appropriate status codes.
* Request validation.
* Consistent error responses.

**Exercise: Test REST Constraints**

Evaluate your API against the REST architectural constraints:

* Client-server separation.
* Statelessness.
* Cacheability.
* Uniform interface.
* Layered system.
* Optional code on demand.

# 🗁 Key Takeaways

* REST is an architectural style, not a communication protocol.
* REST APIs commonly use HTTP for client-server communication.
* Resources represent identifiable application entities.
* Resource representations transfer information between clients and servers.
* REST emphasizes client-server separation and stateless communication.
* Cacheability improves performance and scalability.
* A uniform interface promotes consistency and discoverability.
* HTTP methods describe operations on resources.
* HTTP status codes communicate request outcomes.
* REST can coexist with GraphQL and WebSocket APIs.
* Good REST API design prioritizes consistency, security, reliability, and maintainability.
