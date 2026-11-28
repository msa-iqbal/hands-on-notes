# NestJS Transformation Pipes

Transformation is an important part of processing incoming API data.

HTTP requests frequently deliver values as strings, even when the application expects numbers, booleans, dates, arrays, or structured objects.

For example:

```http
GET /products?page=2&limit=20
```

The query parameters arrive as strings:

```typescript
{
  page: '2',
  limit: '20',
}
```

However, application logic generally expects numeric values:

```typescript
{
  page: 2,
  limit: 20,
}
```

Transformation pipes solve this problem by converting incoming values into the formats expected by the application.

NestJS provides built-in parsing pipes, `ValidationPipe`, and the `PipeTransform` interface for implementing custom transformation logic.

# 🗁 What Is a Transformation Pipe?

A transformation pipe is a pipe that changes an incoming value into another representation before passing it to a controller handler.

For example:

```text
Incoming Request
       |
       v
  "123" (string)
       |
       v
 Transformation Pipe
       |
       v
   123 (number)
       |
       v
 Controller Handler
```

A transformation pipe can perform operations such as:

* String-to-number conversion.
* String-to-boolean conversion.
* Date parsing.
* String normalization.
* Default value assignment.
* Object transformation.
* Array conversion.
* Custom input normalization.

Transformation should produce predictable values and reject inputs that cannot be converted safely.

# 🗁 Transformation vs Validation

Transformation and validation are related but different responsibilities.

| Transformation | Validation |
| --- | --- |
| Changes the representation of data | Checks whether data satisfies rules |
| Converts strings into numbers | Checks whether a number is positive |
| Normalizes strings | Checks string length |
| Converts date strings into Date objects | Checks whether a date is valid |
| Produces a normalized value | Accepts or rejects a value |

Example:

```typescript
const value = Number('25');
```

The input has been transformed into a number.

However, transformation alone does not guarantee that the resulting value satisfies the application's requirements.

For example:

```typescript
const value = Number('abc');

console.log(value); // NaN
```

A reliable transformation pipe must validate the result when invalid conversions are not acceptable.

# 🗁 Built-in Parsing Pipes

NestJS provides several built-in pipes for common transformations.

| Pipe | Purpose |
| --- | --- |
| `ParseIntPipe` | Parses an integer |
| `ParseFloatPipe` | Parses a floating-point number |
| `ParseBoolPipe` | Parses a boolean |
| `ParseArrayPipe` | Parses an array |
| `DefaultValuePipe` | Supplies a default value |
| `ParseEnumPipe` | Validates an enum value |
| `ParseUUIDPipe` | Validates a UUID |
| `ValidationPipe` | Validates and optionally transforms request data |

Example:

```typescript
@Get(':id')
findOne(
  @Param('id', ParseIntPipe) id: number,
) {
  return this.usersService.findOne(id);
}
```

The route parameter is converted into an integer before the controller method receives it.

# 🗁 String-to-Number Transformation

Query parameters and route parameters normally arrive as strings.

Example request:

```http
GET /products?page=3
```

Without transformation, the value is:

```typescript
'3'
```

Use `ParseIntPipe`:

```typescript
import {
  Controller,
  Get,
  Query,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('products')
export class ProductsController {
  @Get()
  findAll(
    @Query('page', ParseIntPipe) page: number,
  ) {
    return {
      page,
      type: typeof page,
    };
  }
}
```

Result:

```json
{
  "page": 3,
  "type": "number"
}
```

For decimal values, use `ParseFloatPipe`:

```typescript
@Get('price')
getPrice(
  @Query('amount', ParseFloatPipe) amount: number,
) {
  return {
    amount,
  };
}
```

Request:

```http
GET /products/price?amount=19.99
```

Result:

```json
{
  "amount": 19.99
}
```

# 🗁 String-to-Boolean Transformation

Boolean query parameters commonly arrive as strings.

Example:

```http
GET /products?active=true
```

Use `ParseBoolPipe`:

```typescript
@Get()
findAll(
  @Query('active', ParseBoolPipe) active: boolean,
) {
  return {
    active,
    type: typeof active,
  };
}
```

Result:

```json
{
  "active": true,
  "type": "boolean"
}
```

The built-in pipe accepts recognized boolean representations and rejects invalid values.

Avoid manually treating every non-empty string as `true`.

For example:

```typescript
Boolean('false'); // true
```

JavaScript considers every non-empty string truthy, including `"false"`.

Use an explicit parser instead.

# 🗁 Default Value Transformation

Optional query parameters often need default values.

Example:

```http
GET /products
```

The `page` parameter is missing.

Use `DefaultValuePipe`:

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

The value passes through the pipes in this order:

```text
Undefined
    |
    v
DefaultValuePipe
    |
    v
1
    |
    v
ParseIntPipe
    |
    v
1 (number)
    |
    v
Controller Handler
```

This is useful for pagination, filtering, sorting, and optional query parameters.

# 🗁 Automatic Transformation with ValidationPipe

NestJS can automatically transform supported incoming values through `ValidationPipe`.

Enable transformation globally:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    transform: true,
  }),
);
```

For example:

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

With transformation enabled, NestJS can use runtime parameter metadata to convert supported primitive parameters.

For DTO classes, transformation creates class instances from plain incoming objects.

However, explicit transformation decorators are often useful for predictable DTO property conversion.

# 🗁 Using class-transformer

`class-transformer` is commonly used with NestJS DTOs.

Install the package:

```bash
npm install class-transformer
```

It provides decorators and functions for converting plain objects into class instances and transforming property values.

For example, consider this query DTO:

```typescript
import { Type } from 'class-transformer';

import {
  IsInt,
  Min,
  Max,
} from 'class-validator';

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

Use it in a controller:

```typescript
@Get()
findAll(
  @Query() pagination: PaginationDto,
) {
  return pagination;
}
```

Request:

```http
GET /products?page=2&limit=20
```

The transformation process converts the incoming query values into numbers before validation.

`@Type(() => Number)` describes the target type for transformation.

`@IsInt()` and the other validation decorators enforce the accepted value constraints.

# 🗁 String Normalization

Transformation is not limited to converting data types.

It can also normalize incoming strings.

For example, usernames and email addresses may need whitespace removed.

Create a custom pipe:

```typescript
import {
  Injectable,
  PipeTransform,
} from '@nestjs/common';

@Injectable()
export class TrimPipe implements PipeTransform {
  transform(value: unknown) {
    if (typeof value !== 'string') {
      return value;
    }

    return value.trim();
  }
}
```

Use it:

```typescript
@Post()
create(
  @Body('name', TrimPipe) name: string,
) {
  return {
    name,
  };
}
```

Input:

```json
{
  "name": "  Alice  "
}
```

Transformed value:

```json
{
  "name": "Alice"
}
```

A normalization pipe should only change representations in ways that preserve the intended meaning of the input.

For example, trimming a password would generally be inappropriate unless the application's password policy explicitly defines that behavior.

# 🗁 Lowercase Transformation

Another common requirement is converting email addresses or usernames into a normalized lowercase representation.

Create a custom pipe:

```typescript
import {
  Injectable,
  PipeTransform,
} from '@nestjs/common';

@Injectable()
export class LowercasePipe implements PipeTransform {
  transform(value: unknown) {
    if (typeof value !== 'string') {
      return value;
    }

    return value.toLowerCase();
  }
}
```

Use it:

```typescript
@Get('search')
search(
  @Query('keyword', LowercasePipe) keyword: string,
) {
  return {
    keyword,
  };
}
```

Request:

```http
GET /products/search?keyword=LAPTOP
```

Result:

```json
{
  "keyword": "laptop"
}
```

For identifiers such as email addresses, normalization policy should be defined consistently across registration, authentication, and lookup operations.

# 🗁 Date Transformation

Date values frequently arrive as ISO 8601 strings.

Example:

```json
{
  "startsAt": "2026-11-21T10:00:00.000Z"
}
```

A DTO can transform the string into a JavaScript `Date` object:

```typescript
import { Type } from 'class-transformer';

import {
  IsDate,
} from 'class-validator';

export class CreateEventDto {
  @Type(() => Date)
  @IsDate()
  startsAt: Date;
}
```

With transformation enabled, the plain request object can be converted into a DTO instance with a `Date` property.

However, date conversion requires careful validation.

JavaScript date parsing can produce invalid dates:

```typescript
const date = new Date('invalid');

console.log(date instanceof Date); // true
console.log(Number.isNaN(date.getTime())); // true
```

`instanceof Date` alone does not prove that the date is valid.

Use validation rules that reject invalid date values.

For applications requiring strict ISO 8601 input, consider validating the original string with `@IsDateString()` before converting it.

# 🗁 Creating a Custom Number Transformation Pipe

Built-in parsing pipes cover common requirements, but custom transformation may be necessary.

For example, create a pipe that converts a value into a positive integer.

```typescript
import {
  Injectable,
  PipeTransform,
  BadRequestException,
} from '@nestjs/common';

@Injectable()
export class PositiveIntPipe implements PipeTransform {
  transform(value: unknown): number {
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

Use it:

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

This pipe performs two operations:

* Transformation: converts the incoming value into a number.
* Validation: checks that the result is a positive integer.

One important consideration is that `Number()` accepts some representations that may not be appropriate for an API contract, such as whitespace-only strings becoming zero.

For stricter parsing, validate the original string before conversion:

```typescript
@Injectable()
export class StrictPositiveIntPipe
  implements PipeTransform {
  transform(value: unknown): number {
    if (
      typeof value !== 'string' ||
      !/^[1-9]\d*$/.test(value)
    ) {
      throw new BadRequestException(
        'Value must be a positive integer',
      );
    }

    const parsedValue = Number(value);

    if (!Number.isSafeInteger(parsedValue)) {
      throw new BadRequestException(
        'Value exceeds the safe integer range',
      );
    }

    return parsedValue;
  }
}
```

This version accepts only positive decimal integer strings within JavaScript's safe integer range.

# 🗁 Creating a Custom Date Transformation Pipe

A custom date pipe can validate and convert date strings.

Example:

```typescript
import {
  Injectable,
  PipeTransform,
  BadRequestException,
} from '@nestjs/common';

@Injectable()
export class ParseDatePipe implements PipeTransform {
  transform(value: unknown): Date {
    if (typeof value !== 'string') {
      throw new BadRequestException(
        'Date must be a string',
      );
    }

    const date = new Date(value);

    if (Number.isNaN(date.getTime())) {
      throw new BadRequestException(
        'Invalid date value',
      );
    }

    return date;
  }
}
```

Use it:

```typescript
@Get('events')
findEvents(
  @Query('date', ParseDatePipe) date: Date,
) {
  return {
    date: date.toISOString(),
  };
}
```

This example checks whether JavaScript can parse the value.

For strict API contracts, define an accepted date format and validate that format explicitly rather than relying on permissive date parsing.

# 🗁 Creating a Custom Array Transformation Pipe

A custom pipe can convert comma-separated input into an array.

Example:

```typescript
import {
  Injectable,
  PipeTransform,
  BadRequestException,
} from '@nestjs/common';

@Injectable()
export class ParseIntegerArrayPipe
  implements PipeTransform {
  transform(value: unknown): number[] {
    if (typeof value !== 'string' || value.length === 0) {
      throw new BadRequestException(
        'Expected a comma-separated list of integers',
      );
    }

    const values = value.split(',');

    if (
      !values.every((item) => /^\d+$/.test(item))
    ) {
      throw new BadRequestException(
        'Every array item must be an integer',
      );
    }

    return values.map(Number);
  }
}
```

Use it:

```typescript
@Get()
findMany(
  @Query('ids', ParseIntegerArrayPipe) ids: number[],
) {
  return {
    ids,
  };
}
```

Request:

```http
GET /products?ids=10,20,30
```

Result:

```json
{
  "ids": [10, 20, 30]
}
```

For production use, also consider empty items, duplicate values, maximum array length, and JavaScript safe integer limits.

For example, `10,,30` should not silently become a valid list.

# 🗁 Transformation with Nested Objects

Transformation is especially important when request bodies contain nested objects.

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

Define the nested DTO:

```typescript
export class AddressDto {
  @IsString()
  city: string;

  @IsString()
  postalCode: string;
}
```

Define the parent DTO:

```typescript
import { Type } from 'class-transformer';

import {
  IsString,
  ValidateNested,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  name: string;

  @ValidateNested()
  @Type(() => AddressDto)
  address: AddressDto;
}
```

The `@Type()` decorator tells `class-transformer` how to instantiate the nested property.

The `@ValidateNested()` decorator enables validation of that nested instance.

Transformation and validation work together to enforce the expected object structure.

# 🗁 Applying Transformation Pipes

Transformation pipes can be applied at different scopes.

**Parameter-level**

```typescript
@Get(':id')
findOne(
  @Param('id', ParseIntPipe) id: number,
) {
  return this.usersService.findOne(id);
}
```

**Method-level**

```typescript
@UsePipes(new ValidationPipe({
  transform: true,
}))
@Post()
create(
  @Body() createUserDto: CreateUserDto,
) {
  return createUserDto;
}
```

**Controller-level**

```typescript
@UsePipes(new ValidationPipe({
  transform: true,
}))
@Controller('users')
export class UsersController {}
```

**Global-level**

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    transform: true,
  }),
);
```

Choose the scope according to whether the transformation rule is specific to one parameter, one endpoint, one controller, or the entire application.

# 🗁 Transformation Pipe Execution Order

When multiple pipes are applied to the same parameter, they execute in the declared order.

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
Incoming Query Value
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

Each pipe receives the output of the preceding pipe.

If a pipe throws an exception, subsequent pipes and the controller handler are not executed for that request.

# 🗁 Dependency Injection in Custom Transformation Pipes

Custom pipes can use NestJS dependency injection.

For example, a pipe might normalize or validate a value using a dedicated service.

Create a service:

```typescript
import {
  Injectable,
} from '@nestjs/common';

@Injectable()
export class SlugService {
  normalize(value: string): string {
    return value
      .trim()
      .toLowerCase()
      .replace(/\s+/g, '-');
  }
}
```

Create a pipe:

```typescript
import {
  Injectable,
  PipeTransform,
} from '@nestjs/common';

@Injectable()
export class SlugPipe implements PipeTransform {
  constructor(
    private readonly slugService: SlugService,
  ) {}

  transform(value: string): string {
    return this.slugService.normalize(value);
  }
}
```

Register the service and pipe as providers in the appropriate module:

```typescript
@Module({
  controllers: [ArticlesController],
  providers: [
    SlugService,
    SlugPipe,
  ],
})
export class ArticlesModule {}
```

Use the pipe through dependency injection:

```typescript
@Post()
create(
  @Body('title', SlugPipe) slug: string,
) {
  return {
    slug,
  };
}
```

For class-based pipes that require injected dependencies, register and use them as providers so NestJS can resolve their dependencies.

Passing `new SlugPipe()` manually would bypass NestJS dependency injection.

# 🗁 Common Transformation Mistakes

**Assuming all conversions are safe**

JavaScript conversion functions may produce unexpected results.

**Using `Boolean()` for query parameters**

The string `"false"` becomes `true` when passed to `Boolean()`.

**Converting dates without validating them**

An invalid date can still be an instance of `Date`.

**Confusing transformation with validation**

A converted value may still violate business constraints.

**Modifying values unexpectedly**

Normalization should preserve the intended meaning of user input.

**Ignoring null and undefined**

Optional values need explicit handling.

**Accepting unsafe integers**

JavaScript numbers cannot represent every integer exactly.

**Using manual pipe instances with injected dependencies**

Register dependency-injected pipes as NestJS providers.

**Performing database operations inside transformation pipes**

Transformation pipes should generally remain focused on input processing. Database-dependent business rules belong in services or dedicated application components.

# 🗁 Best Practices

* Prefer built-in parsing pipes for standard conversions.
* Validate transformed values before passing them to application logic.
* Use `ValidationPipe` with DTO classes for request validation.
* Use `@Type()` for explicit DTO property transformations.
* Keep transformation logic deterministic.
* Define strict accepted input formats.
* Handle invalid dates explicitly.
* Check numeric ranges and safe integer limits.
* Avoid implicit JavaScript coercion when it produces ambiguous results.
* Keep normalization rules consistent throughout the application.
* Avoid modifying sensitive values such as passwords unless explicitly required by the application's policy.
* Register custom pipes as providers when they require dependency injection.
* Keep complex business rules in services.
* Test valid input, invalid input, missing values, and boundary cases.

# 🗁 Key Takeaways

* Transformation pipes convert incoming values into application-friendly representations.
* HTTP route and query parameters normally arrive as strings.
* Built-in pipes handle common parsing operations.
* `ValidationPipe` supports transformation through its `transform` option.
* `class-transformer` provides DTO and property transformation utilities.
* `@Type()` defines the target type for transformation.
* Transformation does not automatically guarantee valid business data.
* Custom pipes implement `PipeTransform`.
* Multiple pipes can form a transformation chain.
* Custom pipes can use dependency injection when registered as providers.
* Strict input parsing prevents unexpected JavaScript coercion.

# 🗁 Practice Exercises

* Convert a route parameter into an integer using `ParseIntPipe`.
* Convert a price query parameter using `ParseFloatPipe`.
* Parse boolean query parameters using `ParseBoolPipe`.
* Create a custom pipe that trims incoming strings.
* Create a custom pipe that normalizes usernames.
* Create a strict positive integer transformation pipe.
* Create a custom date parsing pipe.
* Convert comma-separated IDs into an integer array.
* Create a DTO that transforms numeric query parameters.
* Use `@Type(() => Date)` with date validation.
* Transform nested request objects into DTO instances.
* Create a custom pipe that uses an injected service.
* Test malformed input, missing input, and boundary values.
* Combine `DefaultValuePipe` with a parsing pipe.
* Compare built-in parsing pipes with custom transformation pipes.

The objective is to understand how NestJS transforms incoming request data safely and predictably before it reaches application logic.
