# NestJS Validation Pipes

Validation is an essential part of backend application development.

Every API receives data from external sources, including:

* Web browsers.
* Mobile applications.
* Third-party services.
* Other backend systems.
* Automated clients.

Incoming data should never be assumed to be valid simply because the client application provides a particular form or input type.

For example, a user registration endpoint may expect:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "password": "StrongPassword123"
}
```

However, a client could send:

```json
{
  "name": "",
  "email": "invalid-email",
  "password": "123"
}
```

Without validation, invalid data may reach application services and cause unexpected behavior.

NestJS provides `ValidationPipe` to validate incoming request data using DTO classes and validation decorators.

Validation pipes help establish a reliable boundary between external input and application logic.

# 🗁 What Is ValidationPipe?

`ValidationPipe` is a built-in NestJS pipe that validates incoming values against validation rules defined on DTO classes.

It integrates with:

* `class-validator` for validation rules.
* `class-transformer` for transforming plain objects into class instances and applying transformations.

Install the required packages:

```bash
npm install class-validator class-transformer
```

Create a DTO:

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

Use it in a controller:

```typescript
import {
  Body,
  Controller,
  Post,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Post()
  create(
    @Body() createUserDto: CreateUserDto,
  ) {
    return createUserDto;
  }
}
```

Register the validation pipe:

```typescript
app.useGlobalPipes(
  new ValidationPipe(),
);
```

Now NestJS validates incoming request bodies against the rules defined in `CreateUserDto`.

If validation fails, NestJS returns a `400 Bad Request` response by default.

# 🗁 Understanding DTOs

DTO stands for Data Transfer Object.

A DTO defines the structure of data transferred between application boundaries.

In NestJS, DTO classes are commonly used to describe:

* Request bodies.
* Query parameters.
* Input data for application operations.
* Data accepted by API endpoints.

Example:

```typescript
export class CreateProductDto {
  name: string;
  description: string;
  price: number;
  quantity: number;
}
```

This class describes the expected product input.

However, TypeScript property types alone do not validate incoming HTTP data at runtime.

To validate the input, use validation decorators:

```typescript
import {
  IsString,
  IsNumber,
  Min,
  MaxLength,
} from 'class-validator';

export class CreateProductDto {
  @IsString()
  @MaxLength(100)
  name: string;

  @IsString()
  description: string;

  @IsNumber()
  @Min(0)
  price: number;

  @IsNumber()
  @Min(0)
  quantity: number;
}
```

Now the DTO contains runtime validation metadata.

# 🗁 Why DTOs Must Be Classes

NestJS relies on runtime metadata to identify DTO types.

TypeScript interfaces and type aliases are removed during compilation.

For example:

```typescript
interface CreateUserDto {
  name: string;
  email: string;
}
```

This interface does not exist at runtime.

Consequently, NestJS cannot use it as a runtime validation target.

Use a class instead:

```typescript
export class CreateUserDto {
  name: string;
  email: string;
}
```

Classes provide runtime references that NestJS and validation libraries can use.

Avoid using interfaces as the type of an HTTP request body when runtime DTO validation is required.

# 🗁 Understanding class-validator

`class-validator` provides decorators for defining validation rules.

Example:

```typescript
import {
  IsString,
  IsEmail,
  IsNumber,
  IsBoolean,
  IsOptional,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsNumber()
  age: number;

  @IsBoolean()
  isActive: boolean;

  @IsOptional()
  @IsString()
  nickname?: string;
}
```

Each decorator defines a validation requirement.

The validator checks whether the incoming data satisfies those requirements.

# 🗁 Common Validation Decorators

**String validation**

| Decorator | Purpose |
| --- | --- |
| `@IsString()` | Requires a string |
| `@IsNotEmpty()` | Rejects empty values |
| `@MinLength()` | Defines minimum string length |
| `@MaxLength()` | Defines maximum string length |
| `@Length()` | Defines minimum and maximum length |
| `@IsAlpha()` | Allows alphabetic characters |
| `@IsAlphanumeric()` | Allows letters and numbers |
| `@IsUUID()` | Validates UUID format |
| `@IsUrl()` | Validates URL format |
| `@Matches()` | Validates against a regular expression |

Example:

```typescript
export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MinLength(2)
  @MaxLength(50)
  name: string;

  @IsString()
  @Matches(/^[a-zA-Z0-9_]+$/)
  username: string;
}
```

**Number validation**

| Decorator | Purpose |
| --- | --- |
| `@IsNumber()` | Requires a number |
| `@IsInt()` | Requires an integer |
| `@Min()` | Defines a minimum value |
| `@Max()` | Defines a maximum value |
| `@IsPositive()` | Requires a positive number |
| `@IsNegative()` | Requires a negative number |
| `@IsDecimal()` | Validates decimal representation |

Example:

```typescript
export class CreateProductDto {
  @IsNumber()
  @Min(0)
  price: number;

  @IsInt()
  @Min(0)
  quantity: number;
}
```

**Email and identity validation**

| Decorator | Purpose |
| --- | --- |
| `@IsEmail()` | Validates email format |
| `@IsUUID()` | Validates UUID |
| `@IsPhoneNumber()` | Validates phone number |
| `@IsIdentityCard()` | Validates supported identity card formats |

Example:

```typescript
export class CreateAccountDto {
  @IsEmail()
  email: string;

  @IsUUID()
  externalId: string;
}
```

**Boolean and date validation**

| Decorator | Purpose |
| --- | --- |
| `@IsBoolean()` | Requires a boolean |
| `@IsDate()` | Requires a Date instance |
| `@IsDateString()` | Validates an ISO 8601 date string |

Example:

```typescript
export class CreateEventDto {
  @IsBoolean()
  published: boolean;

  @IsDateString()
  startsAt: string;
}
```

**Array validation**

| Decorator | Purpose |
| --- | --- |
| `@IsArray()` | Requires an array |
| `@ArrayNotEmpty()` | Rejects empty arrays |
| `@ArrayMinSize()` | Defines minimum array size |
| `@ArrayMaxSize()` | Defines maximum array size |
| `@ArrayUnique()` | Requires unique elements |

Example:

```typescript
export class CreateArticleDto {
  @IsArray()
  @ArrayNotEmpty()
  @ArrayMaxSize(10)
  @ArrayUnique()
  @IsString({ each: true })
  tags: string[];
}
```

The `each: true` option applies the validation rule to every array element.

# 🗁 Validating Optional Properties

Some request properties are optional.

Use `@IsOptional()` to skip the remaining validation decorators when the value is `null` or `undefined`.

Example:

```typescript
export class UpdateUserDto {
  @IsOptional()
  @IsString()
  name?: string;

  @IsOptional()
  @IsEmail()
  email?: string;
}
```

The client can update only the fields it needs.

For example:

```json
{
  "name": "Alice"
}
```

The email field does not need to be provided.

An important detail: `@IsOptional()` skips validation for both `undefined` and `null`.

If a property may be omitted but must not accept `null`, use a conditional validation rule or a dedicated custom validator.

# 🗁 Required Fields and Empty Values

A required property should have explicit validation rules.

Example:

```typescript
export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name: string;
}
```

The `@IsNotEmpty()` decorator rejects:

```json
{
  "name": ""
}
```

It does not replace `@IsString()`.

Use multiple decorators when a property must satisfy multiple requirements.

For example:

```typescript
export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MinLength(2)
  @MaxLength(50)
  name: string;
}
```

This ensures the value is a non-empty string within the required length range.

# 🗁 Transforming Input Values

HTTP query parameters and route parameters arrive as strings.

For example:

```http
GET /products?page=2&limit=20
```

Without transformation, both values are strings.

You can enable automatic transformation through `ValidationPipe`.

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    transform: true,
  }),
);
```

Create a query DTO:

```typescript
import {
  IsInt,
  Min,
  Max,
} from 'class-validator';

export class PaginationDto {
  @IsInt()
  @Min(1)
  page: number;

  @IsInt()
  @Min(1)
  @Max(100)
  limit: number;
}
```

Use it:

```typescript
@Get()
findAll(
  @Query() paginationDto: PaginationDto,
) {
  return paginationDto;
}
```

For predictable conversion of DTO properties, use `class-transformer`'s `@Type()` decorator:

```typescript
import { Type } from 'class-transformer';

export class PaginationDto {
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page: number;

  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit: number;
}
```

Now numeric query values can be transformed before validation.

Transformation and validation are separate responsibilities:

* Transformation converts input into an appropriate representation.
* Validation determines whether the resulting value is acceptable.

# 🗁 Understanding Whitelisting

Clients sometimes send properties that are not part of the expected DTO.

Example:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "isAdmin": true
}
```

Suppose the DTO does not define `isAdmin`.

Enable `whitelist`:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
  }),
);
```

Properties without validation decorators are removed from the validated object.

This helps prevent unexpected fields from entering application logic.

A property declared in a DTO but missing validation decorators may also be removed.

For example:

```typescript
export class CreateUserDto {
  @IsString()
  name: string;

  email: string;
}
```

With whitelisting enabled, `email` does not have a validation decorator and is therefore not retained as a whitelisted property.

Add appropriate validation decorators to every property that should be accepted.

# 🗁 Forbidding Non-Whitelisted Properties

Instead of silently removing unexpected properties, an application can reject the request.

Use `forbidNonWhitelisted`:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
  }),
);
```

Now this request:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "isAdmin": true
}
```

is rejected if `isAdmin` is not part of the accepted DTO.

This is useful when an API requires strict request contracts.

The distinction is:

| Option | Behavior |
| --- | --- |
| `whitelist` | Removes properties without validation decorators |
| `forbidNonWhitelisted` | Rejects requests containing such properties when whitelisting is enabled |

# 🗁 Nested Object Validation

Real-world API requests frequently contain nested objects.

Example:

```json
{
  "name": "Alice",
  "address": {
    "city": "Dhaka",
    "postalCode": "1207"
  }
}
```

Create an address DTO:

```typescript
import {
  IsString,
  IsNotEmpty,
  Length,
} from 'class-validator';

export class AddressDto {
  @IsString()
  @IsNotEmpty()
  city: string;

  @IsString()
  @Length(4, 10)
  postalCode: string;
}
```

Create the parent DTO:

```typescript
import {
  IsString,
  ValidateNested,
} from 'class-validator';

import { Type } from 'class-transformer';

export class CreateUserDto {
  @IsString()
  name: string;

  @ValidateNested()
  @Type(() => AddressDto)
  address: AddressDto;
}
```

Two decorators are important:

* `@ValidateNested()` tells `class-validator` to validate the nested object.
* `@Type(() => AddressDto)` tells `class-transformer` which class to instantiate for the nested value.

Without the appropriate transformation metadata, nested validation may not work as expected.

# 🗁 Validating Arrays of Nested Objects

Suppose an order contains multiple products.

Request:

```json
{
  "products": [
    {
      "productId": 101,
      "quantity": 2
    },
    {
      "productId": 102,
      "quantity": 1
    }
  ]
}
```

Create the nested DTO:

```typescript
import {
  IsInt,
  Min,
} from 'class-validator';

export class OrderItemDto {
  @IsInt()
  @Min(1)
  productId: number;

  @IsInt()
  @Min(1)
  quantity: number;
}
```

Create the order DTO:

```typescript
import {
  IsArray,
  ArrayMinSize,
  ValidateNested,
} from 'class-validator';

import { Type } from 'class-transformer';

export class CreateOrderDto {
  @IsArray()
  @ArrayMinSize(1)
  @ValidateNested({ each: true })
  @Type(() => OrderItemDto)
  items: OrderItemDto[];
}
```

The `each: true` option tells the validator to validate every array element.

# 🗁 Conditional Validation

Sometimes a field is required only when another property has a specific value.

For example, a user may provide a company name only when registering as a business account.

Use `@ValidateIf()`:

```typescript
import {
  IsString,
  IsNotEmpty,
  ValidateIf,
} from 'class-validator';

export class CreateAccountDto {
  @IsString()
  accountType: string;

  @ValidateIf(
    (object) => object.accountType === 'business',
  )
  @IsString()
  @IsNotEmpty()
  companyName?: string;
}
```

When `accountType` is `business`, `companyName` must satisfy the validation rules.

When the condition is false, the associated validation decorators are skipped.

For more complex account types, use an enum and consider class-level validation or separate DTOs to make the rules easier to maintain.

# 🗁 Validation Groups

Validation groups allow different validation rules to be applied in different contexts.

For example, a user may have different validation requirements during registration and profile updates.

Define validation groups:

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
} from 'class-validator';

export class UserDto {
  @IsEmail({}, {
    groups: ['create', 'update'],
  })
  email: string;

  @IsString({
    groups: ['create', 'update'],
  })
  name: string;

  @IsString({
    groups: ['create'],
  })
  @MinLength(8, {
    groups: ['create'],
  })
  password: string;
}
```

Apply a group through `ValidationPipe` options:

```typescript
@UsePipes(
  new ValidationPipe({
    groups: ['create'],
  }),
)
@Post()
create(@Body() userDto: UserDto) {
  return userDto;
}
```

For updates:

```typescript
@UsePipes(
  new ValidationPipe({
    groups: ['update'],
  }),
)
@Patch(':id')
update(@Body() userDto: UserDto) {
  return userDto;
}
```

Validation groups can be useful when one DTO intentionally supports multiple validation contexts.

However, separate create and update DTOs are often easier to understand and maintain.

# 🗁 Custom Validation Messages

Validation decorators support custom error messages.

Example:

```typescript
export class CreateUserDto {
  @IsEmail(
    {},
    {
      message: 'Please provide a valid email address',
    },
  )
  email: string;

  @MinLength(8, {
    message: 'Password must contain at least 8 characters',
  })
  password: string;
}
```

When validation fails, the resulting error includes the configured message.

Custom messages make API responses easier for clients and developers to understand.

Avoid returning internal implementation details or sensitive information in validation errors.

# 🗁 Customizing Validation Errors

`ValidationPipe` supports `exceptionFactory` for customizing the exception generated when validation fails.

Example:

```typescript
import {
  BadRequestException,
  ValidationPipe,
} from '@nestjs/common';

app.useGlobalPipes(
  new ValidationPipe({
    exceptionFactory: (errors) => {
      return new BadRequestException({
        message: 'Validation failed',
        errors: errors.map((error) => ({
          field: error.property,
          constraints: error.constraints,
        })),
      });
    },
  }),
);
```

A response may look like:

```json
{
  "statusCode": 400,
  "message": "Validation failed",
  "errors": [
    {
      "field": "email",
      "constraints": {
        "isEmail": "email must be an email"
      }
    }
  ]
}
```

The exact response shape depends on the exception and any configured exception filters.

Custom error formatting is useful when an API needs a consistent response contract.

# 🗁 Understanding Validation and Transformation Together

A typical request validation pipeline looks like this:

```text
Incoming HTTP Request
          |
          v
      Plain JSON
          |
          v
  Class Transformation
          |
          v
    DTO Instance
          |
          v
  Validation Decorators
          |
          +----> Invalid
          |         |
          |         v
          |    HTTP 400
          |
          v
     Validated DTO
          |
          v
   Controller Handler
          |
          v
     Application Service
```

This process ensures that application logic receives data that satisfies the defined input contract.

# 🗁 Global Validation Configuration

A production application commonly configures validation globally.

Example:

```typescript
import {
  ValidationPipe,
} from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      transform: true,
      whitelist: true,
      forbidNonWhitelisted: true,
    }),
  );

  await app.listen(3000);
}
```

This configuration provides:

* Automatic transformation where supported.
* Removal of unexpected properties.
* Rejection of requests containing unexpected properties.
* Consistent validation behavior across controllers.

A global pipe is appropriate when the application follows a consistent validation policy.

# 🗁 ValidationPipe and Partial Updates

A common API requirement is updating only some properties of an existing resource.

For example:

```http
PATCH /users/10
```

Request:

```json
{
  "name": "Alice"
}
```

The update DTO should allow omitted properties.

A common NestJS approach uses `PartialType()`.

Install and import the mapped-types utilities through `@nestjs/mapped-types` when using the standalone package:

```bash
npm install @nestjs/mapped-types
```

Create the update DTO:

```typescript
import { PartialType } from '@nestjs/mapped-types';

export class UpdateUserDto extends PartialType(CreateUserDto) {}
```

`PartialType()` creates a class based on the original DTO with its properties optional for update validation.

Use it:

```typescript
@Patch(':id')
update(
  @Param('id', ParseIntPipe) id: number,
  @Body() updateUserDto: UpdateUserDto,
) {
  return this.usersService.update(id, updateUserDto);
}
```

In applications using NestJS Swagger or GraphQL integration, use the corresponding mapped-types utility from the appropriate package when required.

# 🗁 Understanding Missing, Null, and Empty Values

These values are not interchangeable:

| Input | Meaning |
| --- | --- |
| Property omitted | No value was supplied |
| `null` | Explicitly supplied null value |
| `""` | Empty string |
| `0` | Numeric zero |
| `false` | Boolean false |

For example:

```json
{}
```

```json
{
  "name": null
}
```

```json
{
  "name": ""
}
```

An update endpoint may interpret these differently.

For reliable API behavior, define explicitly whether each field can be omitted, set to `null`, or provided as an empty value.

Do not use `@IsOptional()` without understanding that it skips validation for both `null` and `undefined`.

# 🗁 Common Validation Mistakes

**Using interfaces instead of DTO classes**

Interfaces do not provide runtime metadata for NestJS validation.

**Forgetting validation decorators**

With whitelisting enabled, properties without validation decorators are removed.

**Assuming TypeScript types validate HTTP input**

TypeScript types are compile-time constructs, not runtime request validators.

**Forgetting nested validation decorators**

Nested objects generally require both `@ValidateNested()` and appropriate `@Type()` transformation metadata.

**Confusing transformation with validation**

Converting a string into a number does not prove that the number satisfies the application's rules.

**Accepting unexpected properties**

Without an appropriate whitelist policy, unexpected properties may reach application logic.

**Using overly broad DTOs**

A single DTO for unrelated operations can produce confusing validation rules.

**Ignoring nullable values**

Optional and nullable properties have different semantics.

**Trusting client-side validation**

Client-side validation improves user experience but does not replace server-side validation.

**Putting business rules entirely in DTOs**

DTOs should validate input structure and constraints. Rules requiring database access or complex application decisions generally belong in services or dedicated domain logic.

# 🗁 Best Practices

* Use DTO classes for runtime validation.
* Install and configure `class-validator` and `class-transformer`.
* Configure a global `ValidationPipe` when consistent validation is required.
* Enable `transform` when automatic conversion is appropriate.
* Use `whitelist` to control accepted properties.
* Consider `forbidNonWhitelisted` for strict API contracts.
* Use `@ValidateNested()` for nested object validation.
* Use `@Type()` to define nested transformation types.
* Keep create and update DTOs separate when their rules differ.
* Use validation groups only when they simplify the design.
* Define explicit rules for nullable and optional fields.
* Customize error responses when the API requires a stable response format.
* Validate all external input on the server.
* Keep database-dependent business rules outside basic DTO validation.
* Test successful requests, invalid values, missing properties, and unexpected properties.

# 🗁 Key Takeaways

* `ValidationPipe` validates incoming request data.
* DTO classes provide runtime validation metadata.
* `class-validator` defines validation rules.
* `class-transformer` supports object and value transformation.
* `transform` enables supported runtime transformations.
* `whitelist` removes properties without validation decorators.
* `forbidNonWhitelisted` rejects unexpected properties.
* Nested DTOs require nested validation and transformation metadata.
* Conditional validation supports dependent fields.
* Validation groups support multiple validation contexts.
* `exceptionFactory` allows custom validation error formatting.
* `PartialType()` helps create update DTOs.
* Server-side validation is essential even when client-side validation exists.

# 🗁 Practice Exercises

* Create a `CreateUserDto` with name, email, and password validation.
* Create a `CreateProductDto` with price and quantity constraints.
* Validate UUID values using `@IsUUID()`.
* Validate phone numbers using `@IsPhoneNumber()`.
* Create a DTO with optional properties.
* Configure a global `ValidationPipe`.
* Enable `transform` and test numeric query parameters.
* Enable `whitelist` and test unexpected request properties.
* Enable `forbidNonWhitelisted` and compare its behavior.
* Create nested address validation using `@ValidateNested()`.
* Validate an array of nested order items.
* Implement conditional validation for business account details.
* Add custom validation messages.
* Customize validation errors using `exceptionFactory`.
* Create an update DTO using `PartialType()`.
* Test omitted, null, empty, and invalid values.
* Build a registration endpoint with complete server-side validation.

The objective is to establish reliable API input contracts using DTOs, validation decorators, transformation, and NestJS validation pipes.
