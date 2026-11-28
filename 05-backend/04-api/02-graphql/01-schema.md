# GraphQL Schema

A GraphQL schema defines the structure of a GraphQL API. It describes the data that clients can access, the operations they can perform, and the relationships between different data types.

Unlike REST APIs, where developers commonly expose multiple endpoints for different resources, GraphQL typically exposes a single endpoint through which clients request precisely the data they need.

The schema acts as a contract between the API server and its clients.

It defines:

* Available object types.
* Fields and their data types.
* Relationships between objects.
* Query operations for reading data.
* Mutation operations for modifying data.
* Subscription operations for receiving real-time updates.
* Arguments accepted by fields.
* Input types and enumerations.

A GraphQL server validates incoming operations against its schema before executing them.

# 🗁 What Is GraphQL?

GraphQL is a query language for APIs and a runtime for executing those queries against a defined type system.

It was developed at Facebook and released publicly in 2015.

A GraphQL API commonly exposes a single endpoint:

```http
POST /graphql
```

Clients send GraphQL operations to this endpoint.

For example:

```graphql
query {
  user(id: 1) {
    id
    name
    email
  }
}
```

The server returns only the requested fields:

```json
{
  "data": {
    "user": {
      "id": 1,
      "name": "Alice",
      "email": "alice@example.com"
    }
  }
}
```

The schema determines whether the requested operation and fields are valid.

# 🗁 What Is a GraphQL Schema?

A GraphQL schema describes the capabilities of a GraphQL API.

Consider a simple user API.

Its schema might define:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}
```

This declares a `User` object type with three fields.

* `id` uses the `ID` scalar type.
* `name` uses the `String` scalar type.
* `email` uses the `String` scalar type.
* `!` indicates that each field is non-nullable.

The schema describes the structure of the API, not necessarily the internal database structure.

For example, a database might store a user's first and last names separately, while the GraphQL API exposes a single `name` field.

The API schema is a public contract designed around client requirements.

# 🗁 Schema Definition Language

GraphQL provides a language called Schema Definition Language (SDL) for describing schemas.

SDL uses a readable syntax to define types, fields, arguments, and operations.

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  age: Int
}
```

A schema can also define relationships:

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  author: User!
}
```

In this example:

* A user can have multiple posts.
* Every post has an author.
* A post's author is represented by a `User` object.

SDL is commonly used in schema-first GraphQL development.

# 🗁 GraphQL Schema Structure

A GraphQL schema can contain several kinds of definitions.

| Definition | Purpose |
| --- | --- |
| Scalar | Represents a primitive value |
| Object | Defines an API object and its fields |
| Query | Defines read operations |
| Mutation | Defines write operations |
| Subscription | Defines real-time operations |
| Input | Defines structured input data |
| Enum | Defines a fixed set of values |
| Interface | Defines shared object fields |
| Union | Represents one of several object types |
| Directive | Modifies schema or execution behavior |

Example schema:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  published: Boolean!
  author: User!
}

type Query {
  users: [User!]!
  user(id: ID!): User
}

type Mutation {
  createUser(name: String!, email: String!): User!
}

type Subscription {
  userCreated: User!
}
```

This schema defines user and post objects, their relationship, and the three root operation types.

# 🗁 Scalar Types

Scalar types represent individual values rather than objects containing multiple fields.

GraphQL provides five built-in scalar types.

| Scalar | Description | Example |
| --- | --- | --- |
| `Int` | Signed 32-bit integer | `25` |
| `Float` | Floating-point number | `19.99` |
| `String` | UTF-8 string | `"Alice"` |
| `Boolean` | True or false | `true` |
| `ID` | Identifier value | `"user-123"` |

Example:

```graphql
type Product {
  id: ID!
  name: String!
  price: Float!
  quantity: Int!
  available: Boolean!
}
```

A query might return:

```json
{
  "data": {
    "product": {
      "id": "product-101",
      "name": "Mechanical Keyboard",
      "price": 79.99,
      "quantity": 12,
      "available": true
    }
  }
}
```

**Understanding the ID scalar**

The `ID` scalar represents an identifier.

Although its serialized representation is commonly a string, it can accept string or integer inputs according to GraphQL ID coercion rules.

For example:

```graphql
type User {
  id: ID!
}
```

An ID might be:

```text
"101"
```

Or:

```text
"user_101"
```

An ID does not automatically guarantee uniqueness in a database. The application must enforce the required identity constraints.

# 🗁 Non-Null Types

GraphQL uses the exclamation mark (`!`) to indicate that a field or input value cannot be null.

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String
}
```

Here:

* `id` must return a value.
* `name` must return a value.
* `email` may return `null`.

Compare:

```graphql
name: String
```

With:

```graphql
name: String!
```

The first allows a nullable result.

The second requires a non-null result.

Non-null constraints are important because they communicate guarantees to API consumers.

If a resolver returns `null` for a non-null field, GraphQL reports an execution error and propagates the null value to the nearest nullable parent.

This behavior is called null propagation.

# 🗁 List Types

GraphQL uses square brackets (`[]`) to define list types.

Example:

```graphql
type User {
  id: ID!
  posts: [Post!]!
}
```

This means:

* `posts` itself cannot be null.
* Every item inside `posts` cannot be null.
* The list can contain zero or more posts.

GraphQL list types can have different nullability combinations.

| Definition | Meaning |
| --- | --- |
| `[User]` | List may be null; items may be null |
| `[User!]` | List may be null; items cannot be null |
| `[User]!` | List cannot be null; items may be null |
| `[User!]!` | List cannot be null; items cannot be null |

For example:

```graphql
type Query {
  users: [User!]!
  featuredUser: User
}
```

The `users` field must return a list, and every element must be a valid non-null `User`.

The `featuredUser` field may return a user or `null`.

# 🗁 Object Types

Object types define structured data that contains fields.

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  age: Int
}
```

A client can select individual fields:

```graphql
query {
  user(id: "101") {
    id
    name
  }
}
```

The server may return:

```json
{
  "data": {
    "user": {
      "id": "101",
      "name": "Alice"
    }
  }
}
```

The client does not need to request every field defined by the object type.

Object types are the foundation of most GraphQL API schemas.

# 🗁 Relationships Between Object Types

GraphQL allows object types to reference other object types.

Consider a blogging application.

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
}
```

A user can have multiple posts, and each post references an author.

The client can request related information in a single operation:

```graphql
query {
  user(id: "101") {
    name

    posts {
      id
      title
    }
  }
}
```

Response:

```json
{
  "data": {
    "user": {
      "name": "Alice",
      "posts": [
        {
          "id": "post-1",
          "title": "GraphQL Introduction"
        },
        {
          "id": "post-2",
          "title": "Understanding GraphQL Types"
        }
      ]
    }
  }
}
```

The schema describes the relationship, while resolvers determine how the related data is retrieved.

# 🗁 Root Operation Types

GraphQL defines three standard root operation types:

* `Query`
* `Mutation`
* `Subscription`

Each operation type provides a different capability.

**Query**

Queries retrieve data.

```graphql
type Query {
  users: [User!]!
  user(id: ID!): User
}
```

Example operation:

```graphql
query {
  users {
    id
    name
  }
}
```

**Mutation**

Mutations modify data.

```graphql
type Mutation {
  createUser(name: String!, email: String!): User!
  deleteUser(id: ID!): Boolean!
}
```

Example operation:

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

**Subscription**

Subscriptions provide a mechanism for receiving updates over time.

```graphql
type Subscription {
  userCreated: User!
}
```

Example operation:

```graphql
subscription {
  userCreated {
    id
    name
  }
}
```

A GraphQL schema does not automatically implement these operations. The server must provide the corresponding execution logic.

# 🗁 Arguments in Schema Fields

GraphQL fields can accept arguments.

Arguments allow clients to customize the requested data.

Example:

```graphql
type Query {
  user(id: ID!): User
  users(limit: Int, active: Boolean): [User!]!
}
```

A client can provide arguments:

```graphql
query {
  users(limit: 10, active: true) {
    id
    name
  }
}
```

Arguments can be used for:

* Filtering.
* Pagination.
* Searching.
* Sorting.
* Selecting a specific resource.
* Configuring field behavior.

Arguments are part of the schema contract and have explicitly defined types.

# 🗁 Input Types

Input object types define structured data that clients can provide to fields.

They are especially useful for mutations.

Example:

```graphql
input CreateUserInput {
  name: String!
  email: String!
  age: Int
}

type Mutation {
  createUser(input: CreateUserInput!): User!
}
```

Client operation:

```graphql
mutation {
  createUser(
    input: {
      name: "Alice"
      email: "alice@example.com"
      age: 25
    }
  ) {
    id
    name
    email
  }
}
```

Input types make complex mutation arguments easier to organize.

They are different from output object types.

A GraphQL input object cannot contain arbitrary output object fields, interfaces, or unions. It is designed specifically for input values.

# 🗁 Enumerations

Enums define a fixed set of permitted values.

Example:

```graphql
enum UserRole {
  ADMIN
  EDITOR
  USER
}

type User {
  id: ID!
  name: String!
  role: UserRole!
}
```

A query can request the role:

```graphql
query {
  user(id: "101") {
    name
    role
  }
}
```

A mutation can use an enum as an input:

```graphql
input UpdateUserRoleInput {
  role: UserRole!
}
```

Enums help constrain values and make API contracts easier to understand.

They are useful for:

* User roles.
* Order statuses.
* Payment statuses.
* Product categories.
* Notification types.

# 🗁 Interfaces

Interfaces define a shared set of fields that implementing object types must provide.

Example:

```graphql
interface Node {
  id: ID!
}

type User implements Node {
  id: ID!
  name: String!
  email: String!
}

type Post implements Node {
  id: ID!
  title: String!
  content: String!
}
```

Both `User` and `Post` implement the `Node` interface.

The interface provides a common contract:

```graphql
id: ID!
```

Interfaces are useful when different object types share common fields or behavior.

# 🗁 Union Types

Union types represent a value that can be one of several object types.

Example:

```graphql
type User {
  id: ID!
  name: String!
}

type Post {
  id: ID!
  title: String!
}

union SearchResult = User | Post

type Query {
  search(term: String!): [SearchResult!]!
}
```

A client can use inline fragments to select fields based on the returned object type:

```graphql
query {
  search(term: "GraphQL") {
    ... on User {
      id
      name
    }

    ... on Post {
      id
      title
    }
  }
}
```

A union does not define shared fields directly. If a common contract is required, an interface may be more appropriate.

# 🗁 Custom Scalar Types

GraphQL's built-in scalar types may not cover every application requirement.

Custom scalars allow developers to define additional value types.

Common examples include:

* DateTime.
* Date.
* Email.
* URL.
* UUID.
* JSON.

Schema example:

```graphql
scalar DateTime
scalar UUID

type User {
  id: UUID!
  name: String!
  createdAt: DateTime!
}
```

A custom scalar requires server-side implementation that defines how values are serialized, parsed from variables, and parsed from inline literals.

For example, a DateTime scalar may serialize date values into ISO 8601 strings.

Custom scalars should have clear validation and serialization rules.

# 🗁 Directives

Directives provide additional instructions to the GraphQL execution system or schema tooling.

GraphQL includes built-in directives.

**@include**

Includes a field only when the specified condition is true.

```graphql
query GetUser($showEmail: Boolean!) {
  user(id: "101") {
    id
    name

    email @include(if: $showEmail)
  }
}
```

**@skip**

Skips a field when the specified condition is true.

```graphql
query GetUser($hideEmail: Boolean!) {
  user(id: "101") {
    id
    name

    email @skip(if: $hideEmail)
  }
}
```

**@deprecated**

Marks a schema element as deprecated.

```graphql
type User {
  id: ID!
  name: String!

  username: String
    @deprecated(reason: "Use name instead.")
}
```

Directives are also extensible, allowing schema authors to define custom behavior through appropriate server or tooling implementations.

# 🗁 Schema Validation

GraphQL validates an operation against the schema before executing it.

Consider this schema:

```graphql
type User {
  id: ID!
  name: String!
}

type Query {
  user(id: ID!): User
}
```

A valid query:

```graphql
query {
  user(id: "101") {
    id
    name
  }
}
```

An invalid query:

```graphql
query {
  user(id: "101") {
    id
    name
    email
  }
}
```

The query requests an `email` field that does not exist on `User`.

GraphQL rejects the invalid operation with a validation error.

Schema validation helps detect problems before resolver execution.

However, schema validation does not replace application-level validation, authorization, or business-rule enforcement.

# 🗁 Schema-First and Code-First Approaches

There are two common approaches to defining GraphQL schemas.

**Schema-first**

Developers write the GraphQL SDL first.

Example:

```graphql
type User {
  id: ID!
  name: String!
}

type Query {
  users: [User!]!
}
```

The server then implements resolvers that satisfy the schema.

Advantages:

* Clear API contract.
* Easy to review schema changes.
* Language-independent schema definition.
* Suitable for API-first development.

Considerations:

* Type definitions and implementation may need coordination.
* Generated types or tooling can help reduce duplication.

**Code-first**

Developers define schema types through programming-language classes, decorators, or other code constructs.

For example, NestJS supports code-first GraphQL development:

```typescript
import {
  Field,
  ID,
  ObjectType,
} from "@nestjs/graphql";

@ObjectType()
export class User {
  @Field(() => ID)
  id: string;

  @Field()
  name: string;
}
```

The GraphQL schema is generated from the code definitions.

Advantages:

* Integrates schema definitions with application code.
* Can provide strong TypeScript integration.
* Reduces manual duplication when configured correctly.

Considerations:

* Schema structure may be less immediately visible.
* Decorator configuration requires care.
* Generated schema changes still need review.

Both approaches can produce the same GraphQL schema.

# 🗁 Schema Design Best Practices

* Design the schema around client-facing domain concepts.
* Use descriptive and consistent type names.
* Prefer clear field names that communicate meaning.
* Use non-null types when the API can genuinely guarantee a value.
* Model relationships explicitly.
* Use input types for complex mutation arguments.
* Use enums for constrained sets of values.
* Introduce custom scalars only when they provide meaningful value.
* Use interfaces when different types share a contract.
* Use unions when a field can return different object types.
* Deprecate old fields before removing them.
* Keep API types independent from database implementation details.
* Avoid exposing sensitive internal fields.
* Review schema changes for backward compatibility.
* Document custom scalars and important field behavior.

# 🗁 Common Schema Design Mistakes

**Overusing non-null fields**

Declaring every field as non-null can make resolver failures propagate farther than expected.

Use non-null constraints only when the server can reliably guarantee a value.

**Exposing database models directly**

Database tables and GraphQL types serve different purposes.

Directly exposing database structures can make the public API tightly coupled to internal implementation details.

**Using overly generic field names**

Fields such as `data`, `value`, or `result` may be difficult for clients to understand without context.

Prefer descriptive domain-specific names.

**Creating unnecessary custom scalars**

A custom scalar introduces parsing and serialization responsibilities.

Use built-in types when they adequately represent the value.

**Ignoring schema compatibility**

Removing fields or changing their types can break existing clients.

Use deprecation and a migration strategy for incompatible changes.

**Putting business logic in the schema**

SDL defines the API contract. Business rules belong in application services and domain logic, not in the schema definition itself.

# 🗁 Practice Exercises

**Exercise: Create a user schema**

Define a `User` object with:

* `id`
* `name`
* `email`
* `age`
* `createdAt`

Choose appropriate scalar and nullability types.

**Exercise: Model relationships**

Create `User`, `Post`, and `Comment` object types.

Model these relationships:

* A user can create multiple posts.
* A post belongs to one author.
* A post can contain multiple comments.
* Every comment belongs to one post.

**Exercise: Create root operations**

Define:

* A query for retrieving all users.
* A query for retrieving one user by ID.
* A mutation for creating a user.
* A mutation for updating a user.
* A subscription for receiving newly created users.

**Exercise: Use input types**

Create a `CreateProductInput` type containing:

* `name`
* `description`
* `price`
* `quantity`

Use this input type in a `createProduct` mutation.

**Exercise: Use enums**

Create an `OrderStatus` enum with:

* `PENDING`
* `CONFIRMED`
* `SHIPPED`
* `DELIVERED`
* `CANCELLED`

Use it in an `Order` object type.

**Exercise: Use interfaces and unions**

Create a `Node` interface implemented by `User` and `Post`.

Then create a `SearchResult` union containing both types.

**Exercise: Identify invalid operations**

Given a schema, write several valid and invalid queries.

Identify why each invalid operation fails schema validation.

**Exercise: Schema-first vs code-first**

Create a small user schema using SDL, then implement the equivalent schema using NestJS code-first decorators.

Compare the generated schema structures.

# 🗁 Key Takeaways

* A GraphQL schema defines the public contract of a GraphQL API.
* Schema Definition Language (SDL) provides a readable way to define schemas.
* Scalar types represent individual values.
* Object types define structured data.
* Non-null and list modifiers control field nullability.
* Queries, mutations, and subscriptions define the root operations.
* Input types organize structured client input.
* Enums constrain values to a predefined set.
* Interfaces define shared object contracts.
* Unions represent one of several possible object types.
* Custom scalars support application-specific value types.
* Directives provide additional instructions for fields and schema elements.
* GraphQL validates operations against the schema before execution.
* Schema-first and code-first are two common approaches to schema development.
* A well-designed schema should be clear, consistent, maintainable, and independent of internal database structures.
