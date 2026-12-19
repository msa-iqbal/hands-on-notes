# NestJS Project Structure

A well-organized project structure is essential for building maintainable, scalable, and testable NestJS applications.

NestJS provides a default project structure through its CLI. This structure separates the application entry point, modules, controllers, providers, configuration, and tests.

As an application grows, you can organize its code around features or business domains rather than placing every file into a single directory.

Understanding the default structure helps you:

* Understand how a NestJS application starts.
* Identify the responsibility of each generated file.
* Organize controllers, services, and modules.
* Keep business logic separated from HTTP concerns.
* Build scalable feature-based architectures.
* Maintain clear boundaries between application components.

# 🗁 Default Project Structure

A newly generated NestJS application typically has a structure similar to this:

```text
my-nest-app/
│
├── src/
│   ├── app.controller.ts
│   ├── app.controller.spec.ts
│   ├── app.module.ts
│   ├── app.service.ts
│   └── main.ts
│
├── test/
│   ├── app.e2e-spec.ts
│   └── jest-e2e.json
│
├── dist/
│
├── node_modules/
│
├── .gitignore
├── .prettierrc
├── eslint.config.mjs
├── nest-cli.json
├── package.json
├── package-lock.json
├── README.md
├── tsconfig.build.json
└── tsconfig.json
```

The exact files may vary depending on the NestJS version, CLI options, package manager, and project configuration.

# 🗁 Root Directory

The root directory contains the project configuration, dependency definitions, source code, tests, and generated build output.

| Directory / File | Responsibility |
| --- | --- |
| `src/` | Application source code |
| `test/` | End-to-end tests and test configuration |
| `dist/` | Compiled JavaScript output |
| `node_modules/` | Installed dependencies |
| `.gitignore` | Files and directories excluded from Git |
| `.prettierrc` | Prettier formatting configuration |
| `eslint.config.mjs` | ESLint configuration |
| `nest-cli.json` | NestJS CLI configuration |
| `package.json` | Project metadata, dependencies, and scripts |
| `package-lock.json` | Locked dependency versions for npm |
| `tsconfig.json` | TypeScript compiler configuration |
| `tsconfig.build.json` | TypeScript configuration for production builds |

You normally commit source code, configuration, and the lockfile, but not generated output or installed dependencies.

# 🗁 The `src/` Directory

The `src/` directory contains the actual application source code.

NestJS CLI generates several files inside this directory:

```text
src/
├── app.controller.ts
├── app.controller.spec.ts
├── app.module.ts
├── app.service.ts
└── main.ts
```

Each file has a specific responsibility.

# 🗁 The `main.ts` File

The `main.ts` file is the application's entry point.

It bootstraps the NestJS application and starts the HTTP server.

Example:

```typescript
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  await app.listen(process.env.PORT ?? 3000);
}

bootstrap();
```

**Understanding the code:**

* `NestFactory` creates a NestJS application instance.
* `NestFactory.create(AppModule)` initializes the application using the root module.
* `app.listen()` starts the HTTP server.
* `process.env.PORT` reads the port from an environment variable.
* `3000` is used when no port is configured.

You can also configure application-wide behavior in this file.

**Global API prefix:**

```typescript
app.setGlobalPrefix('api');
```

Your routes will now be prefixed with `/api`.

For example:

```text
GET /api/users
GET /api/products
POST /api/auth/login
```

**Global validation pipe:**

```typescript
import { ValidationPipe } from '@nestjs/common';

app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

This configures validation and transformation for incoming request data.

* `whitelist`: Removes properties that do not have validation decorators.
* `forbidNonWhitelisted`: Rejects requests containing unexpected properties instead of silently removing them.
* `transform`: Transforms incoming payloads into their expected DTO types where supported.

**Enable CORS:**

```typescript
app.enableCors({
  origin: ['http://localhost:5173'],
  credentials: true,
});
```

This allows the configured frontend origin to make cross-origin requests.

**Enable graceful shutdown hooks:**

```typescript
app.enableShutdownHooks();
```

This enables NestJS application lifecycle handling for supported shutdown signals.

A more configured bootstrap file might look like this:

```typescript
import { ValidationPipe } from '@nestjs/common';
import { NestFactory } from '@nestjs/core';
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

  app.enableCors({
    origin: ['http://localhost:5173'],
    credentials: true,
  });

  app.enableShutdownHooks();

  const port = Number(process.env.PORT) || 3000;

  await app.listen(port);
}

bootstrap();
```

Keep `main.ts` focused on application initialization and global configuration. Avoid placing business logic inside it.

# 🗁 The `app.module.ts` File

The `app.module.ts` file defines the root application module.

It acts as the composition root of the NestJS application, connecting the modules, controllers, and providers that make up the application.

Example:

```typescript
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

The `@Module()` decorator accepts several important properties.

| Property | Responsibility |
| --- | --- |
| `imports` | Imports other modules |
| `controllers` | Registers controllers |
| `providers` | Registers providers |
| `exports` | Makes providers available to importing modules |

As the application grows, the root module usually imports feature modules rather than directly registering every controller and service.

Example:

```typescript
import { Module } from '@nestjs/common';
import { UsersModule } from './users/users.module';
import { ProductsModule } from './products/products.module';

@Module({
  imports: [UsersModule, ProductsModule],
})
export class AppModule {}
```

The root module now composes the application's main features.

# 🗁 The `app.controller.ts` File

The `app.controller.ts` file contains the default application controller.

A controller handles incoming HTTP requests and defines route handlers.

Example:

```typescript
import { Controller, Get } from '@nestjs/common';
import { AppService } from './app.service';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  getHello(): string {
    return this.appService.getHello();
  }
}
```

**Understanding the code:**

* `@Controller()` declares a controller.
* `@Get()` handles HTTP GET requests.
* The constructor receives `AppService` through dependency injection.
* `getHello()` delegates the operation to the service.

The controller should primarily handle HTTP-related responsibilities, not complex business logic.

# 🗁 The `app.service.ts` File

The `app.service.ts` file contains the default application service.

Services are providers that typically contain business logic or application operations.

Example:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class AppService {
  getHello(): string {
    return 'Hello World!';
  }
}
```

The `@Injectable()` decorator makes the class available for NestJS dependency injection.

The controller can inject this service and delegate work to it.

In a real application, you will usually replace or remove these sample files as feature modules are introduced.

# 🗁 The `test/` Directory

The `test/` directory contains end-to-end test files and related configuration.

Typical structure:

```text
test/
├── app.e2e-spec.ts
└── jest-e2e.json
```

An end-to-end test verifies application behavior through its external interface, commonly by making HTTP requests.

Example:

```typescript
import { Test } from '@nestjs/testing';
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from './../src/app.module';

describe('AppController (e2e)', () => {
  let app: INestApplication;

  beforeEach(async () => {
    const moduleFixture = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();

    await app.init();
  });

  afterEach(async () => {
    await app.close();
  });

  it('GET /', () => {
    return request(app.getHttpServer())
      .get('/')
      .expect(200)
      .expect('Hello World!');
  });
});
```

The exact generated test setup can differ between NestJS versions and project templates.

Unit test files are commonly placed alongside the source files they test.

For example:

```text
users/
├── users.service.ts
└── users.service.spec.ts
```

This keeps tests close to the implementation they verify.

# 🗁 The `dist/` Directory

The `dist/` directory contains compiled application output.

NestJS projects commonly use TypeScript as their source language. The TypeScript compiler converts TypeScript files into JavaScript files during the build process.

For example:

```bash
npm run build
```

The resulting output may look like this:

```text
dist/
├── app.controller.js
├── app.module.js
├── app.service.js
└── main.js
```

The production application can run the compiled entry point:

```bash
node dist/main.js
```

The `dist/` directory is generated output. It is generally excluded from version control.

# 🗁 The `node_modules/` Directory

The `node_modules/` directory contains installed project dependencies.

For example:

```text
node_modules/
├── @nestjs/
├── typescript/
├── rxjs/
└── ...
```

Dependencies are installed using the package manager:

```bash
npm install
```

This directory can become large, so it should not normally be committed to Git.

The dependency definitions belong in `package.json`, while the lockfile records the resolved dependency tree.

# 🗁 Project Configuration Files

Several files control how the project is built, formatted, linted, and managed.

**`package.json`**

Defines project metadata, dependencies, development dependencies, and scripts.

Example:

```json
{
  "name": "my-nest-app",
  "version": "1.0.0",
  "scripts": {
    "build": "nest build",
    "start": "nest start",
    "start:dev": "nest start --watch",
    "start:debug": "nest start --debug --watch",
    "start:prod": "node dist/main",
    "test": "jest",
    "test:e2e": "jest --config ./test/jest-e2e.json"
  }
}
```

Actual scripts can vary depending on the generated template.

**`nest-cli.json`**

Configures the NestJS CLI.

Example:

```json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src",
  "compilerOptions": {
    "deleteOutDir": true
  }
}
```

Important properties include:

* `sourceRoot`: Identifies the source directory.
* `compilerOptions`: Controls CLI build behavior.
* `collection`: Identifies the schematics collection.

**`tsconfig.json`**

Defines TypeScript compiler settings.

Example:

```json
{
  "compilerOptions": {
    "module": "nodenext",
    "moduleResolution": "nodenext",
    "target": "ES2023",
    "declaration": true,
    "sourceMap": true,
    "outDir": "./dist",
    "strictNullChecks": true,
    "noImplicitAny": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "skipLibCheck": true
  }
}
```

The exact settings depend on the project template and TypeScript version. Preserve the settings generated by your chosen NestJS setup unless you understand the implications of changing them.

**`tsconfig.build.json`**

Provides compiler settings specifically for production builds.

It commonly extends the main TypeScript configuration and excludes test files.

Example:

```json
{
  "extends": "./tsconfig.json",
  "exclude": [
    "node_modules",
    "test",
    "dist",
    "**/*.spec.ts"
  ]
}
```

**`.gitignore`**

Defines files and directories Git should ignore.

Common entries include:

```gitignore
node_modules/
dist/
coverage/
.env
.env.*
!.env.example
```

Never commit actual environment secrets.

**ESLint and Prettier configuration**

ESLint helps identify potential code problems and enforce coding rules.

Prettier automatically formats code according to consistent formatting rules.

Keeping these tools configured consistently helps maintain code quality across a team.

# 🗁 Organizing a Scalable NestJS Application

The default project structure is intentionally small. It is useful for learning, but a production application needs a more organized structure.

A common approach is feature-first organization.

Instead of grouping all controllers, services, and modules into separate global directories, group related files by business feature.

For example, a user management feature can contain its own module, controller, service, DTOs, and tests.

A scalable project structure might look like this:

```text
src/
│
├── main.ts
├── app.module.ts
│
├── common/
│   ├── decorators/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   ├── pipes/
│   └── interfaces/
│
├── config/
│   ├── configuration.ts
│   └── validation.ts
│
├── database/
│   ├── database.module.ts
│   ├── database.service.ts
│   └── migrations/
│
├── infrastructure/
│   ├── cache/
│   ├── mail/
│   ├── storage/
│   └── messaging/
│
├── health/
│   ├── health.module.ts
│   ├── health.controller.ts
│   └── health.service.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   ├── dto/
│   │   ├── create-user.dto.ts
│   │   └── update-user.dto.ts
│   ├── entities/
│   │   └── user.entity.ts
│   └── users.service.spec.ts
│
└── products/
    ├── products.module.ts
    ├── products.controller.ts
    ├── products.service.ts
    ├── dto/
    │   ├── create-product.dto.ts
    │   └── update-product.dto.ts
    ├── entities/
    │   └── product.entity.ts
    └── products.service.spec.ts
```

This is an example, not a mandatory NestJS convention. Add directories when they provide meaningful organization.

# 🗁 Feature Modules

A feature module groups the components responsible for a particular application capability.

For example, the users feature can contain:

```text
users/
├── users.module.ts
├── users.controller.ts
├── users.service.ts
├── dto/
├── entities/
└── users.service.spec.ts
```

The module registers its controller and service.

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

The root application module imports it:

```typescript
import { Module } from '@nestjs/common';
import { UsersModule } from './users/users.module';

@Module({
  imports: [UsersModule],
})
export class AppModule {}
```

Feature modules help establish clear ownership and boundaries.

For example:

* `UsersModule` handles user-related operations.
* `ProductsModule` handles product-related operations.
* `OrdersModule` handles order-related operations.
* `AuthModule` handles authentication-related operations.

Each module should expose only the functionality other modules need.

# 🗁 Understanding the Responsibility of Common Files

A typical feature module may contain several types of files.

**Controller**

Handles incoming requests and returns responses.

```typescript
import { Body, Controller, Get, Post } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }
}
```

**Service**

Contains application operations and business logic.

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  private readonly users = [];

  findAll() {
    return this.users;
  }

  create(data: { name: string; email: string }) {
    const user = {
      id: Date.now(),
      ...data,
    };

    this.users.push(user);

    return user;
  }
}
```

This is a simplified in-memory example. A real application would normally use a database-backed repository or persistence service.

**DTO**

A Data Transfer Object describes the structure of data transferred into or out of an application operation.

Example:

```typescript
import { IsEmail, IsNotEmpty, IsString } from 'class-validator';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  name: string;

  @IsEmail()
  email: string;
}
```

DTOs are particularly useful for validating incoming request data.

**Entity**

An entity commonly represents a domain object or a persistence model.

Example:

```typescript
export class User {
  id: number;
  name: string;
  email: string;
}
```

In ORM-based applications, an entity may also contain ORM-specific metadata and decorators.

An entity and a DTO serve different purposes:

| DTO | Entity |
| --- | --- |
| Defines transferred data | Represents a domain or persistence object |
| Used at application boundaries | Used in domain or database operations |
| Often contains validation rules | May contain persistence metadata |
| Describes input or output contracts | Describes application data structures |

Avoid exposing database entities directly as public API responses when doing so would reveal internal fields or create an unstable API contract.

**Repository**

A repository abstracts data access operations.

Example:

```typescript
export interface UsersRepository {
  findAll(): Promise<User[]>;
  findById(id: number): Promise<User | null>;
  create(data: CreateUserDto): Promise<User>;
}
```

This interface is illustrative. The actual implementation could use an ORM, query builder, or database driver.

A repository is not required for every NestJS application. Use one when it provides a useful persistence boundary or architectural benefit.

# 🗁 The `common/` Directory

The `common/` directory typically contains reusable components shared across multiple features.

Examples include:

* Custom decorators.
* Global or reusable guards.
* Exception filters.
* Interceptors.
* Pipes.
* Shared interfaces.
* Reusable utility functions.

For example:

```text
common/
├── decorators/
│   └── current-user.decorator.ts
├── guards/
│   └── roles.guard.ts
├── filters/
│   └── http-exception.filter.ts
├── interceptors/
│   └── logging.interceptor.ts
└── pipes/
    └── parse-id.pipe.ts
```

Do not put every component into `common/`.

A component should belong to a feature when its responsibility is specific to that feature.

For example:

* A reusable pagination utility may belong in `common/`.
* A user-specific password policy belongs in the user or authentication domain.
* A product-specific pricing rule belongs in the products feature.

The distinction helps prevent the common directory from becoming an unstructured collection of unrelated code.

# 🗁 Configuration and Infrastructure Directories

As the application grows, it may need dedicated directories for cross-cutting technical concerns.

**`config/`**

Contains configuration definitions, environment variable validation, and configuration factories.

**`database/`**

Contains database connection configuration, database modules, migration-related files, and shared database infrastructure.

**`infrastructure/`**

Contains integrations with external technical systems, such as:

* Email providers.
* Object storage.
* Redis.
* Message brokers.
* External APIs.

These directories should represent real architectural boundaries, not merely provide additional places to put files.

# 🗁 Feature-First vs Layer-First Organization

There are two common ways to organize application code.

**Layer-first organization:**

```text
src/
├── controllers/
├── services/
├── repositories/
├── entities/
└── dto/
```

This groups files by technical responsibility.

As the application grows, individual features become scattered across many directories.

For example, finding everything related to users may require navigating multiple folders.

**Feature-first organization:**

```text
src/
├── users/
│   ├── users.controller.ts
│   ├── users.service.ts
│   ├── users.module.ts
│   └── dto/
│
├── products/
│   ├── products.controller.ts
│   ├── products.service.ts
│   ├── products.module.ts
│   └── dto/
│
└── orders/
    ├── orders.controller.ts
    ├── orders.service.ts
    ├── orders.module.ts
    └── dto/
```

This groups related code by application capability.

| Feature-first | Layer-first |
| --- | --- |
| Organizes by business feature | Organizes by technical layer |
| Keeps related files together | Spreads feature files across directories |
| Supports modular boundaries | Can be simple for small applications |
| Works well as features grow | Can become difficult to navigate at scale |

For most growing NestJS applications, feature-first organization is a strong default.

# 🗁 Naming Conventions

Consistent naming makes the project easier to understand.

Common NestJS file naming patterns include:

| File Type | Example |
| --- | --- |
| Module | `users.module.ts` |
| Controller | `users.controller.ts` |
| Service | `users.service.ts` |
| DTO | `create-user.dto.ts` |
| Entity | `user.entity.ts` |
| Repository | `users.repository.ts` |
| Guard | `roles.guard.ts` |
| Interceptor | `logging.interceptor.ts` |
| Pipe | `parse-id.pipe.ts` |
| Filter | `http-exception.filter.ts` |
| Unit test | `users.service.spec.ts` |
| E2E test | `users.e2e-spec.ts` |

Class names typically use PascalCase:

```typescript
export class UsersModule {}
export class UsersController {}
export class UsersService {}
export class CreateUserDto {}
```

Variables and methods typically use camelCase:

```typescript
const userName = 'Alex';

function findUserById(id: number) {
  // ...
}
```

Use consistent naming throughout the project.

# 🗁 Barrel Files and Index Exports

A barrel file is commonly named `index.ts` and re-exports multiple modules or classes.

Example:

```typescript
export * from './users.service';
export * from './users.controller';
export * from './users.module';
```

Other files can import from the directory:

```typescript
import { UsersService } from './users';
```

Barrel files can simplify imports, but they should be used carefully.

Potential problems include:

* Circular dependencies.
* Less obvious dependency relationships.
* Unexpected module initialization behavior.
* Complicated debugging.

For NestJS modules and providers, direct imports are often easier to trace.

Do not introduce barrel files everywhere simply to shorten import paths.

# 🗁 Understanding the Request Execution Flow

A typical HTTP request passes through several application components.

A simplified execution flow looks like this:

```text
Incoming HTTP Request
        │
        ▼
   Middleware
        │
        ▼
      Guards
        │
        ▼
      Interceptors
        │
        ▼
       Pipes
        │
        ▼
    Controller
        │
        ▼
      Service
        │
        ▼
    Repository
        │
        ▼
     Database
        │
        ▼
   HTTP Response
```

This is a conceptual representation of the request lifecycle, not a complete description of every internal execution detail.

In particular:

* Middleware runs before route handlers and can perform request-level processing.
* Guards determine whether a request can proceed.
* Interceptors can execute logic before and after the handler.
* Pipes transform and validate handler arguments.
* Controllers handle the HTTP interface.
* Services perform application operations.
* Repositories or data-access components communicate with persistence systems.

NestJS also provides exception filters for handling errors and shaping HTTP error responses.

Understanding these responsibilities helps you decide where each piece of code belongs.

# 🗁 Organizing Tests

Tests should follow the organization of the code they verify.

For example:

```text
users/
├── users.module.ts
├── users.controller.ts
├── users.controller.spec.ts
├── users.service.ts
├── users.service.spec.ts
└── dto/
    └── create-user.dto.ts
```

Common test types include:

* Unit tests for individual services, controllers, and other classes.
* Integration tests for interactions between application components.
* End-to-end tests for complete application behavior through HTTP or another external interface.

Keeping tests near their related implementation makes them easier to locate and maintain.

# 🗁 Monorepo and Workspace Structure

A standard NestJS CLI project usually starts as a single application.

However, NestJS also supports monorepo-style workspaces for organizing multiple applications and shared libraries.

A simplified example:

```text
workspace/
│
├── apps/
│   ├── api/
│   │   └── src/
│   └── worker/
│       └── src/
│
├── libs/
│   ├── shared/
│   │   └── src/
│   └── database/
│       └── src/
│
├── nest-cli.json
├── package.json
└── tsconfig.json
```

This approach can be useful when multiple applications share code or belong to the same system.

For example:

* `api` handles HTTP requests.
* `worker` processes background jobs.
* `shared` contains reusable application components.
* `database` provides shared database infrastructure.

A monorepo introduces additional build and dependency-management considerations. Use it when multiple applications or shared libraries justify the complexity.

# 🗁 Best Practices

Follow these practices when organizing a NestJS project:

* Use feature-first organization for growing applications.
* Keep `main.ts` focused on application bootstrap.
* Keep the root module focused on composing application modules.
* Keep controllers focused on HTTP request handling.
* Put business logic in appropriate services or domain components.
* Use DTOs to define and validate incoming data contracts.
* Keep persistence concerns separate when the application benefits from that boundary.
* Use modules to establish clear feature boundaries.
* Export only the providers other modules need.
* Place reusable cross-cutting components in `common/`.
* Keep feature-specific logic inside its feature directory.
* Keep tests close to the implementation they cover.
* Avoid excessively deep directory structures.
* Avoid creating abstractions before they solve a real problem.
* Keep environment-specific configuration outside hardcoded source values.
* Exclude generated output and installed dependencies from Git.

# 🗁 Common Mistakes

**Putting all application files in one directory**

This makes a growing application difficult to navigate.

**Creating a giant shared directory**

Putting unrelated business logic into `common/` weakens feature boundaries.

**Writing business logic inside controllers**

Controllers should delegate application operations instead of becoming large collections of business rules.

**Putting everything inside services**

Services should have clear responsibilities. Large services often indicate that responsibilities need to be separated.

**Importing providers without module boundaries**

Use NestJS modules to organize dependencies and explicitly export providers that other modules need.

**Exposing database entities directly**

This can couple public API responses to internal persistence structures.

**Overengineering the folder structure**

Do not create unnecessary directories, interfaces, repositories, or abstractions when a simpler design is sufficient.

**Committing generated files and secrets**

Avoid committing `node_modules/`, build output, and real environment files containing secrets.

# 🗁 Practical Example: Creating a Users Feature

Start by generating a feature module:

```bash
nest generate module users
```

Generate a controller:

```bash
nest generate controller users
```

Generate a service:

```bash
nest generate service users
```

The resulting structure will resemble:

```text
src/
├── app.module.ts
├── main.ts
│
└── users/
    ├── users.module.ts
    ├── users.controller.ts
    ├── users.controller.spec.ts
    ├── users.service.ts
    └── users.service.spec.ts
```

Generate a DTO directory and file:

```text
src/
└── users/
    └── dto/
        └── create-user.dto.ts
```

The users feature now has a clear location for its module, controller, service, tests, and data contracts.

As the feature grows, you can introduce entities, repositories, additional DTOs, and other components without reorganizing the entire application.

# 🗁 Key Takeaways

* `src/` contains the NestJS application source code.
* `main.ts` bootstraps the application and configures global behavior.
* `app.module.ts` acts as the root composition module.
* Controllers handle incoming requests and route definitions.
* Services contain application operations and business logic.
* DTOs define data transfer contracts.
* Entities represent domain or persistence data.
* Repositories provide an optional abstraction around data access.
* Feature modules group related application components.
* `common/` contains reusable cross-cutting components.
* `dist/` contains compiled output.
* `test/` contains end-to-end testing resources.
* Feature-first organization is a useful default for scalable applications.
* A good project structure should make responsibilities and dependencies easy to understand.

# 🗁 Practice Exercises

* Create a new NestJS application using the CLI.
* Inspect every file generated inside `src/`.
* Explain the responsibility of `main.ts` and `app.module.ts`.
* Identify the generated controller and service.
* Create a `users` feature using the NestJS CLI.
* Create a `products` feature.
* Add a DTO for creating a user.
* Organize both features using feature-first directories.
* Create a reusable component inside `common/`.
* Write a unit test for `UsersService`.
* Identify which files should be excluded from Git.
* Draw the request execution flow from middleware to the database and back to the HTTP response.

The objective is to understand not only where files belong, but also why each component exists and how the components work together.
