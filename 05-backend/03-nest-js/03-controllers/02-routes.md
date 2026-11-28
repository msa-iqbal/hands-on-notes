# NestJS Routes

Routes define how an application responds to incoming HTTP requests.

In NestJS, routes are configured through decorators applied to controller classes and methods.

A route typically consists of:

* An HTTP method, such as `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`.
* A URL path, such as `/users` or `/products/:id`.
* A controller handler that processes the request.

For example:

```typescript
@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return [];
  }

  @Get(':id')
  findOne() {
    return {};
  }

  @Post()
  create() {
    return {};
  }
}
```

This controller defines three routes:

| HTTP Method | URL | Handler |
| --- | --- | --- |
| GET | `/users` | `findAll()` |
| GET | `/users/:id` | `findOne()` |
| POST | `/users` | `create()` |

Understanding route definitions is essential when designing REST APIs and organizing NestJS controllers.

# 🗁 Understanding Route Decorators

NestJS uses method decorators to associate controller methods with HTTP routes.

Common decorators include:

| Decorator | HTTP Method |
| --- | --- |
| `@Get()` | GET |
| `@Post()` | POST |
| `@Put()` | PUT |
| `@Patch()` | PATCH |
| `@Delete()` | DELETE |
| `@Options()` | OPTIONS |
| `@Head()` | HEAD |
| `@All()` | Multiple HTTP methods |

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

@Controller('products')
export class ProductsController {
  @Get()
  findAll() {
    return 'Get all products';
  }

  @Post()
  create() {
    return 'Create a product';
  }

  @Put(':id')
  replace() {
    return 'Replace a product';
  }

  @Patch(':id')
  update() {
    return 'Update a product';
  }

  @Delete(':id')
  remove() {
    return 'Delete a product';
  }
}
```

Each decorator defines the HTTP method and optionally accepts a route path.

# 🗁 Controller Prefix and Route Path

A route's final path is created by combining the controller prefix with the method-level route path.

Example:

```typescript
@Controller('users')
export class UsersController {
  @Get()
  findAll() {}

  @Get('profile')
  getProfile() {}

  @Get('settings')
  getSettings() {}
}
```

The resulting routes are:

```text
GET /users
GET /users/profile
GET /users/settings
```

The controller prefix is shared by every route inside the controller.

This makes it easier to organize related endpoints.

# 🗁 Defining Route Paths

A method decorator can accept a path string.

Example:

```typescript
@Controller('products')
export class ProductsController {
  @Get()
  findAll() {}

  @Get('featured')
  findFeatured() {}

  @Get('categories')
  findCategories() {}
}
```

Result:

```text
GET /products
GET /products/featured
GET /products/categories
```

You can also define nested paths:

```typescript
@Controller('admin')
export class AdminController {
  @Get('users')
  findUsers() {}

  @Get('users/active')
  findActiveUsers() {}
}
```

Result:

```text
GET /admin/users
GET /admin/users/active
```

Use route paths that communicate the resource or operation being accessed.

# 🗁 Route Parameters

Route parameters represent dynamic values inside a URL.

For example:

```text
GET /users/10
GET /users/25
GET /users/100
```

Instead of creating a separate route for every user ID, define a dynamic route:

```typescript
@Controller('users')
export class UsersController {
  @Get(':id')
  findOne() {
    return {};
  }
}
```

The `:id` segment represents a route parameter.

The parameter can be accessed using the `@Param()` decorator:

```typescript
import { Controller, Get, Param } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(@Param('id') id: string) {
    return {
      id,
    };
  }
}
```

A request to:

```text
GET /users/25
```

Produces a response similar to:

```json
{
  "id": "25"
}
```

Route parameters are received as strings by default.

For numeric conversion and validation, use appropriate pipes such as `ParseIntPipe`.

Route parameters will be covered in detail in the dedicated parameters document.

# 🗁 Multiple Route Parameters

A route can contain multiple dynamic segments.

Example:

```typescript
@Controller('users')
export class UsersController {
  @Get(':userId/orders/:orderId')
  findUserOrder(
    @Param('userId') userId: string,
    @Param('orderId') orderId: string,
  ) {
    return {
      userId,
      orderId,
    };
  }
}
```

Request:

```text
GET /users/15/orders/90
```

Response:

```json
{
  "userId": "15",
  "orderId": "90"
}
```

This pattern is useful for representing relationships between resources.

# 🗁 Query Parameters in Routes

Query parameters are values passed after the `?` character in a URL.

Example:

```text
GET /products?page=2&limit=10
```

The route itself can remain:

```typescript
@Get()
findAll() {
  return [];
}
```

Use `@Query()` to access the query values:

```typescript
import { Controller, Get, Query } from '@nestjs/common';

@Controller('products')
export class ProductsController {
  @Get()
  findAll(
    @Query('page') page: string,
    @Query('limit') limit: string,
  ) {
    return {
      page,
      limit,
    };
  }
}
```

Query parameters are useful for:

* Pagination.
* Filtering.
* Sorting.
* Searching.
* Selecting optional response fields.

They will be explored in the dedicated parameters document.

# 🗁 HTTP Methods and Resource Operations

REST APIs commonly use HTTP methods to express the intended operation.

Consider a users resource:

| HTTP Method | Route | Typical Operation |
| --- | --- | --- |
| GET | `/users` | Retrieve users |
| GET | `/users/:id` | Retrieve one user |
| POST | `/users` | Create a user |
| PUT | `/users/:id` | Replace a user |
| PATCH | `/users/:id` | Partially update a user |
| DELETE | `/users/:id` | Delete a user |

A complete controller might look like this:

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
    return [];
  }

  @Get(':id')
  findOne() {
    return {};
  }

  @Post()
  create() {
    return {};
  }

  @Put(':id')
  replace() {
    return {};
  }

  @Patch(':id')
  update() {
    return {};
  }

  @Delete(':id')
  remove() {
    return {};
  }
}
```

Choose HTTP methods according to the semantics of the operation, not merely the name of the controller method.

# 🗁 Route Ordering and Specificity

When designing routes, pay attention to overlapping route patterns.

Consider:

```typescript
@Controller('users')
export class UsersController {
  @Get(':id')
  findOne() {}

  @Get('profile')
  getProfile() {}
}
```

The route `GET /users/profile` is intended to match the static `profile` path, not treat `profile` as a user ID.

For predictable routing, declare specific static routes before broad parameterized routes when their patterns could overlap.

Example:

```typescript
@Controller('users')
export class UsersController {
  @Get('profile')
  getProfile() {}

  @Get('active')
  getActiveUsers() {}

  @Get(':id')
  findOne() {}
}
```

This makes route definitions easier to read and avoids ambiguous designs.

The exact matching behavior also depends on the underlying HTTP adapter and route configuration.

# 🗁 Wildcard Routes

NestJS supports wildcard route patterns.

A wildcard can match multiple path segments.

Example:

```typescript
@Controller('files')
export class FilesController {
  @Get('*path')
  getFilePath() {
    return {
      message: 'Wildcard route matched',
    };
  }
}
```

A wildcard route can be useful for catch-all endpoints or custom path handling.

Wildcard syntax and matching behavior can vary with the underlying router and adapter version. Consult the routing documentation for the exact syntax supported by your installed NestJS and adapter versions.

Avoid using broad wildcard routes when specific resource routes provide a clearer API design.

# 🗁 Route Versioning

Large applications sometimes need multiple versions of an API.

For example:

```text
/api/v1/users
/api/v2/users
```

NestJS supports several versioning strategies.

Common approaches include:

* URI versioning.
* Header versioning.
* Media type versioning.
* Custom versioning.

Example using URI versioning:

```typescript
import {
  Controller,
  Get,
  Version,
  VERSION_NEUTRAL,
} from '@nestjs/common';

@Controller({
  path: 'users',
  version: '1',
})
export class UsersV1Controller {
  @Get()
  findAll() {
    return {
      version: 'v1',
    };
  }
}
```

Enable URI versioning in the application bootstrap:

```typescript
import { NestFactory } from '@nestjs/core';
import { VersioningType } from '@nestjs/common';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.enableVersioning({
    type: VersioningType.URI,
  });

  await app.listen(3000);
}

bootstrap();
```

The route becomes:

```text
GET /v1/users
```

For an API prefix such as `/api`, configure a global prefix:

```typescript
app.setGlobalPrefix('api');
```

The resulting route becomes:

```text
GET /api/v1/users
```

Versioning allows an API to evolve while supporting existing clients.

# 🗁 Global Route Prefix

NestJS allows you to configure a global prefix for all application routes.

Example:

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api');

  await app.listen(3000);
}

bootstrap();
```

If the controller is:

```typescript
@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return [];
  }
}
```

The route becomes:

```text
GET /api/users
```

A global prefix is useful for keeping API endpoints organized under a common path.

You can also exclude selected routes from the global prefix:

```typescript
app.setGlobalPrefix('api', {
  exclude: [
    {
      path: 'health',
      method: RequestMethod.GET,
    },
  ],
});
```

Import `RequestMethod` from `@nestjs/common` when using this configuration.

The health endpoint remains:

```text
GET /health
```

While the users endpoint becomes:

```text
GET /api/users
```

# 🗁 Route-Level Guards

Routes can be protected using guards.

A guard determines whether a request is allowed to proceed to a route handler.

Example:

```typescript
import {
  Controller,
  Get,
  UseGuards,
} from '@nestjs/common';

import { AuthGuard } from './auth.guard';

@Controller('admin')
export class AdminController {
  @Get('dashboard')
  @UseGuards(AuthGuard)
  getDashboard() {
    return {
      message: 'Admin dashboard',
    };
  }
}
```

The guard applies only to the dashboard route.

You can also apply a guard to the entire controller:

```typescript
@Controller('admin')
@UseGuards(AuthGuard)
export class AdminController {
  @Get('dashboard')
  getDashboard() {}

  @Get('users')
  getUsers() {}
}
```

Both routes are protected.

Authentication and authorization guards are covered in the dedicated NestJS guards section.

# 🗁 Route-Level Interceptors

Interceptors can also be applied to individual routes.

They can perform operations such as:

* Logging.
* Response transformation.
* Measuring execution time.
* Caching.
* Handling asynchronous results.

Example:

```typescript
import {
  Controller,
  Get,
  UseInterceptors,
} from '@nestjs/common';

import { LoggingInterceptor } from './logging.interceptor';

@Controller('users')
export class UsersController {
  @Get()
  @UseInterceptors(LoggingInterceptor)
  findAll() {
    return [];
  }
}
```

The interceptor applies to the selected route handler.

Interceptors can also be applied at controller or application scope.

# 🗁 Route-Level Pipes

Pipes can validate or transform incoming route data.

Example:

```typescript
import {
  Controller,
  Get,
  Param,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(
    @Param('id', ParseIntPipe) id: number,
  ) {
    return {
      id,
    };
  }
}
```

Request:

```text
GET /users/25
```

The route parameter is transformed into a number.

If the supplied value cannot be parsed as an integer, `ParseIntPipe` throws a validation-related HTTP exception instead of passing an invalid value to the handler.

Pipes are covered in the dedicated pipes section.

# 🗁 Understanding Route Metadata

NestJS decorators attach metadata to controllers and their methods.

For example:

```typescript
@Controller('products')
export class ProductsController {
  @Get()
  findAll() {}

  @Post()
  create() {}
}
```

NestJS uses this metadata to identify:

* Controller prefixes.
* HTTP methods.
* Route paths.
* Guards.
* Interceptors.
* Pipes.
* Other route-specific configuration.

The framework uses this information during application initialization to construct its routing configuration.

You normally do not need to inspect or manipulate this metadata manually.

# 🗁 Practical Example: Products API

Consider a products API with the following routes:

```text
GET    /api/products
GET    /api/products/featured
GET    /api/products/:id
POST   /api/products
PATCH  /api/products/:id
DELETE /api/products/:id
```

Create a controller:

`products/products.controller.ts`

```typescript
import {
  Body,
  Controller,
  Delete,
  Get,
  Param,
  Patch,
  Post,
} from '@nestjs/common';

import { ProductsService } from './products.service';

@Controller('products')
export class ProductsController {
  constructor(
    private readonly productsService: ProductsService,
  ) {}

  @Get()
  findAll() {
    return this.productsService.findAll();
  }

  @Get('featured')
  findFeatured() {
    return this.productsService.findFeatured();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.productsService.findOne(id);
  }

  @Post()
  create(@Body() createProductDto: any) {
    return this.productsService.create(createProductDto);
  }

  @Patch(':id')
  update(
    @Param('id') id: string,
    @Body() updateProductDto: any,
  ) {
    return this.productsService.update(id, updateProductDto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.productsService.remove(id);
  }
}
```

Create the service:

`products/products.service.ts`

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class ProductsService {
  findAll() {
    return [];
  }

  findFeatured() {
    return [];
  }

  findOne(id: string) {
    return {
      id,
    };
  }

  create(data: any) {
    return {
      message: 'Product created',
      data,
    };
  }

  update(id: string, data: any) {
    return {
      message: 'Product updated',
      id,
      data,
    };
  }

  remove(id: string) {
    return {
      message: 'Product removed',
      id,
    };
  }
}
```

Register the controller and service:

`products/products.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { ProductsController } from './products.controller';
import { ProductsService } from './products.service';

@Module({
  controllers: [ProductsController],
  providers: [ProductsService],
})
export class ProductsModule {}
```

For a production application, replace the illustrative `any` DTO types with dedicated DTO classes and add appropriate validation.

This example demonstrates how a controller groups related routes and delegates their operations to a service.

# 🗁 Testing Routes

NestJS provides testing utilities for verifying controller behavior.

A basic controller test can verify that a route handler returns the expected result.

Example:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

describe('UsersController', () => {
  let controller: UsersController;

  const usersService = {
    findAll: jest.fn().mockReturnValue([
      {
        id: 1,
        name: 'John',
      },
    ]),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      controllers: [UsersController],
      providers: [
        {
          provide: UsersService,
          useValue: usersService,
        },
      ],
    }).compile();

    controller = module.get<UsersController>(UsersController);
  });

  it('should return all users', () => {
    expect(controller.findAll()).toEqual([
      {
        id: 1,
        name: 'John',
      },
    ]);
  });
});
```

This test verifies controller behavior using a mocked service.

For actual HTTP route testing, use an end-to-end test with the NestJS application and an HTTP testing client.

# 🗁 Best Practices

* Group related routes inside feature-specific controllers.
* Use consistent route prefixes.
* Follow REST resource naming conventions.
* Choose appropriate HTTP methods.
* Keep route paths descriptive and predictable.
* Put static routes before overlapping parameterized routes.
* Use route parameters for resource identifiers.
* Use query parameters for filtering, searching, sorting, and pagination.
* Use DTOs instead of unstructured request types.
* Apply guards to protected routes.
* Use pipes to validate and transform incoming values.
* Use interceptors for cross-cutting request and response behavior.
* Configure global prefixes and API versioning consistently.
* Keep business logic inside services.
* Test route behavior independently and through HTTP integration tests.

# 🗁 Common Mistakes

**Forgetting the controller prefix**

The final route includes both the controller prefix and method-level path.

**Using inconsistent HTTP methods**

Choose methods according to the intended resource operation.

**Creating ambiguous routes**

Avoid route patterns that make static paths and parameterized paths difficult to distinguish.

**Putting business logic inside route handlers**

Delegate application operations to services.

**Treating route parameters as numbers automatically**

Route parameters are strings by default. Use pipes or explicit conversion and validation.

**Ignoring route security**

Protect routes that require authentication or authorization.

**Overusing wildcard routes**

Prefer explicit routes for predictable API behavior.

**Hardcoding API versions into every controller method**

Use NestJS versioning when the application needs a consistent versioning strategy.

# 🗁 Key Takeaways

* Routes connect HTTP requests to controller handlers.
* NestJS defines routes through HTTP method decorators.
* Controller prefixes are combined with method-level paths.
* Dynamic route segments use parameters such as `:id`.
* Query parameters provide optional request values.
* Static routes should be designed carefully alongside parameterized routes.
* Global prefixes organize application endpoints.
* NestJS supports API versioning.
* Guards, pipes, and interceptors can be applied at route level.
* Controllers should delegate business logic to services.

# 🗁 Practice Exercises

* Create a `UsersController` with a `users` prefix.
* Define GET, POST, PUT, PATCH, and DELETE routes.
* Create a `ProductsController` with a `products` prefix.
* Add a `featured` route.
* Add a dynamic route using `:id`.
* Create a route with multiple parameters.
* Read query parameters from a request.
* Configure a global `api` prefix.
* Exclude a health-check route from the global prefix.
* Enable URI-based API versioning.
* Apply a guard to one route.
* Apply an interceptor to an entire controller.
* Use `ParseIntPipe` to transform a route parameter.
* Write unit tests for controller handlers.
* Write an end-to-end test that sends HTTP requests to the application.

The objective is to understand how NestJS maps HTTP methods and URL paths to controller handlers and how to design predictable, maintainable API routes.
