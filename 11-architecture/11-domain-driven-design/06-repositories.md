# Repositories

A Repository is a Domain-Driven Design (DDD) pattern that provides an abstraction for accessing and persisting domain objects, particularly aggregates.

It separates domain logic from data storage and retrieval mechanisms.

Instead of allowing domain objects or application services to interact directly with database technologies, repositories provide a collection-like interface for retrieving and storing domain objects.

# 🗁 What Is a Repository?

A repository is an abstraction that manages access to persisted domain objects.

It provides operations such as:

* Finding an aggregate by its identity.
* Retrieving aggregates using business criteria.
* Saving new aggregates.
* Updating existing aggregates.
* Removing aggregates when the domain permits deletion.

For example, an e-commerce application may define:

* `CustomerRepository`
* `OrderRepository`
* `ProductRepository`
* `PaymentRepository`

Each repository provides access to a particular domain object or aggregate.

# 🗁 Purpose of Repositories

Repositories help maintain separation between domain logic and persistence infrastructure.

Their main purposes include:

**Persistence Abstraction**

Hide database implementation details from domain and application logic.

**Aggregate Retrieval**

Provide a consistent way to retrieve aggregates.

**Persistence Management**

Coordinate saving and updating domain objects.

**Maintainability**

Allow database implementations to change without rewriting business logic.

**Testability**

Make it easier to substitute repository implementations during testing.

# 🗁 Repository and Database Access

Without a repository abstraction, application code may become tightly coupled to database queries.

For example:

```typescript
async function confirmOrder(orderId: string) {
  const order = await database.query(
    "SELECT * FROM orders WHERE id = ?",
    [orderId]
  );

  // Business logic mixed with database access.
}
```

This approach mixes persistence concerns with business operations.

A repository separates these responsibilities:

```typescript
async function confirmOrder(
  orderId: string,
  orderRepository: OrderRepository
) {
  const order = await orderRepository.findById(orderId);

  if (!order) {
    throw new Error("Order not found.");
  }

  order.confirm();

  await orderRepository.save(order);
}
```

The application service coordinates the use case, while the domain object enforces its business rules.

# 🗁 Repository Responsibilities

A repository generally handles:

* Retrieving aggregates.
* Persisting aggregate changes.
* Translating persistence records into domain objects.
* Translating domain objects into persistence records.
* Executing queries needed by domain operations.
* Coordinating persistence operations within the configured transaction boundary.

A repository should not become a general-purpose business service.

Business rules belong in the domain model or appropriate domain services.

# 🗁 Repository Interface

A repository interface defines the operations required by the application or domain model.

For example:

```typescript
interface OrderRepository {
  findById(id: string): Promise<Order | null>;

  findByCustomerId(
    customerId: string
  ): Promise<Order[]>;

  save(order: Order): Promise<void>;
}
```

The interface describes what the application needs without specifying how data is stored.

It does not expose SQL queries, database connections, or ORM-specific implementation details.

# 🗁 Repository Implementation

The repository implementation belongs to the infrastructure layer.

It handles the actual database interaction.

For example, a PostgreSQL implementation might look like:

```typescript
class PostgresOrderRepository
  implements OrderRepository {

  constructor(
    private readonly database: DatabaseClient
  ) {}

  async findById(id: string): Promise<Order | null> {
    const result = await this.database.query(
      "SELECT * FROM orders WHERE id = $1",
      [id]
    );

    if (result.rows.length === 0) {
      return null;
    }

    return OrderMapper.toDomain(result.rows[0]);
  }

  async findByCustomerId(
    customerId: string
  ): Promise<Order[]> {
    const result = await this.database.query(
      "SELECT * FROM orders WHERE customer_id = $1",
      [customerId]
    );

    return result.rows.map(OrderMapper.toDomain);
  }

  async save(order: Order): Promise<void> {
    const record = OrderMapper.toPersistence(order);

    await this.database.query(
      `INSERT INTO orders (id, customer_id, status)
       VALUES ($1, $2, $3)
       ON CONFLICT (id)
       DO UPDATE SET status = EXCLUDED.status`,
      [
        record.id,
        record.customerId,
        record.status
      ]
    );
  }
}
```

`DatabaseClient`, `Order`, and `OrderMapper` represent application-specific components.

The implementation details may differ depending on the database and persistence technology.

# 🗁 Repository Architecture

A typical repository architecture separates application logic from persistence infrastructure.

```mermaid
flowchart TD
    A[Presentation Layer] --> B[Application Service]
    B --> C[Order Repository Interface]
    B --> D[Order Aggregate]

    C -.-> E[Repository Implementation]
    E --> F[Database]
```

The application depends on the repository abstraction rather than directly depending on a concrete database implementation.

The infrastructure layer provides the implementation.

# 🗁 Repository and Aggregate Root

In DDD, repositories are generally designed around aggregate roots rather than every individual entity.

For example, consider an order aggregate containing:

* Order.
* Order Items.
* Shipping Address.

An `OrderRepository` retrieves and persists the complete order aggregate according to its consistency and persistence requirements.

External components should not normally create separate repositories for internal order items when those items are managed exclusively through the order aggregate.

```mermaid
flowchart TD
    A[Order Repository] --> B[Order Aggregate Root]
    B --> C[Order Items]
    B --> D[Shipping Address]
    B --> E[Order State]
```

This preserves aggregate boundaries and prevents external components from bypassing the aggregate root.

# 🗁 Repository vs DAO

Repository and Data Access Object (DAO) are related patterns, but their responsibilities differ.

| Aspect | Repository | DAO |
|---|---|---|
| Main abstraction | Domain-oriented collection | Data access operations |
| Focus | Domain objects and aggregates | Persistence structures |
| Interface | Business-oriented | Database-oriented |
| Typical operations | Find order, save customer | Insert row, execute query |
| Architectural role | Domain or application persistence abstraction | Infrastructure persistence abstraction |

A DAO may expose operations closely related to database tables.

A repository provides an abstraction that is meaningful to the domain model.

A repository implementation may internally use one or more DAOs.

# 🗁 Repository vs Service

A repository and a service have different responsibilities.

**Repository**

Manages access to persisted domain objects.

**Application Service**

Coordinates application use cases and workflows.

**Domain Service**

Contains domain behavior that does not naturally belong to one entity or value object.

Example:

```typescript
class OrderApplicationService {
  constructor(
    private readonly orders: OrderRepository
  ) {}

  async confirmOrder(orderId: string): Promise<void> {
    const order = await this.orders.findById(orderId);

    if (!order) {
      throw new Error("Order not found.");
    }

    order.confirm();

    await this.orders.save(order);
  }
}
```

The application service coordinates retrieval, domain behavior, and persistence.

The order aggregate remains responsible for validating its own business rules.

# 🗁 Repository Query Methods

Repositories may provide query methods based on domain requirements.

Examples:

```typescript
interface CustomerRepository {
  findById(id: string): Promise<Customer | null>;

  findByEmail(email: EmailAddress): Promise<Customer | null>;

  findActiveCustomers(): Promise<Customer[]>;

  existsByEmail(email: EmailAddress): Promise<boolean>;

  save(customer: Customer): Promise<void>;
}
```

Method names should describe meaningful retrieval requirements.

Avoid creating an excessive number of methods for queries that belong to reporting or read-model responsibilities.

# 🗁 Repository and Query Specifications

As applications grow, repositories may need to support more complex retrieval criteria.

A specification can represent a reusable business-oriented query condition.

For example:

```typescript
interface Specification<T> {
  isSatisfiedBy(candidate: T): boolean;
}

class ActiveCustomerSpecification
  implements Specification<Customer> {

  isSatisfiedBy(customer: Customer): boolean {
    return customer.isActive();
  }
}
```

Specifications can help express reusable domain conditions.

However, complex database filtering should not necessarily require loading every aggregate into memory.

The repository implementation may translate supported specifications into efficient database queries.

# 🗁 Repository and Object-Relational Mapping

Object-Relational Mapping (ORM) tools map application objects to relational database structures.

Common ORM technologies include:

* Prisma.
* TypeORM.
* Sequelize.
* Hibernate.
* Entity Framework Core.
* Doctrine.

An ORM may implement some repository-like functionality automatically.

However, using an ORM does not automatically mean the application follows the Repository pattern correctly.

A DDD repository should still expose operations aligned with the domain's aggregate boundaries and application requirements.

# 🗁 Repository and Unit of Work

The Unit of Work pattern coordinates changes across multiple objects and commits them within a transaction.

A repository handles access to a particular aggregate type.

A Unit of Work coordinates persistence changes and transaction boundaries.

```mermaid
sequenceDiagram
    participant App as Application Service
    participant UOW as Unit of Work
    participant Repo as Order Repository
    participant DB as Database

    App->>UOW: Begin Transaction
    App->>Repo: Find Order
    Repo->>DB: Execute Query
    DB-->>Repo: Order Data
    Repo-->>App: Order Aggregate
    App->>App: Execute Business Operation
    App->>Repo: Save Order
    App->>UOW: Commit
    UOW->>DB: Commit Transaction
```

A Unit of Work can coordinate multiple repositories when a use case requires a transaction involving multiple persistence operations.

# 🗁 Repository and Transaction Management

Repositories often participate in transactions managed by an application service or Unit of Work.

For example, confirming an order may require:

1. Starting a transaction.
2. Loading the order aggregate.
3. Executing the confirmation operation.
4. Saving the updated aggregate.
5. Committing the transaction.

The exact transaction boundary depends on the persistence architecture.

For cross-service workflows, a single database transaction is generally not available. Distributed coordination patterns may be needed instead.

# 🗁 Repository Testing

Repositories should be tested to verify that they correctly retrieve and persist domain objects.

Common testing approaches include:

**Unit Testing**

Test application services using mocked repository interfaces.

**Integration Testing**

Test repository implementations against an actual database or a representative database environment.

**Contract Testing**

Verify that different repository implementations satisfy the same expected interface behavior.

Example:

```typescript
describe("OrderRepository", () => {
  it("should retrieve an order by ID", async () => {
    const order = new Order("ORDER-1001");

    const repository = {
      findById: async () => order,
      save: async () => {}
    };

    const result = await repository.findById(
      "ORDER-1001"
    );

    expect(result).toBe(order);
  });
});
```

This simplified example tests an application-level repository contract. A real integration test should also verify database mapping and persistence behavior.

# 🗁 Repository in a Modular Monolith

In a modular monolith, each business module may define its own repository abstractions.

For example:

```mermaid
flowchart TD
    A[Modular Monolith] --> B[Sales Module]
    A --> C[Inventory Module]

    B --> D[Order Repository]
    C --> E[Inventory Repository]

    D --> F[(Sales Data)]
    E --> G[(Inventory Data)]
```

Each module owns its domain model and persistence responsibilities.

This supports modularity without requiring every module to become a separate microservice.

# 🗁 Repository in Microservices

In a microservices architecture, each service typically manages its own persistence boundary.

For example:

* Order Service uses an Order Repository.
* Inventory Service uses an Inventory Repository.
* Payment Service uses a Payment Repository.

A service should not directly access another service's private database through its repository.

Cross-service communication should use explicit APIs, messages, or events.

# 🗁 Common Repository Design Mistakes

* Creating a repository for every database table regardless of domain meaning.
* Exposing ORM-specific objects throughout the application.
* Putting business rules inside repository methods.
* Allowing external code to modify aggregate internals.
* Creating overly generic repositories that hide important domain behavior.
* Duplicating application workflows inside repositories.
* Returning persistence models instead of domain objects when domain behavior is required.
* Using repositories for complex reporting queries that belong in read-model infrastructure.
* Mixing transaction management inconsistently.
* Making repository interfaces dependent on concrete database technologies.

# 🗁 Best Practices

* Design repositories around aggregate roots.
* Keep repository interfaces domain-oriented.
* Place database implementations in infrastructure.
* Keep business logic out of repository implementations.
* Use meaningful method names.
* Avoid unnecessary generic abstractions.
* Coordinate transactions at the appropriate application boundary.
* Keep cross-service data access independent.
* Test repository contracts and persistence mappings.
* Use specialized query services for complex read operations when appropriate.

# 🗁 Summary

A Repository provides an abstraction for retrieving and persisting domain objects, particularly aggregates.

It separates persistence mechanisms from business logic and gives application services a consistent way to access domain objects.

In DDD, repositories are generally designed around aggregate roots rather than individual database tables.

A well-designed repository keeps domain logic independent of database technologies while supporting maintainable, testable, and modular applications.
