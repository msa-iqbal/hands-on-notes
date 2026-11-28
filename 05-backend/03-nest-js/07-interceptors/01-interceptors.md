# NestJS Interceptors

Interceptors are NestJS components that allow developers to execute additional logic before and after a route handler runs.

They provide a mechanism for intercepting the request-response lifecycle.

Interceptors are commonly used for:

* Logging execution time.
* Transforming response data.
* Wrapping responses in a standard format.
* Caching responses.
* Handling timeouts.
* Measuring application performance.
* Mapping exceptions.
* Implementing cross-cutting application concerns.

Unlike middleware and guards, interceptors can work with the result returned by a controller handler.

A typical interceptor can execute logic:

* Before the controller handler executes.
* After the controller handler produces a result.
* When the handler completes.
* When the handler throws an error.

# 🗁 Understanding the Interceptor Lifecycle

An interceptor wraps the execution of a route handler.

Conceptually:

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
  Interceptor
       |
       | Before Handler
       v
 Controller Handler
       |
       | Handler Result
       v
  Interceptor
       |
       | Transform Result
       v
 Exception Filters / Response
       |
       v
Outgoing Response
```

Interceptors execute in a wrapping pattern.

The logic before `next.handle()` runs before the controller handler.

The logic applied to the returned Observable runs after the handler produces its result.

An interceptor can therefore observe and transform the result without placing that logic directly inside every controller.

# 🗁 Understanding NestInterceptor

NestJS provides the `NestInterceptor` interface.

Import it from:

```typescript
import {
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';
```

The interface defines an `intercept()` method.

Example:

```typescript
@Injectable()
export class ExampleInterceptor implements NestInterceptor {
  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    console.log('Before handler');

    return next.handle();
  }
}
```

Important concepts:

| Concept | Responsibility |
| --- | --- |
| `NestInterceptor` | Interceptor interface |
| `ExecutionContext` | Provides details about the current execution |
| `CallHandler` | Provides access to the next handler |
| `next.handle()` | Returns an Observable representing handler execution |
| RxJS operators | Transform, observe, or control the Observable |

The `intercept()` method can return an Observable, Promise, or another supported result type, but `next.handle()` returns an Observable.

# 🗁 Understanding ExecutionContext

`ExecutionContext` provides information about the current request execution.

It extends the functionality of `ArgumentsHost`.

For HTTP applications, it allows access to:

* The current request.
* The response object.
* The route handler.
* The controller class.

Example:

```typescript
@Injectable()
export class ExampleInterceptor implements NestInterceptor {
  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    const request = context
      .switchToHttp()
      .getRequest();

    console.log(request.method);
    console.log(request.url);

    return next.handle();
  }
}
```

The same execution-context abstraction can support other NestJS application types, including WebSockets and microservices.

# 🗁 Understanding CallHandler

`CallHandler` provides access to the next execution stage.

Its `handle()` method returns an Observable.

Example:

```typescript
return next.handle();
```

This allows the interceptor to continue the request lifecycle.

You can use RxJS operators to process the returned value.

For example:

```typescript
return next.handle().pipe(
  map((data) => ({
    data,
  })),
);
```

The `map()` operator transforms the emitted response value.

# 🗁 Understanding RxJS Operators in Interceptors

NestJS interceptors use RxJS to work with asynchronous execution.

Common operators include:

| Operator | Purpose |
| --- | --- |
| `map()` | Transform emitted values |
| `tap()` | Perform side effects |
| `catchError()` | Handle or replace errors |
| `timeout()` | Apply a time limit |
| `finalize()` | Run cleanup logic when the Observable terminates |
| `delay()` | Delay emissions |
| `switchMap()` | Switch to another Observable |
| `mergeMap()` | Map values to concurrent Observables |

Import operators from `rxjs`:

```typescript
import {
  map,
  tap,
  catchError,
  finalize,
  timeout,
} from 'rxjs';
```

Use these operators to build reusable request-response behavior.

# 🗁 Creating a Basic Interceptor

Create:

`common/interceptors/example.interceptor.ts`

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';

@Injectable()
export class ExampleInterceptor implements NestInterceptor {
  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    console.log('Before controller handler');

    return next.handle();
  }
}
```

This interceptor executes before the controller handler.

To observe the result after the handler executes, use an RxJS operator.

```typescript
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
} from '@nestjs/common';

import {
  map,
} from 'rxjs';

@Injectable()
export class ExampleInterceptor implements NestInterceptor {
  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    console.log('Before controller handler');

    return next.handle().pipe(
      map((data) => {
        console.log('After controller handler');

        return data;
      }),
    );
  }
}
```

The `map()` callback executes when the handler's Observable emits a value.

This is different from simply placing a log statement after `next.handle()`, because the handler execution is asynchronous.

# 🗁 Understanding Before and After Execution

Consider a controller:

```typescript
@Get('users')
findUsers() {
  console.log('Controller handler');

  return [
    {
      id: 1,
      name: 'Alice',
    },
  ];
}
```

An interceptor:

```typescript
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    console.log('Before handler');

    return next.handle().pipe(
      tap(() => {
        console.log('After handler');
      }),
    );
  }
}
```

Expected execution:

```text
Before handler
Controller handler
After handler
```

The interceptor wraps the controller execution.

# 🗁 Applying Interceptors to Routes

NestJS provides `@UseInterceptors()`.

You can apply interceptors at method, controller, or global level.

**Method-level interceptor**

```typescript
@Controller('users')
export class UsersController {
  @UseInterceptors(LoggingInterceptor)
  @Get()
  findAll() {
    return this.usersService.findAll();
  }
}
```

Only this route uses the interceptor.

**Controller-level interceptor**

```typescript
@Controller('users')
@UseInterceptors(LoggingInterceptor)
export class UsersController {
  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get(':id')
  findOne() {
    return this.usersService.findOne();
  }
}
```

All routes in the controller use the interceptor.

**Global interceptor**

Register an interceptor in `main.ts`:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalInterceptors(
    new LoggingInterceptor(),
  );

  await app.listen(3000);
}

bootstrap();
```

A global interceptor applies across the application.

However, interceptors instantiated manually with `new` cannot receive dependencies through NestJS dependency injection.

For interceptors that require injected services, register them using `APP_INTERCEPTOR`.

# 🗁 Registering Global Interceptors with Dependency Injection

Use `APP_INTERCEPTOR` from `@nestjs/core`.

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  APP_INTERCEPTOR,
} from '@nestjs/core';

import {
  LoggingInterceptor,
} from './common/interceptors/logging.interceptor';

@Module({
  providers: [
    {
      provide: APP_INTERCEPTOR,
      useClass: LoggingInterceptor,
    },
  ],
})
export class AppModule {}
```

This allows NestJS to instantiate the interceptor and inject its dependencies.

Example with a service:

```typescript
@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  constructor(
    private readonly logger: LoggerService,
  ) {}

  intercept(
    context: ExecutionContext,
    next: CallHandler,
  ) {
    this.logger.log('Request received');

    return next.handle();
  }
}
```

The `LoggerService` can be injected through the application's dependency injection system.

# 🗁 Understanding Interceptor Scope

Interceptors can be registered at different scopes.

| Scope | Registration | Coverage |
| --- | --- | --- |
| Method | `@UseInterceptors()` on a method | One route |
| Controller | `@UseInterceptors()` on a controller | Controller routes |
| Global | `APP_INTERCEPTOR` | Application-wide |
| Global | `app.useGlobalInterceptors()` | Application-wide |

Use method-level interceptors when behavior is specific to a route.

Use controller-level interceptors when multiple routes share the same behavior.

Use global interceptors for application-wide concerns such as logging, response formatting, and performance measurement.

# 🗁 Interceptor Execution Order

Interceptors execute in an inbound and outbound sequence.

When multiple interceptors are applied, the inbound execution order and outbound response-unwinding order are reversed.

Conceptually:

```text
Request
   |
   v
Interceptor A: Before
   |
   v
Interceptor B: Before
   |
   v
Controller Handler
   |
   v
Interceptor B: After
   |
   v
Interceptor A: After
   |
   v
Response
```

This wrapping behavior is important when composing logging, caching, transformation, and other interceptors.

# 🗁 Common Interceptor Use Cases

Interceptors are particularly useful for cross-cutting behavior.

Examples:

* Request logging.
* Response transformation.
* Execution-time measurement.
* Caching.
* Timeout enforcement.
* Error transformation.
* Data serialization.
* Observability.
* Request-response tracing.

Each interceptor should have a focused responsibility.

Avoid creating one large interceptor that handles unrelated application concerns.

# 🗁 Best Practices

* Keep interceptors focused on cross-cutting concerns.
* Use RxJS operators instead of assuming handler execution is synchronous.
* Use dependency injection when an interceptor depends on services.
* Prefer `APP_INTERCEPTOR` for dependency-injected global interceptors.
* Avoid logging passwords, access tokens, or other sensitive information.
* Preserve error behavior unless intentionally transforming errors.
* Avoid unnecessary response transformations.
* Be aware of interceptor execution order.
* Use `finalize()` for cleanup and completion-related timing.
* Test successful, failed, and asynchronous handler execution.
* Avoid performing expensive operations in every request interceptor.

# 🗁 Key Takeaways

* Interceptors wrap the execution of controller handlers.
* They can execute logic before and after a handler.
* `NestInterceptor` defines the interceptor contract.
* `ExecutionContext` provides execution information.
* `CallHandler` provides access to the next handler.
* `next.handle()` returns an Observable.
* RxJS operators process handler results.
* `@UseInterceptors()` applies interceptors to methods or controllers.
* `APP_INTERCEPTOR` registers dependency-injected global interceptors.
* Interceptors are useful for logging, transformation, caching, and performance monitoring.
* Inbound interceptor execution order is reversed when the response unwinds.

# 🗁 Practice Exercises

* Create a basic interceptor.
* Log messages before and after a controller handler.
* Apply an interceptor to a single route.
* Apply an interceptor to an entire controller.
* Register an interceptor globally.
* Inject a logging service into an interceptor.
* Use `tap()` to observe handler results.
* Use `map()` to transform response data.
* Use `finalize()` to perform cleanup.
* Measure controller execution time.
* Create a timeout interceptor.
* Test interceptor behavior when a handler throws an exception.

The objective is to understand how NestJS interceptors wrap request-response execution and provide reusable cross-cutting functionality.
