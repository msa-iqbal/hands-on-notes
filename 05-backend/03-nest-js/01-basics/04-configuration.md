# NestJS Configuration

Configuration is an essential part of every backend application.

A NestJS application needs configuration values to connect to databases, configure authentication, communicate with external services, control application behavior, and manage different deployment environments.

Examples include:

* Application port.
* Database connection URL.
* JWT secret.
* Redis connection details.
* Email provider credentials.
* CORS origins.
* Logging levels.
* External API keys.

Hardcoding these values directly into source code makes applications difficult to maintain and deploy securely.

NestJS provides the `@nestjs/config` package to manage application configuration through environment variables and configuration files.

This package is built around the popular `dotenv` library and integrates configuration management with NestJS dependency injection.

# 🗁 Understanding Application Configuration

Application configuration refers to the values that control how an application behaves in different environments.

For example, the same application may run in development, testing, staging, and production.

| Environment | Typical Configuration |
| --- | --- |
| Development | Local database, verbose logging |
| Testing | Test database, isolated services |
| Staging | Production-like infrastructure |
| Production | Production database, restricted logging |

The application source code should remain mostly unchanged across these environments.

Only the configuration values should differ.

For example:

```text
Development:
PORT=3000
DATABASE_URL=postgresql://localhost:5432/app_dev

Production:
PORT=8080
DATABASE_URL=postgresql://production-host:5432/app_prod
```

This separation makes deployment easier and reduces environment-specific code.

# 🗁 Installing the Configuration Package

Install the official NestJS configuration package:

```bash
npm install @nestjs/config
```

The package provides:

* Environment variable loading.
* `.env` file support.
* Configuration service.
* Configuration factories.
* Environment-specific configuration.
* Configuration validation.
* Integration with NestJS dependency injection.

# 🗁 Understanding Environment Variables

Environment variables are key-value pairs supplied to a running process.

They allow configuration values to be provided without hardcoding them into application source code.

Example:

```env
PORT=3000
NODE_ENV=development

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=my_app

JWT_SECRET=replace-with-a-secure-secret
```

Node.js exposes environment variables through `process.env`.

Example:

```typescript
const port = process.env.PORT;

console.log(port);
```

Environment variables are represented as strings.

For example:

```typescript
console.log(typeof process.env.PORT);
```

Even if the value is:

```env
PORT=3000
```

The resulting JavaScript value is a string:

```typescript
'3000'
```

Convert values explicitly when numeric or boolean types are required.

Example:

```typescript
const port = Number(process.env.PORT ?? 3000);

const isProduction = process.env.NODE_ENV === 'production';
```

Avoid relying on implicit type conversion.

# 🗁 Creating an `.env` File

An `.env` file stores environment-specific configuration values.

Create the file in the project root:

```text
my-nest-app/
├── src/
├── test/
├── .env
├── package.json
└── tsconfig.json
```

Example `.env`:

```env
PORT=3000
NODE_ENV=development

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=local-development-password
DATABASE_NAME=my_app

JWT_SECRET=local-development-secret
```

The `.env` file should generally not be committed to version control because it may contain credentials and other sensitive values.

Add it to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Create a `.env.example` file containing the required variable names and safe placeholder values:

```env
PORT=3000
NODE_ENV=development

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=your_database_user
DATABASE_PASSWORD=your_database_password
DATABASE_NAME=my_app

JWT_SECRET=replace-with-a-secure-secret
```

Commit `.env.example` so developers know which variables the application requires.

Never put actual production secrets in this example file.

# 🗁 Loading Environment Variables with `ConfigModule`

NestJS provides `ConfigModule` to load and access environment variables throughout the application.

Import `ConfigModule` into the root module.

Example `app.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot(),
  ],
})
export class AppModule {}
```

By default, `ConfigModule.forRoot()` loads the `.env` file from the project root and makes its values available through the configuration system.

You can now access the variables using `ConfigService`.

# 🗁 Making Configuration Global

Without global configuration, modules that need `ConfigService` must import `ConfigModule`.

You can avoid repeatedly importing it by setting `isGlobal: true`.

Example:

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

Now `ConfigService` can be injected into providers throughout the application without importing `ConfigModule` into every feature module.

Global configuration is convenient for application-wide settings.

However, use global modules intentionally. Not every application module needs access to every dependency.

# 🗁 Accessing Configuration with `ConfigService`

`ConfigService` provides an interface for reading configuration values.

Example:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class AppService {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  getPort(): number {
    return this.configService.get<number>('PORT', 3000);
  }
}
```

The `get()` method accepts:

* A configuration key.
* An optional default value.

Example:

```typescript
const port = this.configService.get<number>('PORT', 3000);
```

The second argument is returned when the configuration key is unavailable.

Important: `get<number>()` provides a TypeScript type annotation; it does not automatically convert an environment variable string into a number.

Use explicit conversion or validated configuration when a numeric value is required.

Example:

```typescript
const port = Number(
  this.configService.get<string>('PORT') ?? 3000,
);
```

For required configuration, you can use `getOrThrow()`:

```typescript
const databaseUrl = this.configService.getOrThrow<string>(
  'DATABASE_URL',
);
```

This throws an error if the configuration key is missing.

# 🗁 Injecting `ConfigService` into Providers

Configuration is commonly injected into services that need environment-specific values.

Example:

```typescript
import { Injectable } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';

@Injectable()
export class DatabaseService {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  getConnectionOptions() {
    return {
      host: this.configService.get<string>('DATABASE_HOST'),
      port: Number(
        this.configService.get<string>('DATABASE_PORT') ?? 5432,
      ),
      database: this.configService.get<string>('DATABASE_NAME'),
    };
  }
}
```

This example demonstrates accessing database settings. A real application would pass the resulting options to its database integration.

Avoid scattering direct `process.env` access throughout business logic.

Centralizing configuration access makes the application easier to test and maintain.

# 🗁 Configuring Environment File Paths

By default, NestJS searches for a `.env` file in the project root.

You can specify a different file or multiple environment files using `envFilePath`.

Example:

```typescript
ConfigModule.forRoot({
  envFilePath: '.env.development',
});
```

You can also provide multiple paths:

```typescript
ConfigModule.forRoot({
  envFilePath: [
    '.env.local',
    '.env',
  ],
});
```

When multiple files are provided, the first file containing a particular variable takes precedence over later files.

Environment variables already present in `process.env` take precedence over values loaded from `.env` files by default.

This allows deployment platforms and container environments to override local configuration.

# 🗁 Environment-Specific Configuration

Different environments may require different configuration files.

For example:

```text
my-nest-app/
├── .env.development
├── .env.test
├── .env.production
└── src/
```

You can select a file based on `NODE_ENV`.

Example:

```typescript
ConfigModule.forRoot({
  envFilePath: `.env.${process.env.NODE_ENV || 'development'}`,
  isGlobal: true,
});
```

If `NODE_ENV` is `production`, NestJS attempts to load `.env.production`.

If it is `test`, it attempts to load `.env.test`.

In production, environment variables are often supplied directly by the hosting platform, container orchestrator, or secret-management system instead of relying on a deployed `.env` file.

# 🗁 Creating a Central Configuration File

For larger applications, managing every configuration value directly through `ConfigService.get()` can become difficult.

You can create dedicated configuration files that organize values by responsibility.

Example structure:

```text
src/
├── config/
│   ├── configuration.ts
│   ├── database.config.ts
│   ├── auth.config.ts
│   └── app.config.ts
│
├── app.module.ts
└── main.ts
```

A configuration factory is a function that returns a configuration object.

Example `configuration.ts`:

```typescript
export default () => ({
  app: {
    name: process.env.APP_NAME || 'My Application',
    port: Number(process.env.PORT) || 3000,
    environment: process.env.NODE_ENV || 'development',
  },

  database: {
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT) || 5432,
    name: process.env.DATABASE_NAME,
  },

  auth: {
    jwtSecret: process.env.JWT_SECRET,
  },
});
```

Register the configuration factory:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';
import configuration from './config/configuration';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [configuration],
    }),
  ],
})
export class AppModule {}
```

Now configuration values can be accessed using nested keys.

Example:

```typescript
const appName = this.configService.get<string>('app.name');

const port = this.configService.get<number>('app.port');

const databaseHost = this.configService.get<string>(
  'database.host',
);
```

Remember that TypeScript generics do not perform runtime conversion. Configuration factories should convert values to their intended types.

# 🗁 Separating Configuration by Domain

As the application grows, you can separate configuration into multiple factories.

Example `database.config.ts`:

```typescript
export default () => ({
  database: {
    host: process.env.DATABASE_HOST || 'localhost',
    port: Number(process.env.DATABASE_PORT) || 5432,
    username: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD,
    database: process.env.DATABASE_NAME,
  },
});
```

Example `auth.config.ts`:

```typescript
export default () => ({
  auth: {
    jwtSecret: process.env.JWT_SECRET,
    jwtExpiresIn: process.env.JWT_EXPIRES_IN || '15m',
  },
});
```

Register both factories:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

import databaseConfig from './config/database.config';
import authConfig from './config/auth.config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [
        databaseConfig,
        authConfig,
      ],
    }),
  ],
})
export class AppModule {}
```

This approach keeps configuration responsibilities organized.

# 🗁 Using `registerAs()` for Namespaced Configuration

NestJS supports `registerAs()` to create named configuration namespaces.

Example `database.config.ts`:

```typescript
import { registerAs } from '@nestjs/config';

export default registerAs('database', () => ({
  host: process.env.DATABASE_HOST || 'localhost',
  port: Number(process.env.DATABASE_PORT) || 5432,
  username: process.env.DATABASE_USER,
  password: process.env.DATABASE_PASSWORD,
  database: process.env.DATABASE_NAME,
}));
```

Register it:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

import databaseConfig from './config/database.config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [databaseConfig],
    }),
  ],
})
export class AppModule {}
```

Access its values:

```typescript
const databaseHost = this.configService.get<string>(
  'database.host',
);
```

You can also inject a namespaced configuration using `ConfigType` and `get()` or `getOrThrow()` with the registered namespace token.

Example:

```typescript
import { Inject, Injectable } from '@nestjs/common';
import { ConfigType } from '@nestjs/config';

import databaseConfig from './database.config';

@Injectable()
export class DatabaseService {
  constructor(
    @Inject(databaseConfig.KEY)
    private readonly database: ConfigType<typeof databaseConfig>,
  ) {}

  getConnectionOptions() {
    return this.database;
  }
}
```

This approach provides stronger TypeScript typing for namespaced configuration.

# 🗁 Configuration Validation

Configuration validation ensures that required values exist and have valid formats before the application starts.

Without validation, an application may start successfully with missing or invalid configuration and fail later when it attempts to use those values.

For example, the application may require:

* A valid port number.
* A database host.
* A database name.
* A sufficiently strong JWT secret.
* A valid environment name.

There are multiple ways to validate configuration.

One common approach uses Joi.

Install Joi:

```bash
npm install joi
```

Create `config.validation.ts`:

```typescript
import * as Joi from 'joi';

export const configurationSchema = Joi.object({
  NODE_ENV: Joi.string()
    .valid('development', 'test', 'production')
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

Register the schema:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

import { configurationSchema } from './config/config.validation';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      validationSchema: configurationSchema,
    }),
  ],
})
export class AppModule {}
```

If required configuration is missing or invalid, application initialization fails with a validation error.

This is preferable to allowing the application to operate with incomplete configuration.

The minimum JWT secret length above is an example policy. Choose secret-generation and key-management practices appropriate to the token algorithm and security requirements.

# 🗁 Custom Configuration Validation

You can also validate configuration using a custom validation function.

Example:

```typescript
function validateConfiguration(config: Record<string, unknown>) {
  const port = Number(config.PORT ?? 3000);

  if (!Number.isInteger(port) || port < 1 || port > 65535) {
    throw new Error('PORT must be a valid TCP port');
  }

  if (!config.DATABASE_HOST) {
    throw new Error('DATABASE_HOST is required');
  }

  if (!config.DATABASE_NAME) {
    throw new Error('DATABASE_NAME is required');
  }

  return {
    ...config,
    PORT: port,
  };
}
```

Register it:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  validate: validateConfiguration,
});
```

A custom validation function is useful when validation requires application-specific rules or transformations.

# 🗁 Using Configuration with `forRootAsync()`

Some NestJS integrations need configuration values before their modules can initialize.

For example, a database module may require a connection URL.

You can use `forRootAsync()` to provide configuration through dependency injection.

A simplified example with a database integration:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),

    TypeOrmModule.forRootAsync({
      inject: [ConfigService],

      useFactory: (configService: ConfigService) => ({
        type: 'postgres',
        host: configService.getOrThrow<string>('DATABASE_HOST'),
        port: Number(
          configService.get<string>('DATABASE_PORT') ?? 5432,
        ),
        username: configService.getOrThrow<string>('DATABASE_USER'),
        password: configService.getOrThrow<string>('DATABASE_PASSWORD'),
        database: configService.getOrThrow<string>('DATABASE_NAME'),
        autoLoadEntities: true,
        synchronize: false,
      }),
    }),
  ],
})
export class AppModule {}
```

This example requires the appropriate TypeORM integration and PostgreSQL driver packages to be installed and configured.

The important concept is that `forRootAsync()` allows a module to receive configuration through an asynchronous factory and dependency injection.

Use this pattern when a module's initialization depends on other providers or runtime configuration.

# 🗁 Configuration for Different Deployment Environments

A typical application uses different configuration values across environments.

**Development**

```env
NODE_ENV=development
PORT=3000
DATABASE_HOST=localhost
DATABASE_NAME=my_app_dev
```

**Testing**

```env
NODE_ENV=test
PORT=3001
DATABASE_HOST=localhost
DATABASE_NAME=my_app_test
```

**Production**

```env
NODE_ENV=production
PORT=8080
DATABASE_HOST=production-db.internal
DATABASE_NAME=my_app_prod
```

These examples illustrate different settings, not actual credentials.

Production secrets should be supplied through the deployment platform's secret-management facilities or another secure configuration provider.

Avoid storing production credentials in source control or embedding them into container images.

# 🗁 Configuration Security Best Practices

Configuration often contains sensitive information.

Follow these practices:

* Never commit real `.env` files containing secrets.
* Never hardcode database passwords or API keys in source code.
* Use secret-management services or deployment platform secrets.
* Validate required configuration during application startup.
* Use strong, randomly generated cryptographic secrets.
* Restrict access to production configuration.
* Avoid printing credentials in logs.
* Use different credentials for development, testing, and production.
* Rotate credentials when exposure is suspected or required by policy.
* Keep `.env.example` free from real secrets.
* Use least-privilege credentials for databases and external services.

Remember that environment variables are a configuration delivery mechanism, not a complete secret-management solution. Access to the process environment, diagnostic output, and deployment infrastructure must also be controlled.

# 🗁 Common Configuration Mistakes

**Hardcoding configuration values**

Hardcoded values make it difficult to deploy the same application across different environments.

**Committing `.env` files**

This can expose passwords, tokens, and API keys.

**Assuming environment variables are typed**

Environment variables are strings. Convert and validate them explicitly.

**Ignoring required configuration**

Missing database or authentication settings can cause runtime failures.

**Scattering `process.env` throughout the application**

This creates inconsistent configuration handling and makes testing harder.

**Using development defaults in production**

A local default database host or insecure placeholder secret should never silently become a production setting.

**Logging sensitive configuration**

Do not dump the entire configuration object into application logs.

**Overusing global configuration**

Global configuration is convenient, but modules should still have clear dependency boundaries.

# 🗁 Practical Example: Complete Configuration Setup

Consider the following project structure:

```text
src/
├── config/
│   ├── configuration.ts
│   └── config.validation.ts
│
├── app.module.ts
├── app.service.ts
└── main.ts
```

Create `.env`:

```env
NODE_ENV=development
PORT=3000

APP_NAME=Hands-on-Notes API

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=hands_on_notes

JWT_SECRET=replace-with-a-secure-random-secret
```

Create `configuration.ts`:

```typescript
export default () => ({
  app: {
    name: process.env.APP_NAME || 'NestJS Application',
    environment: process.env.NODE_ENV || 'development',
    port: Number(process.env.PORT) || 3000,
  },

  database: {
    host: process.env.DATABASE_HOST || 'localhost',
    port: Number(process.env.DATABASE_PORT) || 5432,
    name: process.env.DATABASE_NAME,
  },

  auth: {
    jwtSecret: process.env.JWT_SECRET,
  },
});
```

Create `config.validation.ts`:

```typescript
import * as Joi from 'joi';

export const configValidationSchema = Joi.object({
  NODE_ENV: Joi.string()
    .valid('development', 'test', 'production')
    .default('development'),

  PORT: Joi.number()
    .port()
    .default(3000),

  APP_NAME: Joi.string()
    .default('NestJS Application'),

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

Configure `app.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

import configuration from './config/configuration';
import { configValidationSchema } from './config/config.validation';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      load: [configuration],
      validationSchema: configValidationSchema,
      validationOptions: {
        abortEarly: false,
      },
    }),
  ],
})
export class AppModule {}
```

Configure `main.ts`:

```typescript
import { NestFactory } from '@nestjs/core';
import { ConfigService } from '@nestjs/config';

import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const configService = app.get(ConfigService);

  const port = configService.getOrThrow<number>('app.port');

  await app.listen(port);
}

bootstrap();
```

The `ConfigService` reads the application port from the registered configuration namespace.

The validation schema checks the environment variables before the application starts.

The configuration factory converts the numeric values into JavaScript numbers.

This creates a centralized configuration system that can be extended as the application grows.

# 🗁 Best Practices

* Use `@nestjs/config` for centralized configuration management.
* Keep environment-specific values outside application source code.
* Use `.env` files for local development when appropriate.
* Commit a safe `.env.example` file.
* Validate required environment variables during startup.
* Convert numeric and boolean values explicitly.
* Use configuration factories to organize related settings.
* Use namespaced configuration for larger applications.
* Inject `ConfigService` instead of repeatedly accessing `process.env`.
* Use `getOrThrow()` for required configuration.
* Use asynchronous module registration when integrations need injected configuration.
* Keep secrets out of logs and version control.
* Supply production configuration through secure deployment mechanisms.

# 🗁 Key Takeaways

* Configuration controls how an application behaves across environments.
* Environment variables separate deployment-specific values from source code.
* Node.js exposes environment variables through `process.env`.
* `@nestjs/config` provides centralized configuration management.
* `ConfigModule.forRoot()` initializes the configuration system.
* `isGlobal: true` makes `ConfigService` available throughout the application.
* `ConfigService` provides access to configuration values.
* Configuration factories organize settings into structured objects.
* `registerAs()` provides namespaced configuration.
* Joi or custom validation can verify configuration during startup.
* `forRootAsync()` supports dependency-injected module configuration.
* Production secrets should be managed securely outside source control.

# 🗁 Practice Exercises

* Install `@nestjs/config` in a NestJS application.
* Create a `.env` file in the project root.
* Add `PORT`, `NODE_ENV`, and `APP_NAME` variables.
* Create a `.env.example` file.
* Configure `ConfigModule` as a global module.
* Inject `ConfigService` into a service.
* Read the application port using `get()`.
* Read a required database setting using `getOrThrow()`.
* Create a configuration factory for application settings.
* Create separate database and authentication configuration factories.
* Add Joi validation for required environment variables.
* Test what happens when a required variable is missing.
* Configure a database integration using `forRootAsync()`.
* Verify that production secrets are not committed to Git.

The objective is to build a configuration system that is centralized, validated, environment-aware, and suitable for production deployment.
