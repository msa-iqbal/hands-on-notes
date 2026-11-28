# NestJS Route Middleware

Route middleware is middleware configured to execute only for selected routes or route groups in a NestJS application.

Unlike global middleware, which is commonly applied to all matching routes, route middleware allows developers to control exactly where middleware should execute.

This is useful when different parts of an application require different request-processing behavior.

Common use cases include:

* Logging requests for specific modules.
* Checking API keys on selected endpoints.
* Adding request metadata to particular routes.
* Validating custom request headers.
* Applying request preprocessing to administrative routes.
* Protecting selected endpoints with specialized middleware.
* Integrating route-specific third-party middleware.

NestJS provides `MiddlewareConsumer` to configure middleware for controllers, route paths, and HTTP methods.

# 🗁 Understanding Route Middleware

Consider an application with several route groups:

```text
src/
├── app.module.ts
├── users/
│   ├── users.module.ts
│   └── users.controller.ts
├── products/
│   ├── products.module.ts
│   └── products.controller.ts
└── admin/
    ├── admin.module.ts
    └── admin.controller.ts
```

Suppose the application has the following requirements:

* Log requests for all users routes.
* Validate API keys for product routes.
* Apply additional request processing to administrative routes.
* Leave public health-check endpoints unaffected.

Route middleware allows each requirement to be configured independently.

```text
                Incoming Request
                       |
                       v
                Route Matching
                       |
          +------------+------------+
          |            |            |
          v            v            v
        Users       Products       Admin
          |            |            |
          v            v            v
     User Logger   API Key       Admin
                   Middleware    Middleware
          |            |            |
          v            v            v
      Controller   Controller   Controller
```

Only middleware configured for the matching routes executes.

# 🗁 Creating Route-Specific Middleware

Create a middleware file:

`users/middleware/users-logger.middleware.ts`

```typescript
import {
  Injectable,
  Logger,
  NestMiddleware,
} from '@nestjs/common';

import {
  Request,
  Response,
  NextFunction,
} from 'express';

@Injectable()
export class UsersLoggerMiddleware
  implements NestMiddleware {

  private readonly logger = new Logger(
    UsersLoggerMiddleware.name,
  );

  use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    this.logger.log(
      `${req.method} ${req.originalUrl}`,
    );

    next();
  }
}
```

This middleware logs requests that pass through it.

The middleware itself does not decide which routes use it. That responsibility belongs to the module configuration.

# 🗁 Applying Middleware to a Controller

NestJS allows middleware to be applied directly to a controller.

Example:

```typescript
import {
  MiddlewareConsumer,
  Module,
  NestModule,
} from '@nestjs/common';

import {
  UsersController,
} from './users.controller';

import {
  UsersLoggerMiddleware,
} from './middleware/users-logger.middleware';

@Module({
  controllers: [
    UsersController,
  ],
})
export class UsersModule
  implements NestModule {

  configure(
    consumer: MiddlewareConsumer,
  ) {
    consumer
      .apply(UsersLoggerMiddleware)
      .forRoutes(UsersController);
  }
}
```

Using the controller class is useful because the middleware applies to its matching routes without manually listing every endpoint.

For example, if the controller defines:

```typescript
@Controller('users')
export class UsersController {

  @Get()
  findAll() {}

  @Get(':id')
  findOne() {}

  @Post()
  create() {}

  @Patch(':id')
  update() {}

  @Delete(':id')
  remove() {}
}
```

The middleware applies to the controller's matching routes.

This is particularly useful when all endpoints in a controller need the same request preprocessing.

# 🗁 Applying Middleware to a Specific Route

Middleware can also target a specific route path.

```typescript
consumer
  .apply(UsersLoggerMiddleware)
  .forRoutes('users');
```

This applies middleware to the matching `users` route pattern.

You can also specify a nested route:

```typescript
consumer
  .apply(UsersLoggerMiddleware)
  .forRoutes('users/profile');
```

Route matching follows the configured HTTP adapter and NestJS routing behavior.

# 🗁 Applying Middleware to Specific HTTP Methods

Sometimes middleware should execute only for a particular HTTP method.

NestJS provides the `RequestMethod` enum.

```typescript
import {
  RequestMethod,
} from '@nestjs/common';

consumer
  .apply(UsersLoggerMiddleware)
  .forRoutes({
    path: 'users',
    method: RequestMethod.POST,
  });
```

This applies middleware to matching POST requests for the `users` route.

Other commonly used values include:

| RequestMethod | HTTP method |
| --- | --- |
| `GET` | GET |
| `POST` | POST |
| `PUT` | PUT |
| `PATCH` | PATCH |
| `DELETE` | DELETE |
| `OPTIONS` | OPTIONS |
| `HEAD` | HEAD |
| `ALL` | All HTTP methods |

Example:

```typescript
consumer
  .apply(UsersLoggerMiddleware)
  .forRoutes({
    path: 'users/:id',
    method: RequestMethod.PATCH,
  });
```

This targets matching PATCH requests for an individual user.

# 🗁 Applying Middleware to Multiple Routes

One middleware can be reused across multiple controllers or route definitions.

```typescript
consumer
  .apply(UsersLoggerMiddleware)
  .forRoutes(
    UsersController,
    ProductsController,
    OrdersController,
  );
```

You can also provide multiple route definitions:

```typescript
consumer
  .apply(UsersLoggerMiddleware)
  .forRoutes(
    {
      path: 'users',
      method: RequestMethod.GET,
    },
    {
      path: 'products',
      method: RequestMethod.GET,
    },
    {
      path: 'orders',
      method: RequestMethod.GET,
    },
  );
```

This is useful when several route groups share the same middleware behavior.

# 🗁 Excluding Specific Routes

A middleware can be applied to a route group while excluding selected endpoints.

For example, suppose logging should apply to all user routes except the health endpoint.

```typescript
consumer
  .apply(UsersLoggerMiddleware)
  .exclude(
    {
      path: 'users/health',
      method: RequestMethod.GET,
    },
  )
  .forRoutes(UsersController);
```

The excluded route does not pass through this middleware registration.

Exclusions are especially useful when route groups contain both public and specialized endpoints.

# 🗁 Creating API Key Middleware

A common route-specific use case is checking an API key before allowing requests to continue.

Create:

`products/middleware/api-key.middleware.ts`

```typescript
import {
  Injectable,
  NestMiddleware,
} from '@nestjs/common';

import {
  Request,
  Response,
  NextFunction,
} from 'express';

@Injectable()
export class ApiKeyMiddleware
  implements NestMiddleware {

  private readonly apiKey =
    process.env.PRODUCT_API_KEY;

  use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    const apiKey = req.headers['x-api-key'];

    if (
      !this.apiKey ||
      apiKey !== this.apiKey
    ) {
      res.status(401).json({
        message: 'Invalid API key',
      });

      return;
    }

    next();
  }
}
```

Register it in the products module:

```typescript
@Module({
  controllers: [
    ProductsController,
  ],
  providers: [
    ApiKeyMiddleware,
  ],
})
export class ProductsModule
  implements NestModule {

  configure(
    consumer: MiddlewareConsumer,
  ) {
    consumer
      .apply(ApiKeyMiddleware)
      .forRoutes(ProductsController);
  }
}
```

Now matching product routes require the configured API key.

For production applications, use NestJS configuration services and secure secret management instead of reading configuration directly throughout the application.

Also consider using a guard for authentication or authorization that depends on route metadata or the authenticated user.

# 🗁 Creating Different Middleware for Different Routes

An application can register different middleware for different controllers.

Example:

```typescript
@Module({
  controllers: [
    UsersController,
    ProductsController,
    AdminController,
  ],
  providers: [
    UsersLoggerMiddleware,
    ApiKeyMiddleware,
    AdminLoggerMiddleware,
  ],
})
export class AppModule
  implements NestModule {

  configure(
    consumer: MiddlewareConsumer,
  ) {
    consumer
      .apply(UsersLoggerMiddleware)
      .forRoutes(UsersController);

    consumer
      .apply(ApiKeyMiddleware)
      .forRoutes(ProductsController);

    consumer
      .apply(AdminLoggerMiddleware)
      .forRoutes(AdminController);
  }
}
```

Each controller receives its own middleware configuration.

This approach keeps route-specific behavior separated and easier to maintain.

# 🗁 Applying Multiple Middleware to One Route

Multiple middleware functions can be applied to the same route group.

```typescript
consumer
  .apply(
    RequestIdMiddleware,
    UsersLoggerMiddleware,
    RequestTimingMiddleware,
  )
  .forRoutes(UsersController);
```

Execution order:

```text
Incoming Users Request
          |
          v
 RequestIdMiddleware
          |
          v
UsersLoggerMiddleware
          |
          v
RequestTimingMiddleware
          |
          v
   UsersController
```

The order is important because later middleware can use information created by earlier middleware.

# 🗁 Understanding Route Middleware and Controller Parameters

Middleware executes before controller handlers and therefore does not have access to the controller's fully processed parameters.

For example:

```typescript
@Get(':id')
findOne(
  @Param('id') id: string,
) {
  return this.usersService.findOne(id);
}
```

The controller receives the route parameter through NestJS parameter decorators.

Middleware can inspect the underlying HTTP request, but it should not replace NestJS's parameter extraction and validation mechanisms.

For request validation, prefer pipes and validation libraries.

# 🗁 Understanding Route Middleware and Guards

Route middleware and guards can both be configured for selected routes, but their responsibilities differ.

| Route Middleware | Route Guard |
| --- | --- |
| Processes incoming HTTP requests | Determines whether a request can access a route |
| Uses request and response objects | Uses `ExecutionContext` |
| Configured through `MiddlewareConsumer` | Configured with `@UseGuards()` or global registration |
| Useful for request preprocessing | Useful for authentication and authorization |
| Does not directly inspect NestJS handler metadata | Can inspect route and handler metadata |

Example guard usage:

```typescript
@UseGuards(AuthGuard)
@Get('profile')
getProfile() {
  return this.usersService.getProfile();
}
```

A guard is generally the better abstraction for route-specific authorization.

# 🗁 Understanding Route Middleware and Interceptors

Interceptors execute around the handler pipeline and can transform handler results.

For example:

```typescript
@UseInterceptors(LoggingInterceptor)
@Get()
findAll() {
  return this.usersService.findAll();
}
```

Middleware is better suited to low-level request preprocessing.

Interceptors are better suited to behavior that depends on controller execution and returned values.

# 🗁 Understanding Route Middleware and Exception Filters

Exception filters handle exceptions raised within the NestJS request-processing pipeline.

Middleware runs before that pipeline.

For Express-based middleware, errors can be passed to the adapter's error-handling mechanism using:

```typescript
next(error);
```

Do not assume that every middleware error is automatically processed by the same NestJS exception filter behavior used for controller and service exceptions.

# 🗁 Route Middleware with Dependency Injection

Route-specific middleware can inject services just like other NestJS providers.

Example:

```typescript
@Injectable()
export class ProductMiddleware
  implements NestMiddleware {

  constructor(
    private readonly productService: ProductService,
  ) {}

  async use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    try {
      await this.productService.checkAvailability();

      next();
    } catch (error) {
      next(error);
    }
  }
}
```

Register the middleware and its dependency in the module's providers.

```typescript
@Module({
  controllers: [
    ProductsController,
  ],
  providers: [
    ProductService,
    ProductMiddleware,
  ],
})
export class ProductsModule
  implements NestModule {

  configure(
    consumer: MiddlewareConsumer,
  ) {
    consumer
      .apply(ProductMiddleware)
      .forRoutes(ProductsController);
  }
}
```

This makes the middleware reusable while keeping its dependencies managed by NestJS.

# 🗁 Understanding Express and Fastify Compatibility

NestJS supports different HTTP platforms.

The two commonly used adapters are:

* Express.
* Fastify.

Middleware written using Express-specific request and response types may not be directly compatible with Fastify.

For example:

```typescript
import {
  Request,
  Response,
  NextFunction,
} from 'express';
```

This example is Express-specific.

When using Fastify, use Fastify-compatible request handling or a supported middleware integration.

If application portability is important, keep HTTP-adapter-specific logic isolated from application services.

# 🗁 Testing Route Middleware

Middleware should be tested independently and through application-level HTTP tests.

For a class-based middleware, a unit test can verify that it calls `next()` when processing succeeds.

Example:

```typescript
describe('UsersLoggerMiddleware', () => {
  let middleware: UsersLoggerMiddleware;

  beforeEach(() => {
    middleware = new UsersLoggerMiddleware();
  });

  it('should call next()', () => {
    const req = {
      method: 'GET',
      originalUrl: '/users',
    } as Request;

    const res = {} as Response;

    const next = jest.fn();

    middleware.use(req, res, next);

    expect(next).toHaveBeenCalledTimes(1);
  });
});
```

In practice, constructor dependencies should be mocked when the middleware uses injected services.

Also test:

* Matching routes execute the middleware.
* Unrelated routes do not execute it.
* Excluded routes bypass it.
* Invalid API keys terminate the request.
* Valid API keys allow processing to continue.
* Middleware executes in the intended order.
* Asynchronous errors are handled correctly.

# 🗁 Best Practices

* Apply middleware only to routes that need it.
* Prefer controller-based registration when an entire controller needs the same behavior.
* Use path and HTTP method matching for more precise configuration.
* Keep middleware responsibilities focused.
* Reuse middleware when multiple route groups need the same behavior.
* Use dependency injection for middleware dependencies.
* Avoid duplicating middleware registrations.
* Use guards for route-aware authorization.
* Use pipes for validation and transformation.
* Use interceptors for handler-level processing.
* Keep adapter-specific code isolated.
* Test both matching and excluded routes.
* Avoid blocking operations in middleware.
* Never call `next()` after sending a response.

# 🗁 Key Takeaways

* Route middleware executes only for configured route groups.
* `MiddlewareConsumer` manages middleware registration.
* `forRoutes()` selects controllers or route patterns.
* `RequestMethod` supports HTTP method-specific matching.
* `exclude()` prevents selected routes from using a middleware registration.
* Multiple middleware functions can be applied to one route group.
* Different controllers can have different middleware.
* Route middleware can use dependency injection.
* Middleware executes before guards, interceptors, pipes, and controller handlers.
* Guards are generally better for route-aware authentication and authorization.
* Adapter compatibility matters when using Express or Fastify.

# 🗁 Practice Exercises

* Create middleware that logs only user routes.
* Apply middleware directly to a controller.
* Apply middleware to a specific route path.
* Restrict middleware to POST requests.
* Apply one middleware to multiple controllers.
* Exclude a health-check endpoint.
* Create API key middleware for product routes.
* Apply different middleware to users, products, and administrative routes.
* Register multiple middleware functions and verify execution order.
* Create middleware that uses dependency injection.
* Write tests for matching and excluded routes.
* Compare route middleware with route guards.
* Test middleware behavior using the Express and Fastify adapters.

The objective is to apply middleware precisely to selected NestJS routes while keeping request processing modular, reusable, and maintainable.
