# Prisma ORM

Prisma is a modern ORM for JavaScript and TypeScript applications. It provides type-safe database access, schema modeling, migration management, and database development tools.

It is particularly popular in Node.js and TypeScript ecosystems because its generated client provides autocomplete and compile-time type checking for database operations.

Prisma supports relational databases and MongoDB, with capabilities depending on the Prisma version and database provider.

# 🗁 What Is Prisma?

<text></text>

Prisma ORM is an open-source database toolkit consisting of several major components.

| Component | Purpose |
| --- | --- |
| Prisma Schema | Defines application data models and database structure |
| Prisma Client | Provides a generated, type-safe database API |
| Prisma Migrate | Manages database schema migrations |
| Prisma Studio | Provides a graphical interface for viewing and editing data |
| Prisma CLI | Provides commands for generating clients, managing schemas, and working with databases |

Prisma reduces repetitive database-access code while allowing developers to work with relational data through familiar TypeScript objects.

Official documentation: <https://www.prisma.io/docs/orm/v7>

# 🗁 Prisma Architecture

A typical Prisma application follows this architecture:

```text
Node.js Application
        |
        v
Application Services
        |
        v
Prisma Client
        |
        v
Query Engine / Query Processing
        |
        v
Database Driver Adapter
        |
        v
Connection Pool / Driver
        |
        v
Database Server
```

The application communicates with Prisma Client through generated TypeScript APIs.

Prisma Client translates those operations into database queries. The database adapter provides connectivity to the selected database driver.

The exact internal implementation depends on the Prisma version and deployment configuration.

# 🗁 Prisma Version and Compatibility

Prisma's major versions can introduce changes to schema configuration, client generation, database connectivity, and migration workflows.

For this tutorial, the examples use **Prisma ORM 7**, which remains a supported stable version.

Prisma ORM 8 is currently a release candidate as of November 27, 2026. It introduces a different contract and query API, so Prisma 7 examples should not be copied directly into a Prisma 8 project.

For a Prisma 7 project, install and keep both packages on version 7:

```bash
npm install @prisma/client@7
npm install -D prisma@7
```

Check installed versions:

```bash
npm ls prisma @prisma/client
```

Use the version-specific documentation:

<https://www.prisma.io/docs/orm/v7>

For Prisma 8 release information:

<https://www.prisma.io/docs/orm/release-status>

# 🗁 Prerequisites

Before starting, prepare:

* Node.js.
* npm, pnpm, Yarn, or Bun.
* TypeScript fundamentals.
* Basic SQL knowledge.
* A relational database such as PostgreSQL.
* An existing Node.js project.

The examples in this document use:

* Node.js.
* TypeScript.
* PostgreSQL.
* Prisma ORM 7.
* npm.

# 🗁 Project Setup

Create a Node.js project:

```bash
mkdir prisma-demo
cd prisma-demo

npm init -y
```

Install TypeScript and development dependencies:

```bash
npm install -D typescript tsx @types/node
```

Initialize TypeScript:

```bash
npx tsc --init
```

Install Prisma 7:

```bash
npm install @prisma/client@7
npm install -D prisma@7
```

Prisma 7 uses an ESM-oriented generated client and requires a database driver adapter for direct database connections.

Configure the project as an ES module application.

In `package.json`:

```json
{
  "type": "module",
  "scripts": {
    "dev": "tsx src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "db:generate": "prisma generate",
    "db:migrate": "prisma migrate dev",
    "db:studio": "prisma studio"
  }
}
```

A suggested project structure:

```text
prisma-demo/
|
+-- prisma/
|   |
|   +-- schema.prisma
|   |
|   +-- migrations/
|
+-- src/
|   |
|   +-- generated/
|   |
|   +-- lib/
|   |   |
|   |   +-- prisma.ts
|   |
|   +-- index.ts
|
+-- .env
+-- .gitignore
+-- package.json
+-- tsconfig.json
+-- prisma.config.ts
```

The generated client directory is configurable. Keep generated output separate from handwritten application code.

# 🗁 Initialize Prisma

Initialize Prisma with PostgreSQL:

```bash
npx prisma init --datasource-provider postgresql
```

The command prepares the Prisma schema and related configuration files.

Prisma 7 uses `prisma.config.ts` to configure the database connection URL.

Example project structure after initialization:

```text
prisma-demo/
|
+-- prisma/
|   |
|   +-- schema.prisma
|
+-- prisma.config.ts
+-- .env
```

# 🗁 Database Configuration

Create a PostgreSQL database:

```sql
CREATE DATABASE prisma_demo;
```

Configure the connection string in `.env`:

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/prisma_demo?schema=public"
```

Replace the credentials and database name with the values for your environment.

The connection URL contains:

| Component | Example |
| --- | --- |
| Protocol | `postgresql://` |
| Username | `postgres` |
| Password | `password` |
| Host | `localhost` |
| Port | `5432` |
| Database | `prisma_demo` |
| Schema | `public` |

Keep `.env` out of version control.

Example `.gitignore`:

```gitignore
node_modules/
dist/
.env
```

# 🗁 Prisma Configuration File

In Prisma 7, configure the datasource URL through `prisma.config.ts`.

```typescript
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
    schema: "prisma/schema.prisma",

    migrations: {
        path: "prisma/migrations"
    },

    datasource: {
        url: env("DATABASE_URL")
    }
});
```

The configuration file defines:

* Prisma schema location.
* Migration directory.
* Database connection URL.

This separation is important when following Prisma 7 documentation.

# 🗁 Prisma Schema Language

Prisma Schema Language (PSL) is a declarative language used to describe application models and their database mappings.

The schema typically contains three main sections:

* Generator configuration.
* Datasource configuration.
* Data model definitions.

Example:

```prisma
generator client {
    provider = "prisma-client"
    output   = "../src/generated/prisma"
}

datasource db {
    provider = "postgresql"
}
```

The generator specifies the Prisma Client generation configuration.

The datasource identifies the database provider.

The connection URL is configured separately in `prisma.config.ts`.

# 🗁 Defining Models

A Prisma model represents a database entity.

Consider a simple user model:

```prisma
model User {
    id        Int      @id @default(autoincrement())
    name      String
    email     String   @unique
    createdAt DateTime @default(now())
}
```

Prisma maps this model to a database table.

| Prisma field | Meaning |
| --- | --- |
| `id` | Primary key |
| `@id` | Primary-key constraint |
| `@default(autoincrement())` | Automatically generated identifier |
| `String` | String data type |
| `@unique` | Unique constraint |
| `DateTime` | Date and time data type |
| `@default(now())` | Database-level default timestamp |

By default, Prisma models map to database tables and model fields map to columns.

# 🗁 Prisma Scalar Types

Prisma provides several scalar types.

| Prisma type | Typical purpose |
| --- | --- |
| `String` | Text values |
| `Boolean` | True or false |
| `Int` | Integer |
| `BigInt` | Large integer |
| `Float` | Floating-point number |
| `Decimal` | Precise decimal values |
| `DateTime` | Date and time |
| `Json` | JSON data |
| `Bytes` | Binary data |

Database-native types can also be configured when supported by the provider.

For PostgreSQL:

```prisma
model Product {
    id          Int      @id @default(autoincrement())
    name        String   @db.VarChar(150)
    description String?
    price       Decimal  @db.Decimal(12, 2)
    createdAt   DateTime @default(now()) @db.Timestamptz(6)
}
```

The `@db` attribute allows explicit database-native type mapping.

# 🗁 Optional and Required Fields

Prisma uses `?` to indicate an optional field.

```prisma
model User {
    id       Int     @id @default(autoincrement())
    name     String
    email    String  @unique
    phone    String?
    address  String?
}
```

Here:

* `name` is required.
* `email` is required.
* `phone` is optional.
* `address` is optional.

For relational databases, optional fields normally map to nullable columns.

The distinction between optional fields and default values is important.

```prisma
model User {
    id     Int     @id @default(autoincrement())
    name   String
    active Boolean @default(true)
}
```

The `active` field is required but has a default value.

# 🗁 Field Attributes

Prisma uses attributes to define constraints, mappings, and behavior.

| Attribute | Purpose |
| --- | --- |
| `@id` | Primary key |
| `@unique` | Unique field constraint |
| `@default()` | Default value |
| `@updatedAt` | Automatically updates timestamp through Prisma Client writes |
| `@map()` | Maps a field to a database column name |
| `@db.*` | Specifies a native database type |

Example:

```prisma
model User {
    id        Int      @id @default(autoincrement())
    fullName  String   @map("full_name")
    email     String   @unique
    createdAt DateTime @default(now()) @map("created_at")
    updatedAt DateTime @updatedAt @map("updated_at")

    @@map("users")
}
```

The model is called `User` in Prisma, while its database table is named `users`.

The field `fullName` maps to the database column `full_name`.

The `@updatedAt` attribute is maintained by Prisma Client during applicable updates; it is not equivalent to a database trigger.

# 🗁 Model-Level Attributes

Model-level attributes begin with `@@`.

Common examples:

| Attribute | Purpose |
| --- | --- |
| `@@id()` | Composite primary key |
| `@@unique()` | Composite unique constraint |
| `@@index()` | Database index |
| `@@map()` | Maps model to table name |
| `@@schema()` | Maps model to a database schema where supported |

Example:

```prisma
model Enrollment {
    studentId Int
    courseId  Int
    grade     String?

    @@id([studentId, courseId])
    @@index([courseId])
}
```

The composite primary key prevents duplicate student-course combinations.

# 🗁 Defining Relationships

Prisma supports relational relationships through relation fields and relation scalar fields.

The common relationship types are:

* One-to-one.
* One-to-many.
* Many-to-many.

# 🗁 One-to-Many Relationship

Consider users and posts.

One user can create multiple posts.

```prisma
model User {
    id    Int    @id @default(autoincrement())
    name  String
    posts Post[]
}

model Post {
    id       Int    @id @default(autoincrement())
    title    String
    authorId Int
    author   User   @relation(fields: [authorId], references: [id])
}
```

Explanation:

* `User.posts` represents the collection of related posts.
* `Post.author` represents the related user.
* `Post.authorId` stores the foreign-key value.
* `@relation()` defines the relationship mapping.

The foreign key is stored in the `Post` table.

# 🗁 One-to-One Relationship

A user may have one profile.

```prisma
model User {
    id      Int      @id @default(autoincrement())
    name    String
    profile Profile?
}

model Profile {
    id     Int    @id @default(autoincrement())
    bio    String?
    userId Int    @unique
    user   User   @relation(fields: [userId], references: [id])
}
```

The `@unique` constraint on `userId` ensures that a user cannot have multiple profile records.

# 🗁 Many-to-Many Relationship

Consider students and courses.

A student can enroll in multiple courses, and each course can contain multiple students.

An implicit many-to-many relationship can be defined as:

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

Prisma manages the underlying relation table for supported implicit many-to-many relationships.

When the relationship needs additional fields, define an explicit junction model:

```prisma
model Student {
    id          Int          @id @default(autoincrement())
    name        String
    enrollments Enrollment[]
}

model Course {
    id          Int          @id @default(autoincrement())
    title       String
    enrollments Enrollment[]
}

model Enrollment {
    studentId Int
    courseId  Int
    enrolledAt DateTime @default(now())

    student Student @relation(fields: [studentId], references: [id])
    course  Course  @relation(fields: [courseId], references: [id])

    @@id([studentId, courseId])
}
```

Explicit junction models are useful when relationships have their own attributes, lifecycle, or business rules.

# 🗁 Generate Prisma Client

After defining the Prisma schema, generate the client:

```bash
npx prisma generate
```

Prisma reads the schema and generates a TypeScript client.

Because this example configures a custom output directory, import the client from that generated location.

```typescript
import { PrismaClient } from "../generated/prisma/client";
```

Generated types provide autocomplete and compile-time validation for supported queries.

Regenerate the client whenever relevant schema changes are made.

# 🗁 Configure the PostgreSQL Driver Adapter

Prisma 7 requires a driver adapter for direct database connections.

Install the PostgreSQL adapter:

```bash
npm install @prisma/adapter-pg pg
npm install -D @types/pg
```

Create `src/lib/prisma.ts`:

```typescript
import "dotenv/config";

import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "../generated/prisma/client";

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
    throw new Error("DATABASE_URL is not configured");
}

const adapter = new PrismaPg({
    connectionString
});

export const prisma = new PrismaClient({
    adapter
});
```

The adapter connects Prisma Client to PostgreSQL through the `pg` driver.

For production applications, manage client lifecycle carefully and reuse the Prisma Client instance rather than creating a new client for every request.

# 🗁 Create and Apply Migrations

Prisma Migrate manages database schema changes through migration files.

After defining the initial models, create a migration:

```bash
npx prisma migrate dev --name init
```

This development command:

* Compares the Prisma schema with migration history.
* Creates a migration when needed.
* Applies pending migrations to the development database.
* Updates migration history.
* Regenerates Prisma Client as appropriate.

A migration directory may look like:

```text
prisma/
|
+-- migrations/
|   |
|   +-- 20261127120000_init/
|       |
|       +-- migration.sql
|
+-- schema.prisma
```

The SQL migration is important because it represents the actual database changes.

Review migration files before committing them.

For production deployment, use:

```bash
npx prisma migrate deploy
```

This applies existing pending migrations without creating new migration files.

Do not use development migration commands as a substitute for a controlled production deployment process.

# 🗁 Inspect the Database

Use Prisma Studio to inspect and edit database records.

```bash
npx prisma studio
```

Prisma Studio provides a graphical interface for:

* Viewing tables.
* Browsing records.
* Editing data.
* Creating records.
* Deleting records.
* Inspecting relationships.

It is useful during development and database troubleshooting.

# 🗁 Import Prisma Client

After generation and adapter configuration, use Prisma Client in application code.

```typescript
import { prisma } from "./lib/prisma.js";

async function main() {
    const users = await prisma.user.findMany();

    console.log(users);
}

main()
    .catch(console.error)
    .finally(async () => {
        await prisma.$disconnect();
    });
```

The generated client exposes model-specific APIs such as:

* `prisma.user`
* `prisma.post`
* `prisma.profile`

These APIs are generated from the models in the Prisma schema.

# 🗁 Create Records

Use `create()` to insert a record.

```typescript
const user = await prisma.user.create({
    data: {
        name: "Alex",
        email: "alex@example.com"
    }
});
```

Create a user and related post together:

```typescript
const user = await prisma.user.create({
    data: {
        name: "Alex",
        email: "alex@example.com",

        posts: {
            create: {
                title: "Learning Prisma"
            }
        }
    },

    include: {
        posts: true
    }
});
```

This is called a nested write.

Prisma executes the related database operations transactionally for the nested write.

# 🗁 Read Records

Prisma provides several methods for retrieving records.

**findMany()**

Returns multiple records.

```typescript
const users = await prisma.user.findMany();
```

**findUnique()**

Retrieves a record using a unique identifier or unique field.

```typescript
const user = await prisma.user.findUnique({
    where: {
        id: 1
    }
});
```

**findFirst()**

Returns the first record matching the query conditions.

```typescript
const user = await prisma.user.findFirst({
    where: {
        name: "Alex"
    }
});
```

**findUniqueOrThrow()**

Returns a matching record or throws an error if no record exists.

```typescript
const user = await prisma.user.findUniqueOrThrow({
    where: {
        id: 1
    }
});
```

Use the method that matches the expected query behavior.

# 🗁 Select Specific Fields

Prisma allows selecting only the fields required by an application.

```typescript
const users = await prisma.user.findMany({
    select: {
        id: true,
        name: true,
        email: true
    }
});
```

This can reduce unnecessary data retrieval and memory usage.

The generated TypeScript result type reflects the selected fields.

# 🗁 Include Relationships

Use `include` to retrieve related records.

```typescript
const users = await prisma.user.findMany({
    include: {
        posts: true
    }
});
```

Nested relations can also be selected:

```typescript
const users = await prisma.user.findMany({
    include: {
        posts: {
            select: {
                id: true,
                title: true
            }
        }
    }
});
```

Use `select` and `include` according to the data required by the application.

Prisma does not make relationship loading free. Inspect generated queries and returned data sizes when performance matters.

# 🗁 Filter Records

Use `where` to filter records.

```typescript
const users = await prisma.user.findMany({
    where: {
        name: "Alex"
    }
});
```

Common filtering operators include:

| Operator | Purpose |
| --- | --- |
| `equals` | Exact equality |
| `not` | Negation |
| `in` | Matches any supplied value |
| `notIn` | Excludes supplied values |
| `lt` | Less than |
| `lte` | Less than or equal |
| `gt` | Greater than |
| `gte` | Greater than or equal |
| `contains` | Contains a substring |
| `startsWith` | Begins with a value |
| `endsWith` | Ends with a value |

Example:

```typescript
const users = await prisma.user.findMany({
    where: {
        email: {
            contains: "@example.com"
        }
    }
});
```

String-filter behavior and case sensitivity can depend on the database provider and query configuration.

# 🗁 Logical Filters

Prisma supports logical operators such as `AND`, `OR`, and `NOT`.

```typescript
const users = await prisma.user.findMany({
    where: {
        AND: [
            {
                name: {
                    contains: "Alex"
                }
            },
            {
                email: {
                    endsWith: "@example.com"
                }
            }
        ]
    }
});
```

An OR condition:

```typescript
const users = await prisma.user.findMany({
    where: {
        OR: [
            { name: "Alex" },
            { name: "Morgan" }
        ]
    }
});
```

A NOT condition:

```typescript
const users = await prisma.user.findMany({
    where: {
        NOT: {
            name: "Guest"
        }
    }
});
```

Logical filters allow applications to build complex conditions without manually assembling SQL strings.

# 🗁 Sorting Records

Use `orderBy` to sort query results.

```typescript
const users = await prisma.user.findMany({
    orderBy: {
        createdAt: "desc"
    }
});
```

Multiple sorting conditions:

```typescript
const users = await prisma.user.findMany({
    orderBy: [
        {
            name: "asc"
        },
        {
            createdAt: "desc"
        }
    ]
});
```

For stable pagination, include a unique tie-breaker such as the primary key when the primary sort field can contain duplicate values.

# 🗁 Pagination

Prisma supports offset-based and cursor-based pagination.

**Offset Pagination**

Use `skip` and `take`.

```typescript
const users = await prisma.user.findMany({
    skip: 20,
    take: 10
});
```

This retrieves ten records after skipping the first twenty.

Offset pagination is convenient for page-number interfaces but can become expensive for large offsets.

**Cursor Pagination**

Use a unique cursor to continue from a previously retrieved record.

```typescript
const users = await prisma.user.findMany({
    take: 10,

    cursor: {
        id: 20
    },

    skip: 1,

    orderBy: {
        id: "asc"
    }
});
```

The cursor identifies the record from which pagination continues.

Cursor pagination is useful for large datasets and sequential navigation.

The cursor field should be unique, and the ordering should be designed to provide stable results.

# 🗁 Update Records

Use `update()` to modify a unique record.

```typescript
const user = await prisma.user.update({
    where: {
        id: 1
    },

    data: {
        name: "Alex Morgan"
    }
});
```

Use `updateMany()` to update multiple matching records.

```typescript
const result = await prisma.user.updateMany({
    where: {
        name: "Guest"
    },

    data: {
        name: "Anonymous"
    }
});

console.log(result.count);
```

The result contains the number of affected records.

# 🗁 Delete Records

Use `delete()` to delete one record identified by a unique condition.

```typescript
const user = await prisma.user.delete({
    where: {
        id: 1
    }
});
```

Use `deleteMany()` to delete multiple records.

```typescript
const result = await prisma.post.deleteMany({
    where: {
        published: false
    }
});

console.log(result.count);
```

Be careful with deletion conditions. An empty or overly broad filter can affect many records.

Foreign-key restrictions and referential actions also influence whether related records can be deleted.

# 🗁 Upsert Operations

An upsert combines update and insert behavior.

If the matching record exists, Prisma updates it. Otherwise, Prisma creates a new record.

```typescript
const user = await prisma.user.upsert({
    where: {
        email: "alex@example.com"
    },

    update: {
        name: "Alex Morgan"
    },

    create: {
        name: "Alex Morgan",
        email: "alex@example.com"
    }
});
```

Upsert is useful for:

* Synchronizing external records.
* Importing data.
* Creating default configuration records.
* Implementing idempotent database operations when the key and business logic support them.

A unique constraint is important for reliable upsert behavior.

# 🗁 Aggregation

Prisma supports aggregation operations.

Example:

```typescript
const result = await prisma.post.aggregate({
    _count: {
        id: true
    },

    _avg: {
        id: true
    }
});
```

Common aggregation functions include:

* `_count`
* `_avg`
* `_sum`
* `_min`
* `_max`

For example, calculate the average order amount:

```typescript
const result = await prisma.order.aggregate({
    _avg: {
        total: true
    },

    _sum: {
        total: true
    },

    _count: {
        id: true
    }
});
```

The actual available aggregation fields depend on model field types.

# 🗁 Group By

Use `groupBy()` to group records by selected fields.

```typescript
const result = await prisma.post.groupBy({
    by: ["published"],

    _count: {
        id: true
    }
});
```

This groups posts by their publication status and counts each group.

Use `where` to filter records before grouping and `having` to filter groups based on aggregate conditions.

```typescript
const result = await prisma.post.groupBy({
    by: ["published"],

    _count: {
        id: true
    },

    having: {
        id: {
            _count: {
                gt: 5
            }
        }
    }
});
```

For complex analytical queries, raw SQL or database-specific features may be more appropriate.

# 🗁 Nested Writes

Nested writes allow creating, updating, connecting, and disconnecting related records through a single Prisma operation.

Example:

```typescript
const user = await prisma.user.create({
    data: {
        name: "Alex",
        email: "alex@example.com",

        posts: {
            create: [
                {
                    title: "Database Fundamentals"
                },
                {
                    title: "Learning Prisma"
                }
            ]
        }
    },

    include: {
        posts: true
    }
});
```

Other nested operations include:

* `create`
* `createMany`
* `connect`
* `connectOrCreate`
* `disconnect`
* `set`
* `update`
* `updateMany`
* `upsert`
* `delete`
* `deleteMany`

The supported operations depend on the relationship and nested-write context.

# 🗁 Transactions

Prisma provides transaction APIs for coordinating multiple database operations.

There are two commonly used transaction approaches.

**Sequential Transactions**

Use `$transaction()` with an array of Prisma operations.

```typescript
const [users, posts] = await prisma.$transaction([
    prisma.user.findMany(),
    prisma.post.findMany()
]);
```

The operations execute within one transaction.

**Interactive Transactions**

Use an interactive transaction when later operations depend on the results of earlier operations.

```typescript
await prisma.$transaction(async (tx) => {
    const account = await tx.account.findUniqueOrThrow({
        where: {
            id: 1
        }
    });

    if (account.balance < 100) {
        throw new Error("Insufficient balance");
    }

    await tx.account.update({
        where: {
            id: 1
        },

        data: {
            balance: {
                decrement: 100
            }
        }
    });

    await tx.account.update({
        where: {
            id: 2
        },

        data: {
            balance: {
                increment: 100
            }
        }
    });
});
```

Interactive transactions are useful for business operations that require conditional logic.

Keep transactions short and understand the isolation behavior of the underlying database.

# 🗁 Raw SQL Queries

Prisma supports raw SQL when its generated query APIs are insufficient.

Use `$queryRaw` for queries that return records.

```typescript
const users = await prisma.$queryRaw`
    SELECT id, name, email
    FROM users
    WHERE id = ${1}
`;
```

Use `$executeRaw` for commands that do not return a result set.

```typescript
const affectedRows = await prisma.$executeRaw`
    UPDATE users
    SET name = ${"Alex Morgan"}
    WHERE id = ${1}
`;
```

The tagged-template APIs parameterize interpolated values.

Avoid constructing SQL through string concatenation:

```typescript
// Unsafe pattern
const query = `SELECT * FROM users WHERE email = '${email}'`;
```

For dynamic identifiers such as table or column names, use controlled allowlists and the appropriate identifier-safe APIs. Parameterized values cannot generally substitute for SQL identifiers.

Raw queries also require attention to database-specific SQL syntax and result types.

# 🗁 Prisma Client Extensions

Prisma Client extensions allow developers to extend client behavior with custom methods and query-related functionality.

They can help implement:

* Reusable domain operations.
* Custom model methods.
* Query logging.
* Application-specific data access helpers.
* Shared behavior across database operations.

Conceptual example:

```typescript
const extendedPrisma = prisma.$extends({
    model: {
        user: {
            async findByEmail(email: string) {
                return prisma.user.findUnique({
                    where: {
                        email
                    }
                });
            }
        }
    }
});
```

Extensions should be designed carefully to avoid unnecessary coupling and unexpected database operations.

# 🗁 Query Logging

Query logging helps developers inspect SQL generated by Prisma.

One approach is configuring Prisma Client event logging:

```typescript
const prisma = new PrismaClient({
    adapter,

    log: [
        {
            emit: "event",
            level: "query"
        },
        "error",
        "warn"
    ]
});

prisma.$on("query", (event) => {
    console.log("Query:", event.query);
    console.log("Duration:", event.duration);
});
```

This example illustrates Prisma 7 event-based logging configuration.

Query logging is useful for identifying:

* N+1 queries.
* Unnecessary database calls.
* Unexpected SQL statements.
* Slow query patterns.
* Incorrect relationship loading.

Avoid exposing sensitive query parameters in production logs.

# 🗁 Connection Management

Prisma Client uses database connections through its configured adapter.

Create a reusable Prisma Client instance rather than repeatedly instantiating clients throughout the application.

For a development environment using hot reload, a global singleton can help prevent unnecessary client instances:

```typescript
import { PrismaClient } from "../generated/prisma/client";
import { PrismaPg } from "@prisma/adapter-pg";

const connectionString = process.env.DATABASE_URL!;

const adapter = new PrismaPg({
    connectionString
});

const globalForPrisma = globalThis as unknown as {
    prisma?: PrismaClient;
};

export const prisma =
    globalForPrisma.prisma ??
    new PrismaClient({ adapter });

if (process.env.NODE_ENV !== "production") {
    globalForPrisma.prisma = prisma;
}
```

For production, configure connection pooling according to the selected adapter, deployment model, and database capacity.

In serverless environments, account for the number of concurrent function instances and their potential connection usage.

# 🗁 Error Handling

Prisma provides structured errors for database operations.

Common error categories include:

* Known request errors.
* Unknown request errors.
* Validation errors.
* Initialization errors.
* Connection errors.
* Engine or runtime errors.

A known request error can be handled through Prisma's error classes.

```typescript
import { Prisma } from "../generated/prisma/client";

try {
    await prisma.user.create({
        data: {
            name: "Alex",
            email: "alex@example.com"
        }
    });
} catch (error) {
    if (
        error instanceof Prisma.PrismaClientKnownRequestError &&
        error.code === "P2002"
    ) {
        console.error("A unique constraint was violated");
    } else {
        throw error;
    }
}
```

Some useful error codes include:

| Code | Meaning |
| --- | --- |
| `P2002` | Unique constraint violation |
| `P2003` | Foreign key constraint violation |
| `P2025` | Required record not found |
| `P1001` | Cannot reach database server |

Error codes and exact behavior should be checked against the installed Prisma version.

Do not expose raw database errors directly to API clients.

# 🗁 Database Seeding

Seeding populates a database with initial or development data.

Example `prisma/seed.ts`:

```typescript
import { prisma } from "../src/lib/prisma.js";

async function main() {
    await prisma.user.createMany({
        data: [
            {
                name: "Alex",
                email: "alex@example.com"
            },
            {
                name: "Morgan",
                email: "morgan@example.com"
            }
        ],
        skipDuplicates: true
    });
}

main()
    .catch(console.error)
    .finally(async () => {
        await prisma.$disconnect();
    });
```

Configure the seed command according to the Prisma 7 CLI and your package manager.

For example, a project can define its seed script in Prisma configuration:

```typescript
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
    schema: "prisma/schema.prisma",

    migrations: {
        path: "prisma/migrations",
        seed: "tsx prisma/seed.ts"
    },

    datasource: {
        url: env("DATABASE_URL")
    }
});
```

Run the seed command:

```bash
npx prisma db seed
```

Seed scripts should be designed carefully, especially when they may run more than once.

# 🗁 Database Introspection

Prisma can inspect an existing database and generate Prisma models from its structure.

This is useful when introducing Prisma into an existing application.

Run:

```bash
npx prisma db pull
```

Prisma reads the database schema and updates the Prisma model definitions.

The workflow is:

```text
Existing Database
       |
       v
Database Introspection
       |
       v
Prisma Schema
       |
       v
Generate Prisma Client
       |
       v
Application Database Access
```

Review the generated schema before using it.

Database-first workflows are particularly useful when the database is maintained independently of the application.

# 🗁 Prisma Migrate vs Database Push

Prisma provides different commands for applying schema changes.

**Prisma Migrate**

```bash
npx prisma migrate dev --name add_phone
```

Creates and applies a migration in development.

**Prisma DB Push**

```bash
npx prisma db push
```

Synchronizes the Prisma schema with the database without creating migration history files.

Comparison:

| Feature | Migrate | DB Push |
| --- | --- | --- |
| Migration files | Yes | No |
| Migration history | Yes | No |
| Development workflow | Yes | Yes |
| Production deployment history | Yes | No |
| Explicit SQL review | Yes | No generated migration file |
| Rapid prototyping | Yes | Convenient |

Use migrations when database changes must be reviewed, version-controlled, and deployed consistently.

`db push` is useful for prototyping and workflows that do not require migration history.

# 🗁 Production Deployment

A typical Prisma production deployment involves:

* Installing pinned Prisma dependencies.
* Configuring production environment variables.
* Generating Prisma Client.
* Building the application.
* Applying reviewed migrations.
* Starting the application.
* Monitoring database connectivity and query performance.

A common deployment command is:

```bash
npx prisma migrate deploy
```

The deployment pipeline should apply committed migration files rather than generate new migrations against the production database.

For example:

```text
Development
    |
    v
Update Prisma Schema
    |
    v
Create Migration
    |
    v
Review SQL
    |
    v
Test Migration
    |
    v
Commit Changes
    |
    v
CI/CD Pipeline
    |
    v
Apply Production Migrations
    |
    v
Deploy Application
```

For large or critical schema changes, use backward-compatible migration strategies.

# 🗁 Performance Best Practices

Prisma applications should be optimized using database fundamentals as well as ORM-specific techniques.

**Avoid N+1 Queries**

Use appropriate relation loading, batching, or explicit queries.

**Select Required Fields**

Use `select` to avoid retrieving unnecessary data.

**Use Database Indexes**

Define indexes based on actual filtering, joining, and sorting patterns.

**Use Bulk Operations**

Prefer operations such as `createMany`, `updateMany`, and `deleteMany` when their semantics match the requirement.

**Use Transactions Carefully**

Avoid long-running interactive transactions.

**Inspect Generated SQL**

Enable query logging during development and inspect slow queries.

**Use Efficient Pagination**

Choose offset or cursor pagination according to the workload.

**Configure Connection Pools**

Avoid excessive database connections across application instances.

**Use Raw SQL When Appropriate**

Complex database-specific queries may be better expressed using SQL directly.

# 🗁 Prisma Advantages

* Strong TypeScript integration.
* Generated database client.
* Useful editor autocomplete.
* Declarative schema modeling.
* Convenient CRUD APIs.
* Relationship support.
* Migration tooling.
* Database introspection.
* Transaction support.
* Prisma Studio.
* Good developer experience.

# 🗁 Prisma Limitations

* Generated SQL may not always match performance expectations.
* Complex queries can require raw SQL.
* Prisma-specific abstractions introduce some ecosystem coupling.
* Schema and client generation add development workflow steps.
* Database-specific functionality may not be exposed through the standard client API.
* Connection management still requires careful configuration.
* Major version upgrades may introduce significant API and configuration changes.

# 🗁 When to Choose Prisma

Prisma is a strong option when:

* Developing TypeScript backend applications.
* Building REST or GraphQL APIs.
* Working with relational data models.
* Needing generated types and autocomplete.
* Wanting a declarative schema.
* Managing schema migrations through source control.
* Building applications where developer productivity matters.

Consider other approaches when an application needs highly specialized SQL access, extensive database-specific functionality, or a different schema-management philosophy.

# 🗁 Practical Exercise

Build a small blog application using Prisma 7 and PostgreSQL.

Create these models:

```text
User
 |
 +-- id
 +-- name
 +-- email

Post
 |
 +-- id
 +-- title
 +-- content
 +-- published
 +-- authorId

Comment
 |
 +-- id
 +-- content
 +-- postId
 +-- authorId
```

**Modeling**

* Define all three models.
* Configure primary keys.
* Configure foreign keys.
* Define one-to-many relationships.
* Add unique constraints.
* Add appropriate indexes.

**CRUD Operations**

* Create a user.
* Create a post.
* Create comments.
* Retrieve users.
* Update posts.
* Delete comments.

**Querying**

* Filter posts by publication status.
* Sort posts by creation date.
* Retrieve posts with authors.
* Retrieve comments with their authors.
* Implement pagination.
* Count posts per author.

**Transactions**

* Create a post and its first comment in one transaction.
* Test transaction rollback.
* Implement a simple account transfer transaction.

**Migrations**

* Create the initial migration.
* Add a new field.
* Generate and review the migration.
* Apply it to the development database.
* Test the production deployment command against a separate test environment.

**Performance**

* Inspect generated SQL.
* Identify unnecessary queries.
* Add indexes.
* Compare offset and cursor pagination.
* Configure query logging.

# 🗁 Knowledge Check

* What is Prisma ORM?
* What are the main components of Prisma?
* What is Prisma Schema Language?
* What is the purpose of Prisma Client?
* What does `@id` represent?
* What is the difference between `@default()` and `@updatedAt`?
* How does Prisma represent one-to-many relationships?
* What is the purpose of `select` and `include`?
* What is the difference between `findUnique()` and `findFirst()`?
* How does Prisma implement nested writes?
* What is the difference between sequential and interactive transactions?
* What is the purpose of `$queryRaw`?
* How does Prisma Migrate differ from `db push`?
* What is database introspection?
* Why does Prisma 7 require a database adapter for direct connections?
* Why should generated SQL be inspected during performance optimization?

# 🗁 Key Takeaways

* Prisma is a TypeScript-oriented ORM and database toolkit.
* Prisma Schema Language describes models and database mappings.
* Prisma Client provides generated, type-safe database operations.
* Prisma Migrate manages version-controlled schema changes.
* Prisma Studio provides a graphical database interface.
* Prisma supports CRUD, filtering, sorting, pagination, aggregation, and relationships.
* Nested writes and transactions help coordinate related operations.
* Raw SQL remains available for complex or database-specific queries.
* Prisma 7 requires a driver adapter for direct database connections.
* Production deployments should use reviewed migrations and `prisma migrate deploy`.
* ORM convenience does not eliminate the need to understand SQL and database performance.

# 🗁 Further Reading

* Prisma ORM 7 Documentation: <https://www.prisma.io/docs/orm/v7>
* Prisma Schema Reference: <https://www.prisma.io/docs/orm/v7/reference/prisma-schema-reference>
* Prisma Client Reference: <https://www.prisma.io/docs/orm/v7/prisma-client>
* Prisma Migrate: <https://www.prisma.io/docs/orm/v7/prisma-migrate>
* Prisma Studio: <https://www.prisma.io/docs/orm/tools/prisma-studio>
* Prisma PostgreSQL Guide: <https://www.prisma.io/docs/orm/v7/core-concepts/supported-databases/postgresql>
* Prisma Release Status: <https://www.prisma.io/docs/orm/release-status>
