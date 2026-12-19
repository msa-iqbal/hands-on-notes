# Add API Documentation

API documentation describes how clients interact with an application programming interface (API). It explains available endpoints, HTTP methods, request parameters, authentication requirements, response structures, status codes, and error formats.

Well-maintained API documentation helps frontend developers, mobile developers, external integrations, testers, and other backend engineers understand and consume an API without having to inspect its implementation.

This recipe demonstrates how to add interactive API documentation to a NestJS application using **OpenAPI** and **Swagger UI**.

# 🗁 What Is API Documentation?

API documentation is a technical reference describing how an API works and how to use it.

A typical REST API document contains:

* Endpoint paths and HTTP methods.
* Request headers and authentication requirements.
* Path parameters and query parameters.
* Request body schemas.
* Response schemas and examples.
* HTTP status codes.
* Validation rules.
* Error response formats.
* Pagination, filtering, and sorting behavior.
* Rate limits and operational constraints.

For example:

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Authenticate a user |
| `POST` | `/api/v1/auth/register` | Register a user |
| `GET` | `/api/v1/users` | Retrieve users |
| `GET` | `/api/v1/users/:id` | Retrieve a user |
| `PATCH` | `/api/v1/users/:id` | Update a user |
| `DELETE` | `/api/v1/users/:id` | Delete a user |

# 🗁 What Is OpenAPI?

OpenAPI is a specification for describing HTTP APIs in a machine-readable format.

An OpenAPI document describes:

* API metadata.
* Available paths and operations.
* Parameters and request bodies.
* Authentication schemes.
* Response formats.
* Data models and schemas.
* Reusable components.

OpenAPI documents can be represented in JSON or YAML.

Example:

```yaml
openapi: 3.1.0
info:
  title: Example API
  version: 1.0.0
  description: Example REST API documentation

servers:
  - url: https://api.example.com

paths:
  /users:
    get:
      summary: Retrieve users
      responses:
        "200":
          description: Users retrieved successfully
```

OpenAPI is independent of NestJS. It can describe APIs implemented with NestJS, Express, FastAPI, Spring Boot, ASP.NET Core, and other frameworks.

# 🗁 What Is Swagger?

Swagger is an ecosystem of tools for working with OpenAPI specifications.

Common tools include:

| Tool | Purpose |
|---|---|
| Swagger UI | Interactive browser-based API documentation |
| Swagger Editor | Create and edit OpenAPI specifications |
| Swagger Codegen | Generate client SDKs and server stubs |
| OpenAPI Specification | Standard API description format |

NestJS integrates with Swagger through the `@nestjs/swagger` package.

# 🗁 Documentation Architecture

The NestJS Swagger integration inspects application metadata and generates an OpenAPI document.

```mermaid
flowchart TD
    A[NestJS Controllers] --> D[Swagger Metadata]
    B[DTOs and Validation Decorators] --> D
    C[Authentication and Response Decorators] --> D
    D --> E[OpenAPI Document]
    E --> F[Swagger UI]
    E --> G[OpenAPI JSON]
    E --> H[OpenAPI YAML or Other Tooling]
```

The generated specification can be displayed in Swagger UI or consumed by external tools.

# 🗁 Prerequisites

Before starting, prepare:

* A working NestJS application.
* At least one controller.
* Request and response DTOs.
* Basic knowledge of decorators and dependency injection.
* A running API server.

Install the required package:

```bash
npm install @nestjs/swagger
```

The package integrates OpenAPI generation and Swagger UI with NestJS.

# 🗁 Configure Swagger in NestJS

Open:

`src/main.ts`

Configure Swagger during application bootstrap:

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';

import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.setGlobalPrefix('api/v1');

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );

  const swaggerConfig = new DocumentBuilder()
    .setTitle('Example API')
    .setDescription('REST API documentation for the application')
    .setVersion('1.0.0')
    .build();

  const document = SwaggerModule.createDocument(
    app,
    swaggerConfig,
  );

  SwaggerModule.setup('docs', app, document);

  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

The configuration performs several operations:

* Creates the NestJS application.
* Sets a global API prefix.
* Enables request validation.
* Defines OpenAPI metadata.
* Generates the OpenAPI document.
* Hosts Swagger UI at the configured route.

With this configuration, documentation is available at:

```text
http://localhost:3000/docs
```

The generated OpenAPI JSON is available at:

```text
http://localhost:3000/docs-json
```

The exact generated route can be customized through Swagger options.

# 🗁 Configure API Metadata

`DocumentBuilder` provides methods for defining API information.

```typescript
const swaggerConfig = new DocumentBuilder()
  .setTitle('Company Management API')
  .setDescription(
    'API documentation for the company management platform',
  )
  .setVersion('1.0.0')
  .setContact(
    'API Support',
    'https://example.com/support',
    'support@example.com',
  )
  .setLicense(
    'MIT',
    'https://opensource.org/licenses/MIT',
  )
  .addServer(
    'http://localhost:3000',
    'Local development server',
  )
  .addServer(
    'https://api.example.com',
    'Production server',
  )
  .build();
```

Metadata helps developers identify the API, understand its purpose, and locate support resources.

Only publish server URLs that are valid for the intended documentation audience.

# 🗁 Document Controllers

NestJS Swagger discovers controllers and their operations through decorators.

Consider a user controller:

`src/users/users.controller.ts`

```typescript
import {
  Controller,
  Get,
  Param,
} from '@nestjs/common';

import {
  ApiOperation,
  ApiParam,
  ApiResponse,
  ApiTags,
} from '@nestjs/swagger';

@ApiTags('Users')
@Controller('users')
export class UsersController {
  @Get()
  @ApiOperation({
    summary: 'Retrieve all users',
    description: 'Returns the list of registered users.',
  })
  @ApiResponse({
    status: 200,
    description: 'Users retrieved successfully.',
  })
  findAll() {
    return [];
  }

  @Get(':id')
  @ApiOperation({
    summary: 'Retrieve a user',
  })
  @ApiParam({
    name: 'id',
    description: 'Unique user identifier',
    example: 'user-123',
  })
  @ApiResponse({
    status: 200,
    description: 'User retrieved successfully.',
  })
  @ApiResponse({
    status: 404,
    description: 'User not found.',
  })
  findOne(@Param('id') id: string) {
    return {
      id,
    };
  }
}
```

Important decorators:

| Decorator | Purpose |
|---|---|
| `@ApiTags()` | Groups endpoints in Swagger UI |
| `@ApiOperation()` | Documents an operation |
| `@ApiResponse()` | Describes an HTTP response |
| `@ApiParam()` | Documents a path parameter |
| `@ApiQuery()` | Documents a query parameter |
| `@ApiBody()` | Describes a request body |
| `@ApiHeader()` | Documents a request header |
| `@ApiBearerAuth()` | Documents bearer authentication |

# 🗁 Document Request DTOs

Swagger needs schema metadata to describe request bodies.

Consider a registration DTO:

`src/users/dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
  MinLength,
} from 'class-validator';

import {
  ApiProperty,
} from '@nestjs/swagger';

export class CreateUserDto {
  @ApiProperty({
    description: 'Full name of the user',
    example: 'John Doe',
    minLength: 2,
  })
  @IsString()
  @IsNotEmpty()
  name: string;

  @ApiProperty({
    description: 'Unique email address',
    example: 'john@example.com',
  })
  @IsEmail()
  email: string;

  @ApiProperty({
    description: 'Account password',
    example: 'StrongPassword123!',
    minLength: 8,
    writeOnly: true,
  })
  @IsString()
  @MinLength(8)
  password: string;
}
```

`@ApiProperty()` adds schema metadata to a DTO property.

The validation decorators define runtime validation rules. Swagger decorators describe the API contract. They serve different purposes and should be kept consistent.

The `writeOnly` property indicates that a field is intended for input and should not be exposed as a response property.

# 🗁 Document Optional Properties

Use `@ApiPropertyOptional()` for optional DTO fields.

```typescript
import {
  IsOptional,
  IsString,
  MaxLength,
} from 'class-validator';

import {
  ApiPropertyOptional,
} from '@nestjs/swagger';

export class UpdateUserDto {
  @ApiPropertyOptional({
    description: 'Updated user name',
    example: 'Jane Doe',
    maxLength: 100,
  })
  @IsOptional()
  @IsString()
  @MaxLength(100)
  name?: string;

  @ApiPropertyOptional({
    description: 'Updated profile biography',
    example: 'Software engineer',
  })
  @IsOptional()
  @IsString()
  bio?: string;
}
```

Optional Swagger properties should correspond to the actual application validation and update semantics.

# 🗁 Document Response DTOs

Request DTOs describe incoming data. Response DTOs describe data returned by the API.

Create:

`src/users/dto/user-response.dto.ts`

```typescript
import {
  ApiProperty,
} from '@nestjs/swagger';

export class UserResponseDto {
  @ApiProperty({
    example: 'user-123',
  })
  id: string;

  @ApiProperty({
    example: 'John Doe',
  })
  name: string;

  @ApiProperty({
    example: 'john@example.com',
  })
  email: string;

  @ApiProperty({
    example: '2026-12-01T10:30:00.000Z',
    format: 'date-time',
  })
  createdAt: Date;
}
```

Use the response DTO in a controller:

```typescript
import {
  Controller,
  Get,
  Param,
} from '@nestjs/common';

import {
  ApiOkResponse,
  ApiNotFoundResponse,
  ApiTags,
} from '@nestjs/swagger';

import { UserResponseDto } from './dto/user-response.dto';

@ApiTags('Users')
@Controller('users')
export class UsersController {
  @Get(':id')
  @ApiOkResponse({
    description: 'User retrieved successfully',
    type: UserResponseDto,
  })
  @ApiNotFoundResponse({
    description: 'User not found',
  })
  findOne(
    @Param('id') id: string,
  ): Promise<UserResponseDto> {
    return this.usersService.findOne(id);
  }
}
```

The example assumes that `usersService` is injected and implemented in the controller.

Useful response decorators include:

| Decorator | HTTP status |
|---|---|
| `@ApiOkResponse()` | 200 |
| `@ApiCreatedResponse()` | 201 |
| `@ApiAcceptedResponse()` | 202 |
| `@ApiNoContentResponse()` | 204 |
| `@ApiBadRequestResponse()` | 400 |
| `@ApiUnauthorizedResponse()` | 401 |
| `@ApiForbiddenResponse()` | 403 |
| `@ApiNotFoundResponse()` | 404 |
| `@ApiConflictResponse()` | 409 |
| `@ApiInternalServerErrorResponse()` | 500 |

# 🗁 Document Query Parameters

Query parameters are commonly used for filtering, pagination, sorting, and searching.

Example:

```typescript
import {
  Controller,
  Get,
  Query,
} from '@nestjs/common';

import {
  ApiQuery,
  ApiTags,
} from '@nestjs/swagger';

@ApiTags('Users')
@Controller('users')
export class UsersController {
  @Get()
  @ApiQuery({
    name: 'page',
    required: false,
    type: Number,
    example: 1,
  })
  @ApiQuery({
    name: 'limit',
    required: false,
    type: Number,
    example: 20,
  })
  @ApiQuery({
    name: 'search',
    required: false,
    type: String,
    example: 'john',
  })
  findAll(
    @Query('page') page = 1,
    @Query('limit') limit = 20,
    @Query('search') search?: string,
  ) {
    return {
      page,
      limit,
      search,
    };
  }
}
```

The documentation will describe the available query parameters.

For larger query models, use a dedicated DTO with Swagger and validation decorators instead of defining many individual query parameters.

# 🗁 Document Path Parameters

Path parameters identify resources in an endpoint.

Example:

```typescript
@Get(':id')
@ApiParam({
  name: 'id',
  type: String,
  required: true,
  description: 'Unique identifier of the user',
  example: 'user-123',
})
findOne(@Param('id') id: string) {
  return this.usersService.findOne(id);
}
```

A documented endpoint might appear as:

```text
GET /api/v1/users/{id}
```

Path parameters should be described with their expected types, constraints, and examples.

# 🗁 Document Authentication

Many APIs require authentication through bearer tokens.

Add bearer authentication to the Swagger configuration:

```typescript
const swaggerConfig = new DocumentBuilder()
  .setTitle('Example API')
  .setDescription('Application API documentation')
  .setVersion('1.0.0')
  .addBearerAuth(
    {
      type: 'http',
      scheme: 'bearer',
      bearerFormat: 'JWT',
      name: 'Authorization',
      description: 'Enter the access token',
      in: 'header',
    },
    'access-token',
  )
  .build();
```

Apply the authentication requirement to a controller:

```typescript
import {
  ApiBearerAuth,
  ApiTags,
} from '@nestjs/swagger';

@ApiTags('Users')
@ApiBearerAuth('access-token')
@Controller('users')
export class UsersController {}
```

Or apply it to an individual operation:

```typescript
@Get('profile')
@ApiBearerAuth('access-token')
getProfile() {
  return this.usersService.getProfile();
}
```

The security scheme name in `@ApiBearerAuth()` must match the name registered in `addBearerAuth()`.

Swagger UI will display an authorization control that allows users to provide a JWT access token when testing protected endpoints.

Adding the Swagger security requirement documents authentication. It does not implement or enforce authentication. Use NestJS guards and your authentication strategy to protect the actual endpoints.

# 🗁 Document Multiple Authentication Schemes

An API may support more than one authentication mechanism.

For example, an API might use:

* JWT bearer authentication.
* API keys for service integrations.

Configure both:

```typescript
const swaggerConfig = new DocumentBuilder()
  .setTitle('Integration API')
  .setVersion('1.0.0')
  .addBearerAuth(
    {
      type: 'http',
      scheme: 'bearer',
      bearerFormat: 'JWT',
    },
    'access-token',
  )
  .addApiKey(
    {
      type: 'apiKey',
      name: 'x-api-key',
      in: 'header',
      description: 'API key for service integration',
    },
    'api-key',
  )
  .build();
```

Apply the appropriate security requirement to each endpoint.

Do not document an authentication mechanism as available unless the application actually implements and enforces it.

# 🗁 Document File Uploads

File upload endpoints require a multipart request body.

For example:

```typescript
import {
  Controller,
  Post,
  UploadedFile,
  UseInterceptors,
} from '@nestjs/common';

import {
  FileInterceptor,
} from '@nestjs/platform-express';

import {
  ApiConsumes,
  ApiBody,
  ApiTags,
} from '@nestjs/swagger';

@ApiTags('Files')
@Controller('files')
export class FilesController {
  @Post('upload')
  @UseInterceptors(FileInterceptor('file'))
  @ApiConsumes('multipart/form-data')
  @ApiBody({
    schema: {
      type: 'object',
      properties: {
        file: {
          type: 'string',
          format: 'binary',
        },
      },
      required: ['file'],
    },
  })
  upload(
    @UploadedFile() file: Express.Multer.File,
  ) {
    return {
      filename: file.filename,
      size: file.size,
    };
  }
}
```

`@ApiConsumes('multipart/form-data')` indicates the request content type.

The schema describes the uploaded file as a binary field.

For multiple files, describe the property as an array of binary strings.

# 🗁 Document Enums

Enums restrict a property to a defined set of values.

Define an enum:

```typescript
export enum UserRole {
  ADMIN = 'admin',
  EDITOR = 'editor',
  USER = 'user',
}
```

Use it in a DTO:

```typescript
import {
  IsEnum,
} from 'class-validator';

import {
  ApiProperty,
} from '@nestjs/swagger';

export class AssignRoleDto {
  @ApiProperty({
    enum: UserRole,
    enumName: 'UserRole',
    example: UserRole.USER,
  })
  @IsEnum(UserRole)
  role: UserRole;
}
```

The `enumName` option helps Swagger generate a reusable schema component.

# 🗁 Document Arrays and Nested Objects

Swagger supports nested DTOs and array properties.

Example:

```typescript
import {
  ApiProperty,
} from '@nestjs/swagger';

class AddressDto {
  @ApiProperty({
    example: 'Dhaka',
  })
  city: string;

  @ApiProperty({
    example: 'Bangladesh',
  })
  country: string;
}

export class CustomerResponseDto {
  @ApiProperty({
    example: 'customer-100',
  })
  id: string;

  @ApiProperty({
    type: AddressDto,
  })
  address: AddressDto;

  @ApiProperty({
    type: [String],
    example: ['active', 'verified'],
  })
  tags: string[];
}
```

For circular DTO relationships, use lazy type references where required:

```typescript
@ApiProperty({
  type: () => CategoryDto,
})
category: CategoryDto;
```

For arrays of nested DTOs:

```typescript
@ApiProperty({
  type: () => [AddressDto],
})
addresses: AddressDto[];
```

# 🗁 Document Pagination Responses

A paginated endpoint should document both its data and pagination metadata.

Define a response DTO:

```typescript
import {
  ApiProperty,
} from '@nestjs/swagger';

import {
  UserResponseDto,
} from './user-response.dto';

export class UserListResponseDto {
  @ApiProperty({
    type: [UserResponseDto],
  })
  data: UserResponseDto[];

  @ApiProperty({
    example: 1,
  })
  page: number;

  @ApiProperty({
    example: 20,
  })
  limit: number;

  @ApiProperty({
    example: 150,
  })
  total: number;

  @ApiProperty({
    example: 8,
  })
  totalPages: number;
}
```

Use it in a controller:

```typescript
@Get()
@ApiOkResponse({
  type: UserListResponseDto,
  description: 'Paginated list of users',
})
findAll() {
  return this.usersService.findAll();
}
```

Example response:

```json
{
  "data": [
    {
      "id": "user-123",
      "name": "John Doe",
      "email": "john@example.com",
      "createdAt": "2026-12-01T10:30:00.000Z"
    }
  ],
  "page": 1,
  "limit": 20,
  "total": 150,
  "totalPages": 8
}
```

The documented schema should match the actual API response. Avoid describing pagination fields that the implementation does not return.

# 🗁 Document Error Responses

Consistent error documentation helps clients handle failures correctly.

Consider a standard error response:

```json
{
  "statusCode": 400,
  "message": [
    "email must be an email"
  ],
  "error": "Bad Request"
}
```

Create an error DTO:

```typescript
import {
  ApiProperty,
} from '@nestjs/swagger';

export class ErrorResponseDto {
  @ApiProperty({
    example: 400,
  })
  statusCode: number;

  @ApiProperty({
    example: ['Invalid request data'],
    type: [String],
  })
  message: string | string[];

  @ApiProperty({
    example: 'Bad Request',
  })
  error: string;
}
```

Document it:

```typescript
@Post()
@ApiBadRequestResponse({
  description: 'Invalid request data',
  type: ErrorResponseDto,
})
@ApiConflictResponse({
  description: 'Resource already exists',
  type: ErrorResponseDto,
})
create(@Body() dto: CreateUserDto) {
  return this.usersService.create(dto);
}
```

If the application uses a custom exception filter or a different error response format, document that actual format instead.

# 🗁 Create Reusable Response Decorators

Repeated Swagger response decorators can make controllers verbose.

Create a reusable decorator:

`src/common/decorators/api-error-responses.decorator.ts`

```typescript
import {
  applyDecorators,
} from '@nestjs/common';

import {
  ApiBadRequestResponse,
  ApiConflictResponse,
  ApiInternalServerErrorResponse,
  ApiNotFoundResponse,
  ApiUnauthorizedResponse,
} from '@nestjs/swagger';

export function ApiCommonErrors() {
  return applyDecorators(
    ApiBadRequestResponse({
      description: 'Invalid request',
    }),
    ApiUnauthorizedResponse({
      description: 'Authentication required',
    }),
    ApiNotFoundResponse({
      description: 'Resource not found',
    }),
    ApiConflictResponse({
      description: 'Resource conflict',
    }),
    ApiInternalServerErrorResponse({
      description: 'Internal server error',
    }),
  );
}
```

Use it in controllers:

```typescript
@Get(':id')
@ApiCommonErrors()
findOne(@Param('id') id: string) {
  return this.usersService.findOne(id);
}
```

Reusable decorators help maintain consistent API documentation across multiple modules.

# 🗁 Use Swagger CLI Plugin

Manually adding `@ApiProperty()` to every DTO property can become repetitive.

NestJS provides a Swagger CLI plugin that can automatically infer some schema metadata from TypeScript source code.

The plugin can infer information such as:

* Property types.
* Optional properties.
* Basic validation metadata.
* Comments used as descriptions.
* Default values.

For the standard NestJS CLI compiler, configure the plugin in `nest-cli.json`:

```json
{
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "plugins": [
      {
        "name": "@nestjs/swagger",
        "options": {
          "classValidatorShim": true,
          "introspectComments": true
        }
      }
    ]
  }
}
```

For example:

```typescript
export class CreateProductDto {
  /**
   * Product display name.
   * @example Mechanical Keyboard
   */
  @IsString()
  name: string;

  @IsOptional()
  @IsString()
  description?: string;
}
```

The plugin can infer additional documentation metadata during compilation.

Important considerations:

* The plugin is a build-time feature.
* It does not replace runtime validation.
* It does not automatically document every business rule.
* Advanced schemas may still require explicit Swagger decorators.
* Compiler integration depends on the project's build setup.

After changing compiler configuration, restart the application and regenerate the OpenAPI document.

# 🗁 Configure Swagger UI Options

Swagger UI can be customized through the options argument of `SwaggerModule.setup()`.

Example:

```typescript
SwaggerModule.setup(
  'docs',
  app,
  document,
  {
    customSiteTitle: 'Company API Documentation',
    swaggerOptions: {
      persistAuthorization: true,
      filter: true,
      displayRequestDuration: true,
      docExpansion: 'none',
      tagsSorter: 'alpha',
      operationsSorter: 'alpha',
    },
  },
);
```

Common options:

| Option | Purpose |
|---|---|
| `persistAuthorization` | Retains authorization input across page reloads |
| `filter` | Enables endpoint filtering |
| `displayRequestDuration` | Displays request duration |
| `docExpansion` | Controls initial operation expansion |
| `tagsSorter` | Controls tag ordering |
| `operationsSorter` | Controls operation ordering |

Be careful with persistent authorization in shared or public environments. Avoid leaving sensitive credentials in a browser session.

# 🗁 Generate an OpenAPI JSON File

The generated OpenAPI document can be saved as a JSON artifact.

This is useful for:

* Generating frontend SDKs.
* Contract testing.
* CI validation.
* API gateways.
* External documentation platforms.
* Version comparison.

Install a file-writing utility only if needed. A simple Node.js example can use the built-in filesystem module.

Create:

`scripts/export-openapi.ts`

```typescript
import { NestFactory } from '@nestjs/core';
import { SwaggerModule, DocumentBuilder } from '@nestjs/swagger';
import { writeFile } from 'node:fs/promises';

import { AppModule } from '../src/app.module';

async function generateOpenApi() {
  const app = await NestFactory.create(AppModule, {
    logger: false,
  });

  const config = new DocumentBuilder()
    .setTitle('Example API')
    .setDescription('Application API documentation')
    .setVersion('1.0.0')
    .build();

  const document = SwaggerModule.createDocument(
    app,
    config,
  );

  await writeFile(
    'openapi.json',
    JSON.stringify(document, null, 2),
    'utf8',
  );

  await app.close();
}

generateOpenApi().catch((error) => {
  console.error('OpenAPI generation failed:', error);
  process.exitCode = 1;
});
```

Run this script using a TypeScript execution tool configured for your project, such as `tsx`:

```bash
npm install -D tsx
```

Add a package script:

```json
{
  "scripts": {
    "openapi:generate": "tsx scripts/export-openapi.ts"
  }
}
```

Generate the file:

```bash
npm run openapi:generate
```

Expected output:

```text
openapi.json
```

The script creates a NestJS application context, generates the OpenAPI document, writes it to disk, and closes the application.

For applications requiring environment variables, make sure the generation process loads the same configuration required by the application.

# 🗁 Validate the OpenAPI Document

A generated specification should be validated before publication.

You can use a validator such as Redocly CLI.

Install it:

```bash
npm install -D @redocly/cli
```

Validate the generated file:

```bash
npx redocly lint openapi.json
```

A valid specification is easier to consume with documentation tools, SDK generators, and API gateways.

Validation can identify:

* Invalid schema structures.
* Missing operation metadata.
* Inconsistent references.
* Incorrect response definitions.
* Documentation quality issues.

# 🗁 Generate API Client SDKs

OpenAPI can be used to generate client libraries.

For example, install OpenAPI Generator CLI using its recommended installation method for your operating system.

A representative command using an installed CLI:

```bash
openapi-generator-cli generate \
  -i openapi.json \
  -g typescript-fetch \
  -o generated/client
```

This generates a TypeScript Fetch-based client from the OpenAPI specification.

Other generators support languages and frameworks such as:

* TypeScript.
* JavaScript.
* Java.
* Python.
* PHP.
* Go.
* C#.
* Kotlin.

Generated clients should be reviewed and tested against the actual API contract.

# 🗁 Configure API Versioning

API versioning helps maintain compatibility when an API evolves.

A URI-based versioning strategy can use paths such as:

```text
/api/v1/users
/api/v2/users
```

Enable URI versioning in NestJS:

```typescript
import {
  VersioningType,
} from '@nestjs/common';

app.enableVersioning({
  type: VersioningType.URI,
});
```

Apply versions to controllers:

```typescript
import {
  Controller,
  Get,
  Version,
} from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  @Version('1')
  findAllV1() {
    return [];
  }

  @Get()
  @Version('2')
  findAllV2() {
    return [];
  }
}
```

Swagger documentation should describe the available versions clearly.

For multiple API versions, generate separate OpenAPI documents or use a deliberate grouping strategy so clients can select the appropriate contract.

# 🗁 Generate Separate OpenAPI Documents

An application may expose public, internal, and administrative APIs.

These APIs may require separate documentation.

For example:

```typescript
const publicConfig = new DocumentBuilder()
  .setTitle('Public API')
  .setVersion('1.0.0')
  .build();

const publicDocument = SwaggerModule.createDocument(
  app,
  publicConfig,
  {
    include: [PublicModule],
  },
);

SwaggerModule.setup(
  'docs/public',
  app,
  publicDocument,
);

const adminConfig = new DocumentBuilder()
  .setTitle('Admin API')
  .setVersion('1.0.0')
  .build();

const adminDocument = SwaggerModule.createDocument(
  app,
  adminConfig,
  {
    include: [AdminModule],
  },
);

SwaggerModule.setup(
  'docs/admin',
  app,
  adminDocument,
);
```

This example assumes that `PublicModule` and `AdminModule` are registered application modules.

Separate documents help organize large APIs and prevent unrelated endpoints from appearing in the same documentation interface.

# 🗁 Protect API Documentation

Swagger UI can expose information about:

* Internal endpoint structures.
* Request and response schemas.
* Authentication mechanisms.
* Administrative operations.
* Integration details.

For public APIs, publishing documentation may be intentional.

For internal APIs, consider:

* Disabling documentation in production.
* Requiring authentication.
* Restricting access through network policies.
* Publishing only selected modules.
* Avoiding internal server addresses and secrets in examples.
* Separating internal and public OpenAPI specifications.

A simple environment-based configuration:

```typescript
if (process.env.ENABLE_API_DOCS === 'true') {
  const config = new DocumentBuilder()
    .setTitle('Example API')
    .setVersion('1.0.0')
    .build();

  const document = SwaggerModule.createDocument(
    app,
    config,
  );

  SwaggerModule.setup('docs', app, document);
}
```

Configure the environment variable:

```env
ENABLE_API_DOCS=true
```

For a production deployment where documentation should be disabled:

```env
ENABLE_API_DOCS=false
```

If documentation must remain available in production, protect it with an appropriate authentication and authorization mechanism.

# 🗁 Organize Swagger Documentation

As an API grows, consistent organization becomes important.

A useful structure is:

```text
src/
├── auth/
│   ├── auth.controller.ts
│   └── dto/
│       ├── login.dto.ts
│       └── register.dto.ts
├── users/
│   ├── users.controller.ts
│   └── dto/
│       ├── create-user.dto.ts
│       ├── update-user.dto.ts
│       └── user-response.dto.ts
├── products/
│   ├── products.controller.ts
│   └── dto/
│       ├── create-product.dto.ts
│       └── product-response.dto.ts
├── common/
│   ├── decorators/
│   │   └── api-error-responses.decorator.ts
│   └── dto/
│       └── error-response.dto.ts
├── app.module.ts
└── main.ts
```

Recommended conventions:

* Use `@ApiTags()` to group related endpoints.
* Use descriptive operation summaries.
* Document all expected response status codes.
* Reuse response DTOs where appropriate.
* Keep examples realistic and non-sensitive.
* Document authentication requirements consistently.
* Keep schemas aligned with actual runtime behavior.
* Avoid exposing internal implementation details unnecessarily.

# 🗁 Test the Documentation

Start the application:

```bash
npm run start:dev
```

Open Swagger UI:

```text
http://localhost:3000/docs
```

Verify that:

* Controllers appear under the correct tags.
* All expected endpoints are listed.
* HTTP methods and paths are correct.
* Request body schemas are accurate.
* Required and optional fields are represented correctly.
* Query and path parameters are documented.
* Response schemas match actual API responses.
* Authentication is described correctly.
* Error responses are included.
* Example values are useful and realistic.

Test an endpoint directly through Swagger UI.

For protected endpoints:

* Select the Authorize control.
* Enter a valid access token.
* Execute a protected operation.
* Verify the response and status code.

Also test the generated OpenAPI JSON:

```bash
curl http://localhost:3000/docs-json
```

Inspect the result and verify that the expected paths and schemas exist.

# 🗁 Automate Documentation Checks

API documentation should be updated whenever the API contract changes.

A CI pipeline can:

* Build the NestJS application.
* Generate the OpenAPI specification.
* Validate the specification.
* Compare it with a committed baseline.
* Publish the documentation artifact.

Example package scripts:

```json
{
  "scripts": {
    "build": "nest build",
    "openapi:generate": "tsx scripts/export-openapi.ts",
    "openapi:lint": "redocly lint openapi.json",
    "docs:check": "npm run build && npm run openapi:generate && npm run openapi:lint"
  }
}
```

Run the checks:

```bash
npm run docs:check
```

For API compatibility, consider checking changes to the OpenAPI document against the previous released specification.

Breaking changes may include:

* Removing an endpoint.
* Removing a required response property.
* Changing a property type.
* Making an optional request field required.
* Changing authentication requirements.
* Changing response status codes or structures.

A documentation build should be treated as part of API quality assurance rather than an optional final step.

# 🗁 Common Mistakes

| Mistake | Consequence | Better approach |
|---|---|---|
| Installing Swagger without configuring metadata | Incomplete documentation | Configure `DocumentBuilder` |
| Forgetting `@ApiProperty()` metadata | Missing or incomplete DTO schemas | Use Swagger decorators or the CLI plugin |
| Assuming validation decorators document everything | Incorrect or incomplete API schemas | Keep runtime validation and Swagger metadata aligned |
| Documenting only successful responses | Clients cannot understand failures | Document expected error responses |
| Incorrect authentication scheme names | Swagger authorization does not work as expected | Match security scheme names |
| Exposing internal endpoints publicly | Information disclosure | Separate or protect internal documentation |
| Leaving outdated examples | Confusing client implementations | Update examples with contract changes |
| Generating documentation from incomplete modules | Missing endpoints | Include the correct modules |
| Treating Swagger as an authentication mechanism | Unprotected endpoints | Enforce authentication with guards |
| Not validating generated OpenAPI | Invalid client SDK generation | Run an OpenAPI linter |
| Publishing breaking changes without review | Client compatibility problems | Compare specifications in CI |

# 🗁 Troubleshooting

**Swagger UI returns 404**

Check:

* The `SwaggerModule.setup()` path.
* Whether the application starts successfully.
* Whether a global prefix is configured.
* Whether a reverse proxy changes the route.

**Endpoints do not appear**

Check:

* Whether the controller is registered in a module.
* Whether the module is imported into the application.
* Whether the document includes the relevant module.
* Whether the controller has the expected route decorators.

**DTO properties are missing**

Check:

* Whether DTO properties have Swagger metadata.
* Whether the Swagger CLI plugin is configured correctly.
* Whether the project was restarted after configuration changes.
* Whether the property types are supported or require explicit schema definitions.

**Authentication does not work in Swagger UI**

Check:

* Whether `addBearerAuth()` is configured.
* Whether `@ApiBearerAuth()` uses the correct scheme name.
* Whether the endpoint is actually protected by an authentication guard.
* Whether the token is valid and correctly formatted.

**Generated responses do not match the actual API**

Check:

* Whether the controller response decorators describe the real return type.
* Whether DTO properties reflect serialization behavior.
* Whether global interceptors modify responses.
* Whether exception filters change error formats.
* Whether optional and nullable fields are described accurately.

**OpenAPI generation fails in a build script**

Check:

* Whether environment variables are loaded.
* Whether all required modules can initialize without listening on a network port.
* Whether external dependencies are available during generation.
* Whether the TypeScript execution tool supports the project's module configuration.

# 🗁 Testing Checklist

* [ ] `@nestjs/swagger` is installed.
* [ ] Swagger is configured in `main.ts`.
* [ ] API title, description, and version are defined.
* [ ] Controllers are grouped using tags.
* [ ] Operations have meaningful summaries.
* [ ] Path and query parameters are documented.
* [ ] Request DTOs have schema metadata.
* [ ] Response DTOs describe actual API responses.
* [ ] Optional properties are represented correctly.
* [ ] Enums and nested objects are documented.
* [ ] Authentication schemes are configured.
* [ ] Protected endpoints declare their security requirements.
* [ ] File upload endpoints describe multipart requests.
* [ ] Expected error responses are documented.
* [ ] Swagger UI loads successfully.
* [ ] The OpenAPI JSON document is accessible.
* [ ] The specification passes validation.
* [ ] Internal documentation is appropriately protected.
* [ ] Documentation generation is included in CI.

# 🗁 Further Improvements

After implementing Swagger documentation, consider adding:

* OpenAPI specification versioning.
* Separate public and internal API specifications.
* Automated API compatibility checks.
* TypeScript client generation.
* Contract testing between frontend and backend.
* API documentation deployment pipelines.
* Reusable schema and response decorators.
* Standardized error response models.
* Authentication-protected documentation.
* Documentation change reviews during pull requests.

# 🗁 Official Documentation

* [NestJS OpenAPI Documentation](https://docs.nestjs.com/openapi/introduction)
* [NestJS Swagger CLI Plugin](https://docs.nestjs.com/openapi/cli-plugin)
* [NestJS OpenAPI Security](https://docs.nestjs.com/openapi/security)
* [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
* [Swagger Documentation](https://swagger.io/docs/)
* [Swagger UI](https://github.com/swagger-api/swagger-ui)
* [Redocly CLI](https://redocly.com/docs/cli/)
* [OpenAPI Generator](https://openapi-generator.tech/)

# 🗁 Summary

API documentation provides a clear contract between backend services and API consumers.

NestJS integrates with OpenAPI through `@nestjs/swagger`, allowing developers to generate interactive Swagger UI documentation from controllers, DTOs, and decorators.

A reliable documentation workflow should describe request and response schemas, authentication, validation, error handling, and API versions accurately.

Automating OpenAPI generation and validation in CI helps keep documentation synchronized with the actual application contract.
