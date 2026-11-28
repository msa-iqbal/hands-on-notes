# class-validator

`class-validator` is a TypeScript validation library that uses decorators to define validation rules on class properties.

It allows developers to validate objects by describing constraints directly inside TypeScript classes.

It is commonly used in:

* NestJS applications.
* Node.js TypeScript projects.
* REST API request validation.
* DTO validation.
* Nested object validation.
* Configuration validation.
* Application data validation.

Example:

```typescript
import {
  IsEmail,
  IsInt,
  IsString,
  Min,
} from "class-validator";

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsInt()
  @Min(18)
  age: number;
}
```

The decorators define validation rules for each property.

The `validate()` function checks whether an object satisfies those rules.

# 🗁 Why Use class-validator?

Applications receive data from external sources, such as HTTP requests, that may contain invalid or unexpected values.

Consider this request:

```json
{
  "name": "Muhammad",
  "email": "invalid-email",
  "age": "twenty-five"
}
```

Without validation, invalid values may reach application services and cause unexpected behavior.

`class-validator` helps enforce data constraints before application logic processes the input.

Its main benefits include:

* Decorator-based validation.
* TypeScript class integration.
* Reusable validation rules.
* Nested object validation.
* Custom validation decorators.
* Conditional validation.
* Detailed validation errors.
* Integration with NestJS.
* Validation groups.
* Asynchronous validation.

# 🗁 Installation

Install the required packages:

```bash
npm install class-validator class-transformer
```

For a TypeScript project using decorators, configure `tsconfig.json`:

```json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "strictPropertyInitialization": false
  }
}
```

`class-validator` uses decorators to attach validation metadata to class properties.

`class-transformer` helps convert plain JavaScript objects into class instances.

Example project structure:

```text
backend/
├── src/
│   ├── dto/
│   │   └── create-user.dto.ts
│   ├── validators/
│   ├── controllers/
│   ├── services/
│   └── main.ts
├── package.json
└── tsconfig.json
```

# 🗁 Basic Validation Decorators

A validation decorator defines a constraint on a class property.

Example:

```typescript
import {
  IsEmail,
  IsInt,
  IsString,
  Min,
} from "class-validator";

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsInt()
  @Min(18)
  age: number;
}
```

Each decorator represents a validation rule.

| Decorator | Purpose |
| --- | --- |
| `@IsString()` | Requires a string |
| `@IsNumber()` | Requires a number |
| `@IsInt()` | Requires an integer |
| `@IsBoolean()` | Requires a boolean |
| `@IsEmail()` | Validates an email address |
| `@IsUrl()` | Validates a URL |
| `@IsUUID()` | Validates a UUID |
| `@IsDate()` | Requires a JavaScript Date |
| `@IsArray()` | Requires an array |
| `@IsObject()` | Requires an object |
| `@IsEnum()` | Requires an enum value |
| `@IsOptional()` | Skips validation for null or undefined |
| `@IsDefined()` | Requires a defined value |

Decorators can be combined to enforce multiple constraints on one property.

# 🗁 String Validation

`class-validator` provides several decorators for string validation.

**String**

```typescript
@IsString()
name: string;
```

**Minimum length**

```typescript
@MinLength(3)
username: string;
```

**Maximum length**

```typescript
@MaxLength(30)
username: string;
```

**Exact length**

```typescript
@Length(3, 30)
username: string;
```

**Email**

```typescript
@IsEmail()
email: string;
```

**URL**

```typescript
@IsUrl()
website: string;
```

**UUID**

```typescript
@IsUUID()
id: string;
```

**Alphanumeric**

```typescript
@IsAlphanumeric()
username: string;
```

**Regular expression**

```typescript
@Matches(/^[a-zA-Z0-9_]+$/)
username: string;
```

**Not empty**

```typescript
@IsNotEmpty()
name: string;
```

**Contains**

```typescript
@Contains("node")
description: string;
```

Combine multiple decorators:

```typescript
import {
  IsString,
  IsNotEmpty,
  MinLength,
  MaxLength,
} from "class-validator";

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MinLength(2)
  @MaxLength(100)
  name: string;
}
```

# 🗁 Number Validation

Number validation decorators enforce numeric constraints.

**Number**

```typescript
@IsNumber()
price: number;
```

**Integer**

```typescript
@IsInt()
age: number;
```

**Minimum**

```typescript
@Min(18)
age: number;
```

**Maximum**

```typescript
@Max(120)
age: number;
```

**Positive**

```typescript
@IsPositive()
amount: number;
```

**Negative**

```typescript
@IsNegative()
temperature: number;
```

**Greater than**

```typescript
@Min(1)
quantity: number;
```

**Finite number**

```typescript
@IsNumber({ allowNaN: false, allowInfinity: false })
score: number;
```

Example:

```typescript
export class CreateProductDto {
  @IsNumber()
  @Min(0)
  price: number;

  @IsInt()
  @Min(1)
  @Max(1000)
  quantity: number;
}
```

# 🗁 Boolean Validation

Use `@IsBoolean()` to require a boolean value.

```typescript
import { IsBoolean } from "class-validator";

export class UpdateUserDto {
  @IsBoolean()
  isActive: boolean;
}
```

Valid:

```typescript
true
false
```

Invalid:

```typescript
"true"
"false"
1
0
```

Remember that TypeScript type annotations do not automatically convert incoming JSON values.

If an API receives `"true"` as a string, it must be transformed explicitly before boolean validation can succeed.

# 🗁 Required Properties

Properties are normally validated according to the decorators applied to them.

For example:

```typescript
import {
  IsDefined,
  IsString,
} from "class-validator";

export class CreateUserDto {
  @IsDefined()
  @IsString()
  name: string;
}
```

`@IsDefined()` requires a property to be present and not `undefined` or `null`.

Use it when a field must exist even if other validation options permit missing values.

# 🗁 Optional Properties

Use `@IsOptional()` when a property may be omitted.

```typescript
import {
  IsOptional,
  IsString,
} from "class-validator";

export class UpdateUserDto {
  @IsOptional()
  @IsString()
  nickname?: string;
}
```

If `nickname` is `null` or `undefined`, the remaining validators on that property are skipped.

For an optional update field, this is useful because the client can leave the property out.

If `null` must be rejected while omission is allowed, use a conditional validation approach instead of relying on `@IsOptional()`.

# 🗁 Nullable Properties

`@IsOptional()` skips validation for both `null` and `undefined`.

If the application needs to distinguish between those values, use a custom condition.

For example:

```typescript
import {
  ValidateIf,
  IsString,
} from "class-validator";

export class UpdateUserDto {
  @ValidateIf((object, value) => value !== undefined)
  @IsString()
  nickname?: string | null;
}
```

With this rule:

* An omitted property is allowed.
* A string is allowed.
* `null` is rejected by `@IsString()`.

The distinction matters when designing PATCH endpoints where omission and explicit null may represent different operations.

# 🗁 Array Validation

Use `@IsArray()` to require an array.

```typescript
import { IsArray } from "class-validator";

export class CreatePostDto {
  @IsArray()
  tags: string[];
}
```

Validate the elements:

```typescript
import {
  IsArray,
  IsString,
  ArrayMinSize,
  ArrayMaxSize,
  IsNotEmpty,
} from "class-validator";

export class CreatePostDto {
  @IsArray()
  @ArrayMinSize(1)
  @ArrayMaxSize(10)
  @IsString({ each: true })
  @IsNotEmpty({ each: true })
  tags: string[];
}
```

The `each: true` option applies a validator to every array element.

Without it, a property-level decorator may validate the array value rather than each element.

# 🗁 Array Size and Uniqueness

Array decorators provide additional constraints.

**Minimum size**

```typescript
@ArrayMinSize(1)
tags: string[];
```

**Maximum size**

```typescript
@ArrayMaxSize(10)
tags: string[];
```

**Exact size**

```typescript
@ArrayNotEmpty()
tags: string[];
```

**Unique values**

```typescript
@ArrayUnique()
tags: string[];
```

For arrays of objects, uniqueness can be based on a property:

```typescript
@ArrayUnique((item) => item.id)
products: Product[];
```

This requires a suitable object structure and a stable identifier.

# 🗁 Enumeration Validation

Use `@IsEnum()` to restrict a property to predefined values.

Example:

```typescript
export enum UserRole {
  USER = "user",
  ADMIN = "admin",
  MODERATOR = "moderator",
}
```

Create a DTO:

```typescript
import { IsEnum } from "class-validator";

export class CreateUserDto {
  @IsEnum(UserRole)
  role: UserRole;
}
```

Valid values:

```typescript
"user"
"admin"
"moderator"
```

Enums are useful for:

* User roles.
* Account statuses.
* Order statuses.
* Payment methods.
* Application categories.

# 🗁 Date Validation

Use `@IsDate()` to validate JavaScript `Date` instances.

```typescript
import { IsDate } from "class-validator";

export class CreateEventDto {
  @IsDate()
  startsAt: Date;
}
```

Incoming JSON normally represents dates as strings.

Use `class-transformer` to convert an ISO date string into a JavaScript `Date` object.

```typescript
import { Type } from "class-transformer";
import { IsDate } from "class-validator";

export class CreateEventDto {
  @Type(() => Date)
  @IsDate()
  startsAt: Date;
}
```

Alternatively, use `@IsDateString()` when the API contract expects a date string.

```typescript
import { IsDateString } from "class-validator";

export class CreateEventDto {
  @IsDateString()
  startsAt: string;
}
```

Choose the approach that matches the actual representation expected by the API.

# 🗁 Nested Object Validation

Nested DTOs require more than simply declaring a property type.

Use `@ValidateNested()` and `@Type()`.

Example:

```typescript
import {
  IsString,
  ValidateNested,
} from "class-validator";

import { Type } from "class-transformer";

export class AddressDto {
  @IsString()
  city: string;

  @IsString()
  country: string;
}

export class CreateUserDto {
  @IsString()
  name: string;

  @ValidateNested()
  @Type(() => AddressDto)
  address: AddressDto;
}
```

Example request:

```json
{
  "name": "Muhammad",
  "address": {
    "city": "Dhaka",
    "country": "Bangladesh"
  }
}
```

`@Type(() => AddressDto)` helps convert the nested plain object into an `AddressDto` instance.

`@ValidateNested()` instructs class-validator to validate the nested instance.

Both are important when working with nested request data.

# 🗁 Arrays of Nested Objects

The same approach works for arrays of nested DTOs.

```typescript
import {
  IsArray,
  ValidateNested,
} from "class-validator";

import { Type } from "class-transformer";

export class ProductDto {
  @IsString()
  name: string;

  @IsNumber()
  price: number;
}

export class CreateOrderDto {
  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => ProductDto)
  products: ProductDto[];
}
```

Each product is validated against `ProductDto`.

This is useful for:

* Orders.
* Shopping carts.
* Bulk operations.
* Nested API payloads.
* Collections of structured records.

# 🗁 Conditional Validation

Use `@ValidateIf()` when validation depends on another property or a condition.

Example:

```typescript
import {
  IsString,
  IsOptional,
  ValidateIf,
} from "class-validator";

export class CreateAccountDto {
  @IsString()
  accountType: string;

  @ValidateIf((object) => object.accountType === "business")
  @IsString()
  companyName: string;
}
```

When `accountType` is `"business"`, `companyName` is validated.

For other account types, the validation decorators on `companyName` are skipped.

A more explicit example can distinguish optional and conditional requirements:

```typescript
export class CreateAccountDto {
  @IsString()
  accountType: string;

  @ValidateIf((object) => object.accountType === "business")
  @IsNotEmpty()
  @IsString()
  companyName: string;
}
```

Conditional validation is useful for:

* Different registration types.
* Payment methods.
* Shipping options.
* Account configurations.
* Optional form sections.

# 🗁 Cross-Field Validation

Some validation rules depend on multiple properties.

For example, a password confirmation field must match the password.

A custom decorator can implement this rule.

```typescript
import {
  registerDecorator,
  ValidationArguments,
  ValidationOptions,
} from "class-validator";

export function Match(
  property: string,
  validationOptions?: ValidationOptions
) {
  return function (object: object, propertyName: string) {
    registerDecorator({
      name: "match",
      target: object.constructor,
      propertyName,
      constraints: [property],
      options: validationOptions,

      validator: {
        validate(value: unknown, args: ValidationArguments) {
          const [relatedPropertyName] = args.constraints;

          const relatedValue = (
            args.object as Record<string, unknown>
          )[relatedPropertyName];

          return value === relatedValue;
        },
      },
    });
  };
}
```

Use it:

```typescript
import {
  IsString,
  MinLength,
} from "class-validator";

export class RegisterDto {
  @IsString()
  @MinLength(12)
  password: string;

  @IsString()
  @Match("password", {
    message: "Passwords do not match",
  })
  confirmPassword: string;
}
```

This approach allows reusable cross-field validation rules.

# 🗁 Custom Validation Decorators

When built-in decorators cannot express a rule, create a custom validator.

Example:

```typescript
import {
  registerDecorator,
  ValidationOptions,
} from "class-validator";

export function IsNotReserved(
  validationOptions?: ValidationOptions
) {
  return function (object: object, propertyName: string) {
    registerDecorator({
      name: "isNotReserved",
      target: object.constructor,
      propertyName,
      options: validationOptions,

      validator: {
        validate(value: unknown) {
          if (typeof value !== "string") {
            return false;
          }

          const reserved = [
            "admin",
            "root",
            "system",
          ];

          return !reserved.includes(value.toLowerCase());
        },
      },
    });
  };
}
```

Use it:

```typescript
export class CreateUserDto {
  @IsString()
  @IsNotReserved({
    message: "This username is reserved",
  })
  username: string;
}
```

Custom decorators are useful when the same validation rule appears in multiple DTOs.

# 🗁 Asynchronous Validation

Custom validators can perform asynchronous operations.

For example, an asynchronous validator may check whether a username is available.

However, database uniqueness is usually better handled in an application service because concurrent requests can still race between validation and insertion.

A simplified custom constraint:

```typescript
import {
  ValidatorConstraint,
  ValidatorConstraintInterface,
} from "class-validator";

@ValidatorConstraint({
  name: "isAllowedUsername",
  async: true,
})
export class IsAllowedUsernameConstraint
  implements ValidatorConstraintInterface {

  async validate(value: string) {
    return value.length >= 3;
  }

  defaultMessage() {
    return "Username must contain at least 3 characters";
  }
}
```

Register the constraint with a custom decorator when it needs to be reused.

Asynchronous validation is useful for external checks, but avoid turning DTO validation into a layer of complex business operations.

# 🗁 Custom Validation Messages

Validation decorators support custom messages.

Example:

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
} from "class-validator";

export class CreateUserDto {
  @IsString({
    message: "Name must be a string",
  })
  @MinLength(2, {
    message: "Name must contain at least 2 characters",
  })
  name: string;

  @IsEmail({}, {
    message: "Enter a valid email address",
  })
  email: string;
}
```

Custom messages make API responses more useful.

For localization, keep application error codes separate from translated message text.

# 🗁 Validation Groups

Validation groups allow different validation rules to apply in different application contexts.

Example:

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
} from "class-validator";

export class UserDto {
  @IsString()
  name: string;

  @IsEmail({}, {
    groups: ["create", "update"],
  })
  email: string;

  @MinLength(12, {
    groups: ["create"],
  })
  password: string;
}
```

Validate using a group:

```typescript
import { validate } from "class-validator";

const errors = await validate(user, {
  groups: ["create"],
});
```

Another group:

```typescript
const errors = await validate(user, {
  groups: ["update"],
});
```

Groups are useful when create and update operations require different validation rules.

However, separate DTO classes are often easier to understand and maintain when the differences become substantial.

# 🗁 Validation Execution

`class-validator` provides a `validate()` function that checks a class instance.

Example:

```typescript
import {
  validate,
  IsEmail,
  IsString,
} from "class-validator";

class UserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;
}

const user = new UserDto();

user.name = "Muhammad";
user.email = "invalid";

const errors = await validate(user);

console.log(errors);
```

The result is an array of `ValidationError` objects.

Each error can contain:

* `property`: Property name.
* `constraints`: Failed validation rules.
* `children`: Nested validation errors.
* `target`: Original object, depending on options.
* `value`: Submitted property value, depending on options.

For API responses, avoid returning raw validation errors without formatting them.

# 🗁 Converting Plain Objects into Class Instances

An important detail: `class-validator` validates class instances.

An ordinary object received from `express.json()` is not automatically an instance of a DTO class.

Use `plainToInstance()` from `class-transformer`.

```typescript
import { plainToInstance } from "class-transformer";

const dto = plainToInstance(CreateUserDto, req.body);
```

Then validate:

```typescript
import { validate } from "class-validator";

const errors = await validate(dto);
```

This allows class-validator to access the decorator metadata associated with the DTO class.

# 🗁 Validation with Express

`class-validator` can be integrated into Express through reusable middleware.

Create a DTO:

`src/dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsInt,
  IsString,
  Max,
  Min,
  MinLength,
} from "class-validator";

export class CreateUserDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsEmail()
  email: string;

  @IsInt()
  @Min(18)
  @Max(120)
  age: number;
}
```

Create validation middleware:

`src/middleware/validate.ts`

```typescript
import type {
  Request,
  Response,
  NextFunction,
} from "express";

import { plainToInstance } from "class-transformer";
import { validate } from "class-validator";

export function validateDto(
  DtoClass: new () => object
) {
  return async (
    req: Request,
    res: Response,
    next: NextFunction
  ) => {
    try {
      const dto = plainToInstance(
        DtoClass,
        req.body
      );

      const errors = await validate(dto, {
        whitelist: true,
        forbidNonWhitelisted: true,
      });

      if (errors.length > 0) {
        return res.status(400).json({
          message: "Request validation failed",
          errors: errors.map((error) => ({
            field: error.property,
            constraints: error.constraints,
          })),
        });
      }

      res.locals.validatedBody = dto;

      next();
    } catch (error) {
      next(error);
    }
  };
}
```

Use the middleware:

```typescript
app.post(
  "/api/users",
  validateDto(CreateUserDto),
  (req, res) => {
    const user = res.locals.validatedBody;

    res.status(201).json({
      message: "User created",
      data: user,
    });
  }
);
```

For production use, add recursive formatting for nested validation errors and ensure that unknown properties are handled according to the API contract.

# 🗁 Whitelisting and Unknown Properties

`class-validator` provides validation options for controlling properties without decorators.

**Whitelist**

```typescript
const errors = await validate(dto, {
  whitelist: true,
});
```

Properties without validation decorators are removed from the object.

**Forbid non-whitelisted properties**

```typescript
const errors = await validate(dto, {
  whitelist: true,
  forbidNonWhitelisted: true,
});
```

Instead of silently removing unexpected properties, validation fails.

**Skip missing properties**

```typescript
const errors = await validate(dto, {
  skipMissingProperties: true,
});
```

This skips validation for missing properties.

**Stop after the first error**

```typescript
const errors = await validate(dto, {
  stopAtFirstError: true,
});
```

Choose these options carefully.

For sensitive APIs, `whitelist` combined with `forbidNonWhitelisted` is often a useful default.

# 🗁 Nested Validation Errors

Nested DTOs can produce nested `ValidationError` structures.

Example:

```typescript
const errors = await validate(dto, {
  validationError: {
    target: false,
    value: false,
  },
});
```

The `target: false` and `value: false` options prevent the original object and submitted values from appearing in error objects.

A nested formatter can recursively convert the errors into field paths.

```typescript
import { ValidationError } from "class-validator";

function formatErrors(
  errors: ValidationError[],
  parentPath = ""
): Array<{
  field: string;
  messages: string[];
}> {
  return errors.flatMap((error) => {
    const field = parentPath
      ? `${parentPath}.${error.property}`
      : error.property;

    const current = error.constraints
      ? [{
          field,
          messages: Object.values(error.constraints),
        }]
      : [];

    return [
      ...current,
      ...formatErrors(error.children ?? [], field),
    ];
  });
}
```

This produces field paths such as:

```text
address.city
address.postalCode
```

A consistent field-path format makes frontend integration easier.

# 🗁 NestJS Integration

NestJS provides built-in integration with `class-validator` through `ValidationPipe`.

Install:

```bash
npm install class-validator class-transformer
```

Create a DTO:

`src/users/dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsInt,
  IsString,
  Min,
  MinLength,
} from "class-validator";

export class CreateUserDto {
  @IsString()
  @MinLength(2)
  name: string;

  @IsEmail()
  email: string;

  @IsInt()
  @Min(18)
  age: number;
}
```

Enable validation globally:

`src/main.ts`

```typescript
import { ValidationPipe } from "@nestjs/common";
import { NestFactory } from "@nestjs/core";

import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    })
  );

  await app.listen(3000);
}

bootstrap();
```

Use the DTO in a controller:

```typescript
import {
  Body,
  Controller,
  Post,
} from "@nestjs/common";

import { CreateUserDto } from "./dto/create-user.dto";

@Controller("users")
export class UsersController {
  @Post()
  create(@Body() dto: CreateUserDto) {
    return {
      message: "User created",
      data: dto,
    };
  }
}
```

NestJS automatically runs the validation pipeline before invoking the controller method.

Important options:

| Option | Purpose |
| --- | --- |
| `whitelist` | Remove properties without validation decorators |
| `forbidNonWhitelisted` | Reject unexpected properties |
| `transform` | Transform plain input into DTO instances |
| `skipMissingProperties` | Skip missing properties |
| `stopAtFirstError` | Stop after the first error per property |
| `disableErrorMessages` | Suppress detailed validation messages |
| `exceptionFactory` | Customize the validation exception |

# 🗁 Custom NestJS Validation Responses

NestJS allows the error response format to be customized using `exceptionFactory`.

Example:

```typescript
import {
  ValidationPipe,
  BadRequestException,
} from "@nestjs/common";

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,

    exceptionFactory: (errors) => {
      return new BadRequestException({
        message: "Request validation failed",
        code: "VALIDATION_ERROR",
        errors: errors.map((error) => ({
          field: error.property,
          messages: Object.values(
            error.constraints ?? {}
          ),
        })),
      });
    },
  })
);
```

For deeply nested DTOs, use a recursive formatter to preserve complete field paths.

This provides a consistent error structure across the application.

# 🗁 Common class-validator Mistakes

* Forgetting to convert plain objects into class instances.
* Assuming TypeScript interfaces can hold validation decorators.
* Forgetting `@ValidateNested()` for nested DTOs.
* Forgetting `@Type()` for nested object transformation.
* Using `@IsOptional()` when null should be rejected.
* Forgetting `each: true` when validating array elements.
* Assuming TypeScript types automatically convert HTTP input.
* Returning raw validation errors to API clients.
* Exposing submitted values in validation responses.
* Using decorators for complex business operations.
* Forgetting that whitelist behavior depends on validation metadata.
* Defining large DTOs with too many unrelated responsibilities.

# 🗁 Best Practices

* Use DTO classes for incoming request validation.
* Keep DTOs separate from database entities.
* Apply explicit decorators to required properties.
* Use `@IsOptional()` only when null should also skip validation.
* Use `@ValidateNested()` and `@Type()` for nested structures.
* Use `each: true` for per-element array validation.
* Enable `whitelist` for controlled request properties.
* Consider `forbidNonWhitelisted` for sensitive operations.
* Use `transform` when class instances or explicit conversions are needed.
* Keep custom validators reusable and focused.
* Format validation errors consistently.
* Disable exposure of raw target objects and submitted values.
* Keep validation rules separate from authorization and business logic.
* Test valid, invalid, and boundary inputs.

# 🗁 Key Takeaways

* `class-validator` is a decorator-based runtime validation library.
* Validation rules are defined on TypeScript class properties.
* Decorators describe constraints such as string, email, number, and minimum values.
* `validate()` checks class instances and returns validation errors.
* `class-transformer` converts plain objects into class instances.
* Nested objects require `@ValidateNested()` and usually `@Type()`.
* `each: true` applies decorators to array elements.
* Custom decorators support reusable validation rules.
* Validation groups support different validation contexts.
* NestJS provides built-in integration through `ValidationPipe`.
* Whitelisting helps control which request properties are accepted.
* DTO validation should remain separate from business logic and authorization.

# 🗁 Practical Exercises

* Install `class-validator` and `class-transformer`.
* Configure TypeScript decorators.
* Create a user registration DTO.
* Validate strings, numbers, and booleans.
* Practice required and optional fields.
* Validate nested address objects.
* Validate arrays of nested objects.
* Create enum validation rules.
* Implement conditional validation.
* Create a password confirmation decorator.
* Implement a reusable custom validator.
* Practice validation groups.
* Convert plain request objects into DTO instances.
* Create reusable Express validation middleware.
* Enable NestJS global validation.
* Reject unexpected request properties.
* Build a recursive validation error formatter.
* Write tests for valid and invalid DTOs.

# 🗁 Further Reading

* [class-validator Documentation](https://github.com/typestack/class-validator)
* [class-validator Decorators](https://github.com/typestack/class-validator#validation-decorators)
* [class-transformer Documentation](https://github.com/typestack/class-transformer)
* [NestJS Validation](https://docs.nestjs.com/techniques/validation)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Express Documentation](https://expressjs.com/)
