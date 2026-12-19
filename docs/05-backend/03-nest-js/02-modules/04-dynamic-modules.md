# NestJS Dynamic Modules

NestJS modules normally declare their providers, controllers, imports, and exports using the `@Module()` decorator.

However, some modules need to accept configuration values when they are registered.

For example:

* A database module needs connection settings.
* A logger module needs a logging level.
* A cache module needs Redis connection details.
* A mail module needs SMTP credentials.
* An authentication module needs JWT configuration.

Instead of hardcoding these settings inside a module, NestJS provides **dynamic modules**.

Dynamic modules allow a module to receive configuration at registration time and generate its module metadata dynamically.

They are especially useful when building reusable infrastructure modules, configurable libraries, and applications with multiple environments.

# 🗁 What Is a Dynamic Module?

A dynamic module is a module that returns its configuration programmatically.

Unlike a conventional module, which declares its metadata directly inside `@Module()`, a dynamic module exposes a static registration method.

Example:

```typescript
import { DynamicModule, Module } from '@nestjs/common';

@Module({})
export class DatabaseModule {
  static forRoot(): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [],
      exports: [],
    };
  }
}
```

The important parts are:

* `@Module()` identifies the class as a NestJS module.
* `forRoot()` is a registration method.
* `DynamicModule` describes the module configuration returned by the method.
* `module` identifies the module class.
* `providers` registers providers.
* `exports` exposes selected providers.

The `forRoot()` method is a naming convention, not a special NestJS keyword.

# 🗁 Static Modules vs Dynamic Modules

A static module uses fixed metadata.

Example:

```typescript
@Module({
  providers: [LoggerService],
  exports: [LoggerService],
})
export class LoggerModule {}
```

A dynamic module can accept configuration:

```typescript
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

Comparison:

| Static Module | Dynamic Module |
| --- | --- |
| Uses predefined metadata | Generates metadata during registration |
| Configuration is generally fixed | Accepts configuration options |
| Suitable for straightforward features | Suitable for configurable infrastructure |
| Usually imported directly | Often registered through methods such as `forRoot()` |

Dynamic modules are still NestJS modules. They extend the normal module system rather than replacing it.

# 🗁 Understanding the DynamicModule Interface

NestJS provides the `DynamicModule` interface.

A simplified example:

```typescript
import { DynamicModule } from '@nestjs/common';
```

A dynamic module registration method returns an object containing module metadata.

Example:

```typescript
static register(): DynamicModule {
  return {
    module: ExampleModule,
    providers: [],
    exports: [],
    imports: [],
    controllers: [],
    global: false,
  };
}
```

Important properties:

| Property | Purpose |
| --- | --- |
| `module` | The module class associated with the dynamic registration |
| `imports` | Modules required by this registration |
| `providers` | Providers registered by this module |
| `controllers` | Controllers registered by this module |
| `exports` | Providers or modules exposed to importing modules |
| `global` | Marks this dynamic module registration as global |

The returned metadata is combined with the module's existing metadata.

You do not need to specify every property. Include only the properties required by your module.

# 🗁 Creating Your First Dynamic Module

Consider a logger module that accepts a logging context.

Create a configuration interface:

`logger/interfaces/logger-options.interface.ts`

```typescript
export interface LoggerOptions {
  context: string;
}
```

Create the logger service:

`logger/logger.service.ts`

```typescript
import { Inject, Injectable, Logger } from '@nestjs/common';
import { LoggerOptions } from './interfaces/logger-options.interface';

export const LOGGER_OPTIONS = 'LOGGER_OPTIONS';

@Injectable()
export class LoggerService {
  private readonly logger: Logger;

  constructor(
    @Inject(LOGGER_OPTIONS)
    private readonly options: LoggerOptions,
  ) {
    this.logger = new Logger(options.context);
  }

  log(message: string): void {
    this.logger.log(message);
  }
}
```

Create the dynamic module:

`logger/logger.module.ts`

```typescript
import { DynamicModule, Module } from '@nestjs/common';

import { LoggerService, LOGGER_OPTIONS } from './logger.service';
import { LoggerOptions } from './interfaces/logger-options.interface';

@Module({})
export class LoggerModule {
  static forRoot(options: LoggerOptions): DynamicModule {
    return {
      module: LoggerModule,
      providers: [
        {
          provide: LOGGER_OPTIONS,
          useValue: options,
        },
        LoggerService,
      ],
      exports: [LoggerService],
    };
  }
}
```

Register the module:

`app.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { LoggerModule } from './logger/logger.module';

@Module({
  imports: [
    LoggerModule.forRoot({
      context: 'Application',
    }),
  ],
})
export class AppModule {}
```

The `LoggerModule` receives the configuration object and registers it as a provider using the `LOGGER_OPTIONS` injection token.

The `LoggerService` injects that configuration and uses it to initialize its logger.

# 🗁 Understanding `forRoot()`

The `forRoot()` method is a common convention for registering a module with its primary configuration.

Example:

```typescript
@Module({})
export class DatabaseModule {
  static forRoot(options: DatabaseOptions): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        {
          provide: 'DATABASE_OPTIONS',
          useValue: options,
        },
      ],
    };
  }
}
```

Usage:

```typescript
@Module({
  imports: [
    DatabaseModule.forRoot({
      host: 'localhost',
      port: 5432,
      database: 'application',
    }),
  ],
})
export class AppModule {}
```

The method name communicates that the module is being registered with its main configuration.

The method itself does not automatically create a database connection. Your module must implement the provider or factory responsible for creating and managing that connection.

# 🗁 Understanding `forFeature()`

The `forFeature()` convention is commonly used when a module needs feature-specific registrations.

For example, a database integration may register repositories for particular entities.

Conceptually:

```typescript
@Module({
  imports: [
    DatabaseModule.forFeature([User, Product]),
  ],
})
export class UsersModule {}
```

The actual `forFeature()` implementation depends on the module library.

A common pattern is:

* `forRoot()` configures the shared infrastructure.
* `forFeature()` registers feature-specific resources that use that infrastructure.

For example, a database module might establish a connection through `forRoot()` and register repositories for individual entities through `forFeature()`.

Neither method name is a special NestJS keyword. They are conventions adopted by NestJS libraries and application developers.

# 🗁 Understanding `register()`

Another common convention is `register()`.

It is often used when a module needs a specific configuration for a particular registration.

Example:

```typescript
@Module({})
export class MailModule {
  static register(options: MailOptions): DynamicModule {
    return {
      module: MailModule,
      providers: [
        {
          provide: 'MAIL_OPTIONS',
          useValue: options,
        },
      ],
      exports: ['MAIL_OPTIONS'],
    };
  }
}
```

Usage:

```typescript
@Module({
  imports: [
    MailModule.register({
      host: 'smtp.example.com',
      port: 587,
    }),
  ],
})
export class AppModule {}
```

The naming conventions are commonly interpreted as follows:

| Method | Common Convention |
| --- | --- |
| `forRoot()` | Main or application-level configuration |
| `forFeature()` | Feature-specific registration |
| `register()` | Configures a module for a particular registration |
| `forRootAsync()` | Asynchronous main configuration |
| `registerAsync()` | Asynchronous registration |

These names are conventions. Their actual behavior is determined by the implementation.

# 🗁 Asynchronous Dynamic Modules

Sometimes module configuration cannot be provided immediately.

For example:

* Database credentials come from environment configuration.
* Redis connection settings come from a configuration service.
* API credentials are retrieved from a secret provider.
* Module configuration depends on another injected service.

NestJS supports asynchronous dynamic module registration.

A common convention is `forRootAsync()`.

Consider a database module that receives its configuration through a factory.

Define the options interface:

```typescript
export interface DatabaseOptions {
  host: string;
  port: number;
  database: string;
}
```

Create the module:

```typescript
import { DynamicModule, Module } from '@nestjs/common';

@Module({})
export class DatabaseModule {
  static forRootAsync(): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        {
          provide: 'DATABASE_OPTIONS',
          useFactory: async (): Promise<DatabaseOptions> => {
            return {
              host: process.env.DB_HOST ?? 'localhost',
              port: Number(process.env.DB_PORT ?? 5432),
              database: process.env.DB_NAME ?? 'application',
            };
          },
        },
      ],
      exports: ['DATABASE_OPTIONS'],
    };
  }
}
```

Register it:

```typescript
@Module({
  imports: [
    DatabaseModule.forRootAsync(),
  ],
})
export class AppModule {}
```

NestJS resolves the asynchronous factory and provides its returned value through the injection token.

This example demonstrates asynchronous provider creation. A production database module would also create and manage an actual database connection.

# 🗁 Using `useFactory` with Dynamic Modules

The `useFactory` provider syntax allows dependencies to be injected into a factory function.

Example:

```typescript
{
  provide: 'DATABASE_OPTIONS',
  useFactory: async (configService: ConfigService) => {
    return {
      host: configService.get<string>('DB_HOST'),
      port: configService.get<number>('DB_PORT'),
      database: configService.get<string>('DB_NAME'),
    };
  },
  inject: [ConfigService],
}
```

The `inject` array identifies the providers whose values are passed to the factory.

The module containing this provider must have access to `ConfigService`, usually by importing `ConfigModule`.

Example:

```typescript
import { ConfigModule, ConfigService } from '@nestjs/config';
import { DynamicModule, Module } from '@nestjs/common';

@Module({})
export class DatabaseModule {
  static forRootAsync(): DynamicModule {
    return {
      module: DatabaseModule,
      imports: [ConfigModule],
      providers: [
        {
          provide: 'DATABASE_OPTIONS',
          useFactory: async (configService: ConfigService) => ({
            host: configService.get<string>('DB_HOST'),
            port: configService.get<number>('DB_PORT'),
            database: configService.get<string>('DB_NAME'),
          }),
          inject: [ConfigService],
        },
      ],
      exports: ['DATABASE_OPTIONS'],
    };
  }
}
```

This makes the database configuration depend on the application's configuration provider rather than directly accessing environment variables throughout the module.

# 🗁 Using `useClass` for Asynchronous Configuration

A dynamic module can also accept a configuration class.

This is useful when configuration logic needs to be encapsulated in a dedicated provider.

Example configuration interface:

```typescript
export interface DatabaseOptions {
  host: string;
  port: number;
  database: string;
}

export interface DatabaseOptionsFactory {
  createDatabaseOptions(): Promise<DatabaseOptions> | DatabaseOptions;
}
```

Create a configuration service:

```typescript
import { Injectable } from '@nestjs/common';
import { DatabaseOptionsFactory, DatabaseOptions } from './database-options.interface';

@Injectable()
export class DatabaseConfigService implements DatabaseOptionsFactory {
  createDatabaseOptions(): DatabaseOptions {
    return {
      host: process.env.DB_HOST ?? 'localhost',
      port: Number(process.env.DB_PORT ?? 5432),
      database: process.env.DB_NAME ?? 'application',
    };
  }
}
```

A dynamic module can register the class using `useClass`:

```typescript
@Module({})
export class DatabaseModule {
  static forRootAsync(): DynamicModule {
    return {
      module: DatabaseModule,
      providers: [
        DatabaseConfigService,
        {
          provide: 'DATABASE_OPTIONS',
          useFactory: async (factory: DatabaseOptionsFactory) =>
            factory.createDatabaseOptions(),
          inject: [DatabaseConfigService],
        },
      ],
      exports: ['DATABASE_OPTIONS'],
    };
  }
}
```

The configuration service encapsulates the configuration creation logic.

For reusable libraries, it is often better to expose a configuration interface and allow the consuming application to provide its own implementation.

# 🗁 Using `useExisting` for Asynchronous Configuration

The `useExisting` pattern allows a dynamic module to reuse an already registered provider instead of creating another instance.

This is useful when the application already has a configuration service.

For example:

```typescript
@Module({
  providers: [DatabaseConfigService],
  exports: [DatabaseConfigService],
})
export class ApplicationConfigModule {}
```

A dynamic database module can accept an existing factory provider:

```typescript
{
  provide: 'DATABASE_OPTIONS',
  useFactory: async (factory: DatabaseOptionsFactory) =>
    factory.createDatabaseOptions(),
  inject: [DatabaseConfigService],
}
```

When designing a reusable dynamic module, `useExisting` can be exposed as a registration option so consumers can identify an existing provider token.

This avoids unnecessarily creating duplicate configuration service instances.

# 🗁 Understanding `ConfigurableModuleBuilder`

NestJS provides `ConfigurableModuleBuilder` to simplify the creation of configurable modules.

It generates standard registration methods and related module configuration metadata.

This is particularly useful when building reusable modules that need both synchronous and asynchronous registration.

Example:

```typescript
import { ConfigurableModuleBuilder } from '@nestjs/common';

export interface CacheModuleOptions {
  ttl: number;
  maxItems: number;
}

export const {
  ConfigurableModuleClass,
  MODULE_OPTIONS_TOKEN,
} = new ConfigurableModuleBuilder<CacheModuleOptions>()
  .build();
```

Create the module:

```typescript
import { Module } from '@nestjs/common';
import { ConfigurableModuleClass } from './cache.module-definition';
import { CacheService } from './cache.service';

@Module({
  providers: [CacheService],
  exports: [CacheService],
})
export class CacheModule extends ConfigurableModuleClass {}
```

Register the module:

```typescript
@Module({
  imports: [
    CacheModule.register({
      ttl: 60,
      maxItems: 100,
    }),
  ],
})
export class AppModule {}
```

The generated module registration methods provide a consistent way to configure reusable modules.

The generated options token can be injected into providers:

```typescript
import { Inject, Injectable } from '@nestjs/common';
import { MODULE_OPTIONS_TOKEN } from './cache.module-definition';
import { CacheModuleOptions } from './cache.module-definition';

@Injectable()
export class CacheService {
  constructor(
    @Inject(MODULE_OPTIONS_TOKEN)
    private readonly options: CacheModuleOptions,
  ) {}

  getOptions() {
    return this.options;
  }
}
```

`ConfigurableModuleBuilder` supports additional configuration, including custom registration method names and options for generating asynchronous registration methods.

Use it when building configurable modules with a consistent registration API. For simple application-specific modules, a straightforward dynamic module implementation may be easier to understand.

# 🗁 Global Dynamic Modules

A dynamic module can also be registered globally.

The returned `DynamicModule` metadata can include `global: true`.

Example:

```typescript
import { DynamicModule, Module } from '@nestjs/common';

@Module({})
export class LoggerModule {
  static forRoot(): DynamicModule {
    return {
      module: LoggerModule,
      global: true,
      providers: [
        LoggerService,
      ],
      exports: [
        LoggerService,
      ],
    };
  }
}
```

Register it:

```typescript
@Module({
  imports: [
    LoggerModule.forRoot(),
  ],
})
export class AppModule {}
```

The exported logger provider becomes available throughout the application without requiring each consuming module to import `LoggerModule`.

This is an alternative to using the `@Global()` decorator on the module class.

Use one intentional global registration strategy rather than making the module global in multiple conflicting ways.

Global modules are covered in the previous document.

# 🗁 Dynamic Module Imports and Exports

Dynamic modules support the same module relationships as regular modules.

They can import other modules:

```typescript
return {
  module: DatabaseModule,
  imports: [ConfigModule],
  providers: [],
  exports: [],
};
```

They can also export providers:

```typescript
return {
  module: DatabaseModule,
  providers: [
    DatabaseService,
  ],
  exports: [
    DatabaseService,
  ],
};
```

A module importing the dynamic registration can inject its exported providers.

Example:

```typescript
@Module({
  imports: [
    DatabaseModule.forRoot(),
  ],
})
export class UsersModule {}
```

The consuming module does not need to know how the dynamic module constructs its internal providers. It only needs to know which providers the module exports.

# 🗁 Dynamic Module Registration Options

A reusable dynamic module should define a clear configuration interface.

Example:

```typescript
export interface RedisModuleOptions {
  host: string;
  port: number;
  password?: string;
  database?: number;
  keyPrefix?: string;
}
```

The module can accept these options:

```typescript
@Module({})
export class RedisModule {
  static forRoot(options: RedisModuleOptions): DynamicModule {
    return {
      module: RedisModule,
      providers: [
        {
          provide: 'REDIS_OPTIONS',
          useValue: options,
        },
        RedisService,
      ],
      exports: [RedisService],
    };
  }
}
```

Usage:

```typescript
@Module({
  imports: [
    RedisModule.forRoot({
      host: 'localhost',
      port: 6379,
      database: 0,
      keyPrefix: 'app:',
    }),
  ],
})
export class AppModule {}
```

Configuration interfaces make module APIs easier to understand and maintain.

For production systems, credentials and other sensitive values should come from validated configuration rather than being hardcoded into source files.

# 🗁 Practical Example: Reusable Mail Module

Consider a reusable mail module that accepts SMTP configuration.

Project structure:

```text
mail/
├── mail.module.ts
├── mail.service.ts
├── mail-options.interface.ts
└── mail.constants.ts
```

Define the options:

`mail-options.interface.ts`

```typescript
export interface MailOptions {
  host: string;
  port: number;
  username: string;
  password: string;
  from: string;
}
```

Define the injection token:

`mail.constants.ts`

```typescript
export const MAIL_OPTIONS = 'MAIL_OPTIONS';
```

Create the service:

`mail.service.ts`

```typescript
import { Inject, Injectable } from '@nestjs/common';

import { MAIL_OPTIONS } from './mail.constants';
import { MailOptions } from './mail-options.interface';

@Injectable()
export class MailService {
  constructor(
    @Inject(MAIL_OPTIONS)
    private readonly options: MailOptions,
  ) {}

  getConfiguration() {
    return {
      host: this.options.host,
      port: this.options.port,
      username: this.options.username,
      from: this.options.from,
    };
  }
}
```

Create the dynamic module:

`mail.module.ts`

```typescript
import { DynamicModule, Module } from '@nestjs/common';

import { MailService } from './mail.service';
import { MAIL_OPTIONS } from './mail.constants';
import { MailOptions } from './mail-options.interface';

@Module({})
export class MailModule {
  static forRoot(options: MailOptions): DynamicModule {
    return {
      module: MailModule,
      providers: [
        {
          provide: MAIL_OPTIONS,
          useValue: options,
        },
        MailService,
      ],
      exports: [MailService],
    };
  }
}
```

Register the module:

`app.module.ts`

```typescript
import { Module } from '@nestjs/common';

import { MailModule } from './mail/mail.module';

@Module({
  imports: [
    MailModule.forRoot({
      host: process.env.SMTP_HOST ?? 'localhost',
      port: Number(process.env.SMTP_PORT ?? 587),
      username: process.env.SMTP_USERNAME ?? '',
      password: process.env.SMTP_PASSWORD ?? '',
      from: process.env.MAIL_FROM ?? 'noreply@example.com',
    }),
  ],
})
export class AppModule {}
```

A feature module can now inject `MailService` by importing the registered `MailModule` through the application module graph, provided the dependency is available in its module context. If the feature needs to inject it directly, import the configured dynamic module registration into that feature or expose the mail module globally.

The example demonstrates configuration injection. A real mail service would use an SMTP client or mail transport library to send messages.

# 🗁 Multiple Dynamic Module Registrations

A dynamic module can be registered more than once, but doing so requires careful consideration.

For example, an application might connect to multiple databases:

```typescript
@Module({
  imports: [
    DatabaseModule.forRoot({
      connectionName: 'primary',
      host: 'localhost',
      database: 'main',
    }),

    DatabaseModule.forRoot({
      connectionName: 'analytics',
      host: 'localhost',
      database: 'analytics',
    }),
  ],
})
export class AppModule {}
```

This requires the module implementation to distinguish registrations.

For example, provider tokens should include the connection name:

```typescript
const token = `DATABASE_CONNECTION_${options.connectionName}`;
```

The module must also manage connection creation, lifecycle, and cleanup for each registration.

Simply registering the same module twice with different options does not automatically provide safe isolation. The provider tokens and resource management strategy must be designed for multiple instances.

# 🗁 Dynamic Modules and Dependency Injection Tokens

Dynamic modules frequently use custom provider tokens to make configuration available to services.

For example:

```typescript
export const CACHE_OPTIONS = 'CACHE_OPTIONS';
```

Register the options:

```typescript
{
  provide: CACHE_OPTIONS,
  useValue: options,
}
```

Inject the options:

```typescript
constructor(
  @Inject(CACHE_OPTIONS)
  private readonly options: CacheOptions,
) {}
```

Tokens can be strings, symbols, or class references.

For reusable libraries, symbols or exported constants can help avoid accidental token collisions.

Example:

```typescript
export const CACHE_OPTIONS = Symbol('CACHE_OPTIONS');
```

Use the same exported token when registering and injecting the provider.

# 🗁 Best Practices

* Use dynamic modules when configuration must be supplied during registration.
* Define clear TypeScript interfaces for module options.
* Use descriptive injection tokens.
* Export only the providers consumers need.
* Prefer asynchronous registration when configuration depends on injected services.
* Use `ConfigurableModuleBuilder` when building reusable configurable modules.
* Keep configuration creation separate from business logic.
* Validate configuration before creating external resources.
* Manage external resource lifecycles correctly.
* Design provider tokens carefully when supporting multiple registrations.
* Avoid creating dynamic modules for simple modules that do not need configuration.
* Document registration methods and their expected options.
* Avoid exposing secrets through logs or public configuration objects.

# 🗁 Common Mistakes

**Using a dynamic module without needing configuration**

A static module is simpler when no runtime registration options are required.

**Forgetting to export providers**

Consuming modules cannot inject providers that are not exported.

**Forgetting to import dependencies**

An asynchronous factory cannot inject a provider unless that provider is available in the module context.

**Using inconsistent injection tokens**

The provider registration token and injection token must match.

**Assuming `forRoot()` is a NestJS keyword**

It is a naming convention. The method's implementation determines its behavior.

**Hardcoding configuration**

Hardcoded credentials and environment-specific values make modules difficult to reuse and deploy.

**Registering multiple instances with identical provider tokens**

Multiple configurations can overwrite or conflict with each other if their tokens are not designed to distinguish them.

**Ignoring external resource cleanup**

Database connections, message clients, and other resources need appropriate lifecycle management.

**Making every dynamic module global**

Global registration should be intentional and reserved for appropriate application-wide dependencies.

# 🗁 Key Takeaways

* Dynamic modules allow NestJS modules to receive configuration during registration.
* A dynamic module returns a `DynamicModule` object.
* `forRoot()`, `forFeature()`, and `register()` are common naming conventions.
* `forRootAsync()` supports asynchronous configuration.
* `useFactory`, `useClass`, and `useExisting` are provider registration strategies.
* `ConfigurableModuleBuilder` simplifies configurable module development.
* Dynamic modules support imports, providers, controllers, exports, and global registration.
* Custom injection tokens connect configuration providers to consuming services.
* Multiple registrations require carefully designed provider tokens and resource management.
* Dynamic modules are especially useful for reusable infrastructure and configurable libraries.

# 🗁 Practice Exercises

* Create a `LoggerModule` with a configurable logging context.
* Define a `LoggerOptions` interface.
* Register the options using a custom injection token.
* Inject the options into `LoggerService`.
* Create a `DatabaseModule` with a `forRoot()` method.
* Add database host, port, and database name options.
* Create an asynchronous registration method using `forRootAsync()`.
* Inject `ConfigService` into a configuration factory.
* Create a configurable `MailModule`.
* Export `MailService` from the dynamic module.
* Experiment with `ConfigurableModuleBuilder`.
* Register a global dynamic module.
* Create two database registrations with different connection names and distinct provider tokens.
* Identify which infrastructure modules in your application should be configurable.

The objective is to understand how dynamic modules make NestJS applications configurable, reusable, and suitable for complex infrastructure integrations.
