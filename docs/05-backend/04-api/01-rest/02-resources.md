# REST API Resources

Resources are the fundamental building blocks of REST API design.

A resource represents an identifiable entity, collection, or concept that an API makes available to clients.

For example, an e-commerce application may expose resources such as:

* Users.
* Products.
* Categories.
* Orders.
* Payments.
* Reviews.
* Shopping carts.
* Inventory.

Clients interact with these resources through resource identifiers, HTTP methods, and representations.

A well-designed resource structure makes an API predictable, consistent, and easier to maintain.

# 🗁 What Is a Resource?

A resource is an abstract representation of something that can be identified and accessed through an API.

Consider a user resource:

```http
/api/users/101
```

The URL identifies a particular user.

A request to this endpoint might return:

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com",
  "active": true
}
```

The resource is the user identified by `101`.

The JSON document is its representation.

The resource itself is independent of the format used to represent it.

An API could expose the same resource through JSON, XML, or another supported representation.

# 🗁 Resource Identification

REST APIs identify resources through Uniform Resource Identifiers (URIs).

A URI identifies a resource within a particular naming context.

Example:

```text
https://api.example.com/api/users/101
```

Components:

| Component | Example | Purpose |
| --- | --- | --- |
| Scheme | `https` | Communication scheme |
| Host | `api.example.com` | Server hostname |
| Path | `/api/users/101` | Resource location |

The path identifies the resource within the API.

Common resource URL patterns include:

```http
/api/users
/api/users/101
/api/products
/api/products/201
/api/orders/501
```

A collection URL identifies a group of resources, while an individual resource URL identifies a specific member.

# 🗁 Resource Types

REST APIs commonly expose several types of resources.

# 🗁 Collection Resources

A collection resource represents a group of related resources.

Example:

```http
GET /api/users
```

Response:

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

Other examples:

```http
/api/products
/api/orders
/api/categories
/api/reviews
```

Collection endpoints commonly support:

* Retrieving multiple resources.
* Creating new resources.
* Filtering.
* Sorting.
* Pagination.

# 🗁 Individual Resources

An individual resource represents one specific entity.

Example:

```http
GET /api/users/101
```

Response:

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com"
}
```

The resource identifier distinguishes it from other resources in the collection.

Other examples:

```http
/api/products/201
/api/orders/501
/api/categories/10
```

Individual resource endpoints commonly support:

* Retrieving a resource.
* Replacing a resource.
* Partially updating a resource.
* Deleting a resource.

# 🗁 Nested Resources

Nested resources represent relationships between resources.

For example, an order belongs to a user.

```http
/api/users/101/orders
```

This endpoint identifies the orders associated with user `101`.

An individual order within that relationship can be identified as:

```http
/api/users/101/orders/501
```

Other examples:

```http
/api/categories/10/products
/api/products/201/reviews
/api/orders/501/items
```

Nested URLs can make resource relationships easier to understand.

However, excessive nesting makes APIs difficult to maintain.

Prefer a reasonable nesting depth.

For example:

```http
/api/users/101/orders/501/items
```

is more complicated than necessary if the order can already be accessed independently.

An alternative might be:

```http
/api/orders/501/items
```

# 🗁 Singleton Resources

A singleton resource represents a resource that is accessed as a single instance within a particular context.

For example:

```http
/api/profile
/api/settings
/api/cart
```

These endpoints may represent the authenticated user's profile, settings, or shopping cart.

A singleton resource does not necessarily require an identifier in its URL.

The server determines the relevant resource from the request context, such as the authenticated user.

# 🗁 Resource Naming Conventions

Consistent resource naming makes an API easier to understand.

# 🗁 Use Nouns Instead of Verbs

Resource names should represent entities rather than operations.

Avoid:

```http
/api/getUsers
/api/createProduct
/api/deleteOrder/501
```

Prefer:

```http
/api/users
/api/products
/api/orders/501
```

HTTP methods describe the operation.

Resource paths identify the target.

# 🗁 Prefer Plural Collection Names

Use plural nouns for collection resources.

Recommended:

```http
/api/users
/api/products
/api/orders
```

A singular resource can still be used for singleton endpoints where appropriate:

```http
/api/profile
/api/settings
```

The important point is consistency across the API.

# 🗁 Use Consistent Naming Conventions

Choose a naming convention and apply it consistently.

For example, lowercase kebab-case:

```http
/api/shopping-carts
/api/order-items
/api/payment-methods
```

Avoid inconsistent variations:

```http
/api/shoppingCarts
/api/order_items
/api/PaymentMethods
```

Lowercase paths with hyphens are a common and readable convention.

# 🗁 Avoid Unnecessary File Extensions

Avoid including file extensions in resource URLs unless the extension is meaningful to the resource or required by the interface.

Prefer:

```http
/api/users/101
```

Instead of:

```http
/api/users/101.json
```

The representation format can be negotiated or described through HTTP headers.

# 🗁 Avoid Database Implementation Details

API resource identifiers should not unnecessarily expose internal database structure.

Avoid:

```http
/api/mysql_users_table/101
/api/collections/users/101
/api/internal/user_record/101
```

Prefer:

```http
/api/users/101
```

The API should represent the application's domain rather than its storage implementation.

# 🗁 Resource Relationships

Resources frequently have relationships with other resources.

For example, consider an e-commerce application:

```text
User
 |
 +---- Orders
         |
         +---- Order Items
                    |
                    +---- Products
```

A user can have multiple orders.

An order can contain multiple order items.

Each order item can reference a product.

These relationships can be represented through nested URLs or independent resource URLs.

Example:

```http
GET /api/users/101/orders
GET /api/orders/501
GET /api/orders/501/items
GET /api/products/201
```

Choose URL structures based on resource identity, relationship semantics, and expected client operations.

# 🗁 Parent-Child Relationships

A parent-child relationship exists when one resource logically contains or owns another resource.

Example:

```text
Category
   |
   +---- Products
```

An API may expose the relationship through:

```http
GET /api/categories/10/products
```

This is useful when clients need products belonging to a specific category.

However, the product may also be independently accessible:

```http
GET /api/products/201
```

A resource can participate in several relationships without requiring every relationship to become part of its canonical URL.

# 🗁 Many-to-Many Relationships

A many-to-many relationship exists when multiple resources can be associated with multiple other resources.

For example:

* A product can belong to multiple tags.
* A tag can be associated with multiple products.

Possible endpoints:

```http
GET /api/products/201/tags
GET /api/tags/15/products
```

If the relationship itself contains meaningful information, it may deserve its own resource.

For example, a user subscribing to a course might have additional attributes:

```json
{
  "userId": 101,
  "courseId": 301,
  "enrolledAt": "2026-11-22",
  "status": "active"
}
```

The enrollment is more than a simple association. It represents a meaningful domain concept.

An API could expose it as:

```http
/api/enrollments/501
```

# 🗁 Resource Representation

A resource representation describes the information returned to or received from a client.

JSON is a common representation format.

Example:

```json
{
  "id": 201,
  "name": "Mechanical Keyboard",
  "description": "A mechanical keyboard with customizable switches.",
  "price": 79.99,
  "currency": "USD",
  "inStock": true
}
```

A representation should contain information relevant to the resource and the API consumer.

It should not expose unnecessary internal implementation details.

# 🗁 Resource Representation Design

Good representation design improves consistency and usability.

Consider a user resource:

```json
{
  "id": 101,
  "name": "John Doe",
  "email": "john@example.com",
  "createdAt": "2026-11-22T08:00:00Z",
  "updatedAt": "2026-11-22T08:30:00Z"
}
```

Recommended practices:

* Use consistent property names.
* Choose a predictable date and time format.
* Use appropriate data types.
* Avoid unnecessary duplication.
* Exclude sensitive information.
* Keep response structures consistent.
* Document optional and required properties.

# 🗁 Resource Identifiers

A resource identifier uniquely identifies a resource within the relevant API context.

Common identifier strategies include:

**Integer identifiers**

```http
/api/users/101
```

Advantages:

* Simple.
* Compact.
* Easy to work with in many database systems.

Considerations:

* Sequential identifiers can reveal approximate record counts.
* Identifiers may be easier to enumerate if access controls are weak.

**UUID identifiers**

```http
/api/users/550e8400-e29b-41d4-a716-446655440000
```

Advantages:

* Extremely low collision probability when properly generated.
* Can be generated independently by distributed systems.
* Do not expose simple sequential ordering.

Considerations:

* Longer URLs.
* Larger storage and index footprint than compact integer identifiers in some systems.

**ULID identifiers**

```http
/api/users/01JDA8Z5R8K9M2T4W6Q7P3N1XY
```

ULIDs combine time ordering with a random component.

They are useful when roughly time-sortable identifiers are desirable.

Choosing an identifier strategy depends on the application's requirements, database design, and distribution model.

# 🗁 Public and Internal Identifiers

Some applications distinguish between internal database identifiers and public API identifiers.

For example, a database might contain:

```text
Internal ID: 48291
Public ID: usr_7f3a9b2c
```

The API exposes the public identifier:

```http
GET /api/users/usr_7f3a9b2c
```

This can provide flexibility when internal storage structures change.

However, using unpredictable identifiers is not a replacement for authorization.

Every request must still verify whether the caller is allowed to access the requested resource.

# 🗁 Resource Operations

HTTP methods define how clients interact with resources.

Example:

| Operation | HTTP Method | Endpoint |
| --- | --- | --- |
| Retrieve collection | GET | `/api/users` |
| Retrieve individual resource | GET | `/api/users/101` |
| Create resource | POST | `/api/users` |
| Replace resource | PUT | `/api/users/101` |
| Partially update resource | PATCH | `/api/users/101` |
| Delete resource | DELETE | `/api/users/101` |

The same resource identifier can support multiple operations.

For example:

```http
GET /api/products/201
PATCH /api/products/201
DELETE /api/products/201
```

The URL identifies the resource, while the HTTP method defines the intended operation.

# 🗁 Resource Filtering

Clients often need to retrieve only resources that satisfy specific conditions.

Filtering is commonly implemented through query parameters.

Example:

```http
GET /api/products?category=electronics
```

Multiple filters can be combined:

```http
GET /api/products?category=electronics&inStock=true
```

Filtering should operate on supported resource attributes and should be validated by the server.

# 🗁 Resource Pagination

Collection resources can contain large numbers of records.

Pagination allows clients to retrieve a manageable subset.

Example:

```http
GET /api/products?page=2&limit=20
```

A paginated response might look like:

```json
{
  "data": [
    {
      "id": 201,
      "name": "Mechanical Keyboard"
    }
  ],
  "pagination": {
    "page": 2,
    "limit": 20,
    "total": 150
  }
}
```

Pagination helps control response size and database workload.

The appropriate pagination strategy depends on the dataset and access pattern.

# 🗁 Resource Actions and Non-CRUD Operations

Not every business operation maps naturally to basic CRUD operations.

For example:

* Canceling an order.
* Approving a payment.
* Publishing an article.
* Enrolling in a course.
* Resetting a password.

These operations may represent domain actions rather than simple resource updates.

One approach is to model the action as a state transition on a resource.

For example:

```http
POST /api/orders/501/cancellation
```

Another approach is to update the resource state directly:

```http
PATCH /api/orders/501
Content-Type: application/json

{
  "status": "cancelled"
}
```

The correct design depends on business rules, authorization requirements, auditability, and whether the action creates additional side effects.

Avoid forcing complex business operations into artificial CRUD endpoints.

# 🗁 Resource Modeling Example

Consider a learning management system.

The application contains:

* Users.
* Courses.
* Lessons.
* Enrollments.
* Reviews.

A possible resource structure:

```text
/api
|
+---- /users
|       |
|       +---- /{userId}
|       |
|       +---- /{userId}/enrollments
|
+---- /courses
|       |
|       +---- /{courseId}
|       |
|       +---- /{courseId}/lessons
|       |
|       +---- /{courseId}/reviews
|
+---- /enrollments
|       |
|       +---- /{enrollmentId}
|
+---- /lessons
        |
        +---- /{lessonId}
```

Example requests:

```http
GET /api/courses
GET /api/courses/301
GET /api/courses/301/lessons
GET /api/users/101/enrollments
POST /api/enrollments
GET /api/enrollments/501
```

This design exposes meaningful domain resources and their relationships.

# 🗁 Implementing Resources with Express

The following example demonstrates a simple product resource.

```javascript
import express from "express";

const app = express();

app.use(express.json());

const products = [
  {
    id: 1,
    name: "Mechanical Keyboard",
    price: 79.99,
  },
  {
    id: 2,
    name: "Wireless Mouse",
    price: 29.99,
  },
];

// Collection resource
app.get("/api/products", (req, res) => {
  res.status(200).json(products);
});

// Individual resource
app.get("/api/products/:id", (req, res) => {
  const id = Number(req.params.id);

  const product = products.find(
    (item) => item.id === id
  );

  if (!product) {
    return res.status(404).json({
      message: "Product not found",
    });
  }

  res.status(200).json(product);
});

// Create resource
app.post("/api/products", (req, res) => {
  const { name, price } = req.body;

  if (
    typeof name !== "string" ||
    name.trim() === "" ||
    typeof price !== "number" ||
    !Number.isFinite(price) ||
    price < 0
  ) {
    return res.status(400).json({
      message: "A valid name and price are required",
    });
  }

  const product = {
    id: Math.max(0, ...products.map((item) => item.id)) + 1,
    name: name.trim(),
    price,
  };

  products.push(product);

  res
    .status(201)
    .location(`/api/products/${product.id}`)
    .json(product);
});

app.listen(3000, () => {
  console.log("API running on port 3000");
});
```

This example demonstrates:

* Collection resource identification.
* Individual resource identification.
* Resource representations.
* Resource creation.
* HTTP status codes.
* Resource validation.

A production implementation should use persistent storage, schema validation, authorization, and appropriate error handling.

# 🗁 Resource Design Best Practices

Follow these practices when designing API resources:

* Model resources around meaningful domain entities.
* Use clear and consistent resource names.
* Prefer nouns over action-oriented URL names.
* Use plural names for collections.
* Give individual resources stable identifiers.
* Keep URL nesting reasonably shallow.
* Represent relationships clearly.
* Avoid exposing internal database structures.
* Return only appropriate resource attributes.
* Use consistent JSON property naming.
* Validate identifiers and resource ownership.
* Apply authorization at the resource level.
* Support pagination for large collections.
* Avoid unnecessary duplication of resource data.
* Document resource relationships and representations.

# 🗁 Common Resource Design Mistakes

**Mixing resources with operations**

Avoid:

```http
/api/getAllProducts
/api/updateProductPrice/201
```

Prefer resource-oriented endpoints and meaningful HTTP methods.

**Excessive URL nesting**

Avoid deeply nested resource paths when a shorter independent resource URL is sufficient.

**Inconsistent collection naming**

Avoid mixing:

```http
/api/user
/api/products
/api/order
```

Prefer consistent collection naming:

```http
/api/users
/api/products
/api/orders
```

**Exposing database table names**

Avoid making internal storage structures part of the public API contract.

**Returning unrelated information**

Avoid returning large amounts of unrelated data when clients only need a specific resource or representation.

**Treating identifiers as authorization**

Knowing a resource identifier must never automatically grant access to that resource.

# 🗁 Practical Exercises

**Exercise: Design an E-commerce Resource Model**

Identify the main resources:

* Users.
* Products.
* Categories.
* Orders.
* Order items.
* Payments.
* Reviews.

Define collection and individual resource URLs.

**Exercise: Model Resource Relationships**

Design endpoints for:

* Products belonging to a category.
* Reviews belonging to a product.
* Orders belonging to a user.
* Items belonging to an order.
* Payments associated with an order.

**Exercise: Choose Identifier Strategies**

Compare integer IDs, UUIDs, and ULIDs.

Decide which identifier strategy is appropriate for a public-facing API and explain your reasoning.

**Exercise: Build an Express Resource API**

Implement:

* Product collection endpoint.
* Individual product endpoint.
* Product creation.
* Product updates.
* Product deletion.
* Product category relationships.

**Exercise: Review Resource Design**

Inspect an existing API and identify:

* Inconsistent naming.
* Excessive nesting.
* Unnecessary action-oriented URLs.
* Exposed implementation details.
* Missing resource relationships.

# 🗁 Key Takeaways

* Resources are the fundamental building blocks of REST APIs.
* A resource represents an identifiable entity or concept.
* URIs identify resources.
* Collection resources represent groups of resources.
* Individual resources represent specific entities.
* Nested resources express relationships.
* Resource representations describe resource state.
* Identifiers can use integers, UUIDs, or ULIDs.
* HTTP methods define how clients interact with resources.
* Query parameters commonly support filtering and pagination.
* Complex business operations may require explicit domain modeling.
* Good resource design improves API consistency, discoverability, and maintainability.
