# GraphQL Resolvers

GraphQL resolvers are functions responsible for providing the data requested by GraphQL operations.

When a client sends a query, mutation, or subscription, the GraphQL execution engine uses resolvers to retrieve, modify, or deliver the requested data.

Resolvers connect the GraphQL schema to application logic and data sources such as:

* Databases.
* REST APIs.
* Microservices.
* Caches.
* External services.
* In-memory data structures.

For example, consider this schema:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
}

type Query {
  user(id: ID!): User
}
```

A resolver for the `user` field might retrieve a user from a database:

```javascript
const resolvers = {
  Query: {
    user: async (_, { id }, { services }) => {
      return services.userService.findById(id);
    },
  },
};
```

The resolver receives the requested ID, calls the application service, and returns the resulting user.

# 🗁 How Resolvers Work

GraphQL execution follows the structure of the client's operation.

Consider this query:

```graphql
query {
  user(id: "user-101") {
    id
    name
    posts {
      id
      title
    }
  }
}
```

The execution engine resolves the requested fields:

```text
Query
  |
  v
user(id)
  |
  v
User
  |
  +----> id
  |
  +----> name
  |
  +----> posts
             |
             +----> id
             |
             +----> title
```

Each selected field can have its own resolver.

The execution process generally works as follows:

* The GraphQL document is parsed.
* The operation is validated against the schema.
* The selected operation is executed.
* Resolvers are invoked for requested fields.
* Resolver results are used to resolve nested fields.
* The execution engine constructs the response.
* The response is returned to the client.

A resolver does not need to construct the entire response manually. The GraphQL execution engine handles field execution and response assembly.

# 🗁 Resolver Function Signature

A typical GraphQL resolver receives four arguments:

```javascript
(parent, args, context, info) => {
  // Resolver logic
}
```

These arguments have distinct responsibilities.

| Argument | Purpose |
| --- | --- |
| `parent` | Result returned by the parent resolver |
| `args` | Arguments supplied to the field |
| `context` | Shared information for the current operation |
| `info` | GraphQL execution metadata |

Example:

```javascript
const resolvers = {
  Query: {
    user: (parent, args, context, info) => {
      console.log(parent);
      console.log(args);
      console.log(context);
      console.log(info);

      return null;
    },
  },
};
```

You do not need to use all four arguments in every resolver.

JavaScript applications commonly use `_` for an intentionally unused parameter:

```javascript
const resolvers = {
  Query: {
    user: async (_, { id }, { services }) => {
      return services.userService.findById(id);
    },
  },
};
```

# 🗁 Parent Argument

The `parent` argument contains the result returned by the resolver of the parent field.

It is also commonly called `root` in GraphQL documentation and implementations.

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

type Query {
  user(id: ID!): User
}
```

Suppose the root resolver returns:

```javascript
const resolvers = {
  Query: {
    user: () => ({
      id: "user-101",
      name: "Alice",
    }),
  },
};
```

The nested `User.posts` resolver receives that returned object as its parent:

```javascript
const resolvers = {
  Query: {
    user: () => ({
      id: "user-101",
      name: "Alice",
    }),
  },

  User: {
    posts: async (parent, _, { services }) => {
      return services.postService.findByUserId(parent.id);
    },
  },
};
```

Here, `parent.id` identifies the user whose posts are requested.

The parent argument allows nested resolvers to work with the result of their parent field without requiring the client to send the same identifier repeatedly.

# 🗁 Arguments

The `args` argument contains the values supplied to a field in the GraphQL operation.

Schema:

```graphql
type Query {
  user(id: ID!): User
}
```

Client query:

```graphql
query {
  user(id: "user-101") {
    id
    name
  }
}
```

Resolver:

```javascript
const resolvers = {
  Query: {
    user: async (_, args, { services }) => {
      return services.userService.findById(args.id);
    },
  },
};
```

You can destructure arguments for cleaner code:

```javascript
const resolvers = {
  Query: {
    user: async (_, { id }, { services }) => {
      return services.userService.findById(id);
    },
  },
};
```

Arguments can also contain filters, pagination settings, sorting options, and input objects.

```graphql
type Query {
  products(
    category: String
    minPrice: Float
    maxPrice: Float
  ): [Product!]!
}
```

Resolver:

```javascript
const resolvers = {
  Query: {
    products: async (_, args, { services }) => {
      return services.productService.findAll(args);
    },
  },
};
```

GraphQL validates argument names and types against the schema before normal resolver execution.

# 🗁 Context Argument

The `context` argument provides shared information to resolvers during an operation.

It commonly contains:

* Authenticated user information.
* Database connections or repositories.
* Application services.
* DataLoader instances.
* Request metadata.
* Authorization utilities.

Example context creation:

```javascript
async function createContext({ req }) {
  const user = await authenticateRequest(req);

  return {
    user,
    services: {
      userService,
      productService,
      orderService,
    },
  };
}
```

A resolver can access this information:

```javascript
const resolvers = {
  Query: {
    me: async (_, __, { user }) => {
      if (!user) {
        throw new Error("Authentication required");
      }

      return user;
    },
  },
};
```

Context is especially useful because many resolvers need access to the same request-level dependencies.

Create context with appropriate request scoping. Avoid placing mutable request-specific data in shared global state.

# 🗁 Info Argument

The `info` argument contains metadata about the current GraphQL field execution.

It is based on the GraphQL execution information structure and can provide access to:

* Field name.
* Field nodes.
* Parent type.
* Return type.
* Current schema.
* Path within the response.
* Variable values.
* Fragment information.
* Operation information.

Example:

```javascript
const resolvers = {
  Query: {
    user: (_, args, context, info) => {
      console.log(info.fieldName);
      console.log(info.parentType.name);
      console.log(info.returnType.toString());

      return null;
    },
  },
};
```

The `info` argument is useful for advanced cases such as:

* Query complexity analysis.
* Instrumentation.
* Field-level logging.
* Advanced selection analysis.
* Resolver execution diagnostics.

Avoid depending on manually interpreting the entire selection tree for ordinary data retrieval. GraphQL execution already handles nested field selection.

# 🗁 Root Resolvers

Root resolvers handle fields defined on the root operation types.

The main root types are:

* `Query`.
* `Mutation`.
* `Subscription`.

Example schema:

```graphql
type Query {
  user(id: ID!): User
}

type Mutation {
  createUser(input: CreateUserInput!): User!
}

type Subscription {
  userCreated: User!
}
```

Resolver structure:

```javascript
const resolvers = {
  Query: {
    user: async () => {
      // Retrieve user
    },
  },

  Mutation: {
    createUser: async () => {
      // Create user
    },
  },

  Subscription: {
    userCreated: {
      subscribe: async () => {
        // Return an event source
      },
    },
  },
};
```

Each root operation type has its own resolver map.

# 🗁 Field Resolvers

A field resolver provides the value for a particular field on an object type.

Consider:

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post!]!
}
```

The `User` type has four fields, and each can have a resolver.

```javascript
const resolvers = {
  User: {
    id: (parent) => parent.id,

    name: (parent) => parent.name,

    email: (parent) => parent.email,

    posts: async (parent, _, { services }) => {
      return services.postService.findByUserId(parent.id);
    },
  },
};
```

You do not always need to define a resolver for every field.

GraphQL implementations commonly provide a default field resolver.

The default resolver typically looks for a matching property on the parent object. If the property is a function, it invokes that function with the appropriate arguments and resolver context.

For example:

```javascript
const user = {
  id: "user-101",
  name: "Alice",
  email: "alice@example.com",
};
```

If no custom resolver exists for `User.name`, the default resolver can read:

```javascript
user.name;
```

This reduces unnecessary resolver code when returned objects already contain the requested data.

# 🗁 Nested Resolvers

Nested resolvers retrieve related data through object relationships.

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
  author: User!
}

type Query {
  users: [User!]!
}
```

Resolver implementation:

```javascript
const resolvers = {
  Query: {
    users: async (_, __, { services }) => {
      return services.userService.findAll();
    },
  },

  User: {
    posts: async (parent, _, { services }) => {
      return services.postService.findByAuthorId(parent.id);
    },
  },

  Post: {
    author: async (parent, _, { services }) => {
      return services.userService.findById(parent.authorId);
    },
  },
};
```

A client can request related data in a single GraphQL operation:

```graphql
query {
  users {
    id
    name
    posts {
      id
      title
      author {
        id
        name
      }
    }
  }
}
```

The execution engine invokes the relevant field resolvers as it traverses the requested fields.

# 🗁 Asynchronous Resolvers

Resolvers can return synchronous values, Promises, or other supported asynchronous results.

Database access and external API requests are usually asynchronous.

Example:

```javascript
const resolvers = {
  Query: {
    products: async (_, __, { services }) => {
      return services.productService.findAll();
    },
  },
};
```

The GraphQL execution engine waits for the returned Promise before completing that field's result.

A resolver can also return a Promise without using `async`:

```javascript
const resolvers = {
  Query: {
    products: (_, __, { services }) => {
      return services.productService.findAll();
    },
  },
};
```

Use `async/await` when it makes control flow and error handling easier to understand.

# 🗁 Resolver Execution Order

Resolver execution depends on the operation type and the relationship between selected fields.

**Query execution**

Sibling fields in a query may execute in parallel.

Example:

```graphql
query {
  users {
    id
  }

  products {
    id
  }
}
```

The GraphQL execution engine does not guarantee that the `users` resolver finishes before the `products` resolver starts.

**Mutation execution**

Top-level mutation fields execute serially, in the order specified by the operation.

```graphql
mutation {
  createUser(input: {
    name: "Alice"
    email: "alice@example.com"
  }) {
    id
  }

  createProduct(input: {
    name: "Keyboard"
    price: 89.99
  }) {
    id
  }
}
```

The second root mutation field begins execution after the first root mutation field completes.

**Nested field execution**

Nested fields are resolved after their parent result becomes available.

Their execution may involve parallel resolution of sibling fields.

These execution rules are important when designing data dependencies and managing side effects.

# 🗁 Resolver Composition

Resolver composition means combining reusable functions or behaviors around resolver execution.

Common uses include:

* Authentication.
* Authorization.
* Validation.
* Logging.
* Performance monitoring.
* Error handling.
* Caching.

A simple wrapper can enforce authentication:

```javascript
function authenticated(resolver) {
  return async (parent, args, context, info) => {
    if (!context.user) {
      throw new Error("Authentication required");
    }

    return resolver(parent, args, context, info);
  };
}
```

Apply it to a resolver:

```javascript
const resolvers = {
  Query: {
    me: authenticated(async (_, __, { user }) => {
      return user;
    }),
  },
};
```

Reusable wrappers reduce duplication, but they should remain predictable and easy to test.

# 🗁 Resolver Authorization

Authorization can be implemented at different layers.

Common approaches include:

* Resolver-level checks.
* Reusable authorization wrappers.
* Service-level authorization.
* Policy-based access control.
* Schema directives supported by the server.

Example:

```javascript
const resolvers = {
  Query: {
    user: async (_, { id }, { user, services }) => {
      if (!user) {
        throw new Error("Authentication required");
      }

      const targetUser = await services.userService.findById(id);

      if (!targetUser) {
        return null;
      }

      const isOwner = user.id === targetUser.id;
      const isAdmin = user.role === "ADMIN";

      if (!isOwner && !isAdmin) {
        throw new Error("Not authorized");
      }

      return targetUser;
    },
  },
};
```

Authorization should be enforced consistently across every relevant entry point.

Do not assume that protecting a parent field automatically protects every related resource. Nested fields may expose data through other paths in the schema.

# 🗁 Resolver Error Handling

Resolvers can fail because of:

* Invalid business operations.
* Missing records.
* Database failures.
* External service errors.
* Authentication failures.
* Authorization failures.

A resolver can throw an error:

```javascript
const resolvers = {
  Query: {
    user: async (_, { id }, { services }) => {
      const user = await services.userService.findById(id);

      if (!user) {
        throw new Error("User not found");
      }

      return user;
    },
  },
};
```

GraphQL captures resolver errors and includes them in the operation response.

A response may contain both `data` and `errors`, depending on the failure and schema nullability.

For production applications:

* Use consistent application error classes.
* Distinguish expected domain errors from unexpected failures.
* Avoid leaking internal details.
* Log errors with useful request context.
* Define predictable nullability in the schema.
* Return structured domain errors where appropriate.

A resolver should not silently swallow unexpected exceptions.

# 🗁 Resolver Performance

Resolver performance has a major impact on GraphQL application performance.

A query that looks small can cause many database operations if nested resolvers are not designed carefully.

Consider:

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

A naive implementation might:

* Query all users once.
* Query posts separately for every user.

If there are 100 users, this can result in 101 database queries.

This is an example of the N+1 query problem.

Other performance concerns include:

* Repeated database queries.
* Expensive external API calls.
* Large nested responses.
* Unbounded list fields.
* Missing database indexes.
* Excessive resolver computation.

Use batching, caching, pagination, query complexity controls, and appropriate database access patterns to keep execution efficient.

# 🗁 The N+1 Query Problem

The N+1 problem occurs when resolving a collection causes one initial query followed by one additional query for every item.

Example:

```javascript
const resolvers = {
  Query: {
    users: () => userRepository.findAll(),
  },

  User: {
    posts: (parent) => {
      return postRepository.findByAuthorId(parent.id);
    },
  },
};
```

If the query returns 100 users, the application may execute:

```text
1 query: Retrieve all users
1 query: Retrieve posts for user 1
1 query: Retrieve posts for user 2
1 query: Retrieve posts for user 3
...
1 query: Retrieve posts for user 100
```

Total: 101 database queries.

This can become expensive as the number of returned records increases.

# 🗁 DataLoader

DataLoader is a utility commonly used with GraphQL to batch and cache data-loading requests.

Instead of executing a separate database query for every user, a DataLoader collects identifiers and retrieves related records together.

Install the package:

```bash
npm install dataloader
```

Create a loader:

```javascript
import DataLoader from "dataloader";

function createPostLoader(postRepository) {
  return new DataLoader(async (userIds) => {
    const posts = await postRepository.findByAuthorIds(userIds);

    const postsByUser = new Map();

    for (const post of posts) {
      const userPosts = postsByUser.get(post.authorId) ?? [];

      userPosts.push(post);

      postsByUser.set(post.authorId, userPosts);
    }

    return userIds.map((userId) => {
      return postsByUser.get(userId) ?? [];
    });
  });
}
```

Add the loader to the GraphQL context:

```javascript
async function createContext() {
  return {
    loaders: {
      postsByUser: createPostLoader(postRepository),
    },
  };
}
```

Use it in the field resolver:

```javascript
const resolvers = {
  User: {
    posts: (parent, _, { loaders }) => {
      return loaders.postsByUser.load(parent.id);
    },
  },
};
```

DataLoader batches loads occurring within its scheduling window and returns results in the same order as the requested keys.

The batch function must therefore return one result for each input key in the correct order.

**Important DataLoader practices:**

* Create loaders per request in most application designs.
* Avoid sharing user-specific cached values across unrelated requests.
* Return results in the same order as requested keys.
* Handle missing records consistently.
* Use appropriate batch sizes.
* Understand the loader's cache behavior.

DataLoader is not a replacement for database indexing or efficient query design.

# 🗁 Resolver Caching

Caching can reduce repeated resolver work and expensive data access.

Possible caching locations include:

* DataLoader request-level caching.
* Application service caching.
* Redis or another distributed cache.
* HTTP caching for suitable operations.

Example service-level cache:

```javascript
async function findProductById(id) {
  const cached = await cache.get(`product:${id}`);

  if (cached) {
    return JSON.parse(cached);
  }

  const product = await productRepository.findById(id);

  if (product) {
    await cache.set(
      `product:${id}`,
      JSON.stringify(product),
      { EX: 300 }
    );
  }

  return product;
}
```

Caching requires a clear invalidation strategy.

When a mutation updates a product, related cached values may need to be invalidated or refreshed.

Be especially careful with user-specific and permission-sensitive data.

# 🗁 Resolver Testing

Resolvers should be tested at multiple levels.

**Unit testing**

Test individual resolver functions with mocked services and context.

Example:

```javascript
import { describe, expect, it, vi } from "vitest";

describe("Query.user", () => {
  it("returns a user by ID", async () => {
    const expectedUser = {
      id: "user-101",
      name: "Alice",
    };

    const context = {
      services: {
        userService: {
          findById: vi.fn().mockResolvedValue(expectedUser),
        },
      },
    };

    const result = await resolvers.Query.user(
      null,
      { id: "user-101" },
      context
    );

    expect(result).toEqual(expectedUser);

    expect(
      context.services.userService.findById
    ).toHaveBeenCalledWith("user-101");
  });
});
```

**Integration testing**

Verify resolvers together with real or test database infrastructure.

**GraphQL operation testing**

Execute complete GraphQL documents and verify:

* Returned data.
* Error responses.
* Nested resolver behavior.
* Authentication.
* Authorization.
* Null propagation.

**Performance testing**

Measure database query counts, execution latency, and behavior under larger result sets.

# 🗁 Resolver Architecture Best Practices

A maintainable resolver architecture separates GraphQL execution from application business logic.

Recommended structure:

```text
src/
├── graphql/
│   ├── schema/
│   │   ├── user.graphql
│   │   └── product.graphql
│   └── resolvers/
│       ├── user.resolver.js
│       ├── product.resolver.js
│       └── index.js
│
├── services/
│   ├── user.service.js
│   └── product.service.js
│
├── repositories/
│   ├── user.repository.js
│   └── product.repository.js
│
├── loaders/
│   └── user-posts.loader.js
│
└── graphql-context.js
```

Responsibilities:

| Layer | Responsibility |
| --- | --- |
| Schema | Define GraphQL types and operations |
| Resolver | Connect GraphQL fields to application logic |
| Service | Implement business rules |
| Repository | Handle data persistence and retrieval |
| DataLoader | Batch and cache related data access |
| Context | Provide request-scoped dependencies |

Best practices:

* Keep resolvers focused and small.
* Use services for reusable business logic.
* Use repositories to isolate database access.
* Use context for shared request-level dependencies.
* Use DataLoader to address N+1 queries.
* Validate inputs at application boundaries.
* Enforce authorization consistently.
* Handle asynchronous errors correctly.
* Avoid unnecessary resolver definitions when default resolution is sufficient.
* Avoid global mutable request state.
* Monitor resolver execution time.
* Test resolvers independently and through complete GraphQL operations.

# 🗁 Practical Exercises

**Exercise: Create a user resolver**

Define a `user(id: ID!)` query and implement a resolver that retrieves a user from a service.

**Exercise: Add nested resolvers**

Create a `User.posts` resolver that retrieves posts belonging to a user.

**Exercise: Use resolver context**

Add an authenticated user and application services to the GraphQL context.

**Exercise: Implement authorization**

Prevent users from accessing another user's private information unless they have administrator privileges.

**Exercise: Add DataLoader**

Implement a loader that retrieves posts for multiple users in a single batch.

Compare database query counts before and after batching.

**Exercise: Implement error handling**

Handle missing records, invalid operations, and database failures with consistent error behavior.

**Exercise: Test resolver execution**

Write unit and integration tests for root resolvers and nested field resolvers.

# 🗁 Key Takeaways

* Resolvers connect GraphQL schema fields to application data and logic.
* Every resolver receives `parent`, `args`, `context`, and `info`.
* The parent argument provides the result returned by the parent field.
* Arguments contain values supplied by the client.
* Context provides shared request-level information and dependencies.
* Info contains GraphQL execution metadata.
* Root resolvers handle queries, mutations, and subscriptions.
* Field resolvers handle individual object fields.
* Default field resolution can eliminate unnecessary resolver functions.
* Nested resolvers support related data access.
* Query sibling fields may execute in parallel, while top-level mutation fields execute serially.
* The N+1 problem can cause excessive database queries.
* DataLoader provides batching and request-level caching.
* Good resolver architecture separates GraphQL concerns from business logic and persistence.
