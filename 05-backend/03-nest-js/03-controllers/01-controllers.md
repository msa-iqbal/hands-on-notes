# NestJS Controllers

Controllers are one of the fundamental building blocks of a NestJS application.

They are responsible for handling incoming requests and returning responses to clients.

When a client sends an HTTP request, a controller determines which handler should process it based on the configured route and HTTP method.

Controllers usually delegate business operations to providers or services instead of implementing business logic directly.

For example, in an e-commerce application:

* `UsersController` handles user-related HTTP requests.
* `ProductsController` handles product-related HTTP requests.
* `OrdersController` handles order-related HTTP requests.
* `AuthController` handles authentication-related HTTP requests.

A well-designed controller acts as the entry point between the HTTP layer and the application's business logic.

# 🗁 What Is a Controller?

A controller is a TypeScript class decorated with `@Controller()`.

Example:

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return [
      {
        id: 1,
        name: 'John',
      },
      {
        id: 2,
        name: 'Jane',
      },
    ];
  }
}
```

In this example:

* `@Controller('users')` defines the controller's route prefix.
* `@Get()` defines a handler for HTTP GET requests.
* `findAll()` handles requests matching the configured route.
* The returned array becomes the HTTP response body.

The controller handles requests sent to:

```text
GET /users
```

NestJS uses decorators to connect classes and methods to its HTTP routing system.

# 🗁 Understanding the `@Controller()` Decorator

The `@Controller()` decorator identifies a class as a controller.

It can also accept a route prefix.

Example:

```typescript
@Controller()
export class AppController {}
```

A controller without a prefix can define routes directly from its method decorators.

Example:

```typescript
@Controller('users')
export class UsersController {}
```

The `users` prefix becomes part of every route defined inside the controller.

For example:

```typescript
@Controller('users')
export class UsersController {
  @Get()
  findAll() {}

  @Get('profile')
  getProfile() {}
}
```

The resulting routes are:

| HTTP Method | Route |
| --- | --- |
| GET | `/users` |
| GET | `/users/profile` |

A controller prefix helps organize related endpoints.

# 🗁 Creating a Controller with NestJS CLI

NestJS CLI can generate controllers automatically.

Run:

```bash
nest generate controller users
```

Short form:

```bash
nest g controller users
```

The CLI generates a controller file and normally registers it in the corresponding module.

Example generated file:

`users/users.controller.ts`

```typescript
import { Controller } from '@nestjs/common';

@Controller('users')
export class UsersController {}
```

The exact generated structure depends on the project configuration and CLI options.

You can also generate a controller inside a specific directory:

```bash
nest g controller users/controllers/users
```

For larger applications, organizing controllers inside feature-specific directories can improve maintainability.

# 🗁 Registering Controllers in a Module

Creating a controller class is not enough.

NestJS must know about the controller through a module's `controllers` metadata.

Example:

`users/users.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';

@Module({
  controllers: [UsersController],
})
export class UsersModule {}
```

The `controllers` property registers the controller with the module.

The module must also be imported into the application module graph.

Example:

`app.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { UsersModule } from './users/users.module';

@Module({
  imports: [UsersModule],
})
export class AppModule {}
```

The relationship is:

```text
AppModule
    |
    └── UsersModule
            |
            └── UsersController
                    |
                    ├── GET /users
                    ├── POST /users
                    ├── GET /users/:id
                    ├── PATCH /users/:id
                    └── DELETE /users/:id
```

The application module graph determines which controllers are available to the application.

# 🗁 Controller and Service Separation

Controllers should generally handle HTTP concerns, while services should handle business logic.

Consider a users feature.

The controller receives requests and delegates operations:

`users/users.controller.ts`

```typescript
import { Controller, Get } from '@nestjs/common';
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
}
```

The service contains the application logic:

`users/users.service.ts`

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  private readonly users = [
    {
      id: 1,
      name: 'John',
    },
    {
      id: 2,
      name: 'Jane',
    },
  ];

  findAll() {
    return this.users;
  }
}
```

Register both in the module:

`users/users.module.ts`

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

Now the request flow looks like this:

```text
HTTP Request
     |
     v
UsersController
     |
     v
UsersService
     |
     v
Business Logic
     |
     v
HTTP Response
```

This separation provides several benefits:

* Controllers remain focused on HTTP responsibilities.
* Business logic can be reused by other providers.
* Services can be tested independently.
* Controllers become easier to maintain.
* Application architecture becomes more modular.

# 🗁 Understanding HTTP Method Decorators

NestJS provides decorators for common HTTP methods.

Each decorator maps a controller method to an HTTP request method.

| Decorator | HTTP Method | Typical Purpose |
| --- | --- | --- |
| `@Get()` | GET | Retrieve resources |
| `@Post()` | POST | Create resources or trigger operations |
| `@Put()` | PUT | Replace a resource |
| `@Patch()` | PATCH | Partially update a resource |
| `@Delete()` | DELETE | Delete a resource |
| `@Options()` | OPTIONS | Describe communication options |
| `@Head()` | HEAD | Retrieve response headers |
| `@All()` | All supported methods | Handle multiple HTTP methods |

Example:

```typescript
import {
  Controller,
  Delete,
  Get,
  Patch,
  Post,
  Put,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return 'Retrieve all users';
  }

  @Post()
  create() {
    return 'Create a user';
  }

  @Put(':id')
  replace() {
    return 'Replace a user';
  }

  @Patch(':id')
  update() {
    return 'Update a user';
  }

  @Delete(':id')
  remove() {
    return 'Delete a user';
  }
}
```

The decorators define the HTTP methods and route patterns.

Their corresponding request handling details will be explored in the routing and request-parameter documents.

# 🗁 Understanding Controller Route Prefixes

A controller prefix groups related endpoints.

Example:

```typescript
@Controller('products')
export class ProductsController {
  @Get()
  findAll() {}

  @Post()
  create() {}

  @Get('featured')
  findFeatured() {}
}
```

The resulting routes are:

```text
GET  /products
POST /products
GET  /products/featured
```

The prefix is combined with the path specified by each route decorator.

You can also use nested route paths:

```typescript
@Controller('admin/users')
export class AdminUsersController {
  @Get()
  findAll() {}
}
```

Result:

```text
GET /admin/users
```

Route prefixes help organize endpoints around application resources.

# 🗁 Returning Data from Controllers

A controller handler can return different types of values.

NestJS automatically handles many common response types.

**Returning an object**

```typescript
@Get()
findAll() {
  return {
    message: 'Users retrieved successfully',
    data: [],
  };
}
```

**Returning an array**

```typescript
@Get()
findAll() {
  return [
    { id: 1, name: 'John' },
    { id: 2, name: 'Jane' },
  ];
}
```

**Returning a string**

```typescript
@Get('health')
healthCheck() {
  return 'Application is running';
}
```

**Returning a Promise**

```typescript
@Get()
async findAll() {
  return await this.usersService.findAll();
}
```

**Returning an Observable**

```typescript
import { Observable, of } from 'rxjs';

@Get('status')
getStatus(): Observable<string> {
  return of('Application is running');
}
```

NestJS supports asynchronous return values, including Promises and Observables.

For typical REST APIs, controllers commonly return objects or arrays that NestJS serializes into JSON responses.

# 🗁 Asynchronous Controller Handlers

Controllers frequently call services that perform asynchronous operations.

Examples include:

* Database queries.
* External API requests.
* File operations.
* Message broker interactions.
* Cache operations.

Use `async` and `await` when working with Promise-based services.

Example:

```typescript
import { Controller, Get } from '@nestjs/common';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Get()
  async findAll() {
    const users = await this.usersService.findAll();

    return {
      data: users,
    };
  }
}
```

The returned Promise is handled by NestJS.

You do not need to manually call `res.json()` when using NestJS's standard response handling.

# 🗁 Understanding Controller Scope

Controllers are registered inside modules.

A controller belongs to the module in which it is registered.

Example:

```typescript
@Module({
  controllers: [
    UsersController,
    AdminController,
  ],
})
export class UsersModule {}
```

Both controllers belong to `UsersModule`.

Controllers can inject providers available within their module's dependency injection context.

Example:

```typescript
@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
    private readonly loggerService: LoggerService,
  ) {}
}
```

For this injection to work, the required providers must be available through the module's provider registration, imports, or global modules.

Controllers themselves should generally not be used as providers for unrelated application services. Their primary responsibility is request handling.

# 🗁 Controller-Level Metadata

NestJS decorators can attach metadata to controller classes and methods.

For example, `@UseGuards()` can apply guards to a controller.

```typescript
import { Controller, Get, UseGuards } from '@nestjs/common';
import { AuthGuard } from './auth.guard';

@Controller('admin')
@UseGuards(AuthGuard)
export class AdminController {
  @Get('dashboard')
  getDashboard() {
    return {
      message: 'Admin dashboard',
    };
  }
}
```

The guard applies to the controller's route handlers.

You can also apply decorators to individual methods:

```typescript
@Controller('users')
export class UsersController {
  @Get()
  findAll() {}

  @Get('profile')
  @UseGuards(AuthGuard)
  getProfile() {}
}
```

Here, the guard applies only to the `getProfile()` route handler.

Guards, interceptors, pipes, and exception filters will be covered in their respective sections.

# 🗁 Understanding the Controller Execution Flow

A typical NestJS HTTP request passes through several processing stages.

A simplified request lifecycle is:

```text
Incoming HTTP Request
        |
        v
Middleware
        |
        v
Guards
        |
        v
Interceptors (before handler)
        |
        v
Pipes
        |
        v
Controller Handler
        |
        v
Service / Business Logic
        |
        v
Interceptors (after handler)
        |
        v
HTTP Response
```

Exception filters handle uncaught exceptions according to their scope and the NestJS exception-handling lifecycle.

This diagram represents the main request-processing stages, not every internal detail of the framework.

The controller is the point where the matched route handler executes.

# 🗁 Organizing Multiple Controllers

A feature module can contain multiple controllers.

For example:

```text
users/
├── users.module.ts
├── controllers/
│   ├── users.controller.ts
│   └── admin-users.controller.ts
├── services/
│   └── users.service.ts
└── dto/
    └── create-user.dto.ts
```

Register both controllers:

```typescript
@Module({
  controllers: [
    UsersController,
    AdminUsersController,
  ],
  providers: [UsersService],
})
export class UsersModule {}
```

This organization can be useful when a feature exposes different groups of endpoints.

For smaller applications, keeping the controller directly inside the feature directory is also perfectly reasonable.

Choose a structure that makes the codebase easy to navigate without introducing unnecessary folders.

# 🗁 Controller Naming Conventions

Consistent naming makes NestJS projects easier to maintain.

Common conventions include:

| Element | Naming Example |
| --- | --- |
| Controller class | `UsersController` |
| Controller file | `users.controller.ts` |
| Feature controller | `products.controller.ts` |
| Admin controller | `admin-users.controller.ts` |
| Controller method | `findAll()` |
| Creation handler | `create()` |
| Update handler | `update()` |
| Deletion handler | `remove()` |

Use names that communicate the responsibility of each controller and handler.

# 🗁 Best Practices

* Keep controllers focused on HTTP request handling.
* Delegate business logic to services.
* Use meaningful controller route prefixes.
* Group related endpoints in feature-specific controllers.
* Register controllers through their owning modules.
* Use appropriate HTTP method decorators.
* Prefer DTOs for structured request data.
* Keep response structures consistent.
* Use asynchronous handlers for Promise-based operations.
* Avoid direct database access inside controllers when using a service-based architecture.
* Avoid putting complex business logic inside route handlers.
* Apply guards, pipes, and interceptors at the appropriate scope.
* Keep controllers small and easy to test.

# 🗁 Common Mistakes

**Forgetting to register a controller**

A controller class that is not registered in a module will not become an active application controller.

**Forgetting to import the feature module**

The feature module must be part of the application's module graph.

**Putting business logic inside controllers**

Complex business operations should generally live in providers or services.

**Forgetting to register required providers**

A controller cannot inject a service that is unavailable in its module's dependency injection context.

**Using inconsistent route prefixes**

Inconsistent route organization makes APIs harder to understand and maintain.

**Creating one controller for the entire application**

Large applications should organize controllers around features and responsibilities.

**Manually handling every HTTP response**

NestJS already provides standard response serialization. Use the framework's normal return-value handling unless you specifically need lower-level response control.

# 🗁 Key Takeaways

* Controllers handle incoming HTTP requests and return responses.
* A controller is a TypeScript class decorated with `@Controller()`.
* Controller prefixes organize related routes.
* HTTP method decorators map methods to request methods.
* Controllers must be registered through a module.
* Controllers commonly inject services through constructor-based dependency injection.
* Services should contain reusable business logic.
* NestJS supports synchronous, asynchronous, Promise, and Observable return values.
* Guards, pipes, interceptors, and exception filters participate in request processing.
* Well-designed controllers keep the HTTP layer separate from business logic.

# 🗁 Practice Exercises

* Generate a `UsersController` using the NestJS CLI.
* Register it in `UsersModule`.
* Create a `GET /users` endpoint.
* Create a `POST /users` endpoint.
* Create a `ProductsController` with a `products` route prefix.
* Register multiple controllers in one feature module.
* Create a `UsersService` and inject it into `UsersController`.
* Move hardcoded controller data into the service.
* Create an asynchronous controller handler.
* Return an object and an array from separate endpoints.
* Create an admin controller with a separate route prefix.
* Apply a guard to an entire controller.
* Apply a guard to only one route handler.
* Inspect the generated controller and module files produced by NestJS CLI.

The objective is to understand how NestJS controllers connect HTTP requests to application services while keeping the request-handling layer organized and maintainable.
