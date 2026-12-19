# NestJS GraphQL Schema First

Schema First is a GraphQL development approach in which the GraphQL schema is written manually using Schema Definition Language (SDL).

Instead of defining GraphQL types through TypeScript classes and decorators, developers create a `.graphql` or `.gql` schema file that describes the API.

NestJS reads this schema and connects its fields to TypeScript resolver methods.

This approach is useful when:

* The GraphQL schema is designed before application implementation.
* Frontend and backend teams collaborate around a shared API contract.
* Developers prefer SDL over decorator-based schema definitions.
* The schema should remain independent of application implementation.
* Existing GraphQL schemas need to be integrated into NestJS.

# 🗁 Understanding Schema First Architecture

Schema First separates the GraphQL schema from its resolver implementation.

```text
       GraphQL SDL Files
              |
              v
        Schema Loading
              |
              v
       Generated Metadata
              |
              v
      TypeScript Resolvers
              |
              v
       GraphQL Execution
              |
              v
         API Response
```

The SDL defines what clients can request.

Resolvers define how the requested data is retrieved or modified.

# 🗁 Understanding GraphQL SDL

SDL stands for Schema Definition Language.

It is the language used to describe GraphQL schemas.

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

type Query {
  users: [User!]!
}
```

This schema defines:

* A `User` object type.
* An `id` field using the `ID` scalar.
* A `name` field using the `String` scalar.
* An `email` field using the `String` scalar.
* A `users` query returning a list of users.

The exclamation mark indicates that a value cannot be null.

# 🗁 Understanding Schema First vs Code First

Both approaches produce GraphQL schemas, but they define them differently.

| Feature | Schema First | Code First |
| --- | --- | --- |
| Schema definition | GraphQL SDL | TypeScript classes |
| Primary files | `.graphql`, `.gql` | `.ts` |
| Type definitions | SDL types | Decorators |
| Schema generation | Load SDL | Generate SDL |
| Resolver implementation | TypeScript | TypeScript |
| Schema ownership | SDL files | Application classes |
| Best suited for | Schema-driven workflows | TypeScript-driven workflows |

Schema First is not inherently better than Code First. The appropriate choice depends on team workflow, schema ownership, and project requirements.

# 🗁 Installing GraphQL Dependencies

Install the required packages:

```bash
npm install @nestjs/graphql @nestjs/apollo @apollo/server @as-integrations/express5 graphql
```

For an Express 4-based NestJS application, use the compatible Express 4 integration package instead:

```bash
npm install @as-integrations/express4
```

The GraphQL driver and HTTP integration must match the application's underlying HTTP platform.

# 🗁 Configuring GraphQLModule

NestJS uses `GraphQLModule` to configure GraphQL.

Example:

```typescript
import { Module } from '@nestjs/common';

import {
  GraphQLModule,
} from '@nestjs/graphql';

import {
  ApolloDriver,
  ApolloDriverConfig,
} from '@nestjs/apollo';

@Module({
  imports: [
    GraphQLModule.forRoot<ApolloDriverConfig>({
      driver: ApolloDriver,
      typePaths: ['./**/*.graphql'],
    }),
  ],
})
export class AppModule {}
```

Important configuration options:

| Option | Purpose |
| --- | --- |
| `driver` | Selects the GraphQL driver |
| `typePaths` | Specifies GraphQL schema file locations |
| `definitions` | Configures generated TypeScript definitions |
| `include` | Limits modules considered for GraphQL |
| `autoSchemaFile` | Used by Code First to generate SDL |
| `playground` | Legacy GraphQL Playground configuration |

In Schema First, `typePaths` identifies the SDL files that NestJS should load.

# 🗁 Creating GraphQL Schema Files

Create a dedicated directory for GraphQL schemas.

Example:

```text
src/
├── app.module.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.resolver.ts
│   ├── users.service.ts
│   └── users.graphql
│
└── posts/
    ├── posts.module.ts
    ├── posts.resolver.ts
    ├── posts.service.ts
    └── posts.graphql
```

A feature-specific schema file keeps related GraphQL definitions organized.

# 🗁 Defining Object Types

Define GraphQL object types directly in SDL.

Example:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  age: Int
}
```

This defines a `User` object with four fields.

The `age` field is nullable because it does not have a trailing exclamation mark.

# 🗁 Defining Query Types

The `Query` type defines the read operations available through the GraphQL API.

Example:

```graphql
type Query {
  users: [User!]!
  user(id: ID!): User
}
```

This schema defines:

* `users`: Returns a non-null list containing non-null users.
* `user`: Accepts a required ID and returns either a user or `null`.

Every GraphQL schema must have a query root operation.

# 🗁 Defining Mutation Types

The `Mutation` type defines operations that modify application data.

Example:

```graphql
type Mutation {
  createUser(
    name: String!
    email: String!
  ): User!

  deleteUser(id: ID!): Boolean!
}
```

This schema provides operations for creating and deleting users.

A mutation can return an object, scalar, enum, or another valid GraphQL output type.

# 🗁 Defining Input Types

Input types describe structured data accepted by GraphQL operations.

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

Input types help keep mutation arguments organized.

GraphQL input objects cannot contain output object types or arbitrary resolver fields. They support input-compatible fields such as scalars, enums, and other input objects.

# 🗁 Defining Enum Types

Enums represent a fixed set of possible values.

Example:

```graphql
enum UserRole {
  ADMIN
  USER
  MODERATOR
}
```

Use the enum inside an object type:

```graphql
type User {
  id: ID!
  name: String!
  role: UserRole!
}
```

Enums improve consistency by restricting a field to known values.

# 🗁 Defining Relationships Between Types

GraphQL types can reference other types.

Example:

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

This defines a relationship between users and posts.

A user can have multiple posts, while each post has an author.

The relationship structure does not automatically determine how the application retrieves related records. Resolvers must implement that behavior.

# 🗁 Understanding Schema Files with Multiple Definitions

A schema can be organized into multiple files.

For example:

`users.graphql`

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

extend type Query {
  users: [User!]!
  user(id: ID!): User
}
```

`posts.graphql`

```graphql
type Post {
  id: ID!
  title: String!
  author: User!
}

extend type Query {
  posts: [Post!]!
}
```

`root.graphql`

```graphql
type Query {
  _empty: String
}
```

The root schema declares the initial `Query` type.

Feature-specific files extend that type with additional fields.

This approach supports modular schema organization.

# 🗁 Understanding Schema Extensions

GraphQL uses the `extend` keyword to add fields to existing types.

Example:

```graphql
type Query {
  users: [User!]!
}
```

Another schema file can extend it:

```graphql
extend type Query {
  user(id: ID!): User
}
```

The final schema contains both query fields.

The same technique can be used with other compatible schema definitions.

Schema extensions are useful when multiple application modules contribute to the same GraphQL API.

# 🗁 Understanding Resolver Methods

A resolver connects a GraphQL schema field to application logic.

In Schema First, the field names are declared in SDL, while their implementation is written in TypeScript.

Example schema:

```graphql
type Query {
  hello: String!
}
```

Resolver:

```typescript
import {
  Resolver,
  Query,
} from '@nestjs/graphql';

@Resolver()
export class AppResolver {
  @Query('hello')
  hello(): string {
    return 'Hello GraphQL';
  }
}
```

The string passed to `@Query()` identifies the SDL field.

The resolver method provides its implementation.

# 🗁 Understanding Resolver Return Values

A resolver must return a value compatible with the corresponding GraphQL field type.

Example:

```graphql
type Query {
  users: [User!]!
}
```

Resolver:

```typescript
@Resolver('User')
export class UsersResolver {
  @Query('users')
  users() {
    return [
      {
        id: '1',
        name: 'Muhammad',
        email: 'user@example.com',
      },
    ];
  }
}
```

The returned JavaScript objects are resolved against the GraphQL `User` type.

GraphQL selects only the fields requested by the client.

# 🗁 Understanding Query Arguments

Resolvers receive GraphQL arguments through NestJS decorators.

Schema:

```graphql
type Query {
  user(id: ID!): User
}
```

Resolver:

```typescript
@Resolver('User')
export class UsersResolver {
  @Query('user')
  user(
    @Args('id') id: string,
  ) {
    return this.usersService.findOne(id);
  }
}
```

The `@Args()` decorator extracts the argument from the GraphQL operation.

Client query:

```graphql
query {
  user(id: "123") {
    id
    name
  }
}
```

# 🗁 Understanding Mutation Arguments

Mutation arguments work similarly to query arguments.

Schema:

```graphql
input CreateUserInput {
  name: String!
  email: String!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
}
```

Resolver:

```typescript
@Resolver('User')
export class UsersResolver {
  @Mutation('createUser')
  createUser(
    @Args('input') input: CreateUserInput,
  ) {
    return this.usersService.create(input);
  }
}
```

Client mutation:

```graphql
mutation {
  createUser(
    input: {
      name: "Muhammad"
      email: "user@example.com"
    }
  ) {
    id
    name
    email
  }
}
```

# 🗁 Understanding Field Resolvers

Field resolvers handle individual fields of GraphQL object types.

Schema:

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}
```

Resolver:

```typescript
@Resolver('User')
export class UsersResolver {
  constructor(
    private readonly postsService: PostsService,
  ) {}

  @ResolveField('posts')
  posts(
    @Parent() user: User,
  ) {
    return this.postsService.findByUserId(
      user.id,
    );
  }
}
```

The `@Parent()` decorator provides the parent object currently being resolved.

This is useful for relationships, computed properties, and derived values.

# 🗁 Understanding the ResolveProperty and ResolveField Decorators

Older NestJS GraphQL examples may use `@ResolveProperty()`.

Modern NestJS GraphQL applications should use `@ResolveField()`.

Example:

```typescript
@ResolveField('posts')
posts(
  @Parent() user: User,
) {
  return this.postsService.findByUserId(
    user.id,
  );
}
```

Use the decorator that matches the installed NestJS GraphQL version.

# 🗁 Understanding TypeScript Definitions from SDL

Schema First can generate TypeScript definitions from GraphQL schema files.

This reduces manual duplication between GraphQL types and TypeScript interfaces.

Example configuration:

```typescript
GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,

  typePaths: ['./**/*.graphql'],

  definitions: {
    path: join(
      process.cwd(),
      'src/graphql.ts',
    ),

    outputAs: 'class',
  },
});
```

The generated definitions can provide TypeScript representations of schema types.

Depending on the project configuration, generated output can use interfaces or classes.

Generated files should be treated as build artifacts. Avoid manually editing them.

# 🗁 Understanding Generated TypeScript Types

Suppose the SDL contains:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}
```

Generated TypeScript definitions may represent the type as a class or interface resembling:

```typescript
export class User {
  id: string;
  name: string;
  email: string;
}
```

The exact generated representation depends on the configured output mode and generator version.

Generated definitions help resolver implementations remain consistent with the schema.

# 🗁 Understanding Resolver Type Safety

Schema First can use generated TypeScript definitions to improve resolver type safety.

For example:

```typescript
@Query('users')
users(): Promise<User[]> {
  return this.usersService.findAll();
}
```

The TypeScript return type documents the expected application result.

However, TypeScript types alone do not guarantee that runtime values match the GraphQL schema.

GraphQL still performs execution-time value completion and validation.

# 🗁 Understanding Custom Scalars

SDL supports custom scalar declarations.

Example:

```graphql
scalar DateTime

type User {
  id: ID!
  createdAt: DateTime!
}
```

The scalar declaration describes the schema type, but its parsing and serialization behavior must also be implemented or provided by a scalar package.

Example using a compatible date scalar package:

```typescript
import GraphQLJSON from 'graphql-type-json';
import GraphQLDateTime from 'graphql-type-datetime';

GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,
  typePaths: ['./**/*.graphql'],

  resolvers: {
    DateTime: GraphQLDateTime,
    JSON: GraphQLJSON,
  },
});
```

Install the scalar packages and their compatible type definitions when needed.

Custom scalars should define how values are parsed from variables and serialized in responses.

# 🗁 Understanding Resolver Registration

Resolvers must belong to a NestJS module.

Example:

```typescript
import { Module } from '@nestjs/common';

@Module({
  providers: [
    UsersResolver,
    UsersService,
  ],
})
export class UsersModule {}
```

Register the feature module in the application module:

```typescript
@Module({
  imports: [
    GraphQLModule.forRoot<ApolloDriverConfig>({
      driver: ApolloDriver,
      typePaths: ['./**/*.graphql'],
    }),

    UsersModule,
  ],
})
export class AppModule {}
```

NestJS dependency injection makes services available to resolver constructors.

# 🗁 Understanding Resolver Organization

A feature-based structure keeps schema and resolver implementation close together.

```text
src/
├── app.module.ts
│
├── graphql/
│   └── root.graphql
│
├── users/
│   ├── users.module.ts
│   ├── users.resolver.ts
│   ├── users.service.ts
│   └── users.graphql
│
└── posts/
    ├── posts.module.ts
    ├── posts.resolver.ts
    ├── posts.service.ts
    └── posts.graphql
```

Recommended responsibilities:

| File | Responsibility |
| --- | --- |
| `root.graphql` | Root schema definitions |
| `users.graphql` | User-related schema |
| `posts.graphql` | Post-related schema |
| `users.resolver.ts` | User resolver methods |
| `users.service.ts` | User business logic |
| `users.module.ts` | User dependency registration |

For larger applications, schema files can also be separated into dedicated type, input, query, and mutation files.

# 🗁 Understanding N+1 Query Problems

Schema First has the same resolver performance concerns as Code First.

Consider a query:

```graphql
query {
  users {
    id
    name
    posts {
      id
      title
    }
  }
}
```

A naive field resolver might issue one database query per user.

If the API returns 100 users, this could result in:

* One query to retrieve users.
* 100 additional queries to retrieve posts.

This is the N+1 query problem.

DataLoader can batch and cache related data within an appropriate request scope.

Example:

```typescript
@ResolveField('posts')
posts(
  @Parent() user: User,
) {
  return this.postsLoader.load(user.id);
}
```

The loader batches requests for multiple users and retrieves their posts efficiently.

# 🗁 Understanding Schema Validation

GraphQL validates operations against the schema before executing resolvers.

For example, if the schema defines:

```graphql
type Query {
  user(id: ID!): User
}
```

The following query is invalid:

```graphql
query {
  user {
    id
    name
  }
}
```

The required `id` argument is missing.

Schema validation helps reject invalid operations before application logic runs.

# 🗁 Understanding Schema First Best Practices

* Keep SDL files organized by feature.
* Use clear and consistent type names.
* Define root types carefully.
* Use `extend` for modular schema definitions.
* Keep resolver methods focused.
* Delegate business logic to services.
* Generate TypeScript definitions when useful.
* Validate incoming mutation data.
* Use custom scalars consistently.
* Avoid exposing sensitive fields.
* Optimize nested field resolvers.
* Use DataLoader for related data loading.
* Review schema changes before deployment.
* Treat SDL as an API contract.
* Keep schema and resolver implementations synchronized.

# 🗁 Common Schema First Mistakes

**Forgetting to define a root query type**

A GraphQL schema requires a query root type.

**Using `type` instead of `input` for mutation data**

GraphQL input arguments require input-compatible types.

**Forgetting to register resolvers**

A schema field without a suitable resolver may not behave as expected.

**Using incorrect field names**

Resolver decorators must match the names declared in SDL.

**Forgetting schema file paths**

Incorrect `typePaths` configuration prevents NestJS from loading the intended files.

**Ignoring nullability**

The resolver must return values compatible with the schema's nullability requirements.

**Duplicating schema definitions**

Defining the same type or root field multiple times without appropriate schema extension can cause schema construction errors.

**Ignoring resolver performance**

Nested resolvers can introduce excessive database queries.

# 🗁 Key Takeaways

* Schema First defines GraphQL schemas using SDL.
* SDL describes object types, inputs, enums, queries, mutations, and subscriptions.
* `typePaths` tells NestJS where to load schema files.
* `@Query()` and `@Mutation()` connect SDL fields to resolver methods.
* `@Args()` extracts GraphQL arguments.
* `@Parent()` provides access to the parent object.
* `@ResolveField()` implements nested field resolution.
* `extend` supports modular schema organization.
* Generated TypeScript definitions improve development-time consistency.
* Custom scalars require parsing and serialization behavior.
* DataLoader helps prevent N+1 query problems.
* Schema First treats the SDL as an explicit API contract.

# 🗁 Practice Exercises

* Configure NestJS to use Schema First.
* Create a `root.graphql` file.
* Define a `User` object type.
* Create a `users` query.
* Create a `user` query with an ID argument.
* Define a `CreateUserInput` input type.
* Implement a `createUser` mutation.
* Register a `UserRole` enum.
* Create a `Post` type related to `User`.
* Implement a nested field resolver using `@ResolveField()`.
* Use `@Parent()` to retrieve the parent user.
* Split the schema into feature-specific files.
* Extend the root query type from another schema file.
* Generate TypeScript definitions from SDL.
* Implement a custom DateTime scalar.
* Investigate an N+1 query problem and solve it with DataLoader.
* Compare the generated TypeScript definitions with the original SDL.

The objective is to become comfortable designing GraphQL APIs with SDL and implementing their behavior through NestJS resolvers.
