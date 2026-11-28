# NestJS GraphQL Code First

Code First is a GraphQL development approach in which the schema is generated from TypeScript classes, decorators, and metadata.

Instead of manually writing GraphQL Schema Definition Language (SDL), developers define GraphQL types directly in TypeScript.

NestJS reads the metadata provided by GraphQL decorators and generates the corresponding schema.

This approach is particularly useful for TypeScript-based applications because the schema definitions remain close to the application code.

Code First provides:

* TypeScript-based schema definitions.
* Decorator-driven GraphQL types.
* Integration with NestJS dependency injection.
* Compile-time type checking.
* Automatic schema generation.
* Reusable object and input types.
* A consistent development experience.

# 🗁 Understanding Code First Architecture

In Code First, TypeScript classes describe the GraphQL schema.

```text
       TypeScript Classes
              |
              v
       GraphQL Decorators
              |
              v
        NestJS Metadata
              |
              v
       Schema Generation
              |
              v
        GraphQL SDL
              |
              v
       GraphQL Execution
```

For example, a TypeScript class decorated with `@ObjectType()` becomes a GraphQL object type.

A method decorated with `@Query()` becomes a GraphQL query field.

# 🗁 Understanding GraphQL Decorators

NestJS provides decorators that describe GraphQL schema components.

Common decorators include:

| Decorator | Purpose |
| --- | --- |
| `@ObjectType()` | Defines a GraphQL object type |
| `@InputType()` | Defines a GraphQL input type |
| `@Field()` | Defines a GraphQL field |
| `@Resolver()` | Declares a resolver class |
| `@Query()` | Defines a query field |
| `@Mutation()` | Defines a mutation field |
| `@Subscription()` | Defines a subscription field |
| `@Args()` | Extracts query or mutation arguments |
| `@Parent()` | Accesses the parent object |
| `@ResolveField()` | Defines a field resolver |
| `@Context()` | Accesses GraphQL context |
| `@Info()` | Accesses GraphQL execution information |

These decorators provide the metadata NestJS uses to construct the GraphQL schema.

# 🗁 Creating an Object Type

An object type represents a data structure that GraphQL can return to clients.

Use `@ObjectType()` to define one.

Example:

```typescript
import {
  ObjectType,
  Field,
  ID,
} from '@nestjs/graphql';

@ObjectType()
export class User {
  @Field(() => ID)
  id: string;

  @Field()
  name: string;

  @Field()
  email: string;
}
```

This class generates a GraphQL type similar to:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}
```

The exclamation mark indicates a non-nullable field.

# 🗁 Understanding the Field Decorator

The `@Field()` decorator defines a field inside a GraphQL type.

Example:

```typescript
@ObjectType()
export class User {
  @Field()
  name: string;

  @Field()
  email: string;
}
```

NestJS uses the field metadata to generate GraphQL schema definitions.

A field can also explicitly specify its GraphQL type.

```typescript
@Field(() => String)
name: string;
```

Explicit type declarations are particularly important when TypeScript metadata cannot determine the intended GraphQL type.

# 🗁 Understanding GraphQL Scalar Types

GraphQL provides built-in scalar types.

| GraphQL Scalar | Purpose | Typical TypeScript Type |
| --- | --- | --- |
| `String` | Text | `string` |
| `Int` | Signed 32-bit integer | `number` |
| `Float` | Floating-point number | `number` |
| `Boolean` | True or false | `boolean` |
| `ID` | Unique identifier | `string` |

Example:

```typescript
import {
  ObjectType,
  Field,
  ID,
  Int,
  Float,
} from '@nestjs/graphql';

@ObjectType()
export class Product {
  @Field(() => ID)
  id: string;

  @Field(() => String)
  name: string;

  @Field(() => Int)
  quantity: number;

  @Field(() => Float)
  price: number;

  @Field(() => Boolean)
  isAvailable: boolean;
}
```

GraphQL does not have a dedicated `Date` scalar in its standard built-in scalar set. Date values commonly require a custom scalar or an appropriate scalar package.

# 🗁 Understanding Explicit Type Declarations

TypeScript types are not always sufficient for automatic GraphQL type generation.

For example:

```typescript
@Field()
id: string;
```

This is normally inferred as a GraphQL `String`.

If the field should be a GraphQL `ID`, declare it explicitly:

```typescript
@Field(() => ID)
id: string;
```

Other examples:

```typescript
@Field(() => Int)
age: number;

@Field(() => Float)
price: number;

@Field(() => Boolean)
isActive: boolean;
```

Explicit declarations make the generated schema predictable.

# 🗁 Understanding Nullable Fields

GraphQL fields are non-nullable by default when declared using the usual Code First field decorator configuration.

Example:

```typescript
@ObjectType()
export class User {
  @Field()
  name: string;

  @Field({
    nullable: true,
  })
  phone?: string;
}
```

Generated schema:

```graphql
type User {
  name: String!
  phone: String
}
```

The `nullable: true` option removes the non-null requirement.

Use nullable fields when a value is genuinely optional or may be unavailable.

# 🗁 Understanding List Fields

A GraphQL field can represent a list of values.

Example:

```typescript
@ObjectType()
export class User {
  @Field(() => [String])
  skills: string[];
}
```

Generated schema:

```graphql
type User {
  skills: [String!]!
}
```

This means the list itself and its elements are non-nullable.

Nullable list behavior can be configured explicitly:

```typescript
@Field(() => [String], {
  nullable: true,
})
skills?: string[];
```

The `nullable` option supports different list and item nullability policies:

| Configuration | GraphQL Type | Meaning |
| --- | --- | --- |
| Default | `[String!]!` | List and items cannot be null |
| `nullable: true` | `[String!]` | List can be null |
| `nullable: 'items'` | `[String]!` | Items can be null |
| `nullable: 'itemsAndList'` | `[String]` | List and items can be null |

Choose nullability according to the actual API contract.

# 🗁 Understanding Nested Object Types

GraphQL object types can contain fields that reference other object types.

Example:

```typescript
@ObjectType()
export class Profile {
  @Field()
  bio: string;

  @Field()
  location: string;
}
```

```typescript
@ObjectType()
export class User {
  @Field(() => ID)
  id: string;

  @Field()
  name: string;

  @Field(() => Profile, {
    nullable: true,
  })
  profile?: Profile;
}
```

Generated schema:

```graphql
type Profile {
  bio: String!
  location: String!
}

type User {
  id: ID!
  name: String!
  profile: Profile
}
```

Nested object types allow APIs to represent relationships between application entities.

# 🗁 Understanding Input Types

Input types define the structure of data clients can send to mutations.

Use `@InputType()` to define them.

Example:

```typescript
import {
  InputType,
  Field,
} from '@nestjs/graphql';

@InputType()
export class CreateUserInput {
  @Field()
  name: string;

  @Field()
  email: string;
}
```

Generated schema:

```graphql
input CreateUserInput {
  name: String!
  email: String!
}
```

Input types are separate from output object types because GraphQL distinguishes values accepted as input from values returned as output.

# 🗁 Understanding Object Types vs Input Types

Object types and input types serve different purposes.

| Feature | Object Type | Input Type |
| --- | --- | --- |
| Decorator | `@ObjectType()` | `@InputType()` |
| Purpose | Return data | Accept client input |
| Used in | Queries and responses | Arguments and mutations |
| Nested output objects | Supported | Not used as input objects |
| Resolver return value | Common | Not a normal output type |

For example, `User` can represent returned user information, while `CreateUserInput` represents the information required to create a user.

# 🗁 Understanding Input Validation

GraphQL input types describe the API schema, but they do not automatically enforce every application validation rule.

Use class-validator with NestJS validation pipes when runtime validation is required.

Example:

```typescript
import {
  InputType,
  Field,
} from '@nestjs/graphql';

import {
  IsEmail,
  IsNotEmpty,
  MaxLength,
} from 'class-validator';

@InputType()
export class CreateUserInput {
  @Field()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @Field()
  @IsEmail()
  email: string;
}
```

A resolver can apply a validation pipe:

```typescript
@Mutation(() => User)
createUser(
  @Args('input', new ValidationPipe({
    whitelist: true,
    transform: true,
  }))
  input: CreateUserInput,
) {
  return this.usersService.create(input);
}
```

The validation pipe checks incoming values before the resolver proceeds.

# 🗁 Understanding Resolver Classes

Resolvers connect GraphQL operations to application logic.

Use `@Resolver()` to declare a resolver class.

Example:

```typescript
import {
  Resolver,
  Query,
} from '@nestjs/graphql';

@Resolver()
export class AppResolver {
  @Query(() => String)
  hello(): string {
    return 'Hello GraphQL';
  }
}
```

The `hello()` method becomes a GraphQL query field.

Generated schema:

```graphql
type Query {
  hello: String!
}
```

Resolver classes should delegate complex operations to services instead of containing all business logic.

# 🗁 Understanding the Resolver Return Type

The `@Query()` decorator specifies the GraphQL type returned by a query.

Example:

```typescript
@Query(() => User)
user() {
  return this.usersService.findOne();
}
```

The resolver returns a `User` object.

For collections:

```typescript
@Query(() => [User])
users() {
  return this.usersService.findAll();
}
```

The resolver returns a list of users.

Explicit return type functions are useful because TypeScript return types do not always provide sufficient information for GraphQL schema generation.

# 🗁 Understanding Query Arguments

GraphQL queries can accept arguments.

NestJS uses `@Args()` to extract them.

Example:

```typescript
@Query(() => User)
user(
  @Args('id', {
    type: () => ID,
  })
  id: string,
) {
  return this.usersService.findOne(id);
}
```

Generated schema:

```graphql
type Query {
  user(id: ID!): User!
}
```

Client query:

```graphql
query {
  user(id: "123") {
    id
    name
    email
  }
}
```

# 🗁 Understanding Multiple Query Arguments

A query can accept multiple arguments.

Example:

```typescript
@Query(() => [User])
users(
  @Args('role', {
    type: () => String,
    nullable: true,
  })
  role?: string,

  @Args('limit', {
    type: () => Int,
    nullable: true,
  })
  limit?: number,
) {
  return this.usersService.findAll({
    role,
    limit,
  });
}
```

Client query:

```graphql
query {
  users(role: "admin", limit: 10) {
    id
    name
  }
}
```

For more complex argument structures, a dedicated input type is usually preferable.

# 🗁 Understanding Mutations

Mutations modify application data.

Use `@Mutation()` to define a mutation field.

Example:

```typescript
@Mutation(() => User)
createUser(
  @Args('input')
  input: CreateUserInput,
) {
  return this.usersService.create(input);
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

Mutations are commonly used for:

* Creating records.
* Updating records.
* Deleting records.
* Changing account settings.
* Performing business operations.

# 🗁 Understanding Mutation Return Types

A mutation can return an object, scalar, or another supported GraphQL type.

For example:

```typescript
@Mutation(() => Boolean)
deleteUser(
  @Args('id', {
    type: () => ID,
  })
  id: string,
): Promise<boolean> {
  return this.usersService.delete(id);
}
```

For more complex APIs, returning a structured result type can provide better information about operation outcomes.

Example:

```typescript
@ObjectType()
export class DeleteUserResult {
  @Field()
  success: boolean;

  @Field({
    nullable: true,
  })
  message?: string;
}
```

# 🗁 Understanding Enum Types

GraphQL enums define a fixed set of allowed values.

Use `registerEnumType()` to register a TypeScript enum.

Example:

```typescript
import {
  registerEnumType,
} from '@nestjs/graphql';

export enum UserRole {
  ADMIN = 'ADMIN',
  USER = 'USER',
  MODERATOR = 'MODERATOR',
}

registerEnumType(UserRole, {
  name: 'UserRole',
});
```

Use the enum in a GraphQL object:

```typescript
@ObjectType()
export class User {
  @Field(() => ID)
  id: string;

  @Field(() => UserRole)
  role: UserRole;
}
```

Generated schema:

```graphql
enum UserRole {
  ADMIN
  USER
  MODERATOR
}
```

Enums are useful for representing roles, statuses, categories, and other fixed sets of values.

# 🗁 Understanding Custom Scalar Types

GraphQL scalars represent individual values.

Built-in scalars include `String`, `Int`, `Float`, `Boolean`, and `ID`.

Applications sometimes need additional scalar types, such as:

* Date.
* DateTime.
* JSON.
* Decimal.
* UUID.

NestJS supports custom scalars through GraphQL scalar implementations and compatible scalar packages.

A custom scalar controls how values are serialized and parsed.

For example, a date scalar can convert between JavaScript `Date` objects and a string representation.

A scalar should validate its input and output rather than accepting arbitrary values.

# 🗁 Understanding Resolver Parent Objects

The `@Parent()` decorator provides access to the parent object when resolving nested fields.

Example:

```typescript
@Resolver(() => User)
export class UsersResolver {
  constructor(
    private readonly postsService: PostsService,
  ) {}

  @ResolveField(() => [Post])
  posts(
    @Parent() user: User,
  ) {
    return this.postsService.findByUserId(
      user.id,
    );
  }
}
```

When GraphQL resolves a user's `posts` field, NestJS provides the corresponding user object to the resolver.

This makes it possible to load related data dynamically.

# 🗁 Understanding Field Resolvers

Field resolvers define how individual fields are resolved.

Example:

```typescript
@ObjectType()
export class User {
  @Field(() => ID)
  id: string;

  @Field()
  name: string;

  @Field(() => [Post])
  posts: Post[];
}
```

Resolver:

```typescript
@Resolver(() => User)
export class UsersResolver {
  constructor(
    private readonly postsService: PostsService,
  ) {}

  @ResolveField(() => [Post])
  posts(
    @Parent() user: User,
  ) {
    return this.postsService.findByUserId(
      user.id,
    );
  }
}
```

The `posts` field is resolved independently when requested.

Field resolvers are particularly useful for nested relationships, computed values, and derived data.

# 🗁 Understanding Circular Dependencies Between Types

GraphQL types can reference each other.

For example, a user can have posts, and each post can reference its author.

```typescript
@ObjectType()
export class User {
  @Field(() => [Post])
  posts: Post[];
}
```

```typescript
@ObjectType()
export class Post {
  @Field(() => User)
  author: User;
}
```

Because these classes reference each other, use lazy type functions:

```typescript
@Field(() => [Post])
posts: Post[];
```

```typescript
@Field(() => User)
author: User;
```

The callback delays evaluation of the referenced type until the schema is constructed.

# 🗁 Understanding GraphQL Arguments with Input Objects

Instead of defining many individual arguments, use a dedicated input type.

Example:

```typescript
@InputType()
export class UserFilterInput {
  @Field({
    nullable: true,
  })
  name?: string;

  @Field(() => UserRole, {
    nullable: true,
  })
  role?: UserRole;

  @Field(() => Int, {
    nullable: true,
  })
  limit?: number;
}
```

Resolver:

```typescript
@Query(() => [User])
users(
  @Args('filter', {
    type: () => UserFilterInput,
    nullable: true,
  })
  filter?: UserFilterInput,
) {
  return this.usersService.findAll(filter);
}
```

Client query:

```graphql
query {
  users(
    filter: {
      role: ADMIN
      limit: 10
    }
  ) {
    id
    name
  }
}
```

Input objects make complex API operations easier to extend.

# 🗁 Understanding PartialType

NestJS provides mapped types to derive new GraphQL input types from existing ones.

`PartialType()` creates a type where inherited fields become optional.

Example:

```typescript
import {
  InputType,
  PartialType,
} from '@nestjs/graphql';

@InputType()
export class CreateUserInput {
  @Field()
  name: string;

  @Field()
  email: string;
}

@InputType()
export class UpdateUserInput
  extends PartialType(CreateUserInput) {}
```

The generated update input allows the client to provide only the fields it wants to change.

This is useful for update mutations.

# 🗁 Understanding PickType

`PickType()` creates a new GraphQL class containing only selected properties from an existing class.

Example:

```typescript
@InputType()
export class CreateUserInput {
  @Field()
  name: string;

  @Field()
  email: string;

  @Field()
  password: string;
}

@InputType()
export class UserProfileInput
  extends PickType(
    CreateUserInput,
    ['name', 'email'] as const,
  ) {}
```

This avoids duplicating field definitions.

# 🗁 Understanding OmitType

`OmitType()` creates a new type by excluding selected properties.

Example:

```typescript
@InputType()
export class CreateUserInput {
  @Field()
  name: string;

  @Field()
  email: string;

  @Field()
  password: string;
}

@InputType()
export class PublicUserInput
  extends OmitType(
    CreateUserInput,
    ['password'] as const,
  ) {}
```

The resulting type contains `name` and `email`, but not `password`.

# 🗁 Understanding IntersectionType

`IntersectionType()` combines properties from multiple types.

Example:

```typescript
@InputType()
export class NameInput {
  @Field()
  name: string;
}

@InputType()
export class EmailInput {
  @Field()
  email: string;
}

@InputType()
export class CreateUserInput
  extends IntersectionType(
    NameInput,
    EmailInput,
  ) {}
```

The resulting input type contains both properties.

These mapped types are useful for creating reusable input structures without repeating schema definitions.

# 🗁 Understanding GraphQL Subscriptions

Subscriptions allow clients to receive updates when events occur on the server.

They are commonly used for:

* Real-time notifications.
* Chat messages.
* Live status updates.
* Activity feeds.
* Collaborative applications.

A subscription resolver can be declared using `@Subscription()`.

Example:

```typescript
@Resolver()
export class EventsResolver {
  @Subscription(() => String)
  messageAdded() {
    return this.pubSub.asyncIterableIterator(
      'messageAdded',
    );
  }
}
```

The exact PubSub implementation and transport configuration depend on the GraphQL driver and subscription architecture.

Subscriptions are usually transported using WebSocket-based protocols, such as `graphql-ws`.

# 🗁 Understanding Generated Schema Output

NestJS can generate an SDL file from decorated TypeScript classes.

Configuration:

```typescript
GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,
  autoSchemaFile: 'schema.gql',
  sortSchema: true,
});
```

A generated schema might contain:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

input CreateUserInput {
  name: String!
  email: String!
}

type Query {
  users: [User!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
}
```

The generated SDL represents the public GraphQL API contract.

Reviewing this schema helps identify unintended changes to field names, nullability, and operation signatures.

# 🗁 Understanding Code First Project Structure

A feature-based project structure keeps GraphQL types and resolvers organized.

Example:

```text
src/
├── app.module.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.resolver.ts
│   ├── users.service.ts
│   │
│   ├── models/
│   │   └── user.model.ts
│   │
│   └── dto/
│       ├── create-user.input.ts
│       └── update-user.input.ts
│
└── posts/
    ├── posts.module.ts
    ├── posts.resolver.ts
    ├── posts.service.ts
    │
    ├── models/
    │   └── post.model.ts
    │
    └── dto/
        └── create-post.input.ts
```

Recommended responsibilities:

| File | Responsibility |
| --- | --- |
| `*.model.ts` | GraphQL output types |
| `*.input.ts` | GraphQL input types |
| `*.resolver.ts` | GraphQL operations |
| `*.service.ts` | Business logic |
| `*.module.ts` | Dependency registration |

This organization supports feature separation and makes the application easier to maintain.

# 🗁 Understanding Code First Best Practices

* Use `@ObjectType()` for output structures.
* Use `@InputType()` for mutation inputs.
* Explicitly declare ambiguous GraphQL field types.
* Configure nullability intentionally.
* Use enums for fixed sets of values.
* Keep resolvers focused on request orchestration.
* Delegate business logic to services.
* Validate all incoming input.
* Use mapped types to reduce duplication.
* Keep GraphQL types organized by feature.
* Review generated SDL.
* Optimize field resolvers.
* Use DataLoader or batching for related data.
* Protect sensitive fields with appropriate authorization.
* Avoid exposing internal database models directly when the public API contract should differ.

# 🗁 Common Code First Mistakes

**Forgetting `@ObjectType()`**

A normal TypeScript class does not automatically become a GraphQL object type.

**Forgetting `@Field()`**

Class properties without GraphQL field metadata are not automatically exposed.

**Using ambiguous TypeScript types**

Arrays, enums, unions, and complex types often need explicit GraphQL type declarations.

**Using object types as input types**

GraphQL distinguishes output object types from input object types.

**Ignoring nullability**

Incorrect nullability can produce unexpected validation errors and API behavior.

**Assuming TypeScript types validate runtime data**

TypeScript types do not validate incoming GraphQL requests.

**Creating expensive field resolvers**

Resolving related data independently for many parent objects can cause the N+1 problem.

**Putting business logic in resolvers**

Complex operations belong in application services.

# 🗁 Key Takeaways

* Code First defines GraphQL schemas using TypeScript classes and decorators.
* `@ObjectType()` creates GraphQL output types.
* `@InputType()` creates GraphQL input types.
* `@Field()` defines GraphQL fields.
* `@Query()` defines query operations.
* `@Mutation()` defines mutation operations.
* `@Args()` extracts operation arguments.
* `@Resolver()` declares resolver classes.
* `@ResolveField()` handles nested fields.
* `@Parent()` provides access to parent objects.
* `registerEnumType()` registers TypeScript enums.
* `PartialType()`, `PickType()`, `OmitType()`, and `IntersectionType()` help create reusable types.
* `autoSchemaFile` generates GraphQL SDL.
* Runtime validation, authorization, and performance optimization remain essential.

# 🗁 Practice Exercises

* Create a GraphQL `User` object type.
* Define scalar fields using `@Field()`.
* Configure nullable fields.
* Create nested `Profile` and `Address` types.
* Create a `CreateUserInput` class.
* Implement a `users` query.
* Implement a `user` query with an ID argument.
* Create a user mutation.
* Register a custom enum.
* Implement a nested field resolver.
* Use `@Parent()` to access parent data.
* Create update inputs using `PartialType()`.
* Create specialized inputs using `PickType()` and `OmitType()`.
* Add runtime validation using class-validator.
* Generate and inspect `schema.gql`.
* Implement a GraphQL subscription.
* Investigate and optimize the N+1 query problem.
* Organize GraphQL types and resolvers into feature modules.

The objective is to become comfortable defining GraphQL schemas entirely through TypeScript and NestJS decorators.
