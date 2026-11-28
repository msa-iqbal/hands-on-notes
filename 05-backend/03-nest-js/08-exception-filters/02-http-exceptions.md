# NestJS HTTP Exceptions

HTTP exceptions represent errors that occur while processing HTTP requests.

In a backend application, different situations require different HTTP status codes.

For example:

* A client sends invalid data.
* A user is not authenticated.
* An authenticated user lacks permission.
* A requested resource does not exist.
* A database operation creates a conflict.
* An external service becomes unavailable.
* An unexpected server error occurs.

NestJS provides built-in HTTP exception classes to represent these situations.

These exceptions integrate with NestJS's built-in exception handling system and allow applications to return appropriate HTTP status codes and error messages.

# 🗁 Understanding HttpException

`HttpException` is the base class for NestJS HTTP exceptions.

Import it from `@nestjs/common`.

```typescript
import {
  HttpException,
  HttpStatus,
} from '@nestjs/common';
```

Create an exception:

```typescript
throw new HttpException(
  'Something went wrong',
  HttpStatus.BAD_REQUEST,
);
```

The constructor accepts:

* `response`: The response body or message.
* `status`: The HTTP status code.

Example response:

```json
{
  "statusCode": 400,
  "message": "Something went wrong"
}
```

The exact response representation depends on the exception response and the application's exception handling configuration.

# 🗁 Understanding HttpStatus

NestJS provides the `HttpStatus` enum to represent standard HTTP status codes.

Example:

```typescript
import {
  HttpStatus,
} from '@nestjs/common';

console.log(HttpStatus.OK);
console.log(HttpStatus.CREATED);
console.log(HttpStatus.BAD_REQUEST);
console.log(HttpStatus.NOT_FOUND);
console.log(HttpStatus.INTERNAL_SERVER_ERROR);
```

Output:

```text
200
201
400
404
500
```

Using `HttpStatus` makes code more readable than repeatedly writing numeric status codes.

Example:

```typescript
throw new HttpException(
  'Invalid request',
  HttpStatus.BAD_REQUEST,
);
```

# 🗁 Understanding Built-in HTTP Exceptions

NestJS provides specialized exception classes for common HTTP error conditions.

| Exception | Status | Meaning |
| --- | ---: | --- |
| `BadRequestException` | 400 | Invalid request |
| `UnauthorizedException` | 401 | Authentication is required or invalid |
| `ForbiddenException` | 403 | Access is not permitted |
| `NotFoundException` | 404 | Resource does not exist |
| `NotAcceptableException` | 406 | Requested response format is not acceptable |
| `RequestTimeoutException` | 408 | Request processing timed out |
| `ConflictException` | 409 | Request conflicts with current resource state |
| `GoneException` | 410 | Resource is no longer available |
| `PayloadTooLargeException` | 413 | Request payload exceeds the allowed size |
| `UnsupportedMediaTypeException` | 415 | Request media type is unsupported |
| `UnprocessableEntityException` | 422 | Request content cannot be processed |
| `TooManyRequestsException` | 429 | Request rate limit exceeded |
| `InternalServerErrorException` | 500 | Unexpected server error |
| `NotImplementedException` | 501 | Functionality is not implemented |
| `BadGatewayException` | 502 | Invalid response from an upstream server |
| `ServiceUnavailableException` | 503 | Service is temporarily unavailable |
| `GatewayTimeoutException` | 504 | Upstream server did not respond in time |

These classes provide meaningful names for common error conditions.

# 🗁 Handling BadRequestException

`BadRequestException` represents an invalid client request.

Common situations include:

* Missing required fields.
* Invalid request parameters.
* Incorrect data formats.
* Invalid business input.

Example:

```typescript
import {
  BadRequestException,
  Controller,
  Get,
  Query,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  findAll(
    @Query('age') age: string,
  ) {
    const parsedAge = Number(age);

    if (
      !Number.isInteger(parsedAge) ||
      parsedAge < 0
    ) {
      throw new BadRequestException(
        'Age must be a valid non-negative integer',
      );
    }

    return {
      age: parsedAge,
    };
  }
}
```

Request:

```http
GET /users?age=invalid
```

Response:

```json
{
  "statusCode": 400,
  "message": "Age must be a valid non-negative integer",
  "error": "Bad Request"
}
```

For larger applications, use validation pipes and DTOs rather than manually validating every controller parameter.

# 🗁 Handling UnauthorizedException

`UnauthorizedException` represents an authentication failure.

Typical situations include:

* Missing authentication credentials.
* Invalid access tokens.
* Expired authentication credentials.
* Invalid session information.

Example:

```typescript
import {
  UnauthorizedException,
} from '@nestjs/common';

if (!user) {
  throw new UnauthorizedException(
    'Authentication required',
  );
}
```

Response status:

```http
401 Unauthorized
```

A 401 response indicates that valid authentication credentials are required.

# 🗁 Handling ForbiddenException

`ForbiddenException` represents an authorization failure.

The user is authenticated but does not have permission to perform the requested operation.

Example:

```typescript
import {
  ForbiddenException,
} from '@nestjs/common';

if (user.role !== 'admin') {
  throw new ForbiddenException(
    'You do not have permission to delete users',
  );
}
```

Response status:

```http
403 Forbidden
```

The distinction between 401 and 403 is important:

| Status | Meaning |
| --- | --- |
| 401 | Authentication is missing or invalid |
| 403 | Authentication may be valid, but access is denied |

# 🗁 Handling NotFoundException

`NotFoundException` represents a resource that does not exist.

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
      throw new NotFoundException(
        `User with ID ${id} not found`,
      );
    }

    return user;
  }
}
```

Response status:

```http
404 Not Found
```

Use this exception when a requested resource cannot be found.

# 🗁 Handling ConflictException

`ConflictException` represents a conflict with the current state of a resource.

Common examples include:

* Duplicate email addresses.
* Duplicate usernames.
* Unique database constraint violations.
* Invalid state transitions.

Example:

```typescript
import {
  ConflictException,
  Injectable,
} from '@nestjs/common';

@Injectable()
export class UsersService {
  async create(email: string) {
    const existingUser =
      await this.findByEmail(email);

    if (existingUser) {
      throw new ConflictException(
        'Email address already exists',
      );
    }

    return this.saveUser(email);
  }

  private async findByEmail(email: string) {
    return null;
  }

  private async saveUser(email: string) {
    return {
      email,
    };
  }
}
```

Response status:

```http
409 Conflict
```

The database should also enforce uniqueness when duplicate records are not allowed. An application-level check alone cannot prevent concurrent requests from creating duplicates.

# 🗁 Handling UnprocessableEntityException

`UnprocessableEntityException` represents a request whose content is understood but cannot be processed.

For example, the request may contain structurally valid data that violates application rules.

```typescript
import {
  UnprocessableEntityException,
} from '@nestjs/common';

if (startDate >= endDate) {
  throw new UnprocessableEntityException(
    'Start date must be earlier than end date',
  );
}
```

Response status:

```http
422 Unprocessable Entity
```

This status is commonly used for semantic validation failures.

# 🗁 Handling TooManyRequestsException

`TooManyRequestsException` represents a client that has exceeded an allowed request rate.

Example:

```typescript
import {
  TooManyRequestsException,
} from '@nestjs/common';

if (requestCount > requestLimit) {
  throw new TooManyRequestsException(
    'Too many requests',
  );
}
```

Response status:

```http
429 Too Many Requests
```

For production applications, use a proper rate-limiting mechanism rather than implementing request counting independently inside every controller.

# 🗁 Handling InternalServerErrorException

`InternalServerErrorException` represents an unexpected server-side failure.

Example:

```typescript
import {
  InternalServerErrorException,
} from '@nestjs/common';

try {
  await this.usersService.createUser(data);
} catch {
  throw new InternalServerErrorException(
    'Unable to create user',
  );
}
```

Response status:

```http
500 Internal Server Error
```

Do not expose database errors, stack traces, credentials, or internal implementation details in client-facing messages.

Also, avoid catching every exception and converting it to a 500 response without considering its original meaning. Doing so can hide useful HTTP errors.

# 🗁 Creating Custom HTTP Exception Responses

NestJS exceptions can return structured response bodies.

Example:

```typescript
throw new HttpException(
  {
    statusCode: 400,
    errorCode: 'INVALID_EMAIL',
    message: 'Email address is invalid',
    details: {
      field: 'email',
    },
  },
  HttpStatus.BAD_REQUEST,
);
```

Example response:

```json
{
  "statusCode": 400,
  "errorCode": "INVALID_EMAIL",
  "message": "Email address is invalid",
  "details": {
    "field": "email"
  }
}
```

Structured responses are useful when frontend applications need predictable error codes.

# 🗁 Creating a Custom HTTP Exception Class

For reusable business errors, create a custom exception class.

Example:

```typescript
import {
  HttpException,
  HttpStatus,
} from '@nestjs/common';

export class EmailAlreadyExistsException
  extends HttpException {

  constructor() {
    super(
      {
        statusCode: HttpStatus.CONFLICT,
        code: 'EMAIL_ALREADY_EXISTS',
        message: 'Email address already exists',
      },
      HttpStatus.CONFLICT,
    );
  }
}
```

Use it inside a service:

```typescript
if (existingUser) {
  throw new EmailAlreadyExistsException();
}
```

This keeps business-specific exception definitions reusable.

# 🗁 Organizing Custom Exceptions

A growing application may have several custom exception classes.

A possible structure:

```text
src/
├── common/
│   └── exceptions/
│       ├── email-already-exists.exception.ts
│       ├── insufficient-balance.exception.ts
│       ├── resource-locked.exception.ts
│       └── invalid-state.exception.ts
│
├── users/
├── payments/
└── orders/
```

Keep shared exceptions in a common location.

Domain-specific exceptions can also live inside their respective feature modules when they are not useful elsewhere.

# 🗁 Understanding Exception Messages

Exception messages should explain what happened without exposing sensitive information.

Good examples:

```typescript
throw new NotFoundException(
  'User not found',
);

throw new ConflictException(
  'Email address already exists',
);

throw new UnauthorizedException(
  'Invalid authentication credentials',
);
```

Avoid exposing implementation details:

```typescript
// Avoid returning internal database details.
throw new InternalServerErrorException(
  databaseError.message,
);
```

Detailed diagnostic information belongs in protected application logs.

# 🗁 Understanding HTTP Exceptions and Validation Pipes

Validation pipes can automatically reject invalid request data.

Example DTO:

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
} from 'class-validator';

export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

Configure validation globally:

```typescript
import {
  ValidationPipe,
} from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  );

  await app.listen(3000);
}

bootstrap();
```

When validation fails, NestJS normally generates a `BadRequestException`.

A custom `exceptionFactory` can customize validation error responses.

```typescript
new ValidationPipe({
  exceptionFactory: (errors) => {
    return new BadRequestException({
      message: 'Validation failed',
      errors,
    });
  },
});
```

This allows validation failures to follow a consistent API error format.

# 🗁 Handling Exceptions in Asynchronous Operations

Database queries and external API requests often use asynchronous operations.

Exceptions thrown inside an asynchronous function become rejected Promises.

NestJS can propagate rejected Promises returned by controller handlers.

Example:

```typescript
@Get(':id')
async findOne(
  @Param('id') id: string,
) {
  const user = await this.usersService.findOne(id);

  if (!user) {
    throw new NotFoundException(
      'User not found',
    );
  }

  return user;
}
```

The exception propagates through NestJS's request pipeline and is handled by its exception layer.

When catching an error manually, preserve its meaning where appropriate.

```typescript
try {
  return await this.usersService.findOne(id);
} catch (error) {
  if (error instanceof HttpException) {
    throw error;
  }

  throw new InternalServerErrorException(
    'Unable to retrieve user',
  );
}
```

Do not automatically convert every error into a generic exception if the original exception already represents a meaningful HTTP failure.

# 🗁 Understanding Exception Cause

A custom exception can preserve the underlying cause of an error.

This is useful when translating lower-level failures into application-level exceptions.

Example:

```typescript
throw new HttpException(
  'Unable to process payment',
  HttpStatus.BAD_GATEWAY,
  {
    cause: originalError,
  },
);
```

The `cause` property helps retain diagnostic context without returning the underlying error to the client.

This is particularly useful when wrapping database or external service errors.

# 🗁 Best Practices

* Use the most appropriate HTTP exception for each failure.
* Distinguish authentication failures from authorization failures.
* Use `HttpStatus` instead of unexplained numeric status codes.
* Create custom exception classes for reusable business errors.
* Keep error messages useful but safe.
* Preserve meaningful exceptions when catching errors.
* Avoid exposing database errors and stack traces.
* Use validation pipes for request validation.
* Use structured error codes when frontend applications need machine-readable errors.
* Enforce important constraints at the database level.
* Preserve the original error as a cause when wrapping lower-level failures.
* Test HTTP status codes and error response structures.

# 🗁 Key Takeaways

* `HttpException` is the base class for NestJS HTTP exceptions.
* `HttpStatus` provides named HTTP status codes.
* NestJS includes built-in exceptions for common HTTP failures.
* `BadRequestException` represents invalid requests.
* `UnauthorizedException` represents authentication failures.
* `ForbiddenException` represents authorization failures.
* `NotFoundException` represents missing resources.
* `ConflictException` represents resource conflicts.
* `UnprocessableEntityException` represents semantic processing failures.
* `TooManyRequestsException` represents rate-limit violations.
* `InternalServerErrorException` represents unexpected server errors.
* Custom exception classes make business errors reusable.
* Validation pipes can generate HTTP exceptions automatically.
* Exception causes preserve diagnostic context.

# 🗁 Practice Exercises

* Throw a `BadRequestException` for invalid input.
* Implement authentication errors using `UnauthorizedException`.
* Implement authorization errors using `ForbiddenException`.
* Return `NotFoundException` when a resource does not exist.
* Handle duplicate email addresses with `ConflictException`.
* Implement a semantic validation error using `UnprocessableEntityException`.
* Simulate a rate-limit failure using `TooManyRequestsException`.
* Create a custom exception class for duplicate usernames.
* Create a structured error response with a machine-readable error code.
* Configure a custom validation exception factory.
* Preserve an underlying exception using the `cause` option.
* Write tests that verify HTTP status codes and response bodies.

The objective is to use NestJS HTTP exceptions to build predictable, meaningful, and secure API error responses.
