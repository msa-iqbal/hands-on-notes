# GraphQL Queries

GraphQL queries are operations used to retrieve data from a GraphQL API.

Unlike traditional REST APIs, where clients commonly make separate requests to different endpoints, GraphQL allows clients to request multiple related resources through a single query.

Clients specify exactly which fields they need, and the server returns a response matching the requested structure.

For example, a client can retrieve a user and their posts:

```graphql
query {
  user(id: "101") {
    id
    name
    email

    posts {
      id
      title
    }
  }
}
```

The server might return:

```json
{
  "data": {
    "user": {
      "id": "101",
      "name": "Alice",
      "email": "alice@example.com",
      "posts": [
        {
          "id": "post-1",
          "title": "Introduction to GraphQL"
        },
        {
          "id": "post-2",
          "title": "Understanding GraphQL Queries"
        }
      ]
    }
  }
}
```

GraphQL queries make it possible to retrieve nested and related data without requiring a separate endpoint for every resource.

# 🗁 What Is a GraphQL Query?

A GraphQL query is a read operation that requests data from a GraphQL server.

The schema defines which query fields are available.

Example schema:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

type Query {
  users: [User!]!
  user(id: ID!): User
}
```

The `Query` type defines two available operations:

* `users`: Retrieves a collection of users.
* `user`: Retrieves a specific user using an ID.

A client can execute:

```graphql
query {
  users {
    id
    name
  }
}
```

Or:

```graphql
query {
  user(id: "101") {
    id
    name
    email
  }
}
```

The query must follow the schema. Requesting a field that does not exist produces a validation error.

# 🗁 GraphQL Query Structure

A GraphQL query contains several possible components:

* Operation type.
* Optional operation name.
* Selection set.
* Fields.
* Arguments.
* Variables.
* Aliases.
* Fragments.
* Directives.

Example:

```graphql
query GetUser($userId: ID!) {
  user(id: $userId) {
    id
    name
    email
  }
}
```

Explanation:

| Component | Purpose |
| --- | --- |
| `query` | Declares a read operation |
| `GetUser` | Operation name |
| `$userId` | Variable |
| `ID!` | Variable type |
| `user` | Root query field |
| `id: $userId` | Field argument |
| `{ id name email }` | Requested fields |

The selection set determines the shape of the returned data.

# 🗁 Anonymous Queries

A query does not always need an explicit operation name.

Example:

```graphql
{
  users {
    id
    name
  }
}
```

This is an anonymous query.

It is valid because GraphQL can infer the operation type when the shorthand query syntax is used.

However, named operations are generally preferable in application development.

# 🗁 Named Queries

A named query provides an explicit name for an operation.

Example:

```graphql
query GetUsers {
  users {
    id
    name
    email
  }
}
```

Another example:

```graphql
query GetUserById {
  user(id: "101") {
    id
    name
  }
}
```

Named queries improve:

* Readability.
* Debugging.
* Logging.
* Monitoring.
* Error tracking.
* Client-side operation management.

Use descriptive names that communicate the purpose of the operation.

# 🗁 Field Selection

GraphQL allows clients to select only the fields they need.

Consider this schema:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  age: Int
  address: String
  isActive: Boolean!
}
```

A client can request only the name:

```graphql
query {
  users {
    name
  }
}
```

Or request multiple fields:

```graphql
query {
  users {
    id
    name
    email
    isActive
  }
}
```

The response contains the selected fields rather than every field defined in the schema.

This provides flexibility for different clients with different data requirements.

However, selecting fewer fields does not automatically guarantee better performance. Resolver implementation, database access, and query complexity still matter.

# 🗁 Nested Queries

GraphQL supports nested field selection.

This allows clients to retrieve related data through object relationships.

Consider:

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
  comments: [Comment!]!
}

type Comment {
  id: ID!
  content: String!
}
```

A client can retrieve a user, their posts, and comments:

```graphql
query {
  user(id: "101") {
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
}
```

The response follows the same nested structure.

```json
{
  "data": {
    "user": {
      "id": "101",
      "name": "Alice",
      "posts": [
        {
          "id": "post-1",
          "title": "GraphQL Basics",
          "comments": [
            {
              "id": "comment-1",
              "content": "Great article!"
            }
          ]
        }
      ]
    }
  }
}
```

Nested queries are powerful, but deeply nested operations can become expensive.

Production APIs should implement query depth limits, complexity analysis, or other resource controls where appropriate.

# 🗁 Query Arguments

GraphQL fields can accept arguments.

Arguments allow clients to specify which data they want.

Example schema:

```graphql
type Query {
  user(id: ID!): User
  users(limit: Int, active: Boolean): [User!]!
}
```

A client can provide arguments directly:

```graphql
query {
  users(limit: 10, active: true) {
    id
    name
  }
}
```

Arguments are commonly used for:

* Resource identification.
* Filtering.
* Pagination.
* Searching.
* Sorting.
* Configuring field behavior.

Arguments must match the types defined in the schema.

# 🗁 Query Variables

Variables allow clients to provide dynamic values separately from the query document.

Without variables:

```graphql
query {
  user(id: "101") {
    id
    name
  }
}
```

With variables:

```graphql
query GetUser($userId: ID!) {
  user(id: $userId) {
    id
    name
    email
  }
}
```

Variables are supplied separately as JSON:

```json
{
  "userId": "101"
}
```

The GraphQL request contains two separate pieces of information:

* The operation document.
* The variable values.

This makes queries reusable and avoids manually constructing GraphQL query strings with dynamic values.

**Variable declaration syntax**

```graphql
$variableName: Type
```

Examples:

```graphql
$userId: ID!
$limit: Int
$search: String
$isActive: Boolean!
```

**Variables with multiple arguments**

```graphql
query GetUsers(
  $limit: Int!
  $active: Boolean
  $search: String
) {
  users(
    limit: $limit
    active: $active
    search: $search
  ) {
    id
    name
    email
  }
}
```

Variables:

```json
{
  "limit": 20,
  "active": true,
  "search": "Alice"
}
```

**Variable default values**

GraphQL supports default values in variable definitions.

```graphql
query GetUsers($limit: Int = 10) {
  users(limit: $limit) {
    id
    name
  }
}
```

If the client does not provide `limit`, the default value of `10` is used.

Variable defaults must be compatible with the declared variable type.

# 🗁 Query Aliases

Aliases allow clients to rename fields in the response.

They are especially useful when requesting the same field multiple times with different arguments.

Consider:

```graphql
query {
  user(id: "101") {
    id
    name
  }

  anotherUser: user(id: "102") {
    id
    name
  }
}
```

Response:

```json
{
  "data": {
    "user": {
      "id": "101",
      "name": "Alice"
    },
    "anotherUser": {
      "id": "102",
      "name": "Bob"
    }
  }
}
```

The field `user` is returned under two different response keys.

An alias uses this syntax:

```graphql
aliasName: fieldName
```

Aliases are useful when:

* Retrieving multiple resources through the same field.
* Avoiding response key conflicts.
* Giving fields more meaningful names.
* Requesting different filtered versions of the same collection.

# 🗁 Query Directives

Directives provide conditional behavior within GraphQL operations.

GraphQL includes built-in directives such as:

* `@include`
* `@skip`

**@include**

Includes a field only when its condition is true.

```graphql
query GetUser(
  $userId: ID!
  $showEmail: Boolean!
) {
  user(id: $userId) {
    id
    name
    email @include(if: $showEmail)
  }
}
```

Variables:

```json
{
  "userId": "101",
  "showEmail": true
}
```

When `showEmail` is true, the email field is included.

When false, the field is omitted from the response.

**@skip**

Skips a field when its condition is true.

```graphql
query GetUser(
  $userId: ID!
  $hideEmail: Boolean!
) {
  user(id: $userId) {
    id
    name
    email @skip(if: $hideEmail)
  }
}
```

When `hideEmail` is true, the email field is not included.

These directives help clients conditionally request fields without building entirely different query documents.

# 🗁 Fragments in Queries

Fragments are reusable field selections.

They help prevent repeated field definitions across multiple queries.

Consider:

```graphql
fragment UserFields on User {
  id
  name
  email
}
```

Use the fragment:

```graphql
query {
  user(id: "101") {
    ...UserFields
  }

  users {
    ...UserFields
  }
}
```

The fragment is expanded into its selected fields during GraphQL execution.

Fragments are useful when:

* Multiple queries share common fields.
* Components need consistent data selections.
* Query documents become large.
* Repeated selections need to be maintained centrally.

Fragments are covered in more detail in the dedicated GraphQL fragments topic.

# 🗁 Query Operation Types

GraphQL defines three root operation types:

| Operation | Purpose | Typical use |
| --- | --- | --- |
| Query | Read data | Retrieve users |
| Mutation | Modify data | Create a user |
| Subscription | Receive updates | Listen for new users |

This document focuses on queries.

Mutations and subscriptions have their own execution semantics and will be covered separately.

# 🗁 Sending GraphQL Queries Over HTTP

A GraphQL server commonly exposes a single HTTP endpoint:

```http
POST /graphql
Content-Type: application/json
```

A standard request body can contain:

* `query`
* `variables`
* `operationName`
* `extensions`

Example:

```json
{
  "query": "query GetUser($id: ID!) { user(id: $id) { id name email } }",
  "variables": {
    "id": "101"
  },
  "operationName": "GetUser"
}
```

The server executes the operation and returns a JSON response.

A successful response commonly looks like:

```json
{
  "data": {
    "user": {
      "id": "101",
      "name": "Alice",
      "email": "alice@example.com"
    }
  }
}
```

GraphQL can also support HTTP GET for query operations when the server and client implement it.

GET requests are generally useful for cacheable, read-only operations. Mutations should not be sent through GET.

# 🗁 GraphQL Request with Fetch API

A frontend application can send a GraphQL query using the browser's Fetch API.

```javascript
const query = `
  query GetUser($id: ID!) {
    user(id: $id) {
      id
      name
      email
    }
  }
`;

async function getUser(id) {
  const response = await fetch("/graphql", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      query,
      variables: {
        id,
      },
      operationName: "GetUser",
    }),
  });

  const result = await response.json();

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  if (result.errors?.length) {
    throw new Error(result.errors[0].message);
  }

  return result.data.user;
}

const user = await getUser("101");

console.log(user);
```

This example demonstrates basic HTTP and GraphQL error handling.

A production client should also account for network failures, authentication, cancellation, and application-specific error handling.

# 🗁 Query Execution Lifecycle

A GraphQL query typically passes through several stages.

<escape>
```text
Client
  |
  v
Send GraphQL Operation
  |
  v
Parse Query Document
  |
  v
Validate Against Schema
  |
  v
Coerce Variables
  |
  v
Execute Root Query Fields
  |
  v
Execute Nested Field Resolvers
  |
  v
Build Response
  |
  v
Return JSON Result
```
</escape>

**Parsing**

The server parses the incoming GraphQL document into an abstract syntax tree.

**Validation**

The operation is checked against the schema.

The server verifies that:

* Requested fields exist.
* Arguments are valid.
* Required arguments are provided.
* Selected fields have valid selection sets.
* Variable definitions are compatible with their usage.

**Variable coercion**

The server validates and converts supplied variable values according to their declared types.

**Execution**

The server executes the operation by invoking the appropriate resolvers.

**Response generation**

The server returns the selected data in a JSON response.

If errors occur during execution, the response can contain both partial data and an `errors` array.

# 🗁 Resolver Execution and Query Fields

A resolver is a function responsible for obtaining the value of a GraphQL field.

Consider this schema:

```graphql
type Query {
  users: [User!]!
}
```

A corresponding resolver might be:

```javascript
const resolvers = {
  Query: {
    users: async () => {
      return [
        {
          id: "1",
          name: "Alice",
        },
        {
          id: "2",
          name: "Bob",
        },
      ];
    },
  },
};
```

The resolver supplies the data for the `users` field.

For nested fields, GraphQL can invoke additional resolvers.

Example:

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}
```

The `posts` field can have its own resolver:

```javascript
const resolvers = {
  User: {
    posts: async (user) => {
      return database.posts.findMany({
        where: {
          authorId: user.id,
        },
      });
    },
  },
};
```

The parent resolver provides the user object, and the nested resolver uses it to retrieve related posts.

Resolver behavior and execution details are covered further in the dedicated resolvers topic.

# 🗁 Query Execution Order

GraphQL query root fields are normally executed in an order that is not guaranteed by the specification.

Implementations commonly execute independent query fields concurrently.

For example:

```graphql
query {
  users {
    id
    name
  }

  products {
    id
    title
  }
}
```

The `users` and `products` root fields can be resolved independently.

Do not depend on one query field executing before another.

An important distinction is that top-level mutation fields execute serially, whereas query fields do not have the same serial execution guarantee.

This distinction matters when designing operations that depend on side effects.

# 🗁 Query Errors

GraphQL distinguishes between different types of errors.

**Syntax errors**

Occur when the GraphQL document cannot be parsed.

Example:

```graphql
query {
  user {
    id
    name
```

The selection set is incomplete.

**Validation errors**

Occur when an operation violates the schema.

Example:

```graphql
query {
  user {
    unknownField
  }
}
```

If `unknownField` is not defined on `User`, the operation is invalid.

**Variable coercion errors**

Occur when provided variables do not match their declared types.

Example:

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    id
  }
}
```

Invalid variable value:

```json
{
  "id": null
}
```

The variable cannot be null because its declared type is `ID!`.

**Execution errors**

Occur while resolving fields.

For example, a database query may fail or a resolver may encounter an unexpected error.

A response can contain partial data:

```json
{
  "data": {
    "user": {
      "id": "101",
      "name": null
    }
  },
  "errors": [
    {
      "message": "Unable to retrieve user name",
      "path": [
        "user",
        "name"
      ]
    }
  ]
}
```

The actual response depends on field nullability and the server's error handling.

# 🗁 Query Performance and Optimization

GraphQL gives clients flexibility, but complex queries can create expensive server workloads.

For example:

```graphql
query {
  users {
    posts {
      comments {
        author {
          posts {
            comments {
              id
            }
          }
        }
      }
    }
  }
}
```

A deeply nested operation can trigger many resolver executions.

Common performance concerns include:

* Excessive database queries.
* N+1 query problems.
* Deeply nested operations.
* Large result sets.
* Expensive resolver calculations.
* Repeated retrieval of identical data.
* Unbounded pagination.

Common optimization techniques include:

**DataLoader**

Batch and cache data retrieval within a request to reduce repeated database queries.

**Pagination**

Limit the number of records returned by collection fields.

**Query depth limiting**

Restrict how deeply clients can nest fields.

**Query complexity analysis**

Estimate the cost of a query before executing it.

**Resolver optimization**

Use efficient database queries and avoid unnecessary work.

**Caching**

Cache suitable resolver results or operation responses while respecting authorization and data freshness requirements.

# 🗁 Query Security Considerations

GraphQL queries should be treated as untrusted client input.

Important protections include:

* Authenticate clients when required.
* Authorize access at the appropriate resolver or service boundary.
* Validate variables and business inputs.
* Restrict expensive query patterns.
* Apply rate limits.
* Limit query depth and complexity.
* Avoid exposing sensitive fields.
* Prevent unauthorized access through nested relationships.
* Avoid leaking internal exception details.
* Apply request size limits.

A field being available in the schema does not mean every client should be allowed to access its data.

Authorization must be enforced by the server.

# 🗁 Query Best Practices

* Use named queries in application code.
* Use variables instead of constructing query strings dynamically.
* Request only the fields the client needs.
* Keep query documents readable and organized.
* Use aliases when requesting the same field multiple times.
* Use fragments to reuse common selections.
* Avoid unnecessarily deep nested queries.
* Implement pagination for large collections.
* Optimize database access inside resolvers.
* Handle both HTTP-level and GraphQL execution errors.
* Apply query depth and complexity controls.
* Enforce authorization independently of schema validation.
* Use operation monitoring to identify expensive queries.
* Avoid depending on the execution order of query root fields.

# 🗁 Practice Exercises

**Exercise: Retrieve all users**

Create a query that retrieves:

* User ID.
* Name.
* Email.
* Account status.

Use a named operation.

**Exercise: Retrieve a single user**

Create a query that accepts a user ID as a variable.

Avoid hardcoding the identifier inside the query.

**Exercise: Retrieve nested data**

Create a query that retrieves:

* A user.
* Their posts.
* Comments belonging to each post.

Select only the fields required by the client.

**Exercise: Use aliases**

Retrieve two different users in the same query.

Use aliases to distinguish their response keys.

**Exercise: Use directives**

Create a query that conditionally includes a user's email using `@include`.

Create another query that skips the email using `@skip`.

**Exercise: Use multiple variables**

Create a query that accepts:

* Search term.
* Page number.
* Page size.
* Active status.

Use these variables as field arguments.

**Exercise: Send a query using Fetch**

Build a small JavaScript function that sends a GraphQL query through the Fetch API.

Handle network failures, HTTP errors, and GraphQL execution errors.

**Exercise: Analyze execution**

Create a query with several root fields and nested fields.

Identify which resolvers are responsible for each field.

Explain why query root fields should not depend on execution order.

**Exercise: Optimize a nested query**

Create a query that retrieves users and their posts.

Identify where an N+1 query problem could occur and describe how DataLoader could help.

**Exercise: Query security**

Design a protection strategy for an API that allows deeply nested queries and large collection responses.

Include depth limits, complexity limits, pagination, and authorization.

# 🗁 Key Takeaways

* GraphQL queries retrieve data from a GraphQL API.
* The schema defines which query fields are available.
* Clients select the exact fields they need.
* Nested queries retrieve related resources through one operation.
* Arguments customize field behavior.
* Variables provide dynamic values separately from query documents.
* Aliases allow the same field to be requested multiple times.
* Directives provide conditional field execution.
* Fragments enable reusable selections.
* Resolvers provide data for requested fields.
* Query root fields do not have a guaranteed serial execution order.
* GraphQL can return partial data alongside execution errors.
* Complex queries require performance controls.
* Pagination, DataLoader, caching, and query complexity analysis help protect server resources.
* Authentication and authorization must be enforced independently of query validation.
