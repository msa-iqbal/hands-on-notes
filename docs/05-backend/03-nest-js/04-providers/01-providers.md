# NestJS Providers

Providers are one of the fundamental building blocks of NestJS applications.

They allow developers to organize application logic into reusable, injectable components.

In a typical backend application, controllers handle incoming HTTP requests, while providers handle the application logic required to fulfill those requests.

For example, consider a user management application:

```text
Client
  |
  v
UsersController
  |
  v
UsersService
  |
  v
Database
```

The controller receives the request and delegates the operation to a service.

The service contains the business logic and communicates with the database through an appropriate data-access layer.

NestJS uses **Dependency Injection (DI)** to manage providers and their dependencies.

Understanding providers is essential for building modular, maintainable, and testable NestJS applications.

# 🗁 What Is a Provider?

A provider is a class or other injectable value that NestJS can manage through its dependency injection system.

Providers are commonly used for:

* Business logic.
* Database operations.
* Authentication.
* Authorization policies.
* Email services.
* File processing.
* External API communication.
* Logging.
* Caching.
* Application configuration.

A service is the most common example of a provider, but providers are not limited to services.

Example:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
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

The `@Injectable()` decorator marks the class as available for NestJS dependency injection.

However, the decorator alone does not make the provider available throughout the application. It must also be registered in a module's `providers` array.

# 🗁 Understanding the `@Injectable()` Decorator

The `@Injectable()` decorator tells NestJS that a class can participate in its dependency injection system.

Example:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  findAll() {
    return [];
  }

  findOne(id: number) {
    return {
      id,
    };
  }

  create(data: any) {
    return data;
  }
}
```

The decorator allows NestJS to inspect the class's dependency metadata and manage its lifecycle according to its provider scope.

A provider can inject other providers through its constructor.

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly logger: LoggerService,
  ) {}

  findAll() {
    this.logger.log('Retrieving users');

    return [];
  }
}
```

Here, `UsersService` depends on `LoggerService`.

NestJS can resolve this dependency when both providers are correctly registered and visible within the module dependency graph.

# 🗁 Registering a Provider in a Module

A provider must be registered in a module before NestJS can inject it through that module's dependency injection container.

Example project structure:

```text
src/
├── users/
│   ├── users.controller.ts
│   ├── users.service.ts
│   └── users.module.ts
├── app.module.ts
└── main.ts
```

Create the service:

`users/users.service.ts`

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  findAll() {
    return [
      {
        id: 1,
        name: 'John',
      },
    ];
  }
}
```

Register it in the module:

`users/users.module.ts`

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

The `providers` array tells NestJS to register `UsersService` in the module's dependency injection container.

# 🗁 Injecting a Provider into a Controller

Once a provider is registered, a controller can inject it through its constructor.

Example:

`users/users.controller.ts`

```typescript
import {
  Controller,
  Get,
} from '@nestjs/common';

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

NestJS automatically resolves the `UsersService` dependency and provides an instance to the controller.

The controller does not need to create the service manually.

Avoid this approach:

```typescript
export class UsersController {
  private readonly usersService = new UsersService();
}
```

Manually constructing dependencies bypasses NestJS dependency injection and makes dependency management and testing more difficult.

# 🗁 Understanding Dependency Injection

Dependency Injection is a design pattern in which an object receives its dependencies from an external system instead of creating them itself.

Consider a service that needs a logger.

Without dependency injection:

```typescript
class UsersService {
  private logger = new LoggerService();

  findAll() {
    this.logger.log('Fetching users');

    return [];
  }
}
```

The service creates its own logger.

This creates tight coupling between the two classes.

With dependency injection:

```typescript
@Injectable()
class UsersService {
  constructor(
    private readonly logger: LoggerService,
  ) {}

  findAll() {
    this.logger.log('Fetching users');

    return [];
  }
}
```

Now the service declares what it needs, and NestJS supplies the dependency.

Benefits include:

* Reduced coupling.
* Easier unit testing.
* Reusable components.
* Centralized dependency management.
* Better separation of concerns.
* Flexible implementations.

Dependency injection is one of the main reasons NestJS applications can be organized into independently testable modules.

# 🗁 How NestJS Resolves Dependencies

NestJS maintains a dependency injection container that manages registered providers.

When NestJS creates a controller or provider, it examines the constructor dependencies and attempts to resolve them.

For example:

```typescript
@Injectable()
export class EmailService {
  sendEmail(email: string) {
    return `Email sent to ${email}`;
  }
}
```

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly emailService: EmailService,
  ) {}

  createUser(email: string) {
    this.emailService.sendEmail(email);

    return {
      email,
    };
  }
}
```

Register both providers:

```typescript
@Module({
  providers: [
    UsersService,
    EmailService,
  ],
})
export class UsersModule {}
```

When NestJS creates `UsersService`, it resolves `EmailService` and injects it into the constructor.

The dependency must be available in the relevant module context.

If NestJS cannot resolve a dependency, it reports a dependency resolution error during application startup or provider resolution.

# 🗁 Provider Visibility and Module Boundaries

Providers are not automatically available across every module.

Each module has its own provider context.

Consider:

```text
AppModule
├── UsersModule
└── NotificationsModule
```

Suppose `UsersService` needs `EmailService`, which is registered in `NotificationsModule`.

Registering `EmailService` only in `NotificationsModule` does not automatically make it injectable in `UsersModule`.

The module containing the provider must export it, and the consuming module must import the exporting module.

Example:

`notifications/notifications.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { EmailService } from './email.service';

@Module({
  providers: [EmailService],
  exports: [EmailService],
})
export class NotificationsModule {}
```

Now import it into the users module:

`users/users.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { UsersController } from './users.controller';
import { UsersService } from './users.service';
import { NotificationsModule } from '../notifications/notifications.module';

@Module({
  imports: [NotificationsModule],
  controllers: [UsersController],
  providers: [UsersService],
})
export class UsersModule {}
```

Now `UsersService` can inject `EmailService`.

```typescript
@Injectable()
export class UsersService {
  constructor(
    private readonly emailService: EmailService,
  ) {}
}
```

This mechanism allows modules to expose only the providers that other modules need.

# 🗁 Understanding Provider Registration

The `providers` property in a module accepts provider definitions.

The simplest form is a class:

```typescript
@Module({
  providers: [
    UsersService,
  ],
})
export class UsersModule {}
```

This is shorthand for registering a class provider.

The equivalent explicit form is:

```typescript
@Module({
  providers: [
    {
      provide: UsersService,
      useClass: UsersService,
    },
  ],
})
export class UsersModule {}
```

A provider definition contains:

* `provide` — the injection token used to identify the provider.
* `useClass` — the class NestJS should instantiate.

NestJS supports several provider registration strategies.

| Strategy | Purpose |
| --- | --- |
| `useClass` | Uses a class as the implementation |
| `useValue` | Uses an existing value or object |
| `useFactory` | Creates a value through a factory function |
| `useExisting` | Reuses an existing provider under another token |

These strategies are useful when an application needs flexible dependency configuration.

# 🗁 Using `useClass`

The `useClass` strategy tells NestJS which class should implement a provider token.

Example:

```typescript
export abstract class PaymentService {
  abstract charge(amount: number): Promise<void>;
}
```

Create an implementation:

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class StripePaymentService
  implements PaymentService {
  async charge(amount: number) {
    console.log(`Charging ${amount} using Stripe`);
  }
}
```

Register the implementation:

```typescript
@Module({
  providers: [
    {
      provide: PaymentService,
      useClass: StripePaymentService,
    },
  ],
})
export class PaymentsModule {}
```

Inject the abstraction:

```typescript
@Injectable()
export class OrdersService {
  constructor(
    private readonly paymentService: PaymentService,
  ) {}

  async checkout() {
    await this.paymentService.charge(100);
  }
}
```

For this class-token example, NestJS can use the abstract class as the injection token.

This allows the application to depend on an abstraction rather than a specific payment implementation.

The module can later substitute another implementation without changing the consuming service.

# 🗁 Using `useValue`

The `useValue` strategy registers a constant, object, or existing instance as a provider.

It is useful for:

* Configuration values.
* External library instances.
* Test mocks.
* Feature flags.
* Static application data.

Example:

```typescript
export const APP_CONFIG = 'APP_CONFIG';

@Module({
  providers: [
    {
      provide: APP_CONFIG,
      useValue: {
        appName: 'My Backend',
        environment: 'development',
        port: 3000,
      },
    },
  ],
})
export class AppModule {}
```

Inject the value:

```typescript
import {
  Inject,
  Injectable,
} from '@nestjs/common';

@Injectable()
export class AppService {
  constructor(
    @Inject('APP_CONFIG')
    private readonly config: {
      appName: string;
      environment: string;
      port: number;
    },
  ) {}

  getConfig() {
    return this.config;
  }
}
```

Because the provider uses a string token, `@Inject()` is required to identify it.

For larger applications, use a centralized token constant or symbol instead of repeating string literals.

# 🗁 Using `useFactory`

The `useFactory` strategy creates a provider through a function.

It is useful when a provider requires dynamic initialization or depends on runtime configuration.

Example:

```typescript
export const DATABASE_OPTIONS = 'DATABASE_OPTIONS';

@Module({
  providers: [
    {
      provide: DATABASE_OPTIONS,
      useFactory: () => {
        return {
          host: 'localhost',
          port: 5432,
          database: 'app_db',
        };
      },
    },
  ],
})
export class DatabaseModule {}
```

The factory function can also receive dependencies.

```typescript
@Module({
  providers: [
    {
      provide: DATABASE_OPTIONS,
      useFactory: (configService: ConfigService) => ({
        host: configService.get<string>('DB_HOST'),
        port: configService.get<number>('DB_PORT'),
      }),
      inject: [ConfigService],
    },
  ],
})
export class DatabaseModule {}
```

NestJS resolves the dependencies listed in the `inject` array and passes them to the factory function in the same order.

A factory can also be asynchronous:

```typescript
{
  provide: 'DATABASE_CONNECTION',
  useFactory: async (configService: ConfigService) => {
    const connection = await createConnection({
      host: configService.get<string>('DB_HOST'),
    });

    return connection;
  },
  inject: [ConfigService],
}
```

NestJS waits for an asynchronous factory provider to resolve before completing the dependent provider resolution.

# 🗁 Using `useExisting`

The `useExisting` strategy creates an alias for an already registered provider.

It does not create a separate implementation.

Example:

```typescript
@Injectable()
export class LoggerService {
  log(message: string) {
    console.log(message);
  }
}
```

Register an alias:

```typescript
@Module({
  providers: [
    LoggerService,
    {
      provide: 'APP_LOGGER',
      useExisting: LoggerService,
    },
  ],
  exports: ['APP_LOGGER'],
})
export class LoggerModule {}
```

Now the same provider can be injected through either token:

```typescript
@Injectable()
export class UsersService {
  constructor(
    @Inject('APP_LOGGER')
    private readonly logger: LoggerService,
  ) {}

  findAll() {
    this.logger.log('Fetching users');

    return [];
  }
}
```

This is useful when multiple parts of an application need to refer to the same provider through different injection tokens.

# 🗁 Understanding Injection Tokens

An injection token identifies a provider in the dependency injection container.

NestJS supports several token types, including:

* Class references.
* Strings.
* Symbols.

Class token:

```typescript
providers: [UsersService]
```

String token:

```typescript
providers: [
  {
    provide: 'APP_NAME',
    useValue: 'My Backend',
  },
]
```

Symbol token:

```typescript
export const APP_NAME = Symbol('APP_NAME');
```

Register it:

```typescript
providers: [
  {
    provide: APP_NAME,
    useValue: 'My Backend',
  },
]
```

Inject it:

```typescript
constructor(
  @Inject(APP_NAME)
  private readonly appName: string,
) {}
```

Symbols are useful when you want unique tokens that cannot accidentally collide with another string token.

For larger applications, define injection tokens in dedicated constants or token files.

# 🗁 Understanding Provider Scope

NestJS providers are singleton-scoped by default.

This means NestJS normally creates one provider instance within its module context and reuses that instance for subsequent injections.

NestJS also supports other provider scopes.

| Scope | Description |
| --- | --- |
| `DEFAULT` | Shared provider instance |
| `REQUEST` | New instance for each request context |
| `TRANSIENT` | New instance for each consumer that injects it |

**Default scope**

```typescript
import { Injectable } from '@nestjs/common';

@Injectable()
export class UsersService {
  findAll() {
    return [];
  }
}
```

This is the default behavior.

**Request scope**

```typescript
import {
  Injectable,
  Scope,
} from '@nestjs/common';

@Injectable({
  scope: Scope.REQUEST,
})
export class RequestContextService {
  createdAt = new Date();
}
```

A request-scoped provider is instantiated for a request context rather than shared as a single application-wide instance.

Request scope can propagate through dependency relationships. A provider that depends on a request-scoped provider may also become request-scoped.

**Transient scope**

```typescript
@Injectable({
  scope: Scope.TRANSIENT,
})
export class LoggerService {
  log(message: string) {
    console.log(message);
  }
}
```

Transient providers are created separately for each consumer that injects them.

Provider scope affects performance and lifecycle behavior.

Use the default singleton scope unless the application has a specific requirement for request-specific or consumer-specific instances.

# 🗁 Understanding Singleton Providers

Singleton providers are appropriate for most application services.

Examples include:

* UsersService.
* ProductsService.
* EmailService.
* DatabaseService.
* ConfigurationService.
* LoggerService.

A singleton provider should generally avoid storing mutable request-specific state in instance properties.

For example, avoid:

```typescript
@Injectable()
export class UsersService {
  currentUserId: number;

  findAll() {
    return {
      currentUserId: this.currentUserId,
    };
  }
}
```

Because the provider instance is shared, concurrent requests could interfere with each other's state.

Pass request-specific values through method arguments instead.

```typescript
@Injectable()
export class UsersService {
  findAll(userId: number) {
    return {
      userId,
    };
  }
}
```

This produces more predictable behavior and makes the service easier to test.

# 🗁 Understanding Provider Lifecycle

Providers are managed by the NestJS dependency injection container.

NestJS supports lifecycle hooks that allow providers to respond to application events.

Common lifecycle hooks include:

| Hook | Purpose |
| --- | --- |
| `onModuleInit()` | Called after the host module's dependencies are resolved |
| `onApplicationBootstrap()` | Called after application modules are initialized |
| `onModuleDestroy()` | Called during module destruction |
| `beforeApplicationShutdown()` | Called before application shutdown completes |
| `onApplicationShutdown()` | Called during application shutdown |

Example:

```typescript
import {
  Injectable,
  OnModuleInit,
  OnModuleDestroy,
} from '@nestjs/common';

@Injectable()
export class DatabaseService
  implements OnModuleInit, OnModuleDestroy {
  async onModuleInit() {
    console.log('Database service initialized');
  }

  async onModuleDestroy() {
    console.log('Database service destroyed');
  }
}
```

Lifecycle hooks are useful for:

* Opening database connections.
* Initializing external clients.
* Starting background workers.
* Closing resources.
* Releasing connections during shutdown.

For shutdown hooks triggered by operating-system signals, configure application shutdown hooks appropriately in the bootstrap process.

# 🗁 Organizing Providers in a Real Application

As an application grows, providers should be organized according to their responsibilities.

Example structure:

```text
src/
├── users/
│   ├── dto/
│   │   ├── create-user.dto.ts
│   │   └── update-user.dto.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   ├── users.repository.ts
│   └── users.module.ts
├── email/
│   ├── email.service.ts
│   └── email.module.ts
├── database/
│   ├── database.service.ts
│   └── database.module.ts
├── app.module.ts
└── main.ts
```

Each provider should have a clear responsibility.

For example:

* `UsersService` handles user-related application logic.
* `UsersRepository` handles user data-access operations.
* `EmailService` sends emails.
* `DatabaseService` manages database connectivity.

This separation makes the application easier to maintain and test.

# 🗁 Common Provider Errors

**Provider not registered**

A service may exist but cannot be injected because it is missing from the module's `providers` array.

**Provider not exported**

A provider registered in another module cannot be injected by a consuming module unless it is exported.

**Module not imported**

A consuming module must import the module that exports the required provider.

**Incorrect injection token**

The token used in `@Inject()` must match the registered provider token.

**Circular dependencies**

Two providers may depend on each other, creating a circular dependency.

NestJS provides `forwardRef()` for certain circular dependency scenarios, but redesigning the dependency structure is often a better long-term solution.

**Unexpected shared state**

A singleton provider can accidentally share mutable state across concurrent requests.

**Unnecessary request scope**

Request-scoped providers introduce additional lifecycle and performance costs. Use them only when request-specific instances are actually needed.

# 🗁 Best Practices

* Use providers to separate business logic from controllers.
* Keep each provider focused on a clear responsibility.
* Use constructor injection for normal dependencies.
* Prefer singleton scope by default.
* Avoid storing request-specific mutable state in singleton providers.
* Use DTOs to define structured input.
* Export only providers that other modules need.
* Use injection tokens for configurable or abstract dependencies.
* Use `useFactory` for dynamic initialization.
* Use `useValue` for constants and preconfigured objects.
* Use `useExisting` when an alias should share an existing provider instance.
* Avoid unnecessary circular dependencies.
* Use lifecycle hooks for controlled resource initialization and cleanup.
* Keep dependency relationships understandable.

# 🗁 Key Takeaways

* Providers are reusable components managed by NestJS.
* Services are the most common type of provider.
* `@Injectable()` marks a class as available for dependency injection.
* Providers must be registered in a module.
* Constructor injection allows NestJS to supply dependencies automatically.
* Modules control provider visibility through `providers`, `exports`, and `imports`.
* `useClass`, `useValue`, `useFactory`, and `useExisting` support different provider registration strategies.
* Injection tokens identify providers.
* Singleton scope is the default.
* Request and transient scopes provide alternative instance lifecycles.
* Lifecycle hooks support initialization and cleanup.
* Good provider design improves maintainability, testability, and separation of concerns.

# 🗁 Practice Exercises

* Create a `UsersService` provider.
* Register it in `UsersModule`.
* Inject it into `UsersController`.
* Create an `EmailService` provider.
* Inject `EmailService` into `UsersService`.
* Export a provider from one module and import it into another.
* Register a configuration object using `useValue`.
* Register a provider using `useClass`.
* Create a factory provider using `useFactory`.
* Create an alias using `useExisting`.
* Define a custom injection token using a symbol.
* Create a request-scoped provider.
* Create a transient provider and compare its behavior with singleton scope.
* Implement `OnModuleInit` and `OnModuleDestroy`.
* Refactor a controller so that business logic lives inside a provider.

The objective is to understand how NestJS providers organize application logic and how dependency injection manages their creation, configuration, sharing, and lifecycle.
