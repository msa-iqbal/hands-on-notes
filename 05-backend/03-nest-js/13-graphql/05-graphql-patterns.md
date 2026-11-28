# NestJS GraphQL Patterns

GraphQL patterns are reusable architectural and implementation approaches for building maintainable, secure, and performant GraphQL APIs.

NestJS provides a structured environment for implementing these patterns through modules, resolvers, services, guards, interceptors, pipes, and dependency injection.

As an application grows, simply defining queries and mutations is not enough. Developers must also consider:

* API consistency.
* Resolver organization.
* Data fetching efficiency.
* Pagination.
* Authentication and authorization.
* Error handling.
* Caching.
* Query complexity.
* Database transactions.
* Schema evolution.
* Testing and observability.

Understanding these patterns helps prevent tightly coupled resolvers, inefficient database access, inconsistent API behavior, and difficult-to-maintain GraphQL schemas.

# 🗁 Understanding Feature-Based GraphQL Architecture

Feature-based architecture organizes GraphQL functionality around application domains.

For example, an e-commerce application might contain:

* Users.
* Products.
* Categories.
* Orders.
* Payments.
* Reviews.

Each feature owns its schema definitions, resolvers, services, and related business logic.

Example:

```text
src/
├── app.module.ts
│
├── graphql/
│   ├── graphql.module.ts
│   └── common/
│       ├── pagination/
│       └── scalars/
│
├── users/
│   ├── users.module.ts
│   ├── users.resolver.ts
│   ├── users.service.ts
│   ├── models/
│   └── dto/
│
├── products/
│   ├── products.module.ts
│   ├── products.resolver.ts
│   ├── products.service.ts
│   ├── models/
│   └── dto/
│
└── orders/
    ├── orders.module.ts
    ├── orders.resolver.ts
    ├── orders.service.ts
    ├── models/
    └── dto/
```

Benefits:

* Clear feature ownership.
* Easier testing.
* Better separation of concerns.
* Reusable services.
* Independent feature development.
* Easier schema maintenance.

# 🗁 Understanding Thin Resolver Pattern

A thin resolver contains minimal application logic.

Its primary responsibilities are:

* Receiving GraphQL arguments.
* Accessing request context.
* Calling application services.
* Returning results.

Example:

```typescript
@Resolver(() => User)
export class UsersResolver {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Query(() => User, {
    nullable: true,
  })
  user(
    @Args('id', {
      type: () => ID,
    })
    id: string,
  ) {
    return this.usersService.findOne(id);
  }
}
```

The service handles the actual business operation.

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly usersRepository: UsersRepository,
  ) {}

  async findOne(id: string): Promise<User | null> {
    return this.usersRepository.findById(id);
  }
}
```

This separation makes business logic reusable across GraphQL, REST, background jobs, and other application entry points.

# 🗁 Understanding Service Layer Pattern

The service layer contains application and business logic.

GraphQL resolvers should not directly implement complex database operations or business rules.

Example:

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly ordersRepository: OrdersRepository,
  ) {}

  async findUserOrders(
    userId: string,
  ): Promise<Order[]> {
    return this.ordersRepository.findByUserId(
      userId,
    );
  }
}
```

Resolver:

```typescript
@Resolver(() => User)
export class UsersResolver {
  constructor(
    private readonly ordersService: OrdersService,
  ) {}

  @ResolveField(() => [Order])
  orders(
    @Parent() user: User,
  ) {
    return this.ordersService.findUserOrders(
      user.id,
    );
  }
}
```

The resolver coordinates GraphQL execution, while the service owns the application operation.

# 🗁 Understanding Repository Pattern

The repository pattern separates data access from business logic.

A repository provides an abstraction over database operations.

Example:

```typescript
export interface UsersRepository {
  findById(id: string): Promise<User | null>;

  findAll(): Promise<User[]>;

  create(data: CreateUserInput): Promise<User>;
}
```

A database-specific implementation can provide the actual queries.

```typescript
@Injectable()
export class DatabaseUsersRepository
  implements UsersRepository {
  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: { id },
    });
  }

  async findAll(): Promise<User[]> {
    return this.prisma.user.findMany();
  }

  async create(
    data: CreateUserInput,
  ): Promise<User> {
    return this.prisma.user.create({
      data,
    });
  }
}
```

Register the implementation through dependency injection.

```typescript
@Module({
  providers: [
    UsersService,
    {
      provide: 'USERS_REPOSITORY',
      useClass: DatabaseUsersRepository,
    },
  ],
})
export class UsersModule {}
```

Inject the repository using its token:

```typescript
@Injectable()
export class UsersService {
  constructor(
    @Inject('USERS_REPOSITORY')
    private readonly usersRepository: UsersRepository,
  ) {}
}
```

This pattern makes database implementations easier to replace and test.

# 🗁 Understanding DataLoader Pattern

DataLoader batches and caches data-loading requests.

It is particularly useful for resolving nested GraphQL relationships.

Consider this query:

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

A naive implementation might execute one query for users and another query for each user's posts.

This creates the N+1 problem.

DataLoader groups these requests into batches.

Example:

```typescript
import DataLoader from 'dataloader';

export function createPostsLoader(
  postsService: PostsService,
) {
  return new DataLoader(
    async (userIds: readonly string[]) => {
      const posts =
        await postsService.findByUserIds(
          [...userIds],
        );

      const groupedPosts = new Map<string, Post[]>();

      for (const post of posts) {
        const existing =
          groupedPosts.get(post.userId) ?? [];

        existing.push(post);

        groupedPosts.set(
          post.userId,
          existing,
        );
      }

      return userIds.map(
        (userId) => groupedPosts.get(userId) ?? [],
      );
    },
  );
}
```

The loader:

* Collects multiple keys.
* Executes a batch operation.
* Groups returned records.
* Preserves the requested key order.
* Returns one result for each requested key.

# 🗁 Understanding Request-Scoped DataLoaders

DataLoader caches values during its lifetime.

For GraphQL applications, request-scoped loaders are generally preferred because they prevent cached user-specific data from being shared between unrelated requests.

Example context configuration:

```typescript
GraphQLModule.forRoot<ApolloDriverConfig>({
  driver: ApolloDriver,

  autoSchemaFile: true,

  context: ({ req, res }) => ({
    req,
    res,
    loaders: {
      posts: createPostsLoader(postsService),
    },
  }),
});
```

The example illustrates the context structure; production applications should create loaders through an appropriate provider or factory so that dependencies and request lifetimes are managed consistently.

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

Avoid sharing DataLoader instances globally when their cached results depend on request identity or permissions.

# 🗁 Understanding Pagination Pattern

Pagination limits the amount of data returned by a query.

Without pagination, a query might retrieve thousands of records unnecessarily.

GraphQL commonly uses two pagination approaches:

* Offset-based pagination.
* Cursor-based pagination.

Offset pagination is straightforward and useful for simple interfaces.

Cursor pagination is generally more reliable for large or frequently changing datasets.

# 🗁 Understanding Offset-Based Pagination

Offset pagination uses `skip` and `take`, or equivalent database operations.

Example input:

```typescript
@InputType()
export class PaginationInput {
  @Field(() => Int, {
    defaultValue: 0,
  })
  skip: number;

  @Field(() => Int, {
    defaultValue: 20,
  })
  take: number;
}
```

Resolver:

```typescript
@Query(() => [User])
users(
  @Args('pagination')
  pagination: PaginationInput,
) {
  return this.usersService.findAll(
    pagination,
  );
}
```

Service:

```typescript
async findAll(
  pagination: PaginationInput,
): Promise<User[]> {
  return this.prisma.user.findMany({
    skip: pagination.skip,
    take: pagination.take,
    orderBy: {
      createdAt: 'desc',
    },
  });
}
```

Client query:

```graphql
query {
  users(
    pagination: {
      skip: 0
      take: 20
    }
  ) {
    id
    name
  }
}
```

Advantages:

* Easy to implement.
* Simple page-number navigation.
* Compatible with many database query APIs.

Disadvantages:

* Large offsets can become expensive.
* Concurrent inserts and deletes can shift records between pages.
* Stable ordering is necessary for predictable results.

Always validate pagination limits and avoid allowing unrestricted `take` values.

# 🗁 Understanding Cursor-Based Pagination

Cursor pagination identifies a position in an ordered dataset.

Instead of requesting a numeric offset, clients provide a cursor representing the last record they received.

Example:

```graphql
type UserConnection {
  edges: [UserEdge!]!
  pageInfo: PageInfo!
}

type UserEdge {
  cursor: String!
  node: User!
}

type PageInfo {
  hasNextPage: Boolean!
  endCursor: String
}

type Query {
  users(
    first: Int!
    after: String
  ): UserConnection!
}
```

A client query:

```graphql
query {
  users(first: 20) {
    edges {
      cursor
      node {
        id
        name
      }
    }

    pageInfo {
      hasNextPage
      endCursor
    }
  }
}
```

The client uses `endCursor` as the `after` argument in the next request.

A robust cursor should represent a stable ordering position, often using a unique tie-breaker such as an ID alongside a timestamp.

# 🗁 Understanding Connection and Edge Pattern

The connection pattern is commonly used with cursor-based pagination.

It organizes results into:

* Connection: The complete paginated result.
* Edge: An individual result and its cursor.
* Node: The actual object.
* PageInfo: Pagination metadata.

Example:

```graphql
type ProductConnection {
  edges: [ProductEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type ProductEdge {
  cursor: String!
  node: Product!
}
```

This structure provides a consistent response format for paginated collections.

# 🗁 Understanding Filtering Pattern

Filtering allows clients to retrieve records matching specific conditions.

Example input:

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

  @Field(() => Boolean, {
    nullable: true,
  })
  isActive?: boolean;
}
```

Resolver:

```typescript
@Query(() => [User])
users(
  @Args('filter', {
    nullable: true,
  })
  filter?: UserFilterInput,
) {
  return this.usersService.findAll(filter);
}
```

Filtering should be implemented using validated and explicitly supported fields.

Avoid translating arbitrary client-provided field names directly into database queries.

# 🗁 Understanding Sorting Pattern

Sorting allows clients to control the order of returned records.

Example:

```typescript
export enum SortDirection {
  ASC = 'ASC',
  DESC = 'DESC',
}

registerEnumType(SortDirection, {
  name: 'SortDirection',
});

@InputType()
export class UserSortInput {
  @Field(() => SortDirection)
  direction: SortDirection;

  @Field()
  field: string;
}
```

A safer implementation restricts the sortable fields:

```typescript
const allowedSortFields = [
  'name',
  'createdAt',
  'email',
] as const;

function validateSortField(
  field: string,
) {
  if (
    !allowedSortFields.includes(
      field as typeof allowedSortFields[number],
    )
  ) {
    throw new BadRequestException(
      'Unsupported sort field',
    );
  }

  return field;
}
```

Sorting should always use a stable ordering, particularly when combined with pagination.

# 🗁 Understanding Combined Filtering, Sorting, and Pagination

Production list queries commonly support all three operations.

Example:

```graphql
input UserListInput {
  search: String
  role: UserRole
  sortBy: UserSortField
  direction: SortDirection
  page: Int
  limit: Int
}

type Query {
  users(input: UserListInput): UserConnection!
}
```

A service can process the input:

```typescript
async findUsers(
  input: UserListInput,
) {
  const page = Math.max(input.page ?? 1, 1);

  const limit = Math.min(
    Math.max(input.limit ?? 20, 1),
    100,
  );

  return this.usersRepository.findMany({
    search: input.search,
    role: input.role,
    sortBy: input.sortBy,
    direction: input.direction,
    skip: (page - 1) * limit,
    take: limit,
  });
}
```

This creates a predictable list API while enforcing pagination limits.

# 🗁 Understanding Authentication Pattern

Authentication determines who is making a GraphQL request.

A common NestJS architecture uses Passport and JWT authentication.

The authentication flow is:

```text
      GraphQL Request
             |
             v
       Authentication
             |
             v
        JWT Strategy
             |
             v
       Validate Token
             |
             v
       Attach User Data
             |
             v
       Resolver Execution
```

An authentication guard can protect GraphQL operations.

```typescript
@Query(() => User)
@UseGuards(GqlAuthGuard)
profile(
  @CurrentUser() user: AuthenticatedUser,
) {
  return this.usersService.findOne(
    user.id,
  );
}
```

A custom parameter decorator can extract the authenticated user from GraphQL context.

# 🗁 Understanding Authorization Pattern

Authorization determines what an authenticated user is allowed to access.

Common authorization strategies include:

* Role-Based Access Control (RBAC).
* Attribute-Based Access Control (ABAC).
* Permission-based access control.
* Resource ownership checks.
* Policy-based authorization.

Example using a role decorator:

```typescript
export const Roles = (...roles: string[]) =>
  SetMetadata('roles', roles);
```

Usage:

```typescript
@Query(() => [User])
@UseGuards(GqlAuthGuard, RolesGuard)
@Roles('ADMIN')
users() {
  return this.usersService.findAll();
}
```

Authorization must also be considered for nested fields and individual resources.

Protecting a root query does not automatically make every related field safe.

# 🗁 Understanding Resolver Composition

Resolver composition means dividing a large resolver implementation into smaller, focused components.

For example:

```text
UsersResolver
├── User Queries
├── User Mutations
└── User Field Resolvers

UserProfileResolver
├── Profile Queries
└── Profile Field Resolvers

UserSettingsResolver
├── Settings Queries
└── Settings Mutations
```

Each resolver can focus on a specific part of the domain.

NestJS modules and dependency injection make it possible to organize these components without placing every operation in one class.

Avoid registering conflicting resolvers for the same GraphQL field without a deliberate composition strategy.

# 🗁 Understanding Shared GraphQL Types

Shared types reduce duplication across features.

For example, pagination metadata can be reused by several modules.

```typescript
@ObjectType()
export class PageInfo {
  @Field()
  hasNextPage: boolean;

  @Field({
    nullable: true,
  })
  endCursor?: string;
}
```

A reusable connection structure can also be created using generic factory functions.

However, GraphQL schema generation requires concrete type metadata. TypeScript generics alone are not sufficient to describe GraphQL types.

Use NestJS GraphQL type factories and explicit type functions when creating reusable generic structures.

# 🗁 Understanding Mutation Payload Pattern

Instead of returning only a modified object, mutations can return a structured payload.

Example:

```graphql
type CreateUserPayload {
  user: User
  success: Boolean!
  message: String!
}

type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
}
```

This makes it possible to return additional operation information.

Example response:

```json
{
  "data": {
    "createUser": {
      "user": {
        "id": "123",
        "name": "Muhammad"
      },
      "success": true,
      "message": "User created successfully"
    }
  }
}
```

Mutation payloads are useful when clients need operation-specific metadata.

For validation failures and other expected business outcomes, a typed result or error-union design may provide more structured behavior than relying entirely on generic GraphQL execution errors.

# 🗁 Understanding Error Handling Pattern

GraphQL errors can occur at different stages:

* Schema validation.
* Argument validation.
* Authentication.
* Authorization.
* Resolver execution.
* Database operations.
* External service calls.

A consistent application should distinguish expected business errors from unexpected internal failures.

Example:

```typescript
@Mutation(() => User)
async createUser(
  @Args('input') input: CreateUserInput,
): Promise<User> {
  try {
    return await this.usersService.create(input);
  } catch (error) {
    if (error instanceof ConflictException) {
      throw error;
    }

    throw new InternalServerErrorException(
      'Unable to create user',
    );
  }
}
```

In production, centralized exception filters or error-formatting policies are preferable to duplicating error conversion logic in every resolver.

Never expose database credentials, stack traces, secrets, or internal infrastructure details to clients.

# 🗁 Understanding Caching Pattern

Caching reduces repeated database and external service requests.

GraphQL applications can use several caching approaches:

* DataLoader request-level caching.
* Service-level caching.
* Redis distributed caching.
* Apollo response caching.
* HTTP caching where applicable.

Example service-level caching:

```typescript
@Injectable()
export class ProductsService {
  constructor(
    private readonly cacheManager: Cache,
    private readonly productsRepository: ProductsRepository,
  ) {}

  async findOne(id: string) {
    const cacheKey = `product:${id}`;

    const cached =
      await this.cacheManager.get<Product>(
        cacheKey,
      );

    if (cached) {
      return cached;
    }

    const product =
      await this.productsRepository.findById(id);

    if (product) {
      await this.cacheManager.set(
        cacheKey,
        product,
        60_000,
      );
    }

    return product;
  }
}
```

The exact cache provider and TTL configuration depend on the installed NestJS cache integration.

Cache invalidation must be considered when data changes.

# 🗁 Understanding Mutation Cache Invalidation

When a mutation updates data, cached values may become stale.

Example:

```typescript
async updateProduct(
  id: string,
  input: UpdateProductInput,
) {
  const product =
    await this.productsRepository.update(
      id,
      input,
    );

  await this.cacheManager.del(
    `product:${id}`,
  );

  return product;
}
```

For related collections, invalidation may need to include list caches and related entities.

Cache invalidation should be designed around the application's consistency requirements.

# 🗁 Understanding Query Complexity

GraphQL clients can request deeply nested and expensive data in a single operation.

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

A query can be syntactically valid but computationally expensive.

Query complexity analysis estimates the cost of an operation before execution.

Common controls include:

* Maximum query depth.
* Query complexity limits.
* Maximum page sizes.
* Request timeouts.
* Rate limiting.
* Operation allowlists.

NestJS GraphQL applications can integrate compatible complexity-analysis tools and validation rules.

# 🗁 Understanding Query Depth Limiting

Query depth limiting restricts how deeply clients can nest fields.

For example:

```graphql
query {
  user {
    posts {
      comments {
        author {
          name
        }
      }
    }
  }
}
```

This query has multiple nested levels.

A depth limit prevents excessively deep operations.

However, depth alone does not measure query cost accurately.

A shallow query that requests thousands of records can still be expensive.

Use depth limits together with pagination and complexity analysis.

# 🗁 Understanding Query Cost Analysis

Query cost analysis assigns weights to fields or operations.

For example:

| Field | Example Cost |
| --- | ---: |
| `user.id` | 1 |
| `user.name` | 1 |
| `user.posts` | 5 |
| `post.comments` | 10 |
| `comment.author` | 3 |

These are illustrative weights, not universal values.

A query's estimated cost can account for:

* Field complexity.
* List sizes.
* Nested relationships.
* Expensive database operations.
* External API calls.

Reject operations that exceed configured resource limits.

# 🗁 Understanding Rate Limiting for GraphQL

Rate limiting controls how frequently clients can send requests.

GraphQL introduces an additional challenge because a single HTTP request can contain an expensive operation.

Useful strategies include:

* Per-user request limits.
* Per-IP request limits.
* Complexity-based limits.
* Mutation-specific limits.
* Login and authentication limits.
* Distributed rate limiting through Redis.

Request-level limits should be combined with query complexity controls.

# 🗁 Understanding Transaction Pattern

A mutation may need to perform several related database operations.

For example, creating an order may require:

* Creating the order.
* Creating order items.
* Updating inventory.
* Recording payment information.

These operations may need to succeed or fail together.

Use a database transaction when the operations require atomicity.

Example:

```typescript
async createOrder(
  input: CreateOrderInput,
) {
  return this.prisma.$transaction(
    async (transaction) => {
      const order =
        await transaction.order.create({
          data: {
            userId: input.userId,
          },
        });

      await transaction.orderItem.createMany({
        data: input.items.map((item) => ({
          orderId: order.id,
          productId: item.productId,
          quantity: item.quantity,
        })),
      });

      return order;
    },
  );
}
```

The transaction belongs in the application service or persistence layer, not in the resolver.

External operations such as payment-provider calls require additional consistency strategies because database transactions cannot automatically roll back remote side effects.

# 🗁 Understanding Idempotent Mutations

An idempotent operation can be repeated without producing unintended duplicate effects.

This is important when clients retry requests because of network failures.

For example, a payment mutation should not charge the same customer twice because a client retries a request.

An idempotency key can identify a logical operation.

Example schema:

```graphql
input CreatePaymentInput {
  idempotencyKey: String!
  orderId: ID!
  amount: Float!
}

type Mutation {
  createPayment(
    input: CreatePaymentInput!
  ): Payment!
}
```

The service should persist and enforce idempotency keys, ideally with a database uniqueness constraint and transaction-aware processing.

A field named `idempotencyKey` alone does not guarantee idempotency.

# 🗁 Understanding Schema Evolution Pattern

GraphQL APIs evolve over time.

Changes should preserve compatibility whenever possible.

A safe schema evolution strategy includes:

* Adding new optional fields.
* Adding new queries and mutations.
* Introducing new enum values carefully.
* Deprecating old fields before removal.
* Avoiding unnecessary breaking changes.
* Communicating changes to API consumers.

Example:

```graphql
type User {
  id: ID!
  name: String!

  username: String!
    @deprecated(reason: "Use displayName instead.")

  displayName: String!
}
```

The old field remains available while clients migrate.

Schema changes should be reviewed and tested before deployment.

# 🗁 Understanding GraphQL Directives

Directives provide metadata or behavior associated with schema elements.

GraphQL includes built-in directives such as:

* `@skip`.
* `@include`.
* `@deprecated`.
* `@specifiedBy`.

Example:

```graphql
query UserProfile($includeEmail: Boolean!) {
  user {
    id
    name
    email @include(if: $includeEmail)
  }
}
```

The `@include` directive controls whether a field is included in the response.

Custom directives can also be used for schema-level behavior, but they should not replace a well-structured authorization or application service layer.

# 🗁 Understanding Federation and Distributed GraphQL

GraphQL Federation allows multiple services to contribute to a larger GraphQL API.

For example:

```text
          GraphQL Gateway
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Users     Products   Orders
     Service   Service    Service
```

Each service owns part of the domain schema.

A gateway or router composes the schemas and coordinates requests.

Federation can be useful when multiple teams independently own domain services.

However, it introduces operational complexity, including:

* Distributed schema composition.
* Network communication.
* Cross-service authorization.
* Failure handling.
* Observability.
* Deployment coordination.

Do not introduce federation merely because an application uses GraphQL. A modular monolith is often simpler for a single team or early-stage product.

# 🗁 Understanding GraphQL Observability

Observability helps developers understand how GraphQL operations behave in production.

Useful measurements include:

* Request count.
* Resolver execution time.
* Database query duration.
* Error rate.
* Query complexity.
* Cache hit rate.
* DataLoader batch size.
* External API latency.
* Subscription connection count.

A GraphQL operation may contain many resolver executions, so monitoring only HTTP request duration can hide expensive individual fields.

Use structured logging and distributed tracing to understand execution across application services.

Avoid logging access tokens, passwords, personal secrets, or complete sensitive GraphQL variables.

# 🗁 Understanding GraphQL Testing Strategy

A reliable GraphQL application should have multiple testing levels.

| Test Type | Purpose |
| --- | --- |
| Unit tests | Verify services and resolver logic |
| Integration tests | Verify resolver and database integration |
| GraphQL operation tests | Verify schema and operation execution |
| End-to-end tests | Verify complete client-facing behavior |
| Performance tests | Measure query and resolver performance |
| Security tests | Verify authentication and authorization |

Example GraphQL operation test:

```typescript
const response = await request(app.getHttpServer())
  .post('/graphql')
  .send({
    query: `
      query {
        users {
          id
          name
        }
      }
    `,
  })
  .expect(200);

expect(response.body.errors).toBeUndefined();

expect(
  response.body.data.users,
).toBeDefined();
```

This verifies the actual GraphQL endpoint rather than testing only the resolver method.

# 🗁 Understanding Production GraphQL Architecture

A production-ready NestJS GraphQL architecture can combine the patterns discussed above.

```text
                GraphQL Client
                       |
                       v
                 GraphQL API
                       |
              Authentication
                       |
                Authorization
                       |
                       v
                   Resolvers
                       |
             +---------+---------+
             |                   |
             v                   v
        DataLoaders          Services
                                 |
                         +-------+-------+
                         |       |       |
                         v       v       v
                    Repository  Cache  External APIs
                         |
                         v
                      Database
```

Supporting infrastructure:

* Input validation.
* Query complexity analysis.
* Pagination.
* Error formatting.
* Structured logging.
* Distributed tracing.
* Rate limiting.
* Automated testing.
* Schema change management.

This architecture separates API concerns from application and infrastructure concerns.

# 🗁 GraphQL Best Practices

* Organize resolvers by feature.
* Keep resolver methods thin.
* Put business logic in services.
* Use repositories when they provide useful persistence abstraction.
* Use DataLoader for batched relationship loading.
* Prefer cursor pagination for large or frequently changing collections.
* Validate pagination, filtering, and sorting arguments.
* Restrict sortable and filterable fields.
* Protect root operations and nested fields.
* Use transactions for related database operations.
* Implement idempotency for retry-sensitive mutations.
* Cache carefully and define invalidation rules.
* Apply query depth and complexity controls.
* Avoid exposing internal errors.
* Deprecate fields before removing them.
* Monitor resolver performance.
* Test actual GraphQL operations.
* Introduce federation only when domain ownership justifies its complexity.

# 🗁 Common GraphQL Architecture Mistakes

**Putting business logic in resolvers**

This creates tightly coupled and difficult-to-test application code.

**Ignoring the N+1 problem**

Nested fields can generate excessive database queries.

**Allowing unrestricted pagination**

Large list requests can consume excessive memory and database resources.

**Using arbitrary filtering and sorting**

Unrestricted query construction can create performance and security problems.

**Treating authentication as authorization**

A logged-in user is not automatically allowed to access every resource.

**Caching without invalidation**

Mutations can leave stale data in caches.

**Ignoring query complexity**

Valid GraphQL operations can still be computationally expensive.

**Returning inconsistent mutation results**

Clients become harder to implement when operation responses follow different conventions without a clear reason.

**Introducing microservices too early**

Distributed GraphQL architecture increases operational complexity.

# 🗁 Key Takeaways

* Feature-based architecture keeps GraphQL functionality organized.
* Thin resolvers delegate business logic to services.
* Repository abstractions separate persistence concerns.
* DataLoader reduces N+1 queries.
* Pagination controls collection size.
* Filtering and sorting should use explicit supported fields.
* Authentication and authorization solve different problems.
* Mutation payloads provide structured operation results.
* Transactions protect related database operations.
* Idempotency prevents duplicate effects during retries.
* Query complexity controls expensive operations.
* Caching improves performance but requires invalidation.
* Schema deprecation supports backward-compatible evolution.
* Federation supports distributed schema ownership.
* Observability and testing are essential for production GraphQL APIs.

# 🗁 Practice Exercises

* Organize a NestJS GraphQL application into feature modules.
* Refactor a resolver so business logic belongs to a service.
* Introduce a repository abstraction for user persistence.
* Implement a request-scoped DataLoader for user posts.
* Add offset-based pagination to a list query.
* Implement cursor-based pagination with connection and edge types.
* Add filtering and sorting to product queries.
* Restrict supported sorting fields.
* Implement authentication and role-based authorization.
* Protect a nested field using an authorization policy.
* Create a structured mutation payload.
* Implement a database transaction for order creation.
* Add idempotency handling to a payment mutation.
* Configure query depth and complexity limits.
* Implement cache invalidation after an update mutation.
* Deprecate an old GraphQL field.
* Add structured logging and resolver performance measurements.
* Write integration tests for queries and mutations.
* Design a modular GraphQL architecture for an e-commerce application.

The objective is to design GraphQL APIs that remain maintainable, secure, efficient, and scalable as application complexity increases.
