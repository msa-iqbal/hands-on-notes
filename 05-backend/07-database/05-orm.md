# Object-Relational Mapping (ORM)

Object-Relational Mapping (ORM) is a programming technique that allows developers to interact with relational databases using objects and application-level models instead of writing SQL for every database operation.

An ORM maps database tables to application classes or models, database rows to object instances, and table relationships to object relationships.

For example, consider a database table:

```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);
```

Without an ORM, a Node.js application might query it directly:

```typescript
const result = await pool.query(
  "SELECT * FROM users WHERE id = $1",
  [1]
);

const user = result.rows[0];
```

With an ORM, the application can use a model:

```typescript
const user = await prisma.user.findUnique({
  where: {
    id: 1,
  },
});
```

The ORM translates the application operation into database queries.

# 🗁 Why Use an ORM?

ORMs simplify common database operations and provide a consistent programming interface.

Important benefits include:

* Object-oriented database interaction.
* Reduced repetitive SQL.
* Model and schema management.
* Relationship handling.
* Query construction.
* Transaction support.
* Migration integration.
* Type safety in supported ORMs.
* Database abstraction.
* Easier integration with application architecture.

ORMs are particularly useful in applications with many entities and relationships.

However, they do not eliminate the need to understand SQL or database fundamentals.

# 🗁 How an ORM Works

An ORM translates application-level operations into database queries.

Consider this operation:

```typescript
const user = await prisma.user.findUnique({
  where: {
    id: 1,
  },
});
```

The ORM performs several internal steps:

```text
Application Code
       |
       v
ORM Client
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
Database Server
       |
       v
Query Result
       |
       v
ORM Mapping
       |
       v
Application Object
```

The application receives structured data instead of directly managing SQL query results.

The exact execution process depends on the ORM.

# 🗁 ORM Components

Most ORMs provide several common components.

**Models or Entities**

Represent database tables or domain objects.

**Fields or Columns**

Represent individual database columns.

**Relationships**

Represent associations between entities.

**Query API**

Provides methods for reading and modifying records.

**Migrations**

Manage database schema changes.

**Transactions**

Group multiple database operations into one logical unit.

**Database Client**

Manages database connections and query execution.

# 🗁 Popular Node.js ORMs

Several ORM solutions are commonly used in Node.js applications.

| ORM | Main Characteristics |
| --- | --- |
| Prisma | Type-safe client, schema-driven workflow, migration tooling |
| TypeORM | Entity-based modeling, decorators, repositories, Active Record and Data Mapper patterns |
| Sequelize | Mature ORM with model definitions and association support |
| MikroORM | TypeScript-oriented ORM with identity map and Unit of Work |
| Drizzle ORM | Lightweight, SQL-oriented, TypeScript-first database toolkit |

Drizzle is often described as a TypeScript ORM or SQL-like ORM toolkit. Its API stays relatively close to SQL compared with traditional object-centric ORMs.

# 🗁 ORM vs Raw SQL

Raw SQL gives developers direct control over database queries.

ORMs provide higher-level abstractions.

Example using raw SQL:

```typescript
const result = await pool.query(
  `
    SELECT id, name, email
    FROM users
    WHERE id = $1
  `,
  [1]
);

const user = result.rows[0];
```

Example using Prisma:

```typescript
const user = await prisma.user.findUnique({
  where: {
    id: 1,
  },
  select: {
    id: true,
    name: true,
    email: true,
  },
});
```

Comparison:

| Feature | Raw SQL | ORM |
| --- | --- | --- |
| Query control | Direct | Abstracted |
| SQL knowledge | Required | Still valuable |
| Boilerplate | Can be higher | Often lower |
| Type safety | Depends on tooling | Often integrated |
| Complex queries | Full SQL control | Depends on ORM capabilities |
| Portability | Database-specific SQL | Varies by ORM |
| Performance tuning | Direct control | Requires understanding generated SQL |
| Relationships | Explicit joins | Often modeled through relations |

Neither approach is universally better.

Many production applications use both.

# 🗁 Understanding Prisma

Prisma is a popular TypeScript-oriented ORM.

It provides:

* Prisma Schema Language.
* Generated Prisma Client.
* Database migrations.
* Type-safe queries.
* Relationship modeling.
* Transaction support.
* Database introspection.

# 🗁 Installing Prisma

Create a Node.js project:

```bash
npm init -y
```

Install Prisma:

```bash
npm install prisma --save-dev
npm install @prisma/client
```

Initialize Prisma:

```bash
npx prisma init
```

This creates a Prisma configuration structure and schema file.

For a PostgreSQL project, configure the database connection through an environment variable.

Example `.env`:

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/my_database"
```

Keep real database credentials out of version control.

# 🗁 Defining a Prisma Model

Prisma models describe database entities.

Example `schema.prisma`:

```prisma
model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  createdAt DateTime @default(now())
}
```

This model defines a user entity.

Field attributes:

| Attribute | Purpose |
| --- | --- |
| `@id` | Defines the primary key |
| `@default()` | Defines a default value |
| `@unique` | Enforces uniqueness |
| `@relation` | Defines a relationship |
| `@@index` | Defines an index |
| `@@unique` | Defines a compound unique constraint |
| `@@map` | Maps a model to a database table name |
| `@map` | Maps a field to a database column name |

# 🗁 Generating Prisma Client

After defining models, generate the client:

```bash
npx prisma generate
```

The generated client provides model-specific methods and TypeScript types.

Example:

```typescript
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

const users = await prisma.user.findMany();
```

Prisma Client provides methods based on the models defined in the schema.

Follow the generator configuration appropriate to the Prisma version and project setup.

# 🗁 Creating Records

Use `create()` to insert a record.

```typescript
const user = await prisma.user.create({
  data: {
    name: "Muhammad",
    email: "muhammad@example.com",
  },
});
```

The returned object contains the created record.

# 🗁 Reading Records

Prisma provides several methods for retrieving data.

Find all records:

```typescript
const users = await prisma.user.findMany();
```

Find one record:

```typescript
const user = await prisma.user.findUnique({
  where: {
    id: 1,
  },
});
```

Find the first matching record:

```typescript
const user = await prisma.user.findFirst({
  where: {
    name: "Muhammad",
  },
});
```

Select specific fields:

```typescript
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,
  },
});
```

Filtering:

```typescript
const users = await prisma.user.findMany({
  where: {
    name: {
      contains: "Muhammad",
    },
  },
});
```

# 🗁 Updating Records

Use `update()` to modify an existing record.

```typescript
const user = await prisma.user.update({
  where: {
    id: 1,
  },
  data: {
    name: "Updated Name",
  },
});
```

For updating multiple records:

```typescript
const result = await prisma.user.updateMany({
  where: {
    name: "Guest",
  },
  data: {
    name: "Customer",
  },
});
```

The result includes the number of affected records.

# 🗁 Deleting Records

Delete one record:

```typescript
await prisma.user.delete({
  where: {
    id: 1,
  },
});
```

Delete multiple records:

```typescript
await prisma.user.deleteMany({
  where: {
    name: "Guest",
  },
});
```

Be careful with broad deletion conditions.

An omitted or incorrect filter can affect more records than intended.

# 🗁 Database Relationships in Prisma

ORMs allow developers to model relationships between entities.

Common relationship types include:

* One-to-one.
* One-to-many.
* Many-to-many.

# 🗁 One-to-One Relationship

A one-to-one relationship means one record in a table is associated with at most one record in another table.

Example:

```prisma
model User {
  id      Int      @id @default(autoincrement())
  email   String   @unique
  profile Profile?
}

model Profile {
  id     Int    @id @default(autoincrement())
  bio    String?
  userId Int    @unique
  user   User   @relation(fields: [userId], references: [id])
}
```

One user can have one profile.

The unique constraint on `userId` enforces the one-to-one relationship.

# 🗁 One-to-Many Relationship

A one-to-many relationship allows one record to be associated with multiple records in another table.

Example:

```prisma
model User {
  id     Int     @id @default(autoincrement())
  name   String
  posts  Post[]
}

model Post {
  id       Int    @id @default(autoincrement())
  title    String
  authorId Int
  author   User   @relation(fields: [authorId], references: [id])
}
```

One user can have multiple posts.

Each post belongs to one user.

# 🗁 Many-to-Many Relationship

A many-to-many relationship allows multiple records on both sides to be associated with one another.

Example:

```prisma
model Student {
  id      Int      @id @default(autoincrement())
  name    String
  courses Course[]
}

model Course {
  id       Int       @id @default(autoincrement())
  title    String
  students Student[]
}
```

Prisma can manage an implicit join table for this relation.

When the relationship needs additional fields, use an explicit join model.

Example:

```prisma
model Student {
  id          Int                @id @default(autoincrement())
  name        String
  enrollments CourseEnrollment[]
}

model Course {
  id          Int                @id @default(autoincrement())
  title       String
  enrollments CourseEnrollment[]
}

model CourseEnrollment {
  studentId  Int
  courseId   Int
  enrolledAt DateTime @default(now())

  student Student @relation(fields: [studentId], references: [id])
  course  Course  @relation(fields: [courseId], references: [id])

  @@id([studentId, courseId])
}
```

The explicit model allows additional information such as enrollment date and status.

# 🗁 Loading Related Records

ORMs provide ways to retrieve related records.

Example:

```typescript
const users = await prisma.user.findMany({
  include: {
    posts: true,
  },
});
```

This retrieves users along with their posts.

Select specific related fields:

```typescript
const users = await prisma.user.findMany({
  select: {
    id: true,
    name: true,
    posts: {
      select: {
        id: true,
        title: true,
      },
    },
  },
});
```

Use `include` or nested `select` according to the data the application actually needs.

Avoid retrieving large related collections unnecessarily.

# 🗁 Filtering and Sorting

Prisma supports filtering and sorting through structured query options.

Filtering:

```typescript
const users = await prisma.user.findMany({
  where: {
    email: {
      endsWith: "@example.com",
    },
  },
});
```

Multiple conditions:

```typescript
const users = await prisma.user.findMany({
  where: {
    AND: [
      {
        name: {
          contains: "Muhammad",
        },
      },
      {
        email: {
          endsWith: "@example.com",
        },
      },
    ],
  },
});
```

Sorting:

```typescript
const users = await prisma.user.findMany({
  orderBy: {
    createdAt: "desc",
  },
});
```

Multiple sorting conditions:

```typescript
const users = await prisma.user.findMany({
  orderBy: [
    {
      createdAt: "desc",
    },
    {
      name: "asc",
    },
  ],
});
```

# 🗁 Pagination with an ORM

Pagination limits the number of records returned by a query.

Prisma supports offset-based and cursor-based pagination.

Offset-based pagination:

```typescript
const users = await prisma.user.findMany({
  skip: 20,
  take: 10,
});
```

This skips the first 20 records and returns up to 10 records.

Cursor-based pagination:

```typescript
const users = await prisma.user.findMany({
  take: 10,
  cursor: {
    id: 20,
  },
  skip: 1,
  orderBy: {
    id: "asc",
  },
});
```

Cursor pagination is often more efficient for navigating large datasets when the cursor is supported by a stable ordering.

For reliable pagination, use a deterministic sort order, preferably with a unique tie-breaker.

# 🗁 Transactions with Prisma

Prisma supports transactions for grouping multiple database operations.

Interactive transaction:

```typescript
const result = await prisma.$transaction(
  async (tx) => {
    const order = await tx.order.create({
      data: {
        userId: 1,
        status: "pending",
      },
    });

    await tx.inventory.update({
      where: {
        productId: 10,
      },
      data: {
        quantity: {
          decrement: 1,
        },
      },
    });

    return order;
  }
);
```

If an operation fails, the transaction is rolled back.

Prisma also supports sequential transactions:

```typescript
const [users, posts] = await prisma.$transaction([
  prisma.user.findMany(),
  prisma.post.findMany(),
]);
```

Use interactive transactions when later operations depend on the results of earlier operations.

Keep interactive transactions short and avoid external network calls inside them.

# 🗁 Understanding TypeORM

TypeORM is an ORM for TypeScript and JavaScript applications.

It supports:

* Entity-based database modeling.
* Decorators.
* Repositories.
* Entity managers.
* Relations.
* Query builders.
* Transactions.
* Migrations.
* Multiple database drivers.

TypeORM supports both Active Record and Data Mapper patterns.

# 🗁 Installing TypeORM

Install TypeORM and the PostgreSQL driver:

```bash
npm install typeorm reflect-metadata pg
```

Configure TypeScript decorators and metadata in the project configuration when using decorator-based entities.

Example compiler settings:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

# 🗁 Defining TypeORM Entities

An entity represents a database table.

Example:

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
} from "typeorm";

@Entity("users")
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 100 })
  name: string;

  @Column({
    unique: true,
    length: 255,
  })
  email: string;

  @CreateDateColumn()
  createdAt: Date;
}
```

Important decorators:

| Decorator | Purpose |
| --- | --- |
| `@Entity()` | Defines an entity |
| `@PrimaryGeneratedColumn()` | Defines an auto-generated primary key |
| `@Column()` | Defines a database column |
| `@CreateDateColumn()` | Automatically manages creation timestamps |
| `@UpdateDateColumn()` | Automatically manages update timestamps |
| `@OneToOne()` | Defines a one-to-one relation |
| `@OneToMany()` | Defines a one-to-many relation |
| `@ManyToOne()` | Defines a many-to-one relation |
| `@ManyToMany()` | Defines a many-to-many relation |
| `@JoinColumn()` | Defines a relation's owning join column |
| `@JoinTable()` | Defines a many-to-many junction table |

# 🗁 Configuring a TypeORM Data Source

TypeORM uses a `DataSource` to configure database connectivity.

Example:

```typescript
import "reflect-metadata";

import { DataSource } from "typeorm";
import { User } from "./entities/User.js";

export const AppDataSource = new DataSource({
  type: "postgres",
  url: process.env.DATABASE_URL,
  entities: [User],
  migrations: ["dist/migrations/*.js"],
  synchronize: false,
});
```

Initialize the connection:

```typescript
await AppDataSource.initialize();
```

For production environments, use migrations rather than enabling automatic schema synchronization.

# 🗁 TypeORM Repositories

Repositories provide an abstraction for working with individual entities.

Example:

```typescript
const userRepository =
  AppDataSource.getRepository(User);
```

Create:

```typescript
const user = userRepository.create({
  name: "Muhammad",
  email: "muhammad@example.com",
});

await userRepository.save(user);
```

Find:

```typescript
const users = await userRepository.find();
```

Find by ID:

```typescript
const user = await userRepository.findOneBy({
  id: 1,
});
```

Update:

```typescript
await userRepository.update(
  { id: 1 },
  { name: "Updated Name" }
);
```

Delete:

```typescript
await userRepository.delete({
  id: 1,
});
```

Repositories help separate persistence operations from business logic.

# 🗁 TypeORM Query Builder

Query Builder provides a more flexible way to construct database queries.

Example:

```typescript
const users = await AppDataSource
  .getRepository(User)
  .createQueryBuilder("user")
  .where("user.name = :name", {
    name: "Muhammad",
  })
  .orderBy("user.createdAt", "DESC")
  .getMany();
```

It is useful for:

* Complex filtering.
* Joins.
* Aggregations.
* Subqueries.
* Conditional query construction.

Use parameterized values rather than inserting untrusted user input directly into SQL fragments.

# 🗁 TypeORM Relations

TypeORM supports relationship mapping through decorators.

One-to-many example:

```typescript
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @OneToMany(() => Post, (post) => post.author)
  posts: Post[];
}

@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @ManyToOne(() => User, (user) => user.posts)
  author: User;
}
```

The `ManyToOne` side normally owns the foreign key.

Load relations:

```typescript
const users = await userRepository.find({
  relations: {
    posts: true,
  },
});
```

For complex loading requirements, Query Builder can provide more control.

# 🗁 Active Record vs Data Mapper

These are two different persistence patterns.

**Active Record**

Entities contain methods that perform database operations.

Example:

```typescript
const user = new User();

user.name = "Muhammad";
user.email = "muhammad@example.com";

await user.save();
```

The entity itself participates in persistence.

**Data Mapper**

Entities represent data, while repositories or entity managers handle persistence.

Example:

```typescript
const user = userRepository.create({
  name: "Muhammad",
  email: "muhammad@example.com",
});

await userRepository.save(user);
```

Comparison:

| Active Record | Data Mapper |
| --- | --- |
| Persistence methods live on entities | Persistence is handled externally |
| Simple for small applications | Suitable for layered architectures |
| Entity is coupled to persistence | Domain objects can remain independent |
| Often straightforward | Supports stronger separation of concerns |

TypeORM supports both patterns.

# 🗁 Understanding Sequelize

Sequelize is a mature ORM for Node.js.

It supports several relational databases and provides:

* Model definitions.
* Associations.
* Query operators.
* Transactions.
* Hooks.
* Migrations through Sequelize CLI.
* Raw SQL queries.

# 🗁 Installing Sequelize

Install Sequelize and the PostgreSQL driver:

```bash
npm install sequelize pg pg-hstore
```

Create a Sequelize connection:

```typescript
import { Sequelize } from "sequelize";

export const sequelize = new Sequelize(
  process.env.DATABASE_URL!,
  {
    dialect: "postgres",
    logging: false,
  }
);
```

Test the connection:

```typescript
await sequelize.authenticate();
```

# 🗁 Defining Sequelize Models

Example:

```typescript
import {
  Model,
  DataTypes,
} from "sequelize";

import { sequelize } from "./database.js";

export class User extends Model {}

User.init(
  {
    id: {
      type: DataTypes.BIGINT,
      autoIncrement: true,
      primaryKey: true,
    },

    name: {
      type: DataTypes.STRING(100),
      allowNull: false,
    },

    email: {
      type: DataTypes.STRING(255),
      allowNull: false,
      unique: true,
    },
  },
  {
    sequelize,
    modelName: "User",
    tableName: "users",
    timestamps: true,
  }
);
```

# 🗁 Sequelize CRUD Operations

Create:

```typescript
const user = await User.create({
  name: "Muhammad",
  email: "muhammad@example.com",
});
```

Read:

```typescript
const users = await User.findAll();
```

Find one:

```typescript
const user = await User.findByPk(1);
```

Update:

```typescript
await User.update(
  {
    name: "Updated Name",
  },
  {
    where: {
      id: 1,
    },
  }
);
```

Delete:

```typescript
await User.destroy({
  where: {
    id: 1,
  },
});
```

# 🗁 Understanding Drizzle ORM

Drizzle ORM is a lightweight, TypeScript-first database toolkit.

It provides a SQL-like query API and emphasizes explicit query construction.

Install Drizzle and the PostgreSQL driver:

```bash
npm install drizzle-orm pg
npm install -D drizzle-kit
```

Define a schema:

```typescript
import {
  pgTable,
  serial,
  varchar,
} from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),

  name: varchar("name", {
    length: 100,
  }).notNull(),

  email: varchar("email", {
    length: 255,
  }).notNull().unique(),
});
```

Create a database client:

```typescript
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

export const db = drizzle({ client: pool });
```

Query records:

```typescript
import { eq } from "drizzle-orm";

const user = await db
  .select()
  .from(users)
  .where(eq(users.id, 1));
```

Insert:

```typescript
await db.insert(users).values({
  name: "Muhammad",
  email: "muhammad@example.com",
});
```

Update:

```typescript
await db
  .update(users)
  .set({
    name: "Updated Name",
  })
  .where(eq(users.id, 1));
```

Delete:

```typescript
await db
  .delete(users)
  .where(eq(users.id, 1));
```

Drizzle keeps query construction relatively close to SQL while providing TypeScript inference.

# 🗁 ORM and Database Migrations

ORMs commonly integrate with migration tools.

For example:

| ORM | Migration Approach |
| --- | --- |
| Prisma | Prisma Migrate |
| TypeORM | TypeORM Migration API and CLI |
| Sequelize | Sequelize CLI |
| Drizzle | Drizzle Kit |
| MikroORM | MikroORM migration tooling |

A typical workflow is:

```text
Define or Modify Models
         |
         v
Generate Migration
         |
         v
Review Migration SQL
         |
         v
Apply Migration
         |
         v
Regenerate Client if Required
         |
         v
Use Updated Models
```

Migration workflows differ between ORMs.

Some generate migrations from schema differences, while others expect developers to write migration operations manually.

# 🗁 ORM Transactions

ORMs provide transaction APIs for grouping database operations.

Example using TypeORM:

```typescript
await AppDataSource.transaction(
  async (manager) => {
    const user = await manager.save(User, {
      name: "Muhammad",
      email: "muhammad@example.com",
    });

    await manager.insert("audit_logs", {
      action: "user.created",
      userId: user.id,
    });
  }
);
```

All operations must use the transaction-provided manager.

Using a global repository or manager inside the callback can execute queries outside the transaction.

This is an important ORM transaction pitfall.

# 🗁 ORM Performance

ORMs can generate inefficient SQL if queries are not designed carefully.

Important performance concerns include:

* Excessive database queries.
* Unnecessary relation loading.
* Large result sets.
* Inefficient joins.
* Missing indexes.
* N+1 query problems.
* Expensive object hydration.
* Excessive database round trips.

Understanding the generated SQL is essential for optimizing ORM-backed applications.

# 🗁 The N+1 Query Problem

The N+1 problem occurs when an application executes one query to retrieve a collection and then executes another query for each record.

Example:

```typescript
const users = await prisma.user.findMany();

for (const user of users) {
  const posts = await prisma.post.findMany({
    where: {
      authorId: user.id,
    },
  });
}
```

If there are 100 users, the application may execute:

```text
1 query to retrieve users
100 queries to retrieve posts

Total: 101 queries
```

This creates unnecessary database round trips.

A better approach retrieves related records together:

```typescript
const users = await prisma.user.findMany({
  include: {
    posts: true,
  },
});
```

The ORM can use joins or separate optimized queries depending on its implementation and configuration.

# 🗁 Eager Loading vs Lazy Loading

These are two approaches to loading related records.

**Eager Loading**

Related records are loaded as part of the original retrieval operation or through additional queries managed by the ORM.

Example:

```typescript
const users = await prisma.user.findMany({
  include: {
    posts: true,
  },
});
```

**Lazy Loading**

Related records are retrieved when the relationship is accessed.

Some ORMs support lazy loading through proxies or explicit relation loaders.

Example concept:

```typescript
const posts = await user.posts;
```

Lazy loading can be convenient, but accessing relationships inside loops can produce N+1 queries.

Explicit loading is often easier to reason about in backend services.

# 🗁 ORM Security

ORMs generally provide parameterized query mechanisms, but developers must still protect database operations.

Important practices include:

* Validate input before querying.
* Use parameterized queries.
* Avoid interpolating untrusted values into raw SQL.
* Restrict database permissions.
* Avoid exposing sensitive fields.
* Use explicit field selection.
* Protect against mass assignment.
* Apply authorization before modifying records.
* Review dynamically constructed queries.

Unsafe raw SQL example:

```typescript
const query = `
  SELECT *
  FROM users
  WHERE email = '${email}'
`;
```

A malicious value could change the meaning of the query.

Safer parameterized query:

```typescript
const result = await pool.query(
  `
    SELECT *
    FROM users
    WHERE email = $1
  `,
  [email]
);
```

ORM query APIs normally parameterize values, but raw query escape hatches require careful handling.

# 🗁 Mass Assignment

Mass assignment occurs when an application directly accepts user-controlled properties and passes them into a database update.

Unsafe example:

```typescript
await prisma.user.update({
  where: {
    id: userId,
  },
  data: request.body,
});
```

The request might contain fields the user should not be allowed to modify.

For example:

```json
{
  "name": "Updated Name",
  "role": "admin",
  "isVerified": true
}
```

Use explicit field selection:

```typescript
await prisma.user.update({
  where: {
    id: userId,
  },
  data: {
    name: request.body.name,
  },
});
```

Input DTOs or validation schemas can help enforce which fields are writable.

# 🗁 ORM Abstraction Trade-Offs

ORMs simplify database access but introduce abstraction layers.

Potential drawbacks include:

* Learning ORM-specific APIs.
* Complex generated SQL.
* Reduced visibility into database execution.
* Performance overhead from object mapping.
* Limitations in advanced SQL features.
* Database-specific behavior hidden behind abstractions.
* More complicated debugging in some situations.
* ORM-specific migration workflows.

An ORM does not automatically make queries efficient or portable.

Database indexes, constraints, isolation levels, query plans, and SQL fundamentals remain important.

# 🗁 When to Use an ORM

An ORM is often appropriate when:

* The application contains many relational entities.
* Standard CRUD operations dominate.
* Type-safe database interaction is valuable.
* Relationships are frequently used.
* The team prefers model-based persistence.
* Migration integration is useful.
* Development speed is important.

Raw SQL or a SQL-oriented query builder may be preferable when:

* Queries require advanced database features.
* Performance must be tightly controlled.
* Complex reporting queries are common.
* Database-specific functionality is important.
* The ORM generates inefficient queries.

A hybrid approach is often the most practical choice.

# 🗁 ORM Best Practices

* Understand the underlying relational database.
* Learn SQL alongside ORM APIs.
* Define explicit relationships and constraints.
* Use migrations for schema changes.
* Avoid automatic production schema synchronization.
* Select only the fields required by the application.
* Avoid unnecessary relation loading.
* Watch for N+1 queries.
* Inspect generated SQL for complex operations.
* Use transactions for related database changes.
* Use the transaction-scoped manager or client.
* Validate and authorize input before persistence.
* Avoid mass assignment.
* Use parameterized raw SQL.
* Manage database clients and connection pools properly.
* Benchmark performance using realistic data.
* Keep persistence concerns separate from business logic where appropriate.

# 🗁 Key Takeaways

* ORM stands for Object-Relational Mapping.
* ORMs map application models to relational database structures.
* Prisma, TypeORM, Sequelize, MikroORM, and Drizzle are common Node.js database tools.
* ORMs provide query APIs, relationship handling, and migration integration.
* Prisma offers a generated TypeScript client.
* TypeORM supports entity-based persistence and repositories.
* Sequelize provides model-based database interaction.
* Drizzle provides a SQL-oriented TypeScript API.
* ORMs do not replace SQL knowledge.
* The N+1 problem can create unnecessary database queries.
* Transactions must use the correct transaction-scoped client or manager.
* Raw SQL remains valuable for complex and performance-sensitive operations.
* Good ORM usage requires database knowledge, query inspection, and performance testing.

# 🗁 Practical Exercises

* Install Prisma in a Node.js project.
* Define a user model.
* Generate Prisma Client.
* Perform create, read, update, and delete operations.
* Define one-to-one relationships.
* Define one-to-many relationships.
* Define many-to-many relationships.
* Query related records using `include`.
* Implement filtering and sorting.
* Implement offset and cursor pagination.
* Create a transaction involving multiple tables.
* Generate and apply Prisma migrations.
* Repeat basic CRUD operations using TypeORM.
* Implement a repository-based service.
* Create a Query Builder query.
* Implement a Sequelize model.
* Create a basic Drizzle schema.
* Reproduce an N+1 query problem.
* Fix the N+1 problem through relation loading.
* Inspect generated SQL and compare it with raw SQL.
* Benchmark ORM queries against equivalent SQL queries.
* Build a small REST API using an ORM and a relational database.

# 🗁 Further Reading

* [Prisma Documentation](https://www.prisma.io/docs)
* [TypeORM Documentation](https://typeorm.io/)
* [Sequelize Documentation](https://sequelize.org/docs/v6/)
* [MikroORM Documentation](https://mikro-orm.io/docs)
* [Drizzle ORM Documentation](https://orm.drizzle.team/docs/overview)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/current/)
* [Martin Fowler — Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html)
* [Martin Fowler — Active Record](https://martinfowler.com/eaaCatalog/activeRecord.html)
