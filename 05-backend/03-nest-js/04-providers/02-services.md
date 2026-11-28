# NestJS Services

Services are one of the most commonly used provider types in NestJS applications.

A service is responsible for implementing application logic that should remain separate from HTTP request handling.

For example, in a user management application:

```text
Client
  |
  v
UsersController
  |
  v
UsersService
  |
  v
UsersRepository
  |
  v
Database
```

Each component has a distinct responsibility:

* Controller handles HTTP requests and responses.
* Service implements application and business logic.
* Repository handles data-access operations.
* Database stores application data.

This separation makes backend applications easier to maintain, test, extend, and reuse.

# 🗁 What Is a Service?

A service is a class that contains reusable application logic.

In NestJS, services are commonly implemented as injectable providers using the `@Injectable()` decorator.

Example:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  findAll() {
    return [
      {
        id: 1,
        name: 'John',
      },
      {
        id: 2,
        name: 'Alice',
      },
    ];
  }

  findOne(id: number) {
    return {
      id,
      name: 'John',
    };
  }
}
```

This service provides methods for retrieving user data.

It does not handle HTTP routing, request parsing, or response formatting.

Those responsibilities belong to the controller.

# 🗁 Creating a Service Using NestJS CLI

NestJS CLI can generate a service automatically.

Command:

```bash
nest generate service users
```

Short form:

```bash
nest g s users
```

The command generates files similar to:

```text
src/
└── users/
    ├── users.service.ts
    └── users.service.spec.ts
```

The generated service looks similar to:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {}
```

The CLI may also update an existing module or generate related files depending on the command options and project structure.

# 🗁 Understanding the `@Injectable()` Decorator

The `@Injectable()` decorator marks a class as a provider that can participate in NestJS dependency injection.

Example:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class ProductsService {
  findAll() {
    return [];
  }
}
```

Register the service in a module:

```typescript
import { Module } from '@nestjs/common';

import { ProductsService } from './products.service';

@Module({
  providers: [ProductsService],
})
export class ProductsModule {}
```

Once registered, other providers and controllers in the module can inject it.

# 🗁 Connecting a Controller to a Service

Controllers should delegate application logic to services rather than implementing all operations themselves.

Example service:

`users/users.service.ts`

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  private readonly users = [
    {
      id: 1,
      name: 'John',
      email: 'john@example.com',
    },
    {
      id: 2,
      name: 'Alice',
      email: 'alice@example.com',
    },
  ];

  findAll() {
    return this.users;
  }

  findOne(id: number) {
    return this.users.find((user) => user.id === id);
  }
}
```

Controller:

`users/users.controller.ts`

```typescript
import {
  Controller,
  Get,
  NotFoundException,
  Param,
  ParseIntPipe,
} from '@nestjs/common';

import { UsersService } from './users.service';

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
  findOne(
    @Param('id', ParseIntPipe) id: number,
  ) {
    const user = this.usersService.findOne(id);

    if (!user) {
      throw new NotFoundException('User not found');
    }

    return user;
  }
}
```

The controller receives the request and delegates the operation to `UsersService`.

This keeps the controller focused on HTTP concerns.

# 🗁 Understanding Constructor Injection

NestJS uses constructor injection to provide dependencies to services and controllers.

Example:

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  findOrdersByUser(userId: number) {
    const user = this.usersService.findOne(userId);

    return {
      user,
      orders: [],
    };
  }
}
```

Here, `OrdersService` depends on `UsersService`.

The `private readonly` declaration creates and initializes a class property from the constructor parameter.

Equivalent traditional TypeScript:

```typescript
@Injectable()
export class OrdersService {
  private readonly usersService: UsersService;

  constructor(usersService: UsersService) {
    this.usersService = usersService;
  }
}
```

NestJS resolves the dependency through its dependency injection container.

The required provider must be registered and visible in the module context.

# 🗁 Understanding Service Responsibilities

A service should contain application logic related to its domain.

For example, a user service might handle:

* Creating users.
* Retrieving users.
* Updating user information.
* Deleting users.
* Checking whether an email is already registered.
* Applying business rules.
* Coordinating repository operations.
* Triggering related application services.

Example:

```typescript
@Injectable()
export class UsersService {
  async createUser(data: CreateUserDto) {
    const existingUser = await this.findByEmail(data.email);

    if (existingUser) {
      throw new ConflictException('Email already exists');
    }

    return this.usersRepository.create(data);
  }
}
```

The example assumes that the required repository and methods are implemented and injected.

A service should not become a place for unrelated functionality. Keep responsibilities cohesive and divide complex workflows into appropriate providers.

# 🗁 Implementing CRUD Operations in a Service

CRUD stands for:

* Create.
* Read.
* Update.
* Delete.

These operations are common in backend applications.

Consider an in-memory example:

`users/users.service.ts`

```typescript
import {
  Injectable,
  NotFoundException,
} from '@nestjs/common';

import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable()
export class UsersService {
  private users: User[] = [];
  private nextId = 1;

  create(createUserDto: CreateUserDto) {
    const user: User = {
      id: this.nextId++,
      ...createUserDto,
    };

    this.users.push(user);

    return user;
  }

  findAll() {
    return this.users;
  }

  findOne(id: number) {
    const user = this.users.find(
      (item) => item.id === id,
    );

    if (!user) {
      throw new NotFoundException('User not found');
    }

    return user;
  }

  update(id: number, updateUserDto: UpdateUserDto) {
    const user = this.findOne(id);

    Object.assign(user, updateUserDto);

    return user;
  }

  remove(id: number) {
    const index = this.users.findIndex(
      (user) => user.id === id,
    );

    if (index === -1) {
      throw new NotFoundException('User not found');
    }

    const [deletedUser] = this.users.splice(index, 1);

    return deletedUser;
  }
}
```

This example demonstrates the responsibilities of a CRUD service.

It uses an in-memory array, so data disappears when the application restarts. Production applications normally use a database-backed repository.

The DTOs should also be defined and validated before their data is used.

# 🗁 Creating DTOs for Service Methods

DTOs describe the data passed into application operations.

Example:

`dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsEmail()
  email: string;
}
```

Update DTO:

`dto/update-user.dto.ts`

```typescript
import {
  IsEmail,
  IsOptional,
  IsString,
  MinLength,
} from 'class-validator';

export class UpdateUserDto {
  @IsOptional()
  @IsString()
  @MinLength(2)
  name?: string;

  @IsOptional()
  @IsEmail()
  email?: string;
}
```

Use them in service methods:

```typescript
create(createUserDto: CreateUserDto) {
  // Create a user.
}

update(id: number, updateUserDto: UpdateUserDto) {
  // Update a user.
}
```

DTOs improve type safety and communicate the expected input structure.

Runtime validation must be configured separately, for example through NestJS `ValidationPipe`.

# 🗁 Asynchronous Service Methods

Backend services frequently interact with external systems.

Examples include:

* Databases.
* APIs.
* File storage.
* Email providers.
* Message brokers.

These operations are usually asynchronous.

NestJS services can use Promises and `async`/`await`.

Example:

```typescript
@Injectable()
export class UsersService {
  async findAll() {
    const users = await this.usersRepository.findAll();

    return users;
  }
}
```

The controller can return the Promise directly:

```typescript
@Get()
findAll() {
  return this.usersService.findAll();
}
```

NestJS handles the asynchronous result and sends the resolved value as the HTTP response.

You do not need to use `await` in a controller unless you need to perform additional work with the result.

# 🗁 Error Handling in Services

Services often detect application-level errors.

For example:

* A user does not exist.
* An email address is already registered.
* An account is inactive.
* A payment cannot be completed.
* A resource is unavailable.

NestJS provides built-in exceptions that can be thrown from services.

Example:

```typescript
import {
  Injectable,
  NotFoundException,
} from '@nestjs/common';

@Injectable()
export class UsersService {
  findOne(id: number) {
    const user = null;

    if (!user) {
      throw new NotFoundException('User not found');
    }

    return user;
  }
}
```

NestJS's built-in exception handling converts this into an appropriate HTTP response.

Services can throw application exceptions without needing direct access to the controller.

This keeps business logic reusable across HTTP endpoints and other application entry points.

For larger applications, custom exceptions and domain-specific error handling may be more appropriate.

# 🗁 Injecting Multiple Services

A service can depend on multiple providers.

Example:

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly usersService: UsersService,
    private readonly paymentsService: PaymentsService,
    private readonly notificationsService: NotificationsService,
  ) {}

  async createOrder(userId: number, amount: number) {
    const user = await this.usersService.findOne(userId);

    const payment = await this.paymentsService.charge(amount);

    await this.notificationsService.sendOrderConfirmation(user.email);

    return {
      user,
      payment,
    };
  }
}
```

This illustrates service orchestration.

However, a service that depends on too many unrelated providers may have too many responsibilities.

Consider extracting cohesive workflows into dedicated application services when dependencies and responsibilities become difficult to manage.

# 🗁 Understanding Service Reusability

Services can be reused by multiple controllers or other providers.

Example:

```typescript
@Injectable()
export class UsersService {
  findOne(id: number) {
    return {
      id,
      name: 'John',
    };
  }
}
```

An orders controller can use the service through an appropriate module dependency:

```typescript
@Controller('orders')
export class OrdersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Get('user/:id')
  findUser(
    @Param('id', ParseIntPipe) id: number,
  ) {
    return this.usersService.findOne(id);
  }
}
```

For this to work across modules, `UsersService` must be exported by its owning module, and the consuming module must import that module.

This avoids duplicating the same user-related logic in different parts of the application.

# 🗁 Understanding Service and Repository Responsibilities

Services and repositories have different responsibilities.

A service coordinates application behavior.

A repository handles persistence and data-access operations.

Example:

```text
UsersController
      |
      v
UsersService
      |
      v
UsersRepository
      |
      v
Database
```

Repository:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersRepository {
  async findAll() {
    // Database query.
    return [];
  }

  async findById(id: number) {
    // Database query.
    return null;
  }

  async create(data: CreateUserDto) {
    // Database insert.
    return data;
  }
}
```

Service:

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly usersRepository: UsersRepository,
  ) {}

  async findAll() {
    return this.usersRepository.findAll();
  }

  async findOne(id: number) {
    const user = await this.usersRepository.findById(id);

    if (!user) {
      throw new NotFoundException('User not found');
    }

    return user;
  }
}
```

This separation is especially useful in applications with complex data-access requirements.

A repository abstraction is not mandatory for every small application. Choose an architecture that matches the application's complexity.

# 🗁 Testing Services

Services can be tested independently without starting an HTTP server.

NestJS provides a testing utility called `Test`.

Example:

`users/users.service.spec.ts`

```typescript
import { Test, TestingModule } from '@nestjs/testing';

import { UsersService } from './users.service';
import { UsersRepository } from './users.repository';

describe('UsersService', () => {
  let usersService: UsersService;

  const usersRepository = {
    findAll: jest.fn().mockResolvedValue([]),
    findById: jest.fn(),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UsersService,
        {
          provide: UsersRepository,
          useValue: usersRepository,
        },
      ],
    }).compile();

    usersService = module.get<UsersService>(UsersService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  it('should be defined', () => {
    expect(usersService).toBeDefined();
  });

  it('should return all users', async () => {
    const users = await usersService.findAll();

    expect(users).toEqual([]);
    expect(usersRepository.findAll).toHaveBeenCalled();
  });
});
```

The repository is replaced with a mock object.

This allows the test to focus on service behavior without connecting to a real database.

NestJS's testing module resolves dependencies similarly to the application module.

# 🗁 Common Service Design Mistakes

**Putting business logic inside controllers**

Controllers should delegate application operations to services.

**Making services responsible for everything**

A large service with unrelated responsibilities becomes difficult to maintain.

**Directly creating dependencies**

Avoid manually instantiating dependencies inside a service when NestJS dependency injection can manage them.

**Mixing persistence and HTTP concerns**

A service should not need to know about Express response objects or HTTP-specific request handling unless its responsibility explicitly requires that integration.

**Storing request-specific state in singleton services**

Default-scoped services are shared. Avoid storing mutable per-request data in instance properties.

**Returning inconsistent data structures**

Keep service method contracts predictable.

**Skipping error handling**

Define how missing resources and business-rule violations are represented.

**Testing only through HTTP endpoints**

Service-level unit tests can isolate business logic and make failures easier to diagnose.

# 🗁 Best Practices

* Use services for application and business logic.
* Keep controllers focused on HTTP concerns.
* Use constructor injection for dependencies.
* Keep service responsibilities cohesive.
* Use DTOs for structured method inputs.
* Validate untrusted input at the application boundary.
* Use asynchronous methods for I/O operations.
* Throw meaningful exceptions for application failures.
* Extract repositories when data-access complexity justifies them.
* Avoid unnecessary service-to-service dependencies.
* Prefer stateless singleton services.
* Write unit tests with mocked dependencies.
* Keep service methods small and understandable.
* Avoid exposing persistence-specific details unnecessarily.

# 🗁 Key Takeaways

* Services are commonly implemented as injectable NestJS providers.
* `@Injectable()` enables dependency injection.
* Controllers delegate application operations to services.
* Constructor injection allows services to depend on other providers.
* Services can implement CRUD operations and coordinate business workflows.
* DTOs describe structured service inputs.
* Asynchronous service methods work naturally with NestJS controllers.
* Built-in exceptions can be thrown from services.
* Services can be reused across controllers and providers.
* Repositories can separate persistence operations from application logic.
* NestJS testing utilities make service unit testing straightforward.
* Good service design improves maintainability, reuse, and testability.

# 🗁 Practice Exercises

* Generate a `UsersService` using the NestJS CLI.
* Implement `findAll()` and `findOne()` methods.
* Inject `UsersService` into `UsersController`.
* Implement create, update, and delete operations.
* Create DTOs for user creation and updates.
* Add validation decorators to the DTOs.
* Configure a global `ValidationPipe`.
* Create an asynchronous service method.
* Throw `NotFoundException` when a resource does not exist.
* Create an `EmailService` and inject it into `UsersService`.
* Create a separate repository provider.
* Move database-related operations into the repository.
* Write unit tests for `UsersService`.
* Mock repository dependencies using `useValue`.
* Refactor a large service into smaller cohesive providers.

The objective is to understand how NestJS services encapsulate application logic and how they work with controllers, repositories, dependency injection, asynchronous operations, and automated tests.
