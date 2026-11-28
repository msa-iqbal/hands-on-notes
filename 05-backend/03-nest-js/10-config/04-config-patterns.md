# NestJS Configuration Patterns

Configuration patterns describe how an application organizes, accesses, validates, and manages its configuration values.

As a NestJS application grows, configuration becomes more complex.

A small application might only need:

```env
PORT=3000
NODE_ENV=development
```

A larger backend application may require configuration for:

* Application settings.
* Database connections.
* Authentication and authorization.
* Redis.
* Message brokers.
* Email services.
* File storage.
* External APIs.
* Logging and monitoring.
* Deployment environments.

Keeping all configuration in one large file or accessing `process.env` throughout the application creates maintenance problems.

NestJS provides configuration modules, configuration factories, namespaces, dependency injection, and asynchronous module registration to organize these settings.

This document explores practical configuration patterns for scalable NestJS applications.

# 🗁 Centralized Configuration Pattern

Centralized configuration means managing application settings through one consistent configuration system.

Instead of accessing environment variables throughout the application:

```typescript
const port = process.env.PORT;
const databaseHost = process.env.DATABASE_HOST;
const jwtSecret = process.env.JWT_SECRET;
```

Use `ConfigService`:

```typescript
constructor(
  private readonly configService: ConfigService,
) {}
```

Retrieve values:

```typescript
const port = this.configService.get('app.port');

const databaseHost =
  this.configService.get('database.host');
```

This provides several advantages:

* Consistent configuration access.
* Easier testing.
* Centralized validation.
* Better separation of concerns.
* Easier environment management.
* Less dependency on global process state.

A typical project structure:

```text
src/
├── config/
│   ├── app.config.ts
│   ├── database.config.ts
│   ├── auth.config.ts
│   ├── redis.config.ts
│   └── validation.ts
├── app.module.ts
└── main.ts
```

# 🗁 Configuration Factory Pattern

A configuration factory converts environment variables into structured configuration objects.

Example:

`config/app.config.ts`

```typescript
import {
  registerAs,
} from '@nestjs/config';

export default registerAs(
  'app',
  () => ({
    name: process.env.APP_NAME || 'My API',
    environment: process.env.NODE_ENV || 'development',
    port: Number(process.env.PORT || 3000),
    debug: process.env.DEBUG === 'true',
  }),
);
```

This factory organizes application-related settings under the `app` namespace.

Register it:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  load: [
    appConfig,
  ],
});
```

Access its values:

```typescript
const appName = this.configService.get(
  'app.name',
);

const port = this.configService.get<number>(
  'app.port',
);
```

Configuration factories are useful because they keep environment parsing separate from application business logic.

# 🗁 Domain-Based Configuration Pattern

Domain-based configuration organizes settings according to application responsibilities.

For example:

```text
src/
└── config/
    ├── app.config.ts
    ├── database.config.ts
    ├── auth.config.ts
    ├── redis.config.ts
    ├── mail.config.ts
    ├── storage.config.ts
    └── validation.ts
```

Each configuration file handles one concern.

**Application configuration**

```typescript
export default registerAs(
  'app',
  () => ({
    name: process.env.APP_NAME,
    port: Number(process.env.PORT || 3000),
    environment: process.env.NODE_ENV,
  }),
);
```

**Database configuration**

```typescript
export default registerAs(
  'database',
  () => ({
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT || 5432),
    username: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD,
    database: process.env.DATABASE_NAME,
  }),
);
```

**Authentication configuration**

```typescript
export default registerAs(
  'auth',
  () => ({
    jwtSecret: process.env.JWT_SECRET,
    accessTokenExpiresIn:
      process.env.JWT_ACCESS_EXPIRES_IN || '15m',
    refreshTokenExpiresIn:
      process.env.JWT_REFRESH_EXPIRES_IN || '7d',
  }),
);
```

Each configuration domain can evolve independently.

# 🗁 Registering Multiple Configuration Factories

Import all configuration factories into the root configuration module.

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  ConfigModule,
} from '@nestjs/config';

import appConfig from './config/app.config';
import databaseConfig from './config/database.config';
import authConfig from './config/auth.config';
import redisConfig from './config/redis.config';

import {
  validationSchema,
} from './config/validation';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [
        appConfig,
        databaseConfig,
        authConfig,
        redisConfig,
      ],
      validationSchema,
    }),
  ],
})
export class AppModule {}
```

The application now has a centralized configuration entry point with separate configuration responsibilities.

# 🗁 Namespaced Configuration Pattern

Namespaces group related configuration values under a common key.

NestJS provides `registerAs()` for this purpose.

Example:

```typescript
import {
  registerAs,
} from '@nestjs/config';

export default registerAs(
  'database',
  () => ({
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT || 5432),
    username: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD,
    database: process.env.DATABASE_NAME,
  }),
);
```

Access values through `ConfigService`:

```typescript
const host = this.configService.get(
  'database.host',
);

const port = this.configService.get<number>(
  'database.port',
);
```

Namespaces prevent unrelated configuration values from becoming a flat collection of environment variable names.

They also make configuration easier to navigate in larger projects.

# 🗁 Typed Configuration Pattern

TypeScript can improve configuration safety by defining interfaces for configuration objects.

Example:

```typescript
export interface AppConfiguration {
  name: string;
  environment: string;
  port: number;
  debug: boolean;
}
```

Create a configuration factory:

```typescript
import {
  registerAs,
} from '@nestjs/config';

export default registerAs(
  'app',
  (): AppConfiguration => ({
    name: process.env.APP_NAME || 'My API',
    environment: process.env.NODE_ENV || 'development',
    port: Number(process.env.PORT || 3000),
    debug: process.env.DEBUG === 'true',
  }),
);
```

The interface documents the expected structure.

For stronger type inference with namespaced configuration, NestJS also provides `ConfigType`.

Example:

```typescript
import {
  ConfigType,
} from '@nestjs/config';

import appConfig from './app.config';

@Injectable()
export class AppService {
  constructor(
    @Inject(appConfig.KEY)
    private readonly appConfiguration:
      ConfigType<typeof appConfig>,
  ) {}

  getPort() {
    return this.appConfiguration.port;
  }
}
```

This approach provides typed access to the configuration namespace without repeatedly using string keys.

The configuration factory must also be registered through `ConfigModule`.

# 🗁 Injecting Namespaced Configuration

A registered configuration namespace exposes a provider token through its `KEY` property.

Example:

```typescript
import {
  Inject,
  Injectable,
} from '@nestjs/common';

import {
  ConfigType,
} from '@nestjs/config';

import databaseConfig from './database.config';

@Injectable()
export class DatabaseSettingsService {
  constructor(
    @Inject(databaseConfig.KEY)
    private readonly database:
      ConfigType<typeof databaseConfig>,
  ) {}

  getConnectionSettings() {
    return {
      host: this.database.host,
      port: this.database.port,
      database: this.database.database,
    };
  }
}
```

This is useful when a provider depends heavily on one configuration domain.

Compared with repeated string-based lookups, direct namespace injection offers clearer dependencies and better TypeScript inference.

# 🗁 Configuration Module Pattern

For larger applications, configuration can be wrapped in a dedicated NestJS module.

Example:

```text
src/
├── config/
│   ├── config.module.ts
│   ├── app.config.ts
│   ├── database.config.ts
│   └── auth.config.ts
├── app.module.ts
└── main.ts
```

Create:

`config/config.module.ts`

```typescript
import {
  Global,
  Module,
} from '@nestjs/common';

import {
  ConfigModule,
} from '@nestjs/config';

import appConfig from './app.config';
import databaseConfig from './database.config';
import authConfig from './auth.config';
import {
  validationSchema,
} from './validation';

@Global()
@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [
        appConfig,
        databaseConfig,
        authConfig,
      ],
      validationSchema,
    }),
  ],
})
export class AppConfigModule {}
```

Import it into the root module:

```typescript
@Module({
  imports: [
    AppConfigModule,
  ],
})
export class AppModule {}
```

This creates a clear configuration boundary.

Avoid registering the same global configuration setup repeatedly in multiple modules.

# 🗁 Environment-Based Configuration Pattern

Different environments often require different configuration values.

Common environments include:

* Development.
* Testing.
* Staging.
* Production.

Example environment files:

```text
.env
.env.development
.env.test
.env.staging
.env.production
```

Each environment can use different database connections, logging levels, and service URLs.

For example:

**Development**

```env
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug
DATABASE_NAME=app_dev
```

**Production**

```env
NODE_ENV=production
PORT=8080
LOG_LEVEL=info
DATABASE_NAME=app_prod
```

Select the appropriate environment file:

```typescript
ConfigModule.forRoot({
  envFilePath: `.env.${process.env.NODE_ENV}`,
  isGlobal: true,
});
```

Remember that externally supplied process environment variables take precedence over values loaded from environment files by default.

In production, deployment infrastructure commonly provides configuration directly.

# 🗁 Configuration Validation Pattern

Configuration should be validated before application initialization completes.

Example:

```typescript
import Joi from 'joi';

export const validationSchema = Joi.object({
  NODE_ENV: Joi.string()
    .valid(
      'development',
      'test',
      'staging',
      'production',
    )
    .default('development'),

  PORT: Joi.number()
    .port()
    .default(3000),

  DATABASE_HOST: Joi.string()
    .required(),

  DATABASE_PORT: Joi.number()
    .port()
    .default(5432),

  DATABASE_NAME: Joi.string()
    .required(),

  JWT_SECRET: Joi.string()
    .min(32)
    .required(),
});
```

Register it:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  validationSchema,
  validationOptions: {
    abortEarly: false,
    allowUnknown: true,
  },
});
```

This ensures required settings are present and valid before the application starts.

A valid configuration does not guarantee that external services are reachable. Database connectivity and service health should be checked separately.

# 🗁 Asynchronous Configuration Pattern

Some NestJS modules need configuration before they can initialize.

For example:

* TypeORM.
* Mongoose.
* Redis clients.
* JWT modules.
* Mailer modules.
* BullMQ.

These integrations commonly provide `forRootAsync()`.

Example with TypeORM:

```typescript
TypeOrmModule.forRootAsync({
  inject: [
    ConfigService,
  ],

  useFactory: (
    configService: ConfigService,
  ) => ({
    type: 'postgres',

    host: configService.getOrThrow<string>(
      'database.host',
    ),

    port: configService.get<number>(
      'database.port',
    ),

    username: configService.getOrThrow<string>(
      'database.username',
    ),

    password: configService.getOrThrow<string>(
      'database.password',
    ),

    database: configService.getOrThrow<string>(
      'database.database',
    ),

    autoLoadEntities: true,
    synchronize: false,
  }),
});
```

The module waits for the factory to produce its configuration.

This allows configuration values to be injected through NestJS dependency injection.

# 🗁 Using registerAs with forRootAsync

A namespaced configuration factory can also be injected into an asynchronous module registration.

Example:

```typescript
TypeOrmModule.forRootAsync({
  imports: [
    ConfigModule,
  ],

  inject: [
    databaseConfig.KEY,
  ],

  useFactory: (
    database: ConfigType<typeof databaseConfig>,
  ) => ({
    type: 'postgres',
    host: database.host,
    port: database.port,
    username: database.username,
    password: database.password,
    database: database.database,
    autoLoadEntities: true,
    synchronize: false,
  }),
});
```

This avoids repeatedly accessing configuration values through string keys.

It also makes the module's configuration dependency explicit.

# 🗁 Feature-Based Configuration Pattern

In a modular application, different feature modules may need different configuration domains.

For example:

```text
src/
├── app.module.ts
├── config/
│   ├── app.config.ts
│   ├── database.config.ts
│   ├── auth.config.ts
│   └── mail.config.ts
├── auth/
│   ├── auth.module.ts
│   └── auth.service.ts
├── users/
│   ├── users.module.ts
│   └── users.service.ts
└── mail/
    ├── mail.module.ts
    └── mail.service.ts
```

The AuthModule should depend on authentication configuration.

The MailModule should depend on mail configuration.

The DatabaseModule should depend on database configuration.

This keeps module responsibilities separate.

For example:

```typescript
@Injectable()
export class AuthService {
  constructor(
    @Inject(authConfig.KEY)
    private readonly auth:
      ConfigType<typeof authConfig>,
  ) {}

  getTokenExpiration() {
    return this.auth.accessTokenExpiresIn;
  }
}
```

Feature-based configuration works especially well when combined with NestJS modules and dependency injection.

# 🗁 Configuration Facade Pattern

A configuration facade provides a focused service for accessing application configuration.

Instead of injecting `ConfigService` into many application services, you can create a dedicated configuration provider.

Example:

`config/app-settings.service.ts`

```typescript
import {
  Injectable,
} from '@nestjs/common';

import {
  ConfigService,
} from '@nestjs/config';

@Injectable()
export class AppSettingsService {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  get port(): number {
    return this.configService.getOrThrow<number>(
      'app.port',
    );
  }

  get environment(): string {
    return this.configService.getOrThrow<string>(
      'app.environment',
    );
  }

  get appName(): string {
    return this.configService.getOrThrow<string>(
      'app.name',
    );
  }
}
```

Register it in a module:

```typescript
@Module({
  providers: [
    AppSettingsService,
  ],
  exports: [
    AppSettingsService,
  ],
})
export class AppConfigModule {}
```

Other providers can inject `AppSettingsService`.

```typescript
constructor(
  private readonly appSettings: AppSettingsService,
) {}
```

This can be useful when an application wants a stable configuration API independent of the underlying configuration package.

However, avoid creating unnecessary wrapper services when direct `ConfigService` injection is already clear and sufficient.

# 🗁 Configuration and Dependency Inversion

Application services should depend on abstractions and stable application interfaces rather than scattered environment variables.

For example, a mail service should not directly read SMTP environment variables throughout its business logic.

Instead, inject a mail configuration provider:

```typescript
@Injectable()
export class MailService {
  constructor(
    @Inject(mailConfig.KEY)
    private readonly config:
      ConfigType<typeof mailConfig>,
  ) {}

  sendMail() {
    const host = this.config.host;
    const port = this.config.port;

    // Mail delivery logic
  }
}
```

The service depends on a structured configuration object.

This keeps configuration concerns separate from the actual business operation.

# 🗁 Testing Configuration-Dependent Providers

Providers that depend on configuration should be tested with controlled values.

Example:

```typescript
describe('AppSettingsService', () => {
  let service: AppSettingsService;

  const configService = {
    getOrThrow: jest.fn((key: string) => {
      const values: Record<string, unknown> = {
        'app.port': 3000,
        'app.environment': 'test',
        'app.name': 'Test API',
      };

      if (!(key in values)) {
        throw new Error(`Missing configuration: ${key}`);
      }

      return values[key];
    }),
  };

  beforeEach(async () => {
    const module = await Test.createTestingModule({
      providers: [
        AppSettingsService,
        {
          provide: ConfigService,
          useValue: configService,
        },
      ],
    }).compile();

    service = module.get<AppSettingsService>(
      AppSettingsService,
    );
  });

  it('should return the configured port', () => {
    expect(service.port).toBe(3000);
  });

  it('should return the configured environment', () => {
    expect(service.environment).toBe('test');
  });
});
```

This makes tests independent of the developer's local `.env` file.

For namespaced configuration injection, provide the corresponding namespace token in the testing module.

# 🗁 Configuration Anti-Patterns

**Scattered process.env access**

```typescript
const secret = process.env.JWT_SECRET;
```

Repeated throughout application services, this creates inconsistent configuration handling.

Prefer centralized configuration.

**One giant configuration file**

Combining every application setting into one enormous factory makes it harder to maintain.

Prefer domain-based configuration.

**Hardcoded production secrets**

Never commit production credentials or use predictable secret defaults.

**Unchecked numeric conversion**

```typescript
const port = Number(process.env.PORT);
```

This can produce `NaN` when the input is invalid.

Validate configuration before using it.

**Duplicated configuration registration**

Registering global configuration repeatedly across unrelated modules creates unnecessary complexity.

**Exposing configuration through controllers**

Never expose internal credentials or secrets through public endpoints.

**Overengineering configuration wrappers**

A dedicated facade can be useful, but unnecessary abstraction makes simple configuration harder to understand.

# 🗁 Recommended Configuration Architecture

A practical configuration architecture for a medium-to-large NestJS application can look like this:

```text
src/
├── config/
│   ├── config.module.ts
│   ├── app.config.ts
│   ├── database.config.ts
│   ├── auth.config.ts
│   ├── redis.config.ts
│   ├── mail.config.ts
│   └── validation.ts
│
├── database/
│   └── database.module.ts
│
├── auth/
│   └── auth.module.ts
│
├── mail/
│   └── mail.module.ts
│
├── users/
│   └── users.module.ts
│
├── app.module.ts
└── main.ts
```

The responsibilities are separated:

| Component | Responsibility |
| --- | --- |
| `ConfigModule` | Loads and provides configuration |
| Configuration factories | Organize and transform settings |
| Validation schema | Verifies environment values |
| Feature modules | Consume relevant configuration |
| `ConfigService` | Provides centralized configuration access |
| Settings providers | Optionally expose focused configuration APIs |

This structure scales without making configuration management overly complicated.

# 🗁 Best Practices

* Centralize configuration access.
* Organize settings by application domain.
* Use `registerAs()` for namespaced configuration.
* Prefer typed configuration injection when appropriate.
* Validate environment variables during startup.
* Use `forRootAsync()` for modules that require injected configuration.
* Keep environment-specific values outside source code.
* Avoid direct `process.env` access throughout business services.
* Keep configuration modules focused.
* Use secret managers for sensitive production values.
* Mock configuration dependencies in unit tests.
* Avoid unnecessary configuration abstractions.
* Keep application configuration separate from business logic.

# 🗁 Key Takeaways

* Configuration patterns improve the organization and maintainability of application settings.
* Configuration factories transform environment variables into structured objects.
* Domain-based configuration separates unrelated application concerns.
* Namespaces organize values under meaningful keys.
* `ConfigType` provides TypeScript type inference for configuration factories.
* Namespaced configuration can be injected through provider tokens.
* Configuration modules centralize initialization.
* Environment-based configuration supports multiple deployment stages.
* Validation ensures configuration is valid before startup.
* `forRootAsync()` supports dependency-injected module configuration.
* Feature modules should consume only the configuration they need.
* Configuration facades can provide a stable application-facing API.
* Configuration dependencies should be easy to replace during testing.

# 🗁 Practice Exercises

* Create a dedicated configuration directory.
* Create application, database, authentication, and Redis configuration factories.
* Register each factory using `registerAs()`.
* Configure `ConfigModule` globally.
* Create a dedicated configuration module.
* Add Joi validation for required environment variables.
* Use `ConfigType` for typed configuration injection.
* Inject database configuration into a database module.
* Configure TypeORM using `forRootAsync()`.
* Create a feature module that consumes only its relevant configuration.
* Implement a small configuration facade.
* Write unit tests using mocked configuration providers.
* Create separate development, testing, and production configuration files.
* Review the project for scattered `process.env` access.
* Design a configuration architecture for a production-ready NestJS application.

The objective is to build a configuration architecture that remains organized, testable, secure, and maintainable as a NestJS application grows.
