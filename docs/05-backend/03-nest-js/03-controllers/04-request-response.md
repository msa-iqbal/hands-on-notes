# NestJS Request and Response

In NestJS, controllers handle incoming HTTP requests and return responses to clients.

A request contains information sent by the client, such as:

* HTTP method.
* URL and route parameters.
* Query parameters.
* Request headers.
* Request body.
* Cookies.
* Authentication information.

A response contains information returned by the server, such as:

* HTTP status code.
* Response headers.
* Response body.
* Cookies.
* Redirect instructions.

NestJS provides an abstraction over HTTP adapters such as Express and Fastify. This allows developers to work with requests and responses using a consistent programming model.

Understanding request and response handling is essential for building REST APIs and web applications.

# 🗁 Understanding the Request Lifecycle

A typical HTTP request follows this general flow:

```text
Client
  |
  v
HTTP Request
  |
  v
Middleware
  |
  v
Guards
  |
  v
Interceptors (Before)
  |
  v
Pipes
  |
  v
Controller Handler
  |
  v
Service / Business Logic
  |
  v
Interceptors (After)
  |
  v
HTTP Response
  |
  v
Client
```

Exception filters handle exceptions that are not handled by the application.

The request lifecycle explains where different NestJS features participate in processing an HTTP request.

* Middleware performs early request processing.
* Guards determine whether a request can continue.
* Interceptors can execute logic before and after a handler.
* Pipes transform and validate incoming arguments.
* Controllers coordinate the request.
* Services implement business logic.
* Exception filters handle unhandled exceptions.

# 🗁 Understanding the Request Object

The request object represents an incoming HTTP request.

It contains information about the client request.

With NestJS, you can access it through the `@Req()` decorator.

Example:

```typescript
import {
  Controller,
  Get,
  Req,
} from '@nestjs/common';

import { Request } from 'express';

@Controller('users')
export class UsersController {
  @Get()
  findAll(@Req() request: Request) {
    return {
      method: request.method,
      url: request.url,
      headers: request.headers,
      query: request.query,
      params: request.params,
    };
  }
}
```

For an Express-based application, the request object exposes properties such as:

| Property | Description |
| --- | --- |
| `request.method` | HTTP method |
| `request.url` | Request URL |
| `request.originalUrl` | Original request URL in Express |
| `request.headers` | HTTP headers |
| `request.params` | Route parameters |
| `request.query` | Query parameters |
| `request.body` | Parsed request body |
| `request.cookies` | Parsed cookies when cookie middleware is configured |
| `request.ip` | Request IP address |

Some properties depend on middleware configuration and the HTTP adapter.

# 🗁 Accessing the Request with Fastify

NestJS also supports Fastify as an HTTP adapter.

The request object is different because Fastify has its own request API.

For example:

```typescript
import {
  Controller,
  Get,
  Req,
} from '@nestjs/common';

import { FastifyRequest } from 'fastify';

@Controller('users')
export class UsersController {
  @Get()
  findAll(@Req() request: FastifyRequest) {
    return {
      method: request.method,
      url: request.url,
      headers: request.headers,
      query: request.query,
      params: request.params,
    };
  }
}
```

The Express and Fastify request objects are not interchangeable.

If your application may switch adapters, prefer NestJS parameter decorators such as:

* `@Param()`
* `@Query()`
* `@Body()`
* `@Headers()`
* `@Ip()`

These decorators reduce coupling to the underlying HTTP platform.

# 🗁 Understanding the Response Object

The response object represents the HTTP response sent from the server to the client.

NestJS normally handles response creation automatically.

For example:

```typescript
import {
  Controller,
  Get,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return [
      {
        id: 1,
        name: 'John',
      },
      {
        id: 2,
        name: 'Alice',
      },
    ];
  }
}
```

NestJS serializes the returned JavaScript data into JSON and sends it to the client.

The default response status for a successful GET request is `200 OK`.

You generally do not need to manually create a response object.

# 🗁 Standard Response Handling

NestJS supports two main response-handling approaches.

**Standard approach**

Return a value from the controller handler.

```typescript
@Get()
findAll() {
  return {
    message: 'Users retrieved successfully',
    data: [],
  };
}
```

NestJS automatically sends the returned value.

This is the recommended approach for most API endpoints.

**Library-specific approach**

Inject the underlying response object and control it directly.

For Express:

```typescript
import {
  Controller,
  Get,
  Res,
} from '@nestjs/common';

import { Response } from 'express';

@Controller('users')
export class UsersController {
  @Get()
  findAll(@Res() response: Response) {
    response.status(200).json({
      message: 'Users retrieved successfully',
      data: [],
    });
  }
}
```

This gives you direct access to Express response methods.

However, using `@Res()` without passthrough switches the handler into library-specific response mode.

You become responsible for sending the response yourself. If you fail to send it, the request may remain open.

# 🗁 Understanding the `@Res()` Decorator

The `@Res()` decorator injects the underlying platform response object.

In an Express application, it provides access to the Express response API.

Common methods include:

| Method | Purpose |
| --- | --- |
| `status()` | Sets the HTTP status code |
| `json()` | Sends a JSON response |
| `send()` | Sends a response body |
| `set()` | Sets response headers |
| `cookie()` | Sets a cookie |
| `clearCookie()` | Clears a cookie |
| `redirect()` | Redirects the client |
| `download()` | Sends a file as a download |
| `end()` | Ends the response |

Example:

```typescript
import {
  Controller,
  Get,
  Res,
} from '@nestjs/common';

import { Response } from 'express';

@Controller('reports')
export class ReportsController {
  @Get()
  getReport(@Res() response: Response) {
    response
      .status(200)
      .set('Content-Type', 'application/json')
      .json({
        report: 'Monthly Report',
      });
  }
}
```

This example is Express-specific.

For Fastify, the underlying response object has a different API.

# 🗁 Using `@Res({ passthrough: true })`

Sometimes you need to modify response headers or cookies while keeping NestJS's standard response handling.

Use the `passthrough` option.

Example:

```typescript
import {
  Controller,
  Get,
  Res,
} from '@nestjs/common';

import { Response } from 'express';

@Controller('users')
export class UsersController {
  @Get()
  findAll(
    @Res({ passthrough: true }) response: Response,
  ) {
    response.setHeader(
      'X-API-Version',
      '1.0',
    );

    return {
      message: 'Users retrieved successfully',
      data: [],
    };
  }
}
```

NestJS continues to handle the returned object and sends it as the response body.

Use passthrough when you need limited access to the underlying response API without taking over the entire response lifecycle.

# 🗁 Understanding HTTP Status Codes

HTTP status codes communicate the result of a request.

NestJS automatically assigns default status codes based on the route handler's HTTP method.

Common defaults:

| HTTP Method | Default Success Status |
| --- | ---: |
| GET | 200 |
| POST | 201 |
| PUT | 200 |
| PATCH | 200 |
| DELETE | 200 |

You can explicitly configure a response status using `@HttpCode()`.

Example:

```typescript
import {
  Controller,
  HttpCode,
  HttpStatus,
  Post,
} from '@nestjs/common';

@Controller('auth')
export class AuthController {
  @Post('login')
  @HttpCode(HttpStatus.OK)
  login() {
    return {
      message: 'Login successful',
    };
  }
}
```

A POST handler normally returns `201 Created`.

For a login endpoint, `200 OK` is often more appropriate because it does not necessarily create a new resource.

NestJS provides the `HttpStatus` enum to avoid hardcoding status numbers.

# 🗁 Understanding `@HttpCode()`

The `@HttpCode()` decorator sets the HTTP status code for a route handler.

Example:

```typescript
import {
  Controller,
  Delete,
  HttpCode,
  HttpStatus,
  Param,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  remove(
    @Param('id', ParseIntPipe) id: number,
  ) {
    return this.usersService.remove(id);
  }
}
```

A `204 No Content` response indicates that the request succeeded and the response does not contain a body.

When using `204`, do not return response data that the client is expected to receive.

# 🗁 Understanding Response Headers

HTTP response headers provide metadata about the response.

Examples include:

* `Content-Type`
* `Cache-Control`
* `ETag`
* `Location`
* `X-Request-ID`

NestJS provides the `@Header()` decorator to set a response header.

Example:

```typescript
import {
  Controller,
  Get,
  Header,
} from '@nestjs/common';

@Controller('products')
export class ProductsController {
  @Get()
  @Header('Cache-Control', 'no-store')
  findAll() {
    return [];
  }
}
```

The response includes:

```http
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/json
```

You can also set headers through the underlying response object when necessary.

# 🗁 Setting Response Headers Dynamically

Use the underlying response object when a header value depends on runtime information.

Example:

```typescript
import {
  Controller,
  Get,
  Res,
} from '@nestjs/common';

import { Response } from 'express';

@Controller('reports')
export class ReportsController {
  @Get()
  getReport(
    @Res({ passthrough: true }) response: Response,
  ) {
    const generatedAt = new Date().toISOString();

    response.setHeader(
      'X-Generated-At',
      generatedAt,
    );

    return {
      generatedAt,
      data: [],
    };
  }
}
```

The `passthrough` option allows NestJS to send the returned object normally.

# 🗁 Understanding Redirects

A redirect tells the client to navigate to another URL.

NestJS provides the `@Redirect()` decorator.

Example:

```typescript
import {
  Controller,
  Get,
  Redirect,
} from '@nestjs/common';

@Controller()
export class AppController {
  @Get('old-page')
  @Redirect('https://example.com/new-page', 302)
  redirect() {}
}
```

The client receives a redirect response with the destination URL in the `Location` header.

You can also return redirect information dynamically.

```typescript
@Get('docs')
@Redirect('https://example.com/docs', 302)
redirectToDocs() {
  return {
    url: 'https://docs.example.com',
    statusCode: 301,
  };
}
```

The returned `url` and `statusCode` override the decorator's default values.

Use redirects carefully, especially when the destination is influenced by user input. Unvalidated redirect destinations can introduce open-redirect vulnerabilities.

# 🗁 Understanding Response Serialization

NestJS can serialize controller return values automatically.

For example:

```typescript
@Get()
findAll() {
  return {
    id: 1,
    name: 'John',
    email: 'john@example.com',
  };
}
```

The returned object becomes JSON.

NestJS also provides serialization features through `ClassSerializerInterceptor` and class-transformer.

These features are useful when you need to control which properties are exposed in API responses.

Example:

```typescript
import {
  Exclude,
} from 'class-transformer';

export class User {
  id: number;

  name: string;

  email: string;

  @Exclude()
  password: string;
}
```

A class serializer interceptor can apply serialization rules to returned class instances.

For example, register it globally:

```typescript
import {
  ClassSerializerInterceptor,
  NestFactory,
} from '@nestjs/core';

import { Reflector } from '@nestjs/core';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalInterceptors(
    new ClassSerializerInterceptor(
      app.get(Reflector),
    ),
  );

  await app.listen(3000);
}

bootstrap();
```

Serialization rules are most reliable when returning instances of the relevant classes. Plain objects and manually constructed response payloads may require additional transformation.

Do not expose sensitive properties such as password hashes, private tokens, or internal security metadata.

# 🗁 Returning Different Response Structures

A controller can return different data structures depending on the application requirements.

Simple response:

```typescript
@Get()
findAll() {
  return [];
}
```

Object response:

```typescript
@Get()
findAll() {
  return {
    data: [],
  };
}
```

Response with metadata:

```typescript
@Get()
findAll() {
  return {
    success: true,
    message: 'Products retrieved successfully',
    data: [],
    meta: {
      total: 0,
      page: 1,
      limit: 10,
    },
  };
}
```

For larger applications, establish a consistent API response format.

However, do not force every endpoint into an unnecessary wrapper if the API contract calls for a different response, such as a file stream or a `204 No Content` response.

# 🗁 Handling Errors in Responses

NestJS provides built-in HTTP exceptions.

For example:

```typescript
import {
  Controller,
  Get,
  NotFoundException,
  Param,
  ParseIntPipe,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get(':id')
  findOne(
    @Param('id', ParseIntPipe) id: number,
  ) {
    const user = null;

    if (!user) {
      throw new NotFoundException(
        'User not found',
      );
    }

    return user;
  }
}
```

NestJS converts the exception into an HTTP error response.

Example:

```json
{
  "statusCode": 404,
  "message": "User not found",
  "error": "Not Found"
}
```

Common built-in exceptions include:

| Exception | HTTP Status |
| --- | ---: |
| `BadRequestException` | 400 |
| `UnauthorizedException` | 401 |
| `ForbiddenException` | 403 |
| `NotFoundException` | 404 |
| `ConflictException` | 409 |
| `UnprocessableEntityException` | 422 |
| `InternalServerErrorException` | 500 |
| `ServiceUnavailableException` | 503 |

Exception filters and custom exception handling are covered in the dedicated exception-filter section.

# 🗁 Understanding Platform Independence

NestJS supports multiple HTTP platforms through adapters.

The two common adapters are:

* Express.
* Fastify.

NestJS decorators provide a consistent abstraction across these platforms.

For example:

```typescript
@Get(':id')
findOne(@Param('id') id: string) {
  return {
    id,
  };
}
```

This controller code does not depend directly on Express or Fastify.

By contrast:

```typescript
@Get()
findAll(@Res() response: Response) {
  response.status(200).json([]);
}
```

This example depends on the Express response API.

The practical distinction is:

| Approach | Platform dependency |
| --- | --- |
| `@Param()` | NestJS abstraction |
| `@Query()` | NestJS abstraction |
| `@Body()` | NestJS abstraction |
| `@Headers()` | NestJS abstraction |
| `@HttpCode()` | NestJS abstraction |
| `@Header()` | NestJS abstraction |
| `@Res()` | Underlying adapter |
| `@Req()` | Underlying adapter |

Prefer NestJS abstractions unless direct adapter functionality is required.

# 🗁 Best Practices

* Prefer returning values from controllers instead of manually sending responses.
* Use `@Res({ passthrough: true })` when you need to modify response metadata but retain NestJS response handling.
* Use `@HttpCode()` to define appropriate status codes.
* Use `@Header()` for static response headers.
* Use `@Redirect()` for controlled redirect behavior.
* Avoid mixing standard response handling and manually managed responses in the same handler.
* Keep controllers focused on HTTP concerns.
* Move business logic into providers and services.
* Return consistent response structures where appropriate.
* Never expose sensitive fields in response payloads.
* Avoid returning internal error details to clients.
* Prefer platform-independent decorators when possible.
* Document response status codes and response schemas.

# 🗁 Common Mistakes

**Using `@Res()` without sending a response**

When using `@Res()` without passthrough, you take responsibility for completing the response.

**Mixing response-handling approaches**

Avoid manually sending a response and also returning a value that NestJS is expected to send.

**Using incorrect HTTP status codes**

Choose status codes according to the operation's actual result.

**Returning sensitive properties**

Never expose passwords, password hashes, private tokens, or internal secrets.

**Assuming Express and Fastify APIs are identical**

Their request and response objects have different APIs.

**Using redirects with untrusted URLs**

Validate redirect destinations to prevent open redirects.

**Putting business logic inside controllers**

Controllers should coordinate requests and responses, while providers and services handle application logic.

# 🗁 Key Takeaways

* Controllers receive HTTP requests and produce HTTP responses.
* NestJS provides a platform-independent abstraction over HTTP adapters.
* `@Req()` accesses the underlying request object.
* `@Res()` accesses the underlying response object.
* Returning a value is the recommended default response-handling approach.
* `@Res({ passthrough: true })` allows response customization without taking over response completion.
* `@HttpCode()` defines the response status code.
* `@Header()` sets response headers.
* `@Redirect()` handles redirects.
* NestJS automatically serializes ordinary returned objects into JSON.
* Serialization interceptors can control exposed response properties.
* Built-in HTTP exceptions provide standard error responses.

# 🗁 Practice Exercises

* Create a GET endpoint that returns a JSON object.
* Access the request method and URL using `@Req()`.
* Create an endpoint that returns a custom HTTP status code.
* Set a static response header using `@Header()`.
* Set a dynamic response header using `@Res({ passthrough: true })`.
* Create a redirect endpoint using `@Redirect()`.
* Return a `204 No Content` response after a successful delete operation.
* Create a response DTO or class for a user resource.
* Exclude a sensitive property using class-transformer.
* Configure `ClassSerializerInterceptor`.
* Compare standard response handling with library-specific response handling.
* Run the same controller logic using Express and Fastify adapters where practical.

The objective is to understand how NestJS receives HTTP requests, constructs responses, and provides both platform-independent and adapter-specific response handling.
