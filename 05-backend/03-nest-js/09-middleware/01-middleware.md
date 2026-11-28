# NestJS Middleware

Middleware is a function that executes during the request-response cycle before a request reaches its route handler.

In NestJS, middleware provides a way to execute reusable logic for incoming HTTP requests.

Middleware is commonly used for:

* Request logging.
* Authentication preprocessing.
* Request ID generation.
* Adding custom request properties.
* Setting response headers.
* Parsing request data.
* Measuring request arrival time.
* Request validation at an early stage.
* Integrating third-party middleware.

NestJS middleware is similar to middleware in Express.js because NestJS uses Express by default and also supports Fastify through an adapter.

# 🗁 Understanding Middleware

Middleware functions execute between receiving an HTTP request and completing its response.

A middleware function can:

* Execute code.
* Modify the request object.
* Modify the response object.
* End the request-response cycle.
* Pass control to the next middleware.

Consider this simplified request lifecycle:

```text
Incoming Request
       |
       v
   Middleware
       |
       v
   Next Middleware
       |
       v
      Guards
       |
       v
      Pipes
       |
       v
   Interceptors
       |
       v
    Controller
       |
       v
     Service
       |
       v
   HTTP Response
```

Middleware executes before the route handler pipeline.

The exact lifecycle also includes routing and exception handling, but this simplified representation helps explain middleware's position.

# 🗁 Understanding the Middleware Function

A typical Express middleware function accepts three arguments:

* `req`: The incoming request.
* `res`: The outgoing response.
* `next`: A function that passes control to the next middleware.

Example:

```typescript
function loggerMiddleware(
  req,
  res,
  next,
) {
  console.log(
    `${req.method} ${req.url}`,
  );

  next();
}
```

The `next()` function is important because it allows request processing to continue.

Without calling `next()` or ending the response, the request may remain pending.

# 🗁 Creating Middleware in NestJS

NestJS provides the `NestMiddleware` interface.

Create:

`common/middleware/logger.middleware.ts`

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
export class LoggerMiddleware
  implements NestMiddleware {

  use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    console.log(
      `${req.method} ${req.originalUrl}`,
    );

    next();
  }
}
```

The `use()` method contains the middleware logic.

The `NestMiddleware` interface helps define the expected middleware structure.

`@Injectable()` allows the middleware to participate in NestJS dependency injection.

# 🗁 Understanding the Request Object

The request object contains information about the incoming HTTP request.

Common properties include:

| Property | Description |
| --- | --- |
| `req.method` | HTTP method |
| `req.url` | Request URL |
| `req.originalUrl` | Original request URL in Express |
| `req.headers` | Request headers |
| `req.params` | Route parameters when available |
| `req.query` | Query parameters when available |
| `req.body` | Parsed request body when available |
| `req.ip` | Request IP address, subject to proxy configuration |

Example:

```typescript
use(
  req: Request,
  res: Response,
  next: NextFunction,
) {
  console.log({
    method: req.method,
    url: req.originalUrl,
    userAgent: req.headers['user-agent'],
  });

  next();
}
```

Some request properties depend on routing, body parsing, adapter configuration, and the middleware's execution position.

# 🗁 Understanding the Response Object

The response object represents the outgoing HTTP response.

Middleware can use it to:

* Set response headers.
* Set status codes.
* Send a response.
* End the response.

Example:

```typescript
use(
  req: Request,
  res: Response,
  next: NextFunction,
) {
  res.setHeader(
    'X-Application',
    'NestJS',
  );

  next();
}
```

The client receives the custom response header.

Middleware can also terminate a request:

```typescript
use(
  req: Request,
  res: Response,
  next: NextFunction,
) {
  if (!req.headers.authorization) {
    res.status(401).json({
      message: 'Authorization required',
    });

    return;
  }

  next();
}
```

When a response is sent directly, do not call `next()` afterward.

# 🗁 Understanding the next Function

The `next()` function controls the continuation of middleware execution.

There are three common patterns.

**Continue processing**

```typescript
next();
```

Passes control to the next middleware or the next stage of request handling.

**Pass an error**

```typescript
next(error);
```

Passes an error to the HTTP adapter's error-handling mechanism.

This is particularly relevant when working with Express middleware.

**End the request**

```typescript
res.status(403).json({
  message: 'Access denied',
});

return;
```

Terminates the request-response cycle without continuing to the next middleware.

Calling `next()` more than once accidentally can cause unexpected behavior.

# 🗁 Registering Middleware in a Module

NestJS middleware is configured through a module's `configure()` method.

A module implementing `NestModule` can apply middleware to routes.

Example:

```typescript
import {
  MiddlewareConsumer,
  Module,
  NestModule,
  RequestMethod,
} from '@nestjs/common';

import {
  LoggerMiddleware,
} from './common/middleware/logger.middleware';

@Module({
  controllers: [
    UsersController,
  ],
})
export class AppModule
  implements NestModule {

  configure(
    consumer: MiddlewareConsumer,
  ) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes('users');
  }
}
```

The middleware now applies to routes matching the `users` path.

# 🗁 Understanding MiddlewareConsumer

`MiddlewareConsumer` is used to configure middleware within a NestJS module.

Its common methods include:

| Method | Purpose |
| --- | --- |
| `apply()` | Selects middleware to apply |
| `forRoutes()` | Specifies matching routes |
| `exclude()` | Excludes routes from middleware |

Example:

```typescript
consumer
  .apply(LoggerMiddleware)
  .forRoutes('users');
```

This applies the middleware to the selected route pattern.

# 🗁 Applying Middleware to Multiple Routes

A middleware can be applied to several routes.

```typescript
consumer
  .apply(LoggerMiddleware)
  .forRoutes(
    'users',
    'products',
    'orders',
  );
```

This is useful when multiple feature modules or route groups require the same middleware behavior.

# 🗁 Applying Middleware to All Routes

To apply middleware to every route in a module:

```typescript
consumer
  .apply(LoggerMiddleware)
  .forRoutes('*');
```

This is a wildcard route pattern commonly used with NestJS's Express-based routing configuration.

Wildcard syntax can differ between HTTP adapters and framework versions. Verify the supported route patterns for the adapter being used.

# 🗁 Applying Middleware to Specific HTTP Methods

Middleware can be restricted to a particular HTTP method.

Use `RequestMethod`.

```typescript
consumer
  .apply(LoggerMiddleware)
  .forRoutes({
    path: 'users',
    method: RequestMethod.GET,
  });
```

This applies middleware to matching GET requests for the `users` route.

You can also configure multiple route definitions:

```typescript
consumer
  .apply(LoggerMiddleware)
  .forRoutes(
    {
      path: 'users',
      method: RequestMethod.GET,
    },
    {
      path: 'products',
      method: RequestMethod.POST,
    },
  );
```

This provides more precise middleware configuration.

# 🗁 Excluding Routes from Middleware

Sometimes middleware should apply to most routes but exclude specific endpoints.

Use `exclude()`.

```typescript
consumer
  .apply(LoggerMiddleware)
  .exclude(
    {
      path: 'users',
      method: RequestMethod.POST,
    },
    {
      path: 'health',
      method: RequestMethod.GET,
    },
  )
  .forRoutes('*');
```

This excludes the specified routes from the middleware.

Common use cases include excluding:

* Health-check endpoints.
* Public endpoints.
* Webhook endpoints that require specialized processing.
* Routes that should not generate ordinary request logs.

# 🗁 Creating a Request Logging Middleware

Request logging is one of the most common middleware use cases.

Create:

`common/middleware/request-logger.middleware.ts`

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
export class RequestLoggerMiddleware
  implements NestMiddleware {

  private readonly logger = new Logger(
    RequestLoggerMiddleware.name,
  );

  use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    const startedAt = Date.now();

    res.on('finish', () => {
      const duration = Date.now() - startedAt;

      this.logger.log({
        method: req.method,
        url: req.originalUrl,
        statusCode: res.statusCode,
        durationMs: duration,
      });
    });

    next();
  }
}
```

The `finish` event fires when the response has been sent.

This allows the middleware to record:

* HTTP method.
* Request URL.
* Response status.
* Elapsed time until response completion.

This measures a broader portion of the HTTP request-response lifecycle than measuring only controller execution.

For production logging, avoid recording passwords, access tokens, cookies, or sensitive request bodies.

# 🗁 Generating Request IDs

A request ID uniquely identifies an individual request.

Request IDs are useful for:

* Tracing requests across logs.
* Correlating errors.
* Debugging distributed applications.
* Connecting frontend reports with backend logs.
* Following requests across services.

Node.js provides `randomUUID()` through `node:crypto`.

Create:

`common/middleware/request-id.middleware.ts`

```typescript
import {
  Injectable,
  NestMiddleware,
} from '@nestjs/common';

import {
  randomUUID,
} from 'node:crypto';

import {
  Request,
  Response,
  NextFunction,
} from 'express';

@Injectable()
export class RequestIdMiddleware
  implements NestMiddleware {

  use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    const requestId = randomUUID();

    res.setHeader(
      'X-Request-ID',
      requestId,
    );

    req.headers['x-request-id'] = requestId;

    next();
  }
}
```

For larger applications, use a request-scoped context mechanism or asynchronous context storage to make the request ID available throughout the application.

If accepting an incoming request ID from a client or proxy, validate it and apply a length and character policy before trusting or propagating it.

# 🗁 Extending the Request Object

Middleware can attach additional properties to the request object.

For example, a request may need an application-specific identifier.

```typescript
interface CustomRequest extends Request {
  requestId?: string;
}
```

Use it inside middleware:

```typescript
use(
  req: CustomRequest,
  res: Response,
  next: NextFunction,
) {
  req.requestId = randomUUID();

  next();
}
```

Controllers can access the property when the request type is appropriately extended.

For application-wide Express request typing, use TypeScript declaration merging rather than repeatedly defining a separate request interface.

# 🗁 Understanding Middleware Order

Middleware execution order matters.

If several middleware functions are registered for the same routes, they execute in their configured order.

Example:

```typescript
consumer
  .apply(
    RequestIdMiddleware,
    LoggerMiddleware,
    AuthenticationMiddleware,
  )
  .forRoutes('*');
```

Execution:

```text
Incoming Request
       |
       v
RequestIdMiddleware
       |
       v
 LoggerMiddleware
       |
       v
AuthenticationMiddleware
       |
       v
  Route Handler
```

This order is useful because the request ID exists before logging and authentication processing begin.

A poorly chosen middleware order can cause missing context or unexpected behavior.

# 🗁 Understanding Middleware and Dependency Injection

NestJS middleware can use dependency injection when registered as providers.

Example:

```typescript
@Injectable()
export class LoggerMiddleware
  implements NestMiddleware {

  constructor(
    private readonly loggerService: LoggerService,
  ) {}

  use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    this.loggerService.log(
      `${req.method} ${req.url}`,
    );

    next();
  }
}
```

Register the middleware and its dependency:

```typescript
@Module({
  providers: [
    LoggerService,
    LoggerMiddleware,
  ],
})
export class AppModule
  implements NestModule {

  configure(
    consumer: MiddlewareConsumer,
  ) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes('*');
  }
}
```

NestJS resolves the middleware's dependencies through its dependency injection container.

# 🗁 Understanding Functional Middleware

Not every middleware requires a class.

NestJS also supports functional middleware.

Example:

```typescript
import {
  Request,
  Response,
  NextFunction,
} from 'express';

export function loggerMiddleware(
  req: Request,
  res: Response,
  next: NextFunction,
) {
  console.log(
    `${req.method} ${req.originalUrl}`,
  );

  next();
}
```

Register it:

```typescript
consumer
  .apply(loggerMiddleware)
  .forRoutes('*');
```

Functional middleware is useful for simple operations that do not require dependency injection.

Class-based middleware is generally more suitable when dependencies or a larger reusable implementation are needed.

# 🗁 Understanding Middleware and Guards

Middleware and guards both execute before controllers, but they have different responsibilities.

| Middleware | Guards |
| --- | --- |
| Executes before the route handler pipeline | Executes after middleware and before interceptors and pipes |
| Commonly handles low-level request processing | Controls whether a request is allowed to continue |
| Uses `req`, `res`, and `next` | Uses `ExecutionContext` |
| Can terminate the HTTP response | Returns an authorization decision |
| Does not directly use NestJS route metadata in the same way | Can inspect route and handler metadata |

For example:

* Middleware can generate a request ID.
* Middleware can log incoming requests.
* A guard can verify whether a user is authenticated.
* A guard can enforce role-based access.

Use guards for authorization decisions because they integrate with NestJS execution context and route metadata.

# 🗁 Understanding Middleware and Interceptors

| Middleware | Interceptors |
| --- | --- |
| Executes before the route handler pipeline | Wrap handler execution |
| Uses `next()` | Uses `next.handle()` |
| Can modify request and response objects | Can transform handler results |
| Commonly handles request preprocessing | Commonly handles response transformation and timing |
| Does not receive NestJS handler execution context | Receives `ExecutionContext` |

An interceptor can observe both the successful and error paths of handler execution.

Middleware is more suitable for low-level HTTP request processing.

# 🗁 Understanding Middleware and Exception Filters

Middleware and exception filters handle different parts of the request lifecycle.

Middleware runs before the NestJS route handler pipeline.

Exception filters handle exceptions that propagate through that pipeline.

For example:

```text
Incoming Request
       |
       v
   Middleware
       |
       v
      Guards
       |
       v
      Pipes
       |
       v
   Interceptors
       |
       v
   Controller
       |
       v
    Exception
       |
       v
 Exception Filter
```

An error thrown inside a controller or service can be handled by NestJS exception filters.

Errors occurring inside middleware need middleware-level error handling appropriate to the underlying HTTP adapter.

# 🗁 Understanding Asynchronous Middleware

Middleware can perform asynchronous operations.

For example, middleware may retrieve information from a cache or external service.

```typescript
@Injectable()
export class AsyncMiddleware
  implements NestMiddleware {

  async use(
    req: Request,
    res: Response,
    next: NextFunction,
  ) {
    try {
      const result = await this.someService.check();

      req.headers['x-check-result'] = String(result);

      next();
    } catch (error) {
      next(error);
    }
  }
}
```

In Express-based applications, errors from asynchronous middleware should be passed to the error-handling mechanism.

Do not assume that rejected Promises from middleware are automatically handled exactly like rejected controller-handler Promises.

For Express 5, rejected Promises returned by route handlers are automatically forwarded, but middleware behavior and adapter integration should still be verified for the specific middleware implementation.

# 🗁 Understanding Middleware Limitations

Middleware is not the right place for every application concern.

Avoid using middleware for:

* Complex business logic.
* Resource-level authorization that depends on route metadata.
* Response transformation.
* Database transactions that belong to application services.
* Complex validation that belongs in pipes.
* Controller-specific execution behavior.
* Reusable error response formatting.

Choose the NestJS feature that best matches the responsibility.

# 🗁 Best Practices

* Keep middleware focused on request preprocessing.
* Call `next()` when processing should continue.
* Do not call `next()` after sending a response.
* Register middleware in a deliberate order.
* Use dependency injection for middleware dependencies.
* Use functional middleware for simple operations.
* Use class-based middleware for reusable, dependency-aware behavior.
* Avoid logging sensitive information.
* Generate request IDs for traceability.
* Validate externally supplied request identifiers.
* Use guards for authentication and authorization decisions.
* Use interceptors for response transformation and handler monitoring.
* Handle asynchronous middleware errors appropriately.
* Keep expensive operations out of middleware.
* Test middleware independently and through HTTP integration tests.

# 🗁 Key Takeaways

* Middleware executes during the HTTP request-response cycle.
* NestJS middleware implements the `NestMiddleware` interface or uses a functional middleware function.
* The `use()` method contains middleware logic.
* `req`, `res`, and `next` are the primary Express middleware arguments.
* `MiddlewareConsumer` configures middleware.
* `apply()` selects middleware.
* `forRoutes()` defines matching routes.
* `exclude()` excludes selected routes.
* `RequestMethod` supports method-specific registration.
* Middleware can use dependency injection.
* Middleware can modify request and response objects.
* Middleware order affects request processing.
* Guards, interceptors, and exception filters have different responsibilities.

# 🗁 Practice Exercises

* Create a basic logging middleware.
* Log HTTP methods and request URLs.
* Add a custom response header.
* Create middleware that rejects requests without an authorization header.
* Generate a unique request ID using `randomUUID()`.
* Attach a request ID to the request object.
* Register middleware for a specific route.
* Register middleware for multiple routes.
* Apply middleware to all routes.
* Restrict middleware to selected HTTP methods.
* Exclude health-check routes from logging middleware.
* Create functional middleware.
* Create class-based middleware with dependency injection.
* Implement asynchronous middleware with error handling.
* Compare middleware with guards, interceptors, and exception filters.
* Write integration tests that verify middleware behavior.

The objective is to understand and implement NestJS middleware for reusable, efficient, and maintainable HTTP request preprocessing.
