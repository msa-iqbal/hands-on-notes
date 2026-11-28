# API Resource Design

API resource design is the process of organizing application data and functionality into meaningful resources that clients can access through an API.

In RESTful API design, a resource represents a logical entity or collection of entities within an application.

Examples include:

* Users.
* Products.
* Orders.
* Categories.
* Payments.
* Comments.
* Documents.
* Organizations.

A well-designed API exposes these resources through predictable URLs and standard HTTP methods.

For example:

```text
GET    /api/v1/users
GET    /api/v1/users/101
POST   /api/v1/users
PATCH  /api/v1/users/101
DELETE /api/v1/users/101
```

These endpoints provide a consistent interface for interacting with user resources.

Good resource design makes APIs easier to understand, consume, maintain, document, and extend.

# 🗁 What Is an API Resource?

A resource is an identifiable piece of application information or functionality.

Consider an e-commerce application.

Its primary resources might include:

```text
Users
Products
Categories
Orders
Payments
Reviews
Addresses
```

Each resource represents a business concept.

For example, a product resource might look like:

```json
{
  "id": "product-101",
  "name": "Mechanical Keyboard",
  "price": 85.5,
  "currency": "USD",
  "categoryId": "category-10",
  "createdAt": "2026-11-22T08:00:00.000Z"
}
```

The API provides operations for retrieving and managing this resource.

A resource is not necessarily a database table. It is an API-level representation of a business concept.

An API can combine multiple database tables into one resource or expose a resource that does not directly correspond to a single table.

# 🗁 Resource-Oriented Design

REST APIs should generally be designed around resources rather than individual actions.

Prefer resource-oriented URLs:

```http
GET /api/v1/orders
GET /api/v1/orders/101
POST /api/v1/orders
PATCH /api/v1/orders/101
DELETE /api/v1/orders/101
```

Avoid designing every endpoint as an action:

```http
GET /api/v1/getOrders
POST /api/v1/createOrder
POST /api/v1/updateOrder
POST /api/v1/deleteOrder
```

The first approach uses HTTP methods to communicate the intended operation.

The second approach places action names directly in URLs and duplicates information already represented by HTTP methods.

This does not mean every API operation must be expressed as simple CRUD. Some domain operations are naturally action-oriented and can be modeled explicitly when appropriate.

# 🗁 Naming Resources

Resource names should be clear, predictable, and consistent.

Common conventions include:

* Use nouns instead of verbs.
* Prefer plural collection names.
* Use lowercase letters.
* Use hyphens for multiword resource names.
* Maintain consistent naming across endpoints.
* Avoid unnecessary abbreviations.

Recommended examples:

```http
GET /api/v1/users
GET /api/v1/products
GET /api/v1/order-items
GET /api/v1/payment-methods
```

Avoid inconsistent naming:

```http
GET /api/v1/user
GET /api/v1/products
GET /api/v1/orderItems
GET /api/v1/payment_methods
```

Plural collection names are a common convention, although consistency is more important than any particular naming preference.

# 🗁 Collections and Individual Resources

A collection represents multiple resources.

An individual resource represents one specific item.

For example:

```http
GET /api/v1/products
```

Returns a collection:

```json
{
  "data": [
    {
      "id": "product-101",
      "name": "Keyboard"
    },
    {
      "id": "product-102",
      "name": "Mouse"
    }
  ]
}
```

An individual resource can be retrieved using its identifier:

```http
GET /api/v1/products/product-101
```

Response:

```json
{
  "data": {
    "id": "product-101",
    "name": "Keyboard"
  }
}
```

The collection endpoint and individual resource endpoint should use the same resource name.

# 🗁 Resource Identifiers

Every individually addressable resource should have a stable identifier.

Common identifier formats include:

**Integer identifiers**

```text
/users/101
/products/205
/orders/9001
```

**UUID identifiers**

```text
/users/550e8400-e29b-41d4-a716-446655440000
```

**Human-readable identifiers**

```text
/products/mechanical-keyboard
/articles/api-design-guide
```

The identifier should uniquely identify the resource within its defined scope.

UUIDs are useful when identifiers need to be generated across distributed systems without relying on a central sequence.

Human-readable slugs can improve readability but may change when resource names change. If slugs are used as identifiers, define how changes and historical URLs are handled.

Avoid exposing sensitive internal database identifiers when doing so creates unnecessary information disclosure or security concerns.

An identifier is not an authorization mechanism. Every request must still verify that the authenticated caller has permission to access the requested resource.

# 🗁 Nested Resources

Nested resources represent relationships between resources.

For example, an order belongs to a user.

A nested endpoint can expose the user's orders:

```http
GET /api/v1/users/101/orders
```

A specific order belonging to that user can be addressed as:

```http
GET /api/v1/users/101/orders/5001
```

Other examples:

```http
GET /api/v1/products/101/reviews
GET /api/v1/categories/10/products
GET /api/v1/organizations/20/members
GET /api/v1/projects/30/tasks
```

Nested resources can make relationships easier to understand.

However, excessive nesting creates complicated URLs.

Avoid structures such as:

```http
GET /api/v1/organizations/10/projects/20/tasks/30/comments/40
```

A deeply nested URL often makes the endpoint difficult to maintain.

# 🗁 When to Use Nested Resources

Use nested resources when the parent-child relationship is important to the requested operation.

For example:

```http
GET /api/v1/users/101/orders
```

This clearly communicates that the client wants orders associated with a particular user.

For independently addressable resources, consider a top-level endpoint:

```http
GET /api/v1/orders/5001
```

This allows an order to be retrieved without requiring its parent identifier.

A practical API may support both:

```http
GET /api/v1/users/101/orders
GET /api/v1/orders/5001
```

When supporting both, define consistent authorization and representation rules.

# 🗁 Resource Relationships

Resources often have relationships such as:

* One-to-one.
* One-to-many.
* Many-to-many.

Consider the following relationships:

```text
User
 |
 +---- Addresses

User
 |
 +---- Orders
          |
          +---- Order Items
                    |
                    +---- Product

Product
 |
 +---- Reviews
```

An API can represent relationships using nested objects, identifiers, or links.

**Nested representation**

```json
{
  "id": "order-101",
  "status": "processing",
  "user": {
    "id": "user-101",
    "name": "Alice"
  }
}
```

**Identifier representation**

```json
{
  "id": "order-101",
  "status": "processing",
  "userId": "user-101"
}
```

**Link representation**

```json
{
  "id": "order-101",
  "status": "processing",
  "links": {
    "self": "/api/v1/orders/order-101",
    "user": "/api/v1/users/user-101"
  }
}
```

Each approach has different trade-offs.

Nested representations reduce additional requests but can produce large responses.

Identifier representations are compact but may require additional requests to retrieve related resources.

Links make relationships discoverable and can support hypermedia-driven APIs.

# 🗁 Avoiding Excessive Nesting

A deeply nested response can create unnecessary payload size and tight coupling.

For example:

```json
{
  "id": "order-101",
  "user": {
    "id": "user-101",
    "addresses": [
      {
        "id": "address-101",
        "orders": [
          {
            "id": "order-101",
            "items": []
          }
        ]
      }
    ]
  }
}
```

A simpler response may be more appropriate:

```json
{
  "id": "order-101",
  "userId": "user-101",
  "status": "processing"
}
```

Expose related information according to actual client requirements.

# 🗁 Collection Operations

Collections commonly support several operations.

**Retrieve all resources**

```http
GET /api/v1/products
```

**Create a resource**

```http
POST /api/v1/products
Content-Type: application/json
```

```json
{
  "name": "Mechanical Keyboard",
  "price": 85.5
}
```

**Retrieve one resource**

```http
GET /api/v1/products/product-101
```

**Update a resource**

```http
PUT /api/v1/products/product-101
```

**Partially update a resource**

```http
PATCH /api/v1/products/product-101
```

**Delete a resource**

```http
DELETE /api/v1/products/product-101
```

The exact semantics of these operations should follow HTTP method conventions.

# 🗁 Subresources and Relationships

Some operations concern a relationship rather than an entire resource.

For example, assigning a user to a project.

Possible resource-oriented designs include:

```http
POST /api/v1/projects/project-101/members
```

Request:

```json
{
  "userId": "user-101"
}
```

Alternatively, the relationship itself can be exposed as a resource:

```http
POST /api/v1/project-memberships
```

Request:

```json
{
  "projectId": "project-101",
  "userId": "user-101"
}
```

The second approach is useful when the relationship has its own attributes, such as:

* Role.
* Membership status.
* Joined date.
* Invitation status.
* Permissions.

Example relationship resource:

```json
{
  "id": "membership-101",
  "projectId": "project-101",
  "userId": "user-101",
  "role": "editor",
  "status": "active"
}
```

# 🗁 Modeling Domain Actions

Not every business operation is a simple CRUD operation.

Examples include:

* Approving an order.
* Publishing an article.
* Canceling a subscription.
* Transferring funds.
* Completing a payment.

These operations can be represented using domain-specific resources or explicit action endpoints.

For example:

```http
POST /api/v1/orders/order-101/cancellation
```

Or:

```http
POST /api/v1/orders/order-101/cancel
```

Another approach is to model the operation as a resource:

```http
POST /api/v1/orders/order-101/cancellations
```

The appropriate design depends on the business domain and whether the operation creates a separately identifiable record.

For example, a payment refund is often better represented as a refund resource:

```http
POST /api/v1/payments/payment-101/refunds
```

This makes the refund independently addressable and allows the API to expose its status and history.

Avoid forcing every domain operation into generic CRUD endpoints when doing so makes business behavior unclear.

# 🗁 Resource State and Lifecycle

Resources often move through defined states during their lifecycle.

An order might have:

```text
pending
  |
  v
confirmed
  |
  v
processing
  |
  v
shipped
  |
  v
delivered
```

Some transitions may lead to alternative states:

```text
pending
  |
  +----> cancelled

confirmed
  |
  +----> cancelled
```

The API should enforce valid state transitions.

For example:

```http
POST /api/v1/orders/order-101/cancellation
```

The server should verify:

* The order exists.
* The caller can access the order.
* The order is in a cancellable state.
* The cancellation satisfies business rules.

The client should not be allowed to arbitrarily change protected fields.

For example, this request should not be trusted:

```http
PATCH /api/v1/orders/order-101
```

```json
{
  "status": "delivered",
  "total": 0
}
```

The server must determine which fields the caller is permitted to modify and enforce business invariants.

# 🗁 Resource Representation

A resource representation is the format used to communicate resource information.

JSON is the most common representation in modern REST APIs.

Example:

```json
{
  "id": "product-101",
  "name": "Mechanical Keyboard",
  "description": "A compact mechanical keyboard",
  "price": 85.5,
  "currency": "USD",
  "available": true,
  "createdAt": "2026-11-22T08:00:00.000Z"
}
```

A resource representation does not need to expose every internal field.

For example, a database record might contain:

```text
id
name
price
password
internalNotes
supplierCost
createdAt
updatedAt
```

A public API should expose only the fields appropriate for the caller.

A separate administrative representation may expose additional information under appropriate authorization.

# 🗁 Read and Write Representations

The data returned by an API does not always need to match the data accepted by its write operations.

For example, a product response might contain:

```json
{
  "id": "product-101",
  "name": "Mechanical Keyboard",
  "price": 85.5,
  "createdAt": "2026-11-22T08:00:00.000Z"
}
```

The creation request might contain:

```json
{
  "name": "Mechanical Keyboard",
  "price": 85.5
}
```

The server generates the identifier and timestamps.

This separation helps prevent clients from modifying server-managed fields.

Common server-managed fields include:

* Resource identifiers.
* Creation timestamps.
* Update timestamps.
* Ownership information.
* Calculated totals.
* Internal status fields.

# 🗁 Consistent Response Structure

An API should use predictable response representations.

A collection response might look like:

```json
{
  "data": [
    {
      "id": "product-101",
      "name": "Keyboard"
    },
    {
      "id": "product-102",
      "name": "Mouse"
    }
  ]
}
```

A single-resource response might look like:

```json
{
  "data": {
    "id": "product-101",
    "name": "Keyboard"
  }
}
```

A collection response can also include pagination metadata:

```json
{
  "data": [
    {
      "id": "product-101",
      "name": "Keyboard"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 125
  }
}
```

The exact response envelope is a design choice, not a universal REST requirement.

Consistency across endpoints is more important than choosing a particular envelope format.

# 🗁 Filtering and Collection Queries

Collection endpoints often support filtering.

For example:

```http
GET /api/v1/products?category=keyboards
```

Multiple filters:

```http
GET /api/v1/products?category=keyboards&available=true
```

Filtering by price:

```http
GET /api/v1/products?minPrice=50&maxPrice=150
```

The API should define supported filters, accepted values, default behavior, and validation rules.

Avoid allowing arbitrary database fields or unvalidated query expressions to be passed directly into database queries.

# 🗁 Pagination and Large Collections

Returning every resource in one response can create performance problems.

Pagination divides a collection into smaller result sets.

Offset pagination:

```http
GET /api/v1/products?page=1&limit=20
```

Cursor pagination:

```http
GET /api/v1/products?limit=20&cursor=eyJpZCI6MTAwfQ
```

Cursor pagination is often more suitable for large or frequently changing collections.

A good collection API should define:

* Default page size.
* Maximum page size.
* Sorting behavior.
* Cursor format.
* Whether total counts are available.
* How clients retrieve the next page.

Pagination is covered in detail in the dedicated API pagination section.

# 🗁 Bulk Resource Operations

Some APIs need to process multiple resources in one request.

Examples:

* Creating multiple products.
* Updating several records.
* Deleting selected resources.
* Importing customer data.

A bulk endpoint might look like:

```http
POST /api/v1/products/bulk
```

Request:

```json
{
  "items": [
    {
      "name": "Keyboard",
      "price": 85.5
    },
    {
      "name": "Mouse",
      "price": 25
    }
  ]
}
```

Bulk operations require clearly defined behavior.

Consider:

* Whether the operation is atomic.
* Whether partial success is allowed.
* How individual failures are reported.
* Maximum batch size.
* Authorization for every affected resource.
* Idempotency and retry behavior.

For large imports or long-running operations, asynchronous job resources may be more appropriate:

```http
POST /api/v1/import-jobs
```

The response can identify the created job, which the client can monitor separately.

# 🗁 API Versioning and Resource Stability

Resource design should consider future changes.

For example:

```http
GET /api/v1/products
```

A later version might expose:

```http
GET /api/v2/products
```

However, not every change requires a new API version.

Adding an optional response field is generally backward-compatible for well-behaved clients.

Removing fields, changing field types, or altering established behavior can introduce breaking changes.

Design resource representations to evolve without unnecessarily disrupting existing consumers.

# 🗁 Security Considerations

Resource design directly affects API security.

Important practices include:

* Verify authentication before accessing protected resources.
* Check resource-level authorization on every request.
* Prevent insecure direct object reference vulnerabilities.
* Validate all input.
* Restrict writable fields.
* Avoid exposing sensitive internal properties.
* Apply pagination limits.
* Protect expensive collection queries.
* Avoid leaking whether private resources exist when that information is sensitive.
* Use consistent access rules across nested and top-level endpoints.

For example, changing a URL from:

```http
GET /api/v1/orders/order-101
```

to:

```http
GET /api/v1/users/user-101/orders/order-101
```

does not make the request secure by itself.

The server must still verify that the authenticated user has permission to access that order.

# 🗁 Practical API Resource Design Example

Consider a simple e-commerce API.

Its resource structure might look like:

```text
/api/v1
    |
    +---- /users
    |       |
    |       +---- /:userId
    |       |
    |       +---- /:userId/addresses
    |       |
    |       +---- /:userId/orders
    |
    +---- /products
    |       |
    |       +---- /:productId
    |       |
    |       +---- /:productId/reviews
    |
    +---- /categories
    |       |
    |       +---- /:categoryId/products
    |
    +---- /orders
    |       |
    |       +---- /:orderId
    |       |
    |       +---- /:orderId/items
    |       |
    |       +---- /:orderId/cancellation
    |
    +---- /payments
            |
            +---- /:paymentId
            |
            +---- /:paymentId/refunds
```

A possible endpoint table:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/users` | List users |
| POST | `/users` | Create a user |
| GET | `/users/:userId` | Retrieve a user |
| PATCH | `/users/:userId` | Update a user |
| GET | `/products` | List products |
| POST | `/products` | Create a product |
| GET | `/products/:productId` | Retrieve a product |
| GET | `/products/:productId/reviews` | List product reviews |
| GET | `/orders` | List accessible orders |
| POST | `/orders` | Create an order |
| GET | `/orders/:orderId` | Retrieve an order |
| POST | `/orders/:orderId/cancellation` | Request order cancellation |
| POST | `/payments/:paymentId/refunds` | Create a refund |

This structure provides a predictable foundation for an application API.

# 🗁 Common Resource Design Mistakes

**Using verbs everywhere**

Avoid:

```http
GET /api/v1/getUsers
POST /api/v1/createProduct
```

Prefer resource-oriented paths and appropriate HTTP methods.

**Inconsistent resource naming**

Avoid mixing singular, plural, camelCase, and snake_case conventions without a clear reason.

**Excessive nesting**

Avoid deeply nested resource URLs when a resource can be independently addressed.

**Exposing database structure directly**

An API should represent business concepts, not simply mirror database tables.

**Returning excessive data**

Expose only the information required by the client and appropriate for its permissions.

**Allowing unrestricted field updates**

Do not allow clients to modify ownership, financial totals, or protected lifecycle fields without server-side validation.

**Ignoring resource relationships**

Design relationships deliberately so clients can navigate related resources without unnecessarily complicated URLs.

**Treating identifiers as authorization**

Knowing a resource ID must never automatically grant access to that resource.

**Using inconsistent representations**

Keep field names, response envelopes, date formats, and relationship representations consistent.

# 🗁 Practical Exercises

**Exercise: Design a blog API**

Identify resources such as users, posts, categories, comments, and tags.

Create collection and individual-resource endpoints.

**Exercise: Design an e-commerce API**

Model products, orders, order items, users, addresses, payments, and refunds.

Identify which resources should be nested and which should be independently addressable.

**Exercise: Design resource relationships**

Represent one-to-one, one-to-many, and many-to-many relationships using identifiers, nested representations, and links.

**Exercise: Design a lifecycle API**

Create an order lifecycle with pending, confirmed, processing, shipped, delivered, and cancelled states.

Define which transitions are allowed.

**Exercise: Design bulk operations**

Create an endpoint for importing multiple products. Define atomicity, partial failures, validation, and batch limits.

**Exercise: Review an existing API**

Inspect an existing REST API and identify inconsistent naming, excessive nesting, unnecessary action-based URLs, and security weaknesses.

# 🗁 Key Takeaways

* API resource design organizes application functionality around meaningful business entities.
* Resources represent business concepts, not necessarily database tables.
* Use predictable and consistent resource names.
* Collections represent groups of resources; individual endpoints represent specific resources.
* Stable identifiers make resources independently addressable.
* Nested resources can express relationships but should not become excessively deep.
* Resource relationships can be represented using nested objects, identifiers, or links.
* HTTP methods should communicate standard resource operations.
* Domain-specific operations can be modeled using subresources or explicit action endpoints.
* Read and write representations can differ.
* Collection endpoints should support appropriate filtering, sorting, and pagination.
* Bulk operations require clearly defined failure and transaction behavior.
* Resource-level authorization is essential regardless of URL structure.
* Good resource design makes APIs predictable, maintainable, and easier to evolve.
