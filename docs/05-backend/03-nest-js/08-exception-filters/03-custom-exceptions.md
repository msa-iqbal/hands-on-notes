# NestJS Custom Exceptions

Custom exceptions allow developers to represent application-specific errors using reusable exception classes.

NestJS provides built-in HTTP exceptions such as:

* `BadRequestException`
* `UnauthorizedException`
* `ForbiddenException`
* `NotFoundException`
* `ConflictException`
* `InternalServerErrorException`

These exceptions cover common HTTP error scenarios.

However, real-world applications often have domain-specific errors that require more descriptive names and consistent response structures.

For example:

* A user account is already registered.
* An order cannot be cancelled.
* An account has insufficient balance.
* A payment transaction has failed.
* A product is out of stock.
* A resource is locked.
* A subscription has expired.

Instead of repeatedly constructing generic HTTP exceptions, you can create custom exception classes that represent these situations.

Custom exceptions improve:

* Code readability.
* Error consistency.
* Reusability.
* Domain-specific error handling.
* Testing and debugging.
* Separation of business logic from HTTP response formatting.

# 🗁 Understanding Custom Exceptions

A custom exception is a class that represents a specific error condition.

Consider a user registration operation.

```typescript
async createUser(email: string) {
  const existingUser =
    await this.usersRepository.findByEmail(email);

  if (existingUser) {
    throw new ConflictException(
      'Email already exists',
    );
  }

  return this.usersRepository.create({
    email,
  });
}
```

This works, but the error is represented using a generic `ConflictException`.

A custom exception makes the intention clearer.

```typescript
throw new EmailAlreadyExistsException();
```

The exception name communicates exactly what happened.

# 🗁 Creating a Custom Exception Class

Custom HTTP exceptions can extend NestJS's `HttpException` class.

Create:

`common/exceptions/email-already-exists.exception.ts`

```typescript
import {
  ConflictException,
} from '@nestjs/common';

export class EmailAlreadyExistsException
  extends ConflictException {

  constructor() {
    super('Email address already exists');
  }
}
```

This class inherits the HTTP status code and exception behavior from `ConflictException`.

Use it inside a service:

```typescript
@Injectable()
export class UsersService {
  async createUser(email: string) {
    const existingUser =
      await this.usersRepository.findByEmail(email);

    if (existingUser) {
      throw new EmailAlreadyExistsException();
    }

    return this.usersRepository.create({
      email,
    });
  }
}
```

The service now communicates the business error through a meaningful exception class.

# 🗁 Extending HttpException Directly

You can also extend `HttpException` when you need complete control over the response structure and status code.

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

Example response:

```json
{
  "statusCode": 409,
  "code": "EMAIL_ALREADY_EXISTS",
  "message": "Email address already exists"
}
```

Extending `HttpException` directly is useful when a custom exception needs a specific machine-readable error code or structured response.

# 🗁 Creating a Reusable Base Exception

Applications with many custom exceptions can introduce a shared base exception.

This helps standardize error codes and response structures.

Create:

`common/exceptions/base-api.exception.ts`

```typescript
import {
  HttpException,
  HttpStatus,
} from '@nestjs/common';

export interface ApiExceptionResponse {
  statusCode: number;
  code: string;
  message: string;
}

export class BaseApiException
  extends HttpException {

  constructor(
    code: string,
    message: string,
    status: HttpStatus,
  ) {
    const response: ApiExceptionResponse = {
      statusCode: status,
      code,
      message,
    };

    super(response, status);
  }
}
```

The base exception provides a consistent response structure.

Create a specialized exception:

`common/exceptions/email-already-exists.exception.ts`

```typescript
import {
  HttpStatus,
} from '@nestjs/common';

import {
  BaseApiException,
} from './base-api.exception';

export class EmailAlreadyExistsException
  extends BaseApiException {

  constructor() {
    super(
      'EMAIL_ALREADY_EXISTS',
      'Email address already exists',
      HttpStatus.CONFLICT,
    );
  }
}
```

Now other exceptions can reuse the same base class.

# 🗁 Creating Multiple Domain Exceptions

A typical application may require several custom exceptions.

**Insufficient balance exception**

```typescript
import {
  HttpStatus,
} from '@nestjs/common';

import {
  BaseApiException,
} from './base-api.exception';

export class InsufficientBalanceException
  extends BaseApiException {

  constructor() {
    super(
      'INSUFFICIENT_BALANCE',
      'Account balance is insufficient',
      HttpStatus.CONFLICT,
    );
  }
}
```

**Product out-of-stock exception**

```typescript
import {
  HttpStatus,
} from '@nestjs/common';

import {
  BaseApiException,
} from './base-api.exception';

export class ProductOutOfStockException
  extends BaseApiException {

  constructor() {
    super(
      'PRODUCT_OUT_OF_STOCK',
      'Product is currently unavailable',
      HttpStatus.CONFLICT,
    );
  }
}
```

**Order cancellation exception**

```typescript
import {
  HttpStatus,
} from '@nestjs/common';

import {
  BaseApiException,
} from './base-api.exception';

export class OrderCannotBeCancelledException
  extends BaseApiException {

  constructor() {
    super(
      'ORDER_CANNOT_BE_CANCELLED',
      'This order cannot be cancelled',
      HttpStatus.CONFLICT,
    );
  }
}
```

Each exception represents a specific business condition.

Choose HTTP status codes according to the API's semantics. A business rule failure may use `409 Conflict` or `422 Unprocessable Entity`, depending on the situation.

# 🗁 Understanding Domain Exceptions

Domain exceptions represent failures in business rules rather than failures specific to HTTP.

For example, consider a payment system.

```typescript
export class InsufficientBalanceError
  extends Error {

  constructor() {
    super('Account balance is insufficient');

    this.name = 'InsufficientBalanceError';
  }
}
```

This exception does not depend on NestJS or HTTP.

It can be thrown from a domain service:

```typescript
export class Account {
  withdraw(amount: number) {
    if (amount > this.balance) {
      throw new InsufficientBalanceError();
    }

    this.balance -= amount;
  }

  constructor(
    private balance: number,
  ) {}
}
```

A separate application or HTTP layer can translate this domain exception into an HTTP exception.

```typescript
try {
  return await this.paymentService.transfer(data);
} catch (error) {
  if (error instanceof InsufficientBalanceError) {
    throw new InsufficientBalanceException();
  }

  throw error;
}
```

This separation is useful in applications that follow domain-driven design or clean architecture.

The domain layer should not need to know about HTTP status codes.

# 🗁 Domain Exceptions vs HTTP Exceptions

These exception types have different responsibilities.

| Domain Exception | HTTP Exception |
| --- | --- |
| Represents a business rule failure | Represents an HTTP error |
| Independent of HTTP | Specific to HTTP |
| Can be used by different application interfaces | Primarily used by HTTP request handlers |
| Usually extends JavaScript `Error` | Usually extends NestJS `HttpException` |
| Translated by an application boundary | Handled by NestJS HTTP exception handling |

For example, an insufficient balance error could be translated differently depending on the application interface:

* HTTP API: return an appropriate 409 or 422 response.
* GraphQL: return a structured GraphQL error.
* Message consumer: report a domain-specific processing failure.
* Background job: mark the operation as failed or retryable according to its semantics.

This keeps business rules independent of delivery mechanisms.

# 🗁 Adding Dynamic Exception Properties

Sometimes an exception needs additional information.

For example, an insufficient balance error may include the required amount and current balance.

Create:

```typescript
import {
  ConflictException,
} from '@nestjs/common';

export class InsufficientBalanceException
  extends ConflictException {

  constructor(
    required: number,
    available: number,
  ) {
    super({
      statusCode: 409,
      code: 'INSUFFICIENT_BALANCE',
      message: 'Account balance is insufficient',
      details: {
        required,
        available,
      },
    });
  }
}
```

Use it:

```typescript
if (amount > account.balance) {
  throw new InsufficientBalanceException(
    amount,
    account.balance,
  );
}
```

Example response:

```json
{
  "statusCode": 409,
  "code": "INSUFFICIENT_BALANCE",
  "message": "Account balance is insufficient",
  "details": {
    "required": 500,
    "available": 300
  }
}
```

Only expose additional information that clients are authorized to see.

For example, never include internal database identifiers, sensitive account information, or security-related implementation details unnecessarily.

# 🗁 Creating an Error Code Convention

Machine-readable error codes allow frontend applications and other API consumers to identify specific errors without depending on message text.

Example:

```typescript
export enum ApiErrorCode {
  EMAIL_ALREADY_EXISTS = 'EMAIL_ALREADY_EXISTS',
  USER_NOT_FOUND = 'USER_NOT_FOUND',
  INVALID_CREDENTIALS = 'INVALID_CREDENTIALS',
  INSUFFICIENT_BALANCE = 'INSUFFICIENT_BALANCE',
  PRODUCT_OUT_OF_STOCK = 'PRODUCT_OUT_OF_STOCK',
  ORDER_CANNOT_BE_CANCELLED = 'ORDER_CANNOT_BE_CANCELLED',
}
```

Use an error code in a custom exception:

```typescript
throw new BaseApiException(
  ApiErrorCode.USER_NOT_FOUND,
  'User not found',
  HttpStatus.NOT_FOUND,
);
```

A frontend application can handle the error code:

```typescript
switch (error.response?.data?.code) {
  case 'EMAIL_ALREADY_EXISTS':
    showEmailError();
    break;

  case 'INVALID_CREDENTIALS':
    showLoginError();
    break;

  default:
    showGenericError();
}
```

Error codes should remain stable even when human-readable messages change.

# 🗁 Organizing Custom Exceptions

A possible project structure:

```text
src/
├── common/
│   └── exceptions/
│       ├── base-api.exception.ts
│       ├── api-error-code.enum.ts
│       └── index.ts
│
├── users/
│   └── exceptions/
│       ├── email-already-exists.exception.ts
│       └── user-not-found.exception.ts
│
├── payments/
│   └── exceptions/
│       ├── insufficient-balance.exception.ts
│       └── payment-failed.exception.ts
│
├── products/
│   └── exceptions/
│       └── product-out-of-stock.exception.ts
│
└── orders/
    └── exceptions/
        └── order-cannot-be-cancelled.exception.ts
```

Shared exceptions belong in the common directory.

Feature-specific exceptions can remain inside their respective modules.

Avoid creating a large collection of custom exception classes for errors that are already adequately represented by built-in exceptions.

# 🗁 Using Custom Exceptions with Exception Filters

Custom HTTP exceptions can be handled by existing exception filters.

For example:

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
} from '@nestjs/common';

@Catch(HttpException)
export class ApiExceptionFilter
  implements ExceptionFilter {

  catch(
    exception: HttpException,
    host: ArgumentsHost,
  ) {
    const context = host.switchToHttp();

    const response = context.getResponse();

    const status = exception.getStatus();

    response.status(status).json(
      exception.getResponse(),
    );
  }
}
```

Because custom HTTP exceptions extend `HttpException`, this filter can handle them without requiring a separate filter for every custom exception.

A filter can also normalize the response structure, add timestamps, or attach request identifiers.

# 🗁 Translating Domain Exceptions with Filters

A centralized exception filter can translate domain exceptions into HTTP responses.

Example:

```typescript
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpStatus,
} from '@nestjs/common';

import {
  HttpAdapterHost,
} from '@nestjs/core';

@Catch(InsufficientBalanceError)
export class DomainExceptionFilter
  implements ExceptionFilter {

  constructor(
    private readonly adapterHost: HttpAdapterHost,
  ) {}

  catch(
    exception: InsufficientBalanceError,
    host: ArgumentsHost,
  ) {
    const {
      httpAdapter,
    } = this.adapterHost;

    const context = host.switchToHttp();

    const response = {
      statusCode: HttpStatus.CONFLICT,
      code: 'INSUFFICIENT_BALANCE',
      message: exception.message,
    };

    httpAdapter.reply(
      context.getResponse(),
      response,
      HttpStatus.CONFLICT,
    );
  }
}
```

Register this filter where appropriate.

This approach keeps HTTP translation separate from the domain logic.

For a large application, a global filter can centralize translations for multiple domain exceptions.

# 🗁 Understanding Exception Causes

When an exception wraps another error, preserving the original cause can help debugging.

Example:

```typescript
try {
  await this.paymentGateway.charge(data);
} catch (error) {
  throw new PaymentFailedException({
    cause: error,
  });
}
```

The custom exception can accept the cause:

```typescript
import {
  HttpException,
  HttpStatus,
} from '@nestjs/common';

export class PaymentFailedException
  extends HttpException {

  constructor(options?: {
    cause?: unknown;
  }) {
    super(
      {
        code: 'PAYMENT_FAILED',
        message: 'Payment could not be completed',
      },
      HttpStatus.BAD_GATEWAY,
      options,
    );
  }
}
```

The original error remains available for server-side diagnostics.

The client receives only the safe, application-level message.

# 🗁 Testing Custom Exceptions

Custom exceptions should be tested to verify their status codes and response structures.

Example:

```typescript
describe('EmailAlreadyExistsException', () => {
  it('should return conflict status', () => {
    const exception =
      new EmailAlreadyExistsException();

    expect(exception.getStatus()).toBe(409);
  });

  it('should return the expected error code', () => {
    const exception =
      new EmailAlreadyExistsException();

    expect(exception.getResponse()).toEqual({
      statusCode: 409,
      code: 'EMAIL_ALREADY_EXISTS',
      message: 'Email address already exists',
    });
  });
});
```

You should also test how services use these exceptions.

Example:

```typescript
describe('UsersService', () => {
  it('should throw when email already exists', async () => {
    usersRepository.findByEmail.mockResolvedValue({
      id: 1,
      email: 'alice@example.com',
    });

    await expect(
      usersService.createUser('alice@example.com'),
    ).rejects.toBeInstanceOf(
      EmailAlreadyExistsException,
    );
  });
});
```

These tests verify both the exception definition and the business behavior that triggers it.

# 🗁 Best Practices

* Use built-in HTTP exceptions for common HTTP errors.
* Create custom exceptions for meaningful application-specific errors.
* Keep domain exceptions independent of HTTP when following clean architecture.
* Use a shared base exception when many HTTP exceptions require a consistent structure.
* Define stable machine-readable error codes.
* Keep client-facing messages safe and understandable.
* Preserve original error causes for debugging.
* Avoid exposing sensitive information in exception details.
* Translate domain errors at the application or delivery boundary.
* Use exception filters to centralize error response formatting.
* Keep custom exceptions organized by feature.
* Test exception status codes, error codes, and response bodies.
* Avoid unnecessary custom exception classes that duplicate built-in behavior.

# 🗁 Key Takeaways

* Custom exceptions represent specific application errors.
* Custom HTTP exceptions can extend `HttpException` or specialized built-in exceptions.
* A reusable base exception can standardize error response structures.
* Domain exceptions represent business rule failures independently of HTTP.
* Application boundaries can translate domain exceptions into HTTP exceptions.
* Machine-readable error codes make frontend error handling more reliable.
* Dynamic exception properties can provide useful error details.
* Exception filters can handle custom HTTP exceptions.
* Exception causes preserve underlying diagnostic information.
* Unit tests verify custom exception behavior and business rules.

# 🗁 Practice Exercises

* Create an `EmailAlreadyExistsException`.
* Create a `UserNotFoundException`.
* Build a reusable `BaseApiException`.
* Define an `ApiErrorCode` enum.
* Create an `InsufficientBalanceException`.
* Create a `ProductOutOfStockException`.
* Implement a domain exception independent of NestJS.
* Translate a domain exception into an HTTP exception.
* Add dynamic details to a custom exception.
* Preserve an underlying error using the `cause` option.
* Handle custom exceptions through a global exception filter.
* Write unit tests for custom exception classes.
* Test services that throw domain-specific exceptions.
* Build a consistent error response convention across multiple modules.

The objective is to build a reusable exception architecture that separates business errors from HTTP concerns while maintaining consistent and secure API error responses.
