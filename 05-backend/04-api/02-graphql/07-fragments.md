# GraphQL Fragments

GraphQL fragments are reusable selections of fields that can be included in multiple GraphQL operations.

They help reduce duplication when different queries or mutations need the same fields from an object type.

Consider two queries that retrieve user information:

```graphql
query GetUser {
  user(id: "user-101") {
    id
    name
    email
    createdAt
  }
}

query GetUsers {
  users {
    id
    name
    email
    createdAt
  }
}
```

Both queries request the same user fields.

Instead of repeating these selections, you can define a fragment and reuse it:

```graphql
fragment UserFields on User {
  id
  name
  email
  createdAt
}

query GetUser {
  user(id: "user-101") {
    ...UserFields
  }
}

query GetUsers {
  users {
    ...UserFields
  }
}
```

The fragment defines a reusable field selection for the `User` type.

# 🗁 Fragment Syntax

A GraphQL fragment uses the `fragment` keyword.

General syntax:

```graphql
fragment FragmentName on TypeName {
  field1
  field2
  field3
}
```

The syntax contains:

* `fragment`: Declares a fragment.
* `FragmentName`: The fragment's unique name within the document.
* `on`: Specifies the GraphQL type on which the fragment applies.
* `TypeName`: The object, interface, or union type.
* Selection set: Defines the fields to retrieve.

Example:

```graphql
fragment ProductFields on Product {
  id
  name
  price
}
```

The fragment can then be included in an operation using the spread syntax:

```graphql
query {
  products {
    ...ProductFields
  }
}
```

The `...` operator indicates that the fragment's field selections should be included at that location.

# 🗁 Reusing Fragments

Fragments are especially useful when multiple operations need the same object fields.

Consider these operations:

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
    email
  }
}

query GetUsers {
  users {
    id
    name
    email
  }
}

query SearchUsers($keyword: String!) {
  searchUsers(keyword: $keyword) {
    id
    name
    email
  }
}
```

Define a reusable fragment:

```graphql
fragment UserBasicFields on User {
  id
  name
  email
}
```

Use it across all operations:

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    ...UserBasicFields
  }
}

query GetUsers {
  users {
    ...UserBasicFields
  }
}

query SearchUsers($keyword: String!) {
  searchUsers(keyword: $keyword) {
    ...UserBasicFields
  }
}
```

Benefits include:

* Less duplicated GraphQL code.
* Consistent field selections.
* Easier maintenance.
* Reusable query definitions.
* Improved readability for complex operations.

Fragments improve operation organization, but they do not automatically reduce the amount of data requested from the server.

# 🗁 Fragments on Object Types

A fragment can target a specific object type.

Schema:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  role: String!
}

type Product {
  id: ID!
  name: String!
  price: Float!
}
```

User fragment:

```graphql
fragment UserDetails on User {
  id
  name
  email
  role
}
```

Product fragment:

```graphql
fragment ProductDetails on Product {
  id
  name
  price
}
```

These fragments can only be applied where the corresponding type is valid.

For example:

```graphql
query {
  users {
    ...UserDetails
  }

  products {
    ...ProductDetails
  }
}
```

A fragment cannot be applied to an incompatible object type.

# 🗁 Nested Fragments

Fragments can be used inside other fragments.

This is useful when object types contain relationships.

Schema:

```graphql
type User {
  id: ID!
  name: String!
  profile: Profile
}

type Profile {
  bio: String
  avatar: String
}
```

Define a fragment for the profile:

```graphql
fragment ProfileFields on Profile {
  bio
  avatar
}
```

Define a fragment for the user:

```graphql
fragment UserFields on User {
  id
  name

  profile {
    ...ProfileFields
  }
}
```

Use the user fragment:

```graphql
query {
  user(id: "user-101") {
    ...UserFields
  }
}
```

The resulting selection includes the user's ID, name, and nested profile fields.

Fragments can reference other fragments, but circular fragment references are invalid.

# 🗁 Fragments with Variables

Fragments do not declare independent variable definitions.

However, they can use variables defined by the operation that includes them.

For example:

```graphql
fragment ProductFields on Product {
  id
  name
  price
  isAvailable
}

query GetProducts($minPrice: Float!) {
  products(minPrice: $minPrice) {
    ...ProductFields
  }
}
```

Variables belong to the operation:

```json
{
  "minPrice": 50
}
```

The fragment only defines a selection set. It does not introduce its own operation-level variables.

If a fragment references a variable, the operation using that fragment must declare the variable.

# 🗁 Inline Fragments

Inline fragments allow clients to select fields conditionally based on a GraphQL type.

They are especially useful with interfaces and union types.

General syntax:

```graphql
... on TypeName {
  field1
  field2
}
```

Unlike named fragments, inline fragments do not require a separate fragment declaration.

# 🗁 Inline Fragments with Interfaces

Consider an interface:

```graphql
interface User {
  id: ID!
  name: String!
}

type Admin implements User {
  id: ID!
  name: String!
  permissions: [String!]!
}

type Customer implements User {
  id: ID!
  name: String!
  loyaltyPoints: Int!
}
```

The `User` interface defines fields shared by both types.

A query can retrieve common fields and conditionally retrieve type-specific fields:

```graphql
query {
  users {
    id
    name

    ... on Admin {
      permissions
    }

    ... on Customer {
      loyaltyPoints
    }
  }
}
```

The server returns fields according to the actual runtime type of each object.

Example response:

```json
{
  "data": {
    "users": [
      {
        "id": "user-101",
        "name": "Alice",
        "permissions": [
          "MANAGE_USERS",
          "MANAGE_PRODUCTS"
        ]
      },
      {
        "id": "user-102",
        "name": "Bob",
        "loyaltyPoints": 250
      }
    ]
  }
}
```

This allows one operation to handle multiple concrete object types.

# 🗁 Inline Fragments with Union Types

A union type represents a value that can be one of several object types.

Consider a search result:

```graphql
type User {
  id: ID!
  name: String!
}

type Product {
  id: ID!
  name: String!
  price: Float!
}

type Article {
  id: ID!
  title: String!
}

union SearchResult = User | Product | Article
```

A query can select fields according to the actual result type:

```graphql
query {
  search(keyword: "keyboard") {
    ... on User {
      id
      name
    }

    ... on Product {
      id
      name
      price
    }

    ... on Article {
      id
      title
    }
  }
}
```

A union type does not declare shared fields directly. Type-specific selections must be made through inline fragments or named fragments on the concrete object types.

# 🗁 Named Fragments on Interfaces and Unions

Named fragments can also target interfaces and unions.

For an interface:

```graphql
fragment UserCommonFields on User {
  id
  name
}
```

For a union:

```graphql
fragment SearchResultFields on SearchResult {
  ... on User {
    id
    name
  }

  ... on Product {
    id
    name
    price
  }

  ... on Article {
    id
    title
  }
}
```

Use them in an operation:

```graphql
query Search($keyword: String!) {
  search(keyword: $keyword) {
    ...SearchResultFields
  }
}
```

This keeps complex polymorphic selections organized and reusable.

# 🗁 The `__typename` Field

GraphQL provides a built-in meta-field called `__typename`.

It returns the concrete object type of the current result.

Example:

```graphql
query {
  search(keyword: "keyboard") {
    __typename

    ... on User {
      id
      name
    }

    ... on Product {
      id
      name
      price
    }
  }
}
```

Example response:

```json
{
  "data": {
    "search": [
      {
        "__typename": "Product",
        "id": "product-101",
        "name": "Mechanical Keyboard",
        "price": 89.99
      },
      {
        "__typename": "User",
        "id": "user-101",
        "name": "Alice"
      }
    ]
  }
}
```

`__typename` is useful for:

* Identifying concrete result types.
* Handling interface and union results.
* Client-side cache normalization.
* Conditional rendering.
* Updating normalized cache records.

It is commonly included automatically by some GraphQL clients for caching purposes, but its availability and usage should be understood explicitly.

# 🗁 Conditional Fields with Directives

GraphQL directives can conditionally include or skip fields and fragment selections.

Two commonly used built-in directives are:

* `@include(if: Boolean!)`
* `@skip(if: Boolean!)`

Example:

```graphql
query GetUser(
  $id: ID!
  $includeEmail: Boolean!
) {
  user(id: $id) {
    id
    name

    email @include(if: $includeEmail)
  }
}
```

Variables:

```json
{
  "id": "user-101",
  "includeEmail": true
}
```

When `includeEmail` is `true`, the email field is included.

When it is `false`, the field is omitted from the result.

You can also apply directives to fragment spreads:

```graphql
query GetUser(
  $id: ID!
  $includeProfile: Boolean!
) {
  user(id: $id) {
    id
    name

    ...ProfileFields @include(if: $includeProfile)
  }
}

fragment ProfileFields on User {
  email
  createdAt
}
```

Directives are useful when the client needs optional fields without maintaining separate operation definitions.

# 🗁 Fragment Type Conditions

Every named fragment has a type condition.

For example:

```graphql
fragment UserFields on User {
  id
  name
}
```

The `on User` condition specifies the type against which the fragment selection is validated.

The fragment can be applied only where the type condition is compatible with the field's possible runtime types.

For example, a fragment on `Admin` can be used in a location where the runtime type could be `Admin`, such as a suitable interface or union selection.

An incompatible fragment spread is rejected during GraphQL validation.

# 🗁 Fragment Validation Rules

GraphQL validates fragment definitions and their usage before executing an operation.

Important rules include:

* Fragment names must be unique within a document.
* Fragment definitions must include a valid type condition.
* Fragment spreads must be type-compatible with their location.
* Fragment definitions must be used by the operation or its reachable fragment selections.
* Fragment cycles are not allowed.
* Fields inside fragments must exist on the applicable type.
* Required arguments and field selection rules still apply.

Invalid fragment operations are rejected before normal execution.

# 🗁 Fragment Organization

Large GraphQL applications may contain many reusable fragments.

A clear naming and organization strategy makes them easier to maintain.

Example project structure:

```text
src/
├── graphql/
│   ├── fragments/
│   │   ├── user.fragments.graphql
│   │   ├── product.fragments.graphql
│   │   └── order.fragments.graphql
│   │
│   ├── queries/
│   │   ├── user.queries.graphql
│   │   └── product.queries.graphql
│   │
│   └── mutations/
│       ├── user.mutations.graphql
│       └── product.mutations.graphql
```

Example fragment file:

```graphql
fragment UserBasicFields on User {
  id
  name
  email
}

fragment UserProfileFields on User {
  id
  name
  email
  createdAt
  profile {
    bio
    avatar
  }
}
```

Naming conventions should make each fragment's purpose and target type clear.

Avoid creating fragments for every tiny field selection. Excessive fragmentation can make operations harder to follow.

# 🗁 Fragments in Client Applications

GraphQL client libraries commonly support fragment reuse.

For example, Apollo Client supports the `gql` template literal:

```javascript
import { gql } from "@apollo/client";

export const USER_FIELDS = gql`
  fragment UserFields on User {
    id
    name
    email
  }
`;
```

Use the fragment in a query:

```javascript
import { gql } from "@apollo/client";
import { USER_FIELDS } from "./user.fragments.js";

export const GET_USER = gql`
  query GetUser($id: ID!) {
    user(id: $id) {
      ...UserFields
    }
  }

  ${USER_FIELDS}
`;
```

The client combines the fragment definition with the operation before sending the GraphQL document.

Fragment composition can also be used in mutations:

```javascript
import { gql } from "@apollo/client";
import { USER_FIELDS } from "./user.fragments.js";

export const CREATE_USER = gql`
  mutation CreateUser($input: CreateUserInput!) {
    createUser(input: $input) {
      ...UserFields
    }
  }

  ${USER_FIELDS}
`;
```

The server receives a complete GraphQL document containing both the operation and its referenced fragment.

# 🗁 Fragments and Client Caching

Fragments are often used with normalized GraphQL client caches.

For example, Apollo Client can identify objects using their `__typename` and key fields, commonly `id`.

A fragment can describe the fields needed to read or update a cached object.

Example:

```javascript
import { gql } from "@apollo/client";

const USER_CACHE_FIELDS = gql`
  fragment UserCacheFields on User {
    id
    name
    email
  }
`;
```

A client can use this fragment with cache APIs to read or write matching fields.

The exact cache behavior depends on the client configuration and the object's cache identity.

Fragments themselves do not guarantee that data is cached or that cache updates occur automatically.

# 🗁 Fragment Performance Considerations

Fragments improve reuse and organization, but they do not inherently improve server performance.

The fields selected through fragments are expanded as part of the operation's selection set.

Performance depends on the resulting query and how the server resolves its fields.

Consider:

```graphql
fragment UserFields on User {
  id
  name
  posts {
    id
    title
    comments {
      id
      content
    }
  }
}
```

Reusing this fragment in several operations may unintentionally request a large nested object graph.

Important considerations:

* Avoid unnecessarily large fragments.
* Use pagination for collection fields.
* Avoid deeply nested selections when not needed.
* Monitor database queries generated by nested resolvers.
* Use DataLoader to reduce N+1 queries.
* Apply query depth and complexity limits.
* Keep fragments aligned with actual component or operation requirements.

A reusable fragment should represent a useful and intentional selection, not an excuse to retrieve every available field.

# 🗁 Fragments Best Practices

* Use fragments to reuse common field selections.
* Give fragments descriptive names.
* Define fragments on the narrowest appropriate type.
* Use nested fragments for reusable relationships.
* Use inline fragments for interfaces and unions.
* Use `__typename` when concrete runtime type information is needed.
* Use `@include` and `@skip` for conditional selections.
* Keep fragments focused and reasonably sized.
* Avoid circular fragment dependencies.
* Organize fragments by domain or object type.
* Avoid unnecessary duplication between similar fragments.
* Be aware that fragment selections contribute to the final query complexity.
* Use client tooling to validate and compose fragment definitions.
* Review fragment changes when the underlying schema evolves.

# 🗁 Practical Exercises

**Exercise: Create reusable user fragments**

Define a `UserFields` fragment containing ID, name, and email.

Use it in both a single-user query and a users-list query.

**Exercise: Create nested fragments**

Define separate fragments for `User` and `Profile`.

Include the profile fragment inside the user fragment.

**Exercise: Use inline fragments**

Create a search query that returns users and products.

Use inline fragments to retrieve fields specific to each type.

**Exercise: Explore `__typename`**

Add `__typename` to a query returning a union type.

Inspect how the concrete type is represented in the response.

**Exercise: Add conditional selections**

Use `@include` to retrieve optional profile information.

Use `@skip` to exclude fields based on a variable.

**Exercise: Organize a fragment library**

Create separate fragment files for users, products, and orders.

Reuse the fragments in queries and mutations.

**Exercise: Analyze fragment complexity**

Create a deeply nested fragment and inspect its impact on resolver execution and database queries.

Improve the operation using pagination and efficient data loading.

# 🗁 Key Takeaways

* Fragments are reusable GraphQL field selections.
* Named fragments use the `fragment` keyword and a type condition.
* Fragment spreads use the `...FragmentName` syntax.
* Fragments reduce duplicated operation definitions.
* Nested fragments support reusable related-object selections.
* Inline fragments support interfaces and union types.
* `__typename` identifies the concrete runtime object type.
* `@include` and `@skip` provide conditional field selection.
* Fragments can use variables declared by their containing operation.
* Circular fragment references are invalid.
* Fragments improve maintainability but do not automatically improve performance.
* Large fragments can increase query complexity and data retrieval costs.
