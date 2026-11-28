# Drizzle ORM

Drizzle ORM is a lightweight, TypeScript-first Object-Relational Mapping (ORM) and SQL query builder designed for modern JavaScript and TypeScript applications.

Unlike traditional ORMs that primarily define database structures through classes or decorators, Drizzle uses TypeScript schema declarations that closely represent SQL tables and database relationships.

Drizzle emphasizes:

* SQL-like query construction.
* Strong TypeScript inference.
* Lightweight runtime behavior.
* Explicit database schemas.
* Relational and SQL-like query APIs.
* Type-safe database operations.
* Database migrations through Drizzle Kit.

Drizzle supports several relational database systems, including PostgreSQL, MySQL, and SQLite, with different drivers and dialect-specific capabilities.

This document introduces Drizzle ORM using PostgreSQL examples and the current Drizzle API style.

### 🖆 What You Will Learn

* Understand Drizzle ORM architecture.
* Configure Drizzle with PostgreSQL.
* Define database schemas.
* Perform CRUD operations.
* Build type-safe queries.
* Define relationships between tables.
* Use relational queries and joins.
* Execute transactions.
* Manage migrations with Drizzle Kit.
* Optimize database access.
* Integrate Drizzle into a Node.js application.

# 🗁 Drizzle ORM Fundamentals

### 🖆 What Is Drizzle ORM?

Drizzle ORM is a TypeScript-first database toolkit that provides a type-safe interface for interacting with relational databases.

Example SQL:

```sql
SELECT id, name, email
FROM users
WHERE active = true;
```

Equivalent Drizzle query:

```typescript
const users = await db
  .select({
    id: usersTable.id,
    name: usersTable.name,
    email: usersTable.email
  })
  .from(usersTable)
  .where(eq(usersTable.active, true));
```

Drizzle translates the query builder expression into SQL and executes it through the configured database driver.

### 🖆 How Drizzle Works

Drizzle provides a relatively thin abstraction over SQL.

```text
TypeScript Application
        |
        v
Drizzle Schema
        |
        v
Drizzle ORM / Query Builder
        |
        v
Database Driver
        |
        v
Relational Database
```

The major components are:

| Component | Responsibility |
| --- | --- |
| Schema | Defines tables, columns, and constraints |
| Drizzle ORM | Provides typed database operations |
| Query builder | Constructs SQL queries |
| Relational query API | Retrieves related records |
| Database driver | Communicates with the database |
| Drizzle Kit | Generates and applies migrations |
| Transaction | Groups database operations |

### 🖆 Drizzle vs Traditional ORMs

Traditional ORM example:

```typescript
const user = await User.findOne({
  where: {
    id: 1
  }
});
```

Drizzle example:

```typescript
const user = await db
  .select()
  .from(users)
  .where(eq(users.id, 1))
  .limit(1);
```

Drizzle's query syntax resembles SQL more closely.

This makes SQL behavior easier to reason about, especially for developers who already understand relational database concepts.

### 🖆 Drizzle vs Query Builders

Drizzle provides both ORM-style relational functionality and SQL-like query construction.

It is not simply a SQL string builder. It also provides:

* Schema definitions.
* Inferred TypeScript types.
* Relationship definitions.
* Relational query APIs.
* Migration tooling.
* Database-specific type support.

# 🗁 Installing Drizzle

### 🖆 Create a Node.js Project

Create a project directory:

```bash
mkdir drizzle-app
cd drizzle-app
```

Initialize npm:

```bash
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

### 🖆 Install Drizzle ORM

Install Drizzle ORM and Drizzle Kit:

```bash
npm install drizzle-orm
npm install -D drizzle-kit
```

### 🖆 Install PostgreSQL Driver

For a Node.js application using the `pg` driver:

```bash
npm install pg
npm install -D @types/pg
```

Alternatively, Drizzle supports other PostgreSQL drivers, including `postgres.js`.

Choose the driver according to the deployment environment and connection requirements.

### 🖆 Suggested Project Structure

```text
drizzle-app/
│
├── src/
│   ├── db/
│   │   ├── index.ts
│   │   └── schema/
│   │       ├── users.ts
│   │       ├── posts.ts
│   │       └── index.ts
│   │
│   ├── repositories/
│   │   └── user.repository.ts
│   │
│   ├── services/
│   │   └── user.service.ts
│   │
│   ├── controllers/
│   │   └── user.controller.ts
│   │
│   └── app.ts
│
├── drizzle/
├── drizzle.config.ts
├── .env
├── package.json
└── tsconfig.json
```

The structure is flexible. Schema files can be organized by domain, feature, or database module.

# 🗁 Database Connection

### 🖆 Environment Variables

Create a `.env` file:

```env
DATABASE_URL=postgresql://postgres:secret@localhost:5432/application_db
```

Install dotenv:

```bash
npm install dotenv
```

Load environment variables:

```typescript
import "dotenv/config";
```

### 🖆 Configure Drizzle

Create `src/db/index.ts`:

```typescript
import "dotenv/config";

import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";

import * as schema from "./schema";

const connectionString = process.env.DATABASE_URL;

if (!connectionString) {
  throw new Error("DATABASE_URL is not configured");
}

export const pool = new Pool({
  connectionString,
  max: 10,
  idleTimeoutMillis: 10000,
  connectionTimeoutMillis: 30000
});

export const db = drizzle(pool, {
  schema
});
```

The PostgreSQL connection pool manages reusable database connections.

The `schema` option makes the declared schema available to Drizzle's relational query API.

### 🖆 Testing the Connection

Execute a simple query:

```typescript
import { sql } from "drizzle-orm";
import { db } from "./db";

async function testConnection() {
  try {
    const result = await db.execute(
      sql`SELECT NOW()`
    );

    console.log("Database connected:", result);
  } catch (error) {
    console.error("Database connection failed:", error);
    throw error;
  }
}
```

### 🖆 Closing the Connection Pool

When the application shuts down:

```typescript
await pool.end();
```

A long-running application should generally maintain its connection pool for the lifetime of the process and close it during graceful shutdown.

# 🗁 Defining Database Schemas

### 🖆 What Is a Schema?

A Drizzle schema describes the structure of database tables using TypeScript declarations.

It defines:

* Table names.
* Column names.
* Column types.
* Primary keys.
* Foreign keys.
* Unique constraints.
* Indexes.
* Default values.
* Relationships.

The schema acts as the foundation for Drizzle's type inference.

### 🖆 Creating a Users Table

Create `src/db/schema/users.ts`:

```typescript
import {
  pgTable,
  serial,
  varchar,
  boolean,
  timestamp
} from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: serial("id").primaryKey(),

  name: varchar("name", {
    length: 100
  }).notNull(),

  email: varchar("email", {
    length: 150
  }).notNull().unique(),

  active: boolean("active")
    .default(true)
    .notNull(),

  createdAt: timestamp("created_at")
    .defaultNow()
    .notNull()
});
```

The `pgTable()` function declares a PostgreSQL table.

### 🖆 Understanding Column Definitions

| Method | Purpose |
| --- | --- |
| `primaryKey()` | Defines a primary key |
| `notNull()` | Prevents NULL values |
| `unique()` | Defines uniqueness |
| `default()` | Defines a default value |
| `defaultNow()` | Uses the current timestamp |
| `references()` | Defines a foreign key |
| `array()` | Defines an array column where supported |
| `generatedAlwaysAsIdentity()` | Defines an identity column |

### 🖆 Common PostgreSQL Data Types

| Drizzle Type | PostgreSQL Type |
| --- | --- |
| `serial()` | SERIAL |
| `integer()` | INTEGER |
| `bigint()` | BIGINT |
| `smallint()` | SMALLINT |
| `varchar()` | VARCHAR |
| `text()` | TEXT |
| `boolean()` | BOOLEAN |
| `timestamp()` | TIMESTAMP |
| `date()` | DATE |
| `numeric()` | NUMERIC |
| `real()` | REAL |
| `doublePrecision()` | DOUBLE PRECISION |
| `json()` | JSON |
| `jsonb()` | JSONB |
| `uuid()` | UUID |

Use the appropriate dialect-specific schema functions for MySQL and SQLite.

### 🖆 Primary Keys

A primary key uniquely identifies a row.

```typescript
import {
  pgTable,
  serial,
  varchar
} from "drizzle-orm/pg-core";

export const categories = pgTable("categories", {
  id: serial("id").primaryKey(),

  name: varchar("name", {
    length: 100
  }).notNull()
});
```

### 🖆 UUID Primary Keys

```typescript
import {
  pgTable,
  uuid,
  varchar
} from "drizzle-orm/pg-core";

export const accounts = pgTable("accounts", {
  id: uuid("id").defaultRandom().primaryKey(),

  name: varchar("name", {
    length: 100
  }).notNull()
});
```

PostgreSQL generates a random UUID using the configured database default.

### 🖆 Unique Constraints

A unique constraint prevents duplicate values.

```typescript
export const users = pgTable("users", {
  id: serial("id").primaryKey(),

  email: varchar("email", {
    length: 150
  }).notNull().unique()
});
```

For composite uniqueness, use a table-level unique constraint.

```typescript
import {
  pgTable,
  integer,
  unique
} from "drizzle-orm/pg-core";

export const enrollments = pgTable(
  "enrollments",
  {
    studentId: integer("student_id").notNull(),
    courseId: integer("course_id").notNull()
  },
  (table) => [
    unique("student_course_unique").on(
      table.studentId,
      table.courseId
    )
  ]
);
```

### 🖆 Indexes

Indexes can be defined directly in the schema.

```typescript
import {
  pgTable,
  serial,
  varchar,
  index
} from "drizzle-orm/pg-core";

export const products = pgTable(
  "products",
  {
    id: serial("id").primaryKey(),

    name: varchar("name", {
      length: 150
    }).notNull()
  },
  (table) => [
    index("products_name_idx").on(table.name)
  ]
);
```

Indexes should reflect actual query patterns. Every additional index introduces storage and write-maintenance overhead.

# 🗁 Type Inference

### 🖆 Select Type

Drizzle can infer the TypeScript type of selected records.

```typescript
import { InferSelectModel } from "drizzle-orm";

export type User = InferSelectModel<typeof users>;
```

A selected user type represents the shape of a database record returned by a query.

### 🖆 Insert Type

Infer the type expected when inserting a record:

```typescript
import { InferInsertModel } from "drizzle-orm";

export type NewUser = InferInsertModel<typeof users>;
```

Example:

```typescript
const newUser: NewUser = {
  name: "Muhammad",
  email: "muhammad@example.com"
};
```

Defaulted and generated columns can be omitted when the database supplies their values.

### 🖆 Schema-Derived Types

The schema becomes the source of truth for many TypeScript database types.

```typescript
type User = typeof users.$inferSelect;

type NewUser = typeof users.$inferInsert;
```

These types reduce duplication between schema definitions and application interfaces.

### 🖆 Select and Insert Type Differences

| Type | Meaning |
|---|---|
| `$inferSelect` | Shape of selected database records |
| `$inferInsert` | Shape of data accepted for insertion |

A database-generated ID may be required in the selected type but optional in the insert type.

# 🗁 CRUD Operations

CRUD stands for Create, Read, Update, and Delete.

Drizzle provides SQL-like methods for each operation.

### 🖆 Insert Records

Use `insert()`:

```typescript
const result = await db
  .insert(users)
  .values({
    name: "Muhammad",
    email: "muhammad@example.com"
  })
  .returning();
```

For PostgreSQL, `returning()` retrieves inserted records.

### 🖆 Insert Multiple Records

```typescript
await db
  .insert(users)
  .values([
    {
      name: "Ali",
      email: "ali@example.com"
    },
    {
      name: "Ahmed",
      email: "ahmed@example.com"
    }
  ])
  .returning();
```

### 🖆 Select Records

Use `select()`:

```typescript
const result = await db
  .select()
  .from(users);
```

### 🖆 Select Specific Columns

```typescript
const result = await db
  .select({
    id: users.id,
    name: users.name,
    email: users.email
  })
  .from(users);
```

Selecting only required columns reduces unnecessary data retrieval.

### 🖆 Find One Record

```typescript
import { eq } from "drizzle-orm";

const user = await db
  .select()
  .from(users)
  .where(eq(users.id, 1))
  .limit(1);
```

The result is an array, even when limited to one record.

Use `result[0]` to access the first matching record.

### 🖆 Update Records

Use `update()`:

```typescript
const updatedUsers = await db
  .update(users)
  .set({
    name: "Updated Name"
  })
  .where(eq(users.id, 1))
  .returning();
```

### 🖆 Delete Records

Use `delete()`:

```typescript
const deletedUsers = await db
  .delete(users)
  .where(eq(users.id, 1))
  .returning();
```

An unrestricted delete removes all rows in the target table. Always use an appropriate condition when only specific records should be removed.

# 🗁 Query Operators

Drizzle provides operators that represent common SQL conditions.

Import operators from `drizzle-orm`:

```typescript
import {
  eq,
  ne,
  gt,
  gte,
  lt,
  lte,
  inArray,
  notInArray,
  between,
  like,
  ilike,
  isNull,
  isNotNull,
  and,
  or,
  not
} from "drizzle-orm";
```

### 🖆 Equality

```typescript
const result = await db
  .select()
  .from(users)
  .where(eq(users.active, true));
```

### 🖆 Not Equal

```typescript
const result = await db
  .select()
  .from(users)
  .where(ne(users.name, "Ali"));
```

### 🖆 Greater Than

```typescript
const result = await db
  .select()
  .from(products)
  .where(gt(products.price, 100));
```

### 🖆 Greater Than or Equal

```typescript
const result = await db
  .select()
  .from(products)
  .where(gte(products.price, 100));
```

### 🖆 Less Than

```typescript
const result = await db
  .select()
  .from(products)
  .where(lt(products.price, 500));
```

### 🖆 IN Operator

```typescript
const result = await db
  .select()
  .from(users)
  .where(inArray(users.id, [1, 2, 3]));
```

### 🖆 BETWEEN Operator

```typescript
const result = await db
  .select()
  .from(products)
  .where(between(products.price, 100, 500));
```

### 🖆 LIKE Operator

```typescript
const result = await db
  .select()
  .from(users)
  .where(like(users.name, "%Muhammad%"));
```

### 🖆 Case-Insensitive Matching

For PostgreSQL:

```typescript
const result = await db
  .select()
  .from(users)
  .where(ilike(users.name, "%muhammad%"));
```

### 🖆 NULL Conditions

```typescript
const result = await db
  .select()
  .from(users)
  .where(isNull(users.deletedAt));
```

Check non-NULL values:

```typescript
const result = await db
  .select()
  .from(users)
  .where(isNotNull(users.deletedAt));
```

### 🖆 AND Conditions

```typescript
const result = await db
  .select()
  .from(users)
  .where(
    and(
      eq(users.active, true),
      eq(users.role, "admin")
    )
  );
```

### 🖆 OR Conditions

```typescript
const result = await db
  .select()
  .from(users)
  .where(
    or(
      eq(users.role, "admin"),
      eq(users.role, "manager")
    )
  );
```

### 🖆 Combining AND and OR

```typescript
const result = await db
  .select()
  .from(users)
  .where(
    and(
      eq(users.active, true),
      or(
        eq(users.role, "admin"),
        eq(users.role, "manager")
      )
    )
  );
```

This represents:

```sql
WHERE active = true
  AND (
    role = 'admin'
    OR role = 'manager'
  )
```

# 🗁 Sorting and Pagination

### 🖆 Order By

Use `orderBy()` with `asc()` and `desc()`.

```typescript
import {
  asc,
  desc
} from "drizzle-orm";

const result = await db
  .select()
  .from(users)
  .orderBy(desc(users.createdAt));
```

### 🖆 Multiple Ordering Conditions

```typescript
const result = await db
  .select()
  .from(users)
  .orderBy(
    asc(users.name),
    desc(users.createdAt)
  );
```

### 🖆 Limit

```typescript
const result = await db
  .select()
  .from(users)
  .limit(10);
```

### 🖆 Offset

```typescript
const result = await db
  .select()
  .from(users)
  .limit(10)
  .offset(20);
```

### 🖆 Pagination Example

```typescript
async function getUsers(page: number, pageSize: number) {
  const safePage = Math.max(1, page);

  const safePageSize = Math.min(
    100,
    Math.max(1, pageSize)
  );

  const offset = (safePage - 1) * safePageSize;

  return db
    .select()
    .from(users)
    .orderBy(desc(users.createdAt), desc(users.id))
    .limit(safePageSize)
    .offset(offset);
}
```

The secondary `id` ordering creates a deterministic order when multiple users have identical timestamps.

### 🖆 Keyset Pagination

For large datasets, keyset pagination can avoid the growing cost of large offsets.

Example using an integer ID:

```typescript
const result = await db
  .select()
  .from(users)
  .where(gt(users.id, lastSeenId))
  .orderBy(asc(users.id))
  .limit(20);
```

For compound ordering, construct a cursor condition that matches the complete ordering, including a unique tie-breaker.

# 🗁 Joins

Drizzle supports SQL joins through explicit query methods.

### 🖆 Inner Join

An inner join returns matching records from both tables.

```typescript
const result = await db
  .select({
    userName: users.name,
    postTitle: posts.title
  })
  .from(users)
  .innerJoin(
    posts,
    eq(users.id, posts.userId)
  );
```

### 🖆 Left Join

A left join returns all records from the left table and matching records from the right table.

```typescript
const result = await db
  .select({
    userName: users.name,
    postTitle: posts.title
  })
  .from(users)
  .leftJoin(
    posts,
    eq(users.id, posts.userId)
  );
```

When no post matches, the right-side result fields are nullable.

### 🖆 Right Join

```typescript
const result = await db
  .select()
  .from(users)
  .rightJoin(
    posts,
    eq(users.id, posts.userId)
  );
```

### 🖆 Full Join

```typescript
const result = await db
  .select()
  .from(users)
  .fullJoin(
    posts,
    eq(users.id, posts.userId)
  );
```

Join support and exact behavior depend on the database dialect.

### 🖆 Multiple Joins

```typescript
const result = await db
  .select({
    userName: users.name,
    postTitle: posts.title,
    commentContent: comments.content
  })
  .from(users)
  .leftJoin(
    posts,
    eq(users.id, posts.userId)
  )
  .leftJoin(
    comments,
    eq(posts.id, comments.postId)
  );
```

Multiple one-to-many joins can multiply result rows. Consider aggregation or separate queries when the result set becomes large.

# 🗁 Relationships and Relational Queries

### 🖆 Defining Relationships

Drizzle separates table definitions from relation declarations.

Create `src/db/schema/posts.ts`:

```typescript
import {
  pgTable,
  serial,
  integer,
  varchar,
  text
} from "drizzle-orm/pg-core";

export const posts = pgTable("posts", {
  id: serial("id").primaryKey(),

  title: varchar("title", {
    length: 200
  }).notNull(),

  content: text("content"),

  userId: integer("user_id")
    .notNull()
    .references(() => users.id)
});
```

The referenced `users` table must be imported.

### 🖆 Defining Relations

Create `src/db/schema/relations.ts`:

```typescript
import {
  relations
} from "drizzle-orm";

import { users } from "./users";
import { posts } from "./posts";

export const usersRelations = relations(
  users,
  ({ many }) => ({
    posts: many(posts)
  })
);

export const postsRelations = relations(
  posts,
  ({ one }) => ({
    author: one(users, {
      fields: [posts.userId],
      references: [users.id]
    })
  })
);
```

Relations describe how tables should be connected when using Drizzle's relational query API.

A relation declaration does not create a database foreign key. The actual foreign key must be defined in the table schema.

### 🖆 Relational Query API

With the schema and relations registered in the Drizzle instance, retrieve a user with related posts:

```typescript
const user = await db.query.users.findFirst({
  where: {
    id: 1
  },

  with: {
    posts: true
  }
});
```

The result contains the selected user and its related posts.

### 🖆 Selecting Related Columns

```typescript
const user = await db.query.users.findFirst({
  columns: {
    id: true,
    name: true
  },

  with: {
    posts: {
      columns: {
        id: true,
        title: true
      }
    }
  }
});
```

### 🖆 Filtering Related Records

```typescript
const user = await db.query.users.findFirst({
  where: {
    id: 1
  },

  with: {
    posts: {
      where: {
        published: true
      }
    }
  }
});
```

The relational query API provides a convenient way to retrieve nested data while retaining inferred TypeScript result types.

# 🗁 Aggregation

### 🖆 COUNT

```typescript
import {
  count
} from "drizzle-orm";

const result = await db
  .select({
    totalUsers: count()
  })
  .from(users);
```

### 🖆 SUM

```typescript
import {
  sum
} from "drizzle-orm";

const result = await db
  .select({
    totalRevenue: sum(orders.total)
  })
  .from(orders);
```

### 🖆 AVG

```typescript
import {
  avg
} from "drizzle-orm";

const result = await db
  .select({
    averagePrice: avg(products.price)
  })
  .from(products);
```

### 🖆 MIN and MAX

```typescript
import {
  min,
  max
} from "drizzle-orm";

const result = await db
  .select({
    lowestPrice: min(products.price),
    highestPrice: max(products.price)
  })
  .from(products);
```

### 🖆 GROUP BY

```typescript
const result = await db
  .select({
    userId: posts.userId,
    totalPosts: count()
  })
  .from(posts)
  .groupBy(posts.userId);
```

### 🖆 HAVING

```typescript
import {
  count,
  gt,
  sql
} from "drizzle-orm";

const result = await db
  .select({
    userId: posts.userId,
    totalPosts: count()
  })
  .from(posts)
  .groupBy(posts.userId)
  .having(gt(count(), 5));
```

Drizzle provides helpers for common aggregates. For more specialized database functions, use SQL expressions or database-specific functionality.

# 🗁 Transactions

### 🖆 What Is a Transaction?

A transaction groups multiple operations into a single logical unit.

A successful transaction commits its changes. A failed transaction rolls them back.

Transactions are important when multiple operations must preserve data consistency.

### 🖆 Basic Transaction

```typescript
await db.transaction(async (tx) => {
  await tx.insert(users).values({
    name: "Ali",
    email: "ali@example.com"
  });

  await tx.insert(posts).values({
    title: "Introduction to Databases",
    userId: 1
  });
});
```

If an operation throws an error, the transaction is rolled back.

The example assumes the referenced user ID is valid. In production, obtain generated identifiers from the insert result rather than assuming a fixed ID.

### 🖆 Using Returning Values

```typescript
await db.transaction(async (tx) => {
  const [user] = await tx
    .insert(users)
    .values({
      name: "Ali",
      email: "ali@example.com"
    })
    .returning({
      id: users.id
    });

  await tx.insert(posts).values({
    title: "Database Fundamentals",
    userId: user.id
  });
});
```

### 🖆 Transaction Rollback

Throwing an error causes the transaction callback to fail and the transaction to roll back.

```typescript
await db.transaction(async (tx) => {
  await tx.insert(users).values({
    name: "Ali",
    email: "ali@example.com"
  });

  throw new Error("Cancel transaction");
});
```

### 🖆 Transaction Configuration

Drizzle supports transaction configuration through its database-specific driver integration.

For PostgreSQL, isolation-level configuration can be provided through transaction options supported by the installed Drizzle version and driver.

Conceptually:

```typescript
await db.transaction(
  async (tx) => {
    // Database operations
  },
  {
    isolationLevel: "serializable"
  }
);
```

Verify supported options against the exact driver and Drizzle version being used.

### 🖆 Nested Transactions

Nested transaction callbacks can use savepoints when supported by the dialect and driver.

```typescript
await db.transaction(async (tx) => {
  await tx.insert(users).values({
    name: "Ali",
    email: "ali@example.com"
  });

  await tx.transaction(async (nestedTx) => {
    await nestedTx.insert(posts).values({
      title: "Nested Transaction Example",
      userId: 1
    });
  });
});
```

Nested transactions are not independent top-level database transactions. Their behavior is based on the underlying savepoint support.

# 🗁 Raw SQL

### 🖆 Why Use Raw SQL?

Drizzle provides a SQL template tag for writing SQL directly while retaining parameterization.

It is useful for:

* Complex queries.
* Recursive common table expressions.
* Specialized database functions.
* Window functions.
* Advanced PostgreSQL features.
* Database-specific optimizations.

### 🖆 Using the SQL Template

```typescript
import {
  sql
} from "drizzle-orm";

const result = await db.execute(
  sql`SELECT * FROM users`
);
```

### 🖆 Parameterized Values

```typescript
const email = "user@example.com";

const result = await db.execute(
  sql`
    SELECT *
    FROM users
    WHERE email = ${email}
  `
);
```

Drizzle parameterizes interpolated values rather than concatenating them directly into SQL.

### 🖆 Dynamic SQL Expressions

```typescript
const result = await db.execute(
  sql`
    SELECT
      COUNT(*) AS total_users
    FROM users
    WHERE active = ${true}
  `
);
```

### 🖆 Dynamic Identifiers

Values and SQL identifiers are different.

An interpolated value can be parameterized, but a table name or column identifier must be represented as an SQL identifier expression or selected from a trusted allowlist.

Never build dynamic SQL identifiers from untrusted request input.

# 🗁 Migrations with Drizzle Kit

### 🖆 What Is Drizzle Kit?

Drizzle Kit is the companion CLI tool used to manage database schema migrations.

It can:

* Read Drizzle schema declarations.
* Generate SQL migration files.
* Apply migrations.
* Inspect schema differences.
* Support schema-based database workflows.

### 🖆 Configure Drizzle Kit

Create `drizzle.config.ts`:

```typescript
import "dotenv/config";

import {
  defineConfig
} from "drizzle-kit";

export default defineConfig({
  dialect: "postgresql",

  schema: "./src/db/schema/**/*.ts",

  out: "./drizzle",

  dbCredentials: {
    url: process.env.DATABASE_URL!
  }
});
```

The exact configuration options depend on the installed Drizzle Kit version and database driver.

### 🖆 Generate Migrations

```bash
npx drizzle-kit generate
```

Drizzle Kit compares the current schema declarations with its migration metadata and generates SQL migration files.

Example generated SQL:

```sql
CREATE TABLE "users" (
  "id" serial PRIMARY KEY NOT NULL,
  "name" varchar(100) NOT NULL,
  "email" varchar(150) NOT NULL,
  "active" boolean DEFAULT true NOT NULL
);

CREATE UNIQUE INDEX "users_email_unique"
ON "users" ("email");
```

Generated SQL depends on the schema definitions and the database dialect.

### 🖆 Apply Migrations

```bash
npx drizzle-kit migrate
```

This applies unapplied migration files to the configured database.

### 🖆 Push Schema Changes

Drizzle Kit also provides:

```bash
npx drizzle-kit push
```

`push` compares the declared schema with the database and applies schema changes directly without generating the same version-controlled migration workflow.

It can be convenient during development and prototyping.

For production systems, reviewed migration files provide a more controlled and auditable schema-change process.

### 🖆 Inspect the Database

```bash
npx drizzle-kit studio
```

Drizzle Studio provides a graphical interface for inspecting database tables and records.

Its availability and behavior depend on the installed Drizzle Kit version and configuration.

### 🖆 Migration Best Practices

* Keep migration files in version control.
* Review generated SQL before applying it.
* Use migrations for shared and production environments.
* Avoid destructive schema changes without a data migration plan.
* Apply migrations through a controlled deployment process.
* Keep schema definitions and database structure synchronized.
* Test migrations against realistic data volumes.
* Use expand-and-contract changes for applications requiring rolling deployments.

# 🗁 Seeding Data

### 🖆 What Is Database Seeding?

Seeding inserts initial or sample records into a database.

Typical use cases include:

* Development accounts.
* Test users.
* Reference data.
* Initial application settings.
* Demonstration records.

### 🖆 Simple Seeder Script

Create `src/db/seed.ts`:

```typescript
import { db, pool } from "./index";
import { users } from "./schema/users";

async function seed() {
  try {
    await db.insert(users).values([
      {
        name: "Ali",
        email: "ali@example.com"
      },
      {
        name: "Ahmed",
        email: "ahmed@example.com"
      }
    ]);
  } finally {
    await pool.end();
  }
}

seed().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

Run the script:

```bash
npx tsx src/db/seed.ts
```

### 🖆 Idempotent Seeding

A seeder should ideally be safe to execute more than once.

PostgreSQL example using conflict handling:

```typescript
await db
  .insert(users)
  .values({
    name: "Ali",
    email: "ali@example.com"
  })
  .onConflictDoNothing({
    target: users.email
  });
```

This avoids inserting a duplicate record when the unique email already exists.

For production reference data, use stable identifiers and explicit update strategies when records must remain synchronized.

# 🗁 Schema Validation

### 🖆 Database Constraints

Drizzle schema declarations can define database constraints.

```typescript
import {
  pgTable,
  serial,
  varchar,
  integer,
  check
} from "drizzle-orm/pg-core";

import {
  sql
} from "drizzle-orm";

export const products = pgTable(
  "products",
  {
    id: serial("id").primaryKey(),

    name: varchar("name", {
      length: 150
    }).notNull(),

    price: integer("price").notNull()
  },
  (table) => [
    check(
      "products_price_positive",
      sql`${table.price} >= 0`
    )
  ]
);
```

The database enforces the check constraint when data is inserted or updated.

### 🖆 Application-Level Validation

Drizzle is primarily a database toolkit. It does not replace an application validation framework.

Libraries such as Zod can validate external input.

Install Zod:

```bash
npm install zod
```

Example:

```typescript
import { z } from "zod";

const createUserSchema = z.object({
  name: z.string().min(1).max(100),

  email: z.string().email()
});

const input = createUserSchema.parse(req.body);

await db.insert(users).values(input);
```

This separates HTTP input validation from database constraints.

### 🖆 Validation vs Constraints

| Feature | Application Validation | Database Constraint |
| --- | --- | --- |
| Execution | Application layer | Database layer |
| Purpose | Validate incoming data | Enforce persistent integrity |
| Protects against other database clients | No | Yes |
| Custom error messages | Flexible | Database-dependent |
| Prevents concurrent uniqueness violations | Not reliably by itself | Yes |

Use both when appropriate.

# 🗁 Relations vs Foreign Keys

### 🖆 Foreign Keys

Foreign keys are database constraints that enforce referential integrity.

```typescript
export const posts = pgTable("posts", {
  id: serial("id").primaryKey(),

  userId: integer("user_id")
    .notNull()
    .references(() => users.id)
});
```

This prevents a post from referencing a user ID that does not exist, subject to the constraint's configured behavior.

### 🖆 Relations

Drizzle relations provide metadata for relational queries.

```typescript
export const usersRelations = relations(
  users,
  ({ many }) => ({
    posts: many(posts)
  })
);
```

The distinction is important:

| Foreign Key | Drizzle Relation |
| --- | --- |
| Database-level constraint | ORM-level relationship metadata |
| Enforces referential integrity | Describes query relationships |
| Defined in table schema | Defined using `relations()` |
| Exists in database | Exists in application schema |

A relation declaration alone does not guarantee that the underlying database enforces referential integrity.

# 🗁 Performance Optimization

### 🖆 Select Only Required Columns

Avoid retrieving every column when only a few are needed.

```typescript
const result = await db
  .select({
    id: users.id,
    name: users.name
  })
  .from(users);
```

### 🖆 Add Appropriate Indexes

Define indexes based on query patterns.

```typescript
import {
  index
} from "drizzle-orm/pg-core";

export const users = pgTable(
  "users",
  {
    id: serial("id").primaryKey(),
    email: varchar("email", {
      length: 150
    }).notNull()
  },
  (table) => [
    index("users_email_idx").on(table.email)
  ]
);
```

### 🖆 Avoid N+1 Queries

Use joins or relational queries when related records are needed together.

### 🖆 Use Pagination

Limit the number of returned rows.

For large tables, consider keyset pagination.

### 🖆 Use Transactions

Group related writes into a transaction when consistency requires it.

### 🖆 Use Bulk Operations

Insert multiple records in a single statement when appropriate.

```typescript
await db
  .insert(users)
  .values(userRecords);
```

### 🖆 Inspect SQL and Execution Plans

Drizzle's SQL-like API makes it easier to understand query structure, but the database still determines the execution plan.

For PostgreSQL:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'user@example.com';
```

Evaluate:

* Index usage.
* Sequential scans.
* Join strategies.
* Estimated versus actual rows.
* Execution time.
* Sorting and aggregation costs.

### 🖆 Keep Database Connections Under Control

Configure connection pools according to deployment size and database connection limits.

Do not create a new independent pool for every incoming HTTP request.

# 🗁 Error Handling

### 🖆 Common Database Errors

Errors depend on the database driver and dialect.

Typical examples include:

* Unique constraint violations.
* Foreign key violations.
* Not-null violations.
* Check constraint violations.
* Connection errors.
* Query timeouts.
* Transaction failures.

### 🖆 Handling Errors

```typescript
try {
  await db.insert(users).values({
    name: "Ali",
    email: "ali@example.com"
  });
} catch (error) {
  console.error("Database operation failed:", error);

  throw error;
}
```

### 🖆 Handling PostgreSQL Constraint Errors

PostgreSQL errors expose SQLSTATE codes through the driver error object.

For example:

| SQLSTATE | Meaning |
| --- | --- |
| `23502` | Not-null violation |
| `23503` | Foreign key violation |
| `23505` | Unique violation |
| `23514` | Check violation |
| `40001` | Serialization failure |
| `40P01` | Deadlock detected |

Example:

```typescript
try {
  await db.insert(users).values({
    name: "Ali",
    email: "existing@example.com"
  });
} catch (error: any) {
  if (error.code === "23505") {
    console.error("Email already exists.");
  } else {
    throw error;
  }
}
```

For production code, use an appropriate error type or narrowing strategy for the selected driver rather than relying on `any`.

# 🗁 Drizzle with Express

### 🖆 Database Module

Create a database module that exports a shared Drizzle instance.

```typescript
import { db } from "./db";
```

### 🖆 User Repository

Create `src/repositories/user.repository.ts`:

```typescript
import {
  eq
} from "drizzle-orm";

import { db } from "../db";
import { users } from "../db/schema/users";

export async function findAllUsers() {
  return db
    .select({
      id: users.id,
      name: users.name,
      email: users.email
    })
    .from(users);
}

export async function findUserById(id: number) {
  const result = await db
    .select()
    .from(users)
    .where(eq(users.id, id))
    .limit(1);

  return result[0] ?? null;
}

export async function createUser(data: {
  name: string;
  email: string;
}) {
  const result = await db
    .insert(users)
    .values(data)
    .returning();

  return result[0];
}
```

### 🖆 Express Controller

```typescript
import {
  Request,
  Response,
  NextFunction
} from "express";

import * as userRepository from "../repositories/user.repository";

export async function getUsers(
  req: Request,
  res: Response,
  next: NextFunction
) {
  try {
    const users = await userRepository.findAllUsers();

    res.json({
      data: users
    });
  } catch (error) {
    next(error);
  }
}

export async function createUser(
  req: Request,
  res: Response,
  next: NextFunction
) {
  try {
    const user = await userRepository.createUser({
      name: req.body.name,
      email: req.body.email
    });

    res.status(201).json({
      data: user
    });
  } catch (error) {
    next(error);
  }
}
```

Validate request data before passing it to the repository. The repository should receive trusted, validated input.

# 🗁 Drizzle vs Prisma vs Sequelize vs TypeORM

| Feature | Drizzle | Prisma | Sequelize | TypeORM |
| --- | --- | --- | --- | --- |
| Primary approach | SQL-like ORM | Generated client | Model-based ORM | Entity-based ORM |
| TypeScript inference | Strong | Strong | Available | Available |
| Schema definition | TypeScript | Prisma schema | JavaScript / TypeScript | Decorators or EntitySchema |
| Query style | SQL-like | Generated API | Model methods | Repository / QueryBuilder |
| Relations | Relation metadata | Schema relations | Associations | Entity relations |
| Migrations | Drizzle Kit | Prisma Migrate | Sequelize CLI | TypeORM CLI |
| Raw SQL | Supported | Supported | Supported | Supported |
| Abstraction level | Relatively thin | Higher-level | Higher-level | Higher-level |

### 🖆 When to Choose Drizzle

Drizzle is a good choice when:

* Building modern TypeScript applications.
* SQL knowledge is important to the team.
* Strong schema-derived types are required.
* Developers prefer explicit query construction.
* A lightweight ORM is preferred.
* Database-specific SQL behavior matters.

### 🖆 When to Choose Prisma

Prisma may be preferable when:

* A generated query client is preferred.
* A declarative schema is desirable.
* Strong developer tooling and autocomplete are priorities.
* The team prefers a higher-level abstraction.

### 🖆 When to Choose Sequelize

Sequelize may be preferable when:

* Maintaining an existing Sequelize application.
* JavaScript-first ORM conventions are already established.
* Model-based CRUD and associations fit the application.

### 🖆 When to Choose TypeORM

TypeORM may be preferable when:

* Entity-oriented architecture is important.
* Decorator-based models are preferred.
* Repository and EntityManager patterns fit the application.

The best choice depends on the team's SQL expertise, database requirements, application architecture, and maintenance expectations.

# 🗁 Best Practices

### 🖆 Schema Design

* Use explicit database column types.
* Define primary and foreign keys.
* Add unique constraints for business rules.
* Use indexes based on actual query patterns.
* Keep schema definitions organized by domain.
* Separate relation metadata from database constraints.

### 🖆 Query Design

* Select only required columns.
* Use parameterized expressions.
* Prefer joins or relational queries when appropriate.
* Use stable ordering for pagination.
* Avoid retrieving unbounded result sets.
* Inspect generated SQL for complex operations.

### 🖆 Transaction Management

* Keep transactions short.
* Use transactions for related writes.
* Handle deadlocks and serialization failures appropriately.
* Avoid external API calls inside database transactions.
* Respect the database's isolation semantics.

### 🖆 Migration Management

* Commit migrations to version control.
* Review generated SQL.
* Test migrations before production deployment.
* Avoid destructive changes without a recovery plan.
* Prefer controlled migrations over direct production schema pushes.

### 🖆 TypeScript Practices

* Use inferred select and insert types.
* Validate external input independently.
* Avoid unnecessary type assertions.
* Keep database models separate from API response contracts.
* Use strict TypeScript settings where practical.

### 🖆 Security

* Never concatenate untrusted input into SQL strings.
* Use parameterized values.
* Validate dynamic SQL identifiers with allowlists.
* Apply authorization checks in the application layer.
* Use least-privilege database credentials.
* Avoid exposing sensitive database columns in API responses.

# 🗁 Practical Exercises

### 🖆 Exercise: Build a User Management System

Create a TypeScript application using Drizzle and PostgreSQL.

Requirements:

* Configure a PostgreSQL connection.
* Define a users table.
* Add primary key and unique email constraints.
* Infer select and insert types.
* Implement user creation.
* Implement retrieval by ID.
* Implement listing with pagination.
* Implement updates.
* Implement deletion.
* Generate and apply migrations.

### 🖆 Exercise: Build a Blog Database

Create these tables:

```text
users
-----
id
name
email

posts
-----
id
title
content
published
user_id

comments
--------
id
content
post_id
user_id
```

Requirements:

* Define all database foreign keys.
* Define Drizzle relations.
* Retrieve posts with their authors.
* Retrieve posts with their comments.
* Retrieve users with their posts.
* Implement pagination.
* Add indexes for common lookup conditions.
* Prevent unnecessary database queries.

### 🖆 Exercise: Build a Bank Transfer

Create a transaction-based transfer operation.

Requirements:

* Define an accounts table.
* Define a transactions table.
* Retrieve source and destination accounts.
* Validate the available balance.
* Update both account balances.
* Record the transfer.
* Execute all operations within one transaction.
* Handle concurrent transfers safely.
* Roll back all operations when an error occurs.

# 🗁 Knowledge Check

1. What is Drizzle ORM?
2. Why is Drizzle described as TypeScript-first?
3. What is the purpose of `pgTable()`?
4. What is the role of Drizzle Kit?
5. What is the difference between `$inferSelect` and `$inferInsert`?
6. How do you define a primary key?
7. How do you define a foreign key?
8. What is the difference between a foreign key and a Drizzle relation?
9. How do you insert a record?
10. How do you select specific columns?
11. How do `eq()`, `gt()`, and `inArray()` work?
12. How do you combine AND and OR conditions?
13. How do you implement pagination?
14. What is the difference between an inner join and a left join?
15. What is the relational query API?
16. How do you execute a transaction?
17. When should raw SQL be used?
18. What is the purpose of `returning()`?
19. What is the difference between `generate` and `push`?
20. Why should production schema changes use reviewed migrations?

# 🗁 Key Takeaways

* Drizzle is a lightweight, TypeScript-first ORM and SQL query builder.
* Its syntax closely resembles SQL.
* Schemas are defined using TypeScript declarations.
* Type inference reduces duplication between database schemas and application types.
* CRUD operations use SQL-like query methods.
* Operators support filtering and logical conditions.
* Joins provide explicit control over relational queries.
* Relations provide metadata for nested relational queries.
* Foreign keys enforce database-level referential integrity.
* Transactions group related operations into a logical unit.
* Raw SQL supports advanced database-specific operations.
* Drizzle Kit manages schema migrations.
* Zod and similar libraries can handle application-level input validation.
* Connection pooling remains important for production workloads.
* Query execution plans should be inspected when optimizing performance.

# 🗁 Further Reading

* [Drizzle ORM Official Documentation](https://orm.drizzle.team/docs/overview)
* [Drizzle PostgreSQL Getting Started](https://orm.drizzle.team/docs/get-started-postgresql)
* [Drizzle Schema Declaration](https://orm.drizzle.team/docs/sql-schema-declaration)
* [Drizzle Queries](https://orm.drizzle.team/docs/select)
* [Drizzle Joins](https://orm.drizzle.team/docs/joins)
* [Drizzle Relations](https://orm.drizzle.team/docs/relations)
* [Drizzle Transactions](https://orm.drizzle.team/docs/transactions)
* [Drizzle Kit](https://orm.drizzle.team/docs/kit-overview)
* [Drizzle Migrations](https://orm.drizzle.team/docs/migrations)
* [Drizzle Performance](https://orm.drizzle.team/docs/performance)
