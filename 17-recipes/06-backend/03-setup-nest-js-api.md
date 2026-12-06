# Set Up a NestJS API

NestJS is a progressive Node.js framework for building efficient, scalable, and maintainable server-side applications. It uses TypeScript by default and builds on top of HTTP platforms such as Express and Fastify.

NestJS provides an opinionated application architecture based on:

* **Modules:** Organize related application capabilities.
* **Controllers:** Handle incoming HTTP requests and define routes.
* **Providers:** Encapsulate reusable business logic and services.
* **Dependency injection:** Manage dependencies and application components.
* **Decorators:** Declare routes, validation rules, metadata, and injection behavior.
* **Guards, pipes, interceptors, and filters:** Implement cross-cutting application concerns.

This recipe creates a production-oriented NestJS REST API using TypeScript, environment configuration, request validation, structured modules, and automated tests.

# 🗁 Prerequisites

Install the following tools:

| Tool | Purpose |
|---|---|
| Node.js 20 or later | JavaScript runtime |
| npm | Package management |
| TypeScript | Static type checking |
| Git | Version control |
| VS Code | Recommended editor |
| Postman or curl | API testing |

Verify the installed versions:

```bash
node --version
npm --version
git --version
```

NestJS 11 requires Node.js 20 or later.

# 🗁 Install the NestJS CLI

The NestJS CLI creates projects, generates application components, runs development servers, and builds applications.

Install it globally:

```bash
npm install -g @nestjs/cli
```

Verify the installation:

```bash
nest --version
```

Alternatively, use `npx` to execute the CLI without installing it globally.

# 🗁 Create a NestJS Project

Create a new project:

```bash
nest new nest-api
```

Select npm as the package manager when prompted.

Navigate into the project:

```bash
cd nest-api
```

Start the development server:

```bash
npm run start:dev
```

The development server normally listens on:

```text
http://localhost:3000
```

Open the default endpoint:

```bash
curl http://localhost:3000
```

The generated application should return a welcome message.

# 🗁 Understand the Default Project Structure

A newly generated NestJS project contains the following structure:

```text
nest-api/
├── src/
│   ├── app.controller.ts
│   ├── app.controller.spec.ts
│   ├── app.module.ts
│   ├── app.service.ts
│   └── main.ts
├── test/
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
├── eslint.config.mjs
├── nest-cli.json
├── package.json
├── package-lock.json
├── tsconfig.build.json
├── tsconfig.json
└── README.md
```

Important files:

| File | Responsibility |
|---|---|
| `main.ts` | Application entry point and bootstrap |
| `app.module.ts` | Root application module |
| `app.controller.ts` | Default HTTP controller |
| `app.service.ts` | Default application service |
| `package.json` | Dependencies and npm scripts |
| `nest-cli.json` | NestJS CLI configuration |
| `tsconfig.json` | TypeScript compiler configuration |
| `test/` | End-to-end tests |

# 🗁 Understand the NestJS Architecture

NestJS applications are organized around modules, controllers, and providers.

### 🖆 Modules

Modules group related functionality into cohesive application units.

A module uses the `@Module()` decorator:

```typescript
import { Module } from '@nestjs/common';

@Module({
  imports: [],
  controllers: [],
  providers: [],
  exports: [],
})
export class AppModule {}
```

Module properties:

* `imports`: Modules whose exported providers are required.
* `controllers`: Controllers responsible for handling requests.
* `providers`: Services and other injectable components.
* `exports`: Providers that other modules are allowed to consume.

### 🖆 Controllers

Controllers receive incoming HTTP requests and return responses.

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller('users')
export class UsersController {
  @Get()
  findAll() {
    return [];
  }
}
```

This controller defines:

```text
GET /users
```

### 🖆 Providers

Providers contain reusable application logic and are commonly implemented as services.

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  findAll() {
    return [];
  }
}
```

The `@Injectable()` decorator allows NestJS to manage the service through dependency injection.

### 🖆 Dependency Injection

Controllers receive services through constructor injection:

```typescript
@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }
}
```

NestJS resolves the service dependency from the module's provider registry.

### 🖆 Request Lifecycle

A simplified request lifecycle looks like this:

```mermaid
flowchart TD
    A[Incoming HTTP Request] --> B[Middleware]
    B --> C[Guards]
    C --> D[Interceptors: Before]
    D --> E[Pipes]
    E --> F[Controller]
    F --> G[Service / Provider]
    G --> H[Return Result]
    H --> I[Interceptors: After]
    I --> J[HTTP Response]
```

Exception filters handle exceptions raised during request processing.

# 🗁 Generate a Feature Module

Use the NestJS CLI to generate a users feature:

```bash
nest generate module users
nest generate controller users
nest generate service users
```

Short aliases are also available:

```bash
nest g module users
nest g controller users
nest g service users
```

The generated structure will resemble:

```text
src/
├── users/
│   ├── users.controller.ts
│   ├── users.module.ts
│   └── users.service.ts
├── app.module.ts
└── main.ts
```

The CLI automatically registers the generated controller and provider in the feature module.

# 🗁 Organize the Application Structure

For a maintainable API, use a feature-oriented directory structure.

```text
src/
├── common/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   └── decorators/
├── config/
│   └── configuration.ts
├── users/
│   ├── dto/
│   │   ├── create-user.dto.ts
│   │   └── update-user.dto.ts
│   ├── users.controller.ts
│   ├── users.module.ts
│   └── users.service.ts
├── app.module.ts
└── main.ts
```

Keep related controllers, services, DTOs, and module definitions together.

Avoid placing all application logic inside a single controller or service.

# 🗁 Install Required Dependencies

Install configuration, validation, and transformation packages:

```bash
npm install @nestjs/config class-validator class-transformer
```

Install the required development dependencies if they are not already included:

```bash
npm install -D @types/node
```

Package responsibilities:

| Package | Purpose |
|---|---|
| `@nestjs/config` | Environment configuration |
| `class-validator` | DTO validation |
| `class-transformer` | Transform incoming values into DTO instances |
| `@types/node` | Node.js TypeScript definitions |

# 🗁 Configure Environment Variables

Environment variables keep deployment-specific settings outside application source code.

Create a `.env` file:

```env
NODE_ENV=development
PORT=3000
API_PREFIX=api
```

Create a configuration file:

`src/config/configuration.ts`

```typescript
export default () => ({
  nodeEnv: process.env.NODE_ENV ?? 'development',
  port: Number(process.env.PORT ?? 3000),
  apiPrefix: process.env.API_PREFIX ?? 'api',
});
```

Register the configuration module in the root module:

`src/app.module.ts`

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import configuration from './config/configuration';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [configuration],
      envFilePath: '.env',
    }),
    UsersModule,
  ],
})
export class AppModule {}
```

`isGlobal: true` makes the configuration service available throughout the application without repeatedly importing `ConfigModule`.

Read configuration values through `ConfigService`:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class ExampleService {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  getPort(): number {
    return this.configService.get<number>('port', 3000);
  }
}
```

Do not commit real credentials or secrets to version control.

Create a `.env.example` file containing only placeholder values:

```env
NODE_ENV=development
PORT=3000
API_PREFIX=api
```

Add `.env` to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

# 🗁 Implement the Users Feature

The users feature demonstrates a basic REST API using an in-memory data store.

A database should replace this temporary storage in a persistent application.

### 🖆 Create the User DTO

Create:

`src/users/dto/create-user.dto.ts`

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
  MinLength,
} from 'class-validator';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  password: string;
}
```

DTOs define the expected shape of incoming request data.

Validation decorators specify which values are acceptable.

### 🖆 Create the Update DTO

Create:

`src/users/dto/update-user.dto.ts`

```typescript
import { PartialType } from '@nestjs/mapped-types';
import { CreateUserDto } from './create-user.dto';

export class UpdateUserDto extends PartialType(CreateUserDto) {}
```

Install the mapped types package if it is not already available:

```bash
npm install @nestjs/mapped-types
```

`PartialType()` creates a class in which all inherited properties are optional.

For a real user-management API, consider defining separate update DTOs that prevent sensitive properties such as passwords from being modified through general profile-update endpoints.

### 🖆 Implement the Users Service

Create:

`src/users/users.service.ts`

```typescript
import {
  Injectable,
  NotFoundException,
} from '@nestjs/common';

import { randomUUID } from 'node:crypto';

import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

interface User {
  id: string;
  name: string;
  email: string;
  password: string;
}

@Injectable()
export class UsersService {
  private readonly users: User[] = [];

  create(createUserDto: CreateUserDto) {
    const user: User = {
      id: randomUUID(),
      ...createUserDto,
    };

    this.users.push(user);

    return this.toPublicUser(user);
  }

  findAll() {
    return this.users.map((user) =>
      this.toPublicUser(user),
    );
  }

  findOne(id: string) {
    const user = this.users.find(
      (item) => item.id === id,
    );

    if (!user) {
      throw new NotFoundException('User not found');
    }

    return this.toPublicUser(user);
  }

  update(id: string, updateUserDto: UpdateUserDto) {
    const user = this.users.find(
      (item) => item.id === id,
    );

    if (!user) {
      throw new NotFoundException('User not found');
    }

    Object.assign(user, updateUserDto);

    return this.toPublicUser(user);
  }

  remove(id: string) {
    const index = this.users.findIndex(
      (item) => item.id === id,
    );

    if (index === -1) {
      throw new NotFoundException('User not found');
    }

    const [user] = this.users.splice(index, 1);

    return this.toPublicUser(user);
  }

  private toPublicUser(user: User) {
    const { password, ...publicUser } = user;

    return publicUser;
  }
}
```

Important implementation details:

* `randomUUID()` generates a unique identifier.
* `NotFoundException` produces an HTTP 404 response.
* `toPublicUser()` prevents passwords from appearing in API responses.
* `findAll()` returns public representations rather than internal user objects.

The in-memory array is temporary. Data disappears when the application restarts.

The example also does not implement password hashing or email uniqueness checks. Those must be addressed before using this feature with real accounts.

### 🖆 Implement the Users Controller

Create:

`src/users/users.controller.ts`

```typescript
import {
  Body,
  Controller,
  Delete,
  Get,
  Param,
  ParseUUIDPipe,
  Patch,
  Post,
} from '@nestjs/common';

import { UsersService } from './users.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Controller('users')
export class UsersController {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  @Post()
  create(@Body() createUserDto: CreateUserDto) {
    return this.usersService.create(createUserDto);
  }

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get(':id')
  findOne(
    @Param('id', ParseUUIDPipe) id: string,
  ) {
    return this.usersService.findOne(id);
  }

  @Patch(':id')
  update(
    @Param('id', ParseUUIDPipe) id: string,
    @Body() updateUserDto: UpdateUserDto,
  ) {
    return this.usersService.update(id, updateUserDto);
  }

  @Delete(':id')
  remove(
    @Param('id', ParseUUIDPipe) id: string,
  ) {
    return this.usersService.remove(id);
  }
}
```

The controller defines five REST endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/users` | Create a user |
| GET | `/users` | Retrieve all users |
| GET | `/users/:id` | Retrieve one user |
| PATCH | `/users/:id` | Update a user |
| DELETE | `/users/:id` | Delete a user |

`ParseUUIDPipe` validates the route parameter before the controller method executes.

### 🖆 Register the Users Module

Create or update:

`src/users/users.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

Register `UsersModule` in `AppModule`:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

import configuration from './config/configuration';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [configuration],
      envFilePath: '.env',
    }),
    UsersModule,
  ],
})
export class AppModule {}
```

# 🗁 Configure Global Validation

NestJS uses pipes to validate and transform incoming request data.

Configure a global `ValidationPipe` in:

`src/main.ts`

```typescript
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';

import { AppModule } from './app.module';
import { ConfigService } from '@nestjs/config';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const configService = app.get(ConfigService);

  const apiPrefix = configService.get<string>(
    'apiPrefix',
    'api',
  );

  const port = configService.get<number>(
    'port',
    3000,
  );

  app.setGlobalPrefix(apiPrefix);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
      transformOptions: {
        enableImplicitConversion: true,
      },
    }),
  );

  await app.listen(port);
}

bootstrap();
```

Validation options:

| Option | Behavior |
|---|---|
| `whitelist` | Removes properties without validation decorators |
| `forbidNonWhitelisted` | Rejects requests containing unknown properties |
| `transform` | Transforms plain request objects into DTO instances |
| `enableImplicitConversion` | Allows supported implicit type conversions |

The global prefix changes the users endpoint from:

```text
/users
```

to:

```text
/api/users
```

A request containing an unknown property is rejected instead of silently accepting unexpected input.

# 🗁 Add Basic API Documentation

For larger applications, OpenAPI documentation helps developers understand available endpoints.

Install Swagger support:

```bash
npm install @nestjs/swagger
```

Configure Swagger in `main.ts`:

```typescript
import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';
```

Add the following inside `bootstrap()` after creating the application:

```typescript
const swaggerConfig = new DocumentBuilder()
  .setTitle('NestJS API')
  .setDescription('REST API documentation')
  .setVersion('1.0')
  .build();

const document = SwaggerModule.createDocument(
  app,
  swaggerConfig,
);

SwaggerModule.setup('docs', app, document);
```

The Swagger UI is available at:

```text
http://localhost:3000/docs
```

When using a global API prefix, Swagger setup remains at `/docs` unless configured otherwise.

For richer documentation, add `@ApiTags()`, `@ApiOperation()`, `@ApiResponse()`, and `@ApiProperty()` decorators to controllers and DTOs.

# 🗁 Configure CORS

Cross-Origin Resource Sharing controls which browser origins may access the API.

Enable CORS in `main.ts`:

```typescript
app.enableCors({
  origin: ['http://localhost:5173'],
  methods: ['GET', 'POST', 'PATCH', 'DELETE'],
  credentials: true,
});
```

Replace the development origin with the actual frontend origins used in each environment.

Avoid allowing every origin when credentials or sensitive endpoints are involved.

# 🗁 Add a Health Endpoint

A health endpoint helps monitoring systems and deployment platforms determine whether an application responds to requests.

For a simple endpoint, add a controller:

`src/health.controller.ts`

```typescript
import { Controller, Get } from '@nestjs/common';

@Controller('health')
export class HealthController {
  @Get()
  check() {
    return {
      status: 'ok',
      timestamp: new Date().toISOString(),
    };
  }
}
```

Register it in `AppModule`:

```typescript
import { HealthController } from './health.controller';

@Module({
  imports: [
    // Existing modules
  ],
  controllers: [HealthController],
})
export class AppModule {}
```

The endpoint is:

```text
GET /api/health
```

For production monitoring, use `@nestjs/terminus` to check dependencies such as databases, caches, and other external services.

# 🗁 Test the API

Start the application:

```bash
npm run start:dev
```

### 🖆 Create a User

```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "SecurePass123"
  }'
```

The response should contain a user ID, name, and email, but not the password.

### 🖆 Retrieve All Users

```bash
curl http://localhost:3000/api/users
```

### 🖆 Retrieve One User

Replace the identifier with a UUID returned from the create request:

```bash
curl http://localhost:3000/api/users/USER_UUID
```

### 🖆 Update a User

```bash
curl -X PATCH http://localhost:3000/api/users/USER_UUID \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Smith"
  }'
```

### 🖆 Delete a User

```bash
curl -X DELETE http://localhost:3000/api/users/USER_UUID
```

### 🖆 Test Validation

Send an invalid request:

```bash
curl -X POST http://localhost:3000/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "",
    "email": "invalid-email",
    "password": "123"
  }'
```

The API should return an HTTP 400 response with validation details.

# 🗁 Run Automated Tests

NestJS projects generated through the CLI include a Jest-based testing setup.

Run unit tests:

```bash
npm run test
```

Run tests in watch mode:

```bash
npm run test:watch
```

Run end-to-end tests:

```bash
npm run test:e2e
```

Run test coverage:

```bash
npm run test:cov
```

### 🖆 Example Service Unit Test

Create or update:

`src/users/users.service.spec.ts`

```typescript
import { NotFoundException } from '@nestjs/common';
import { Test, TestingModule } from '@nestjs/testing';

import { UsersService } from './users.service';

describe('UsersService', () => {
  let service: UsersService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [UsersService],
    }).compile();

    service = module.get<UsersService>(UsersService);
  });

  it('should create a user', () => {
    const user = service.create({
      name: 'John Doe',
      email: 'john@example.com',
      password: 'SecurePass123',
    });

    expect(user).toHaveProperty('id');
    expect(user.name).toBe('John Doe');
    expect(user.email).toBe('john@example.com');
    expect(user).not.toHaveProperty('password');
  });

  it('should return all users', () => {
    service.create({
      name: 'Jane Doe',
      email: 'jane@example.com',
      password: 'SecurePass123',
    });

    expect(service.findAll()).toHaveLength(1);
  });

  it('should throw when a user does not exist', () => {
    expect(() => service.findOne('missing-id')).toThrow(
      NotFoundException,
    );
  });
});
```

Run the test:

```bash
npm run test -- users.service.spec.ts
```

# 🗁 Build for Production

Compile the TypeScript application:

```bash
npm run build
```

The compiled application is generated in the `dist/` directory.

Run the production build:

```bash
npm run start:prod
```

Inspect the available scripts:

```bash
npm run
```

Common scripts include:

| Command | Purpose |
|---|---|
| `npm run start` | Start the application |
| `npm run start:dev` | Start with watch mode |
| `npm run start:debug` | Start with debugging |
| `npm run build` | Compile the application |
| `npm run start:prod` | Run the compiled application |
| `npm run test` | Execute unit tests |
| `npm run test:e2e` | Execute end-to-end tests |
| `npm run lint` | Run linting |

# 🗁 Production Configuration Practices

Before deploying a NestJS API, review the following areas.

### 🖆 Environment Validation

Validate required environment variables during startup. Missing configuration should cause a clear startup failure instead of allowing the application to run with invalid settings.

### 🖆 Database Integration

Replace temporary in-memory storage with a persistent database.

Common options include:

* PostgreSQL with TypeORM or Prisma.
* MySQL with TypeORM or Prisma.
* MongoDB with Mongoose.
* SQLite for lightweight applications.

Keep database access inside dedicated providers or repository abstractions rather than embedding database queries directly in controllers.

### 🖆 Authentication and Authorization

Use authentication guards to protect private endpoints.

Separate authentication from authorization:

* Authentication determines who the caller is.
* Authorization determines what the caller is allowed to do.

Do not treat a valid JWT as automatic permission to access every resource.

### 🖆 Security

Consider implementing:

* Password hashing with a suitable password-hashing algorithm.
* Request validation and input constraints.
* Rate limiting.
* Secure HTTP headers using Helmet.
* Restricted CORS policies.
* Authentication and authorization guards.
* Safe exception responses.
* Dependency vulnerability checks.
* Secret management outside source control.

### 🖆 Logging and Monitoring

Use structured logging and monitor:

* HTTP request failures.
* Application startup and shutdown.
* Database connectivity.
* Response latency.
* Resource utilization.
* Unexpected exceptions.

Avoid logging passwords, access tokens, API keys, or other sensitive information.

# 🗁 Common Problems and Solutions

### 🖆 Port Already in Use

Error:

```text
Error: listen EADDRINUSE: address already in use
```

Identify the process:

```bash
sudo lsof -i :3000
```

Terminate the process if appropriate:

```bash
kill PID
```

Alternatively, change the application port through `.env`.

### 🖆 Cannot Resolve a Dependency

Typical error:

```text
Nest can't resolve dependencies of the UsersController
```

Check that:

* The service is registered in the feature module's `providers`.
* The controller is registered in `controllers`.
* Imported modules export the providers required by other modules.
* The constructor uses the correct provider token.

### 🖆 Validation Does Not Work

Check that:

* DTO properties have `class-validator` decorators.
* A `ValidationPipe` is registered.
* The controller uses the DTO class as its request-body type.
* DTOs are actual classes rather than TypeScript interfaces.

Interfaces are removed during compilation and cannot provide the runtime metadata required by class-based validation.

### 🖆 Environment Variables Are Undefined

Check that:

* `ConfigModule.forRoot()` is registered.
* The `.env` file exists in the expected working directory.
* Environment variable names match their usage.
* The configuration mapping returns the expected property names.

### 🖆 Changes Are Not Reflected

Restart the development server and check whether the source file is included in the TypeScript compilation configuration.

If necessary, remove generated output and rebuild:

```bash
rm -rf dist
npm run build
```

# 🗁 Recommended Project Workflow

```mermaid
flowchart TD
    A[Create NestJS Project] --> B[Configure Environment]
    B --> C[Design Feature Modules]
    C --> D[Generate Controllers and Services]
    D --> E[Implement DTOs and Validation]
    E --> F[Integrate Database]
    F --> G[Implement Business Logic]
    G --> H[Add Authentication and Authorization]
    H --> I[Write Unit and E2E Tests]
    I --> J[Build Application]
    J --> K[Deploy and Monitor]
```

# 🗁 Best Practices

* Organize code by business feature rather than technical layer alone.
* Keep controllers focused on HTTP concerns.
* Put business logic in providers and services.
* Use constructor-based dependency injection.
* Validate all external input through DTOs and pipes.
* Use dedicated DTOs for create, update, and response operations.
* Keep secrets and environment-specific configuration outside source control.
* Use database transactions for operations that require atomicity.
* Write unit tests for business logic and integration tests for important API workflows.
* Use global exception handling and structured logging.
* Document public endpoints with OpenAPI.
* Avoid exposing internal entities or sensitive properties directly.
* Use explicit module exports to control provider visibility.

# 🗁 Completion Checklist

* [ ] NestJS CLI installed.
* [ ] NestJS project created.
* [ ] Development server running.
* [ ] Application modules understood.
* [ ] Users feature module generated.
* [ ] Controller and service implemented.
* [ ] DTOs and validation configured.
* [ ] Environment configuration registered.
* [ ] Global API prefix configured.
* [ ] Swagger documentation enabled.
* [ ] CORS configured for trusted origins.
* [ ] Health endpoint implemented.
* [ ] API endpoints tested.
* [ ] Unit tests executed.
* [ ] Production build generated.
* [ ] Production configuration reviewed.

# 🗁 Official Documentation

* [NestJS Documentation](https://docs.nestjs.com/)
* [NestJS CLI](https://docs.nestjs.com/cli/overview)
* [Modules](https://docs.nestjs.com/modules)
* [Controllers](https://docs.nestjs.com/controllers)
* [Providers](https://docs.nestjs.com/providers)
* [Dependency Injection](https://docs.nestjs.com/fundamentals/custom-providers)
* [Validation](https://docs.nestjs.com/techniques/validation)
* [Configuration](https://docs.nestjs.com/techniques/configuration)
* [Testing](https://docs.nestjs.com/fundamentals/testing)
* [OpenAPI](https://docs.nestjs.com/openapi/introduction)
