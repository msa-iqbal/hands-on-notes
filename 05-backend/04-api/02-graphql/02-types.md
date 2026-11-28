# GraphQL Types

GraphQL uses a strongly typed system to define the structure of data exposed by an API.

Every field in a GraphQL schema has a type that determines what kind of value it can return or accept.

Types are fundamental to GraphQL because they enable:

* Schema validation.
* Predictable API contracts.
* Automatic documentation.
* Type-safe client development.
* Clear relationships between data.
* Consistent request and response structures.

For example:

```graphql
type User {
  id: ID!
  name: String!
  age: Int
  email: String
  isActive: Boolean!
}
```

This schema defines a `User` type with five fields.

Each field has a specific type and nullability requirement.

Understanding GraphQL types is essential for designing reliable schemas and building maintainable GraphQL APIs.

# 🗁 GraphQL Type System

GraphQL provides several categories of types.

| Type category | Purpose |
| --- | --- |
| Scalar | Represents a single primitive value |
| Object | Represents structured data |
| Input Object | Represents structured input |
| Enum | Represents a predefined set of values |
| Interface | Defines a shared object contract |
| Union | Represents one of several object types |
| List | Represents multiple values |
| Non-Null | Prevents a value from being null |

These types work together to describe the complete API contract.

# 🗁 Scalar Types

Scalar types represent individual values.

GraphQL provides five built-in scalar types:

* `Int`
* `Float`
* `String`
* `Boolean`
* `ID`

**Int**

Represents a signed 32-bit integer.

```graphql
type Product {
  quantity: Int!
  stockCount: Int
}
```

Example value:

```graphql
quantity: 25
```

The valid range is:

```text
-2147483648 to 2147483647
```

Use `Int` for whole-number values within this range.

**Float**

Represents a floating-point number.

```graphql
type Product {
  price: Float!
  discount: Float
}
```

Example:

```graphql
price: 49.99
```

Use `Float` for decimal numeric values, while remembering that floating-point arithmetic can introduce precision issues.

For financial calculations, consider storing monetary values in integer minor units or using an appropriate decimal representation in the application layer.

**String**

Represents textual data.

```graphql
type User {
  name: String!
  email: String!
}
```

Example:

```graphql
name: "Alice"
```

**Boolean**

Represents a logical value.

Possible values:

```graphql
true
false
```

Example:

```graphql
type User {
  isActive: Boolean!
  isVerified: Boolean!
}
```

**ID**

Represents an identifier.

```graphql
type User {
  id: ID!
}
```

Example:

```graphql
id: "user-101"
```

The `ID` scalar is serialized as a string. It is intended for identifiers rather than general-purpose text.

# 🗁 Scalar Type Serialization

GraphQL scalars define how values are represented when they move between the server and client.

For example:

```graphql
type Product {
  id: ID!
  price: Float!
  available: Boolean!
}
```

A response might contain:

```json
{
  "data": {
    "product": {
      "id": "product-101",
      "price": 79.99,
      "available": true
    }
  }
}
```

GraphQL validates and coerces scalar values according to the rules of each scalar.

A value that does not satisfy the expected type can cause an input coercion or execution error.

# 🗁 Object Types

Object types represent structured entities containing fields.

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  age: Int
}
```

An object type can contain:

* Scalar fields.
* References to other object types.
* Lists of other types.
* Fields with arguments.

Consider a blog application:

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

The `User` and `Post` types reference each other.

This allows clients to traverse relationships through GraphQL queries.

Example:

```graphql
query {
  user(id: "user-101") {
    name

    posts {
      title
      author {
        name
      }
    }
  }
}
```

Object types describe the shape of returned data. They are not directly usable as mutation input types.

# 🗁 Input Object Types

Input object types represent structured values supplied by clients.

They are commonly used for mutations and fields that accept complex arguments.

Example:

```graphql
input CreateUserInput {
  name: String!
  email: String!
  age: Int
}
```

Use the input type in a mutation:

```graphql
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

Input types help keep mutation signatures clean and organized.

**Input types vs object types**

| Feature | Object type | Input object type |
| --- | --- | --- |
| Definition | `type` | `input` |
| Purpose | Output data | Input data |
| Used for | Query results | Arguments and variables |
| Can contain object fields | Yes | No |
| Can contain interfaces | Yes, through implementation | No |
| Can contain unions | As a field's return type | No |

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

input UpdateUserInput {
  name: String
  email: String
}
```

A `User` represents returned data, while `UpdateUserInput` represents data that a client can submit.

# 🗁 Enum Types

Enums define a fixed set of permitted values.

Example:

```graphql
enum UserRole {
  ADMIN
  EDITOR
  USER
}
```

Use an enum in an object type:

```graphql
type User {
  id: ID!
  name: String!
  role: UserRole!
}
```

Use it as an input:

```graphql
input CreateUserInput {
  name: String!
  role: UserRole!
}
```

Example mutation:

```graphql
mutation {
  createUser(
    input: {
      name: "Alice"
      role: ADMIN
    }
  ) {
    id
    name
    role
  }
}
```

Enum values are written as GraphQL enum tokens rather than quoted strings.

**Common use cases**

* User roles.
* Order statuses.
* Payment methods.
* Account states.
* Notification categories.
* Product availability.

Example:

```graphql
enum OrderStatus {
  PENDING
  CONFIRMED
  PROCESSING
  SHIPPED
  DELIVERED
  CANCELLED
}
```

Enums help prevent arbitrary values from entering the API.

# 🗁 Interface Types

An interface defines a shared set of fields that implementing object types must provide.

Example:

```graphql
interface Node {
  id: ID!
}
```

Implement the interface:

```graphql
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

Both `User` and `Post` must provide the `id` field.

A query can return an interface:

```graphql
type Query {
  node(id: ID!): Node
}
```

Clients can use inline fragments to request fields specific to the concrete object:

```graphql
query {
  node(id: "101") {
    id

    ... on User {
      name
      email
    }

    ... on Post {
      title
    }
  }
}
```

Interfaces are useful when multiple object types share common fields or represent related domain concepts.

# 🗁 Union Types

A union represents a value that can be one of several object types.

Unlike interfaces, unions do not define common fields.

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

type Product {
  id: ID!
  name: String!
  price: Float!
}

union SearchResult = User | Post | Product
```

Define a query:

```graphql
type Query {
  search(term: String!): [SearchResult!]!
}
```

Clients can select fields using inline fragments:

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

    ... on Product {
      id
      name
      price
    }
  }
}
```

Union types are useful when an operation can return different kinds of objects.

**Interface vs Union**

| Feature | Interface | Union |
| --- | --- | --- |
| Defines shared fields | Yes | No |
| Implemented by objects | Yes | No |
| Represents multiple object types | Yes | Yes |
| Supports inline fragments | Yes | Yes |
| Common use | Shared contracts | Multiple possible result types |

Use an interface when object types share a meaningful contract.

Use a union when different object types can be returned without requiring shared fields.

# 🗁 List Types

List types represent collections of values.

GraphQL uses square brackets to define a list.

Example:

```graphql
type User {
  id: ID!
  name: String!
}

type Query {
  users: [User]
}
```

The `users` field returns a list of users.

A possible response:

```json
{
  "data": {
    "users": [
      {
        "id": "1",
        "name": "Alice"
      },
      {
        "id": "2",
        "name": "Bob"
      }
    ]
  }
}
```

Lists can contain scalar values, object types, enums, or other supported output types.

Example:

```graphql
type Product {
  id: ID!
  tags: [String!]!
}
```

Possible response:

```json
{
  "data": {
    "product": {
      "id": "product-101",
      "tags": [
        "electronics",
        "accessories",
        "computer"
      ]
    }
  }
}
```

# 🗁 Non-Null Types

GraphQL uses `!` to indicate that a value cannot be null.

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String
}
```

The `id` and `name` fields are non-nullable.

The `email` field is nullable.

Non-null types can be applied to:

* Scalar fields.
* Object fields.
* List fields.
* List elements.
* Input fields.
* Arguments.

Example:

```graphql
type Query {
  user(id: ID!): User
}
```

The `id` argument must be provided with a non-null value.

However, the query may return `null` because the `user` return type is nullable.

# 🗁 List and Non-Null Combinations

GraphQL supports different combinations of list and non-null modifiers.

Consider:

```graphql
type Query {
  usersA: [User]
  usersB: [User!]
  usersC: [User]!
  usersD: [User!]!
}
```

Their meanings differ.

| Type | List nullable? | Items nullable? |
| --- | --- | --- |
| `[User]` | Yes | Yes |
| `[User!]` | Yes | No |
| `[User]!` | No | Yes |
| `[User!]!` | No | No |

**Nullable list with nullable elements**

```graphql
users: [User]
```

Possible values:

```json
null
```

```json
[]
```

```json
[
  {
    "id": "1"
  },
  null
]
```

**Nullable list with non-null elements**

```graphql
users: [User!]
```

Possible values:

```json
null
```

```json
[]
```

```json
[
  {
    "id": "1"
  },
  {
    "id": "2"
  }
]
```

A null element is not permitted.

**Non-null list with nullable elements**

```graphql
users: [User]!
```

Possible values:

```json
[]
```

```json
[
  {
    "id": "1"
  },
  null
]
```

The list itself cannot be null, but individual elements can be null.

**Non-null list with non-null elements**

```graphql
users: [User!]!
```

Possible values:

```json
[]
```

```json
[
  {
    "id": "1"
  },
  {
    "id": "2"
  }
]
```

Neither the list nor its elements can be null.

# 🗁 Null Propagation

Non-null types affect GraphQL execution error handling.

Suppose a schema defines:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

type Query {
  user: User
}
```

If the `email` resolver returns `null`, GraphQL cannot satisfy the non-null requirement.

The error propagates to the parent `User` object.

Because `user` is nullable, GraphQL can return:

```json
{
  "data": {
    "user": null
  },
  "errors": [
    {
      "message": "Cannot return null for non-nullable field User.email."
    }
  ]
}
```

The exact error message depends on the GraphQL implementation.

If the parent field were also non-null, propagation would continue to its parent until a nullable boundary is reached or the entire data result becomes null.

This behavior is called null bubbling or null propagation.

It is important when deciding where non-null constraints belong.

# 🗁 Custom Scalar Types

Custom scalars represent application-specific values.

For example:

```graphql
scalar DateTime
scalar UUID
scalar EmailAddress
```

Use them in object types:

```graphql
type User {
  id: UUID!
  name: String!
  email: EmailAddress!
  createdAt: DateTime!
}
```

A custom scalar implementation defines:

* Serialization of server values into response values.
* Parsing of client-provided variable values.
* Parsing of inline literal values.

For example, a DateTime scalar might accept valid ISO 8601 date-time values and serialize them into a standardized string representation.

Custom scalar definitions in SDL do not automatically provide parsing or validation behavior. Their runtime implementation must be registered with the GraphQL server.

# 🗁 Built-In Directives and Types

GraphQL also provides directives that can influence field execution.

**@include**

```graphql
query GetUser($showEmail: Boolean!) {
  user(id: "101") {
    id
    name
    email @include(if: $showEmail)
  }
}
```

The email field is included only when `showEmail` is true.

**@skip**

```graphql
query GetUser($hideEmail: Boolean!) {
  user(id: "101") {
    id
    name
    email @skip(if: $hideEmail)
  }
}
```

The email field is skipped when `hideEmail` is true.

**@deprecated**

```graphql
type User {
  id: ID!
  name: String!

  username: String
    @deprecated(reason: "Use name instead.")
}
```

The directive communicates that a schema field should no longer be used in new client development.

# 🗁 Type Modifiers and Compatibility

GraphQL types are part of the public API contract. Changing them can affect existing clients.

For example, changing:

```graphql
type User {
  age: Int
}
```

To:

```graphql
type User {
  age: String
}
```

is a breaking change because clients expecting an integer may no longer work.

Similarly, changing:

```graphql
email: String
```

To:

```graphql
email: String!
```

can break existing behavior if the server cannot always provide an email address.

Adding a new optional field is generally backward-compatible:

```graphql
type User {
  id: ID!
  name: String!
  email: String
  phone: String
}
```

However, changing nullability, removing fields, or modifying field types should be evaluated carefully.

# 🗁 Type Design Best Practices

* Choose scalar types according to the actual meaning of each value.
* Use `ID` for identifiers.
* Use `Int` only when values fit the signed 32-bit range.
* Use `Float` for suitable floating-point values.
* Consider precision requirements when modeling financial data.
* Use descriptive object and field names.
* Use input objects for complex mutation arguments.
* Use enums for constrained values.
* Use interfaces for shared contracts.
* Use unions for fields that can return different object types.
* Apply non-null modifiers only when the server can guarantee non-null values.
* Keep custom scalar behavior consistent and well documented.
* Avoid exposing internal database types unnecessarily.
* Review type changes for compatibility.
* Prefer domain-oriented types over generic structures.

# 🗁 Common Type Design Mistakes

**Using String for everything**

Example:

```graphql
type Product {
  id: String!
  price: String!
  quantity: String!
  available: String!
}
```

This weakens the schema contract.

Prefer appropriate scalar types:

```graphql
type Product {
  id: ID!
  price: Float!
  quantity: Int!
  available: Boolean!
}
```

**Making every field non-null**

Non-null constraints should reflect actual guarantees.

If a field can legitimately be unavailable, making it non-null may introduce unnecessary execution failures.

**Using output object types as input**

GraphQL object types cannot be used directly as input object types.

Define a separate input type:

```graphql
input CreateUserInput {
  name: String!
  email: String!
}
```

**Confusing interfaces and unions**

An interface defines shared fields.

A union represents several possible object types without defining shared fields.

Choose based on the domain relationship.

**Ignoring null propagation**

Non-null fields affect how execution errors propagate through parent fields.

Understand the consequences before marking fields non-null.

# 🗁 Practice Exercises

**Exercise: Design scalar types**

Create a `Product` type containing:

* Product identifier.
* Product name.
* Description.
* Price.
* Quantity.
* Availability.
* Creation date.

Choose appropriate scalar types and explain your choices.

**Exercise: Practice nullability**

Define these fields:

* A required user ID.
* A required user name.
* An optional email.
* A required list of users with no null elements.
* An optional list of nullable comments.

Write the correct GraphQL type definitions.

**Exercise: Create input types**

Create `CreateProductInput` and `UpdateProductInput`.

The create input should require a product name and price.

The update input should allow partial updates.

**Exercise: Create an enum**

Define a `PaymentStatus` enum containing:

* `PENDING`
* `PROCESSING`
* `COMPLETED`
* `FAILED`
* `REFUNDED`

Use it in a `Payment` object type.

**Exercise: Implement an interface**

Create a `Timestamped` interface with:

* `createdAt`
* `updatedAt`

Implement it in `User` and `Post`.

**Exercise: Implement a union**

Create a `Notification` union that can represent:

* `MessageNotification`
* `CommentNotification`
* `FollowNotification`

Write a query using inline fragments to retrieve the correct fields.

**Exercise: Understand null propagation**

Create a schema with a non-null field nested inside a nullable object.

Simulate a resolver returning null for that field.

Explain how the error propagates and what the client receives.

**Exercise: Review compatibility**

For each proposed change, identify whether it is potentially breaking:

* Adding an optional field.
* Removing a field.
* Changing `String` to `Int`.
* Changing a nullable field to non-null.
* Adding a new enum value.
* Renaming an enum value.
* Changing a list element from nullable to non-null.

Explain your reasoning and consider the impact on existing clients.

# 🗁 Key Takeaways

* GraphQL uses a strongly typed schema system.
* Scalar types represent individual values.
* Object types define structured output data.
* Input object types define structured client input.
* Enums restrict values to a predefined set.
* Interfaces define shared object contracts.
* Unions represent multiple possible object types.
* List types represent collections.
* Non-null modifiers enforce nullability guarantees.
* Null propagation determines how execution errors affect parent fields.
* Custom scalars support application-specific value formats.
* Directives provide additional execution and schema instructions.
* Type changes can affect API compatibility and should be reviewed carefully.
