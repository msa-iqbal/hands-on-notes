# NestJS Configuration

Configuration management is the process of defining and managing application settings that control how software behaves in different environments.

A backend application usually needs configuration values such as:

* Application port.
* Database connection details.
* API keys.
* Authentication secrets.
* JWT expiration times.
* Redis connection settings.
* External service URLs.
* Logging levels.
* Feature flags.
* Environment-specific options.

Hardcoding these values directly into application source code makes applications difficult to maintain and deploy.

NestJS provides the `@nestjs/config` package to manage application configuration through environment variables, configuration files, custom configuration factories, and dependency injection.

# 🗁 Why Configuration Management Matters

Consider an application that connects to a database.

A development environment might use:

```text
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=app_dev
```

A production environment might use:

```text
DATABASE_HOST=production-db.example.com
DATABASE_PORT=5432
DATABASE_NAME=app_production
```

The application code should remain the same.

Only the configuration values should change.

This separation provides several advantages:

* Different settings for development, testing, and production.
* Easier deployment across environments.
* Better secret management.
* Centralized configuration access.
* Improved maintainability.
* Easier automated testing.
* Reduced hardcoding.

# 🗁 Understanding Environment Variables

Environment variables are key-value pairs provided to a running process by its operating environment.

Example:

```env
PORT=3000
NODE_ENV=development

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=app_dev
```

Node.js provides access to environment variables through:

```typescript
process.env.PORT
```

Example:

```typescript
const port = process.env.PORT || 3000;

console.log(port);
```

Environment variables are exposed as strings, even when their values represent numbers or booleans.

For example:

```typescript
console.log(typeof process.env.PORT);
```

The result is:

```text
string
```

Convert and validate environment values before using them as numbers, booleans, or other types.

# 🗁 Installing the Configuration Package

NestJS provides a dedicated configuration package.

Install it:

```bash
npm install @nestjs/config
```

The package provides:

* `ConfigModule`
* `ConfigService`
* Environment file loading.
* Configuration namespaces.
* Custom configuration factories.
* Configuration validation.
* Dependency injection support.

# 🗁 Understanding ConfigModule

`ConfigModule` is the main module responsible for loading and managing application configuration.

Import it into the root application module.

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  ConfigModule,
} from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot(),
  ],
})
export class AppModule {}
```

By default, `ConfigModule.forRoot()` loads environment variables from a `.env` file in the application root directory when available.

It also makes the loaded configuration available through `ConfigService` in the module that imports it.

# 🗁 Creating an Environment File

Create a `.env` file in the project root.

```env
PORT=3000
NODE_ENV=development

APP_NAME=My NestJS API
APP_VERSION=1.0.0

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=secret
DATABASE_NAME=my_database
```

The application can load these values through `ConfigModule`.

Keep environment files containing real secrets out of version control.

A `.env.example` file can document the required variables using safe placeholder values.

# 🗁 Accessing Configuration with ConfigService

`ConfigService` provides access to configuration values through dependency injection.

Example:

```typescript
import {
  Injectable,
} from '@nestjs/common';

import {
  ConfigService,
} from '@nestjs/config';

@Injectable()
export class AppService {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  getAppConfig() {
    return {
      port: this.configService.get('PORT'),
      environment: this.configService.get('NODE_ENV'),
    };
  }
}
```

The `get()` method retrieves a configuration value using its key.

Example:

```typescript
const port = this.configService.get('PORT');
```

If the requested key does not exist, the method returns `undefined` unless a default value is supplied.

# 🗁 Providing Default Configuration Values

A default value can be supplied as the second argument to `get()`.

```typescript
const port = this.configService.get(
  'PORT',
  3000,
);
```

If `PORT` is unavailable, the application uses `3000`.

You can also provide a default value when configuring the application:

```typescript
ConfigModule.forRoot({
  load: [
    () => ({
      port: Number(process.env.PORT) || 3000,
    }),
  ],
});
```

Defaults should be chosen deliberately.

For security-sensitive values, silently using a placeholder or weak default can create serious deployment problems.

# 🗁 Making ConfigModule Global

Without global registration, modules generally need access to `ConfigModule` through their import relationships.

You can register it globally:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
});
```

Example:

```typescript
@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

Now `ConfigService` can be injected into providers across the application without repeatedly importing `ConfigModule`.

Global registration is useful for centralized application configuration.

# 🗁 Using ConfigService in Controllers

`ConfigService` can also be injected into controllers.

```typescript
import {
  Controller,
  Get,
} from '@nestjs/common';

import {
  ConfigService,
} from '@nestjs/config';

@Controller('config')
export class ConfigController {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  @Get()
  getConfig() {
    return {
      appName: this.configService.get('APP_NAME'),
      environment: this.configService.get('NODE_ENV'),
    };
  }
}
```

Only expose configuration values that are intentionally public.

Never return database passwords, private keys, authentication secrets, or other sensitive configuration through an API endpoint.

# 🗁 Using Typed Configuration Values

`ConfigService` supports generic type arguments.

Example:

```typescript
const port = this.configService.get<number>('PORT');
```

This provides a TypeScript type annotation, but it does not automatically convert the environment variable from a string into a number.

For example:

```typescript
const port = this.configService.get<number>('PORT');
```

The actual runtime value may still be a string.

Use explicit parsing or validated configuration:

```typescript
const port = Number(
  this.configService.get('PORT'),
);
```

For important configuration values, validate them during application startup rather than relying on unchecked conversions.

# 🗁 Understanding ConfigService.getOrThrow()

`ConfigService` provides `getOrThrow()` for configuration values that must exist.

Example:

```typescript
const databaseHost =
  this.configService.getOrThrow<string>(
    'DATABASE_HOST',
  );
```

If the key is missing, the method throws an error instead of returning `undefined`.

This is useful for required configuration values such as:

* Database hosts.
* Authentication secrets.
* External service credentials.
* Required application settings.

It ensures that missing configuration is detected early.

# 🗁 Loading Multiple Environment Files

A project may maintain separate environment files.

Example:

```text
.env
.env.development
.env.production
.env.test
```

NestJS supports multiple environment file paths.

```typescript
ConfigModule.forRoot({
  envFilePath: [
    '.env.development.local',
    '.env.development',
    '.env',
  ],
});
```

NestJS checks the configured files in order.

When the same variable exists in multiple files, the first matching environment file takes precedence among the loaded files.

Variables already present in `process.env` take precedence over values loaded from environment files by default.

This makes externally supplied deployment variables suitable for overriding local defaults.

# 🗁 Understanding Environment File Selection

An application can select an environment file based on `NODE_ENV`.

```typescript
ConfigModule.forRoot({
  envFilePath: `.env.${process.env.NODE_ENV}`,
});
```

For example:

```text
NODE_ENV=development
```

Loads:

```text
.env.development
```

However, the environment selector itself must be available before the configuration module is initialized.

In production, environment variables are often supplied directly by the hosting platform or deployment system instead of relying on a production `.env` file.

# 🗁 Creating Custom Configuration

For larger applications, storing every configuration value as an unrelated environment variable can become difficult to manage.

NestJS supports custom configuration factories through the `load` option.

Create:

`config/app.config.ts`

```typescript
export default () => ({
  app: {
    name: process.env.APP_NAME || 'My API',
    port: Number(process.env.PORT) || 3000,
    environment: process.env.NODE_ENV || 'development',
  },
});
```

Register the configuration:

```typescript
import {
  ConfigModule,
} from '@nestjs/config';

import appConfig from './config/app.config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [
        appConfig,
      ],
    }),
  ],
})
export class AppModule {}
```

The configuration values are now grouped under the `app` namespace.

Access them:

```typescript
const appName =
  this.configService.get('app.name');

const port =
  this.configService.get('app.port');
```

This makes configuration more organized and easier to understand.

# 🗁 Organizing Configuration by Domain

A larger application may have several configuration domains.

For example:

```text
src/
├── config/
│   ├── app.config.ts
│   ├── database.config.ts
│   ├── auth.config.ts
│   ├── redis.config.ts
│   └── mail.config.ts
├── app.module.ts
└── main.ts
```

Each file contains settings for a particular application concern.

Example:

`config/database.config.ts`

```typescript
export default () => ({
  database: {
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT || 5432),
    username: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD,
    database: process.env.DATABASE_NAME,
  },
});
```

Example:

`config/auth.config.ts`

```typescript
export default () => ({
  auth: {
    jwtSecret: process.env.JWT_SECRET,
    jwtExpiresIn: process.env.JWT_EXPIRES_IN || '15m',
  },
});
```

Register all configuration factories:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  load: [
    appConfig,
    databaseConfig,
    authConfig,
    redisConfig,
  ],
});
```

This structure separates configuration concerns and makes the application easier to maintain.

# 🗁 Accessing Nested Configuration

Custom configuration factories can return nested objects.

Example:

```typescript
export default () => ({
  database: {
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT || 5432),
  },
});
```

Access nested values using dot notation:

```typescript
const host = this.configService.get(
  'database.host',
);

const port = this.configService.get<number>(
  'database.port',
);
```

You can also use a typed configuration object when appropriate.

# 🗁 Understanding Configuration Namespaces

NestJS provides `registerAs()` to create named configuration namespaces.

Example:

`config/database.config.ts`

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

Register it:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  load: [
    databaseConfig,
  ],
});
```

Access the values through `ConfigService`:

```typescript
const host = this.configService.get(
  'database.host',
);
```

Namespaces help group related settings under a clear configuration identifier.

# 🗁 Using Configuration in the Bootstrap Process

Configuration is frequently needed when creating the NestJS application.

For example, the HTTP server port should come from configuration.

`main.ts`:

```typescript
import {
  NestFactory,
} from '@nestjs/core';

import {
  AppModule,
} from './app.module';

import {
  ConfigService,
} from '@nestjs/config';

async function bootstrap() {
  const app = await NestFactory.create(
    AppModule,
  );

  const configService =
    app.get(ConfigService);

  const port = configService.get<number>(
    'app.port',
    3000,
  );

  await app.listen(port);
}

bootstrap();
```

The application now uses its configured port.

This approach avoids hardcoding the server port in the bootstrap file.

# 🗁 Understanding Configuration in Feature Modules

Configuration can be consumed by feature modules and their providers.

For example, a database module may need database settings.

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  ConfigService,
} from '@nestjs/config';

@Module({})
export class DatabaseModule {
  constructor(
    private readonly configService: ConfigService,
  ) {}
}
```

In practice, configuration is usually injected into a provider responsible for creating the database connection.

For asynchronous third-party module registration, NestJS commonly provides `forRootAsync()` and a `useFactory` function.

Example:

```typescript
TypeOrmModule.forRootAsync({
  inject: [
    ConfigService,
  ],
  useFactory: (
    configService: ConfigService,
  ) => ({
    type: 'postgres',
    host: configService.getOrThrow('database.host'),
    port: configService.get<number>('database.port'),
    username: configService.getOrThrow('database.username'),
    password: configService.getOrThrow('database.password'),
    database: configService.getOrThrow('database.database'),
    autoLoadEntities: true,
    synchronize: false,
  }),
});
```

The database configuration is resolved through dependency injection before the database module initializes.

The example assumes the PostgreSQL TypeORM driver and the corresponding packages are installed.

# 🗁 Configuration and Secrets

Configuration values can contain sensitive information.

Examples include:

* Database passwords.
* JWT signing secrets.
* API credentials.
* SMTP passwords.
* Private keys.
* Third-party access tokens.

Use appropriate secret-management practices.

Important rules:

* Do not commit real secrets to Git.
* Add local environment files to `.gitignore`.
* Use deployment-platform environment variables or a dedicated secret manager.
* Avoid printing secrets in logs.
* Never expose secrets through public API responses.
* Rotate credentials when they are compromised.
* Use different secrets for different environments.

Example `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

This pattern ignores environment files while allowing a safe example file to be committed.

# 🗁 Understanding Configuration Caching

`ConfigModule.forRoot()` supports configuration caching.

```typescript
ConfigModule.forRoot({
  cache: true,
});
```

Caching can improve access performance for environment variables by avoiding repeated lookups.

It is useful when configuration values are accessed frequently.

Caching does not replace configuration validation or secure secret management.

# 🗁 Configuration Best Practices

* Keep configuration separate from application business logic.
* Use `ConfigService` instead of accessing `process.env` throughout services.
* Group related settings into configuration files.
* Use namespaces for larger applications.
* Validate required configuration during startup.
* Convert environment variables into appropriate runtime types.
* Provide safe defaults only where they make sense.
* Use `getOrThrow()` for required values.
* Keep secrets out of source control.
* Use separate configuration values for different environments.
* Avoid exposing internal configuration through APIs.
* Use asynchronous module registration when third-party modules depend on configuration.
* Keep configuration factories focused and predictable.

# 🗁 Key Takeaways

* Configuration management separates application settings from source code.
* Environment variables provide runtime configuration.
* `@nestjs/config` provides centralized configuration management.
* `ConfigModule.forRoot()` initializes configuration.
* `ConfigService` retrieves configuration values through dependency injection.
* `isGlobal: true` makes the configuration module globally available.
* Custom configuration factories organize settings into structured objects.
* `registerAs()` creates named configuration namespaces.
* `getOrThrow()` ensures required configuration values exist.
* Environment variables are strings and may require conversion.
* Secrets should be managed outside source control.
* Configuration should be validated before the application starts.

# 🗁 Practice Exercises

* Install `@nestjs/config`.
* Create a `.env` file.
* Load environment variables using `ConfigModule.forRoot()`.
* Inject `ConfigService` into a service.
* Read the application port from configuration.
* Add default values for optional settings.
* Use `getOrThrow()` for required settings.
* Create development and production environment files.
* Create separate configuration factories for the application and database.
* Organize configuration using `registerAs()`.
* Access nested configuration values.
* Use configuration in `main.ts`.
* Configure a database module using `forRootAsync()`.
* Create a `.env.example` file.
* Ensure real secrets are excluded from version control.

The objective is to build a centralized, maintainable configuration system that supports multiple environments and secure application deployment.
