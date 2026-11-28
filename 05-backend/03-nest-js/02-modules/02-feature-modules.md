# NestJS Feature Modules

Feature modules are used to organize a NestJS application around specific business capabilities.

Instead of placing all controllers, services, and providers into one large module, you divide the application into smaller modules that represent independent features.

For example, an e-commerce application may contain:

* `UsersModule` for user management.
* `AuthModule` for authentication.
* `ProductsModule` for product management.
* `OrdersModule` for order processing.
* `PaymentsModule` for payment operations.
* `NotificationsModule` for notifications.

Each feature module groups related controllers, providers, and dependencies.

This approach improves maintainability, modularity, testability, and separation of concerns.

# 🗁 What Is a Feature Module?

A feature module is a NestJS module responsible for a particular application feature or business domain.

For example, a users feature might contain:

```text
users/
├── users.module.ts
├── users.controller.ts
├── users.service.ts
├── dto/
│   ├── create-user.dto.ts
│   └── update-user.dto.ts
└── entities/
    └── user.entity.ts
```

The module connects the components belonging to the users feature.

Example:

```typescript
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}
```

The module declares which controllers and providers belong to the feature.

# 🗁 Why Use Feature Modules?

Feature modules provide several architectural benefits.

**Separation of concerns**

Each module handles a specific responsibility.

For example, user management and payment processing should not be mixed into the same large service or controller.

**Maintainability**

Developers can locate feature-related code in one place.

**Reusability**

A module can expose selected providers for other modules to consume.

**Testability**

Features can be tested independently by configuring their module dependencies.

**Scalability**

New features can be introduced without continuously expanding the root module's implementation.

**Clear dependencies**

Module imports and exports make relationships between application features more explicit.

# 🗁 Creating a Feature Module with NestJS CLI

NestJS CLI provides commands for generating feature modules.

Create a users module:

```bash
nest generate module users
```

Short form:

```bash
nest g module users
```

Generate its controller:

```bash
nest g controller users
```

Generate its service:

```bash
nest g service users
```

The resulting structure:

```text
src/
├── app.module.ts
│
└── users/
    ├── users.module.ts
    ├── users.controller.ts
    ├── users.controller.spec.ts
    ├── users.service.ts
    └── users.service.spec.ts
```

The CLI automatically registers generated components in their corresponding module when it can identify the owning module.

# 🗁 Understanding Feature Module Components

A feature module commonly contains several components.

| Component | Responsibility |
| --- | --- |
| Module | Organizes the feature |
| Controller | Handles incoming requests |
| Service | Implements application operations |
| DTO | Defines request or response data contracts |
| Entity | Represents domain or persistence data |
| Repository | Abstracts data access when needed |
| Tests | Verify feature behavior |

Not every feature needs every component.

Start with the components required by the feature and introduce additional abstractions when they provide meaningful value.

# 🗁 Building a Users Feature

Consider a users feature that supports:

* Retrieving all users.
* Retrieving a user by ID.
* Creating a user.
* Updating a user.
* Deleting a user.

A possible structure:

```text
users/
├── users.module.ts
├── users.controller.ts
├── users.service.ts
├── dto/
│   ├── create-user.dto.ts
│   └── update-user.dto.ts
└── entities/
    └── user.entity.ts
```

**Create the entity**

`entities/user.entity.ts`:

```typescript
export class User {
  id: number;
  name: string;
  email: string;
}
```

This is a simple domain model. A database-backed application may use ORM-specific entity definitions instead.

**Create the DTO**

`dto/create-user.dto.ts`:

```typescript
import { IsEmail, IsNotEmpty, IsString } from 'class-validator';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;
}
```

**Create the service**

`users.service.ts`:

```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';
import { User } from './entities/user.entity';

@Injectable()
export class UsersService {
  private users: User[] = [];

  private nextId = 1;

  findAll(): User[] {
    return this.users;
  }

  findOne(id: number): User {
    const user = this.users.find((item) => item.id === id);

    if (!user) {
      throw new NotFoundException('User not found');
    }

    return user;
  }

  create(dto: CreateUserDto): User {
    const user: User = {
      id: this.nextId++,
      name: dto.name,
      email: dto.email,
    };

    this.users.push(user);

    return user;
  }

  update(id: number, dto: Partial<CreateUserDto>): User {
    const user = this.findOne(id);

    Object.assign(user, dto);

    return user;
  }

  remove(id: number): void {
    this.findOne(id);

    this.users = this.users.filter((user) => user.id !== id);
  }
}
```

This service uses in-memory storage to demonstrate feature organization. Its data will not persist across application restarts. A production implementation should use a suitable persistence mechanism.

**Create the controller**

`users.controller.ts`:

```typescript
import {
  Body,
  Controller,
  Delete,
  Get,
  Param,
  ParseIntPipe,
  Patch,
  Post,
} from '@nestjs/common';

import { UsersService } from './users.service';
import { CreateUserDto } from './dto/create-user.dto';

@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.findOne(id);
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  @Patch(':id')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body() dto: Partial<CreateUserDto>,
  ) {
    return this.usersService.update(id, dto);
  }

  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    this.usersService.remove(id);

    return {
      message: 'User deleted successfully',
    };
  }
}
```

**Register the feature components**

`users.module.ts`:

```typescript
import { Module } from '@nestjs/common';

import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}
```

**Import the feature into the root module**

`app.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { UsersModule } from './users/users.module';

@Module({
  imports: [UsersModule],
})
export class AppModule {}
```

The users feature is now part of the application.

# 🗁 Creating Multiple Feature Modules

A larger application can contain multiple feature modules.

For example:

```text
src/
├── app.module.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   └── users.service.ts
│
├── products/
│   ├── products.module.ts
│   ├── products.controller.ts
│   └── products.service.ts
│
├── orders/
│   ├── orders.module.ts
│   ├── orders.controller.ts
│   └── orders.service.ts
│
└── payments/
    ├── payments.module.ts
    ├── payments.controller.ts
    └── payments.service.ts
```

The root module imports each feature:

```typescript
import { Module } from '@nestjs/common';

import { UsersModule } from './users/users.module';
import { ProductsModule } from './products/products.module';
import { OrdersModule } from './orders/orders.module';
import { PaymentsModule } from './payments/payments.module';

@Module({
  imports: [
    UsersModule,
    ProductsModule,
    OrdersModule,
    PaymentsModule,
  ],
})
export class AppModule {}
```

Each feature remains responsible for its own controllers and providers.

# 🗁 Sharing Providers Between Feature Modules

Sometimes one feature needs functionality provided by another feature.

For example, an orders feature may need to retrieve user information.

You can expose a provider through the owning feature module.

**Users module**

```typescript
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

**Orders module**

```typescript
import { Module } from '@nestjs/common';

import { UsersModule } from '../users/users.module';
import { OrdersController } from './orders.controller';
import { OrdersService } from './orders.service';

@Module({
  imports: [UsersModule],
  controllers: [OrdersController],
  providers: [OrdersService],
})
export class OrdersModule {}
```

**Orders service**

```typescript
import { Injectable } from '@nestjs/common';
import { UsersService } from '../users/users.service';

@Injectable()
export class OrdersService {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  findCustomer(userId: number) {
    return this.usersService.findOne(userId);
  }
}
```

The dependency relationship is:

```text
OrdersModule
     |
     | imports
     ▼
 UsersModule
     |
     | exports
     ▼
 UsersService
```

The orders feature can now use the exported users service.

The important principle is that a feature should expose only the functionality other features need.

# 🗁 Feature Ownership and Module Boundaries

A feature module should own its internal implementation.

For example:

```text
UsersModule
    ├── UsersController
    ├── UsersService
    ├── UserRepository
    └── UserEntity
```

Other features should interact through explicitly exported providers or well-defined interfaces.

Avoid directly depending on another feature's internal repository, private service, or implementation details.

A useful design principle is:

**Depend on the public interface of a feature, not its internal implementation.**

This reduces coupling and makes future changes easier.

# 🗁 Feature Modules vs Shared Modules

Feature modules and shared modules serve different purposes.

**Feature modules**

Represent business capabilities.

Examples:

* `UsersModule`
* `OrdersModule`
* `PaymentsModule`
* `ProductsModule`

**Shared modules**

Provide reusable infrastructure or functionality used by multiple features.

Examples:

* `DatabaseModule`
* `LoggerModule`
* `CacheModule`
* `MailModule`

Example structure:

```text
src/
├── app.module.ts
│
├── common/
│   └── common.module.ts
│
├── database/
│   └── database.module.ts
│
├── users/
│   └── users.module.ts
│
└── orders/
    └── orders.module.ts
```

Do not move domain-specific business logic into shared modules merely because multiple features might eventually use it.

Keep business ownership clear.

# 🗁 Organizing Large Feature Modules

A feature can become large enough to require internal organization.

For example, an authentication feature may contain several responsibilities:

```text
auth/
├── auth.module.ts
│
├── controllers/
│   ├── auth.controller.ts
│   └── sessions.controller.ts
│
├── services/
│   ├── auth.service.ts
│   └── token.service.ts
│
├── strategies/
│   └── jwt.strategy.ts
│
├── guards/
│   └── jwt-auth.guard.ts
│
├── dto/
│   ├── login.dto.ts
│   └── register.dto.ts
│
└── interfaces/
    └── authenticated-user.interface.ts
```

This organization keeps related authentication components together.

For very large features, you may introduce additional NestJS modules when the internal responsibilities have meaningful boundaries.

For example:

```text
auth/
├── auth.module.ts
├── authentication/
│   └── authentication.module.ts
└── sessions/
    └── sessions.module.ts
```

Do not create nested modules merely to match directory names. Introduce them when they provide useful dependency boundaries.

# 🗁 Feature Modules and Database Access

Feature modules commonly interact with databases.

There are several possible approaches.

**Feature-owned repositories**

Each feature defines its own data-access components.

```text
users/
├── users.module.ts
├── users.service.ts
├── users.repository.ts
└── entities/
    └── user.entity.ts
```

This keeps persistence operations close to their business domain.

**Shared database infrastructure**

A shared database module can provide database connections and reusable infrastructure.

```text
database/
├── database.module.ts
└── database.service.ts
```

Feature modules import the database module when they need its exported providers.

The database connection and the feature-specific persistence logic should not be confused.

A shared database connection does not mean every feature should directly manipulate every other feature's data.

# 🗁 Feature Modules and Application Growth

Feature-first architecture allows an application to grow gradually.

A small application might begin with:

```text
src/
├── app.module.ts
└── users/
```

As new capabilities are introduced:

```text
src/
├── app.module.ts
├── users/
├── auth/
└── products/
```

Later:

```text
src/
├── app.module.ts
├── auth/
├── users/
├── products/
├── orders/
├── payments/
├── notifications/
├── database/
└── common/
```

The architecture evolves as real application requirements emerge.

Avoid introducing unnecessary abstraction layers before the application needs them.

# 🗁 Testing Feature Modules

Feature modules can be tested independently using NestJS testing utilities.

Example:

```typescript
import { Test, TestingModule } from '@nestjs/testing';

import { UsersModule } from './users.module';
import { UsersService } from './users.service';

describe('UsersModule', () => {
  let module: TestingModule;

  beforeEach(async () => {
    module = await Test.createTestingModule({
      imports: [UsersModule],
    }).compile();
  });

  it('should provide UsersService', () => {
    const service = module.get(UsersService);

    expect(service).toBeDefined();
  });

  afterEach(async () => {
    await module.close();
  });
});
```

You can also test the feature service independently by providing its dependencies directly.

For features that depend on external services, replace those dependencies with test doubles.

# 🗁 Practical Example: E-Commerce Feature Architecture

Consider a backend with the following capabilities:

* Authentication.
* User management.
* Product catalog.
* Order processing.
* Payment processing.
* Notifications.

A possible architecture:

```text
src/
│
├── app.module.ts
│
├── auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   └── auth.service.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   └── users.service.ts
│
├── products/
│   ├── products.module.ts
│   ├── products.controller.ts
│   └── products.service.ts
│
├── orders/
│   ├── orders.module.ts
│   ├── orders.controller.ts
│   └── orders.service.ts
│
├── payments/
│   ├── payments.module.ts
│   ├── payments.controller.ts
│   └── payments.service.ts
│
├── notifications/
│   ├── notifications.module.ts
│   ├── notifications.service.ts
│   └── notifications.gateway.ts
│
├── database/
│   └── database.module.ts
│
└── common/
    ├── guards/
    ├── filters/
    └── interceptors/
```

The root module:

```typescript
import { Module } from '@nestjs/common';

import { AuthModule } from './auth/auth.module';
import { UsersModule } from './users/users.module';
import { ProductsModule } from './products/products.module';
import { OrdersModule } from './orders/orders.module';
import { PaymentsModule } from './payments/payments.module';
import { NotificationsModule } from './notifications/notifications.module';
import { DatabaseModule } from './database/database.module';

@Module({
  imports: [
    DatabaseModule,
    AuthModule,
    UsersModule,
    ProductsModule,
    OrdersModule,
    PaymentsModule,
    NotificationsModule,
  ],
})
export class AppModule {}
```

Each feature owns its functionality, while shared infrastructure supports the application.

A possible dependency relationship:

```text
                    AppModule
                        |
       ┌────────────────┼────────────────┐
       |                |                |
    AuthModule      UsersModule     ProductsModule
       |                |                |
       └────────────────┼────────────────┘
                        |
                   OrdersModule
                        |
                   PaymentsModule

              Shared Infrastructure
                        |
                   DatabaseModule
```

This is a conceptual architecture. Actual module dependencies should follow the direction of required functionality rather than forcing every feature into a single dependency chain.

# 🗁 Best Practices

* Organize application code around business features.
* Give each feature module a clear responsibility.
* Keep feature-specific controllers and providers together.
* Expose only the providers other modules need.
* Import modules explicitly when consuming their exported providers.
* Avoid accessing another feature's internal implementation.
* Use shared modules for reusable infrastructure.
* Keep domain-specific logic inside its owning feature.
* Introduce nested modules only when they establish meaningful boundaries.
* Keep the root module focused on composition.
* Test feature modules and their providers independently.
* Avoid unnecessary circular dependencies.
* Refactor features when their responsibilities become too large.
* Do not overengineer small applications.

# 🗁 Common Mistakes

**Putting all application logic in one module**

This creates a tightly coupled application that becomes difficult to maintain.

**Creating modules without clear responsibilities**

A module should represent a meaningful feature or architectural boundary.

**Sharing every provider**

Exporting too many providers exposes internal implementation details.

**Duplicating business logic between features**

Shared behavior should have a clear owner or an intentional reusable abstraction.

**Making every feature depend on every other feature**

Excessive dependencies create a fragile module graph.

**Mixing shared infrastructure with business logic**

Database connections and logging infrastructure have different responsibilities from user, order, and payment operations.

**Creating too many nested modules**

Excessive module nesting makes navigation and dependency management unnecessarily complicated.

# 🗁 Key Takeaways

* Feature modules organize NestJS applications around business capabilities.
* A feature module groups related controllers, providers, and dependencies.
* NestJS CLI can generate modules, controllers, and services.
* Feature modules improve maintainability and separation of concerns.
* Modules can export providers for other modules to consume.
* Shared modules provide reusable infrastructure.
* Feature ownership helps protect internal implementation details.
* Large features can be divided into smaller modules when appropriate.
* Feature-first architecture supports gradual application growth.
* A good module structure should make dependencies and responsibilities clear.

# 🗁 Practice Exercises

* Generate a `UsersModule` using NestJS CLI.
* Generate its controller and service.
* Create a `ProductsModule`.
* Create an `OrdersModule`.
* Add appropriate controllers and services to each feature.
* Create DTOs for user and product creation.
* Export `UsersService` from `UsersModule`.
* Import `UsersModule` into `OrdersModule`.
* Inject `UsersService` into `OrdersService`.
* Create a shared `DatabaseModule`.
* Draw the module dependency graph for your application.
* Organize a large authentication feature into meaningful directories.
* Write a unit test for a feature service.
* Identify unnecessary dependencies between features and redesign them.

The objective is to design NestJS applications in which each feature has clear ownership, explicit dependencies, and a maintainable internal structure.
