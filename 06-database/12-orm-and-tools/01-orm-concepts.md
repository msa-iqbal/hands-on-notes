# ORM Concepts

Object-Relational Mapping (ORM) is a programming technique that connects application-level objects with relational database structures.

ORMs allow developers to interact with database records through programming-language APIs while the ORM handles much of the SQL generation, query execution, and result mapping.

Understanding ORM concepts is important before working with specific tools such as Prisma, TypeORM, Sequelize, and Drizzle.

# 🗁 What Is an ORM?

An Object-Relational Mapper provides an abstraction between an application and a relational database.

Without an ORM, an application commonly executes SQL directly:

```typescript
const result = await db.query(
    "SELECT id, name, email FROM users WHERE id = $1",
    [1]
);

const user = result.rows[0];
```

With an ORM, the same operation may look like:

```typescript
const user = await userRepository.findOneBy({
    id: 1
});
```

The ORM translates the application operation into SQL, sends it through a database driver, and maps the result into an application-level representation.

An ORM generally provides:

* Database model definitions.
* Table and column mapping.
* CRUD operations.
* Relationship management.
* Query construction.
* Transaction support.
* Connection management integration.
* Migration tooling or migration integration.
* Result mapping.

Not every ORM implements all these capabilities in the same way.

# 🗁 Object-Relational Impedance Mismatch

Object-oriented programming and relational database systems have different data models.

Consider an application with these objects:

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

The application represents a user as an object containing a collection of order objects.

A relational database represents the same relationship using separate tables:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id),
    total NUMERIC(12, 2) NOT NULL
);
```

The database does not physically store an `orders` array inside each user row. The relationship is represented through `orders.user_id`.

An ORM bridges these representations.

The differences between object-oriented and relational models are known as the object-relational impedance mismatch.

# 🗁 Common Impedance Mismatch Problems

**Relationships**

Objects can reference other objects directly. Relational databases represent relationships through foreign keys and joins.

**Inheritance**

Object-oriented languages support class inheritance. Relational databases generally require separate mapping strategies to represent inherited structures.

**Identity**

An application may identify objects through references, while relational databases use primary keys to identify rows.

**Collections**

Application objects can contain arrays and collections. Relational databases normally represent these using related records or specialized database types.

**Nullability**

Programming languages may distinguish optional properties, undefined values, and null values. Databases have their own NULL semantics.

**Data types**

Application types do not always match database types directly. Examples include decimal precision, timestamps, JSON, enums, and large integers.

**Concurrency**

Multiple application requests can modify the same database records. ORM abstractions must still respect database transaction and locking behavior.

# 🗁 How an ORM Works

An ORM usually performs several steps when an application requests database data.

```text
Application
    |
    v
ORM API
    |
    v
Model / Metadata Mapping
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
Connection Pool
    |
    v
Database Server
    |
    v
SQL Execution
    |
    v
Result Mapping
    |
    v
Application Objects
```

For example:

```typescript
const user = await userRepository.findOneBy({
    id: 10
});
```

A typical execution process is:

* The application invokes the ORM API.
* The ORM identifies the relevant model and database table.
* It constructs a query using the supplied conditions.
* It generates SQL and parameter values.
* The database driver sends the query.
* The database executes the statement.
* The driver returns the result.
* The ORM maps the returned values into an application representation.

A simplified generated SQL statement might be:

```sql
SELECT id, name, email
FROM users
WHERE id = $1
LIMIT 1;
```

The actual SQL depends on the ORM, database dialect, query options, and schema.

# 🗁 Models, Entities, and Tables

ORMs use application-level definitions to describe database structures.

Common terminology:

| Term | Meaning |
| --- | --- |
| Model | Application representation of a database structure |
| Entity | Object representing a persistent database record |
| Table | Relational database structure containing rows |
| Column | Individual attribute in a database table |
| Property | Application-level attribute |
| Primary key | Unique identifier for a record |
| Foreign key | Constraint connecting related tables |
| Repository | Object or interface responsible for data access |

Different ORMs use different terminology.

For example, Prisma defines models in a schema file, TypeORM uses entity classes, and Sequelize uses model definitions.

# 🗁 Model Mapping

Model mapping connects application properties to database columns.

Consider a database table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL,
    email_address VARCHAR(255) NOT NULL UNIQUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

An application may represent it as:

```typescript
interface User {
    id: bigint;
    fullName: string;
    emailAddress: string;
    createdAt: Date;
}
```

The ORM must understand that:

| Application property | Database column |
| --- | --- |
| `id` | `id` |
| `fullName` | `full_name` |
| `emailAddress` | `email_address` |
| `createdAt` | `created_at` |

Mapping can be configured through schemas, decorators, naming conventions, or explicit column definitions.

A good mapping strategy should consistently handle:

* Property names.
* Database column names.
* Database types.
* Default values.
* Nullability.
* Generated values.
* Constraints.
* Date and time conversion.

# 🗁 CRUD Operations

CRUD stands for Create, Read, Update, and Delete.

These are the four fundamental operations performed on persistent application data.

**Create**

Insert a new record.

```typescript
const user = await userRepository.save({
    name: "Alex",
    email: "alex@example.com"
});
```

Equivalent SQL:

```sql
INSERT INTO users (name, email)
VALUES ('Alex', 'alex@example.com')
RETURNING *;
```

**Read**

Retrieve existing records.

```typescript
const user = await userRepository.findOneBy({
    id: 10
});
```

Equivalent SQL:

```sql
SELECT *
FROM users
WHERE id = 10;
```

**Update**

Modify an existing record.

```typescript
await userRepository.update(
    { id: 10 },
    { name: "Alex Morgan" }
);
```

Equivalent SQL:

```sql
UPDATE users
SET name = 'Alex Morgan'
WHERE id = 10;
```

**Delete**

Remove an existing record.

```typescript
await userRepository.delete({
    id: 10
});
```

Equivalent SQL:

```sql
DELETE FROM users
WHERE id = 10;
```

The exact API and generated SQL vary by ORM.

# 🗁 Query Abstraction

An ORM provides APIs for constructing database queries without manually writing every SQL statement.

Common query operations include:

* Filtering.
* Sorting.
* Pagination.
* Selecting specific fields.
* Aggregation.
* Relationship loading.
* Grouping.
* Counting.
* Conditional operations.

For example:

```typescript
const users = await userRepository.find({
    where: {
        active: true
    },
    order: {
        createdAt: "DESC"
    },
    take: 20
});
```

The ORM translates these options into database-specific SQL.

However, complex queries may require query builders or raw SQL.

# 🗁 Query Builder

A query builder constructs SQL statements through a programming-language API.

It provides more direct control over query structure than many high-level ORM methods.

Conceptual example:

```typescript
const users = await db
    .selectFrom("users")
    .select(["id", "name", "email"])
    .where("active", "=", true)
    .orderBy("created_at", "desc")
    .limit(20)
    .execute();
```

Advantages include:

* More explicit SQL-like construction.
* Greater control over joins and conditions.
* Better support for complex query composition.
* Potentially strong compile-time type checking.
* Less reliance on entity lifecycle abstractions.

A query builder does not necessarily provide the complete model-management capabilities of an ORM.

# 🗁 Raw SQL

Raw SQL means executing SQL statements directly from application code.

Example:

```typescript
const result = await db.query(
    `
    SELECT
        department_id,
        COUNT(*) AS employee_count
    FROM employees
    GROUP BY department_id
    HAVING COUNT(*) > $1
    `,
    [5]
);
```

Raw SQL is useful when:

* A query is too complex for a convenient ORM API.
* Database-specific features are required.
* Performance needs precise SQL control.
* Specialized analytical queries are involved.
* The database provides functionality not fully exposed by the ORM.

Always use parameterized values rather than concatenating untrusted input into SQL.

# 🗁 Relationships in ORMs

Relational databases support relationships through primary keys and foreign keys.

ORMs expose these relationships through model or entity associations.

**One-to-One**

One record is associated with at most one record in another table.

Example: A user and a profile.

```text
User 1 -------- 1 Profile
```

**One-to-Many**

One record can be associated with multiple records in another table.

Example: A customer and orders.

```text
Customer 1 -------- N Orders
```

**Many-to-One**

Multiple records reference one record in another table.

Example: Multiple orders belong to one customer.

```text
Orders N -------- 1 Customer
```

**Many-to-Many**

Multiple records on both sides can be associated with each other.

Example: Students and courses.

```text
Students N -------- N Courses
```

A relational database generally implements many-to-many relationships through a junction table.

ORMs may hide some of the join operations, but the underlying relational structure still matters.

# 🗁 Relationship Loading Strategies

Loading relationships determines how an ORM retrieves related records.

**Eager Loading**

Related records are retrieved as part of the initial loading operation.

Example:

```typescript
const user = await userRepository.findOne({
    where: { id: 1 },
    relations: {
        orders: true
    }
});
```

The ORM may use a join or multiple queries.

Advantages:

* Related data is available immediately.
* Reduces repeated application-level queries.
* Useful when relationships are predictably required.

Disadvantages:

* May retrieve unnecessary data.
* Joins can produce large result sets.
* Multiple collection joins can multiply returned rows.

**Lazy Loading**

Related records are retrieved when the application accesses a relationship.

Conceptual example:

```typescript
const user = await userRepository.findOneBy({
    id: 1
});

const orders = await user.orders;
```

Advantages:

* Related data is loaded only when requested.
* Can avoid unnecessary relationship queries.

Disadvantages:

* May cause N+1 queries.
* Query execution can become less predictable.
* Some implementations rely on proxies or asynchronous properties.

**Explicit Loading**

The application requests related records through a separate query.

```typescript
const user = await userRepository.findOneBy({
    id: 1
});

const orders = await orderRepository.findBy({
    userId: user.id
});
```

This provides explicit control over when and how relationships are loaded.

# 🗁 The N+1 Query Problem

The N+1 query problem is a common ORM performance issue.

Suppose an application retrieves 100 users and then loads each user's orders individually.

```typescript
const users = await userRepository.find();

for (const user of users) {
    const orders = await orderRepository.findBy({
        userId: user.id
    });
}
```

The application may execute:

```text
1 query  -> Retrieve users
100 queries -> Retrieve orders for each user

Total: 101 queries
```

This increases database round trips and can significantly increase response latency.

A more efficient strategy may retrieve the related records in one operation:

```sql
SELECT
    u.id,
    u.name,
    o.id AS order_id,
    o.total
FROM users u
LEFT JOIN orders o
    ON o.user_id = u.id;
```

Another strategy is batch loading:

```sql
SELECT *
FROM orders
WHERE user_id IN (1, 2, 3, 4, 5);
```

The best approach depends on result size, relationship structure, and query requirements.

# 🗁 Identity Map and Unit of Work

Some ORMs use identity maps and unit-of-work patterns to coordinate persistent objects.

**Identity Map**

An identity map maintains a mapping between database identities and in-memory objects within a defined context.

Its purpose is to avoid creating multiple independently managed objects representing the same database record within that context.

Conceptual example:

```text
Database User ID: 10
       |
       v
Identity Map
       |
       v
Application User Object
```

If the same record is requested again within the same identity-map context, the ORM may return the existing managed object.

Identity-map scope and behavior differ between ORMs.

**Unit of Work**

The unit-of-work pattern tracks changes to managed objects and coordinates their persistence.

For example:

```text
Load User
   |
   v
Modify User Name
   |
   v
Track Changed Property
   |
   v
Flush Changes
   |
   v
Execute UPDATE
```

A unit of work can coordinate multiple inserts, updates, and deletes.

Not all ORMs use this pattern in the same way. Some primarily use explicit database operations rather than automatic change tracking.

# 🗁 Transactions in ORMs

Transactions group multiple database operations into a single logical unit.

Consider transferring money between two accounts.

```typescript
await database.transaction(async (tx) => {
    await tx.account.update({
        where: { id: 1 },
        data: {
            balance: { decrement: 100 }
        }
    });

    await tx.account.update({
        where: { id: 2 },
        data: {
            balance: { increment: 100 }
        }
    });
});
```

Both operations should succeed together or be rolled back together.

Important transaction concepts include:

* Atomicity.
* Consistency.
* Isolation.
* Durability.
* Commit.
* Rollback.
* Isolation levels.
* Locking.
* Deadlocks.

ORM transaction APIs are abstractions over database transaction mechanisms. They do not remove database-specific isolation and concurrency behavior.

# 🗁 Connection Pooling

Database connections are relatively expensive resources.

Opening a new connection for every application request can create unnecessary overhead and overwhelm the database.

A connection pool maintains reusable database connections.

```text
Application Requests
       |
       v
Connection Pool
       |
       +------ Connection 1
       |
       +------ Connection 2
       |
       +------ Connection 3
       |
       +------ Connection 4
       |
       v
Database Server
```

Applications acquire an available connection, execute operations, and return the connection to the pool.

Important configuration parameters include:

* Maximum pool size.
* Minimum pool size.
* Connection acquisition timeout.
* Idle connection timeout.
* Connection lifetime.
* Connection health checks.

Pool configuration should account for the total number of application instances and the database's connection capacity.

# 🗁 Schema Synchronization and Migrations

ORMs need a way to keep application models and database schemas consistent.

Two common approaches are synchronization and migrations.

**Schema Synchronization**

Some ORMs can compare entity definitions with the database and automatically apply schema changes.

This can be convenient during early development.

However, automatic synchronization can make production schema changes difficult to review and control.

**Migrations**

Migrations define explicit, version-controlled database changes.

Example:

```sql
ALTER TABLE users
ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'active';
```

Migration systems track which migration versions have been applied.

Migrations are generally preferable for controlled production deployments because changes can be reviewed, tested, and coordinated.

# 🗁 Type Safety

Type-safe ORMs integrate database schemas with programming-language type systems.

For example:

```typescript
interface User {
    id: number;
    name: string;
    email: string;
}
```

A type-aware database API may provide compile-time checks for:

* Column names.
* Property names.
* Query conditions.
* Insert values.
* Update values.
* Relationship definitions.
* Returned result types.

Type safety can reduce programming mistakes, but it does not guarantee that database data is valid.

Runtime validation and database constraints remain necessary.

# 🗁 Runtime Validation and Database Constraints

These three mechanisms solve related but different problems.

| Mechanism | Responsibility |
| --- | --- |
| Type checking | Detects invalid program structures during development |
| Runtime validation | Checks incoming data while the application runs |
| Database constraints | Enforces integrity at the database level |

For example, an application may validate an email address before inserting it.

```typescript
function validateEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}
```

The database should still enforce uniqueness when uniqueness is a business requirement:

```sql
ALTER TABLE users
ADD CONSTRAINT users_email_unique UNIQUE (email);
```

Application validation alone cannot reliably prevent concurrent requests from creating duplicate records.

# 🗁 ORM Security

ORMs often provide parameterized query interfaces, but developers must still use them correctly.

Unsafe SQL construction:

```typescript
const query = `
    SELECT *
    FROM users
    WHERE email = '${userInput}'
`;
```

If untrusted input is inserted directly into SQL, an attacker may alter the query structure.

Safe parameterized query:

```typescript
const result = await db.query(
    "SELECT * FROM users WHERE email = $1",
    [userInput]
);
```

Important security practices include:

* Prefer parameterized queries.
* Avoid unsafe raw-query APIs.
* Validate dynamic sort and filter fields against an allowlist.
* Use least-privilege database accounts.
* Keep database credentials outside source code.
* Avoid exposing SQL errors and sensitive query parameters.
* Review ORM-generated SQL for security-sensitive operations.

# 🗁 ORM Performance Optimization

ORM performance depends on both application behavior and database execution.

Important optimization techniques include:

**Select Only Required Fields**

Avoid retrieving entire records when the application needs only a few columns.

**Use Appropriate Relationship Loading**

Choose eager, lazy, explicit, or batch loading according to actual access patterns.

**Prevent N+1 Queries**

Measure query counts and batch related data retrieval.

**Use Bulk Operations**

Avoid sending one database request per record when a bulk operation is available and appropriate.

**Use Database Indexes**

Create indexes based on real filtering, joining, sorting, and uniqueness requirements.

**Use Appropriate Pagination**

Use keyset pagination for large or frequently changing datasets when it fits the access pattern.

**Inspect Generated SQL**

Use ORM query logging and database-native query plans to identify inefficient operations.

**Keep Transactions Short**

Avoid holding locks and connections longer than necessary.

# 🗁 When to Use an ORM

An ORM is useful when an application needs structured and reusable database access.

Common use cases include:

* Business applications.
* REST APIs.
* GraphQL services.
* E-commerce platforms.
* Content management systems.
* Administrative dashboards.
* Applications with complex relational models.
* Applications that benefit from generated types and migration workflows.

However, using an ORM is not mandatory.

Some applications use SQL directly because they require precise query control or have specialized database workloads.

# 🗁 ORM vs Query Builder vs Raw SQL

| Feature | ORM | Query Builder | Raw SQL |
| --- | --- | --- | --- |
| Abstraction | High | Medium | Low |
| Model mapping | Common | Usually limited | Manual |
| SQL control | Varies | High | Complete |
| Type safety | Tool-dependent | Tool-dependent | Driver-dependent |
| Relationship handling | Often built in | Explicit | Manual |
| Complex queries | Sometimes difficult | Flexible | Very flexible |
| Database-specific features | Tool-dependent | Often accessible | Direct access |
| Learning requirement | ORM concepts and SQL | SQL and query API | SQL |

A practical application may use all three approaches.

For example:

* ORM for standard CRUD operations.
* Query builder for complex filtering and joins.
* Raw SQL for specialized analytical queries.

# 🗁 Common ORM Mistakes

Avoid these common problems:

* Assuming ORM-generated SQL is always efficient.
* Ignoring SQL and database fundamentals.
* Loading unnecessary relationships.
* Creating N+1 queries.
* Using automatic schema synchronization in production without a controlled strategy.
* Treating TypeScript types as runtime validation.
* Ignoring database constraints.
* Performing large operations one record at a time.
* Keeping transactions open unnecessarily.
* Ignoring connection-pool configuration.
* Constructing SQL through unsafe string concatenation.
* Failing to test migrations.
* Assuming ORM methods behave identically across database engines.

# 🗁 Practical Exercise

Build a small database-backed application using an ORM of your choice.

Create the following entities:

```text
User
 |
 +---- id
 +---- name
 +---- email

Post
 |
 +---- id
 +---- title
 +---- content
 +---- user_id

Comment
 |
 +---- id
 +---- content
 +---- post_id
 +---- user_id
```

Implement the following requirements:

**Modeling**

* Define the three models or entities.
* Configure primary keys.
* Configure foreign keys.
* Define one-to-many and many-to-one relationships.
* Add a unique constraint for user email.

**CRUD Operations**

* Create a user.
* Create a post for that user.
* Add comments to the post.
* Retrieve a user by ID.
* Update a post.
* Delete a comment.

**Relationship Queries**

* Retrieve a user with their posts.
* Retrieve a post with its comments.
* Retrieve comments with their authors.

**Performance**

* Inspect the generated SQL.
* Identify any N+1 queries.
* Select only required columns.
* Compare relationship loading strategies.

**Transactions**

* Create a post and its initial comment in one transaction.
* Force an operation to fail and verify rollback behavior.

**Migrations**

* Create an initial migration.
* Add a new column.
* Apply the migration.
* Verify the resulting database schema.

# 🗁 Knowledge Check

* What problem does an ORM solve?
* What is object-relational impedance mismatch?
* What is the difference between a model and a database table?
* How does an ORM translate application operations into SQL?
* What is the difference between eager and lazy loading?
* What causes the N+1 query problem?
* What is an identity map?
* What is the unit-of-work pattern?
* Why do ORMs use database connection pools?
* How do migrations differ from automatic schema synchronization?
* Why does compile-time type safety not replace runtime validation?
* When should an application use raw SQL instead of an ORM API?

# 🗁 Key Takeaways

* An ORM maps application-level objects and operations to relational database structures and queries.
* Object-relational impedance mismatch explains the differences between object-oriented and relational data models.
* Models and entities describe how application structures correspond to database records.
* ORM abstractions simplify CRUD operations, relationships, and transactions.
* Query builders provide greater control over SQL construction.
* Raw SQL remains valuable for specialized and complex database operations.
* Relationship loading strategies can significantly affect query performance.
* The N+1 problem is one of the most common ORM performance issues.
* Database constraints and transactions remain essential regardless of ORM usage.
* Migrations provide a controlled approach to schema evolution.
* Developers should understand the SQL generated by their ORM.

# 🗁 Further Reading

* Martin Fowler — Patterns of Enterprise Application Architecture: <https://martinfowler.com/eaaCatalog/>
* Prisma Documentation: <https://www.prisma.io/docs>
* TypeORM Documentation: <https://typeorm.io/>
* Sequelize Documentation: <https://sequelize.org/docs/v6/>
* Drizzle ORM Documentation: <https://orm.drizzle.team/docs/overview>
* PostgreSQL Documentation: <https://www.postgresql.org/docs/>
