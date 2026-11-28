# GraphQL Mutations

GraphQL mutations are operations used to modify data on the server.

While queries retrieve data, mutations perform operations that change application state, such as:

* Creating a user.
* Updating a product.
* Deleting a comment.
* Changing an order status.
* Submitting a payment request.

Mutations are part of the GraphQL type system and are defined through the root `Mutation` object type.

```graphql
type Mutation {
  createUser(name: String!, email: String!): User!
}
```

A client executes this mutation by sending a GraphQL operation to the server.

# 🗁 Queries vs Mutations

Queries and mutations serve different purposes.

| Feature | Query | Mutation |
| --- | --- | --- |
| Purpose | Retrieve data | Modify data |
| Typical operation | Read | Create, update, delete |
| Root type | `Query` | `Mutation` |
| Execution order | Fields may execute in parallel | Top-level fields execute serially |
| State changes | Should not cause side effects | Usually cause side effects |
| HTTP method | Commonly POST; GET may be supported | Commonly POST |

Example query:

```graphql
query {
  user(id: "user-123") {
    id
    name
    email
  }
}
```

Example mutation:

```graphql
mutation {
  createUser(
    name: "Alice"
    email: "alice@example.com"
  ) {
    id
    name
    email
  }
}
```

A query should be read-only. A mutation represents an operation that may change server-side state.

# 🗁 The Mutation Root Type

The `Mutation` root type defines the operations clients can execute to modify application data.

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

type Mutation {
  createUser(
    name: String!
    email: String!
  ): User!

  updateUser(
    id: ID!
    name: String
  ): User!

  deleteUser(id: ID!): Boolean!
}
```

Each field represents a mutation operation.

The example defines three operations:

* `createUser` creates a user.
* `updateUser` updates an existing user.
* `deleteUser` removes a user.

The return type determines what the client receives after the operation.

# 🗁 Creating Data

A create mutation adds a new record to the application's data store.

```graphql
type Mutation {
  createProduct(
    name: String!
    price: Float!
  ): Product!
}
```

Client operation:

```graphql
mutation {
  createProduct(
    name: "Mechanical Keyboard"
    price: 89.99
  ) {
    id
    name
    price
  }
}
```

The server receives the arguments, validates them, executes the business operation, and returns the created product.

Example response:

```json
{
  "data": {
    "createProduct": {
      "id": "product-101",
      "name": "Mechanical Keyboard",
      "price": 89.99
    }
  }
}
```

The server is responsible for generating identifiers, applying defaults, enforcing constraints, and persisting the record.

# 🗁 Updating Data

An update mutation modifies an existing record.

```graphql
type Mutation {
  updateProduct(
    id: ID!
    name: String
    price: Float
  ): Product
}
```

Client operation:

```graphql
mutation {
  updateProduct(
    id: "product-101"
    price: 79.99
  ) {
    id
    name
    price
  }
}
```

Only the supplied fields need to be updated if the server implements partial-update behavior.

A nullable argument does not automatically mean that omitted and explicitly supplied `null` values have identical meanings.

For example:

* Omitted `name`: leave the existing name unchanged.
* `name: null`: potentially clear the name, if the schema and business rules permit it.
* `name: "New Name"`: replace the existing name.

Resolvers may need to distinguish an omitted argument from an explicitly provided `null`.

# 🗁 Deleting Data

A delete mutation removes a record or marks it as deleted.

```graphql
type Mutation {
  deleteProduct(id: ID!): Boolean!
}
```

Client operation:

```graphql
mutation {
  deleteProduct(id: "product-101")
}
```

Example response:

```json
{
  "data": {
    "deleteProduct": true
  }
}
```

A Boolean result is simple, but it may not provide enough information for more complex applications.

An alternative is returning a structured payload:

```graphql
type DeleteProductPayload {
  success: Boolean!
  deletedProductId: ID
  message: String
}

type Mutation {
  deleteProduct(id: ID!): DeleteProductPayload!
}
```

This allows the server to return additional information about the operation.

# 🗁 Input Object Types

As mutation arguments become more complex, defining every field separately can make schemas difficult to maintain.

GraphQL input object types provide a reusable structure for mutation input.

```graphql
input CreateProductInput {
  name: String!
  description: String
  price: Float!
  stock: Int!
}

type Mutation {
  createProduct(
    input: CreateProductInput!
  ): Product!
}
```

Client operation:

```graphql
mutation {
  createProduct(
    input: {
      name: "Mechanical Keyboard"
      description: "Wireless mechanical keyboard"
      price: 89.99
      stock: 25
    }
  ) {
    id
    name
    price
  }
}
```

Input objects are useful when:

* A mutation accepts many fields.
* Several mutations share similar input structures.
* Input validation needs a clear boundary.
* API schemas should remain readable and maintainable.

GraphQL input types are distinct from output object types. An output object type cannot be used directly as an input type.

# 🗁 Mutation Variables

Variables keep operation definitions separate from runtime values.

Instead of embedding values directly in the mutation, define variables in the operation signature.

```graphql
mutation CreateProduct(
  $input: CreateProductInput!
) {
  createProduct(input: $input) {
    id
    name
    price
  }
}
```

Variables:

```json
{
  "input": {
    "name": "Mechanical Keyboard",
    "description": "Wireless mechanical keyboard",
    "price": 89.99,
    "stock": 25
  }
}
```

Benefits include:

* Reusable operation definitions.
* Cleaner GraphQL documents.
* Better separation between code and data.
* Easier client-side integration.
* Reduced need to construct GraphQL strings dynamically.

Variables should be passed through the GraphQL client's variables mechanism rather than concatenated into query strings.

# 🗁 Selecting Mutation Response Fields

GraphQL allows clients to select exactly which fields they need from a mutation response.

```graphql
mutation {
  createUser(
    name: "Alice"
    email: "alice@example.com"
  ) {
    id
    name
  }
}
```

The client requests only `id` and `name`, even if the `User` type contains additional fields.

For example:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  createdAt: String!
  updatedAt: String!
}
```

The mutation response selection does not determine which fields are persisted. It determines which fields are returned to the client.

# 🗁 Mutation Aliases

Aliases allow clients to rename fields in the response.

```graphql
mutation {
  first: createUser(
    name: "Alice"
    email: "alice@example.com"
  ) {
    id
    name
  }

  second: createUser(
    name: "Bob"
    email: "bob@example.com"
  ) {
    id
    name
  }
}
```

The response uses the aliases:

```json
{
  "data": {
    "first": {
      "id": "user-101",
      "name": "Alice"
    },
    "second": {
      "id": "user-102",
      "name": "Bob"
    }
  }
}
```

Top-level mutation fields in one operation execute serially, in the order written.

This guarantee applies to fields within a single mutation operation. It does not serialize separate HTTP requests or provide a transaction across those requests.

Use multiple mutation fields carefully because an earlier field may change state before a later field executes.

# 🗁 Mutation Execution Order

GraphQL has an important execution rule:

* Top-level query fields may execute in parallel.
* Top-level mutation fields execute serially.

Consider:

```graphql
mutation {
  createUser(
    name: "Alice"
    email: "alice@example.com"
  ) {
    id
  }

  createProduct(
    name: "Keyboard"
    price: 89.99
  ) {
    id
  }
}
```

The `createUser` root field completes before the `createProduct` root field begins execution.

However, serial execution does not automatically provide database transaction guarantees.

If the first mutation succeeds and the second fails, the first operation may remain committed unless the server explicitly manages both operations within a transaction.

For business operations that must succeed or fail together, implement transaction handling in the service or data-access layer.

# 🗁 Mutation Resolvers

A mutation resolver contains the server-side logic that executes a mutation field.

A resolver commonly receives:

* `parent`: The result of the previous resolver.
* `args`: Arguments supplied by the client.
* `context`: Shared request-level information.
* `info`: GraphQL execution metadata.

Example schema:

```graphql
type Product {
  id: ID!
  name: String!
  price: Float!
}

input CreateProductInput {
  name: String!
  price: Float!
}

type Mutation {
  createProduct(
    input: CreateProductInput!
  ): Product!
}
```

Example resolver using Apollo Server and an in-memory collection:

```javascript
const products = [];

const resolvers = {
  Mutation: {
    createProduct: async (_, { input }, context) => {
      const product = {
        id: crypto.randomUUID(),
        name: input.name,
        price: input.price,
      };

      products.push(product);

      return product;
    },
  },
};
```

For this example, the application needs the Node.js `crypto` module:

```javascript
import crypto from "node:crypto";
```

The in-memory collection is suitable for demonstrating resolver behavior, but production applications should persist data through a database or another durable storage system.

# 🗁 Separating Resolvers and Business Logic

Resolvers should coordinate GraphQL requests rather than contain every application rule.

A maintainable architecture separates responsibilities:

```text
GraphQL Mutation
      |
      v
Mutation Resolver
      |
      v
Application Service
      |
      v
Repository
      |
      v
Database
```

Example service:

```javascript
class ProductService {
  constructor(productRepository) {
    this.productRepository = productRepository;
  }

  async createProduct(input) {
    if (input.price < 0) {
      throw new Error("Price cannot be negative");
    }

    return this.productRepository.create(input);
  }
}
```

Resolver:

```javascript
const resolvers = {
  Mutation: {
    createProduct: (_, { input }, { services }) => {
      return services.productService.createProduct(input);
    },
  },
};
```

This separation provides several advantages:

* Business rules can be reused outside GraphQL.
* Resolvers remain small and readable.
* Services can be tested independently.
* Database implementation details stay outside the GraphQL layer.
* Authorization and validation policies can be organized consistently.

# 🗁 Authentication and Authorization

A mutation that changes application data must enforce the appropriate access-control rules.

Authentication determines who the requester is.

Authorization determines whether that requester is allowed to perform the requested operation.

For example, a user may be allowed to update their own profile but not another user's profile.

```javascript
const resolvers = {
  Mutation: {
    updateUser: async (_, { id, input }, { user, services }) => {
      if (!user) {
        throw new Error("Authentication required");
      }

      if (user.id !== id && user.role !== "ADMIN") {
        throw new Error("Not authorized");
      }

      return services.userService.updateUser(id, input);
    },
  },
};
```

Important security practices:

* Authenticate protected mutations.
* Enforce authorization at the server boundary.
* Verify resource ownership.
* Validate all mutation arguments.
* Never trust client-supplied role or permission values.
* Avoid exposing sensitive fields in mutation responses.
* Apply rate limits to expensive or abuse-prone operations.

Hiding a mutation in the client interface is not an authorization mechanism. The server must enforce access control.

# 🗁 Validation and Business Rules

GraphQL type validation checks whether supplied values match the declared GraphQL types.

For example:

```graphql
input CreateUserInput {
  name: String!
  email: String!
}
```

GraphQL rejects a missing required `name` or `email` value before the resolver executes.

However, GraphQL type validation does not replace application-level validation.

The application may still need to verify:

* Email address format.
* Username uniqueness.
* Password requirements.
* Product price limits.
* Inventory availability.
* Account status.
* Business-specific constraints.

Example:

```javascript
function validateCreateUser(input) {
  if (input.name.trim().length < 2) {
    throw new Error("Name must contain at least 2 characters");
  }

  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

  if (!emailPattern.test(input.email)) {
    throw new Error("Invalid email address");
  }
}
```

In production, use a dedicated validation library and return consistent validation errors.

# 🗁 Mutation Return Payloads

Returning an entity directly is simple:

```graphql
type Mutation {
  createUser(input: CreateUserInput!): User!
}
```

However, larger applications often benefit from structured payload types.

```graphql
type CreateUserPayload {
  user: User
  success: Boolean!
  message: String
}

type Mutation {
  createUser(
    input: CreateUserInput!
  ): CreateUserPayload!
}
```

Example response:

```json
{
  "data": {
    "createUser": {
      "user": {
        "id": "user-101",
        "name": "Alice"
      },
      "success": true,
      "message": "User created successfully"
    }
  }
}
```

A payload can also include structured domain errors:

```graphql
type UserValidationError {
  field: String!
  message: String!
}

type CreateUserPayload {
  user: User
  errors: [UserValidationError!]!
}
```

This approach is useful when expected business failures should be represented as part of the normal mutation result.

Choose a consistent response pattern across the API rather than mixing unrelated conventions.

# 🗁 Error Handling

Mutation errors can occur at different stages.

**GraphQL request errors**

These happen before resolver execution.

Examples:

* Invalid GraphQL syntax.
* Unknown mutation field.
* Missing required variable.
* Invalid argument type.

**Execution errors**

These occur while executing resolvers.

Examples:

* Database connection failure.
* Unexpected service exception.
* External API failure.

**Domain errors**

These represent expected business conditions.

Examples:

* Email already registered.
* Insufficient inventory.
* Order cannot be cancelled.
* User does not have permission to perform an operation.

A GraphQL response may contain both `data` and `errors`.

Example:

```json
{
  "data": {
    "createUser": null
  },
  "errors": [
    {
      "message": "Email already exists",
      "path": ["createUser"]
    }
  ]
}
```

The exact result depends on the resolver behavior, schema nullability, and GraphQL execution rules.

If a non-null field fails during execution, the null value can propagate to its nearest nullable parent. This is called null bubbling.

Do not expose database credentials, stack traces, internal service details, or sensitive implementation information in production error messages.

# 🗁 Idempotency

An operation is idempotent when repeating it produces the same intended effect as performing it once.

Not every mutation is naturally idempotent.

For example:

```graphql
mutation {
  createOrder(input: {
    productId: "product-101"
    quantity: 2
  }) {
    id
  }
}
```

If the client retries this operation after a network timeout, the server may create two orders.

For important operations, implement an idempotency mechanism.

A common approach is accepting an idempotency key:

```graphql
input CreateOrderInput {
  productId: ID!
  quantity: Int!
  idempotencyKey: String!
}

type Mutation {
  createOrder(
    input: CreateOrderInput!
  ): Order!
}
```

The server stores the key alongside the operation result.

When the same key is received again, the server can return the previously recorded result instead of repeating the operation.

A robust implementation should:

* Scope keys to an authenticated user or account.
* Store keys durably.
* Enforce uniqueness.
* Handle concurrent requests using the same key.
* Define how long keys remain valid.
* Ensure the original operation and idempotency record are coordinated transactionally.

Idempotency is particularly important for payments, order creation, financial operations, and other requests that may be retried.

# 🗁 Transactions and Consistency

A mutation may involve several database operations.

For example, creating an order might require:

* Creating the order record.
* Creating order items.
* Reducing inventory.
* Recording a payment attempt.

If these changes must succeed or fail together, use a database transaction.

Conceptual service example:

```javascript
async function createOrder(input) {
  return database.transaction(async (transaction) => {
    const order = await orderRepository.create(
      input,
      transaction
    );

    await inventoryRepository.reserve(
      input.items,
      transaction
    );

    await orderItemRepository.createMany(
      order.id,
      input.items,
      transaction
    );

    return order;
  });
}
```

The exact transaction API depends on the database driver or ORM.

A transaction can provide atomicity for operations managed by that transaction. It does not automatically include external services, message brokers, or unrelated databases.

For workflows involving multiple independent systems, consider patterns such as:

* Transactional outbox.
* Saga orchestration.
* Compensating actions.
* Idempotent event processing.

# 🗁 Sending Mutations with Fetch

A GraphQL mutation is commonly sent using an HTTP POST request.

Example:

```javascript
async function createProduct(input) {
  const response = await fetch("/graphql", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      query: `
        mutation CreateProduct($input: CreateProductInput!) {
          createProduct(input: $input) {
            id
            name
            price
          }
        }
      `,
      variables: {
        input,
      },
    }),
  });

  const result = await response.json();

  if (!response.ok || result.errors) {
    throw new Error(
      result.errors?.[0]?.message ?? "Request failed"
    );
  }

  return result.data.createProduct;
}
```

For authenticated requests, include the appropriate authentication credentials or authorization header according to the application's security design.

Remember that an HTTP success status does not necessarily mean the GraphQL operation succeeded. GraphQL responses can contain an `errors` array, so clients should inspect the response body.

# 🗁 Testing Mutations

Mutation tests should verify both the GraphQL operation and the underlying application behavior.

Useful test cases include:

* Successful creation.
* Successful update.
* Successful deletion.
* Missing required arguments.
* Invalid input values.
* Duplicate records.
* Unauthenticated requests.
* Unauthorized resource access.
* Database failures.
* Transaction rollback.
* Idempotent retry behavior.

Example integration test:

```javascript
const mutation = `
  mutation CreateProduct($input: CreateProductInput!) {
    createProduct(input: $input) {
      id
      name
      price
    }
  }
`;

const response = await request(app)
  .post("/graphql")
  .send({
    query: mutation,
    variables: {
      input: {
        name: "Mechanical Keyboard",
        price: 89.99,
      },
    },
  });

expect(response.body.errors).toBeUndefined();

expect(response.body.data.createProduct).toMatchObject({
  name: "Mechanical Keyboard",
  price: 89.99,
});
```

A complete test suite should also verify database state rather than relying exclusively on the response payload.

# 🗁 Mutation Best Practices

* Use mutations for operations that modify server-side state.
* Keep query operations read-only.
* Use descriptive mutation names such as `createUser` and `cancelOrder`.
* Use input object types for complex arguments.
* Use variables instead of dynamically concatenating GraphQL documents.
* Keep resolvers focused on request coordination.
* Put business rules in application services.
* Validate all untrusted input.
* Enforce authentication and authorization on the server.
* Return consistent and useful payloads.
* Handle expected domain errors predictably.
* Avoid exposing internal implementation details.
* Use transactions for related database changes that require atomicity.
* Implement idempotency for operations that may be retried.
* Test success, failure, authorization, and consistency behavior.
* Monitor mutation latency, error rates, and expensive operations.

# 🗁 Practical Exercises

**Exercise: Create a user**

Define a `CreateUserInput` type and a `createUser` mutation.

The mutation should:

* Accept a name and email.
* Validate the input.
* Generate a unique identifier.
* Return the created user.

**Exercise: Update a product**

Create an `updateProduct` mutation that accepts a product ID and optional fields.

Ensure omitted fields remain unchanged.

**Exercise: Delete a record**

Implement a `deleteProduct` mutation.

Return a structured payload containing success status and the deleted product identifier.

**Exercise: Add authorization**

Restrict profile updates so users can update only their own profiles, except administrators.

**Exercise: Implement idempotency**

Add an idempotency key to an order-creation mutation.

Verify that retrying the same request does not create duplicate orders.

**Exercise: Add transaction handling**

Implement an order-creation workflow that creates an order and reserves inventory inside one database transaction.

Verify that a failure rolls back the related database changes.

# 🗁 Key Takeaways

* Mutations are GraphQL operations for modifying server-side state.
* The `Mutation` root type defines available mutation operations.
* Create, update, and delete are common mutation use cases.
* Input object types organize complex mutation arguments.
* Variables separate operation definitions from runtime values.
* Clients can select response fields just like they do with queries.
* Top-level mutation fields in one operation execute serially.
* Serial execution does not automatically provide transaction guarantees.
* Resolvers should delegate business logic to application services.
* Authentication, authorization, and validation must be enforced by the server.
* Structured payloads provide predictable operation results.
* Idempotency protects important mutations against duplicate execution during retries.
* Database transactions help maintain consistency across related changes.
