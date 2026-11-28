# TypeORM

TypeORM is an Object-Relational Mapper (ORM) for JavaScript and TypeScript applications. It provides tools for defining entities, mapping database tables, managing relationships, executing queries, handling transactions, and maintaining database schemas.

TypeORM is particularly useful in TypeScript applications because it supports class-based entity definitions, decorators, repositories, and a flexible QueryBuilder API.

It supports several relational database systems, including PostgreSQL, MySQL, MariaDB, SQLite, Microsoft SQL Server, and others.

Official documentation: <https://typeorm.io/>

# 🗁 What Is TypeORM?

TypeORM maps application classes to relational database tables.

Developers define entities using TypeScript classes and decorators. TypeORM uses this metadata to understand the database structure and provide database operations.

For example:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column
} from "typeorm";

@Entity()
export class User {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column()
    name!: string;

    @Column({ unique: true })
    email!: string;
}
```

The `User` class represents a database entity.

TypeORM uses the decorators to identify:

* The database table.
* The primary key.
* Database columns.
* Column constraints.
* Relationships.
* Entity metadata.

The application can then interact with users through repositories or an EntityManager.

# 🗁 TypeORM Architecture

A typical TypeORM application follows this architecture:

```text
Application
     |
     v
Services / Controllers
     |
     v
Repository / EntityManager
     |
     v
TypeORM
     |
     v
Database Driver
     |
     v
Connection Pool
     |
     v
Database Server
```

The main components are:

| Component | Responsibility |
| --- | --- |
| Entity | Defines a persistent application object |
| DataSource | Configures and initializes database connectivity |
| Repository | Provides operations for a specific entity |
| EntityManager | Manages persistence operations across entities |
| QueryBuilder | Constructs SQL queries programmatically |
| Migration | Defines a versioned database schema change |
| Relation | Defines associations between entities |

# 🗁 Prerequisites

Before using TypeORM, understand:

* JavaScript and TypeScript.
* Classes and decorators.
* Async and await.
* Promises.
* Relational database fundamentals.
* SQL CRUD operations.
* Primary and foreign keys.
* Database relationships.
* Transactions.

This document uses TypeScript, Node.js, and PostgreSQL for its examples.

# 🗁 Project Setup

Create a Node.js project:

```bash
mkdir typeorm-demo
cd typeorm-demo

npm init -y
```

Install TypeORM and PostgreSQL dependencies:

```bash
npm install typeorm pg reflect-metadata dotenv
```

Install TypeScript development dependencies:

```bash
npm install -D typescript tsx @types/node
```

Initialize TypeScript:

```bash
npx tsc --init
```

TypeORM's traditional decorator-based entity definitions require decorator support.

Configure `tsconfig.json` with the relevant compiler options:

```json
{
    "compilerOptions": {
        "target": "ES2022",
        "module": "NodeNext",
        "moduleResolution": "NodeNext",
        "strict": true,
        "experimentalDecorators": true,
        "emitDecoratorMetadata": true,
        "esModuleInterop": true,
        "skipLibCheck": true,
        "outDir": "./dist"
    },
    "include": ["src/**/*.ts"]
}
```

The project uses `reflect-metadata` to support TypeORM's metadata-based decorators.

# 🗁 Project Structure

A maintainable TypeORM project can use this structure:

```text
typeorm-demo/
|
+-- src/
|   |
|   +-- config/
|   |   |
|   |   +-- data-source.ts
|   |
|   +-- entities/
|   |   |
|   |   +-- User.ts
|   |   +-- Post.ts
|   |
|   +-- repositories/
|   |
|   +-- services/
|   |
|   +-- migrations/
|   |
|   +-- index.ts
|
+-- .env
+-- .gitignore
+-- package.json
+-- tsconfig.json
```

The structure separates database configuration, entities, migrations, and application logic.

# 🗁 Database Configuration

Create a PostgreSQL database:

```sql
CREATE DATABASE typeorm_demo;
```

Create an `.env` file:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=password
DB_DATABASE=typeorm_demo
```

Keep credentials outside source code.

Add `.env` to `.gitignore`:

```gitignore
node_modules/
dist/
.env
```

# 🗁 DataSource Configuration

TypeORM uses a `DataSource` object to configure database connectivity.

Create `src/config/data-source.ts`:

```typescript
import "reflect-metadata";
import "dotenv/config";

import { DataSource } from "typeorm";
import { User } from "../entities/User.js";
import { Post } from "../entities/Post.js";

export const AppDataSource = new DataSource({
    type: "postgres",

    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),

    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,

    database: process.env.DB_DATABASE,

    synchronize: false,

    logging: false,

    entities: [
        User,
        Post
    ],

    migrations: [
        "dist/migrations/*.js"
    ]
});
```

Important configuration properties:

| Property | Purpose |
| --- | --- |
| `type` | Database engine |
| `host` | Database server hostname |
| `port` | Database server port |
| `username` | Database user |
| `password` | Database password |
| `database` | Database name |
| `synchronize` | Automatically synchronizes entity definitions |
| `logging` | Enables database query logging |
| `entities` | Entity classes or entity file patterns |
| `migrations` | Migration classes or migration file patterns |

For production applications, use migrations instead of automatic schema synchronization.

# 🗁 Initialize DataSource

Before using repositories or executing database operations, initialize the DataSource.

```typescript
import { AppDataSource } from "./config/data-source.js";

async function main() {
    try {
        await AppDataSource.initialize();

        console.log("Database connected");

    } catch (error) {
        console.error("Database connection failed:", error);
        process.exitCode = 1;
    }
}

main();
```

`initialize()` establishes the database connection and prepares TypeORM's metadata and connection resources.

At application shutdown, release database resources:

```typescript
await AppDataSource.destroy();
```

A production application should integrate this with its shutdown lifecycle.

# 🗁 Entities

An entity represents a database table through a TypeScript class.

Create `src/entities/User.ts`:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column,
    CreateDateColumn,
    UpdateDateColumn
} from "typeorm";

@Entity("users")
export class User {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column({
        type: "varchar",
        length: 100
    })
    name!: string;

    @Column({
        type: "varchar",
        length: 255,
        unique: true
    })
    email!: string;

    @Column({
        default: true
    })
    active!: boolean;

    @CreateDateColumn()
    createdAt!: Date;

    @UpdateDateColumn()
    updatedAt!: Date;
}
```

The `@Entity()` decorator marks a class as a database entity.

The optional table name argument specifies the database table name.

# 🗁 Primary Keys

TypeORM supports several primary-key strategies.

**Generated Primary Key**

```typescript
@PrimaryGeneratedColumn()
id!: number;
```

This creates a generated numeric identifier.

**UUID Primary Key**

```typescript
@PrimaryGeneratedColumn("uuid")
id!: string;
```

This creates a UUID-based identifier.

**Manually Assigned Primary Key**

```typescript
@PrimaryColumn()
code!: string;
```

The application supplies the primary-key value.

**Composite Primary Key**

Multiple fields can participate in a primary key:

```typescript
@Entity("enrollments")
export class Enrollment {
    @PrimaryColumn()
    studentId!: number;

    @PrimaryColumn()
    courseId!: number;
}
```

The database uses both fields to identify an enrollment.

# 🗁 Column Definitions

The `@Column()` decorator defines entity properties that map to database columns.

Example:

```typescript
@Column({
    type: "varchar",
    length: 150,
    nullable: false
})
name!: string;
```

Common column options include:

| Option | Purpose |
| --- | --- |
| `type` | Database column type |
| `name` | Database column name |
| `length` | String column length where supported |
| `nullable` | Allows SQL NULL values |
| `unique` | Creates a uniqueness constraint |
| `default` | Database default value |
| `precision` | Numeric or temporal precision |
| `scale` | Numeric scale |
| `array` | Array column support on compatible databases |

Database-specific column types should be selected according to the target database.

# 🗁 Column Type Examples

**String**

```typescript
@Column({
    type: "varchar",
    length: 100
})
name!: string;
```

**Integer**

```typescript
@Column({
    type: "int"
})
age!: number;
```

**Boolean**

```typescript
@Column({
    type: "boolean",
    default: true
})
active!: boolean;
```

**Decimal**

```typescript
@Column({
    type: "decimal",
    precision: 12,
    scale: 2
})
price!: string;
```

Some database drivers return decimal values as strings to preserve precision. Do not assume every numeric database type maps safely to JavaScript `number`.

**Timestamp**

```typescript
@Column({
    type: "timestamptz"
})
createdAt!: Date;
```

This example is PostgreSQL-specific.

# 🗁 Special Column Decorators

TypeORM provides decorators for commonly used columns.

**CreateDateColumn**

```typescript
@CreateDateColumn()
createdAt!: Date;
```

Automatically manages a creation timestamp.

**UpdateDateColumn**

```typescript
@UpdateDateColumn()
updatedAt!: Date;
```

Automatically updates a timestamp during supported update operations.

**DeleteDateColumn**

```typescript
@DeleteDateColumn()
deletedAt!: Date | null;
```

Supports soft deletion by storing a deletion timestamp.

These decorators provide ORM-managed behavior. They should not be confused with independent database triggers.

# 🗁 Entity Relationships

TypeORM supports four common relationship types:

* One-to-One.
* One-to-Many.
* Many-to-One.
* Many-to-Many.

Relationships use decorators to describe associations between entity classes.

# 🗁 One-to-One Relationship

Consider users and profiles.

One user can have one profile, and one profile belongs to one user.

`User.ts`:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    OneToOne
} from "typeorm";

import { Profile } from "./Profile.js";

@Entity("users")
export class User {
    @PrimaryGeneratedColumn()
    id!: number;

    @OneToOne(
        () => Profile,
        profile => profile.user
    )
    profile!: Profile;
}
```

`Profile.ts`:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column,
    OneToOne,
    JoinColumn
} from "typeorm";

import { User } from "./User.js";

@Entity("profiles")
export class Profile {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column({
        nullable: true
    })
    bio!: string | null;

    @OneToOne(
        () => User,
        user => user.profile
    )
    @JoinColumn()
    user!: User;
}
```

`@JoinColumn()` identifies the owning side of the relationship.

The owning side contains the foreign-key column.

# 🗁 One-to-Many Relationship

A user can create multiple posts.

`User.ts`:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column,
    OneToMany
} from "typeorm";

import { Post } from "./Post.js";

@Entity("users")
export class User {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column()
    name!: string;

    @OneToMany(
        () => Post,
        post => post.author
    )
    posts!: Post[];
}
```

`Post.ts`:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column,
    ManyToOne
} from "typeorm";

import { User } from "./User.js";

@Entity("posts")
export class Post {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column()
    title!: string;

    @ManyToOne(
        () => User,
        user => user.posts
    )
    author!: User;
}
```

The `ManyToOne` side owns the foreign key.

TypeORM creates a foreign-key column for the relationship when the schema is created or migrated.

# 🗁 Many-to-Many Relationship

Consider students and courses.

A student can enroll in multiple courses, and each course can contain multiple students.

`Student.ts`:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column,
    ManyToMany,
    JoinTable
} from "typeorm";

import { Course } from "./Course.js";

@Entity("students")
export class Student {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column()
    name!: string;

    @ManyToMany(
        () => Course,
        course => course.students
    )
    @JoinTable()
    courses!: Course[];
}
```

`Course.ts`:

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column,
    ManyToMany
} from "typeorm";

import { Student } from "./Student.js";

@Entity("courses")
export class Course {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column()
    title!: string;

    @ManyToMany(
        () => Student,
        student => student.courses
    )
    students!: Student[];
}
```

`@JoinTable()` identifies the owning side of the many-to-many relationship.

The database uses a junction table to connect students and courses.

When the relationship requires additional attributes, create an explicit junction entity with two many-to-one relationships instead.

# 🗁 Repositories

A repository provides database operations for a particular entity.

Retrieve a repository through the DataSource:

```typescript
const userRepository =
    AppDataSource.getRepository(User);
```

A repository provides methods for common database operations.

| Method | Purpose |
| --- | --- |
| `save()` | Inserts or updates an entity |
| `insert()` | Executes an insert operation |
| `find()` | Retrieves matching records |
| `findOne()` | Retrieves one matching record |
| `findOneBy()` | Retrieves one record using conditions |
| `update()` | Executes an update |
| `delete()` | Executes a delete |
| `remove()` | Removes an entity instance |
| `count()` | Counts matching records |
| `exists()` | Checks whether matching records exist |
| `create()` | Creates an entity instance |
| `createQueryBuilder()` | Creates a query builder |

Repository APIs provide a convenient interface for entity-specific operations.

# 🗁 Create Records

Use `create()` and `save()` to create an entity.

```typescript
const userRepository =
    AppDataSource.getRepository(User);

const user = userRepository.create({
    name: "Alex",
    email: "alex@example.com"
});

await userRepository.save(user);
```

`create()` constructs an entity instance in memory.

`save()` persists the entity.

You can also insert directly:

```typescript
await userRepository.insert({
    name: "Morgan",
    email: "morgan@example.com"
});
```

`insert()` performs a direct insert operation and does not provide the same entity-loading and lifecycle behavior as `save()`.

# 🗁 Read Records

Retrieve all users:

```typescript
const users = await userRepository.find();
```

Retrieve one user by ID:

```typescript
const user = await userRepository.findOneBy({
    id: 1
});
```

Retrieve one user with `findOne()`:

```typescript
const user = await userRepository.findOne({
    where: {
        email: "alex@example.com"
    }
});
```

Retrieve a user or return an error if it does not exist:

```typescript
const user = await userRepository.findOneByOrFail({
    id: 1
});
```

Choose the method according to whether a missing record is an expected outcome.

# 🗁 Filtering Records

TypeORM supports conditions through repository find options.

```typescript
const users = await userRepository.find({
    where: {
        active: true
    }
});
```

Multiple conditions in one object are combined with AND semantics.

```typescript
const users = await userRepository.find({
    where: {
        active: true,
        name: "Alex"
    }
});
```

Use `FindOperator` helpers for more advanced conditions.

```typescript
import {
    MoreThan,
    LessThan,
    In,
    Like,
    Not,
    IsNull
} from "typeorm";
```

Examples:

```typescript
const users = await userRepository.find({
    where: {
        id: MoreThan(10)
    }
});
```

```typescript
const users = await userRepository.find({
    where: {
        id: In([1, 2, 3])
    }
});
```

```typescript
const users = await userRepository.find({
    where: {
        name: Like("%Alex%")
    }
});
```

```typescript
const users = await userRepository.find({
    where: {
        name: Not("Guest")
    }
});
```

```typescript
const users = await userRepository.find({
    where: {
        deletedAt: IsNull()
    }
});
```

For more complex logical expressions, use arrays of `where` conditions or QueryBuilder.

# 🗁 Sorting and Pagination

TypeORM supports ordering, offset, and limit through find options.

```typescript
const users = await userRepository.find({
    order: {
        createdAt: "DESC"
    },

    skip: 20,
    take: 10
});
```

This retrieves ten records after skipping twenty.

Use a stable ordering that includes a unique tie-breaker when paginating.

For large datasets, consider keyset pagination using QueryBuilder.

# 🗁 Update Records

Use `update()` to update matching database records.

```typescript
await userRepository.update(
    { id: 1 },
    {
        name: "Alex Morgan"
    }
);
```

The update operation returns an `UpdateResult`.

It does not require loading the entity first.

Alternatively, load and save an entity:

```typescript
const user = await userRepository.findOneBy({
    id: 1
});

if (user) {
    user.name = "Alex Morgan";

    await userRepository.save(user);
}
```

The second approach works with an entity instance and can involve entity lifecycle behavior.

# 🗁 Delete Records

Use `delete()` to delete records matching a condition.

```typescript
await userRepository.delete({
    id: 1
});
```

Use `remove()` when working with a loaded entity instance:

```typescript
const user = await userRepository.findOneBy({
    id: 1
});

if (user) {
    await userRepository.remove(user);
}
```

The choice depends on whether entity loading and lifecycle behavior are required.

# 🗁 Soft Delete

Soft deletion marks a record as deleted without physically removing it.

Add a `DeleteDateColumn`:

```typescript
@Entity("users")
export class User {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column()
    name!: string;

    @DeleteDateColumn()
    deletedAt!: Date | null;
}
```

Delete a record using:

```typescript
await userRepository.softDelete({
    id: 1
});
```

Restore it:

```typescript
await userRepository.restore({
    id: 1
});
```

By default, TypeORM excludes soft-deleted records from normal find operations for entities using `DeleteDateColumn`.

Use `withDeleted: true` when deleted records must also be retrieved.

# 🗁 Loading Relationships

TypeORM supports relationship loading through find options.

Example:

```typescript
const users = await userRepository.find({
    relations: {
        posts: true
    }
});
```

Nested relationships can also be loaded:

```typescript
const users = await userRepository.find({
    relations: {
        posts: {
            comments: true
        }
    }
});
```

Relationship loading can use joins or separate queries depending on configuration and query strategy.

Inspect generated SQL when loading large relationship graphs.

# 🗁 Eager and Lazy Relations

TypeORM supports eager and lazy relationship loading.

**Eager Relations**

An eager relation is automatically loaded by applicable repository find operations.

```typescript
@ManyToOne(
    () => User,
    user => user.posts,
    {
        eager: true
    }
)
author!: User;
```

Eager loading is convenient when a relationship is frequently required.

However, it can introduce unnecessary data retrieval.

**Lazy Relations**

Lazy relationships are declared using Promise-based properties.

```typescript
@ManyToOne(
    () => User,
    user => user.posts
)
author!: Promise<User>;
```

The relationship can be loaded through:

```typescript
const author = await post.author;
```

Lazy loading may introduce additional database queries and the N+1 problem.

Use it deliberately and measure its behavior.

# 🗁 EntityManager

EntityManager provides operations for managing multiple entity types.

Example:

```typescript
const user = await AppDataSource.manager.findOneBy(
    User,
    { id: 1 }
);
```

Create a record:

```typescript
const user = AppDataSource.manager.create(User, {
    name: "Alex",
    email: "alex@example.com"
});

await AppDataSource.manager.save(user);
```

Repositories are specialized interfaces for individual entities.

EntityManager provides a more general interface for database operations.

# 🗁 QueryBuilder

TypeORM QueryBuilder allows developers to construct SQL queries programmatically.

It is particularly useful for:

* Complex filters.
* Joins.
* Aggregations.
* Subqueries.
* Grouping.
* Conditional query construction.
* Efficient field selection.

Example:

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .where("user.active = :active", {
        active: true
    })
    .orderBy("user.createdAt", "DESC")
    .getMany();
```

The QueryBuilder translates the query into SQL and executes it.

# 🗁 Query Parameters

Use named parameters instead of concatenating untrusted values into SQL.

Safe:

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .where("user.email = :email", {
        email: "alex@example.com"
    })
    .getMany();
```

Unsafe:

```typescript
const email = userInput;

const users = await userRepository
    .createQueryBuilder("user")
    .where(`user.email = '${email}'`)
    .getMany();
```

Parameters protect values, but dynamic identifiers require separate validation and safe handling.

# 🗁 Joins

QueryBuilder supports different join operations.

**Inner Join**

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .innerJoin("user.posts", "post")
    .getMany();
```

**Left Join**

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .leftJoin("user.posts", "post")
    .getMany();
```

**Join and Select**

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .leftJoinAndSelect("user.posts", "post")
    .getMany();
```

`leftJoinAndSelect()` retrieves the related records and includes them in the resulting entities.

Use joins carefully because loading several collection relationships can multiply SQL result rows.

# 🗁 Select Specific Columns

QueryBuilder allows selecting specific columns.

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .select([
        "user.id",
        "user.name"
    ])
    .getMany();
```

This reduces unnecessary data transfer when the application does not need every entity field.

When selecting partial entities, remember that omitted properties are not populated.

# 🗁 Aggregation and Grouping

Use QueryBuilder for aggregate queries.

```typescript
const result = await AppDataSource
    .getRepository(Post)
    .createQueryBuilder("post")
    .select("post.authorId", "authorId")
    .addSelect("COUNT(post.id)", "postCount")
    .groupBy("post.authorId")
    .getRawMany();
```

Add a HAVING condition:

```typescript
const result = await AppDataSource
    .getRepository(Post)
    .createQueryBuilder("post")
    .select("post.authorId", "authorId")
    .addSelect("COUNT(post.id)", "postCount")
    .groupBy("post.authorId")
    .having("COUNT(post.id) > :count", {
        count: 5
    })
    .getRawMany();
```

Aggregate queries commonly return raw results rather than fully populated entity instances.

# 🗁 Subqueries

QueryBuilder supports subqueries.

Example:

```typescript
const users = await userRepository
    .createQueryBuilder("user")
    .where(
        qb => {
            const subQuery = qb
                .subQuery()
                .select("post.authorId")
                .from(Post, "post")
                .getQuery();

            return "user.id IN " + subQuery;
        }
    )
    .getMany();
```

Subqueries can help express filtering based on related records.

For complex SQL, review the generated query and consider whether a direct SQL implementation is clearer.

# 🗁 Transactions

TypeORM supports transactions through DataSource, EntityManager, and QueryRunner.

The simplest approach uses the DataSource transaction method.

```typescript
await AppDataSource.transaction(
    async (transactionalEntityManager) => {
        const user = transactionalEntityManager.create(User, {
            name: "Alex",
            email: "alex@example.com"
        });

        await transactionalEntityManager.save(user);

        const post = transactionalEntityManager.create(Post, {
            title: "Learning TypeORM",
            author: user
        });

        await transactionalEntityManager.save(post);
    }
);
```

The transaction commits when the callback completes successfully.

If an error escapes the callback, the transaction is rolled back.

**Important:** Use the supplied transactional EntityManager for every operation that belongs to the transaction. Using the global manager or a global repository may execute outside that transaction.

# 🗁 QueryRunner

QueryRunner provides more explicit control over a database connection and transaction.

Example:

```typescript
const queryRunner =
    AppDataSource.createQueryRunner();

await queryRunner.connect();

try {
    await queryRunner.startTransaction();

    await queryRunner.manager.save(User, {
        name: "Alex",
        email: "alex@example.com"
    });

    await queryRunner.commitTransaction();

} catch (error) {
    await queryRunner.rollbackTransaction();

    throw error;

} finally {
    await queryRunner.release();
}
```

QueryRunner is useful when an application needs:

* Explicit transaction control.
* A dedicated connection.
* Manual commit and rollback.
* Transaction isolation configuration.
* Fine-grained database operations.

Always release the QueryRunner to return its connection to the pool.

# 🗁 Database Migrations

TypeORM migrations manage database schema changes through version-controlled migration classes.

A migration generally provides two methods:

* `up()` applies the change.
* `down()` attempts to reverse the change.

Example:

```typescript
import {
    MigrationInterface,
    QueryRunner,
    TableColumn
} from "typeorm";

export class AddPhoneToUsers implements MigrationInterface {
    public async up(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.addColumn(
            "users",
            new TableColumn({
                name: "phone",
                type: "varchar",
                length: "30",
                isNullable: true
            })
        );
    }

    public async down(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.dropColumn(
            "users",
            "phone"
        );
    }
}
```

The migration modifies the `users` table by adding a nullable phone column.

The `down()` method removes it.

Not every migration is safely reversible, especially when data is deleted or transformed.

# 🗁 Migration Configuration

The DataSource configuration should include migration locations.

```typescript
export const AppDataSource = new DataSource({
    type: "postgres",

    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),

    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,

    database: process.env.DB_DATABASE,

    synchronize: false,

    entities: [
        "dist/entities/*.js"
    ],

    migrations: [
        "dist/migrations/*.js"
    ]
});
```

The file patterns should match the files available in the execution environment.

For a TypeScript development workflow, TypeORM CLI commands can use an appropriate TypeScript loader.

# 🗁 Migration Commands

Generate a migration from detected schema changes:

```bash
npx typeorm-ts-node-esm migration:generate \
  src/migrations/AddPhoneToUsers \
  -d src/config/data-source.ts
```

Create an empty migration:

```bash
npx typeorm-ts-node-esm migration:create \
  src/migrations/AddPhoneToUsers
```

Run pending migrations:

```bash
npx typeorm-ts-node-esm migration:run \
  -d src/config/data-source.ts
```

Revert the latest migration:

```bash
npx typeorm-ts-node-esm migration:revert \
  -d src/config/data-source.ts
```

The TypeScript ESM CLI helper is available through the TypeORM ecosystem's `typeorm-ts-node-esm` command when its corresponding development dependency is installed.

For production, compile migration files and run them through the appropriate TypeORM CLI configuration for the built JavaScript output.

# 🗁 Schema Synchronization

TypeORM provides automatic schema synchronization.

```typescript
const AppDataSource = new DataSource({
    type: "postgres",

    // Other database options

    synchronize: true
});
```

When enabled, TypeORM attempts to synchronize database structures with entity definitions during initialization.

This is convenient for prototypes and disposable development databases.

For production systems, use:

```typescript
synchronize: false
```

Manage changes through migrations instead.

Automatic synchronization should not replace controlled, reviewed schema changes in production.

# 🗁 Subscribers and Entity Listeners

TypeORM supports entity listeners and subscribers for reacting to persistence lifecycle events.

**Entity Listener**

An entity can define lifecycle methods through decorators.

```typescript
import {
    Entity,
    PrimaryGeneratedColumn,
    Column,
    BeforeInsert
} from "typeorm";

@Entity("users")
export class User {
    @PrimaryGeneratedColumn()
    id!: number;

    @Column()
    name!: string;

    @BeforeInsert()
    normalizeName() {
        this.name = this.name.trim();
    }
}
```

The listener runs before a supported insert operation involving the entity.

**Entity Subscriber**

Subscribers provide a separate mechanism for observing entity events.

```typescript
import {
    EventSubscriber,
    EntitySubscriberInterface,
    InsertEvent
} from "typeorm";

import { User } from "../entities/User.js";

@EventSubscriber()
export class UserSubscriber
    implements EntitySubscriberInterface<User> {

    listenTo() {
        return User;
    }

    beforeInsert(event: InsertEvent<User>) {
        console.log("Inserting user:", event.entity);
    }
}
```

Register subscribers through the DataSource configuration.

Lifecycle hooks and subscribers are useful for reusable behavior, but they should not be treated as a replacement for database constraints or transaction design.

# 🗁 Soft Delete and Query Behavior

Soft deletion is particularly useful for applications that need to retain historical records.

TypeORM supports:

```typescript
await userRepository.softDelete({
    id: 1
});
```

Restore:

```typescript
await userRepository.restore({
    id: 1
});
```

Retrieve deleted and active records:

```typescript
const users = await userRepository.find({
    withDeleted: true
});
```

For more advanced recovery and audit requirements, design explicit retention and authorization policies.

# 🗁 Connection Pooling

TypeORM uses database-driver connection management.

For PostgreSQL, the underlying `pg` driver provides pool configuration.

Example:

```typescript
const AppDataSource = new DataSource({
    type: "postgres",

    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),

    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,

    database: process.env.DB_DATABASE,

    extra: {
        max: 10,
        idleTimeoutMillis: 30000,
        connectionTimeoutMillis: 5000
    },

    entities: [User],
    synchronize: false
});
```

The `extra` options are driver-specific.

Important pool settings include:

* Maximum connections.
* Idle timeout.
* Connection acquisition timeout.
* Connection lifetime where supported.

Calculate connection requirements across all application instances rather than configuring each process independently.

# 🗁 Query Logging

TypeORM supports query logging through DataSource configuration.

```typescript
const AppDataSource = new DataSource({
    type: "postgres",

    // Database configuration

    logging: [
        "query",
        "error",
        "warn"
    ],

    entities: [User],
    synchronize: false
});
```

This can help developers inspect:

* Generated SQL.
* Query execution patterns.
* Unexpected database operations.
* Errors.
* Potential N+1 queries.

For production, configure logging carefully to avoid excessive output and sensitive information exposure.

# 🗁 Performance Optimization

TypeORM applications should follow database performance fundamentals.

**Use QueryBuilder for Complex Queries**

QueryBuilder offers more control over joins, filtering, and selected fields.

**Select Required Columns**

Avoid loading unnecessary entity properties.

**Avoid N+1 Queries**

Load relationships deliberately and consider batching.

**Use Appropriate Indexes**

Create indexes based on actual query conditions.

**Use Bulk Operations**

Use `insert()`, `update()`, and other bulk-oriented operations when appropriate.

**Keep Transactions Short**

Avoid unnecessary work inside transaction callbacks.

**Inspect Generated SQL**

Enable query logging during development.

**Use Efficient Pagination**

Consider keyset pagination for large datasets.

**Configure Connection Pools**

Ensure the pool matches the application's concurrency and database capacity.

# 🗁 TypeORM Advantages

* Strong TypeScript integration.
* Class-based entity definitions.
* Decorator-based metadata.
* Repository pattern support.
* EntityManager for shared persistence operations.
* Flexible QueryBuilder.
* Relationship mapping.
* Transaction and QueryRunner support.
* Migration tooling.
* Multiple database drivers.
* Entity listeners and subscribers.

# 🗁 TypeORM Limitations

* Decorator and metadata configuration can add complexity.
* Lazy loading may introduce unexpected queries.
* Complex relationship loading can produce expensive SQL.
* Entity synchronization can be risky in production.
* Generated queries still require performance inspection.
* Some advanced database features require raw SQL.
* ORM abstractions can introduce coupling to TypeORM-specific patterns.
* TypeScript metadata and runtime configuration require careful setup.

# 🗁 TypeORM vs Prisma

Both TypeORM and Prisma provide database abstraction, but they use different approaches.

| Feature | TypeORM | Prisma |
| --- | --- | --- |
| Schema definition | Entity classes and decorators | Prisma Schema Language |
| Database access | Repositories, EntityManager, QueryBuilder | Generated Prisma Client |
| TypeScript integration | Class and metadata-oriented | Generated type-safe API |
| Query construction | Repository and QueryBuilder | Prisma query API and raw SQL |
| Relationships | Decorator-based associations | Schema relation definitions |
| Migrations | Migration classes | SQL migration files |
| Lifecycle hooks | Entity listeners and subscribers | Client extensions and application logic |
| Database introspection | Supported | Supported |
| Development workflow | Code-first or database-first | Schema-driven or database-first |

The choice depends on architecture, team preference, type-system requirements, and query complexity.

# 🗁 When to Choose TypeORM

TypeORM is useful when:

* Building TypeScript backend applications.
* Using class-based domain models.
* Working with entity and repository patterns.
* Needing flexible SQL QueryBuilder support.
* Integrating database access into an established TypeScript application.
* Requiring explicit transaction and connection management.
* Working with relational databases through a consistent abstraction.

It is especially relevant in applications using architectural patterns that organize persistence around entities and repositories.

# 🗁 Practical Exercise

Build a task-management application using TypeORM and PostgreSQL.

Create these entities:

```text
User
 |
 +-- id
 +-- name
 +-- email
 |
 +-- tasks

Task
 |
 +-- id
 +-- title
 +-- description
 +-- completed
 +-- userId
 |
 +-- comments

Comment
 |
 +-- id
 +-- content
 +-- taskId
 +-- userId
```

**Entity Modeling**

* Define all three entities.
* Configure primary keys.
* Configure foreign keys.
* Define one-to-many relationships.
* Add unique constraints.
* Add appropriate indexes.

**CRUD Operations**

* Create users.
* Create tasks.
* Create comments.
* Retrieve records.
* Update task status.
* Delete comments.
* Implement soft deletion for tasks.

**Repositories**

* Retrieve users by email.
* Retrieve completed tasks.
* Count tasks per user.
* Retrieve tasks with their comments.

**QueryBuilder**

* Implement task filtering.
* Add sorting and pagination.
* Join users with tasks.
* Group tasks by completion status.
* Implement a search query.

**Transactions**

* Create a task and its initial comment in one transaction.
* Test rollback behavior.
* Use QueryRunner for an explicit transaction.

**Migrations**

* Generate the initial migration.
* Add a new task priority column.
* Review the generated SQL.
* Apply the migration.
* Test rollback in a development database.

**Performance**

* Inspect generated SQL.
* Identify unnecessary relationship loading.
* Add indexes.
* Compare repository queries with QueryBuilder.
* Configure query logging and connection pooling.

# 🗁 Knowledge Check

* What is TypeORM?
* What is the purpose of an entity?
* What does the `@Entity()` decorator do?
* What is the role of `DataSource`?
* What is the difference between Repository and EntityManager?
* What is the purpose of `@PrimaryGeneratedColumn()`?
* Which side owns the foreign key in a one-to-many relationship?
* What does `@JoinTable()` do?
* What is the difference between `save()` and `insert()`?
* What is the difference between `remove()` and `delete()`?
* What is QueryBuilder?
* How do parameterized query conditions prevent SQL injection?
* What is the difference between eager and lazy loading?
* What is the purpose of QueryRunner?
* Why should production applications use migrations instead of automatic synchronization?
* Why must transaction operations use the supplied transactional EntityManager?
* How can TypeORM query logging help identify performance problems?

# 🗁 Key Takeaways

* TypeORM is an ORM for JavaScript and TypeScript applications.
* Entities represent database tables through decorated classes.
* DataSource configures and initializes database connectivity.
* Repositories provide entity-specific database operations.
* EntityManager provides a general persistence interface.
* Relationships are defined through decorators such as `@OneToMany`, `@ManyToOne`, and `@ManyToMany`.
* QueryBuilder provides flexible SQL construction.
* Transactions can be managed through DataSource or QueryRunner.
* Migrations provide controlled database schema evolution.
* Automatic schema synchronization is appropriate for limited development scenarios, not uncontrolled production deployments.
* Connection pooling and query logging are important operational concerns.
* TypeORM does not remove the need to understand SQL and database performance.

# 🗁 Further Reading

* TypeORM Official Documentation: <https://typeorm.io/>
* TypeORM Getting Started: <https://typeorm.io/docs/getting-started/>
* Entity Documentation: <https://typeorm.io/docs/entity/entities/>
* Repository Documentation: <https://typeorm.io/docs/working-with-entity-manager/repository-api/>
* QueryBuilder Documentation: <https://typeorm.io/docs/query-builder/select-query-builder/>
* Relations Documentation: <https://typeorm.io/docs/relations/relations/>
* Transactions Documentation: <https://typeorm.io/docs/transactions/>
* Migrations Documentation: <https://typeorm.io/docs/migrations/why/>
