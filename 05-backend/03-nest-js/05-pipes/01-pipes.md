# NestJS Pipes

Pipes are a fundamental part of the NestJS request lifecycle.

They are used to transform incoming data and validate it before the data reaches a route handler.

For example, consider an endpoint that retrieves a user by ID:

```http
GET /users/123
```

The route parameter `123` arrives as a string.

However, the application may need it as a number.

A pipe can transform the incoming value:

```typescript
@Get(':id')
findOne(
  @Param('id', ParseIntPipe) id: number,
) {
  return this.usersService.findOne(id);
}
```

Here, `ParseIntPipe` converts the route parameter into an integer.

If the value cannot be converted into a valid integer, NestJS rejects the request with a `400 Bad Request` response.

Pipes are commonly used for:

* Transforming route parameters.
* Validating query parameters.
* Validating request bodies.
* Converting strings into numbers or booleans.
* Validating DTOs.
* Enforcing application input rules.

# 🗁 What Is a Pipe?

A pipe is a class that implements the `PipeTransform` interface.

A pipe receives an input value and returns either:

* A transformed value.
* The original value after successful validation.

If validation fails, a pipe throws an exception.

NestJS provides built-in pipes and allows developers to create custom pipes.

The general execution model is:

```text
Incoming Request
       |
       v
   Route Parameter
       |
       v
      Pipe
       |
       +----> Transform Data
       |
       +----> Validate Data
       |
       v
  Controller Handler
```

The controller receives the value returned by the pipe.

# 🗁 Understanding the PipeTransform Interface

Every custom pipe implements the `PipeTransform` interface.

Example:

```typescript
import {
  Injectable,
  PipeTransform,
} from '@nestjs/common';

@Injectable()
export class CustomPipe implements PipeTransform {
  transform(value: unknown) {
    return value;
  }
}
```

The `transform()` method receives the incoming value.

It can:

* Return a modified value.
* Return the original value.
* Throw an exception when validation fails.

The interface also supports a second argument containing metadata about the decorated parameter.

```typescript
transform(
  value: unknown,
  metadata: ArgumentMetadata,
) {
  return value;
}
```

`ArgumentMetadata` provides information such as:

| Property | Description |
| --- | --- |
| `type` | Parameter location: `body`, `query`, `param`, or `custom` |
| `metatype` | Runtime type of the parameter, when available |
| `data` | Optional value passed to the parameter decorator |

Example:

```typescript
import {
  Injectable,
  PipeTransform,
  ArgumentMetadata,
} from '@nestjs/common';

@Injectable()
export class LoggingPipe implements PipeTransform {
  transform(
    value: unknown,
    metadata: ArgumentMetadata,
  ) {
    console.log({
      value,
      type: metadata.type,
      metatype: metadata.metatype?.name,
      data: metadata.data,
    });

    return value;
  }
}
```

This is useful when building pipes that behave differently depending on the parameter being processed.

# 🗁 Built-in Pipes

NestJS provides several built-in pipes for common transformation and validation requirements.

| Pipe | Purpose |
| --- | --- |
| `ParseIntPipe` | Converts a value into an integer |
| `ParseFloatPipe` | Converts a value into a floating-point number |
| `ParseBoolPipe` | Parses a boolean value |
| `ParseArrayPipe` | Parses and validates an array |
| `ParseUUIDPipe` | Validates UUID values |
| `ParseEnumPipe` | Validates enum values |
| `ParseDatePipe` | Parses date values |
| `DefaultValuePipe` | Supplies a default value when input is undefined |
| `ValidationPipe` | Validates and optionally transforms DTO objects |

Some pipes transform values, some validate them, and some perform both operations.

# 🗁 Using ParseIntPipe

`ParseIntPipe` converts a route parameter or another string input into an integer.

Example:

```typescript
import {
  Controller,
  Get,
  Param,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(
    @Param('id', ParseIntPipe) id: number,
  ) {
    return {
      id,
      type: typeof id,
    };
  }
}
```

Request:

```http
GET /users/123
```

Result:

```json
{
  "id": 123,
  "type": "number"
}
```

Invalid request:

```http
GET /users/abc
```

NestJS responds with `400 Bad Request`.

The pipe prevents invalid input from reaching the controller handler.

# 🗁 Using ParseFloatPipe

`ParseFloatPipe` validates and converts a value into a floating-point number.

Example:

```typescript
@Get('price/:amount')
getPrice(
  @Param('amount', ParseFloatPipe) amount: number,
) {
  return {
    amount,
    type: typeof amount,
  };
}
```

Request:

```http
GET /users/price/19.99
```

Result:

```json
{
  "amount": 19.99,
  "type": "number"
}
```

Invalid numeric input results in a `400 Bad Request` response.

# 🗁 Using ParseBoolPipe

`ParseBoolPipe` parses boolean values.

Example:

```typescript
@Get()
findAll(
  @Query('active', ParseBoolPipe) active: boolean,
) {
  return {
    active,
  };
}
```

Request:

```http
GET /users?active=true
```

Result:

```json
{
  "active": true
}
```

The pipe accepts recognized boolean representations and rejects invalid values.

This is useful for query parameters such as:

* `active`
* `verified`
* `published`
* `enabled`

# 🗁 Using ParseUUIDPipe

UUIDs are commonly used as identifiers in distributed systems and database-backed applications.

NestJS provides `ParseUUIDPipe` to validate UUID parameters.

Example:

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
    @Param('id', new ParseUUIDPipe({ version: '4' }))
    id: string,
  ) {
    return {
      id,
    };
  }
}
```

Request:

```http
GET /users/550e8400-e29b-41d4-a716-446655440000
```

The pipe checks whether the value matches the expected UUID format and version.

Invalid UUID values produce a `400 Bad Request` response.

# 🗁 Using ParseEnumPipe

Enums provide a fixed set of permitted values.

Example:

```typescript
export enum UserRole {
  ADMIN = 'admin',
  USER = 'user',
  MODERATOR = 'moderator',
}
```

Use `ParseEnumPipe`:

```typescript
@Get('role/:role')
findByRole(
  @Param('role', new ParseEnumPipe(UserRole))
  role: UserRole,
) {
  return {
    role,
  };
}
```

Valid request:

```http
GET /users/role/admin
```

Invalid request:

```http
GET /users/role/superuser
```

The pipe rejects values that do not belong to the enum.

This is useful for filtering, role selection, status fields, and other constrained inputs.

# 🗁 Using ParseArrayPipe

`ParseArrayPipe` validates array input and can transform individual array elements.

Example:

```typescript
@Get()
findMany(
  @Query(
    'ids',
    new ParseArrayPipe({
      items: Number,
      separator: ',',
    }),
  )
  ids: number[],
) {
  return {
    ids,
  };
}
```

Request:

```http
GET /users?ids=1,2,3
```

Result:

```json
{
  "ids": [1, 2, 3]
}
```

You can configure the expected item type and separator.

Example with strings:

```typescript
@Get('tags')
findByTags(
  @Query(
    'tags',
    new ParseArrayPipe({
      items: String,
      separator: ',',
    }),
  )
  tags: string[],
) {
  return tags;
}
```

Use array pipes when an endpoint accepts multiple values through a single parameter.

# 🗁 Using DefaultValuePipe

Query parameters are often optional.

`DefaultValuePipe` supplies a value when the incoming parameter is `undefined`.

Example:

```typescript
import {
  Controller,
  Get,
  Query,
  DefaultValuePipe,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  findAll(
    @Query(
      'page',
      new DefaultValuePipe(1),
      ParseIntPipe,
    )
    page: number,
  ) {
    return {
      page,
    };
  }
}
```

Request without a page:

```http
GET /users
```

Result:

```json
{
  "page": 1
}
```

Request with a page:

```http
GET /users?page=5
```

Result:

```json
{
  "page": 5
}
```

The order matters.

The default value is supplied before `ParseIntPipe` processes it.

# 🗁 Combining Multiple Pipes

Multiple pipes can be applied to the same parameter.

They execute in the order in which they are declared.

Example:

```typescript
@Get()
findAll(
  @Query(
    'page',
    new DefaultValuePipe(1),
    ParseIntPipe,
  )
  page: number,
) {
  return {
    page,
  };
}
```

Execution:

```text
Incoming Query Parameter
          |
          v
DefaultValuePipe
          |
          v
ParseIntPipe
          |
          v
Controller Handler
```

This pattern is useful when an input requires multiple transformation steps.

# 🗁 Understanding ValidationPipe

`ValidationPipe` is one of the most important built-in NestJS pipes.

It validates incoming request data using DTO classes and validation decorators.

For example, consider a user registration endpoint.

Create a DTO:

```typescript
import {
  IsEmail,
  IsString,
  MinLength,
  MaxLength,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  @MinLength(2)
  @MaxLength(50)
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

Create a controller:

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
    return {
      message: 'User created',
      data: createUserDto,
    };
  }
}
```

Register validation globally:

```typescript
import {
  ValidationPipe,
} from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe(),
  );

  await app.listen(3000);
}
```

Install the required packages if they are not already installed:

```bash
npm install class-validator class-transformer
```

Now NestJS validates incoming request bodies against the DTO rules.

Invalid data is rejected before reaching the controller handler.

# 🗁 Transforming Values with ValidationPipe

`ValidationPipe` supports automatic transformation.

Example:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    transform: true,
  }),
);
```

With transformation enabled, NestJS can transform plain incoming objects into DTO instances.

It can also perform primitive conversion for decorated route parameters and query parameters when the relevant runtime metadata is available.

Example:

```typescript
@Get()
findAll(
  @Query('page') page: number,
) {
  return {
    page,
    type: typeof page,
  };
}
```

With transformation enabled, NestJS can convert the incoming query value into a number based on the parameter's declared type.

For complex input, explicit transformation rules and validation remain important.

# 🗁 Whitelisting Properties

A client may send properties that are not defined in a DTO.

For example:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "isAdmin": true
}
```

Suppose `CreateUserDto` does not define `isAdmin`.

Use `whitelist`:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
  }),
);
```

Properties without validation decorators are stripped from the validated object.

This helps prevent unexpected fields from entering application logic.

For stronger enforcement, use `forbidNonWhitelisted`:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
  }),
);
```

Now requests containing unexpected properties are rejected instead of silently stripping those properties.

This is particularly useful when strict request contracts are required.

# 🗁 Other Useful ValidationPipe Options

NestJS provides several options for controlling validation behavior.

| Option | Purpose |
| --- | --- |
| `transform` | Transforms incoming values into appropriate types and DTO instances |
| `whitelist` | Removes properties without validation decorators |
| `forbidNonWhitelisted` | Rejects unexpected properties |
| `skipMissingProperties` | Skips validation for missing properties |
| `skipNullProperties` | Skips validation for `null` properties |
| `skipUndefinedProperties` | Skips validation for `undefined` properties |
| `forbidUnknownValues` | Controls rejection of unknown objects by the validator |
| `exceptionFactory` | Customizes the exception created for validation errors |

Example configuration:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    transform: true,
    whitelist: true,
    forbidNonWhitelisted: true,
    forbidUnknownValues: true,
  }),
);
```

Choose validation options according to the API contract.

Do not enable options without understanding how they affect missing, null, and unexpected values.

# 🗁 Creating a Custom Pipe

NestJS allows developers to create custom pipes for application-specific requirements.

For example, create a pipe that validates whether a value is a positive integer.

```typescript
import {
  Injectable,
  PipeTransform,
  BadRequestException,
} from '@nestjs/common';

@Injectable()
export class PositiveIntPipe implements PipeTransform {
  transform(value: unknown) {
    const parsedValue = Number(value);

    if (
      !Number.isInteger(parsedValue) ||
      parsedValue <= 0
    ) {
      throw new BadRequestException(
        'Value must be a positive integer',
      );
    }

    return parsedValue;
  }
}
```

Use the pipe:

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

Request:

```http
GET /users/10
```

The pipe returns the number `10`.

Invalid request:

```http
GET /users/-5
```

The pipe throws a `400 Bad Request` exception.

This allows application-specific validation logic to be reused across multiple endpoints.

# 🗁 Custom Pipe with ArgumentMetadata

Custom pipes can inspect the parameter metadata supplied by NestJS.

Example:

```typescript
import {
  Injectable,
  PipeTransform,
  ArgumentMetadata,
} from '@nestjs/common';

@Injectable()
export class DebugPipe implements PipeTransform {
  transform(
    value: unknown,
    metadata: ArgumentMetadata,
  ) {
    console.log({
      value,
      parameterType: metadata.type,
      parameterName: metadata.data,
    });

    return value;
  }
}
```

The metadata helps a pipe understand where the incoming value originated.

For example:

* `param` identifies route parameters.
* `query` identifies query parameters.
* `body` identifies request body values.
* `custom` identifies custom-decorated parameters.

This is useful when building reusable pipes with parameter-specific behavior.

# 🗁 Applying Pipes at Different Levels

NestJS supports several pipe application levels.

**Parameter-level pipes**

Apply a pipe to one parameter.

```typescript
@Get(':id')
findOne(
  @Param('id', ParseIntPipe) id: number,
) {
  return {
    id,
  };
}
```

**Method-level pipes**

Apply a pipe to the arguments of one route handler.

```typescript
@UsePipes(new ValidationPipe())
@Post()
create(
  @Body() createUserDto: CreateUserDto,
) {
  return createUserDto;
}
```

**Controller-level pipes**

Apply a pipe to all applicable parameters handled by a controller.

```typescript
@UsePipes(new ValidationPipe())
@Controller('users')
export class UsersController {}
```

**Global pipes**

Apply pipes across the application.

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    transform: true,
    whitelist: true,
  }),
);
```

The scope determines where the pipe is applied.

Global pipes are commonly used for shared request validation policies.

# 🗁 Pipe Execution Order

Understanding execution order is important when combining pipes.

NestJS processes route arguments through pipes before invoking the route handler.

For multiple pipes applied to one parameter, they execute in their declared order.

For pipes applied at different levels, the general order is:

```text
Global Pipes
     |
     v
Controller Pipes
     |
     v
Route Handler Pipes
     |
     v
Parameter Pipes
     |
     v
Controller Method
```

Within a particular parameter, the declared pipe sequence determines the transformation chain.

A pipe that runs later receives the value returned by the previous pipe.

This is why transformation order matters.

# 🗁 Pipes vs Middleware

Middleware and pipes both process incoming requests, but they serve different responsibilities.

| Feature | Middleware | Pipes |
| --- | --- | --- |
| Primary purpose | Request preprocessing | Validation and transformation |
| Typical input | Request and response objects | Individual handler arguments |
| Common use | Logging, request IDs, authentication preprocessing | Parsing IDs and validating DTOs |
| Handler awareness | Generally not tied to a specific parameter | Connected to route arguments |
| Output | Continues request processing | Supplies transformed argument values |
| Typical placement | Before route handler execution | Immediately before argument consumption |

Example middleware:

```typescript
@Injectable()
export class RequestLoggerMiddleware
  implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    console.log(req.method, req.url);

    next();
  }
}
```

Example pipe:

```typescript
@Get(':id')
findOne(
  @Param('id', ParseIntPipe) id: number,
) {
  return this.usersService.findOne(id);
}
```

Use middleware for general request processing and pipes for argument validation and transformation.

# 🗁 Pipes vs Guards

Guards determine whether a request is allowed to reach the route handler.

Pipes validate and transform the values passed to the handler.

| Feature | Guards | Pipes |
| --- | --- | --- |
| Main responsibility | Authorization and access decisions | Input validation and transformation |
| Main interface | `CanActivate` | `PipeTransform` |
| Typical use | Role checks and permission checks | Parsing IDs and validating DTOs |
| Execution purpose | Decide whether execution can continue | Prepare valid handler arguments |

A guard might verify that a user has permission to create a resource.

A pipe might validate the request body used to create that resource.

# 🗁 Global Validation Configuration

A typical NestJS application can configure validation centrally.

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

This provides a consistent validation policy across controllers.

A shared configuration also reduces repeated validation setup.

# 🗁 Common Pipe Mistakes

**Using TypeScript interfaces for DTO validation**

Interfaces disappear during compilation and do not provide runtime class metadata.

Use DTO classes with validation decorators.

**Forgetting validation decorators**

With `whitelist: true`, properties without validation decorators are removed.

**Forgetting to install validation dependencies**

`ValidationPipe` relies on `class-validator` and `class-transformer` for the common DTO validation workflow.

**Assuming TypeScript types validate requests**

TypeScript types do not validate incoming HTTP data at runtime.

**Applying transformation without validation**

Transformation changes values but does not automatically enforce every business rule.

**Using the wrong pipe order**

A parsing pipe may fail if it receives an unexpected value from an earlier pipe.

**Putting business logic inside pipes**

Pipes should focus on input transformation and validation. Complex application operations belong in services.

**Ignoring optional input**

Optional parameters should have explicit defaults or validation behavior.

**Using custom pipes for everything**

Built-in pipes already solve many common transformation and validation problems.

# 🗁 Best Practices

* Use built-in pipes for common transformations.
* Use `ValidationPipe` for DTO validation.
* Define DTOs as classes.
* Validate untrusted data at application boundaries.
* Enable `transform` when automatic transformation is appropriate.
* Use `whitelist` to control accepted request properties.
* Consider `forbidNonWhitelisted` for strict API contracts.
* Keep custom pipes focused on one responsibility.
* Throw appropriate NestJS exceptions when validation fails.
* Apply pipes at the narrowest suitable scope.
* Keep business logic inside services.
* Use explicit validation rules for optional and nullable values.
* Test both valid and invalid input.
* Do not rely on TypeScript types as runtime validation.

# 🗁 Key Takeaways

* Pipes validate and transform incoming handler arguments.
* Custom pipes implement `PipeTransform`.
* The `transform()` method receives the incoming value.
* Built-in pipes handle common parsing and validation requirements.
* `ValidationPipe` integrates with DTO classes and validation decorators.
* `transform` enables supported runtime value transformations.
* `whitelist` removes properties without validation decorators.
* `forbidNonWhitelisted` rejects unexpected properties.
* Pipes can be applied globally, at controller level, at method level, or at parameter level.
* Pipes execute before the controller handler receives its arguments.
* Middleware, guards, and pipes have different responsibilities.

# 🗁 Practice Exercises

* Use `ParseIntPipe` to validate a user ID.
* Use `ParseFloatPipe` to parse a product price.
* Use `ParseBoolPipe` for an `active` query parameter.
* Validate UUID route parameters.
* Create an enum and validate it with `ParseEnumPipe`.
* Parse comma-separated IDs with `ParseArrayPipe`.
* Provide a default pagination page using `DefaultValuePipe`.
* Combine multiple pipes on one parameter.
* Create a custom pipe that accepts only positive integers.
* Create a custom pipe that validates a username format.
* Configure a global `ValidationPipe`.
* Create a DTO with email, string length, and required-field validation.
* Enable `transform`, `whitelist`, and `forbidNonWhitelisted`.
* Test valid and invalid request bodies.
* Compare the behavior of middleware, guards, and pipes.

The objective is to understand how NestJS pipes protect controller handlers by ensuring that incoming values are transformed and validated before application logic processes them.
