# ORM & Tools

Practical, structured notes for understanding, using, and managing **Object-Relational Mappers (ORMs), database migrations, and database client tools**.

# 🗁 Contents

| #   | Topic            | What You'll Learn                                                                                                       |
| --- | ---------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 01  | ORM Concepts     | ORM fundamentals, object-relational mapping, models, entities, repositories, relationships, queries, and ORM trade-offs |
| 02  | Prisma           | Prisma Client, schema, models, relations, queries, migrations, transactions, and Prisma tooling                         |
| 03  | TypeORM          | Entities, repositories, decorators, relations, query builder, migrations, transactions, and TypeORM configuration       |
| 04  | Sequelize        | Models, associations, queries, migrations, transactions, hooks, and Sequelize configuration                             |
| 05  | Drizzle          | Drizzle ORM fundamentals, schemas, queries, relations, migrations, and type-safe database access                        |
| 06  | Migrations       | Database migrations, migration files, schema changes, versioning, rollback, deployment, and migration strategies        |
| 07  | Database Clients | Database client tools, GUI clients, CLI clients, connections, query execution, administration, and database inspection  |

# 🗁 Structure

The notes progress from **ORM fundamentals → Prisma, TypeORM, Sequelize, and Drizzle → database migrations → database client tools**.

The ORM topics focus on different approaches to application-level database access, including models, relationships, queries, transactions, and type safety. Migration topics cover controlled database schema changes and version management.

Database client topics cover tools used to connect to databases, execute queries, inspect schemas, manage data, and perform administrative tasks.

Each topic is separated into focused notes for easier learning, reference, and expansion.

# 🗁 ORM and Database Tools

Object-Relational Mapping (ORM) tools, query builders, migration systems, and database clients help developers interact with databases efficiently and maintain database-backed applications throughout their lifecycle.

This section explores how these tools work, how they fit into application architecture, and how to select and use them effectively.

# 🗁 Learning Objectives

By completing this section, you should be able to:

* Explain ORM concepts and the object-relational impedance mismatch.
* Distinguish ORMs, query builders, and raw SQL.
* Understand models, entities, relationships, and schema mapping.
* Construct database queries through application code.
* Identify and prevent common ORM performance problems.
* Work with transactions and database connections.
* Understand database migrations and schema evolution.
* Evaluate type safety, generated clients, and validation.
* Use Prisma, TypeORM, Sequelize, and Drizzle.
* Understand database client applications and development tools.

# 🗁 What Is an ORM?

An Object-Relational Mapper (ORM) is a software library that maps relational database structures to objects and programming-language constructs.

It allows developers to work with database records through application code rather than manually writing SQL for every operation.

For example, consider a relational table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

An ORM may represent this table as a model or entity:

```typescript
class User {
    id!: number;
    name!: string;
    email!: string;
}
```

Application code can then retrieve records through an ORM API:

```typescript
const users = await userRepository.find();
```

The ORM translates the operation into SQL, executes it against the database, and maps the returned rows into application objects.

# 🗁 Object-Relational Impedance Mismatch

Object-oriented programming and relational databases represent information differently.

Relational databases organize data into tables, rows, columns, and relationships. Object-oriented languages organize data into objects, classes, references, and inheritance structures.

This difference is called the **object-relational impedance mismatch**.

Common differences include:

* **Relationships:** Relational databases use foreign keys and joins, while application objects often use references and nested properties.
* **Identity:** Databases use primary keys, while applications may use object references and identity maps.
* **Inheritance:** Object-oriented languages support inheritance, while relational databases require different mapping strategies.
* **Nullability:** Database constraints and programming-language optional types may represent missing values differently.
* **Collections:** Application objects can contain collections, while relational databases represent collections through related rows or other structures.
* **Transactions:** Database transactions have boundaries and isolation semantics that must be coordinated with application operations.

ORMs provide abstractions to bridge these differences, but they cannot eliminate the underlying differences completely.

# 🗁 ORM, Query Builder, and Raw SQL

Database access libraries generally provide different levels of abstraction.

| Approach | Description | Typical use |
| --- | --- | --- |
| ORM | Maps database records to models or entities | Application data access |
| Query builder | Constructs SQL through a programming API | Flexible SQL construction |
| Raw SQL | Executes manually written SQL statements | Complex queries and database-specific features |

An ORM might provide:

```typescript
const user = await prisma.user.findUnique({
    where: { id: 1 }
});
```

A query builder might provide:

```typescript
const user = await db
    .selectFrom("users")
    .selectAll()
    .where("id", "=", 1)
    .executeTakeFirst();
```

Raw SQL might provide:

```sql
SELECT *
FROM users
WHERE id = 1;
```

Each approach has advantages and tradeoffs.

**ORM advantages:**

* Convenient application-level data access.
* Model and relationship abstractions.
* Type-safe APIs in supported tools.
* Reduced repetitive CRUD code.
* Integration with application frameworks.
* Support for transactions and migrations in many tools.

**ORM limitations:**

* Generated SQL may not be optimal.
* Complex queries can become difficult to express.
* Abstractions can hide database behavior.
* Lazy loading can introduce unexpected queries.
* ORM-specific features can increase vendor or framework coupling.
* Developers still need SQL and database fundamentals.

A practical application can combine ORM operations, query-builder APIs, and raw SQL when appropriate.

# 🗁 ORM Architecture

A typical ORM interaction follows this process:

```text
Application Code
       |
       v
ORM API
       |
       v
Query Construction
       |
       v
SQL Generation
       |
       v
Database Driver
       |
       v
Database Connection
       |
       v
Relational Database
       |
       v
Query Results
       |
       v
Object Mapping
       |
       v
Application Code
```

The main responsibilities include:

* Mapping application models to database tables.
* Translating application operations into SQL.
* Managing database connections through a driver or connection pool.
* Executing queries and handling results.
* Mapping database values into application data types.
* Supporting transactions and relationship loading.
* Reporting database and query errors.

The exact architecture depends on the ORM and database driver.

# 🗁 Models and Entities

Models and entities represent database structures in application code.

A model generally describes the shape of data and provides an interface for database operations. An entity is commonly used to represent a persistent object in an ORM's domain model.

Different ORMs use different terminology and conventions.

For example:

* Prisma uses models in its schema.
* TypeORM uses entities.
* Sequelize uses models.
* Drizzle uses table definitions and inferred TypeScript types.

A conceptual user model might contain:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    createdAt: Date;
}
```

The application representation should remain consistent with the actual database schema.

Important mapping considerations include:

* Table and column names.
* Primary and foreign keys.
* Database data types.
* Nullability.
* Default values.
* Unique constraints.
* Relationships.
* Generated columns and database-managed values.

# 🗁 Relationships and Data Loading

ORMs provide abstractions for navigating relationships between entities.

Common relationship types include:

* One-to-one.
* One-to-many.
* Many-to-one.
* Many-to-many.

For example, a user may have multiple orders:

```typescript
interface User {
    id: number;
    name: string;
    orders: Order[];
}

interface Order {
    id: number;
    userId: number;
    total: number;
}
```

ORMs may support several relationship-loading strategies.

**Eager loading**

Related records are loaded as part of the initial data-access operation, often using joins or additional queries.

**Lazy loading**

Related records are loaded when the application accesses the relationship. Some ORMs implement this through proxies or explicit asynchronous operations.

**Explicit loading**

The application requests related records through a separate query or repository operation.

The choice affects performance and query behavior.

# 🗁 The N+1 Query Problem

The N+1 problem occurs when an application executes one query to retrieve a collection and then executes another query for each returned record.

For example:

```typescript
const users = await userRepository.find();

for (const user of users) {
    const orders = await orderRepository.find({
        where: { userId: user.id }
    });
}
```

If the initial query returns 100 users, the application may execute:

* One query to retrieve users.
* One hundred additional queries to retrieve their orders.

Total: 101 queries.

This can produce unnecessary database round trips and increase response latency.

Common solutions include:

* Eager loading.
* Explicit joins.
* Batch loading.
* DataLoader-style request batching.
* Aggregation queries.
* Selecting only required fields.

The correct solution depends on the relationship, result size, database capabilities, and application access pattern.

# 🗁 Transactions and Connection Management

ORMs commonly provide transaction APIs that allow multiple database operations to execute within one transaction.

Conceptual example:

```typescript
await database.transaction(async (transaction) => {
    await transaction.user.update({
        where: { id: 1 },
        data: { balance: 900 }
    });

    await transaction.payment.create({
        data: {
            userId: 1,
            amount: 100
        }
    });
});
```

The transaction should commit when all required operations succeed and roll back when an operation fails.

Important considerations include:

* ACID properties.
* Transaction isolation levels.
* Locking behavior.
* Deadlock handling.
* Transaction duration.
* Connection ownership.
* Retry strategies.
* Database-specific transaction limitations.

Connection pools are also important because applications should reuse database connections rather than opening a new connection for every query.

# 🗁 Database Migrations

Database migrations are version-controlled changes to database structure and, sometimes, database data.

Examples include:

* Creating tables.
* Adding or removing columns.
* Changing data types.
* Creating indexes.
* Adding constraints.
* Renaming database objects.
* Transforming existing data.

A migration might contain:

```sql
ALTER TABLE users
ADD COLUMN phone_number VARCHAR(30);
```

Migration systems track which changes have already been applied.

A typical workflow is:

```text
Modify Schema
      |
      v
Generate Migration
      |
      v
Review Migration
      |
      v
Apply to Development
      |
      v
Test Application
      |
      v
Apply to Production
```

Migrations should be reviewed and tested before deployment.

Important concepts include:

* Migration history.
* Forward migrations.
* Rollback strategies.
* Schema drift.
* Data migrations.
* Backward-compatible deployments.
* Migration locking.
* Production deployment coordination.

A migration rollback is not always a perfect reversal, especially when data has been deleted or transformed.

# 🗁 Type Safety and Validation

Some ORMs provide strong integration with programming-language type systems.

Type-safe database APIs can help detect errors during development, including:

* Invalid field names.
* Incorrect value types.
* Missing required properties.
* Invalid query conditions.
* Incorrect relationship references.

For example, a generated TypeScript client may understand that a user has a numeric identifier and a required email address.

However, compile-time type safety does not replace runtime validation.

Data can enter an application through:

* HTTP requests.
* Message queues.
* External services.
* User-generated files.
* Database records created by other applications.

Runtime validation should verify untrusted input before database operations.

Database constraints should also enforce important integrity rules independently of application code.

# 🗁 Schema Source of Truth

Different ORM ecosystems use different approaches to defining database schemas.

**Schema-first approach**

The ORM's schema definition is the primary representation. Migration files are generated from schema changes.

**Code-first approach**

Application-language classes or definitions describe entities, and ORM tooling maps them to database structures.

**Database-first approach**

An existing database is treated as the source of truth, and models or types are generated from its schema.

No single approach is appropriate for every project.

The choice depends on:

* Existing database structure.
* Team workflow.
* ORM capabilities.
* Migration requirements.
* Type generation.
* Database-specific features.
* Collaboration between application and database teams.

# 🗁 Security Considerations

ORMs often parameterize values automatically, reducing the risk of SQL injection when used correctly.

For example:

```typescript
const user = await prisma.user.findFirst({
    where: {
        email: userInput
    }
});
```

The input is treated as a value rather than executable SQL.

However, ORM usage does not automatically make every database operation safe.

Pay particular attention to:

* Raw SQL queries.
* Dynamically constructed SQL fragments.
* Dynamic table or column identifiers.
* User-controlled sorting and filtering.
* Unsafe query APIs.
* Database credentials.
* Database permissions.

Parameterized queries protect values, but SQL identifiers such as table names and column names generally require controlled selection or safe identifier handling.

Always validate user input and use parameterized query interfaces wherever possible.

# 🗁 ORM Performance Considerations

ORMs can improve development productivity, but their abstractions may introduce performance overhead.

Important areas to monitor include:

**Generated SQL**

Inspect generated SQL when query behavior or performance is unexpected.

**N+1 queries**

Avoid repeated database round trips caused by relationship loading.

**Overfetching**

Select only the columns and related records required by the application.

**Pagination**

Use appropriate pagination strategies. Keyset pagination can be more efficient than large offset-based pagination for many workloads.

**Bulk operations**

Prefer batch inserts, updates, and deletes when supported and appropriate.

**Indexes**

Ensure database indexes support actual query patterns. ORM models do not automatically guarantee an optimal index design.

**Connection pooling**

Configure pool limits according to application concurrency and database capacity.

**Transactions**

Keep transactions as short as practical to reduce lock contention and connection usage.

**Query plans**

Use database-native tools such as `EXPLAIN` and `EXPLAIN ANALYZE` to understand expensive queries.

# 🗁 Testing and Observability

Database access code should be tested and monitored like other critical application components.

Useful testing approaches include:

* Unit testing business logic.
* Integration testing against a real database engine.
* Testing migrations against representative schemas.
* Verifying transaction rollback behavior.
* Testing constraints and relationship integrity.
* Testing concurrent operations.
* Testing query behavior and performance.

Useful observability signals include:

* Query execution time.
* Query count per request.
* Slow queries.
* Connection pool utilization.
* Connection acquisition latency.
* Transaction duration.
* Deadlocks.
* Database errors.
* Rows returned and affected.

ORM logging can help during development, but production logging should be configured carefully to avoid exposing credentials or sensitive data.

# 🗁 ORM Tools Covered in This Section

The following tools will be explored individually.

**Prisma**

<https://www.prisma.io/>

A modern TypeScript-oriented ORM with a schema definition language, generated client, migration tooling, and database integration.

Topics include:

* Prisma schema.
* Models and relations.
* Prisma Client.
* CRUD operations.
* Filtering and sorting.
* Transactions.
* Migrations.
* Raw queries.
* Performance and production usage.

**TypeORM**

<https://typeorm.io/>

A TypeScript and JavaScript ORM supporting entity-based modeling, repositories, relations, and multiple database systems.

Topics include:

* Entity definitions.
* Decorators.
* DataSource configuration.
* Repositories.
* Entity relationships.
* QueryBuilder.
* Transactions.
* Migrations.
* Eager and lazy relations.

**Sequelize**

<https://sequelize.org/>

A promise-based Node.js ORM supporting multiple relational database engines.

Topics include:

* Model definitions.
* Data types.
* Associations.
* CRUD operations.
* Query operators.
* Transactions.
* Eager loading.
* Migrations.
* Model synchronization.

**Drizzle ORM**

<https://orm.drizzle.team/>

A TypeScript-oriented ORM and SQL toolkit with a strong emphasis on SQL-like query construction and type inference.

Topics include:

* Schema definitions.
* Table and column mapping.
* Type inference.
* Relational queries.
* SQL-like query APIs.
* Transactions.
* Migrations.
* Prepared statements.
* Performance characteristics.

# 🗁 Migration Tools

Migration tooling manages database schema changes across development, testing, staging, and production environments.

This section will explore migration concepts and workflows, including:

* Migration generation.
* Migration execution.
* Migration history.
* Rollbacks.
* Data migrations.
* Schema drift.
* Deployment practices.
* Migration testing.

Migration functionality may be integrated into an ORM or provided by a separate tool.

# 🗁 Database Client Tools

Database clients provide graphical or command-line interfaces for connecting to databases and managing database resources.

Common capabilities include:

* Connecting to database servers.
* Browsing databases, schemas, and tables.
* Writing and executing SQL.
* Inspecting query results.
* Managing users and permissions.
* Viewing indexes and constraints.
* Exporting and importing data.
* Monitoring database activity.

The upcoming database-client document will cover common tools and practical workflows.

# 🗁 Choosing an ORM

Selecting an ORM should be based on application requirements rather than popularity alone.

Consider these factors:

| Factor | Questions to evaluate |
| --- | --- |
| Runtime | Does it support your application runtime? |
| Language | Does it integrate with your programming language and type system? |
| Database | Does it support your database engine and required features? |
| Query flexibility | Can it express your application's queries efficiently? |
| Migrations | Does it provide a reliable migration workflow? |
| Performance | Can you inspect and optimize generated SQL? |
| Transactions | Does it support the required transaction behavior? |
| Relationships | Does it support your data model effectively? |
| Ecosystem | Is the documentation, community, and tooling sufficient? |
| Maintenance | Is the project actively maintained and compatible with your stack? |

A useful general guideline:

* Choose an ORM when model-based data access and application productivity are priorities.
* Choose a query builder when SQL control and type-safe query construction are important.
* Choose raw SQL when database-specific features or complex queries require direct SQL control.
* Combine approaches when different operations have different requirements.

# 🗁 Recommended Learning Path

Follow the files in this directory in their existing order:

| File | Learning focus |
| --- | --- |
| `01-orm-concepts.md` | ORM fundamentals, architecture, and tradeoffs |
| `02-prisma.md` | Prisma schema, client, queries, and transactions |
| `03-typeorm.md` | Entities, repositories, relations, and QueryBuilder |
| `04-sequelize.md` | Models, associations, and Sequelize operations |
| `05-drizzle.md` | Type-safe SQL-like database access |
| `06-migrations.md` | Schema versioning and migration workflows |
| `07-database-clients.md` | GUI and command-line database tools |

# 🗁 Practical Requirements

Before completing this section, you should be comfortable with:

* Relational database fundamentals.
* SQL CRUD operations.
* Primary and foreign keys.
* Database relationships.
* Indexes and query performance.
* Transactions and ACID properties.
* JavaScript or TypeScript fundamentals.
* Asynchronous programming and promises.
* Basic Node.js application architecture.

# 🗁 Expected Outcomes

After completing the section, you should be able to:

* Explain how ORMs translate application operations into SQL.
* Select an appropriate database abstraction for a project.
* Define and map application models.
* Implement CRUD operations and relationship queries.
* Manage transactions and database connections.
* Identify common ORM performance problems.
* Generate, review, and execute migrations.
* Inspect generated SQL and database query plans.
* Use database clients for development and administration.
* Build maintainable database access layers.

# 🗁 Key Takeaways

* ORMs bridge object-oriented application code and relational database structures.
* Query builders provide a middle ground between ORM abstractions and raw SQL.
* Raw SQL remains important for complex and database-specific operations.
* ORM abstractions do not replace knowledge of SQL, indexes, transactions, or database internals.
* Relationship loading strategies can significantly affect query performance.
* Type safety and runtime validation solve different problems.
* Migrations provide controlled, versioned schema evolution.
* Generated SQL should be inspected when correctness or performance is uncertain.
* Database constraints remain essential even when an ORM provides application-level validation.

# 🗁 Further Reading

* Prisma Documentation: <https://www.prisma.io/docs>
* TypeORM Documentation: <https://typeorm.io/>
* Sequelize Documentation: <https://sequelize.org/docs/v6/>
* Drizzle ORM Documentation: <https://orm.drizzle.team/docs/overview>
* PostgreSQL Documentation: <https://www.postgresql.org/docs/>
* SQLAlchemy Documentation: <https://docs.sqlalchemy.org/>
