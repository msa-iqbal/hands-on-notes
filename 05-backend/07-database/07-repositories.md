# Repository Pattern

The Repository Pattern is a software design pattern that provides an abstraction between application business logic and data persistence.

It centralizes data-access operations behind a repository interface or class.

Instead of allowing services to communicate directly with database clients, repositories expose methods that describe the data operations the application needs.

For example, without a repository:

```typescript
import { prisma } from "./database.js";

export async function getUser(userId: number) {
  return prisma.user.findUnique({
    where: {
      id: userId,
    },
  });
}
```

The service directly depends on Prisma.

With a repository:

```typescript
export interface UserRepository {
  findById(id: number): Promise<User | null>;
}
```

The service depends on the repository abstraction:

```typescript
export class UserService {
  constructor(
    private readonly users: UserRepository
  ) {}

  async getUser(id: number) {
    return this.users.findById(id);
  }
}
```

The database implementation is handled separately.

# 🗁 Why Use the Repository Pattern?

The Repository Pattern separates business logic from database-specific implementation details.

Important benefits include:

* Separation of concerns.
* Centralized data-access logic.
* Reduced database coupling.
* Easier unit testing.
* Reusable query operations.
* Consistent persistence interfaces.
* Easier database implementation replacement.
* Better alignment with layered and clean architecture.

It is particularly useful when an application has complex business logic or multiple persistence requirements.

# 🗁 The Problem Without a Repository

Consider a service that directly uses Prisma:

```typescript
import { prisma } from "../database/prisma.js";

export class UserService {
  async getUser(id: number) {
    return prisma.user.findUnique({
      where: {
        id,
      },
    });
  }

  async createUser(
    name: string,
    email: string
  ) {
    return prisma.user.create({
      data: {
        name,
        email,
      },
    });
  }
}
```

This approach works, but it introduces several dependencies.

* The service knows about Prisma.
* Database operations are mixed with business logic.
* Testing may require database-specific setup or extensive mocking.
* Changing persistence technology can affect service code.
* Query logic can become duplicated across services.

The Repository Pattern addresses these concerns by moving persistence operations into dedicated components.

# 🗁 Repository Architecture

A typical repository-based architecture looks like this:

```text
        API / Controller
               |
               v
          Application
            Service
               |
               v
       Repository Interface
               |
               v
      Repository Implementation
               |
               v
        ORM / Query Builder
               |
               v
          Database
```

The application service depends on a repository contract rather than a particular database library.

The repository implementation handles database-specific operations.

# 🗁 Repository Components

A repository-based implementation commonly contains the following components.

**Repository Interface**

Defines the operations available to application services.

**Repository Implementation**

Implements the interface using Prisma, TypeORM, Knex, raw SQL, or another persistence mechanism.

**Domain Model**

Represents the business entities used by the application.

**Application Service**

Coordinates business operations and uses repositories to access data.

**Dependency Injection**

Provides the appropriate repository implementation to the service.

# 🗁 Project Structure

A practical Node.js and TypeScript project might use:

```text
src/
├── modules/
│   └── users/
│       ├── domain/
│       │   └── user.ts
│       │
│       ├── repositories/
│       │   ├── user.repository.ts
│       │   └── prisma-user.repository.ts
│       │
│       ├── services/
│       │   └── user.service.ts
│       │
│       ├── controllers/
│       │   └── user.controller.ts
│       │
│       └── users.module.ts
│
├── infrastructure/
│   └── database/
│       └── prisma.ts
│
└── main.ts
```

The exact structure depends on application size and architectural preferences.

For small applications, fewer directories may be sufficient.

# 🗁 Defining a Domain Model

A domain model represents the application's business data.

Example `user.ts`:

```typescript
export interface User {
  id: number;
  name: string;
  email: string;
  createdAt: Date;
}
```

This model describes a user independently of a specific ORM.

The application can use this type without importing Prisma-specific types.

In a richer domain model, the entity may also contain business rules and behavior.

# 🗁 Defining a Repository Interface

A repository interface describes the operations required by the application.

Example `user.repository.ts`:

```typescript
import type { User } from "../domain/user.js";

export interface UserRepository {
  findById(id: number): Promise<User | null>;

  findByEmail(email: string): Promise<User | null>;

  findAll(): Promise<User[]>;

  create(
    data: Omit<User, "id" | "createdAt">
  ): Promise<User>;

  update(
    id: number,
    data: Partial<Pick<User, "name" | "email">>
  ): Promise<User | null>;

  delete(id: number): Promise<boolean>;
}
```

The interface defines the persistence operations without specifying how they are implemented.

Notice that the interface does not expose Prisma methods or database connection details.

# 🗁 Implementing a Prisma Repository

Now create a repository implementation using Prisma.

Example `prisma-user.repository.ts`:

```typescript
import type { PrismaClient } from "@prisma/client";

import type { User } from "../domain/user.js";
import type { UserRepository } from "./user.repository.js";

export class PrismaUserRepository
  implements UserRepository
{
  constructor(
    private readonly prisma: PrismaClient
  ) {}

  async findById(id: number): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: {
        id,
      },
    });
  }

  async findByEmail(
    email: string
  ): Promise<User | null> {
    return this.prisma.user.findUnique({
      where: {
        email,
      },
    });
  }

  async findAll(): Promise<User[]> {
    return this.prisma.user.findMany();
  }

  async create(
    data: Omit<User, "id" | "createdAt">
  ): Promise<User> {
    return this.prisma.user.create({
      data,
    });
  }

  async update(
    id: number,
    data: Partial<Pick<User, "name" | "email">>
  ): Promise<User | null> {
    const existing = await this.prisma.user.findUnique({
      where: {
        id,
      },
    });

    if (!existing) {
      return null;
    }

    return this.prisma.user.update({
      where: {
        id,
      },
      data,
    });
  }

  async delete(id: number): Promise<boolean> {
    const result = await this.prisma.user.deleteMany({
      where: {
        id,
      },
    });

    return result.count > 0;
  }
}
```

This implementation translates repository operations into Prisma queries.

The example assumes the Prisma `User` model matches the application model. In larger systems, explicit mapping between persistence records and domain entities is often preferable.

# 🗁 Understanding the Update Operation

The previous implementation checks whether a user exists before updating.

However, this introduces two database operations:

```text
SELECT user
    |
    v
Check existence
    |
    v
UPDATE user
```

Another transaction could modify or delete the record between these operations.

For simple updates, the repository can instead handle the ORM's not-found behavior.

Example:

```typescript
import { Prisma } from "@prisma/client";

async update(
  id: number,
  data: Partial<Pick<User, "name" | "email">>
): Promise<User | null> {
  try {
    return await this.prisma.user.update({
      where: {
        id,
      },
      data,
    });
  } catch (error) {
    if (
      error instanceof Prisma.PrismaClientKnownRequestError &&
      error.code === "P2025"
    ) {
      return null;
    }

    throw error;
  }
}
```

This avoids the separate existence query.

The repository translates a database-specific not-found error into the application's expected result.

# 🗁 Using the Repository in a Service

The service uses the repository interface.

Example `user.service.ts`:

```typescript
import type { UserRepository } from "../repositories/user.repository.js";

export class UserService {
  constructor(
    private readonly users: UserRepository
  ) {}

  async getUser(id: number) {
    const user = await this.users.findById(id);

    if (!user) {
      throw new Error("User not found");
    }

    return user;
  }

  async registerUser(
    name: string,
    email: string
  ) {
    const existingUser =
      await this.users.findByEmail(email);

    if (existingUser) {
      throw new Error("Email already exists");
    }

    return this.users.create({
      name,
      email,
    });
  }
}
```

The service handles application rules.

The repository handles persistence.

For example, checking whether an email is already registered is an application-level decision, while retrieving the matching record is a persistence operation.

A unique database constraint must still enforce email uniqueness because application-level checks alone cannot prevent concurrent duplicate registrations.

# 🗁 Dependency Injection

Dependency injection provides the repository implementation to the service.

Manual dependency injection:

```typescript
import { PrismaClient } from "@prisma/client";

import { PrismaUserRepository } from "./repositories/prisma-user.repository.js";
import { UserService } from "./services/user.service.js";

const prisma = new PrismaClient();

const userRepository =
  new PrismaUserRepository(prisma);

const userService =
  new UserService(userRepository);
```

The service receives its dependency through the constructor.

It does not create its own database client or repository.

This makes the service easier to test and maintain.

# 🗁 Repository Pattern in Express

A controller can call the application service without knowing how database operations are implemented.

Example:

```typescript
import type {
  Request,
  Response,
} from "express";

import type { UserService } from "../services/user.service.js";

export class UserController {
  constructor(
    private readonly users: UserService
  ) {}

  getUser = async (
    req: Request,
    res: Response
  ) => {
    const id = Number(req.params.id);

    const user = await this.users.getUser(id);

    res.json({
      data: user,
    });
  };
}
```

The dependency flow remains:

```text
Controller
    |
    v
UserService
    |
    v
UserRepository
    |
    v
PrismaUserRepository
    |
    v
Database
```

The controller does not need to import Prisma.

# 🗁 Repository Pattern in NestJS

NestJS provides dependency injection through modules and providers.

A repository interface can be represented by a token.

Example `user.repository.ts`:

```typescript
import type { User } from "../domain/user.js";

export interface UserRepository {
  findById(id: number): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
}

export const USER_REPOSITORY = Symbol(
  "USER_REPOSITORY"
);
```

The symbol acts as a runtime injection token.

TypeScript interfaces disappear at runtime, so they cannot be used directly as NestJS injection tokens.

Implement the repository:

```typescript
import { Injectable } from "@nestjs/common";
import { PrismaService } from "../../database/prisma.service.js";

import type { UserRepository } from "./user.repository.js";

@Injectable()
export class PrismaUserRepository
  implements UserRepository
{
  constructor(
    private readonly prisma: PrismaService
  ) {}

  findById(id: number) {
    return this.prisma.user.findUnique({
      where: {
        id,
      },
    });
  }

  findByEmail(email: string) {
    return this.prisma.user.findUnique({
      where: {
        email,
      },
    });
  }
}
```

Register the provider:

```typescript
import { Module } from "@nestjs/common";

import { PrismaUserRepository } from "./repositories/prisma-user.repository.js";
import { USER_REPOSITORY } from "./repositories/user.repository.js";
import { UserService } from "./services/user.service.js";

@Module({
  providers: [
    {
      provide: USER_REPOSITORY,
      useClass: PrismaUserRepository,
    },
    UserService,
  ],
  exports: [UserService],
})
export class UsersModule {}
```

Inject the repository:

```typescript
import { Inject, Injectable } from "@nestjs/common";

import {
  USER_REPOSITORY,
  type UserRepository,
} from "../repositories/user.repository.js";

@Injectable()
export class UserService {
  constructor(
    @Inject(USER_REPOSITORY)
    private readonly users: UserRepository
  ) {}

  async getUser(id: number) {
    const user = await this.users.findById(id);

    if (!user) {
      throw new Error("User not found");
    }

    return user;
  }
}
```

NestJS resolves the token to the registered implementation.

This allows the application to replace the Prisma implementation without changing the service's dependency contract.

# 🗁 Repository Pattern with TypeORM

TypeORM already provides repository objects for entities.

Example:

```typescript
const repository =
  AppDataSource.getRepository(User);

const users = await repository.find();
```

Developers can use these built-in repositories directly or wrap them in application-specific repositories.

Custom repository abstraction:

```typescript
export interface UserRepository {
  findById(id: number): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
}
```

Implementation:

```typescript
export class TypeOrmUserRepository
  implements UserRepository
{
  constructor(
    private readonly repository:
      Repository<User>
  ) {}

  findById(id: number) {
    return this.repository.findOneBy({ id });
  }

  findByEmail(email: string) {
    return this.repository.findOneBy({ email });
  }
}
```

This approach separates application-level repository contracts from TypeORM-specific APIs.

# 🗁 Repository Pattern with Knex

A query builder can also be hidden behind a repository interface.

Example:

```typescript
import type { Knex } from "knex";

export class KnexUserRepository {
  constructor(
    private readonly db: Knex
  ) {}

  async findById(id: number) {
    return this.db("users")
      .where({ id })
      .first();
  }

  async findByEmail(email: string) {
    return this.db("users")
      .where({ email })
      .first();
  }

  async findAll() {
    return this.db("users")
      .select("id", "name", "email");
  }
}
```

The application service can depend on an interface rather than the Knex implementation.

This keeps query-building details inside the persistence layer.

# 🗁 Repository Methods and Naming

Repository methods should describe the data operation or business-relevant query clearly.

Common naming patterns:

| Method | Purpose |
| --- | --- |
| `findById()` | Retrieve one record by ID |
| `findByEmail()` | Retrieve one record by email |
| `findAll()` | Retrieve all matching records |
| `findMany()` | Retrieve multiple records |
| `existsById()` | Check whether a record exists |
| `count()` | Count matching records |
| `create()` | Insert a record |
| `update()` | Modify a record |
| `delete()` | Remove a record |
| `save()` | Persist an entity, depending on the chosen abstraction |

Prefer names that communicate expected behavior.

For example, `findByEmail()` is clearer than a generic `query()` method when email lookup is a common application operation.

# 🗁 Repository vs DAO

DAO stands for Data Access Object.

Both DAO and Repository patterns isolate data-access logic, but they have different conceptual origins and emphasis.

**Data Access Object**

Provides an abstraction over low-level database operations.

**Repository**

Provides a collection-like abstraction over domain objects or aggregates, expressing persistence operations in terms of the application's domain.

Comparison:

| Repository | DAO |
| --- | --- |
| Domain-oriented | Persistence-oriented |
| Often models aggregate access | Often models table or data-access operations |
| Uses domain language | Uses database operation language |
| Can coordinate multiple persistence operations | Usually focuses on data access |
| Common in Domain-Driven Design | Common in data-access layering |

In real applications, the two patterns can overlap significantly.

The distinction is most useful when discussing architecture and domain boundaries.

# 🗁 Repository vs Service

A repository and a service have different responsibilities.

| Repository | Service |
| --- | --- |
| Handles persistence | Handles application or domain operations |
| Retrieves and stores data | Coordinates business workflows |
| Encapsulates database access | Applies business rules |
| Knows about persistence mechanisms | Depends on repository contracts |
| Should not own application workflows | Should not contain raw database query details |

For example:

```typescript
export class OrderService {
  constructor(
    private readonly orders: OrderRepository,
    private readonly inventory: InventoryRepository
  ) {}

  async cancelOrder(orderId: number) {
    const order = await this.orders.findById(orderId);

    if (!order) {
      throw new Error("Order not found");
    }

    if (order.status === "cancelled") {
      return order;
    }

    // Coordinate the cancellation workflow.
    // Persistence operations are delegated to repositories.
  }
}
```

The service coordinates the business operation, while repositories provide data access.

# 🗁 Repository and Unit of Work

The Unit of Work pattern coordinates multiple changes and commits them as one transaction.

Consider an order operation:

```text
Create Order
     |
     v
Create Order Items
     |
     v
Update Inventory
     |
     v
Commit Transaction
```

If any operation fails, the transaction should roll back.

A repository may perform individual persistence operations, while a Unit of Work manages their shared transaction boundary.

A simplified abstraction:

```typescript
export interface UnitOfWork {
  execute<T>(
    operation: (repositories: {
      orders: OrderRepository;
      inventory: InventoryRepository;
    }) => Promise<T>
  ): Promise<T>;
}
```

An infrastructure implementation can create transaction-scoped repositories and execute the operation inside a database transaction.

This pattern is useful when multiple repositories must participate in one atomic operation.

It is not necessary for every application. A single database transaction API may be sufficient for simpler use cases.

# 🗁 Transaction Management in Repositories

A common design challenge is deciding where transactions should be managed.

For simple operations, the repository can execute a single database operation.

For workflows involving multiple repositories, the application service or Unit of Work should coordinate the transaction.

Example using Prisma:

```typescript
await prisma.$transaction(async (tx) => {
  const orders = new PrismaOrderRepository(tx);
  const inventory = new PrismaInventoryRepository(tx);

  const order = await orders.create({
    userId: 1,
    status: "pending",
  });

  await inventory.decreaseStock(10, 1);

  return order;
});
```

The transaction-scoped Prisma client is passed to each repository.

This ensures all participating operations use the same transaction.

Avoid creating unrelated database clients inside repositories when they must share a transaction.

# 🗁 Testing Repositories

Repositories can be tested independently from application services.

There are two important testing approaches.

**Unit Tests**

Test repository behavior using a controlled dependency or mock.

**Integration Tests**

Test repository operations against a real database or an appropriately configured database instance.

Unit test example:

```typescript
import { describe, it, expect, vi } from "vitest";

import { UserService } from "./user.service.js";

describe("UserService", () => {
  it("returns an existing user", async () => {
    const users = {
      findById: vi.fn().mockResolvedValue({
        id: 1,
        name: "Muhammad",
        email: "muhammad@example.com",
        createdAt: new Date(),
      }),

      findByEmail: vi.fn(),
      findAll: vi.fn(),
      create: vi.fn(),
      update: vi.fn(),
      delete: vi.fn(),
    };

    const service = new UserService(users);

    const user = await service.getUser(1);

    expect(user.id).toBe(1);
    expect(users.findById).toHaveBeenCalledWith(1);
  });
});
```

The service test uses a fake repository implementation.

The service does not need a real database.

# 🗁 Repository Integration Testing

Integration tests verify that the repository implementation communicates correctly with the actual database.

Example:

```typescript
import { describe, it, expect, beforeAll, afterAll } from "vitest";

import { PrismaClient } from "@prisma/client";

import { PrismaUserRepository } from "./prisma-user.repository.js";

describe("PrismaUserRepository", () => {
  const prisma = new PrismaClient();

  const repository =
    new PrismaUserRepository(prisma);

  beforeAll(async () => {
    await prisma.$connect();
  });

  afterAll(async () => {
    await prisma.$disconnect();
  });

  it("creates and retrieves a user", async () => {
    const email = `test-${crypto.randomUUID()}@example.com`;

    const created = await repository.create({
      name: "Test User",
      email,
    });

    const found = await repository.findById(
      created.id
    );

    expect(found?.email).toBe(email);

    await repository.delete(created.id);
  });
});
```

Run integration tests against an isolated test database.

Clean up test data and avoid using production database credentials.

# 🗁 When Not to Use the Repository Pattern

The Repository Pattern is useful, but it is not always necessary.

It may introduce unnecessary complexity when:

* The application has only a few simple database operations.
* The ORM already provides sufficient abstraction.
* Repository interfaces merely duplicate ORM methods.
* Every repository contains only one-line pass-through methods.
* The application does not need independent persistence boundaries.
* The extra abstraction makes queries harder to understand.

For a small CRUD application, using an ORM directly in a service may be perfectly reasonable.

Introduce repositories when they solve an actual separation, testing, or maintainability problem.

# 🗁 Common Repository Pattern Mistakes

**Creating Generic Repositories Without a Clear Need**

A generic repository with methods such as `find()`, `save()`, and `remove()` may not express the application's actual requirements.

**Exposing ORM-Specific Types**

Returning Prisma-specific objects throughout the application can make the abstraction ineffective.

**Putting Business Logic Inside Repositories**

Repositories should focus on persistence. Application workflows and business decisions generally belong in services or domain objects.

**Creating Too Many Tiny Repositories**

Avoid unnecessary abstractions for operations that do not benefit from separation.

**Ignoring Transactions**

Multiple repositories participating in one workflow must share the correct transaction context.

**Returning Entire Database Records**

Avoid exposing sensitive fields or unnecessary persistence details to application consumers.

**Using Repositories as a Substitute for Database Knowledge**

The pattern does not eliminate the need to understand SQL, indexes, constraints, and transactions.

# 🗁 Repository Pattern Best Practices

* Define repository contracts around application requirements.
* Keep database-specific implementation details inside infrastructure.
* Use dependency injection to provide implementations.
* Keep business workflows in services or domain components.
* Prefer clear method names.
* Avoid exposing ORM-specific types unnecessarily.
* Use explicit mapping when persistence and domain models differ.
* Manage transaction boundaries deliberately.
* Ensure multiple repositories share transaction-scoped clients.
* Test application services with fake repositories.
* Test database implementations with integration tests.
* Avoid unnecessary generic abstractions.
* Keep repositories focused on persistence operations.
* Enforce important invariants with database constraints as well as application logic.

# 🗁 Key Takeaways

* The Repository Pattern abstracts data persistence behind a consistent interface.
* It separates business logic from database implementation details.
* Repository interfaces define the operations an application needs.
* Repository implementations can use Prisma, TypeORM, Knex, raw SQL, or other database tools.
* Dependency injection makes implementations replaceable and testable.
* Services coordinate business workflows, while repositories handle persistence.
* DAO and Repository patterns are related but conceptually different.
* Unit of Work can coordinate transactions across multiple repositories.
* Repository integration tests should verify behavior against a real database.
* Repositories are useful when they improve architecture, not merely because an ORM is present.

# 🗁 Practical Exercises

* Create a TypeScript User domain model.
* Define a UserRepository interface.
* Implement the interface using Prisma.
* Implement a UserService that depends on the interface.
* Inject the repository manually.
* Create an Express controller that uses the service.
* Register a repository provider in NestJS.
* Use a symbol as a runtime injection token.
* Implement the same repository using TypeORM.
* Implement a repository using Knex.
* Write unit tests using a fake repository.
* Write integration tests using PostgreSQL.
* Create OrderRepository and InventoryRepository.
* Coordinate both repositories inside one transaction.
* Implement a Unit of Work abstraction.
* Compare direct ORM access with repository-based access.
* Identify unnecessary repository abstractions in a sample project.
* Build a complete CRUD API using the Repository Pattern.

# 🗁 Further Reading

* [Martin Fowler — Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)
* [Martin Fowler — Data Access Object](https://martinfowler.com/eaaCatalog/dataAccessObject.html)
* [Martin Fowler — Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html)
* [Prisma Documentation](https://www.prisma.io/docs)
* [TypeORM Documentation](https://typeorm.io/)
* [NestJS Custom Providers](https://docs.nestjs.com/fundamentals/custom-providers)
* [Knex.js Documentation](https://knexjs.org/guide/)
