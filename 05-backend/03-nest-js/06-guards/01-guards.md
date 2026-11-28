# NestJS Guards

Authentication and authorization are essential responsibilities of backend applications.

An API may contain endpoints that should only be accessible to authenticated users or users with specific permissions.

For example:

* Anyone can view public products.
* Authenticated users can create orders.
* Users can update their own profiles.
* Administrators can delete user accounts.
* Only moderators can manage reported content.

NestJS provides **Guards** to control whether an incoming request is allowed to continue to a route handler.

Guards are commonly used for:

* Authentication.
* Authorization.
* Role-based access control.
* Permission checking.
* Resource access policies.
* Request access decisions.

# 🗁 What Is a Guard?

A guard is a class that implements the `CanActivate` interface.

It determines whether a request can continue to the route handler.

A guard returns:

* `true` to allow the request.
* `false` to deny the request.
* A Promise or Observable resolving to a boolean for asynchronous decisions.

Example:

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
} from '@nestjs/common';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean {
    return true;
  }
}
```

The `canActivate()` method contains the access-control logic.

When a guard returns `false`, NestJS denies access and normally responds with `403 Forbidden`.

A guard can also throw a specific HTTP exception, such as `UnauthorizedException`, when the request needs a different response.

# 🗁 Understanding CanActivate

The `CanActivate` interface defines the guard contract.

```typescript
interface CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean | Promise<boolean> | Observable<boolean>;
}
```

The `canActivate()` method receives an `ExecutionContext`.

This context provides information about the current request and the handler being executed.

Example:

```typescript
@Injectable()
export class LoggingGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean {
    const handler = context.getHandler();
    const controller = context.getClass();

    console.log({
      handler: handler.name,
      controller: controller.name,
    });

    return true;
  }
}
```

This allows guards to make decisions based on the current controller, route handler, and request context.

# 🗁 Understanding ExecutionContext

`ExecutionContext` provides information about the current execution environment.

It extends the functionality of `ArgumentsHost`.

Important methods include:

| Method | Purpose |
| --- | --- |
| `getClass()` | Returns the controller or handler class |
| `getHandler()` | Returns the current route handler method |
| `getArgs()` | Returns the arguments passed to the handler |
| `getArgByIndex()` | Returns a specific execution argument |
| `switchToHttp()` | Accesses HTTP request and response objects |
| `switchToRpc()` | Accesses RPC execution arguments |
| `switchToWs()` | Accesses WebSocket execution arguments |
| `getType()` | Returns the execution context type |

For HTTP applications, use `switchToHttp()`:

```typescript
@Injectable()
export class RequestGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean {
    const request = context
      .switchToHttp()
      .getRequest();

    console.log(request.method);
    console.log(request.url);

    return true;
  }
}
```

This provides access to the incoming HTTP request.

# 🗁 Creating a Custom Guard

A basic custom guard can check whether a request contains an authenticated user.

Example:

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
  UnauthorizedException,
} from '@nestjs/common';

@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean {
    const request = context
      .switchToHttp()
      .getRequest();

    if (!request.user) {
      throw new UnauthorizedException(
        'Authentication required',
      );
    }

    return true;
  }
}
```

This guard assumes an earlier authentication mechanism has populated `request.user`.

For example, an authentication strategy or middleware may verify a session or token and attach the authenticated user to the request.

The guard then checks whether that authenticated identity exists.

A production authentication guard must rely on a trusted authentication mechanism rather than trusting arbitrary client-provided request properties.

# 🗁 Applying Guards to Controllers

Use the `@UseGuards()` decorator to apply a guard to a controller.

Example:

```typescript
import {
  Controller,
  Get,
  UseGuards,
} from '@nestjs/common';

@Controller('users')
@UseGuards(AuthGuard)
export class UsersController {
  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get('profile')
  getProfile() {
    return {
      message: 'Authenticated user profile',
    };
  }
}
```

Every applicable route handler in this controller uses `AuthGuard`.

This is useful when an entire controller requires authentication.

# 🗁 Applying Guards to Individual Routes

A guard can also be applied to a specific route handler.

Example:

```typescript
@Controller('products')
export class ProductsController {
  @Get()
  findAll() {
    return this.productsService.findAll();
  }

  @Post()
  @UseGuards(AuthGuard)
  create() {
    return this.productsService.create();
  }
}
```

In this example:

* `GET /products` is publicly accessible.
* `POST /products` requires authentication.

This approach is useful when public and protected endpoints exist in the same controller.

# 🗁 Applying Global Guards

A global guard applies to all applicable routes across the application.

Register a guard through `app.useGlobalGuards()`:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalGuards(
    new AuthGuard(),
  );

  await app.listen(3000);
}
```

This is appropriate for application-wide access-control policies.

However, a globally applied authentication guard needs a way to identify public routes.

One common approach is custom metadata with a decorator.

# 🗁 Registering Guards Through Dependency Injection

Creating a guard with `new AuthGuard()` manually does not use NestJS dependency injection.

If a guard needs services, register it as a provider.

Example:

```typescript
@Module({
  providers: [
    AuthGuard,
    AuthService,
  ],
})
export class AppModule {}
```

Then register it globally through `APP_GUARD`:

```typescript
import {
  APP_GUARD,
} from '@nestjs/core';

@Module({
  providers: [
    AuthService,
    {
      provide: APP_GUARD,
      useClass: AuthGuard,
    },
  ],
})
export class AppModule {}
```

This allows NestJS to instantiate the guard and inject its dependencies.

`APP_GUARD` is the standard provider token for registering global guards through the module dependency-injection system.

# 🗁 Understanding the Request Lifecycle

Guards execute at a specific point in the NestJS request lifecycle.

A simplified HTTP request lifecycle looks like this:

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
   Interceptors
    (Inbound)
         |
         v
        Pipes
         |
         v
  Controller Handler
         |
         v
      Service
         |
         v
  Interceptors
   (Outbound)
         |
         v
    HTTP Response
```

Exception filters handle uncaught exceptions produced during request processing.

Guards execute after middleware and before interceptors and pipes.

This makes guards suitable for access decisions before the controller handler processes the request.

# 🗁 Guards vs Middleware

Middleware and guards both run before the controller handler, but they have different responsibilities.

| Feature | Middleware | Guards |
| --- | --- | --- |
| Primary purpose | General request preprocessing | Access-control decisions |
| Interface | `NestMiddleware` | `CanActivate` |
| Route awareness | Limited | Access to handler and controller metadata |
| Request access | Yes | Yes |
| Common use | Logging and request IDs | Authentication and authorization |
| Can deny access | Can stop request processing | Yes, through a boolean or exception |

Middleware is useful for general request processing.

Guards are better suited to decisions that depend on the current route and its metadata.

# 🗁 Guards vs Pipes

Guards and pipes solve different problems.

| Feature | Guards | Pipes |
| --- | --- | --- |
| Responsibility | Decide whether access is allowed | Validate and transform input |
| Interface | `CanActivate` | `PipeTransform` |
| Input | Execution context | Handler arguments |
| Common use | Authentication and permissions | Parsing IDs and validating DTOs |
| Execution | Before pipes | Before controller handler execution |

A guard determines whether a request can proceed.

A pipe prepares and validates the arguments passed to the controller handler.

# 🗁 Guards vs Interceptors

Interceptors can execute logic before and after a controller handler.

Guards decide whether the handler should execute at all.

| Feature | Guards | Interceptors |
| --- | --- | --- |
| Main responsibility | Access control | Request and response processing |
| Interface | `CanActivate` | `NestInterceptor` |
| Execution | Before interceptors | Before and after handler execution |
| Common use | Authentication and authorization | Logging, caching, response transformation |

Use guards for access decisions and interceptors for cross-cutting request and response behavior.

# 🗁 Understanding Guard Execution Order

NestJS supports guards at different levels:

* Global guards.
* Controller guards.
* Route handler guards.

Their general execution order is:

```text
Global Guards
      |
      v
Controller Guards
      |
      v
Route Handler Guards
      |
      v
Controller Handler
```

When multiple guards are applied at the same level, they execute in their declared order.

If a guard denies access or throws an exception, subsequent guards and the route handler are not executed.

# 🗁 Returning False vs Throwing Exceptions

A guard can deny access in different ways.

**Returning false**

```typescript
@Injectable()
export class SimpleGuard implements CanActivate {
  canActivate(): boolean {
    return false;
  }
}
```

NestJS treats this as a forbidden request and normally returns `403 Forbidden`.

**Throwing UnauthorizedException**

```typescript
@Injectable()
export class AuthGuard implements CanActivate {
  canActivate(): boolean {
    throw new UnauthorizedException(
      'Authentication required',
    );
  }
}
```

This produces a `401 Unauthorized` response.

**Throwing ForbiddenException**

```typescript
@Injectable()
export class AdminGuard implements CanActivate {
  canActivate(): boolean {
    throw new ForbiddenException(
      'Insufficient permissions',
    );
  }
}
```

This produces a `403 Forbidden` response.

Choose the exception according to the reason access is denied.

# 🗁 Using Custom Metadata with Guards

Many applications have public and protected endpoints.

For example:

```text
GET /products       Public
GET /products/:id   Public
GET /users/profile  Authenticated
POST /users         Authenticated
DELETE /users/:id   Administrator
```

A global authentication guard needs a way to identify public routes.

NestJS supports custom metadata through `SetMetadata()`.

Create a public-route decorator:

```typescript
import {
  SetMetadata,
} from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';

export const Public = () =>
  SetMetadata(IS_PUBLIC_KEY, true);
```

Apply it to a route:

```typescript
@Controller('products')
export class ProductsController {
  @Public()
  @Get()
  findAll() {
    return this.productsService.findAll();
  }
}
```

The decorator marks the route as public.

The guard can read this metadata and skip authentication for that route.

# 🗁 Using Reflector in Guards

NestJS provides `Reflector` to read metadata.

Example:

```typescript
import {
  Injectable,
  CanActivate,
  ExecutionContext,
} from '@nestjs/common';

import { Reflector } from '@nestjs/core';

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(
    private readonly reflector: Reflector,
  ) {}

  canActivate(
    context: ExecutionContext,
  ): boolean {
    const isPublic = this.reflector.getAllAndOverride<boolean>(
      IS_PUBLIC_KEY,
      [
        context.getHandler(),
        context.getClass(),
      ],
    );

    if (isPublic) {
      return true;
    }

    const request = context
      .switchToHttp()
      .getRequest();

    return Boolean(request.user);
  }
}
```

`getAllAndOverride()` checks metadata in the supplied order and returns the first defined value.

Here, route-level metadata takes precedence over controller-level metadata.

This is useful when both controller and route handlers can define access policies.

The example assumes authentication has already populated `request.user`.

# 🗁 Building a Reusable Guard

A reusable guard should separate authentication and authorization responsibilities.

A practical structure might look like:

```text
src/
├── auth/
│   ├── auth.module.ts
│   ├── auth.service.ts
│   ├── auth.guard.ts
│   ├── public.decorator.ts
│   └── strategies/
│       └── jwt.strategy.ts
│
├── users/
│   ├── users.controller.ts
│   └── users.service.ts
│
└── app.module.ts
```

Responsibilities:

| Component | Responsibility |
| --- | --- |
| AuthService | Authentication-related application operations |
| AuthGuard | Determines whether the request is authenticated |
| JWT strategy | Validates and processes JWT credentials |
| Public decorator | Marks routes that do not require authentication |
| Roles decorator | Defines required roles |
| RolesGuard | Checks authorization requirements |

This separation makes access-control logic easier to maintain and test.

# 🗁 Testing Guards

Guards should be tested independently and through HTTP integration tests.

Example unit test:

```typescript
describe('AuthGuard', () => {
  let guard: AuthGuard;

  beforeEach(() => {
    guard = new AuthGuard();
  });

  it('should allow an authenticated request', () => {
    const request = {
      user: {
        id: 1,
      },
    };

    const context = {
      switchToHttp: () => ({
        getRequest: () => request,
      }),
    } as ExecutionContext;

    expect(
      guard.canActivate(context),
    ).toBe(true);
  });
});
```

For a guard that injects `Reflector` or other services, provide those dependencies through the NestJS testing module or suitable mocks.

Test cases should include:

* Authenticated requests.
* Unauthenticated requests.
* Public routes.
* Invalid credentials.
* Missing user information.
* Access-denied behavior.
* Dependency failures.

# 🗁 Common Guard Mistakes

**Using guards for input validation**

Guards should decide access. Use pipes for input validation and transformation.

**Confusing authentication with authorization**

Authentication identifies the user. Authorization determines what the user can access.

**Trusting client-provided roles**

Roles and permissions must come from trusted server-side identity or authorization data.

**Returning false for every authentication failure**

A `false` result normally produces `403 Forbidden`. Use `UnauthorizedException` when the request lacks valid authentication.

**Registering dependency-injected guards manually**

Use provider registration and `APP_GUARD` when a global guard needs dependency injection.

**Duplicating authentication logic**

Keep token or session verification in a shared authentication strategy or service.

**Ignoring public routes**

A global authentication guard should have an explicit mechanism for marking public endpoints.

**Mixing authorization with business logic**

Guards can enforce access policies, but resource-specific business rules may also need to be checked inside application services.

**Assuming authentication guarantees resource ownership**

An authenticated user should not automatically be allowed to access every resource. Ownership and permission checks are separate authorization concerns.

# 🗁 Best Practices

* Implement guards using `CanActivate`.
* Use `ExecutionContext` to inspect the current request and handler.
* Use guards for authentication and authorization decisions.
* Use pipes for input validation and transformation.
* Use `UnauthorizedException` for missing or invalid authentication.
* Use `ForbiddenException` for insufficient permissions.
* Apply guards at the narrowest appropriate scope.
* Use `APP_GUARD` for dependency-injected global guards.
* Use `Reflector` to read route and controller metadata.
* Create reusable decorators for access policies.
* Keep authentication and authorization responsibilities separate.
* Never trust client-supplied identity or permission information.
* Test public, authenticated, and forbidden access paths.
* Enforce resource ownership where required.

# 🗁 Key Takeaways

* Guards control whether requests can access route handlers.
* Guards implement the `CanActivate` interface.
* `canActivate()` returns a boolean, Promise, or Observable.
* `ExecutionContext` provides access to the current execution environment.
* Guards can be applied globally, at controller level, or at route level.
* Global guards can be registered through `APP_GUARD`.
* Guards execute after middleware and before interceptors and pipes.
* `Reflector` provides access to custom metadata.
* Authentication determines identity.
* Authorization determines permissions.
* Guards are not substitutes for pipes or business-level validation.

# 🗁 Practice Exercises

* Create a custom guard that checks whether `request.user` exists.
* Apply a guard to an entire controller.
* Apply a guard to only one route.
* Register a global guard using `APP_GUARD`.
* Create a `Public` decorator using `SetMetadata()`.
* Use `Reflector` to skip authentication for public routes.
* Create a guard that throws `UnauthorizedException`.
* Create a guard that throws `ForbiddenException`.
* Write unit tests for authenticated and unauthenticated requests.
* Build a simple authentication guard using a verified user object.
* Compare middleware, guards, pipes, and interceptors.
* Design a reusable authentication module with separate responsibilities.

The objective is to understand how NestJS guards control access to application endpoints and provide the foundation for authentication and authorization systems.
