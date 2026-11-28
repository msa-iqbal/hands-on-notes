# NestJS Exception Filters

Exception filters are a NestJS feature used to handle exceptions and control how errors are returned to clients.

In a backend application, errors can occur in many places:

* Controllers.
* Services.
* Database operations.
* Authentication and authorization.
* Input validation.
* External API requests.
* File processing.
* Background operations.

Without centralized error handling, different parts of an application may return inconsistent error responses.

NestJS provides exception filters to handle exceptions in a structured and reusable way.

Exception filters allow developers to:

* Catch specific exceptions.
* Handle HTTP exceptions.
* Create custom error responses.
* Standardize API error structures.
* Log unexpected errors.
* Hide internal implementation details.
* Apply error-handling policies globally or to specific routes.

# 🗁 Understanding Exceptions

An exception represents an error condition that interrupts normal execution.

Consider a service that searches for a user:

```typescript
@Injectable()
export class UsersService {
  findOne(id: number) {
    const user = null;

    if (!user) {
      throw new Error('User not found');
    }

    return user;
  }
}
```

The service throws an exception when the requested user does not exist.

NestJS can propagate that exception through the request pipeline.

However, a generic JavaScript `Error` does not automatically communicate the intended HTTP status code.

For an HTTP API, it is usually better to throw an appropriate NestJS HTTP exception.

```typescript
import {
  NotFoundException,
} from '@nestjs/common';

throw new NotFoundException(
  'User not found',
);
```

NestJS provides built-in handling for its HTTP exceptions.

# 🗁 Understanding the Exception Handling Lifecycle

A simplified NestJS request lifecycle:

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
 Controller Handler
       |
       v
    Service
       |
       v
   Exception Occurs
       |
       v
 Exception Filters
       |
       v
  HTTP Error Response
```

Exception filters handle exceptions that propagate through the NestJS request pipeline.

They are separate from ordinary successful response transformations.

For example, an interceptor's RxJS `map()` operator normally transforms successful values. Exceptions follow the error channel and are handled through exception handling mechanisms such as exception filters.

# 🗁 Understanding NestJS Built-in Exception Handling

NestJS includes a built-in exception layer.

When an application throws an `HttpException`, NestJS handles it and generates an appropriate HTTP response.

Example:

```typescript
import {
  Controller,
  Get,
  NotFoundException,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne() {
    throw new NotFoundException(
      'User not found',
    );
  }
}
```

Example response:

```json
{
  "statusCode": 404,
  "message": "User not found",
  "error": "Not Found"
}
```

The exact response structure depends on the exception and any custom exception handling configured by the application.

For ordinary HTTP exceptions, a custom exception filter is not always necessary.

# 🗁 Understanding HttpException

`HttpException` is the base class for NestJS HTTP exceptions.

Example:

```typescript
import {
  HttpException,
  HttpStatus,
} from '@nestjs/common';

throw new HttpException(
  'Something went wrong',
  HttpStatus.BAD_REQUEST,
);
```

The constructor accepts:

* A response value.
* An HTTP status code.

You can also provide a structured response:

```typescript
throw new HttpException(
  {
    statusCode: 400,
    message: 'Invalid request',
    code: 'INVALID_REQUEST',
  },
  HttpStatus.BAD_REQUEST,
);
```

This is useful when an endpoint needs a specific error response structure.

# 🗁 Understanding Built-in HTTP Exceptions

NestJS provides several built-in HTTP exception classes.

| Exception | HTTP Status | Purpose |
| --- | ---: | --- |
| `BadRequestException` | 400 | Invalid request |
| `UnauthorizedException` | 401 | Authentication required or invalid |
| `ForbiddenException` | 403 | Access denied |
| `NotFoundException` | 404 | Resource not found |
| `NotAcceptableException` | 406 | Unsupported response representation |
| `RequestTimeoutException` | 408 | Request timeout |
| `ConflictException` | 409 | Resource conflict |
| `GoneException` | 410 | Resource no longer available |
| `PayloadTooLargeException` | 413 | Request payload too large |
| `UnsupportedMediaTypeException` | 415 | Unsupported content type |
| `UnprocessableEntityException` | 422 | Request content cannot be processed |
| `TooManyRequestsException` | 429 | Rate limit exceeded |
| `InternalServerErrorException` | 500 | Internal server error |
| `NotImplementedException` | 501 | Functionality not implemented |
| `BadGatewayException` | 502 | Invalid upstream response |
| `ServiceUnavailableException` | 503 | Service unavailable |
| `GatewayTimeoutException` | 504 | Upstream timeout |

Example:

```typescript
import {
  ConflictException,
  ForbiddenException,
  NotFoundException,
} from '@nestjs/common';

throw new NotFoundException(
  'Product not found',
);

throw new ForbiddenException(
  'You cannot access this resource',
);

throw new ConflictException(
  'Email address already exists',
);
```

Choose an HTTP status that accurately represents the failure.

# 🗁 Creating a Custom Exception Filter

A custom exception filter provides complete control over exception handling.

NestJS provides:

* `@Catch()` decorator.
* `ExceptionFilter` interface.
* `ArgumentsHost` class.

Create:

`common/filters/http-exception.filter.ts`

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
} from '@nestjs/common';

import {
  Request,
  Response,
} from 'express';

@Catch(HttpException)
export class HttpExceptionFilter
  implements ExceptionFilter {

  catch(
    exception: HttpException,
    host: ArgumentsHost,
  ) {
    const context = host.switchToHttp();

    const response = context.getResponse<Response>();

    const request = context.getRequest<Request>();

    const status = exception.getStatus();

    const exceptionResponse =
      exception.getResponse();

    response.status(status).json({
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      message: exceptionResponse,
    });
  }
}
```

This filter catches exceptions that extend `HttpException`.

# 🗁 Understanding the @Catch() Decorator

The `@Catch()` decorator determines which exceptions a filter handles.

Catch a specific exception:

```typescript
@Catch(NotFoundException)
```

Catch several exception types:

```typescript
@Catch(
  NotFoundException,
  ConflictException,
)
```

Catch all exceptions:

```typescript
@Catch()
```

A filter decorated with `@Catch()` and no exception types is a catch-all filter.

This is useful for centralized error handling, but a catch-all filter must handle unexpected exception types carefully.

# 🗁 Understanding ArgumentsHost

`ArgumentsHost` provides access to the execution arguments for the current request.

It supports different application contexts, including:

* HTTP.
* WebSockets.
* Microservices.

For HTTP applications:

```typescript
const context = host.switchToHttp();
```

Access the response:

```typescript
const response = context.getResponse();
```

Access the request:

```typescript
const request = context.getRequest();
```

This allows a filter to inspect request information and construct an appropriate error response.

# 🗁 Understanding HttpAdapterHost

NestJS supports different HTTP platform adapters, including Express and Fastify.

If a custom filter needs to work independently of the underlying HTTP platform, use `HttpAdapterHost`.

Create:

`common/filters/all-exceptions.filter.ts`

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
} from '@nestjs/common';

import {
  HttpAdapterHost,
} from '@nestjs/core';

@Catch()
export class AllExceptionsFilter
  implements ExceptionFilter {

  constructor(
    private readonly httpAdapterHost: HttpAdapterHost,
  ) {}

  catch(
    exception: unknown,
    host: ArgumentsHost,
  ) {
    const {
      httpAdapter,
    } = this.httpAdapterHost;

    const context = host.switchToHttp();

    const httpStatus =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const message =
      exception instanceof HttpException
        ? exception.getResponse()
        : 'Internal server error';

    const responseBody = {
      statusCode: httpStatus,
      timestamp: new Date().toISOString(),
      path: httpAdapter.getRequestUrl(
        context.getRequest(),
      ),
      message,
    };

    httpAdapter.reply(
      context.getResponse(),
      responseBody,
      httpStatus,
    );
  }
}
```

This approach avoids depending directly on Express or Fastify response methods.

For production use, unexpected exceptions should also be logged through an appropriate logging service.

Do not expose internal exception messages or stack traces to clients.

# 🗁 Handling Different Exception Types

A catch-all filter should distinguish expected HTTP exceptions from unexpected programming or infrastructure errors.

Example:

```typescript
if (exception instanceof HttpException) {
  const status = exception.getStatus();

  const response = exception.getResponse();

  // Handle expected HTTP exception.
} else {
  // Handle unexpected internal exception.
}
```

Expected HTTP errors may contain useful client-facing messages.

Unexpected errors may contain:

* Database connection details.
* Internal file paths.
* SQL statements.
* Credentials.
* Stack traces.
* Internal service information.

Return a generic message for unexpected errors and retain diagnostic information in protected server logs.

# 🗁 Registering an Exception Filter at Controller Level

Use `@UseFilters()` to apply a filter to a controller.

```typescript
import {
  Controller,
  Get,
  UseFilters,
} from '@nestjs/common';

import {
  HttpExceptionFilter,
} from './common/filters/http-exception.filter';

@Controller('users')
@UseFilters(HttpExceptionFilter)
export class UsersController {
  @Get()
  findAll() {
    throw new NotFoundException(
      'Users not found',
    );
  }
}
```

The filter applies to exceptions from the controller's routes.

# 🗁 Registering an Exception Filter at Method Level

A filter can also be applied to a specific route.

```typescript
@Get(':id')
@UseFilters(HttpExceptionFilter)
findOne() {
  throw new NotFoundException(
    'User not found',
  );
}
```

This is useful when only one endpoint requires specialized error handling.

# 🗁 Registering an Exception Filter Globally

A global exception filter handles exceptions across the HTTP application.

One approach is to register it in `main.ts`.

```typescript
async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalFilters(
    new HttpExceptionFilter(),
  );

  await app.listen(3000);
}

bootstrap();
```

This works for filters that do not require dependency injection through the NestJS container.

# 🗁 Registering a Global Filter with Dependency Injection

When a filter depends on services provided by NestJS, use `APP_FILTER`.

Example:

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  APP_FILTER,
} from '@nestjs/core';

import {
  AllExceptionsFilter,
} from './common/filters/all-exceptions.filter';

@Module({
  providers: [
    {
      provide: APP_FILTER,
      useClass: AllExceptionsFilter,
    },
  ],
})
export class AppModule {}
```

NestJS creates the filter through its dependency injection container.

This is the preferred approach when a global filter requires injected dependencies.

# 🗁 Understanding Filter Scope

Exception filters can be applied at different levels.

| Scope | Registration | Coverage |
| --- | --- | --- |
| Method | `@UseFilters()` on a route | One route |
| Controller | `@UseFilters()` on a controller | Controller routes |
| Global | `useGlobalFilters()` | Application-wide HTTP scope |
| Global with DI | `APP_FILTER` | Application-wide through NestJS DI |

A more specific filter can handle an exception before a broader filter.

Choose the narrowest scope that satisfies the application's requirements.

# 🗁 Understanding Exception Filters and Interceptors

Exception filters and interceptors have different responsibilities.

| Interceptors | Exception Filters |
| --- | --- |
| Wrap handler execution | Handle propagated exceptions |
| Transform successful results | Construct error responses |
| Measure execution time | Handle error logging and formatting |
| Implement caching | Map exceptions to HTTP responses |
| Use `CallHandler` | Use `ArgumentsHost` |
| Implement `NestInterceptor` | Implement `ExceptionFilter` |

An interceptor can observe errors using RxJS operators such as `catchError()`.

However, exception filters provide a dedicated mechanism for constructing HTTP error responses.

Use the appropriate feature for each responsibility.

# 🗁 Understanding Exception Filters and Middleware

Middleware executes before the route handler pipeline.

Exception filters handle exceptions that propagate through the NestJS request pipeline.

For example:

```text
Request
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

Errors occurring inside middleware are outside the ordinary NestJS route-handler exception-filter lifecycle.

Handle middleware errors using middleware-level error handling appropriate to the underlying HTTP adapter.

# 🗁 Best Practices

* Use built-in HTTP exceptions for common API failures.
* Create custom filters for application-specific error handling.
* Use `@Catch()` to define the exception types a filter handles.
* Prefer `APP_FILTER` when global filters require dependency injection.
* Use `HttpAdapterHost` when platform-independent HTTP handling is needed.
* Return consistent error response structures.
* Log unexpected exceptions securely.
* Never expose stack traces or sensitive internal details to clients.
* Preserve meaningful HTTP status codes.
* Separate error logging from client-facing error formatting.
* Avoid duplicating exception handling logic across controllers.
* Test expected and unexpected exception scenarios.
* Keep HTTP, WebSocket, and microservice exception handling appropriate to their respective contexts.

# 🗁 Key Takeaways

* Exception filters centralize exception handling in NestJS.
* NestJS automatically handles built-in `HttpException` instances.
* `@Catch()` specifies which exceptions a filter handles.
* `ExceptionFilter` defines the filter contract.
* `ArgumentsHost` provides access to the current execution context.
* `HttpAdapterHost` supports platform-independent HTTP response handling.
* Filters can be registered at method, controller, or global scope.
* `APP_FILTER` supports dependency injection for global filters.
* Unexpected errors should produce generic client responses.
* Exception filters and interceptors have different responsibilities.
* Middleware errors require middleware-level handling.

# 🗁 Practice Exercises

* Throw a `NotFoundException` from a controller.
* Create a custom filter for `HttpException`.
* Use `@Catch()` to handle multiple exception types.
* Create a catch-all exception filter.
* Access request and response objects through `ArgumentsHost`.
* Implement a platform-independent filter with `HttpAdapterHost`.
* Apply a filter to one route.
* Apply a filter to an entire controller.
* Register a global filter using `APP_FILTER`.
* Standardize error response structures.
* Log unexpected exceptions without exposing sensitive details.
* Test 400, 401, 403, 404, and 500 responses.
* Verify that unexpected errors return safe client-facing messages.

The objective is to build a centralized and reliable error-handling architecture using NestJS exception filters.
