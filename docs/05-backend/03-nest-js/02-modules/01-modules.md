# NestJS Modules

Modules are one of the fundamental building blocks of NestJS applications.

A module organizes related components into a logical unit. It groups controllers, providers, and other modules so that application responsibilities remain clearly separated.

NestJS uses modules to build an application dependency graph. This graph determines how components are organized and how dependencies become available to other parts of the application.

For example, an e-commerce application might contain:

* `UsersModule` for user management.
* `AuthModule` for authentication.
* `ProductsModule` for product management.
* `OrdersModule` for order processing.
* `PaymentsModule` for payment operations.
* `DatabaseModule` for database infrastructure.

Each module encapsulates a particular responsibility and exposes only the functionality other modules need.

Understanding modules is essential because controllers, providers, dependency injection, and most NestJS application architecture depend on them.

# 🗁 What Is a Module?

A module is a class decorated with the `@Module()` decorator.

Example:

```typescript
import { Module } from '@nestjs/common';

@Module({})
export class AppModule {}
```

The `@Module()` decorator provides metadata that NestJS uses to organize application components.

A module can register:

* Controllers.
* Providers.
* Imported modules.
* Exported providers.

The basic module structure looks like this:

```typescript
import { Module } from '@nestjs/common';

@Module({
  imports: [],
  controllers: [],
  providers: [],
  exports: [],
})
export class UsersModule {}
```

# 🗁 Understanding Module Metadata

The `@Module()` decorator accepts four primary properties.

| Property | Responsibility |
| --- | --- |
| `imports` | Makes exported providers from other modules available |
| `controllers` | Registers controllers belonging to the module |
| `providers` | Registers providers managed by the module |
| `exports` | Makes selected providers available to importing modules |

These properties establish the relationships between modules.

# 🗁 The `imports` Property

The `imports` property specifies other modules whose exported providers are needed by the current module.

Example:

```typescript
import { Module } from '@nestjs/common';
import { DatabaseModule } from '../database/database.module';

@Module({
  imports: [DatabaseModule],
})
export class UsersModule {}
```

Here, `UsersModule` imports `DatabaseModule`.

If `DatabaseModule` exports a database service, the users feature can inject that service into its providers.

Importing a module does not automatically expose every provider declared inside it. The provider must be exported by the imported module.

# 🗁 The `controllers` Property

The `controllers` property registers controllers responsible for handling incoming requests.

Example:

```typescript
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';

@Module({
  controllers: [UsersController],
})
export class UsersModule {}
```

NestJS now recognizes `UsersController` as part of `UsersModule`.

Controllers registered in a module are managed by the NestJS application.

# 🗁 The `providers` Property

The `providers` property registers injectable classes and other provider definitions.

Example:

```typescript
import { Module } from '@nestjs/common';
import { UsersService } from './users.service';

@Module({
  providers: [UsersService],
})
export class UsersModule {}
```

Now `UsersService` can be injected into controllers and other providers within the module.

Example controller:

```typescript
import { Controller, Get } from '@nestjs/common';
import { UsersService } from './users.service';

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

The service must be registered as a provider in the module or made available through an imported module.

# 🗁 The `exports` Property

The `exports` property determines which providers other modules can use.

Example:

```typescript
import { Module } from '@nestjs/common';
import { UsersService } from './users.service';

@Module({
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

Now another module can import `UsersModule` and inject `UsersService`.

Example:

```typescript
import { Module } from '@nestjs/common';
import { UsersModule } from '../users/users.module';
import { AuthService } from './auth.service';

@Module({
  imports: [UsersModule],
  providers: [AuthService],
})
export class AuthModule {}
```

The `AuthService` can now inject `UsersService` because `UsersModule` exports it.

Example:

```typescript
import { Injectable } from '@nestjs/common';
import { UsersService } from '../users/users.service';

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
  ) {}

  async validateUser(email: string) {
    return this.usersService.findByEmail(email);
  }
}
```

Exporting a provider makes it available through the module boundary. It does not mean that the provider becomes globally available.

# 🗁 Creating a Module with NestJS CLI

NestJS CLI provides a command for generating modules.

```bash
nest generate module users
```

Short form:

```bash
nest g module users
```

The command generates a module file and automatically updates the root module when appropriate.

Typical structure:

```text
src/
├── app.module.ts
│
└── users/
    └── users.module.ts
```

Generated `users.module.ts`:

```typescript
import { Module } from '@nestjs/common';

@Module({})
export class UsersModule {}
```

The CLI can also generate modules inside nested directories.

Example:

```bash
nest g module admin/users
```

This creates the module inside the `admin/users` directory.

# 🗁 Building a Feature Module

Consider an application that manages users.

A users feature typically needs:

* A module to organize the feature.
* A controller to handle HTTP requests.
* A service to implement application operations.

The structure:

```text
src/
├── app.module.ts
│
└── users/
    ├── users.module.ts
    ├── users.controller.ts
    └── users.service.ts
```

Generate the feature components:

```bash
nest g module users
nest g controller users
nest g service users
```

The generated module:

```typescript
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}
```

The root module:

```typescript
import { Module } from '@nestjs/common';
import { UsersModule } from './users/users.module';

@Module({
  imports: [UsersModule],
})
export class AppModule {}
```

The `AppModule` imports `UsersModule`, making the users feature part of the application.

# 🗁 Root Module

Every standard NestJS application has a root module.

It is commonly named `AppModule`.

The root module is the starting point of the application module graph.

Example:

```typescript
import { Module } from '@nestjs/common';
import { UsersModule } from './users/users.module';
import { ProductsModule } from './products/products.module';
import { AuthModule } from './auth/auth.module';

@Module({
  imports: [
    UsersModule,
    ProductsModule,
    AuthModule,
  ],
})
export class AppModule {}
```

The root module brings together the application's feature modules.

A simplified module graph:

```text
                  AppModule
                      |
          ┌───────────┼───────────┐
          |           |           |
      UsersModule ProductsModule AuthModule
          |           |           |
       Users       Products      Auth
      Controller  Controller   Controller
      Service     Service      Service
```

As the application grows, the root module should remain focused on application composition rather than containing every controller and provider directly.

# 🗁 Module Encapsulation

NestJS modules provide encapsulation.

By default, providers declared in a module are private to that module's dependency injection context.

Other modules cannot directly inject them unless they are exported.

Consider:

```typescript
import { Module } from '@nestjs/common';
import { UsersService } from './users.service';

@Module({
  providers: [UsersService],
})
export class UsersModule {}
```

Although `UsersService` is registered, it is not exported.

Another module cannot normally inject it just by importing `UsersModule`.

To expose it:

```typescript
@Module({
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

Now importing modules can use the exported provider.

This encourages explicit dependency boundaries.

# 🗁 Shared Providers Between Modules

Sometimes multiple features need the same provider.

For example, several modules may need a database service.

A common solution is to create a dedicated database module.

Project structure:

```text
src/
├── app.module.ts
│
├── database/
│   ├── database.module.ts
│   └── database.service.ts
│
├── users/
│   └── users.module.ts
│
└── products/
    └── products.module.ts
```

Create the database service:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class DatabaseService {
  connect() {
    return 'Database connected';
  }
}
```

Create the database module:

```typescript
import { Module } from '@nestjs/common';
import { DatabaseService } from './database.service';

@Module({
  providers: [DatabaseService],
  exports: [DatabaseService],
})
export class DatabaseModule {}
```

Import it into the users module:

```typescript
import { Module } from '@nestjs/common';
import { DatabaseModule } from '../database/database.module';
import { UsersService } from './users.service';

@Module({
  imports: [DatabaseModule],
  providers: [UsersService],
})
export class UsersModule {}
```

Import it into the products module:

```typescript
import { Module } from '@nestjs/common';
import { DatabaseModule } from '../database/database.module';
import { ProductsService } from './products.service';

@Module({
  imports: [DatabaseModule],
  providers: [ProductsService],
})
export class ProductsModule {}
```

Both features can now use the exported database service.

# 🗁 Module Dependency Graph

NestJS builds a graph of modules and their relationships.

For example:

```text
                  AppModule
                      |
          ┌───────────┼───────────┐
          |           |           |
      UsersModule ProductsModule AuthModule
          |           |           |
          └──────┐    |    ┌──────┘
                 |    |    |
              DatabaseModule
```

A module can import multiple modules, and multiple modules can import the same shared module.

This graph determines how NestJS resolves dependencies.

Understanding this graph is useful when debugging errors such as:

```text
Nest can't resolve dependencies of ...
```

Such errors can indicate:

* A provider was not registered.
* A required module was not imported.
* A provider was not exported.
* A circular dependency exists.
* A provider token does not match the injection token.

# 🗁 Feature Module Boundaries

A good feature module should have a clear responsibility.

For example:

```text
src/
├── users/
├── products/
├── orders/
├── payments/
└── notifications/
```

Each module owns the functionality associated with its domain.

A useful design principle is to avoid tightly coupling features to each other's internal implementation.

For example, `OrdersModule` may need user information. It should depend on an explicitly exported user-related provider or a well-defined application interface rather than reaching into private implementation details.

Feature boundaries make it easier to:

* Maintain individual features.
* Test components independently.
* Replace implementations.
* Understand dependencies.
* Scale development across teams.

# 🗁 Organizing Nested Modules

A large feature may need internal modules to separate its responsibilities.

For example, an authentication feature could be organized as:

```text
auth/
├── auth.module.ts
├── controllers/
│   ├── auth.controller.ts
│   └── sessions.controller.ts
│
├── services/
│   ├── auth.service.ts
│   └── token.service.ts
│
├── strategies/
│   └── jwt.strategy.ts
│
└── guards/
    └── jwt-auth.guard.ts
```

You may also create separate NestJS modules when the subdomains have independent dependencies and responsibilities.

Avoid creating modules for every small folder or class. A module should represent a meaningful application boundary.

# 🗁 Global Modules

NestJS supports global modules through the `@Global()` decorator.

A global module makes its exported providers available across the application without requiring every consuming module to import that module explicitly.

Example:

```typescript
import { Global, Module } from '@nestjs/common';
import { LoggerService } from './logger.service';

@Global()
@Module({
  providers: [LoggerService],
  exports: [LoggerService],
})
export class LoggerModule {}
```

Register the global module once, commonly in the root module:

```typescript
import { Module } from '@nestjs/common';
import { LoggerModule } from './logger/logger.module';

@Module({
  imports: [LoggerModule],
})
export class AppModule {}
```

Other modules can now inject `LoggerService` without importing `LoggerModule`.

Global modules can be useful for truly application-wide infrastructure.

However, excessive use of global modules makes dependencies less explicit and can make an application harder to understand.

Prefer ordinary module imports when practical.

Global modules are covered in detail in the dedicated global modules document.

# 🗁 Circular Module Dependencies

A circular dependency occurs when two modules depend on each other.

For example:

```text
UsersModule
    |
    ▼
 AuthModule
    |
    ▼
UsersModule
```

This can cause dependency resolution problems.

NestJS provides `forwardRef()` to handle certain circular module and provider dependencies.

Example `users.module.ts`:

```typescript
import { Module, forwardRef } from '@nestjs/common';
import { AuthModule } from '../auth/auth.module';
import { UsersService } from './users.service';

@Module({
  imports: [
    forwardRef(() => AuthModule),
  ],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

Example `auth.module.ts`:

```typescript
import { Module, forwardRef } from '@nestjs/common';
import { UsersModule } from '../users/users.module';
import { AuthService } from './auth.service';

@Module({
  imports: [
    forwardRef(() => UsersModule),
  ],
  providers: [AuthService],
})
export class AuthModule {}
```

For circular provider dependencies, `@Inject(forwardRef(() => ...))` may also be necessary in the relevant constructors.

However, `forwardRef()` should not be the first solution to every circular dependency.

Frequent circular dependencies often indicate that module responsibilities or dependency directions need to be redesigned.

Possible alternatives include:

* Extracting shared functionality into another module.
* Introducing an application-level abstraction.
* Reconsidering which module owns a responsibility.
* Using events to communicate between independent features.

# 🗁 Module Re-Exports

A module can re-export another imported module.

This is useful when building a module that provides a collection of related dependencies.

Example:

```typescript
import { Module } from '@nestjs/common';
import { DatabaseModule } from '../database/database.module';

@Module({
  imports: [DatabaseModule],
  exports: [DatabaseModule],
})
export class InfrastructureModule {}
```

Another module can import `InfrastructureModule` to access the providers exported by `DatabaseModule`.

Re-exports should be used when they represent an intentional architectural boundary rather than simply hiding every dependency behind one module.

# 🗁 Understanding Provider Scope in Modules

Providers are registered inside module contexts.

NestJS uses singleton scope by default.

This means a provider is generally instantiated once within its application context and shared with the components that inject it.

NestJS also supports request and transient scopes.

| Scope | Behavior |
| --- | --- |
| `DEFAULT` | Shared singleton instance |
| `REQUEST` | Separate instance for each request context |
| `TRANSIENT` | A new instance for each injection |

Example:

```typescript
import { Injectable, Scope } from '@nestjs/common';

@Injectable({
  scope: Scope.REQUEST,
})
export class RequestContextService {}
```

Provider scope affects how dependencies are instantiated and shared.

Request-scoped dependencies can introduce additional performance and lifecycle considerations.

Provider scopes are explored in more detail in the providers section.

# 🗁 Testing Modules

NestJS provides a testing package that allows modules to be created in isolated test environments.

Example:

```typescript
import { Test, TestingModule } from '@nestjs/testing';
import { UsersModule } from './users.module';
import { UsersService } from './users.service';

describe('UsersModule', () => {
  let module: TestingModule;

  beforeEach(async () => {
    module = await Test.createTestingModule({
      imports: [UsersModule],
    }).compile();
  });

  it('should provide UsersService', () => {
    const usersService = module.get(UsersService);

    expect(usersService).toBeDefined();
  });

  afterEach(async () => {
    await module.close();
  });
});
```

The testing module can resolve providers and dependencies just like a regular NestJS module context.

You can also override providers when testing modules that depend on databases or external services.

Testing modules is covered in the dedicated testing section.

# 🗁 Practical Example: E-Commerce Module Architecture

Consider a small e-commerce backend.

A possible structure:

```text
src/
│
├── app.module.ts
│
├── auth/
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   └── auth.service.ts
│
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   └── users.service.ts
│
├── products/
│   ├── products.module.ts
│   ├── products.controller.ts
│   └── products.service.ts
│
├── orders/
│   ├── orders.module.ts
│   ├── orders.controller.ts
│   └── orders.service.ts
│
├── payments/
│   ├── payments.module.ts
│   ├── payments.controller.ts
│   └── payments.service.ts
│
└── database/
    ├── database.module.ts
    └── database.service.ts
```

The root module:

```typescript
import { Module } from '@nestjs/common';

import { AuthModule } from './auth/auth.module';
import { UsersModule } from './users/users.module';
import { ProductsModule } from './products/products.module';
import { OrdersModule } from './orders/orders.module';
import { PaymentsModule } from './payments/payments.module';
import { DatabaseModule } from './database/database.module';

@Module({
  imports: [
    DatabaseModule,
    AuthModule,
    UsersModule,
    ProductsModule,
    OrdersModule,
    PaymentsModule,
  ],
})
export class AppModule {}
```

Each feature module owns its controllers and providers.

The database module exports the database-related providers required by other features.

This architecture provides a clear starting point for a modular backend.

As the system becomes more complex, you can introduce additional modules and more explicit application boundaries.

# 🗁 Best Practices

* Create modules around meaningful application features.
* Keep the root module focused on composing the application.
* Register controllers and providers in their owning modules.
* Export only providers that other modules actually need.
* Import modules explicitly when consuming their exported providers.
* Keep feature-specific business logic inside its feature boundary.
* Use shared modules for reusable infrastructure.
* Use global modules sparingly.
* Avoid unnecessary circular dependencies.
* Prefer clear dependency directions.
* Keep module responsibilities cohesive.
* Avoid turning every directory into a separate module.
* Test module configuration and provider registration.
* Use descriptive names that communicate module responsibilities.

# 🗁 Common Mistakes

**Registering a provider in the wrong module**

A provider should generally be registered in the module that owns its responsibility.

**Forgetting to export a provider**

Importing a module does not expose all of its providers. The required provider must be exported.

**Forgetting to import a module**

A provider exported by another module is unavailable until the consuming module imports that module, unless the provider belongs to a global module.

**Making every module global**

Excessive global modules hide dependencies and weaken module boundaries.

**Creating circular dependencies unnecessarily**

Circular dependencies make the architecture harder to understand and maintain.

**Putting every feature inside `AppModule`**

This removes the organizational benefits of feature modules.

**Creating too many tiny modules**

Modules should represent meaningful boundaries, not merely mirror every directory.

# 🗁 Key Takeaways

* A NestJS module is a class decorated with `@Module()`.
* Modules organize controllers, providers, and dependencies.
* `imports` brings exported providers from other modules into the current module's dependency context.
* `controllers` registers request-handling controllers.
* `providers` registers injectable components.
* `exports` exposes selected providers to importing modules.
* `AppModule` is the root module of a standard NestJS application.
* Feature modules organize business capabilities.
* Shared modules provide reusable infrastructure.
* Global modules make exported providers available application-wide.
* `forwardRef()` can resolve certain circular dependencies, but architectural redesign is often preferable.
* NestJS builds a module dependency graph to resolve application components.

# 🗁 Practice Exercises

* Create a NestJS application.
* Inspect the generated `AppModule`.
* Generate `UsersModule` using the CLI.
* Generate `ProductsModule` and `OrdersModule`.
* Register a controller and service in each feature module.
* Import all feature modules into `AppModule`.
* Create a `DatabaseModule`.
* Register a `DatabaseService` provider.
* Export `DatabaseService` from `DatabaseModule`.
* Import `DatabaseModule` into `UsersModule`.
* Inject `DatabaseService` into `UsersService`.
* Remove the export and observe the dependency resolution error.
* Create a global logger module and test its availability.
* Draw a module dependency graph for an e-commerce application.
* Identify and redesign an unnecessary circular module dependency.

The objective is to understand how NestJS modules establish application structure, encapsulation, and dependency boundaries.
