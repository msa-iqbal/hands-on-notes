# NestJS Global Modules

NestJS modules normally have their own dependency injection boundaries.

When one module needs a provider from another module, it generally imports the module that exports that provider.

However, some application-wide services are needed by many different modules.

Examples include:

* Logging services.
* Configuration services.
* Shared monitoring services.
* Application-wide infrastructure.
* Certain reusable utility providers.

Importing the same module into many feature modules can create repetitive module configuration.

NestJS provides global modules to make exported providers available throughout the application without requiring every consuming module to import the global module explicitly.

Understanding global modules helps you decide when application-wide dependencies should be shared and when explicit module imports are preferable.

# 🗁 What Is a Global Module?

A global module is a NestJS module decorated with the `@Global()` decorator.

Its exported providers become available across the application without requiring every consuming module to import that module.

Example:

```typescript
import { Global, Module } from '@nestjs/common';

@Global()
@Module({
  providers: [],
  exports: [],
})
export class CommonModule {}
```

The `@Global()` decorator marks the module as global.

A global module must still be registered in the application, commonly through the root module or another module in the application graph.

Global modules do not automatically register themselves merely because they have the `@Global()` decorator.

# 🗁 Creating a Global Module

Consider an application that needs a shared logging service.

Without a global module, every feature module that needs the logger must import the module that provides it.

A global module can remove that repeated import requirement.

Create a logger service:

`logger/logger.service.ts`

```typescript
import { Injectable, Logger } from '@nestjs/common';

@Injectable()
export class LoggerService {
  private readonly logger = new Logger('Application');

  log(message: string): void {
    this.logger.log(message);
  }

  warn(message: string): void {
    this.logger.warn(message);
  }

  error(message: string, trace?: string): void {
    this.logger.error(message, trace);
  }
}
```

Create the global logger module:

`logger/logger.module.ts`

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

The module contains three important elements:

* `@Global()` marks the module as global.
* `providers` registers `LoggerService`.
* `exports` makes `LoggerService` available to other modules.

# 🗁 Registering a Global Module

A global module must be registered in the application module graph.

For example, import it once in `AppModule`.

`app.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { LoggerModule } from './logger/logger.module';
import { UsersModule } from './users/users.module';
import { ProductsModule } from './products/products.module';

@Module({
  imports: [
    LoggerModule,
    UsersModule,
    ProductsModule,
  ],
})
export class AppModule {}
```

Because `LoggerModule` is global, other modules can inject its exported `LoggerService` without explicitly importing `LoggerModule`.

The module must still be part of the application graph. The global decorator does not eliminate registration.

# 🗁 Injecting a Global Provider

After registering the global module, you can inject its exported provider into other modules.

For example, the users service can inject `LoggerService`.

`users/users.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { LoggerService } from '../logger/logger.service';

@Injectable()
export class UsersService {
  constructor(
    private readonly loggerService: LoggerService,
  ) {}

  findAll() {
    this.loggerService.log('Retrieving users');

    return [];
  }
}
```

The users module does not need to import `LoggerModule`.

`users/users.module.ts`:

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

The same provider can be injected into another feature.

`products/products.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { LoggerService } from '../logger/logger.service';

@Injectable()
export class ProductsService {
  constructor(
    private readonly loggerService: LoggerService,
  ) {}

  findAll() {
    this.loggerService.log('Retrieving products');

    return [];
  }
}
```

Both feature services can use the global logger.

# 🗁 How Global Modules Work

A global module makes its exported providers available to other modules in the application without requiring explicit imports in every consuming module.

Conceptually:

```text
                    AppModule
                        |
          ┌─────────────┼─────────────┐
          |             |             |
      UsersModule  ProductsModule  OrdersModule
          |             |             |
          └─────────────┼─────────────┘
                        |
                   LoggerService
                        |
                   LoggerModule
                     @Global()
```

This is a conceptual view of provider availability.

The important distinction is that a global module still needs to be registered in the application module graph, and only its exported providers become available through its global scope.

# 🗁 Global Modules vs Regular Modules

Regular modules and global modules have different dependency registration requirements.

**Regular module**

A consuming module must import the module that exports the required provider.

Example:

```typescript
@Module({
  imports: [DatabaseModule],
  providers: [UsersService],
})
export class UsersModule {}
```

**Global module**

The consuming module does not need to import the global module explicitly.

Example:

```typescript
@Module({
  providers: [UsersService],
})
export class UsersModule {}
```

Assuming `DatabaseModule` was registered as a global module and exported the required provider, `UsersService` can inject it.

| Regular Module | Global Module |
| --- | --- |
| Requires explicit imports by consumers | Consumers do not need explicit imports |
| Dependencies are visible in module metadata | Dependencies are less visible in module metadata |
| Encourages explicit relationships | Simplifies application-wide provider access |
| Good default for feature dependencies | Useful for selected application-wide infrastructure |

# 🗁 Global Modules and Provider Exports

A common misunderstanding is that every provider inside a global module automatically becomes available everywhere.

That is incorrect.

Only exported providers become available to other modules.

Consider:

```typescript
import { Global, Module } from '@nestjs/common';
import { LoggerService } from './logger.service';
import { InternalLoggerService } from './internal-logger.service';

@Global()
@Module({
  providers: [
    LoggerService,
    InternalLoggerService,
  ],
  exports: [
    LoggerService,
  ],
})
export class LoggerModule {}
```

Here:

* `LoggerService` is available to other modules.
* `InternalLoggerService` remains private to `LoggerModule`.

The `exports` property continues to control provider visibility.

Global scope does not remove module encapsulation.

# 🗁 Using Global Modules for Application Infrastructure

Global modules are most useful for dependencies that are genuinely shared across the application.

Common examples include:

**Configuration**

NestJS configuration can be registered globally:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

Now `ConfigService` can be injected throughout the application without importing `ConfigModule` into every feature module.

**Logging**

A shared logger can provide application-wide logging functionality.

**Monitoring**

A monitoring provider can expose reusable instrumentation or application metrics.

**Shared infrastructure**

Some applications may have application-wide infrastructure providers that benefit from global availability.

Not every shared service should become global. The decision should be based on the application's dependency architecture.

# 🗁 Global Modules and Dependency Injection

Global modules participate in NestJS dependency injection.

The same dependency injection principles still apply:

* Providers must be registered.
* Providers must be exported when other modules need them.
* Global modules must be registered in the application graph.
* Dependencies must use the correct injection tokens.
* Provider scope determines how instances are created and shared.

By default, providers use singleton scope.

For example:

```typescript
import { Global, Injectable, Module } from '@nestjs/common';

@Injectable()
export class ApplicationContextService {
  private readonly startedAt = new Date();

  getStartedAt(): Date {
    return this.startedAt;
  }
}

@Global()
@Module({
  providers: [ApplicationContextService],
  exports: [ApplicationContextService],
})
export class ApplicationContextModule {}
```

Other modules can inject `ApplicationContextService` without importing its module explicitly.

Global availability does not mean that every provider has a separate instance in every module. Default-scoped providers are generally shared through the application's dependency injection container.

# 🗁 Global Modules and Dynamic Modules

A global module can also be configured using the dynamic module pattern.

Dynamic modules allow module behavior to be configured during registration.

For example, a logger module may accept configuration options.

`logger.module.ts`:

```typescript
import { DynamicModule, Global, Module } from '@nestjs/common';
import { LoggerService } from './logger.service';

interface LoggerOptions {
  context: string;
}

@Global()
@Module({})
export class LoggerModule {
  static forRoot(options: LoggerOptions): DynamicModule {
    return {
      module: LoggerModule,
      providers: [
        {
          provide: 'LOGGER_OPTIONS',
          useValue: options,
        },
        LoggerService,
      ],
      exports: [LoggerService],
    };
  }
}
```

Register it:

```typescript
@Module({
  imports: [
    LoggerModule.forRoot({
      context: 'Application',
    }),
  ],
})
export class AppModule {}
```

The global module can now expose its exported providers application-wide.

This example illustrates the dynamic module pattern. A complete implementation would also inject and use `LOGGER_OPTIONS` inside the logger service.

Dynamic modules are covered in the dedicated dynamic modules document.

# 🗁 Global Modules and Module Encapsulation

Global modules make dependencies easier to access, but they also reduce the visibility of dependency relationships.

Consider a regular module:

```typescript
@Module({
  imports: [DatabaseModule],
  providers: [UsersService],
})
export class UsersModule {}
```

Anyone inspecting the module can immediately see that it depends on the database module.

With a global database module:

```typescript
@Module({
  providers: [UsersService],
})
export class UsersModule {}
```

The dependency is no longer visible in the module's `imports` metadata.

This can make large applications harder to understand.

For this reason, global modules should be reserved for carefully selected application-wide dependencies.

# 🗁 When Should You Use Global Modules?

Global modules are appropriate when a provider is needed broadly throughout the application and explicit imports would add unnecessary repetition.

Good candidates include:

* Application configuration.
* Shared logging infrastructure.
* Certain monitoring services.
* Truly application-wide infrastructure.

Regular modules are generally preferable for:

* User management.
* Product management.
* Order processing.
* Payment operations.
* Feature-specific business services.
* Domain-specific repositories.

A useful rule is:

**Make infrastructure globally available only when its application-wide use is intentional. Keep business feature dependencies explicit.**

# 🗁 When Should You Avoid Global Modules?

Avoid making a module global simply because multiple modules use it.

For example, a `UsersService` should not normally become globally available just because several features need user-related operations.

A more explicit design is:

```typescript
@Module({
  imports: [UsersModule],
  providers: [OrdersService],
})
export class OrdersModule {}
```

This makes the dependency relationship visible.

Excessive global modules can cause:

* Hidden dependencies.
* Difficult dependency tracing.
* Tighter coupling.
* More complicated testing.
* Unclear module boundaries.
* Accidental reliance on unrelated infrastructure.

Prefer explicit module imports when they make architectural relationships easier to understand.

# 🗁 Testing Global Modules

Global modules can be tested like regular NestJS modules.

Example:

```typescript
import { Test, TestingModule } from '@nestjs/testing';

import { LoggerModule } from './logger.module';
import { LoggerService } from './logger.service';

describe('LoggerModule', () => {
  let module: TestingModule;

  beforeEach(async () => {
    module = await Test.createTestingModule({
      imports: [LoggerModule],
    }).compile();
  });

  it('should provide LoggerService', () => {
    const loggerService = module.get(LoggerService);

    expect(loggerService).toBeDefined();
  });

  afterEach(async () => {
    await module.close();
  });
});
```

You can also test a consuming module by importing the global module into the testing module.

Example:

```typescript
const module = await Test.createTestingModule({
  imports: [
    LoggerModule,
    UsersModule,
  ],
}).compile();

const usersService = module.get(UsersService);

expect(usersService).toBeDefined();
```

This verifies that the feature and its global dependency can be resolved in the test application context.

# 🗁 Practical Example: Application-Wide Logger

Consider an application with several feature modules:

```text
src/
├── app.module.ts
│
├── logger/
│   ├── logger.module.ts
│   └── logger.service.ts
│
├── users/
│   ├── users.module.ts
│   └── users.service.ts
│
├── products/
│   ├── products.module.ts
│   └── products.service.ts
│
└── orders/
    ├── orders.module.ts
    └── orders.service.ts
```

The logger module:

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

The root module:

```typescript
import { Module } from '@nestjs/common';

import { LoggerModule } from './logger/logger.module';
import { UsersModule } from './users/users.module';
import { ProductsModule } from './products/products.module';
import { OrdersModule } from './orders/orders.module';

@Module({
  imports: [
    LoggerModule,
    UsersModule,
    ProductsModule,
    OrdersModule,
  ],
})
export class AppModule {}
```

A feature service:

```typescript
import { Injectable } from '@nestjs/common';
import { LoggerService } from '../logger/logger.service';

@Injectable()
export class OrdersService {
  constructor(
    private readonly loggerService: LoggerService,
  ) {}

  createOrder() {
    this.loggerService.log('Creating a new order');

    return {
      message: 'Order created',
    };
  }
}
```

The orders module does not need to import `LoggerModule`.

The logger provider is available because its module is registered globally.

# 🗁 Best Practices

* Use `@Global()` only when a module genuinely provides application-wide dependencies.
* Register global modules in the application module graph.
* Export only providers that should be available outside the module.
* Keep business feature modules non-global by default.
* Prefer explicit imports for domain-specific dependencies.
* Use global modules sparingly.
* Avoid hiding important architectural relationships.
* Keep global modules focused on infrastructure.
* Test global providers and their consuming modules.
* Remember that global availability does not eliminate dependency injection rules.

# 🗁 Common Mistakes

**Forgetting to register the global module**

The `@Global()` decorator does not automatically add the module to the application.

**Forgetting to export a provider**

Only exported providers become available to other modules.

**Assuming every provider becomes global**

Private providers remain encapsulated inside their owning module.

**Making every shared module global**

Not every reusable dependency needs application-wide visibility.

**Making feature modules global**

Business-specific modules should generally maintain explicit dependency boundaries.

**Using global modules to hide poor architecture**

Global scope does not solve circular dependencies or unclear responsibilities.

**Confusing global modules with global providers**

A global module makes its exported providers available throughout the application. It does not mean every provider in the application must be registered inside that module.

# 🗁 Key Takeaways

* A global module is decorated with `@Global()`.
* Global modules provide application-wide access to exported providers.
* A global module must still be registered in the application module graph.
* Only exported providers are available to other modules.
* Consuming modules do not need to import a registered global module explicitly.
* Global modules still follow NestJS dependency injection rules.
* Configuration and logging are common examples of global infrastructure.
* Feature-specific dependencies should generally use regular module imports.
* Excessive global modules hide dependencies and weaken module boundaries.
* Use global modules intentionally rather than treating them as the default module design.

# 🗁 Practice Exercises

* Create a `LoggerModule`.
* Create a `LoggerService`.
* Decorate the module with `@Global()`.
* Export `LoggerService`.
* Register `LoggerModule` in `AppModule`.
* Inject `LoggerService` into `UsersService`.
* Inject the same service into `ProductsService`.
* Remove the logger module from `AppModule` and observe dependency resolution behavior.
* Remove `LoggerService` from the module's exports and inspect the resulting error.
* Create a regular `DatabaseModule` and compare its dependency registration requirements with a global module.
* Configure `ConfigModule` using `isGlobal: true`.
* Identify which dependencies in an e-commerce application genuinely benefit from global availability.
* Refactor unnecessary global dependencies into explicit module imports.

The objective is to understand how global modules simplify application-wide dependency access without sacrificing the encapsulation and dependency boundaries that make NestJS applications maintainable.
