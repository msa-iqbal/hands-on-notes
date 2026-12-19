# Resource Design

Resource design is a fundamental concept in API architecture, particularly when building RESTful APIs.

A resource represents an entity, object, or concept that an API makes available to consumers. Resource-oriented API design organizes operations around these resources and provides consistent ways to identify, retrieve, create, modify, and delete them.

For example, an e-commerce API may expose resources such as:

* Products
* Customers
* Orders
* Categories
* Payments
* Reviews
* Shopping carts

A well-designed resource model makes APIs intuitive, predictable, and easier to maintain.

# 🗁 What Is a Resource?

A resource is an identifiable piece of information or functionality exposed through an API.

Resources represent concepts within a system rather than the internal database implementation.

Examples:

| Resource | Description |
|---|---|
| User | Represents an application user |
| Product | Represents an item available for purchase |
| Order | Represents a customer's purchase |
| Category | Represents a product classification |
| Payment | Represents a payment transaction |
| Review | Represents feedback about a product |

A resource can represent:

* A physical object.
* A business entity.
* A collection of entities.
* A relationship between entities.
* A conceptual object.
* A state or process.

# 🗁 Resource-Oriented API Design

Resource-oriented design organizes an API around nouns that represent domain concepts.

Consider an e-commerce application.

A resource-oriented API might expose:

```http
GET    /api/v1/products
GET    /api/v1/products/101
POST   /api/v1/products
PUT    /api/v1/products/101
PATCH  /api/v1/products/101
DELETE /api/v1/products/101
```

Each endpoint identifies a product resource, while the HTTP method communicates the intended operation.

This approach separates resource identity from operation semantics.

Instead of creating separate action-oriented endpoints for every operation, the API uses a consistent resource interface.

# 🗁 Resources and Representations

A resource is the conceptual entity managed by the API. A representation is the data format used to communicate information about that resource.

For example, a product resource may be represented as JSON:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50,
  "currency": "USD",
  "available": true
}
```

The same resource could also have an XML representation:

```xml
<product>
  <id>101</id>
  <name>Mechanical Keyboard</name>
  <price currency="USD">85.50</price>
  <available>true</available>
</product>
```

The resource remains conceptually the same even when its representation format changes.

# 🗁 Resource Identification

Every individually addressable resource should have a stable identifier.

For example:

```http
GET /api/v1/products/101
```

Here, `101` identifies a specific product.

Resource identifiers should generally be:

* Unique within their intended scope.
* Stable throughout the resource lifecycle.
* Predictable in structure.
* Independent of mutable business attributes.
* Suitable for use in API references.

Common identifier formats include:

**Integer identifiers**

```text
/products/101
/users/25
/orders/9001
```

**UUID identifiers**

```text
/products/550e8400-e29b-41d4-a716-446655440000
```

**Opaque identifiers**

```text
/orders/ord_a8f72k
```

The identifier format should be chosen based on system requirements, integration needs, security considerations, and operational constraints.

Avoid using mutable attributes such as usernames or product names as permanent resource identifiers.

# 🗁 Resource Naming Conventions

Consistent resource naming improves API readability.

Common conventions include:

**Use nouns instead of verbs**

Prefer:

```http
GET /api/v1/products
POST /api/v1/orders
```

Avoid unnecessarily action-oriented paths:

```http
GET /api/v1/getProducts
POST /api/v1/createOrder
```

HTTP methods already communicate the operation.

**Use plural collection names**

Common conventions use plural nouns for collections:

```http
/products
/users
/orders
/categories
```

Individual resources use identifiers:

```http
/products/101
/users/25
/orders/9001
```

**Use lowercase names**

Prefer:

```http
/api/v1/product-categories
```

Avoid inconsistent capitalization:

```http
/api/v1/ProductCategories
/api/v1/productCategories
```

**Use hyphens for compound names**

Prefer:

```http
/api/v1/order-items
/api/v1/payment-methods
/api/v1/shipping-addresses
```

Avoid mixing separators:

```http
/api/v1/order_items
/api/v1/paymentMethods
```

**Be consistent**

Once a naming convention is established, apply it across all resources and endpoints.

# 🗁 Collection Resources

A collection resource represents a group of related resources.

For example:

```http
GET /api/v1/products
```

The endpoint identifies the product collection.

Example response:

```json
{
  "data": [
    {
      "id": 101,
      "name": "Mechanical Keyboard",
      "price": 85.50
    },
    {
      "id": 102,
      "name": "Wireless Mouse",
      "price": 35.00
    }
  ]
}
```

Collection operations commonly include:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/products` | Retrieve products |
| POST | `/products` | Create a product |

A collection can contain zero, one, or many resources.

# 🗁 Individual Resources

An individual resource identifies one specific entity within a collection.

Example:

```http
GET /api/v1/products/101
```

Response:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50,
  "available": true
}
```

Individual resource operations commonly include:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/products/101` | Retrieve a product |
| PUT | `/products/101` | Replace a product |
| PATCH | `/products/101` | Partially update a product |
| DELETE | `/products/101` | Delete a product |

The API should distinguish collection-level operations from individual-resource operations.

# 🗁 Nested Resources

Nested resources represent relationships between entities.

For example, an order may contain multiple order items.

```http
GET /api/v1/orders/9001/items
```

This endpoint retrieves the items belonging to order `9001`.

Another example:

```http
GET /api/v1/users/25/orders
```

This endpoint retrieves orders associated with user `25`.

A nested resource hierarchy can be represented as:

```mermaid
flowchart TD
    U["Users Collection"] --> U1["User 25"]
    U1 --> O["Orders Collection"]
    O --> O1["Order 9001"]
    O1 --> I["Order Items Collection"]
    I --> I1["Order Item 1"]
    I --> I2["Order Item 2"]
```

Nested resources are useful when the relationship is important to the operation.

However, excessively deep nesting can make APIs difficult to understand and maintain.

Prefer a reasonable hierarchy, commonly no more than a few levels.

# 🗁 Parent-Child Resource Relationships

Resources can have different relationship types.

**One-to-one**

One resource is associated with one other resource.

Example:

```text
User → User Profile
```

Possible endpoints:

```http
GET /api/v1/users/25/profile
```

**One-to-many**

One resource is associated with multiple resources.

Example:

```text
Customer → Orders
```

Possible endpoint:

```http
GET /api/v1/customers/25/orders
```

**Many-to-many**

Multiple resources can be associated with multiple other resources.

Example:

```text
Students ↔ Courses
```

A student can enroll in multiple courses, and each course can have multiple students.

Possible endpoints:

```http
GET /api/v1/students/25/courses
GET /api/v1/courses/501/students
```

The API should expose relationships according to the domain model and consumer requirements.

# 🗁 Relationship Representation

Resource relationships can be represented in several ways.

**Identifier references**

A response includes the related resource identifier.

```json
{
  "id": 9001,
  "customerId": 25,
  "status": "pending"
}
```

This keeps the response compact.

**Nested representations**

A response embeds related resource information.

```json
{
  "id": 9001,
  "customer": {
    "id": 25,
    "name": "Alex Morgan"
  },
  "status": "pending"
}
```

This can reduce additional API requests but may increase response size and coupling.

**Resource links**

A response provides a URI that identifies a related resource.

```json
{
  "id": 9001,
  "customer": "/api/v1/customers/25",
  "status": "pending"
}
```

Each approach has trade-offs. Choose based on the API's usage patterns and the information consumers need.

# 🗁 Resource Attributes

Attributes describe the properties of a resource.

For example, a product resource may contain:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "description": "A mechanical keyboard with tactile switches.",
  "price": 85.50,
  "currency": "USD",
  "available": true,
  "createdAt": "2026-12-01T10:30:00Z"
}
```

Common attribute categories include:

| Category | Examples |
|---|---|
| Identifier | `id`, `uuid` |
| Descriptive | `name`, `description` |
| Numeric | `price`, `quantity` |
| Boolean | `available`, `active` |
| Temporal | `createdAt`, `updatedAt` |
| Relationship | `customerId`, `categoryId` |
| Status | `pending`, `completed` |

Attribute names and data types should remain consistent across related resources.

# 🗁 Attribute Naming Conventions

Choose a naming convention and apply it consistently.

**camelCase**

```json
{
  "firstName": "Alex",
  "lastName": "Morgan",
  "createdAt": "2026-12-01T10:30:00Z"
}
```

**snake_case**

```json
{
  "first_name": "Alex",
  "last_name": "Morgan",
  "created_at": "2026-12-01T10:30:00Z"
}
```

Both conventions are valid. The important consideration is consistency.

Avoid exposing database-specific naming conventions without considering the public API contract.

For example, an internal database column named `usr_crtd_ts` does not need to become the public JSON property `usr_crtd_ts`.

A public API should expose meaningful domain terminology.

# 🗁 Resource State

Resources often have a lifecycle represented by their state.

For example, an order may move through:

```text
pending → confirmed → processing → shipped → delivered
```

A resource representation may expose the current state:

```json
{
  "id": 9001,
  "status": "processing"
}
```

The API should define:

* Available states.
* Allowed state transitions.
* Conditions for each transition.
* Whether transitions are reversible.
* How invalid transitions are reported.

For example, an order should not normally move from `delivered` back to `pending`.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed
    Pending --> Cancelled
    Confirmed --> Processing
    Confirmed --> Cancelled
    Processing --> Shipped
    Shipped --> Delivered
    Delivered --> [*]
    Cancelled --> [*]
```

Resource state transitions should follow business rules rather than allowing arbitrary updates.

# 🗁 Resource Operations

HTTP methods define the standard operations commonly applied to resources.

**Retrieve a collection**

```http
GET /api/v1/products
```

**Retrieve an individual resource**

```http
GET /api/v1/products/101
```

**Create a resource**

```http
POST /api/v1/products
Content-Type: application/json

{
  "name": "Wireless Mouse",
  "price": 35.00
}
```

**Replace a resource**

```http
PUT /api/v1/products/101
Content-Type: application/json

{
  "name": "Wireless Mouse",
  "price": 39.00,
  "available": true
}
```

**Partially update a resource**

```http
PATCH /api/v1/products/101
Content-Type: application/json

{
  "price": 39.00
}
```

**Delete a resource**

```http
DELETE /api/v1/products/101
```

These operations should follow HTTP method semantics and the API's documented contract.

# 🗁 Resource Modeling

Resource modeling identifies the domain entities and relationships that should be exposed through an API.

Consider an e-commerce domain:

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : references
    CATEGORY ||--o{ PRODUCT : classifies
    ORDER ||--o{ PAYMENT : has

    CUSTOMER {
        int id
        string name
        string email
    }

    ORDER {
        int id
        int customer_id
        string status
    }

    ORDER_ITEM {
        int id
        int order_id
        int product_id
        int quantity
    }

    PRODUCT {
        int id
        string name
        decimal price
    }

    CATEGORY {
        int id
        string name
    }

    PAYMENT {
        int id
        int order_id
        decimal amount
        string status
    }
```

The model helps identify:

* Main resources.
* Resource attributes.
* Relationships.
* Resource ownership.
* Collection boundaries.
* Operations supported by each resource.

An API resource model does not need to reproduce the database schema exactly.

The API should represent the domain in a way that makes sense to its consumers.

# 🗁 Domain Resources vs Database Tables

A database table and an API resource are not necessarily the same thing.

For example, a database may contain:

```text
users
user_profiles
user_addresses
user_preferences
```

The API may expose a unified user representation:

```http
GET /api/v1/users/25
```

Response:

```json
{
  "id": 25,
  "name": "Alex Morgan",
  "email": "alex@example.com",
  "profile": {
    "bio": "Software developer"
  },
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

This approach hides internal storage complexity and gives consumers a coherent domain representation.

Avoid designing public API resources solely by copying database tables.

# 🗁 Resource Boundaries

Resource boundaries determine what information and behavior belong to a particular resource.

For example, an order may include:

* Order identifier.
* Customer reference.
* Order items.
* Total amount.
* Shipping information.
* Current status.

Payment processing may be modeled as a separate resource because it has its own lifecycle, permissions, and business rules.

Good resource boundaries should:

* Reflect domain concepts.
* Keep related information logically grouped.
* Avoid unnecessary duplication.
* Minimize tight coupling.
* Support clear ownership.
* Allow resources to evolve independently where appropriate.

# 🗁 Resource Ownership

Resource ownership defines which user, service, or domain component is responsible for a resource.

For example:

```json
{
  "id": 9001,
  "customerId": 25,
  "status": "pending"
}
```

The order belongs to customer `25`.

Ownership is important for authorization.

A customer should generally be allowed to retrieve only orders they are authorized to access.

A resource identifier must never be treated as proof of permission.

The API provider must verify ownership and authorization independently.

# 🗁 Resource Creation and Lifecycle

A resource lifecycle describes how a resource enters, changes, and leaves the system.

A typical lifecycle includes:

1. Resource creation.
2. Initial validation.
3. Resource persistence.
4. Resource retrieval.
5. Resource modification.
6. Resource archival or deletion.

```mermaid
flowchart TD
    A["Creation Request"] --> B["Validate Input"]
    B --> C{"Valid?"}
    C -->|"No"| D["Return Validation Error"]
    C -->|"Yes"| E["Create Resource"]
    E --> F["Return Resource Representation"]
    F --> G["Retrieve or Update"]
    G --> H["Archive or Delete"]
```

Not every resource should be permanently deleted.

Some business domains require archival or soft deletion to preserve historical records.

For example, financial transactions should generally retain an auditable history rather than being physically removed through ordinary API operations.

# 🗁 Action-Oriented Operations

Not every API operation maps naturally to ordinary CRUD operations.

Some operations represent business actions rather than simple resource creation, retrieval, modification, or deletion.

Examples include:

* Confirming an order.
* Cancelling a subscription.
* Approving a payment.
* Publishing an article.
* Resetting a password.

Possible endpoint:

```http
POST /api/v1/orders/9001/confirm
```

This is an action-oriented endpoint associated with the order resource.

Another approach is to model the action as a resource:

```http
POST /api/v1/order-confirmations
```

The first approach expresses an operation on an existing order. The second treats the confirmation as a separately identifiable domain resource.

Choose the approach that best reflects the business domain and required lifecycle.

Avoid introducing arbitrary action endpoints when standard HTTP resource operations already express the intended behavior clearly.

# 🗁 Singleton Resources

A singleton resource represents one specific resource rather than a collection.

For example, an API may expose the authenticated user's profile:

```http
GET /api/v1/me
```

The endpoint identifies the current user's profile without requiring the consumer to supply a user identifier.

Other examples include:

```http
GET /api/v1/settings
GET /api/v1/system-status
```

Singleton resources are useful when the API exposes one logical object within a particular context.

# 🗁 Subresources and Associations

A subresource is exposed within the context of a parent resource.

Example:

```http
GET /api/v1/orders/9001/items
```

An association represents a relationship between resources.

For example, assigning a product to a category might be represented as:

```http
PUT /api/v1/categories/15/products/101
```

The exact design depends on whether the relationship is independently managed or simply part of a parent resource's representation.

If an association has its own attributes or lifecycle, it may deserve an independent resource.

For example, a student-course enrollment might contain:

* Enrollment date.
* Enrollment status.
* Final grade.
* Completion date.

In that case, `enrollments` may be a meaningful resource rather than merely a direct relationship.

# 🗁 Avoiding Excessive Nesting

Deeply nested resource paths can create complicated APIs.

Example of excessive nesting:

```http
GET /api/v1/companies/10/departments/20/teams/30/employees/40/projects/50
```

Problems include:

* Difficult endpoint maintenance.
* Increased coupling to hierarchy.
* Complex authorization checks.
* Longer and less readable URLs.
* Difficulty referencing resources independently.

A simpler alternative may be:

```http
GET /api/v1/projects/50
GET /api/v1/employees/40/projects
```

Use nesting when the parent-child relationship provides meaningful context, not merely because the database contains foreign keys.

# 🗁 Resource Filtering and Selection

Collections frequently contain more resources than consumers need.

An API can support filtering and field selection through query parameters.

Example:

```http
GET /api/v1/products?category=electronics
```

Selecting specific fields:

```http
GET /api/v1/products?fields=id,name,price
```

Combining filters:

```http
GET /api/v1/products?category=electronics&available=true
```

These features should use consistent parameter names and documented behavior.

Detailed filtering, sorting, and pagination conventions are covered in their respective API design documents.

# 🗁 Resource Pagination

Large collections should generally be retrieved in manageable portions.

Example:

```http
GET /api/v1/products?page=2&limit=20
```

A response may include pagination metadata:

```json
{
  "data": [
    {
      "id": 101,
      "name": "Mechanical Keyboard"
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

Pagination helps control response size, network usage, and client processing.

The dedicated pagination document explores pagination strategies and their trade-offs.

# 🗁 Resource Links and Hypermedia

Some APIs include links to related resources and available operations.

Example:

```json
{
  "id": 9001,
  "status": "pending",
  "links": {
    "self": "/api/v1/orders/9001",
    "customer": "/api/v1/customers/25",
    "items": "/api/v1/orders/9001/items",
    "cancel": "/api/v1/orders/9001/cancellation"
  }
}
```

Hypermedia-driven APIs use links and related controls to communicate available navigation or actions.

HATEOAS (Hypermedia as the Engine of Application State) is a REST architectural constraint in which clients discover available actions through hypermedia controls supplied by the server.

Hypermedia can reduce hard-coded navigation assumptions, although it introduces additional design and implementation complexity.

# 🗁 Resource Versioning Considerations

Resource design should consider how resource representations evolve.

For example, a product response may initially contain:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50
}
```

Later, additional attributes may be introduced:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 85.50,
  "currency": "USD",
  "availability": "in_stock"
}
```

Changes to resource representations should be evaluated for backward compatibility.

Avoid changing existing field meanings or types without considering existing consumers.

Detailed versioning strategies are covered in the API versioning document.

# 🗁 Resource Design Anti-Patterns

Common resource design mistakes include:

| Anti-Pattern | Problem |
|---|---|
| Verb-heavy endpoint names | Duplicates HTTP method semantics |
| Inconsistent singular and plural naming | Makes endpoints unpredictable |
| Deeply nested resources | Creates unnecessary complexity |
| Database-driven resource models | Exposes storage implementation |
| Unstable identifiers | Breaks resource references |
| Excessive response nesting | Increases payload complexity |
| Duplicated attributes | Creates consistency problems |
| Unclear resource ownership | Complicates authorization |
| Arbitrary action endpoints | Produces inconsistent operation semantics |
| Overly broad resources | Combines unrelated responsibilities |
| Unnecessary singleton resources | Makes collection behavior inconsistent |

# 🗁 Resource Design Best Practices

Follow these principles:

* Model resources around meaningful domain concepts.
* Use nouns for resource names.
* Use consistent collection naming conventions.
* Give individual resources stable identifiers.
* Separate resource identity from resource representation.
* Use nested resources only when they provide meaningful context.
* Keep resource hierarchies reasonably shallow.
* Model relationships according to domain requirements.
* Avoid exposing database implementation details.
* Define resource attributes with clear data types.
* Establish ownership and authorization rules.
* Represent resource lifecycle and state transitions explicitly.
* Use standard HTTP methods where appropriate.
* Model business actions carefully when CRUD operations are insufficient.
* Consider response size and consumer requirements.
* Maintain compatibility when resource representations evolve.

# 🗁 Practical Exercises

**Exercise: Design a Blog API**

Design resources for a blogging platform.

Include:

* Users.
* Posts.
* Comments.
* Categories.
* Tags.

Define the collection and individual resource endpoints.

**Exercise: Model Resource Relationships**

Design an API resource model for a university system containing:

* Students.
* Courses.
* Instructors.
* Enrollments.
* Departments.

Identify one-to-one, one-to-many, and many-to-many relationships.

**Exercise: Improve Resource Naming**

Rewrite the following endpoints using consistent resource-oriented naming:

```http
GET /api/v1/getAllProducts
POST /api/v1/createNewUser
GET /api/v1/getOrderDetails/9001
POST /api/v1/deleteProduct/101
```

**Exercise: Design Resource Representations**

Create JSON representations for:

* A customer.
* A product.
* An order.
* An order item.

Define identifiers, attributes, relationships, and data types.

**Exercise: Identify Design Problems**

Review this endpoint:

```http
GET /api/v1/companies/10/departments/20/teams/30/employees/40
```

Determine whether the nesting is necessary and propose a simpler alternative.

# 🗁 Resource Design Review Checklist

**Resource modeling**

* [ ] Resources represent meaningful domain concepts.
* [ ] Resource boundaries are clearly defined.
* [ ] Database tables are not blindly exposed as resources.
* [ ] Resource relationships are documented.

**Naming and identification**

* [ ] Collection names follow consistent conventions.
* [ ] Individual resources have stable identifiers.
* [ ] Attribute names are consistent.
* [ ] Endpoint paths are readable and predictable.

**Operations and relationships**

* [ ] HTTP methods express the intended operations.
* [ ] Nested resources have meaningful parent relationships.
* [ ] Resource ownership is clear.
* [ ] Business actions are modeled appropriately.
* [ ] Resource lifecycle and state transitions are defined.

**Representations and compatibility**

* [ ] Request and response representations are documented.
* [ ] Attributes have clear data types.
* [ ] Sensitive internal data is not exposed.
* [ ] Response structures are consistent.
* [ ] Compatibility implications of changes are considered.

# 🗁 Summary

Resource design organizes an API around identifiable domain entities and their relationships.

Important concepts include:

* Resource-oriented API design.
* Resource identification and naming.
* Collection and individual resources.
* Nested resources and associations.
* Resource attributes and representations.
* Parent-child relationships.
* Resource modeling and boundaries.
* Resource ownership and lifecycle.
* CRUD operations and business actions.
* Singleton resources and hypermedia.
* Resource compatibility and design anti-patterns.

A good resource model reflects the business domain, provides stable identifiers, and exposes a consistent interface without unnecessarily revealing internal implementation details.
