# Database Patterns

Database patterns are reusable architectural approaches and techniques for designing, accessing, managing, and maintaining data in an application.

They help developers solve recurring problems involving:

* Data persistence.
* Database access.
* Transaction management.
* Data consistency.
* Query performance.
* Data modeling.
* Concurrency.
* Scalability.
* Data synchronization.

A database pattern describes a way to organize database-related responsibilities rather than a specific database technology.

For example, the Repository Pattern separates application logic from persistence, while the Unit of Work Pattern coordinates multiple database changes within a transaction.

# 🗁 Why Database Patterns Matter

As applications grow, database operations become more complicated.

A simple application might initially need only basic CRUD operations:

```text
Create
Read
Update
Delete
```

A production application may also need:

* Complex transactions.
* Concurrent updates.
* Data caching.
* Read and write optimization.
* Audit history.
* Data synchronization.
* Multiple database connections.
* Background processing.
* Distributed consistency.

Database patterns provide established approaches for handling these requirements.

They improve:

* Maintainability.
* Testability.
* Data consistency.
* Performance.
* Separation of concerns.
* Scalability.
* Reliability.

# 🗁 Common Database Patterns

Some important database-related patterns include:

| Pattern | Main Purpose |
| --- | --- |
| Repository | Abstract data persistence |
| Unit of Work | Coordinate transactional changes |
| Data Mapper | Separate domain objects from database records |
| Active Record | Combine data and persistence behavior |
| Identity Map | Reuse one object per database identity within a context |
| Data Transfer Object | Transfer data between application boundaries |
| Specification | Encapsulate reusable query criteria |
| Query Object | Represent complex queries as objects |
| CQRS | Separate command and query responsibilities |
| Database per Service | Give services independent data ownership |
| Transactional Outbox | Reliably publish events after database changes |
| Saga | Coordinate distributed business transactions |

These patterns can be combined when their responsibilities complement each other.

# 🗁 Data Mapper Pattern

The Data Mapper Pattern separates domain objects from database records.

Instead of allowing domain objects to know how to persist themselves, a mapper or persistence layer translates between the two representations.

Architecture:

```text
Domain Entity
     |
     v
  Data Mapper
     |
     v
Database Record
     |
     v
  Database
```

This is useful when the application's domain model differs from its database schema.

Example domain model:

```typescript
export class User {
  constructor(
    public readonly id: number,
    public name: string,
    public email: string
  ) {}

  changeEmail(email: string) {
    if (!email.includes("@")) {
      throw new Error("Invalid email");
    }

    this.email = email;
  }
}
```

The domain entity contains business behavior without depending on an ORM.

Example database record:

```typescript
interface UserRecord {
  id: number;
  full_name: string;
  email_address: string;
}
```

The database uses different field names.

A mapper translates between the representations:

```typescript
import { User } from "./user.js";

interface UserRecord {
  id: number;
  full_name: string;
  email_address: string;
}

export class UserMapper {
  static toDomain(record: UserRecord): User {
    return new User(
      record.id,
      record.full_name,
      record.email_address
    );
  }

  static toPersistence(user: User): UserRecord {
    return {
      id: user.id,
      full_name: user.name,
      email_address: user.email,
    };
  }
}
```

The mapper prevents database naming conventions from leaking into the domain model.

**When to use it:**

* Rich domain models.
* Complex database schemas.
* Legacy database integration.
* Applications using Domain-Driven Design.
* Applications that need independent domain and persistence models.

# 🗁 Active Record Pattern

The Active Record Pattern combines data and persistence behavior in the same object.

An Active Record object generally represents one database record and provides methods for retrieving, inserting, updating, and deleting records.

Example:

```typescript
class User {
  constructor(
    public id: number,
    public name: string,
    public email: string
  ) {}

  static async findById(id: number) {
    // Retrieve a user from the database.
  }

  async save() {
    // Insert or update the database record.
  }

  async delete() {
    // Delete the database record.
  }
}
```

Usage:

```typescript
const user = await User.findById(1);

if (user) {
  user.name = "Updated Name";

  await user.save();
}
```

The object knows how to persist itself.

Popular frameworks and libraries have Active Record-style implementations.

Examples include:

* Ruby on Rails Active Record.
* Laravel Eloquent.

**Advantages:**

* Simple CRUD operations.
* Less boilerplate.
* Convenient for straightforward domain models.
* Easy to understand for small applications.

**Disadvantages:**

* Domain objects become coupled to persistence.
* Complex business logic can make models difficult to maintain.
* Unit testing may require database-related abstractions.
* Database-specific behavior can spread through the application.

# 🗁 Active Record vs Data Mapper

Both patterns provide ways to work with database-backed objects, but their responsibilities differ.

| Active Record | Data Mapper |
| --- | --- |
| Object contains persistence behavior | Persistence handled externally |
| Domain object knows about storage | Domain object is independent of storage |
| Usually simpler for CRUD | More flexible for complex domains |
| Persistence and domain concerns are combined | Persistence and domain concerns are separated |
| Common in Active Record ORMs | Common in Data Mapper ORMs |

Examples:

| Technology | General Approach |
| --- | --- |
| Laravel Eloquent | Active Record |
| Ruby on Rails Active Record | Active Record |
| TypeORM | Data Mapper and Active Record support |
| MikroORM | Data Mapper |
| Prisma | Generated client and data-access approach |

The right approach depends on application complexity and architectural requirements.

# 🗁 Unit of Work Pattern

The Unit of Work Pattern tracks changes made during a business operation and coordinates their persistence within a transaction.

It helps ensure that multiple related changes are committed together.

Consider an e-commerce order:

```text
Create Order
     |
     v
Create Order Items
     |
     v
Decrease Inventory
     |
     v
Create Payment Record
     |
     v
Commit Transaction
```

If one operation fails, the transaction can roll back all database changes.

Example using Prisma:

```typescript
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({
    data: {
      userId: 1,
      total: 150,
    },
  });

  await tx.orderItem.create({
    data: {
      orderId: order.id,
      productId: 10,
      quantity: 2,
    },
  });

  await tx.inventory.update({
    where: {
      productId: 10,
    },
    data: {
      quantity: {
        decrement: 2,
      },
    },
  });
});
```

The Prisma transaction client ensures all operations participate in the same transaction.

The example assumes that sufficient inventory has already been verified or is enforced through an appropriate database condition.

**Important:** A database transaction provides atomicity for operations inside that transaction. It does not automatically coordinate external services, emails, payment gateways, or message brokers.

# 🗁 Identity Map Pattern

The Identity Map Pattern ensures that the same database entity is represented by one object instance within a particular persistence context.

Without an identity map:

```typescript
const first = await findUserById(1);
const second = await findUserById(1);

console.log(first === second);
// false
```

Both queries may return separate object instances representing the same database row.

With an identity map:

```typescript
const identityMap = new Map<number, User>();

async function findUserById(id: number) {
  const cached = identityMap.get(id);

  if (cached) {
    return cached;
  }

  const user = await loadUserFromDatabase(id);

  if (user) {
    identityMap.set(id, user);
  }

  return user;
}
```

Now repeated lookups within the same context can return the same object instance.

Benefits include:

* Avoiding duplicate entity instances.
* Maintaining consistent in-memory entity state.
* Reducing repeated database queries in some workflows.
* Supporting change tracking.

Identity maps are commonly implemented internally by ORMs such as Doctrine and MikroORM.

**Important:** An identity map is generally scoped to a request, session, or unit of work. It should not be treated as a global cache.

# 🗁 Data Transfer Object Pattern

A Data Transfer Object (DTO) is an object used to transfer data between application boundaries.

DTOs help separate internal domain or persistence models from external API representations.

Consider a database user record:

```typescript
interface UserRecord {
  id: number;
  name: string;
  email: string;
  passwordHash: string;
  createdAt: Date;
  updatedAt: Date;
}
```

Returning the entire record from an API could expose information that should remain internal.

Define a response DTO:

```typescript
export interface UserResponseDto {
  id: number;
  name: string;
  email: string;
}
```

Map the database result:

```typescript
function toUserResponse(
  user: UserRecord
): UserResponseDto {
  return {
    id: user.id,
    name: user.name,
    email: user.email,
  };
}
```

API response:

```json
{
  "id": 1,
  "name": "Muhammad",
  "email": "muhammad@example.com"
}
```

DTOs are useful for:

* API request and response contracts.
* Service-to-service communication.
* Message payloads.
* Preventing accidental exposure of internal fields.
* Separating database schemas from public interfaces.

DTOs should not automatically become replacements for domain entities.

# 🗁 Specification Pattern

The Specification Pattern encapsulates business or query criteria into reusable objects.

It is useful when an application has complex filtering rules that need to be composed or reused.

Example:

```typescript
interface UserFilter {
  active?: boolean;
  role?: string;
  createdAfter?: Date;
}
```

A simple repository can accept the filter:

```typescript
interface UserRepository {
  findBySpecification(
    filter: UserFilter
  ): Promise<User[]>;
}
```

Implementation:

```typescript
async findBySpecification(
  filter: UserFilter
): Promise<User[]> {
  const where: Record<string, unknown> = {};

  if (filter.active !== undefined) {
    where.active = filter.active;
  }

  if (filter.role) {
    where.role = filter.role;
  }

  if (filter.createdAfter) {
    where.createdAt = {
      gte: filter.createdAfter,
    };
  }

  return this.prisma.user.findMany({
    where,
  });
}
```

This example demonstrates reusable filtering criteria. A full Specification implementation can represent predicates with operations such as `and`, `or`, and `not`, and can translate them into database queries.

Use this pattern when query criteria become complex and reusable.

For simple filters, an ordinary query parameter object is often sufficient.

# 🗁 Query Object Pattern

The Query Object Pattern represents a database query as a structured object.

Instead of passing many independent parameters, the application passes a single query description.

Example:

```typescript
export interface UserQuery {
  search?: string;
  role?: string;
  active?: boolean;
  page?: number;
  limit?: number;
  sortBy?: "name" | "createdAt";
  sortOrder?: "asc" | "desc";
}
```

Repository implementation:

```typescript
async findMany(query: UserQuery) {
  const page = Math.max(query.page ?? 1, 1);

  const limit = Math.min(
    Math.max(query.limit ?? 20, 1),
    100
  );

  const skip = (page - 1) * limit;

  return this.prisma.user.findMany({
    where: {
      ...(query.role && {
        role: query.role,
      }),

      ...(query.active !== undefined && {
        active: query.active,
      }),

      ...(query.search && {
        name: {
          contains: query.search,
          mode: "insensitive",
        },
      }),
    },

    orderBy: {
      [query.sortBy ?? "createdAt"]:
        query.sortOrder ?? "desc",
    },

    skip,
    take: limit,
  });
}
```

Query objects are useful for:

* Complex search functionality.
* Pagination.
* Filtering.
* Sorting.
* Reusable query definitions.
* Reporting interfaces.

Always validate and whitelist dynamic fields such as sorting columns before passing them into a query builder or ORM.

# 🗁 CQRS Pattern

CQRS stands for Command Query Responsibility Segregation.

It separates operations that change application state from operations that retrieve application data.

**Command**

Changes application state.

Examples:

* Create a user.
* Update an order.
* Cancel a subscription.
* Transfer money.

**Query**

Retrieves data without changing application state.

Examples:

* Get a user profile.
* List orders.
* Search products.
* Generate a report.

Architecture:

```text
                 Application
                      |
              +-------+-------+
              |               |
              v               v
          Commands          Queries
              |               |
              v               v
       Command Handler    Query Handler
              |               |
              v               v
       Write Database     Read Database
```

A simple CQRS implementation can use the same database for both commands and queries.

Example command:

```typescript
export class CreateUserHandler {
  constructor(
    private readonly users: UserRepository
  ) {}

  async execute(input: {
    name: string;
    email: string;
  }) {
    return this.users.create(input);
  }
}
```

Example query:

```typescript
export class GetUserHandler {
  constructor(
    private readonly users: UserRepository
  ) {}

  async execute(id: number) {
    return this.users.findById(id);
  }
}
```

The command and query responsibilities are separated even though they may share the same repository and database.

# 🗁 CQRS with Separate Read and Write Models

For more demanding systems, CQRS can use different read and write models.

```text
             Commands
                 |
                 v
          Command Handlers
                 |
                 v
          Write Database
                 |
                 v
          Event / Sync Layer
                 |
                 v
           Read Database
                 |
                 v
           Query Handlers
                 |
                 v
             Queries
```

The write model is optimized for enforcing business rules and updating state.

The read model is optimized for retrieving information.

For example, an e-commerce system might store normalized order data in the write database and maintain a denormalized reporting view for fast order-history queries.

This architecture introduces additional complexity:

* Data synchronization.
* Event processing.
* Eventual consistency.
* Duplicate message handling.
* Monitoring and recovery.

Do not introduce separate databases merely because an application has commands and queries.

Start with logical separation and introduce physical separation when scale or workload requirements justify it.

# 🗁 Database per Service Pattern

The Database per Service Pattern gives each microservice ownership of its own data storage.

Example:

```text
             API Gateway
                  |
       +----------+----------+
       |          |          |
       v          v          v
    User       Order      Payment
   Service    Service     Service
       |          |          |
       v          v          v
    User DB    Order DB   Payment DB
```

Each service controls its own database schema and persistence behavior.

Other services should not directly access its private database.

Instead, they communicate through APIs or messaging systems.

Benefits:

* Independent data ownership.
* Reduced coupling between services.
* Independent database technology choices.
* Independent deployment and scaling.
* Clear service boundaries.

Challenges:

* Distributed transactions.
* Data duplication.
* Eventual consistency.
* Cross-service reporting.
* Data synchronization.
* More operational complexity.

This pattern is especially important in microservice architecture.

# 🗁 Transactional Outbox Pattern

The Transactional Outbox Pattern solves a common reliability problem involving database transactions and message publishing.

Consider an order service that must:

* Save an order in its database.
* Publish an `OrderCreated` event to a message broker.

A naive implementation might do this:

```typescript
await prisma.order.create({
  data: orderData,
});

await messageBroker.publish("OrderCreated", {
  orderId: 123,
});
```

A failure can occur between the two operations.

For example:

* The order is saved.
* The application crashes before publishing the event.

The database contains the order, but other services never receive the event.

The reverse ordering is also problematic: a message might be published even though the database transaction later fails.

The Outbox Pattern addresses this by saving the business change and an event record in the same database transaction.

Architecture:

```text
       Database Transaction
                |
        +-------+-------+
        |               |
        v               v
    Save Order      Save Outbox Event
        |               |
        +-------+-------+
                |
                v
          Commit Transaction
                |
                v
          Outbox Publisher
                |
                v
           Message Broker
                |
                v
          Other Services
```

Example:

```typescript
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({
    data: {
      userId: 1,
      total: 150,
    },
  });

  await tx.outboxEvent.create({
    data: {
      eventType: "OrderCreated",
      payload: {
        orderId: order.id,
      },
    },
  });
});
```

A background publisher reads unpublished outbox records and publishes them to the message broker.

After successful publication, it marks the event as published.

Important implementation considerations:

* Use retries for temporary publishing failures.
* Prevent multiple workers from processing the same record incorrectly.
* Track publication status and attempt counts.
* Make consumers idempotent.
* Use unique event identifiers.
* Monitor old unpublished records.
* Design cleanup and retention policies.

The publisher can crash after publishing but before marking the record as published. Therefore, the same event may be published again.

The pattern normally provides reliable at-least-once publication rather than automatic exactly-once delivery.

Consumers must handle duplicates safely.

# 🗁 Saga Pattern

The Saga Pattern coordinates a business transaction across multiple independent services.

It is useful when a workflow spans multiple databases that cannot participate in one ordinary database transaction.

Consider an order workflow:

```text
Create Order
     |
     v
Reserve Inventory
     |
     v
Process Payment
     |
     v
Arrange Shipment
     |
     v
Confirm Order
```

Suppose payment fails after inventory has been reserved.

The system may need to release the reserved inventory and cancel the order.

These compensating operations are called compensating transactions.

Example:

```text
Reserve Inventory
       |
       v
Process Payment
       |
       +---- Success ----> Continue
       |
       +---- Failure ----> Release Inventory
                              |
                              v
                         Cancel Order
```

Two common Saga coordination styles are:

**Choreography**

Services publish and consume events independently.

Each service knows which event should trigger its next action.

**Orchestration**

A central orchestrator coordinates the workflow and tells each service what to do.

| Choreography | Orchestration |
| --- | --- |
| Event-driven coordination | Central workflow coordinator |
| Services react to events | Orchestrator directs participants |
| Less centralized control | Explicit workflow visibility |
| Complex flows can become difficult to trace | Orchestrator can become complex |

Sagas do not provide the same isolation guarantees as a single database transaction.

They require careful handling of retries, duplicate events, timeouts, compensation failures, and partial completion.

# 🗁 Optimistic Locking Pattern

Optimistic locking prevents lost updates by checking whether a record has changed since it was read.

It is useful when concurrent updates are possible but conflicts are relatively uncommon.

Consider a product with a version field:

```typescript
interface Product {
  id: number;
  name: string;
  price: number;
  version: number;
}
```

An application reads:

```text
Product ID: 10
Price: 100
Version: 4
```

Another application updates the product and increments its version:

```text
Product ID: 10
Price: 120
Version: 5
```

The first application attempts to update using the old version.

Its update should fail because the current version is no longer 4.

Example using Prisma:

```typescript
async function updateProductPrice(
  id: number,
  expectedVersion: number,
  price: number
) {
  const result = await prisma.product.updateMany({
    where: {
      id,
      version: expectedVersion,
    },

    data: {
      price,
      version: {
        increment: 1,
      },
    },
  });

  if (result.count === 0) {
    throw new Error(
      "Product was modified by another operation"
    );
  }
}
```

The update succeeds only if the record still has the expected version.

Optimistic locking is useful for:

* Product editing.
* User profile updates.
* Document management.
* Inventory administration.
* Concurrent business workflows.

For inventory deductions or other high-contention operations, conditional updates, database constraints, and suitable transaction isolation may also be necessary.

# 🗁 Pessimistic Locking Pattern

Pessimistic locking prevents conflicting operations by acquiring a database lock before modifying a record.

It is useful when concurrent conflicts are likely and the application needs to serialize access to specific data.

For example, a transaction might lock an inventory row:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 10
FOR UPDATE;

UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 10;

COMMIT;
```

`FOR UPDATE` locks the selected row for the transaction, preventing conflicting modifications from proceeding until the lock is released.

The exact behavior depends on the database engine and isolation level.

**Advantages:**

* Prevents certain concurrent modification conflicts.
* Useful for highly contended records.
* Makes serialized updates possible.

**Disadvantages:**

* Can reduce concurrency.
* May cause lock waits.
* Can lead to deadlocks.
* Requires careful transaction management.

Keep transactions short and acquire locks in a consistent order where possible.

# 🗁 Database Caching Patterns

Caching stores frequently accessed data in a faster storage layer to reduce database workload and response time.

Common patterns include:

**Cache-Aside**

The application checks the cache first. If the value is missing, it loads from the database and stores the result in the cache.

```text
Application
     |
     v
   Cache
     |
     +---- Hit ----> Return Data
     |
     +---- Miss ---> Database
                        |
                        v
                   Update Cache
                        |
                        v
                    Return Data
```

Example:

```typescript
async function getUser(id: number) {
  const key = `user:${id}`;

  const cached = await redis.get(key);

  if (cached) {
    return JSON.parse(cached);
  }

  const user = await prisma.user.findUnique({
    where: {
      id,
    },
  });

  if (user) {
    await redis.set(
      key,
      JSON.stringify(user),
      "EX",
      300
    );
  }

  return user;
}
```

**Write-Through**

The application writes data to the cache and database as part of the same logical operation through the caching layer.

**Write-Behind**

The application updates the cache first and persists the changes to the database asynchronously.

Write-behind requires additional reliability mechanisms because cached changes can be lost if persistence fails.

**Read-Through**

The caching layer loads missing data from the database automatically.

Each pattern has different consistency and reliability characteristics.

Cache invalidation and expiration are important parts of any caching design.

# 🗁 Database Normalization Pattern

Normalization organizes relational data to reduce unnecessary duplication and prevent data anomalies.

Consider an unnormalized order table:

| Order ID | Customer Name | Customer Email | Product |
| --- | --- | --- | --- |
| 1 | Alex | <alex@example.com> | Keyboard |
| 2 | Alex | <alex@example.com> | Mouse |
| 3 | Sam | <sam@example.com> | Monitor |

Customer information is repeated across multiple rows.

This can create update and deletion anomalies.

A normalized design separates customers, orders, and products.

```text
Customers
---------
id
name
email

Orders
------
id
customer_id

Products
--------
id
name

Order Items
-----------
id
order_id
product_id
quantity
```

The `customer_id`, `order_id`, and `product_id` columns establish relationships between the tables.

Important normalization levels include:

* First Normal Form (1NF).
* Second Normal Form (2NF).
* Third Normal Form (3NF).
* Boyce-Codd Normal Form (BCNF).

Normalization improves data integrity and reduces duplication.

However, heavily normalized schemas may require many joins.

Some systems intentionally denormalize selected data to improve read performance.

# 🗁 Database Denormalization Pattern

Denormalization introduces controlled duplication to optimize read operations.

For example, an order may store the customer's name at the time of purchase:

```text
Orders
------
id
customer_id
customer_name
total
```

The customer name is duplicated from the customer table.

Why?

An order receipt should usually preserve the name associated with the transaction even if the customer's profile changes later.

Denormalization can also reduce expensive joins and support reporting queries.

**Advantages:**

* Faster read queries in some workloads.
* Fewer joins.
* Better reporting performance.
* Useful for read-heavy systems.

**Disadvantages:**

* Duplicate data.
* More complicated updates.
* Potential inconsistencies.
* Additional synchronization requirements.

Denormalize intentionally, based on measured access patterns and business requirements.

# 🗁 Database Connection Pooling Pattern

Connection pooling reuses a managed collection of database connections instead of creating a new connection for every query.

Without pooling:

```text
Request 1 ---> New Connection
Request 2 ---> New Connection
Request 3 ---> New Connection
Request 4 ---> New Connection
```

Repeated connection creation can introduce unnecessary overhead and exhaust database resources.

With pooling:

```text
             Application
                  |
                  v
            Connection Pool
             /    |    \
            v     v     v
         Conn 1 Conn 2 Conn 3
            \     |     /
                  v
               Database
```

Example using `pg`:

```typescript
import pg from "pg";

const { Pool } = pg;

export const pool = new Pool({
  host: process.env.DB_HOST,
  port: Number(process.env.DB_PORT ?? 5432),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: 10,
  idleTimeoutMillis: 30_000,
  connectionTimeoutMillis: 5_000,
});
```

The pool reuses available connections.

Important considerations:

* Configure a sensible maximum connection count.
* Release checked-out clients.
* Monitor active and idle connections.
* Handle connection failures.
* Size pools according to application concurrency and database capacity.
* Account for multiple application instances.

A connection pool does not automatically make queries faster. Its main purpose is efficient connection management.

# 🗁 Database Partitioning Pattern

Partitioning divides a large logical table into smaller physical or logical sections.

A database can partition records based on:

* Range.
* List.
* Hash.
* Time.
* Other database-supported strategies.

For example, an event table may be partitioned by month:

```text
events
  |
  +-- events_2026_01
  +-- events_2026_02
  +-- events_2026_03
  +-- events_2026_04
```

Queries that target a specific month may scan only the relevant partitions when partition pruning applies.

Partitioning is useful for:

* Large tables.
* Time-series data.
* Log storage.
* Data retention.
* Maintenance operations.

Partitioning is not the same as sharding.

Partitioning usually divides data within one database system, while sharding distributes data across multiple database instances or nodes.

# 🗁 Database Sharding Pattern

Sharding distributes data across multiple database instances.

Each shard stores only a portion of the total dataset.

Example:

```text
             Application
                  |
                  v
            Shard Router
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Shard 1 Shard 2 Shard 3
        A - H   I - P   Q - Z
```

A shard key determines where a record is stored.

Possible shard keys include:

* User ID.
* Tenant ID.
* Geographic region.
* Account ID.

Benefits:

* Horizontal data distribution.
* Increased storage capacity.
* Potentially higher throughput.
* Workload isolation.

Challenges:

* Cross-shard queries.
* Data redistribution.
* Hotspots.
* Distributed transactions.
* Operational complexity.
* Backup and recovery coordination.

Choose a shard key carefully because changing it later can be difficult.

Do not introduce sharding before exhausting simpler scaling options such as indexing, query optimization, caching, and vertical scaling.

# 🗁 Choosing the Right Pattern

Not every database pattern belongs in every application.

A useful decision guide:

| Requirement | Suitable Pattern |
| --- | --- |
| Separate business logic from persistence | Repository |
| Coordinate related database changes | Unit of Work |
| Separate domain models from database records | Data Mapper |
| Simple database-backed objects | Active Record |
| Reuse entity instances in a persistence context | Identity Map |
| Transfer data between application boundaries | DTO |
| Encapsulate reusable query criteria | Specification |
| Represent complex query parameters | Query Object |
| Separate reads and writes | CQRS |
| Independent data ownership in microservices | Database per Service |
| Reliably publish database-related events | Transactional Outbox |
| Coordinate distributed workflows | Saga |
| Prevent conflicting updates | Optimistic or Pessimistic Locking |
| Reduce repeated database reads | Caching |
| Organize relational data | Normalization |
| Optimize selected read workloads | Denormalization |
| Reuse database connections | Connection Pooling |
| Manage large tables | Partitioning |
| Distribute data across database nodes | Sharding |

# 🗁 Common Database Pattern Mistakes

**Using Patterns Without a Real Problem**

Adding repositories, units of work, CQRS, and other abstractions to a simple CRUD application can increase complexity without improving maintainability.

**Confusing Database Transactions with Distributed Transactions**

A transaction within PostgreSQL does not automatically include operations performed by another service or message broker.

**Ignoring Eventual Consistency**

Distributed systems may temporarily expose different versions of related data.

Applications must account for synchronization delays.

**Using Caching Without an Invalidation Strategy**

A cache can return stale data if updates do not invalidate or refresh cached entries correctly.

**Premature Sharding**

Sharding introduces operational and architectural complexity. Use it only when the workload and scale justify it.

**Ignoring Concurrency**

Two requests can read the same record and attempt conflicting updates. Use appropriate database constraints, conditional updates, locking, or version checks.

**Overusing Denormalization**

Duplicating data without a synchronization strategy creates consistency problems.

**Treating CQRS as a Requirement for Every Application**

Separating reads and writes logically does not require separate databases or a distributed event architecture.

# 🗁 Database Pattern Selection Strategy

When designing a database architecture, follow a practical sequence.

* Understand the application's data requirements.
* Identify the domain entities and relationships.
* Choose an appropriate relational or non-relational data model.
* Define transaction boundaries.
* Identify concurrency requirements.
* Establish a data-access strategy.
* Add repositories or mappers when they improve separation.
* Design indexes around real query patterns.
* Introduce caching for demonstrated performance needs.
* Use CQRS when read and write requirements justify separation.
* Introduce distributed patterns only when multiple independent services require coordination.
* Monitor query performance and database resource usage.
* Review the design as workload and requirements evolve.

Start with the simplest architecture that satisfies the application's requirements.

# 🗁 Key Takeaways

* Database patterns solve recurring data-management and persistence problems.
* Repository abstracts persistence behind application-facing operations.
* Unit of Work coordinates changes within a transaction.
* Data Mapper separates domain objects from persistence records.
* Active Record combines data and persistence behavior.
* Identity Map maintains one object instance per identity within a context.
* DTOs transfer data across application boundaries.
* Specification and Query Object patterns organize complex queries.
* CQRS separates command and query responsibilities.
* Database per Service establishes independent data ownership in microservices.
* Transactional Outbox reliably connects database changes with event publishing.
* Saga coordinates distributed workflows through compensating actions.
* Optimistic and pessimistic locking address concurrent modifications.
* Caching, normalization, denormalization, pooling, partitioning, and sharding address different data and performance requirements.
* Select patterns based on actual requirements instead of adopting them automatically.

# 🗁 Practical Exercises

* Implement a Data Mapper for a User entity.
* Compare Active Record and Data Mapper implementations.
* Build a Unit of Work abstraction for an order workflow.
* Implement an identity map for repeated entity lookups.
* Create request and response DTOs for a REST API.
* Implement reusable filtering with a Specification-style abstraction.
* Build a Query Object for filtering, sorting, and pagination.
* Separate command and query handlers in a small application.
* Design a CQRS architecture using one PostgreSQL database.
* Design a Database per Service architecture for an e-commerce system.
* Implement a Transactional Outbox using PostgreSQL.
* Build an idempotent event consumer.
* Model an order workflow using the Saga Pattern.
* Implement optimistic locking with a version column.
* Test concurrent updates using transactions.
* Implement cache-aside using Redis.
* Normalize an e-commerce database schema.
* Identify opportunities for safe denormalization.
* Configure PostgreSQL connection pooling.
* Explore table partitioning using a timestamp column.
* Design a sharding strategy using tenant IDs.
* Compare the complexity of a simple architecture with a CQRS-based architecture.

# 🗁 Further Reading

* [Martin Fowler — Patterns of Enterprise Application Architecture](https://martinfowler.com/eaaCatalog/)
* [Microsoft — Data Access Layer Guidance](https://learn.microsoft.com/en-us/azure/architecture/patterns/)
* [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html)
* [Martin Fowler — Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
* [Microservices.io — Patterns](https://microservices.io/patterns/)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [Prisma Documentation](https://www.prisma.io/docs)
* [Redis Documentation](https://redis.io/docs/)
