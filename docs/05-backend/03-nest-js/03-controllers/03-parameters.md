# NestJS Route Parameters

HTTP requests frequently contain data that a backend application needs to process.

For example:

```text
GET /users/25
GET /products/100
GET /users/25/orders/500
GET /products?page=2&limit=10
```

These URLs contain different types of request parameters.

NestJS provides decorators that allow controllers to extract values from incoming HTTP requests.

The most commonly used parameter decorators are:

* `@Param()` — extracts route parameters.
* `@Query()` — extracts query parameters.
* `@Body()` — extracts the request body.
* `@Headers()` — extracts request headers.
* `@Ip()` — extracts the request IP address.
* `@Req()` — provides access to the underlying request object.
* `@Session()` — accesses session data when session middleware is configured.

Understanding these decorators is essential for building REST APIs that accept, validate, and process client input.

# 🗁 Understanding Route Parameters

Route parameters are dynamic values embedded directly in a URL path.

Example:

```text
GET /users/25
GET /users/50
GET /users/100
```

Instead of creating separate routes for every user ID, define a parameterized route.

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne() {
    return {};
  }
}
```

The `:id` segment represents a dynamic route parameter.

You can extract its value using the `@Param()` decorator.

```typescript
import { Controller, Get, Param } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(@Param('id') id: string) {
    return {
      id,
    };
  }
}
```

Request:

```http
GET /users/25
```

Response:

```json
{
  "id": "25"
}
```

The route parameter is received as a string by default.

# 🗁 Understanding the `@Param()` Decorator

The `@Param()` decorator extracts route parameters from the incoming request.

There are two common ways to use it.

**Extract one parameter**

```typescript
@Get(':id')
findOne(@Param('id') id: string) {
  return {
    id,
  };
}
```

**Extract all route parameters**

```typescript
@Get(':id')
findOne(@Param() params: Record<string, string>) {
  return params;
}
```

For a route with multiple parameters:

```typescript
@Get(':userId/orders/:orderId')
findOrder(@Param() params: Record<string, string>) {
  return params;
}
```

Request:

```text
GET /users/10/orders/500
```

Response:

```json
{
  "userId": "10",
  "orderId": "500"
}
```

You can also extract individual parameters:

```typescript
@Get(':userId/orders/:orderId')
findOrder(
  @Param('userId') userId: string,
  @Param('orderId') orderId: string,
) {
  return {
    userId,
    orderId,
  };
}
```

Using individual parameters is often clearer when a handler needs only a few values.

# 🗁 Multiple Route Parameters

A route can contain multiple dynamic segments.

Example:

```typescript
@Controller('users')
export class UsersController {
  @Get(':userId/orders/:orderId')
  findUserOrder(
    @Param('userId') userId: string,
    @Param('orderId') orderId: string,
  ) {
    return {
      userId,
      orderId,
    };
  }
}
```

Request:

```text
GET /users/15/orders/90
```

Response:

```json
{
  "userId": "15",
  "orderId": "90"
}
```

This pattern is useful when one resource is accessed through another resource.

Common examples:

```text
/users/:userId/orders/:orderId
/organizations/:organizationId/members/:memberId
/products/:productId/reviews/:reviewId
```

# 🗁 Understanding Query Parameters

Query parameters are optional values passed after the `?` character in a URL.

Example:

```text
GET /products?page=2&limit=10
```

Here:

* `page=2` specifies the requested page.
* `limit=10` specifies the maximum number of results.

Query parameters are commonly used for:

* Pagination.
* Filtering.
* Sorting.
* Searching.
* Optional resource selection.

Use `@Query()` to extract them.

```typescript
import { Controller, Get, Query } from '@nestjs/common';

@Controller('products')
export class ProductsController {
  @Get()
  findAll(
    @Query('page') page: string,
    @Query('limit') limit: string,
  ) {
    return {
      page,
      limit,
    };
  }
}
```

Request:

```text
GET /products?page=2&limit=10
```

Response:

```json
{
  "page": "2",
  "limit": "10"
}
```

Query parameters are strings by default, even when they represent numbers or booleans.

# 🗁 Extracting All Query Parameters

You can use `@Query()` without specifying a parameter name.

```typescript
@Get()
findAll(@Query() query: Record<string, string>) {
  return query;
}
```

Request:

```text
GET /products?page=2&limit=10&sort=price
```

Response:

```json
{
  "page": "2",
  "limit": "10",
  "sort": "price"
}
```

This approach is useful when an endpoint accepts multiple optional query parameters.

For larger APIs, define a DTO to describe the expected query structure.

# 🗁 Understanding the `@Body()` Decorator

The `@Body()` decorator extracts data from the HTTP request body.

It is commonly used with POST, PUT, and PATCH requests.

Example request:

```http
POST /users
Content-Type: application/json
```

Request body:

```json
{
  "name": "John",
  "email": "john@example.com"
}
```

Controller:

```typescript
import { Body, Controller, Post } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Post()
  create(@Body() body: any) {
    return body;
  }
}
```

You can also extract individual body properties.

```typescript
@Post()
create(
  @Body('name') name: string,
  @Body('email') email: string,
) {
  return {
    name,
    email,
  };
}
```

For structured request bodies, DTO classes are generally preferable to `any`.

# 🗁 Using DTOs for Request Parameters

A Data Transfer Object (DTO) defines the structure of data transferred between the client and server.

DTOs make request handling more maintainable and provide a foundation for validation.

Example:

`dto/create-user.dto.ts`

```typescript
export class CreateUserDto {
  name: string;
  email: string;
  age: number;
}
```

Use the DTO in a controller:

```typescript
import { Body, Controller, Post } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';

@Controller('users')
export class UsersController {
  @Post()
  create(@Body() createUserDto: CreateUserDto) {
    return createUserDto;
  }
}
```

A DTO communicates the expected request structure.

However, TypeScript types and interfaces are removed during compilation. A TypeScript type declaration alone does not perform runtime validation.

For runtime validation, use validation decorators and a configured `ValidationPipe`.

Example:

```typescript
import { IsEmail, IsInt, IsString, Min } from 'class-validator';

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

A validation pipe can then validate incoming request data.

Validation is covered in the dedicated NestJS pipes and backend validation sections.

# 🗁 Understanding the `@Headers()` Decorator

HTTP headers contain metadata about a request.

Examples include:

* `Authorization`
* `Content-Type`
* `Accept`
* `User-Agent`
* `X-Request-ID`

Use `@Headers()` to extract request headers.

```typescript
import { Controller, Get, Headers } from '@nestjs/common';

@Controller('profile')
export class ProfileController {
  @Get()
  getProfile(
    @Headers('user-agent') userAgent: string,
  ) {
    return {
      userAgent,
    };
  }
}
```

You can also access all headers:

```typescript
@Get('headers')
getHeaders(@Headers() headers: Record<string, any>) {
  return headers;
}
```

HTTP header names are case-insensitive.

When accessing authentication credentials, use established authentication mechanisms rather than trusting arbitrary client-supplied header values.

# 🗁 Understanding the `@Ip()` Decorator

The `@Ip()` decorator extracts the IP address associated with the request.

Example:

```typescript
import { Controller, Get, Ip } from '@nestjs/common';

@Controller('request')
export class RequestController {
  @Get('ip')
  getIp(@Ip() ip: string) {
    return {
      ip,
    };
  }
}
```

The returned address depends on the underlying HTTP adapter and network configuration.

When an application runs behind a reverse proxy or load balancer, configure trusted proxy handling appropriately before relying on forwarded client IP information.

Do not blindly trust client-supplied forwarding headers.

# 🗁 Understanding the `@Req()` Decorator

The `@Req()` decorator provides access to the underlying HTTP request object.

Example:

```typescript
import { Controller, Get, Req } from '@nestjs/common';
import { Request } from 'express';

@Controller('request')
export class RequestController {
  @Get()
  getRequest(@Req() request: Request) {
    return {
      method: request.method,
      url: request.url,
      headers: request.headers,
    };
  }
}
```

This example uses Express request types.

NestJS commonly uses Express by default, but it also supports Fastify.

The underlying request object depends on the selected HTTP adapter.

Use framework-provided parameter decorators when possible because they keep controller code more portable and focused.

Use `@Req()` when you genuinely need functionality from the underlying request object.

# 🗁 Understanding the `@Session()` Decorator

The `@Session()` decorator provides access to the session object when session middleware is configured.

Example:

```typescript
import { Controller, Get, Session } from '@nestjs/common';

@Controller('account')
export class AccountController {
  @Get('session')
  getSession(@Session() session: Record<string, any>) {
    return {
      userId: session.userId,
    };
  }
}
```

This assumes session middleware has already been configured.

The decorator does not automatically create or manage sessions.

Session middleware, cookie configuration, and session storage must be configured separately.

# 🗁 Converting Route Parameters into Numbers

Route and query parameters arrive as strings by default.

Consider:

```text
GET /users/25
```

The `id` value is initially:

```typescript
"25"
```

Sometimes an application needs a numeric value.

One option is explicit conversion:

```typescript
@Get(':id')
findOne(@Param('id') id: string) {
  const userId = Number(id);

  return {
    userId,
  };
}
```

However, this approach should include proper validation because `Number()` can produce `NaN`.

NestJS provides `ParseIntPipe`:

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
    };
  }
}
```

Now NestJS parses the parameter as an integer.

Invalid values cause a `400 Bad Request` response instead of reaching the handler as an invalid integer.

# 🗁 Using Other Built-In Parsing Pipes

NestJS provides several built-in pipes for transforming and validating request parameters.

| Pipe | Purpose |
| --- | --- |
| `ParseIntPipe` | Parses an integer |
| `ParseFloatPipe` | Parses a floating-point number |
| `ParseBoolPipe` | Parses a boolean |
| `ParseArrayPipe` | Parses an array |
| `ParseUUIDPipe` | Validates and parses UUID values |
| `ParseEnumPipe` | Validates enum values |

Example using `ParseUUIDPipe`:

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

Request:

```text
GET /users/550e8400-e29b-41d4-a716-446655440000
```

An invalid UUID causes a validation-related HTTP exception.

These pipes are useful for ensuring route values have the expected format before they reach application logic.

# 🗁 Optional Query Parameters

Query parameters are often optional.

For example:

```text
GET /products
GET /products?page=2
GET /products?page=2&limit=10
```

Define a DTO with optional properties:

```typescript
import { IsOptional, IsString } from 'class-validator';

export class ProductQueryDto {
  @IsOptional()
  @IsString()
  search?: string;

  @IsOptional()
  @IsString()
  category?: string;
}
```

Use it in the controller:

```typescript
import { Controller, Get, Query } from '@nestjs/common';
import { ProductQueryDto } from './dto/product-query.dto';

@Controller('products')
export class ProductsController {
  @Get()
  findAll(@Query() query: ProductQueryDto) {
    return query;
  }
}
```

The `?` in a TypeScript property indicates that the property is optional at the type level.

`@IsOptional()` allows the validation system to skip the other validators when the value is absent or `null`.

For query values that need numeric conversion, use an appropriate transformation strategy, such as `ParseIntPipe` or class-transformer with a configured validation pipe.

# 🗁 Handling Pagination Parameters

Pagination is one of the most common uses of query parameters.

Example:

```text
GET /products?page=2&limit=10
```

Controller:

```typescript
import {
  Controller,
  Get,
  ParseIntPipe,
  Query,
  DefaultValuePipe,
} from '@nestjs/common';

@Controller('products')
export class ProductsController {
  @Get()
  findAll(
    @Query('page', new DefaultValuePipe(1), ParseIntPipe)
    page: number,

    @Query('limit', new DefaultValuePipe(10), ParseIntPipe)
    limit: number,
  ) {
    return {
      page,
      limit,
    };
  }
}
```

The `DefaultValuePipe` supplies a value when the query parameter is missing.

The `ParseIntPipe` converts the resulting value into an integer.

In a production API, also validate sensible boundaries for pagination values. For example, reject negative pages and enforce a maximum page size.

# 🗁 Handling Array Query Parameters

Query parameters can represent arrays.

For example:

```text
GET /products?tags=technology&tags=electronics
```

Depending on the HTTP adapter and query parser configuration, repeated query keys can be represented as arrays.

A controller can read them using:

```typescript
@Get()
findAll(@Query('tags') tags: string[] | string) {
  return {
    tags,
  };
}
```

You should define and validate the expected query format rather than assuming every adapter parses repeated keys identically.

Another common convention uses comma-separated values:

```text
GET /products?tags=technology,electronics
```

You can transform this value:

```typescript
@Get()
findAll(@Query('tags') tags: string) {
  const tagList = tags
    ? tags.split(',').map((tag) => tag.trim())
    : [];

  return {
    tags: tagList,
  };
}
```

For more complex query structures, use a DTO and a consistent parsing strategy.

# 🗁 Custom Parameter Decorators

NestJS allows developers to create custom parameter decorators.

They are useful when the same request-related value is needed across multiple controllers.

For example, an application may frequently need the authenticated user attached to the request.

A custom decorator can extract it.

`decorators/current-user.decorator.ts`

```typescript
import {
  createParamDecorator,
  ExecutionContext,
} from '@nestjs/common';

export const CurrentUser = createParamDecorator(
  (data: string | undefined, context: ExecutionContext) => {
    const request = context.switchToHttp().getRequest();

    const user = request.user;

    return data ? user?.[data] : user;
  },
);
```

Use the decorator:

```typescript
import { Controller, Get } from '@nestjs/common';
import { CurrentUser } from './decorators/current-user.decorator';

@Controller('profile')
export class ProfileController {
  @Get()
  getProfile(@CurrentUser() user: any) {
    return user;
  }

  @Get('email')
  getEmail(@CurrentUser('email') email: string) {
    return {
      email,
    };
  }
}
```

The example assumes authentication middleware or a guard has already attached the authenticated user to `request.user`.

The custom decorator only extracts the value. It does not authenticate the request or establish the user's identity.

# 🗁 Understanding Execution Context in Parameter Decorators

A custom parameter decorator receives an `ExecutionContext`.

The execution context provides information about the current request lifecycle.

For an HTTP application:

```typescript
const request = context.switchToHttp().getRequest();
```

You can use the request object to extract:

* Headers.
* Route parameters.
* Query parameters.
* Request body.
* Authenticated user information.
* Other adapter-specific request data.

Execution contexts also support other application types, including WebSockets and microservices.

This makes custom decorators useful for reusable request-related abstractions.

# 🗁 Request Parameter Validation

Extracting request values is only the first step.

Applications should validate incoming data before using it.

For example, a user ID should not automatically be considered valid just because it exists in the URL.

A controller can combine parameter decorators and parsing pipes:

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
    };
  }
}
```

For more complex request validation, use DTO classes with `class-validator` and `class-transformer`.

Example:

```typescript
import {
  IsEmail,
  IsInt,
  IsString,
  Min,
} from 'class-validator';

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

Enable validation globally:

```typescript
import { ValidationPipe } from '@nestjs/common';

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    transform: true,
  }),
);
```

With `whitelist: true`, properties without validation decorators can be stripped from validated objects.

With `transform: true`, NestJS can transform incoming values according to the DTO metadata and configured transformation behavior.

For predictable numeric conversion, explicitly configure DTO transformation or use parsing pipes.

# 🗁 Practical Example: Complete Users Endpoint

Consider a users API that supports:

* Retrieving all users.
* Retrieving a user by ID.
* Filtering users by role.
* Creating a user.
* Updating a user.

Controller:

`users/users.controller.ts`

```typescript
import {
  Body,
  Controller,
  Get,
  Param,
  ParseIntPipe,
  Patch,
  Post,
  Query,
} from '@nestjs/common';

import { UsersService } from './users.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Get()
  findAll(
    @Query('role') role?: string,
  ) {
    return this.usersService.findAll(role);
  }

  @Get(':id')
  findOne(
    @Param('id', ParseIntPipe) id: number,
  ) {
    return this.usersService.findOne(id);
  }

  @Post()
  create(
    @Body() createUserDto: CreateUserDto,
  ) {
    return this.usersService.create(createUserDto);
  }

  @Patch(':id')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateUserDto: UpdateUserDto,
  ) {
    return this.usersService.update(id, updateUserDto);
  }
}
```

This example demonstrates how different parameter decorators work together in a single controller.

The service is responsible for implementing the actual user operations.

# 🗁 Common Mistakes

**Assuming route parameters are numbers**

Route parameters are strings by default. Use parsing pipes or explicit conversion.

**Confusing route parameters with query parameters**

Route parameters are part of the URL path. Query parameters appear after `?`.

**Using `any` for every request body**

Use DTOs to define and document expected request structures.

**Forgetting runtime validation**

TypeScript types do not automatically validate incoming HTTP data.

**Trusting client-supplied values**

Validate IDs, pagination values, headers, and request body properties before using them.

**Using `@Req()` unnecessarily**

Prefer focused parameter decorators when they provide the required value.

**Assuming `@Session()` creates sessions**

Session middleware must be configured separately.

**Trusting forwarded IP headers without proxy configuration**

Configure trusted proxies correctly before relying on forwarded client IP addresses.

**Ignoring missing query parameters**

Provide defaults or handle optional values explicitly.

# 🗁 Best Practices

* Use `@Param()` for dynamic URL segments.
* Use `@Query()` for optional filtering and pagination values.
* Use `@Body()` for request payloads.
* Use `@Headers()` for required request metadata.
* Prefer DTO classes for structured request data.
* Use parsing pipes for type conversion.
* Validate all untrusted input at the application boundary.
* Provide sensible defaults for optional query parameters.
* Keep custom parameter decorators focused and reusable.
* Avoid unnecessary access to the underlying request object.
* Document accepted route and query parameters.
* Keep request parsing and business logic separate.

# 🗁 Key Takeaways

* NestJS provides parameter decorators for extracting HTTP request data.
* `@Param()` extracts route parameters.
* `@Query()` extracts query parameters.
* `@Body()` extracts request payloads.
* `@Headers()` extracts HTTP headers.
* `@Ip()` extracts the request IP address.
* `@Req()` provides access to the underlying request object.
* `@Session()` accesses configured session data.
* Route and query parameters are strings by default.
* Parsing pipes convert and validate common parameter types.
* DTOs describe structured request data.
* Custom parameter decorators create reusable request-data abstractions.
* Runtime validation is necessary because TypeScript types alone do not validate incoming data.

# 🗁 Practice Exercises

* Create a `GET /users/:id` route.
* Extract the user ID using `@Param()`.
* Create a route with multiple parameters.
* Create a `GET /products` endpoint with pagination query parameters.
* Extract all query parameters using `@Query()`.
* Create a POST endpoint that accepts a DTO.
* Extract an authorization header using `@Headers()`.
* Read request metadata using `@Req()`.
* Create a custom `@CurrentUser()` decorator.
* Convert an ID using `ParseIntPipe`.
* Validate a UUID using `ParseUUIDPipe`.
* Add default values to pagination parameters.
* Create a query DTO with optional filters.
* Configure a global `ValidationPipe`.
* Test invalid route and query parameter values.

The objective is to understand how NestJS extracts, transforms, and validates incoming HTTP request data using built-in and custom parameter decorators.
