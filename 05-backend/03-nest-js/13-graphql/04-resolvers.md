# NestJS GraphQL Resolvers

Resolvers are functions responsible for providing the data requested by GraphQL clients.

In NestJS, resolvers connect GraphQL operations to application services, databases, external APIs, and other business logic.

A GraphQL schema describes what clients can request, while resolvers determine how the requested data is obtained.

For example, a schema might define:

```graphql
type Query {
  users: [User!]!
}
```

A resolver implements the `users` operation and returns the corresponding data.

Resolvers are responsible for:

* Retrieving data.
* Creating and updating records.
* Deleting resources.
* Resolving nested object fields.
* Handling GraphQL arguments.
* Accessing request context.
* Coordinating application services.
* Supporting subscriptions.
* Applying authorization and other execution policies.

# 🗁 Understanding the Resolver Architecture

A typical NestJS GraphQL request follows this flow:

```text
       GraphQL Client
              |
              v
        GraphQL Request
              |
              v
       Schema Validation
              |
              v
       Resolver Execution
              |
              v
       Application Service
              |
              v
       Database / External API
              |
              v
       Resolver Return Value
              |
              v
        GraphQL Response
```

Resolvers are the connection between the GraphQL API and the application layer.

They should coordinate operations rather than contain all business logic.

# 🗁 Understanding Resolver Classes

NestJS uses the `@Resolver()` decorator to define a resolver class.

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

The resolver class can also inject application services through NestJS dependency injection.

# 🗁 Understanding Resolver Registration

Resolver classes must be registered as providers in a NestJS module.

Example:

```typescript
import { Module } from '@nestjs/common';

@Module({
  providers: [
    AppResolver,
  ],
})
export class AppModule {}
```

A feature module can register its own resolvers and services.

```typescript
@Module({
  providers: [
    UsersResolver,
    UsersService,
  ],
})
export class UsersModule {}
```

NestJS creates the resolver instance and injects its dependencies.

# 🗁 Understanding Query Resolvers

A query resolver handles GraphQL read operations.

Example:

```graphql
type Query {
  users: [User!]!
}
```

Resolver:

```typescript
@Resolver(() => User)
export class UsersResolver {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Query(() => [User])
  users(): Promise<User[]> {
    return this.usersService.findAll();
  }
}
```

The `@Query()` decorator exposes the method as a GraphQL query.

The resolver delegates data retrieval to `UsersService`.

Client query:

```graphql
query {
  users {
    id
    name
    email
  }
}
```

# 🗁 Understanding Single-Record Queries

Resolvers can retrieve individual records using arguments.

Schema:

```graphql
type Query {
  user(id: ID!): User
}
```

Resolver:

```typescript
@Query(() => User, {
  nullable: true,
})
user(
  @Args('id', {
    type: () => ID,
  })
  id: string,
): Promise<User | null> {
  return this.usersService.findOne(id);
}
```

The `@Args()` decorator extracts the ID supplied by the client.

The resolver returns either a user or `null`.

# 🗁 Understanding Mutation Resolvers

Mutation resolvers handle operations that modify application data.

Example:

```graphql
type Mutation {
  createUser(input: CreateUserInput!): User!
}
```

Resolver:

```typescript
@Mutation(() => User)
createUser(
  @Args('input')
  input: CreateUserInput,
): Promise<User> {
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

The resolver receives the input and delegates the operation to the service.

# 🗁 Understanding Resolver Arguments

GraphQL arguments provide additional information to resolver methods.

NestJS uses `@Args()` to extract individual arguments.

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

Multiple arguments can be extracted separately.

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

For complex argument structures, use an input object or `@ArgsType()`.

# 🗁 Understanding ArgsType

`@ArgsType()` defines a reusable class for GraphQL operation arguments.

Example:

```typescript
import {
  ArgsType,
  Field,
  Int,
} from '@nestjs/graphql';

@ArgsType()
export class UsersArgs {
  @Field({
    nullable: true,
  })
  role?: string;

  @Field(() => Int, {
    nullable: true,
  })
  limit?: number;
}
```

Use the argument class in a resolver:

```typescript
@Query(() => [User])
users(
  @Args()
  args: UsersArgs,
) {
  return this.usersService.findAll(args);
}
```

`@ArgsType()` is useful when multiple operations share the same argument structure.

# 🗁 Understanding Parent Objects

The `@Parent()` decorator provides access to the parent object during nested field resolution.

Consider this schema:

```graphql
type User {
  id: ID!
  name: String!
  posts: [Post!]!
}

type Post {
  id: ID!
  title: String!
}
```

A user has multiple posts.

The resolver can use the parent user's ID to retrieve related posts.

```typescript
@Resolver(() => User)
export class UsersResolver {
  constructor(
    private readonly postsService: PostsService,
  ) {}

  @ResolveField(() => [Post])
  posts(
    @Parent() user: User,
  ): Promise<Post[]> {
    return this.postsService.findByUserId(
      user.id,
    );
  }
}
```

When GraphQL resolves the `posts` field, NestJS supplies the current user object.

# 🗁 Understanding Field Resolvers

A field resolver provides the implementation of an individual object field.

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

A field resolver is useful when a field:

* Requires a database query.
* Depends on another service.
* Contains computed information.
* Represents a relationship.
* Requires additional authorization.

Fields that can be resolved directly from the parent object do not necessarily need custom resolver methods.

# 🗁 Understanding Resolver Field Names

NestJS decorators can explicitly specify the GraphQL field name.

Example:

```typescript
@Query('users')
findAllUsers() {
  return this.usersService.findAll();
}
```

The TypeScript method is named `findAllUsers`, but the GraphQL field is `users`.

This is especially useful in Schema First applications, where resolver names must match the SDL field names.

In Code First, the decorator can also use explicit names when the public GraphQL field name should differ from the TypeScript method name.

# 🗁 Understanding Resolver Return Types

Resolver methods can return:

* Scalars.
* Object types.
* Arrays.
* Nullable values.
* Promises.
* Asynchronous results.

Example:

```typescript
@Query(() => String)
message(): string {
  return 'Hello';
}
```

Returning an object:

```typescript
@Query(() => User)
user(): User {
  return {
    id: '1',
    name: 'Muhammad',
    email: 'user@example.com',
  };
}
```

Returning a Promise:

```typescript
@Query(() => [User])
users(): Promise<User[]> {
  return this.usersService.findAll();
}
```

GraphQL supports asynchronous resolver results and waits for them during execution.

# 🗁 Understanding Nullable Resolver Results

GraphQL nullability determines whether a resolver can return `null`.

Example:

```typescript
@Query(() => User, {
  nullable: true,
})
user(
  @Args('id', {
    type: () => ID,
  })
  id: string,
): Promise<User | null> {
  return this.usersService.findOne(id);
}
```

The generated field is nullable:

```graphql
type Query {
  user(id: ID!): User
}
```

If a resolver returns `null` for a non-nullable field, GraphQL produces an execution error and propagates null to the nearest nullable parent according to GraphQL's null propagation rules.

# 🗁 Understanding GraphQL Context

Context is shared information available during GraphQL request execution.

It commonly contains:

* Authenticated user information.
* Request metadata.
* DataLoader instances.
* Request-scoped services.
* Logging information.
* Transaction context.

NestJS can expose context through `@Context()`.

Example:

```typescript
@Query(() => User)
profile(
  @Context() context: GraphQLContext,
): Promise<User> {
  return this.usersService.findOne(
    context.req.user.id,
  );
}
```

Define a context type:

```typescript
interface GraphQLContext {
  req: {
    user: {
      id: string;
      role: string;
    };
  };
}
```

The actual context structure depends on the GraphQL driver and the application's context configuration.

# 🗁 Configuring GraphQL Context

With Apollo and NestJS, context can be configured when registering the GraphQL module.

Example:

```typescript
GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,

  autoSchemaFile: true,

  context: ({ req, res }) => ({
    req,
    res,
  }),
});
```

Resolvers can then access the request and response through the GraphQL context.

For applications using Fastify, the request and response integration differs from Express.

Keep the context structure consistent across the application.

# 🗁 Understanding the Info Parameter

GraphQL resolvers can access execution information using `@Info()`.

Example:

```typescript
import {
  Info,
} from '@nestjs/graphql';

import {
  GraphQLResolveInfo,
} from 'graphql';

@Query(() => [User])
users(
  @Info() info: GraphQLResolveInfo,
) {
  return this.usersService.findAll();
}
```

`GraphQLResolveInfo` contains information about the current field and execution context, including:

* Field name.
* Field nodes.
* Parent type.
* Return type.
* Schema.
* Variable values.
* Fragment information.

This can support advanced query planning, field selection analysis, and integrations with data-fetching systems.

Avoid building fragile database query logic by manually interpreting the entire selection tree unless there is a clear requirement.

# 🗁 Understanding Resolver Execution Order

GraphQL executes resolver functions according to the requested operation and schema structure.

For a query such as:

```graphql
query {
  user(id: "1") {
    id
    name
    posts {
      id
      title
    }
  }
}
```

The execution involves:

* Resolving the root `user` field.
* Completing the returned user's requested fields.
* Resolving `id` and `name`.
* Resolving the nested `posts` field.
* Completing each returned post's `id` and `title`.

GraphQL normally executes sibling query fields in parallel where possible.

Mutation root fields execute serially, in the order requested.

Nested fields inside mutation results follow normal field execution rules.

# 🗁 Understanding Resolver Error Handling

Resolvers can throw exceptions when operations fail.

Example:

```typescript
import {
  NotFoundException,
} from '@nestjs/common';

@Query(() => User)
async user(
  @Args('id', {
    type: () => ID,
  })
  id: string,
): Promise<User> {
  const user = await this.usersService.findOne(id);

  if (!user) {
    throw new NotFoundException(
      'User not found',
    );
  }

  return user;
}
```

NestJS exceptions are adapted to GraphQL execution errors through its GraphQL integration.

For GraphQL APIs, error responses are not necessarily represented by HTTP status codes in the same way as ordinary REST endpoints.

A GraphQL response can contain both `data` and `errors`.

# 🗁 Understanding Authorization in Resolvers

Authentication identifies the user making the request.

Authorization determines whether that user can perform a particular operation.

Resolvers can use guards to protect GraphQL operations.

Example:

```typescript
import {
  UseGuards,
} from '@nestjs/common';

@Resolver(() => User)
export class UsersResolver {
  @Query(() => [User])
  @UseGuards(GqlAuthGuard)
  users() {
    return this.usersService.findAll();
  }
}
```

For GraphQL, guards often need to extract the request from the GraphQL execution context.

Example:

```typescript
import {
  ExecutionContext,
  Injectable,
} from '@nestjs/common';

import {
  GqlExecutionContext,
} from '@nestjs/graphql';

@Injectable()
export class GqlAuthGuard extends AuthGuard('jwt') {
  getRequest(context: ExecutionContext) {
    const gqlContext =
      GqlExecutionContext.create(context);

    return gqlContext.getContext().req;
  }
}
```

The guard must be configured with the appropriate authentication strategy.

For field-level authorization, protect sensitive operations and fields explicitly rather than assuming that access to the parent object grants access to every nested field.

# 🗁 Understanding Resolver-Level and Field-Level Authorization

Resolver-level authorization protects an entire operation.

Field-level authorization protects specific data inside an object.

For example:

```typescript
@Resolver(() => User)
export class UsersResolver {
  @ResolveField(() => String, {
    nullable: true,
  })
  email(
    @Parent() user: User,
    @Context() context: GraphQLContext,
  ) {
    if (
      context.req.user.id !== user.id &&
      context.req.user.role !== 'ADMIN'
    ) {
      return null;
    }

    return user.email;
  }
}
```

This example restricts email visibility to the owner or an administrator.

In production, authorization logic should generally be centralized in reusable policies or services rather than duplicated across many resolvers.

# 🗁 Understanding the N+1 Problem

The N+1 problem occurs when a resolver performs one additional data query for every parent object.

Example:

```typescript
@ResolveField(() => [Post])
posts(
  @Parent() user: User,
) {
  return this.postsService.findByUserId(
    user.id,
  );
}
```

If 100 users are returned, the resolver may execute 100 separate queries.

A better approach is to batch related requests.

# 🗁 Understanding DataLoader

DataLoader batches and caches data-loading operations.

It is commonly used to optimize GraphQL relationships.

Example:

```typescript
import DataLoader from 'dataloader';

const postsLoader = new DataLoader(
  async (userIds: readonly string[]) => {
    const posts = await postsService.findByUserIds(
      [...userIds],
    );

    return userIds.map((userId) =>
      posts.filter(
        (post) => post.userId === userId,
      ),
    );
  },
);
```

Resolver:

```typescript
@ResolveField(() => [Post])
posts(
  @Parent() user: User,
  @Context() context: GraphQLContext,
) {
  return context.loaders.posts.load(user.id);
}
```

A request-scoped DataLoader can collect multiple IDs and resolve them in a batch.

Important DataLoader considerations:

* Create loaders with an appropriate request lifecycle.
* Preserve the output order expected by DataLoader.
* Return one result for every requested key.
* Avoid sharing user-specific cached values across unrelated requests.
* Handle missing records consistently.

# 🗁 Understanding Subscriptions in Resolvers

Subscriptions allow clients to receive events from the server.

Example schema:

```graphql
type Subscription {
  messageAdded: Message!
}
```

A subscription resolver can publish and listen for events using a compatible PubSub implementation.

```typescript
@Resolver()
export class MessagesResolver {
  @Subscription(() => Message)
  messageAdded() {
    return this.pubSub.asyncIterableIterator(
      'messageAdded',
    );
  }
}
```

When a message is published to the corresponding event channel, subscribed clients can receive the event.

Production subscriptions require an appropriate transport, authorization strategy, and event infrastructure.

# 🗁 Understanding Resolver Performance

Resolver performance affects the overall GraphQL request execution time.

Common performance problems include:

* N+1 database queries.
* Repeated external API calls.
* Expensive field computations.
* Unbounded list queries.
* Excessive nested relationships.
* Missing database indexes.
* Large response payloads.

Useful optimization strategies:

* Use DataLoader.
* Apply pagination.
* Add database indexes.
* Cache frequently accessed data.
* Limit expensive nested operations.
* Monitor resolver execution time.
* Use query complexity controls.
* Avoid unnecessary external service calls.

# 🗁 Understanding Resolver Testing

Resolvers should be tested independently from their underlying services when possible.

Example:

```typescript
describe('UsersResolver', () => {
  let resolver: UsersResolver;

  const usersService = {
    findAll: jest.fn(),
  };

  beforeEach(() => {
    resolver = new UsersResolver(
      usersService as any,
    );
  });

  it('should return users', async () => {
    const users = [
      {
        id: '1',
        name: 'Muhammad',
        email: 'user@example.com',
      },
    ];

    usersService.findAll.mockResolvedValue(
      users,
    );

    await expect(
      resolver.users(),
    ).resolves.toEqual(users);

    expect(
      usersService.findAll,
    ).toHaveBeenCalled();
  });
});
```

Resolver tests should cover:

* Successful operations.
* Missing records.
* Invalid arguments.
* Service failures.
* Authorization behavior.
* Nullable results.
* Nested field resolution.

Integration tests should also verify that the actual GraphQL schema and resolver implementations work together correctly.

# 🗁 Resolver Best Practices

* Keep resolver methods small.
* Delegate business logic to services.
* Use dependency injection.
* Define explicit GraphQL return types.
* Validate incoming arguments.
* Handle missing records consistently.
* Use guards and authorization policies.
* Protect sensitive fields.
* Optimize nested field resolution.
* Use DataLoader for batch loading.
* Apply pagination to large collections.
* Avoid unnecessary database calls.
* Keep request context structured.
* Test resolver behavior independently.
* Monitor expensive operations.
* Avoid exposing internal implementation details through GraphQL errors.

# 🗁 Common Resolver Mistakes

**Putting all business logic inside resolvers**

Resolvers should coordinate operations, while services should contain reusable business logic.

**Ignoring field resolution costs**

Nested fields can trigger excessive database queries.

**Using incorrect return types**

The returned values must match the GraphQL schema.

**Ignoring nullability**

Returning `null` from a non-nullable field can cause null propagation.

**Not validating arguments**

GraphQL schema validation checks structural types, but business constraints still require runtime validation.

**Using global DataLoader caches**

User-specific data can leak across requests if caching is not scoped correctly.

**Protecting only root queries**

Sensitive nested fields may still expose information if field-level authorization is ignored.

# 🗁 Key Takeaways

* Resolvers implement GraphQL operations.
* `@Resolver()` defines resolver classes.
* `@Query()` handles read operations.
* `@Mutation()` handles data modifications.
* `@Subscription()` handles event-based operations.
* `@ResolveField()` implements nested fields.
* `@Args()` extracts GraphQL arguments.
* `@Parent()` provides parent object data.
* `@Context()` accesses request-scoped information.
* `@Info()` provides GraphQL execution metadata.
* NestJS dependency injection connects resolvers to services.
* Guards and authorization policies protect operations.
* DataLoader helps reduce N+1 queries.
* Resolver tests verify application behavior independently.

# 🗁 Practice Exercises

* Create a `UsersResolver`.
* Implement a query that returns all users.
* Implement a query that retrieves a user by ID.
* Create a mutation that registers a user.
* Add a reusable argument class with `@ArgsType()`.
* Implement a nested `posts` field using `@ResolveField()`.
* Access parent data using `@Parent()`.
* Add request context using `@Context()`.
* Protect a query using a GraphQL authentication guard.
* Implement field-level authorization for user email addresses.
* Create a DataLoader for user posts.
* Implement a GraphQL subscription for new messages.
* Write unit tests for query and mutation resolvers.
* Write an integration test for a nested GraphQL query.
* Measure resolver performance and investigate unnecessary database queries.

The objective is to understand how NestJS resolvers connect GraphQL operations to application services while maintaining clean architecture, security, and performance.
