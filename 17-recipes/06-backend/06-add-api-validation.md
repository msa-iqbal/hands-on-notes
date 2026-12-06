# Add API Validation to a NestJS API

API validation ensures that incoming requests contain valid, well-formed, and acceptable data before application logic processes them.

Without validation, APIs may receive:

* Missing required properties.
* Incorrect data types.
* Invalid email addresses.
* Unexpected fields.
* Values outside permitted ranges.
* Malformed identifiers.
* Potentially dangerous or unexpected input.

NestJS provides a validation system built around:

* **DTOs (Data Transfer Objects):** Define request data structures.
* **class-validator:** Apply validation rules through decorators.
* **class-transformer:** Transform plain objects into class instances.
* **ValidationPipe:** Execute validation before controller methods.
* **Custom pipes:** Implement application-specific validation logic.
* **Exception filters:** Standardize validation error responses.

This recipe configures global validation, creates reusable DTOs, validates query parameters and route identifiers, implements custom validation, and tests invalid requests.

# 🗁 Prerequisites

Required tools and knowledge:

| Requirement | Purpose |
|---|---|
| Node.js 20+ | Runtime |
| NestJS | Backend framework |
| TypeScript | Application language |
| npm | Package management |
| class-validator | Validation decorators |
| class-transformer | Object transformation |
| Postman or curl | API testing |

A working NestJS project is assumed.

# 🗁 Install Validation Dependencies

Install the validation packages:

```bash
npm install class-validator class-transformer
```

These packages provide the decorators and transformation functionality used by NestJS validation pipes.

Package responsibilities:

| Package | Purpose |
|---|---|
| `class-validator` | Defines and executes validation rules |
| `class-transformer` | Converts plain objects into class instances |
| `@nestjs/common` | Provides `ValidationPipe` and other NestJS utilities |

# 🗁 Understand DTO Validation

A Data Transfer Object defines the expected structure of data exchanged between an API client and the server.

For example, a registration request might require:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePass123"
}
```

A DTO describes the expected properties and their validation requirements.

Create:

`src/users/dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
  MaxLength,
  MinLength,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @IsEmail()
  @MaxLength(254)
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(72)
  password: string;
}
```

Validation decorators:

| Decorator | Purpose |
|---|---|
| `@IsString()` | Requires a string |
| `@IsNotEmpty()` | Rejects empty values |
| `@IsEmail()` | Validates email format |
| `@MinLength()` | Defines minimum string length |
| `@MaxLength()` | Defines maximum string length |
| `@IsNumber()` | Requires a number |
| `@IsInt()` | Requires an integer |
| `@IsBoolean()` | Requires a boolean |
| `@IsOptional()` | Allows an undefined or null value |
| `@IsArray()` | Requires an array |
| `@IsUUID()` | Validates UUID format |
| `@IsEnum()` | Restricts values to an enum |

DTOs must be classes rather than TypeScript interfaces because validation depends on runtime metadata.

# 🗁 Configure Global Validation

NestJS provides `ValidationPipe` to validate incoming request data.

Update:

`src/main.ts`

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';

import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api');

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

The global pipe applies validation to all controller endpoints that use DTO classes.

### 🖆 ValidationPipe Options

| Option | Description |
|---|---|
| `whitelist` | Removes properties without validation decorators |
| `forbidNonWhitelisted` | Rejects requests containing unexpected properties |
| `transform` | Transforms plain objects into DTO instances |
| `disableErrorMessages` | Hides detailed validation errors |
| `skipMissingProperties` | Skips validation for missing properties |
| `stopAtFirstError` | Stops validation after the first error for each property |
| `errorHttpStatusCode` | Changes the HTTP status used for validation failures |
| `transformOptions` | Configures class-transformer behavior |
| `exceptionFactory` | Customizes validation exception creation |

### 🖆 Understand Whitelist Validation

Consider this DTO:

```typescript
import {
  IsEmail,
  IsString,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;
}
```

A request contains an unexpected property:

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "isAdmin": true
}
```

With `whitelist: true`, the unexpected property is removed.

With `forbidNonWhitelisted: true`, the request is rejected instead.

For APIs that require strict request contracts, enabling both options is generally appropriate.

# 🗁 Create Reusable DTOs

A maintainable API should use separate DTOs for different operations.

Avoid using one large DTO for every endpoint.

### 🖆 Create DTO

The create DTO defines required properties for creating a resource.

`src/users/dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
  MaxLength,
  MinLength,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  name: string;

  @IsEmail()
  @MaxLength(254)
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(72)
  password: string;
}
```

### 🖆 Update DTO

Update operations commonly allow only selected properties.

Install mapped types if they are not already available:

```bash
npm install @nestjs/mapped-types
```

Create:

`src/users/dto/update-user.dto.ts`

```typescript
import { PartialType } from '@nestjs/mapped-types';

import { CreateUserDto } from './create-user.dto';

export class UpdateUserDto extends PartialType(CreateUserDto) {}
```

`PartialType()` makes all inherited properties optional.

For sensitive resources, prefer a dedicated update DTO instead of inheriting every create property.

For example, a profile-update DTO should not automatically allow users to change passwords or administrative fields.

### 🖆 Define a Dedicated Profile DTO

Create:

`src/users/dto/update-profile.dto.ts`

```typescript
import {
  IsOptional,
  IsString,
  MaxLength,
} from 'class-validator';

export class UpdateProfileDto {
  @IsOptional()
  @IsString()
  @MaxLength(100)
  name?: string;
}
```

This DTO permits only profile-name updates.

# 🗁 Validate Optional Properties

The `@IsOptional()` decorator skips validation when a property is `undefined` or `null`.

Example:

```typescript
import {
  IsEmail,
  IsOptional,
  IsString,
} from 'class-validator';

export class UpdateUserDto {
  @IsOptional()
  @IsString()
  name?: string;

  @IsOptional()
  @IsEmail()
  email?: string;
}
```

If a property is present with an empty string, its other validation decorators still apply.

Use `@ValidateIf()` when more specific conditional validation behavior is required.

# 🗁 Validate Numeric Values

HTTP query parameters and route parameters are received as strings.

For example:

```text
GET /api/products?price=500
```

The value of `price` initially arrives as `"500"`.

Use `@Type()` from `class-transformer` to convert it.

Create:

`src/products/dto/product-query.dto.ts`

```typescript
import { Type } from 'class-transformer';

import {
  IsInt,
  IsOptional,
  IsPositive,
  Max,
  Min,
} from 'class-validator';

export class ProductQueryDto {
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page?: number;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit?: number;

  @IsOptional()
  @Type(() => Number)
  @IsPositive()
  @Max(1000000)
  price?: number;
}
```

Use the DTO in a controller:

```typescript
import {
  Controller,
  Get,
  Query,
} from '@nestjs/common';

import { ProductQueryDto } from './dto/product-query.dto';

@Controller('products')
export class ProductsController {
  @Get()
  findAll(@Query() query: ProductQueryDto) {
    return {
      page: query.page ?? 1,
      limit: query.limit ?? 20,
      price: query.price,
    };
  }
}
```

Example request:

```text
GET /api/products?page=2&limit=20&price=500
```

Invalid values such as `page=abc` should be rejected.

# 🗁 Validate Arrays

The `class-validator` package provides decorators for array validation.

Example:

```typescript
import {
  ArrayMaxSize,
  ArrayMinSize,
  IsArray,
  IsEmail,
  ArrayUnique,
} from 'class-validator';

export class InviteUsersDto {
  @IsArray()
  @ArrayMinSize(1)
  @ArrayMaxSize(20)
  @ArrayUnique()
  @IsEmail({}, { each: true })
  emails: string[];
}
```

The DTO validates:

* The property is an array.
* At least one email address is provided.
* No more than 20 email addresses are provided.
* Duplicate values are rejected.
* Every element must be a valid email address.

The `each: true` option applies the validation decorator to every array element.

# 🗁 Validate Nested Objects

Nested DTOs allow complex request structures to be validated.

Use:

* `@ValidateNested()`
* `@Type()`

Create:

`src/orders/dto/address.dto.ts`

```typescript
import {
  IsNotEmpty,
  IsString,
  MaxLength,
} from 'class-validator';

export class AddressDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(150)
  street: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  city: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(20)
  postalCode: string;
}
```

Create:

`src/orders/dto/create-order.dto.ts`

```typescript
import { Type } from 'class-transformer';

import {
  IsArray,
  IsNotEmpty,
  IsString,
  ValidateNested,
  ArrayMinSize,
} from 'class-validator';

import { AddressDto } from './address.dto';

export class CreateOrderDto {
  @IsString()
  @IsNotEmpty()
  customerId: string;

  @IsArray()
  @ArrayMinSize(1)
  items: string[];

  @ValidateNested()
  @Type(() => AddressDto)
  shippingAddress: AddressDto;
}
```

Example request:

```json
{
  "customerId": "customer-123",
  "items": [
    "product-101",
    "product-102"
  ],
  "shippingAddress": {
    "street": "12 Main Road",
    "city": "Dhaka",
    "postalCode": "1205"
  }
}
```

Nested validation checks the properties inside `shippingAddress`.

# 🗁 Validate Enums

Enums restrict values to a predefined set.

Create:

`src/orders/enums/order-status.enum.ts`

```typescript
export enum OrderStatus {
  PENDING = 'pending',
  PROCESSING = 'processing',
  SHIPPED = 'shipped',
  DELIVERED = 'delivered',
  CANCELLED = 'cancelled',
}
```

Create a DTO:

```typescript
import { IsEnum } from 'class-validator';

import { OrderStatus } from '../enums/order-status.enum';

export class UpdateOrderStatusDto {
  @IsEnum(OrderStatus)
  status: OrderStatus;
}
```

Valid values:

```json
{
  "status": "processing"
}
```

Invalid values:

```json
{
  "status": "unknown"
}
```

The API rejects values that are not defined in the enum.

# 🗁 Validate UUID Parameters

Route parameters should be validated before they reach application logic.

NestJS provides `ParseUUIDPipe`:

```typescript
import {
  Controller,
  Get,
  Param,
  ParseUUIDPipe,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(
    @Param('id', ParseUUIDPipe) id: string,
  ) {
    return {
      id,
    };
  }
}
```

A valid UUID is accepted:

```text
GET /api/users/550e8400-e29b-41d4-a716-446655440000
```

An invalid UUID produces HTTP 400.

For more control, use `@IsUUID()` inside a DTO.

# 🗁 Validate Query Parameters

Create a query DTO:

`src/users/dto/user-query.dto.ts`

```typescript
import { Type } from 'class-transformer';

import {
  IsIn,
  IsInt,
  IsOptional,
  IsString,
  Max,
  Min,
  MaxLength,
} from 'class-validator';

export class UserQueryDto {
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page?: number;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit?: number;

  @IsOptional()
  @IsString()
  @MaxLength(100)
  search?: string;

  @IsOptional()
  @IsIn(['asc', 'desc'])
  sortOrder?: 'asc' | 'desc';
}
```

Use it in the controller:

```typescript
@Get()
findAll(@Query() query: UserQueryDto) {
  return {
    page: query.page ?? 1,
    limit: query.limit ?? 20,
    search: query.search,
    sortOrder: query.sortOrder ?? 'asc',
  };
}
```

Example:

```text
GET /api/users?page=1&limit=20&search=john&sortOrder=asc
```

The DTO validates and transforms the query parameters before the controller executes.

# 🗁 Create Custom Validation Rules

Sometimes built-in decorators are insufficient.

For example, an application may require a username to contain only letters, numbers, and underscores.

Create:

`src/common/validators/is-username.validator.ts`

```typescript
import {
  registerDecorator,
  ValidationOptions,
  ValidationArguments,
} from 'class-validator';

export function IsUsername(
  validationOptions?: ValidationOptions,
) {
  return function (object: object, propertyName: string) {
    registerDecorator({
      name: 'isUsername',
      target: object.constructor,
      propertyName,
      options: validationOptions,

      validator: {
        validate(value: unknown) {
          if (typeof value !== 'string') {
            return false;
          }

          return /^[a-zA-Z0-9_]{3,30}$/.test(value);
        },

        defaultMessage(args: ValidationArguments) {
          return `${args.property} must contain 3-30 letters, numbers, or underscores`;
        },
      },
    });
  };
}
```

Use the custom decorator:

```typescript
import {
  IsEmail,
  IsString,
} from 'class-validator';

import { IsUsername } from '../../common/validators/is-username.validator';

export class CreateAccountDto {
  @IsString()
  @IsUsername()
  username: string;

  @IsEmail()
  email: string;
}
```

Custom decorators allow validation logic to be reused across multiple DTOs.

For database-backed checks such as email uniqueness, prefer a service-level check and a database constraint. Validation decorators should not replace database integrity enforcement.

# 🗁 Create an Asynchronous Custom Validator

Some validation rules require asynchronous operations.

For example, checking whether a category exists in the database.

A custom constraint can use `@ValidatorConstraint()` and `@Validate()`.

Example:

```typescript
import {
  ValidatorConstraint,
  ValidatorConstraintInterface,
  ValidationArguments,
} from 'class-validator';

import { Injectable } from '@nestjs/common';

import { CategoriesService } from '../../categories/categories.service';

@ValidatorConstraint({
  name: 'categoryExists',
  async: true,
})
@Injectable()
export class CategoryExistsConstraint
  implements ValidatorConstraintInterface
{
  constructor(
    private readonly categoriesService: CategoriesService,
  ) {}

  async validate(value: string) {
    if (!value) {
      return false;
    }

    const category =
      await this.categoriesService.findById(value);

    return Boolean(category);
  }

  defaultMessage(args: ValidationArguments) {
    return `${args.property} does not reference an existing category`;
  }
}
```

Register the validator as a provider in the relevant module.

Class-validator must be configured to use NestJS dependency injection if the constraint relies on injected services. A typical integration uses `useContainer()` with the Nest application container during bootstrap.

For many applications, performing database existence checks inside the service layer is simpler and easier to test.

# 🗁 Create a Custom NestJS Pipe

NestJS pipes can perform validation or transformation independently of DTO decorators.

For example, create a pipe that validates a positive integer.

Create:

`src/common/pipes/positive-int.pipe.ts`

```typescript
import {
  ArgumentMetadata,
  BadRequestException,
  Injectable,
  PipeTransform,
} from '@nestjs/common';

@Injectable()
export class PositiveIntPipe
  implements PipeTransform<string, number>
{
  transform(
    value: string,
    metadata: ArgumentMetadata,
  ): number {
    const parsedValue = Number(value);

    if (
      !Number.isInteger(parsedValue) ||
      parsedValue <= 0
    ) {
      throw new BadRequestException(
        `${metadata.data} must be a positive integer`,
      );
    }

    return parsedValue;
  }
}
```

Use it in a controller:

```typescript
@Get(':id')
findOne(
  @Param('id', PositiveIntPipe) id: number,
) {
  return {
    id,
  };
}
```

A custom pipe receives the incoming value and returns the transformed value or throws an exception.

# 🗁 Customize Validation Error Responses

By default, NestJS returns a structured HTTP 400 response containing validation messages.

Example:

```json
{
  "message": [
    "email must be an email",
    "password must be longer than or equal to 8 characters"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

You can customize the response using `exceptionFactory`.

Update `main.ts`:

```typescript
import {
  BadRequestException,
  ValidationPipe,
} from '@nestjs/common';

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,

    exceptionFactory: (errors) => {
      const details = errors.map((error) => ({
        field: error.property,
        constraints: Object.values(
          error.constraints ?? {},
        ),
      }));

      return new BadRequestException({
        statusCode: 400,
        message: 'Validation failed',
        errors: details,
      });
    },
  }),
);
```

Example response:

```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "constraints": [
        "email must be an email"
      ]
    }
  ]
}
```

This format is easier for frontend applications to consume.

Avoid returning sensitive input values in validation errors.

# 🗁 Implement Cross-Field Validation

Some validation requirements depend on more than one property.

For example, an application may require the end date to be later than the start date.

Create:

`src/events/dto/create-event.dto.ts`

```typescript
import {
  IsDateString,
  IsNotEmpty,
  IsString,
  Validate,
  ValidatorConstraint,
  ValidatorConstraintInterface,
  ValidationArguments,
} from 'class-validator';

@ValidatorConstraint({
  name: 'isAfterStartDate',
  async: false,
})
class IsAfterStartDateConstraint
  implements ValidatorConstraintInterface
{
  validate(endDate: string, args: ValidationArguments) {
    const object = args.object as CreateEventDto;

    if (!object.startDate || !endDate) {
      return true;
    }

    return (
      new Date(endDate).getTime() >
      new Date(object.startDate).getTime()
    );
  }

  defaultMessage() {
    return 'endDate must be later than startDate';
  }
}

export class CreateEventDto {
  @IsString()
  @IsNotEmpty()
  title: string;

  @IsDateString()
  startDate: string;

  @IsDateString()
  @Validate(IsAfterStartDateConstraint)
  endDate: string;
}
```

This demonstrates cross-field validation using a custom constraint.

For production use, also define clear timezone semantics and reject invalid or ambiguous date inputs according to the application's requirements.

# 🗁 Understand the Validation Lifecycle

NestJS executes pipes before the controller method receives its arguments.

A simplified request lifecycle:

```mermaid
flowchart TD
    A[Incoming HTTP Request] --> B[Middleware]
    B --> C[Guards]
    C --> D[Interceptors Before]
    D --> E[Pipes]
    E --> F{Validation Successful?}
    F -->|No| G[HTTP 400 Exception]
    F -->|Yes| H[Controller]
    H --> I[Service]
    I --> J[Response]
```

The important distinction is that guards execute before pipes.

Therefore, authentication and authorization guards may reject a request before DTO validation runs.

# 🗁 Test API Validation

Start the application:

```bash
npm run start:dev
```

### 🖆 Test a Valid Request

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

Expected behavior:

* The request passes DTO validation.
* The controller receives a validated DTO.
* The service processes the request.

### 🖆 Test Invalid Email

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "invalid-email",
    "password": "SecurePass123"
  }'
```

Expected result:

```text
HTTP/1.1 400 Bad Request
```

### 🖆 Test Missing Required Fields

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe"
  }'
```

The request should fail because the email and password are missing.

### 🖆 Test Unexpected Properties

```bash
curl -i -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123",
    "isAdmin": true
  }'
```

With strict whitelist configuration, the API rejects the unexpected property.

### 🖆 Test Invalid Numeric Query Parameters

```bash
curl -i \
  "http://localhost:3000/api/users?page=abc&limit=-5"
```

The API should reject invalid pagination parameters.

# 🗁 Write Automated Validation Tests

NestJS projects commonly use Jest for automated testing.

Run the existing test suite:

```bash
npm run test
```

### 🖆 Unit Test a Custom Pipe

Create:

`src/common/pipes/positive-int.pipe.spec.ts`

```typescript
import { BadRequestException } from '@nestjs/common';

import { PositiveIntPipe } from './positive-int.pipe';

describe('PositiveIntPipe', () => {
  let pipe: PositiveIntPipe;

  beforeEach(() => {
    pipe = new PositiveIntPipe();
  });

  it('should convert a valid integer', () => {
    expect(pipe.transform('10', {
      type: 'param',
      metatype: Number,
      data: 'id',
    })).toBe(10);
  });

  it('should reject zero', () => {
    expect(() =>
      pipe.transform('0', {
        type: 'param',
        metatype: Number,
        data: 'id',
      }),
    ).toThrow(BadRequestException);
  });

  it('should reject invalid numeric values', () => {
    expect(() =>
      pipe.transform('abc', {
        type: 'param',
        metatype: Number,
        data: 'id',
      }),
    ).toThrow(BadRequestException);
  });

  it('should reject decimal values', () => {
    expect(() =>
      pipe.transform('1.5', {
        type: 'param',
        metatype: Number,
        data: 'id',
      }),
    ).toThrow(BadRequestException);
  });
});
```

Run the test:

```bash
npm run test -- positive-int.pipe.spec.ts
```

### 🖆 End-to-End Validation Tests

Use Supertest to verify actual HTTP behavior.

Example:

```typescript
import { Test } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';

import { AppModule } from '../src/app.module';

describe('User Validation (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleRef = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleRef.createNestApplication();

    app.setGlobalPrefix('api');

    app.useGlobalPipes(
      new ValidationPipe({
        whitelist: true,
        forbidNonWhitelisted: true,
        transform: true,
      }),
    );

    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  it('should reject invalid email', async () => {
    await request(app.getHttpServer())
      .post('/api/users')
      .send({
        name: 'John Doe',
        email: 'invalid-email',
        password: 'SecurePass123',
      })
      .expect(400);
  });

  it('should reject unexpected properties', async () => {
    await request(app.getHttpServer())
      .post('/api/users')
      .send({
        name: 'John Doe',
        email: 'john@example.com',
        password: 'SecurePass123',
        isAdmin: true,
      })
      .expect(400);
  });
});
```

The test application should use the same validation configuration as the production bootstrap.

Run:

```bash
npm run test:e2e
```

# 🗁 Validation Best Practices

* Use DTO classes for every external request body.
* Apply validation decorators to every accepted property.
* Enable global validation through `ValidationPipe`.
* Use `whitelist` and `forbidNonWhitelisted` for strict API contracts.
* Enable transformation when DTOs require converted values.
* Use dedicated DTOs for create and update operations.
* Validate nested objects explicitly.
* Use `each: true` for array-element validation.
* Validate route parameters and query parameters.
* Use custom validators only when built-in decorators are insufficient.
* Keep database integrity checks in the service and database layers.
* Avoid exposing sensitive input values in error responses.
* Write unit and end-to-end validation tests.
* Keep validation rules consistent across API versions.
* Set reasonable limits on request sizes and collection lengths.

# 🗁 Common Problems and Solutions

### 🖆 Validation Decorators Are Ignored

Check that:

* The DTO is a class.
* The controller uses the DTO class as its parameter type.
* Decorators are imported from `class-validator`.
* `ValidationPipe` is registered.
* TypeScript metadata settings are configured correctly.

Typical TypeScript settings include:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

### 🖆 Nested Validation Does Not Work

Check that:

* The nested class uses `@ValidateNested()`.
* The property uses `@Type(() => NestedDto)`.
* `transform: true` is enabled.
* Nested DTO properties have their own validation decorators.

### 🖆 Numeric Query Parameters Fail Validation

HTTP query values arrive as strings.

Use:

```typescript
@Type(() => Number)
```

or an explicit parsing pipe to convert them before numeric validation.

### 🖆 Optional Properties Still Fail Validation

Check whether:

* `@IsOptional()` is present.
* Another decorator is rejecting an empty string.
* The property contains `null` rather than `undefined`.
* Conditional validation is required.

### 🖆 Unknown Properties Are Not Rejected

Check that:

```typescript
whitelist: true,
forbidNonWhitelisted: true,
```

are enabled in the active global validation configuration.

### 🖆 Custom Validator Dependency Injection Fails

Custom class-validator constraints do not automatically resolve NestJS providers.

Configure the validator container integration with NestJS or move the database-dependent rule into the service layer.

# 🗁 Production Readiness Checklist

* [ ] Validation dependencies installed.
* [ ] Global `ValidationPipe` configured.
* [ ] Whitelist validation enabled.
* [ ] Unexpected properties rejected.
* [ ] DTOs created for request bodies.
* [ ] Create and update DTOs separated where appropriate.
* [ ] Optional properties configured correctly.
* [ ] Numeric values transformed and validated.
* [ ] Arrays and nested objects validated.
* [ ] Enum values restricted.
* [ ] Route parameters validated.
* [ ] Query parameters validated.
* [ ] Custom validators tested.
* [ ] Custom pipes tested.
* [ ] Validation error format standardized.
* [ ] Request size limits configured.
* [ ] Sensitive values excluded from error responses.
* [ ] Unit tests passing.
* [ ] End-to-end validation tests passing.

# 🗁 Official Documentation

* [NestJS Validation](https://docs.nestjs.com/techniques/validation)
* [NestJS Pipes](https://docs.nestjs.com/pipes)
* [NestJS Exception Filters](https://docs.nestjs.com/exception-filters)
* [class-validator](https://github.com/typestack/class-validator)
* [class-transformer](https://github.com/typestack/class-transformer)
* [NestJS Mapped Types](https://docs.nestjs.com/openapi/mapped-types)
* [NestJS Testing](https://docs.nestjs.com/fundamentals/testing)
