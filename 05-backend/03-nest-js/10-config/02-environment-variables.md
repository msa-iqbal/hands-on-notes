# NestJS Environment Variables

Environment variables are external configuration values supplied to an application when it runs.

They allow an application to change its behavior without modifying its source code.

In NestJS applications, environment variables are commonly used to configure:

* Application ports and hostnames.
* Database connections.
* Authentication secrets.
* JWT expiration settings.
* Redis connections.
* External API credentials.
* Logging levels.
* Application environments.
* Feature flags.
* Deployment-specific options.

NestJS uses the `@nestjs/config` package to load, organize, validate, and access environment variables.

This document focuses on environment variable management, environment-specific files, type conversion, validation, and secure configuration practices.

# 🗁 Understanding Environment Variables

An environment variable is a key-value pair available to a running process.

Example:

```env
NODE_ENV=development
PORT=3000
APP_NAME=My NestJS API
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=app_dev
```

The variable name is the key, and the value is the associated configuration.

Node.js provides access through `process.env`.

```typescript
console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
```

Environment variables are generally represented as strings.

For example:

```typescript
const port = process.env.PORT;

console.log(typeof port);
```

Output:

```text
string
```

Even numeric and boolean-looking values are strings until explicitly converted.

# 🗁 Why Use Environment Variables?

Consider an application deployed in three environments:

| Setting | Development | Testing | Production |
| --- | --- | --- | --- |
| `NODE_ENV` | development | test | production |
| `PORT` | 3000 | 3001 | 8080 |
| `DATABASE_NAME` | app_dev | app_test | app_prod |
| `LOG_LEVEL` | debug | warn | info |

The same application source code can run in all three environments.

Only the external configuration changes.

This provides:

* Environment independence.
* Easier deployment.
* Centralized configuration.
* Better secret management.
* Simpler automated testing.
* Reduced hardcoding.
* More predictable application behavior.

# 🗁 Accessing Environment Variables in Node.js

Node.js exposes environment variables through `process.env`.

```typescript
const environment = process.env.NODE_ENV;

const port = process.env.PORT;

console.log({
  environment,
  port,
});
```

You can provide a fallback value:

```typescript
const port = process.env.PORT || '3000';
```

However, this expression returns a string.

For numeric configuration, convert the value:

```typescript
const port = Number(
  process.env.PORT ?? 3000,
);
```

For important settings, validate the value rather than relying on conversion alone.

# 🗁 Creating a .env File

A `.env` file stores environment variables in a simple key-value format.

Create it in the project root:

```env
NODE_ENV=development

PORT=3000
HOST=localhost

APP_NAME=My NestJS API
APP_VERSION=1.0.0

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=local_password
DATABASE_NAME=my_database
```

The application can load this file using `@nestjs/config`.

Install the package:

```bash
npm install @nestjs/config
```

Configure it in `app.module.ts`:

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  ConfigModule,
} from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

NestJS loads the `.env` file during configuration initialization.

# 🗁 Understanding process.env and ConfigService

There are two common ways to access environment variables.

Direct Node.js access:

```typescript
const databaseHost =
  process.env.DATABASE_HOST;
```

NestJS configuration access:

```typescript
const databaseHost =
  this.configService.get('DATABASE_HOST');
```

`process.env` is provided by Node.js.

`ConfigService` is provided by NestJS's configuration package.

For NestJS applications, prefer `ConfigService` in application providers because it provides centralized configuration access and works with custom configuration factories.

Direct access to `process.env` is still useful in configuration factories and early bootstrap or initialization code.

Avoid scattering direct environment variable access throughout business logic.

# 🗁 Injecting ConfigService

Inject `ConfigService` into a service using NestJS dependency injection.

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

  getApplicationInfo() {
    return {
      name: this.configService.get('APP_NAME'),
      environment: this.configService.get('NODE_ENV'),
      port: this.configService.get('PORT'),
    };
  }
}
```

Because `ConfigModule` was registered globally, the service can inject `ConfigService` without importing `ConfigModule` into its feature module.

# 🗁 Understanding Environment Variable Types

Environment variables are strings, so values must be converted before being used as other types.

Common conversions include:

| Desired type | Conversion |
| --- | --- |
| Number | `Number(value)` |
| Integer | `Number.parseInt(value, 10)` |
| Floating-point number | `Number.parseFloat(value)` |
| Boolean | Explicit string comparison |
| Array | `value.split(',')` |
| JSON object | `JSON.parse(value)` |

Example:

```typescript
const port = Number(
  process.env.PORT,
);

const debug =
  process.env.DEBUG === 'true';

const allowedOrigins =
  process.env.ALLOWED_ORIGINS?.split(',') ?? [];
```

Avoid this common mistake:

```typescript
const debug = Boolean(
  process.env.DEBUG,
);
```

The string `"false"` is truthy in JavaScript, so this expression produces `true`.

Use explicit parsing instead:

```typescript
const debug =
  process.env.DEBUG === 'true';
```

For complex values, validate the expected format before using them.

# 🗁 Parsing Numeric Environment Variables

A numeric environment variable should be converted and checked.

```typescript
function parsePort(value: string | undefined): number {
  if (!value) {
    return 3000;
  }

  const port = Number(value);

  if (
    !Number.isInteger(port) ||
    port < 1 ||
    port > 65535
  ) {
    throw new Error('Invalid PORT value');
  }

  return port;
}

const port = parsePort(
  process.env.PORT,
);
```

This prevents invalid values from silently reaching server initialization.

The valid TCP/UDP port range is 0 through 65535, but application server ports normally use a positive port number. Port zero has special operating-system behavior and is generally not used as a fixed production port.

# 🗁 Parsing Boolean Environment Variables

Boolean environment variables require explicit interpretation.

A simple implementation:

```typescript
function parseBoolean(
  value: string | undefined,
  defaultValue = false,
): boolean {
  if (value === undefined) {
    return defaultValue;
  }

  if (value === 'true') {
    return true;
  }

  if (value === 'false') {
    return false;
  }

  throw new Error(
    `Invalid boolean value: ${value}`,
  );
}
```

Usage:

```typescript
const enableSwagger = parseBoolean(
  process.env.ENABLE_SWAGGER,
  false,
);
```

This is more reliable than converting arbitrary strings using `Boolean()`.

# 🗁 Managing Multiple Environment Files

A project may use different environment files for different stages.

Example:

```text
project/
├── .env
├── .env.development
├── .env.test
├── .env.production
├── .env.example
├── src/
└── package.json
```

Each file can contain environment-specific values.

Development:

```env
NODE_ENV=development
PORT=3000
DATABASE_NAME=app_dev
```

Testing:

```env
NODE_ENV=test
PORT=3001
DATABASE_NAME=app_test
```

Production:

```env
NODE_ENV=production
PORT=8080
DATABASE_NAME=app_prod
```

Register multiple environment files:

```typescript
ConfigModule.forRoot({
  envFilePath: [
    '.env.development.local',
    '.env.development',
    '.env',
  ],
});
```

NestJS checks the files in the configured order.

When the same variable appears in multiple files, the first matching file takes precedence among those files.

Values already supplied through `process.env` take precedence over environment-file values by default.

# 🗁 Selecting an Environment File Dynamically

You can select an environment file based on `NODE_ENV`.

```typescript
ConfigModule.forRoot({
  envFilePath: `.env.${process.env.NODE_ENV}`,
});
```

For example:

```env
NODE_ENV=development
```

The application loads:

```text
.env.development
```

However, `NODE_ENV` must already be available to the process before configuration initialization.

For example, using a package script:

```json
{
  "scripts": {
    "start:dev": "NODE_ENV=development nest start --watch",
    "start:prod": "NODE_ENV=production node dist/main.js"
  }
}
```

These scripts use Unix-style environment variable assignment.

For cross-platform projects, use a compatible environment variable tool such as `cross-env`, or configure environment variables through the deployment platform.

Install `cross-env`:

```bash
npm install --save-dev cross-env
```

Update the scripts:

```json
{
  "scripts": {
    "start:dev": "cross-env NODE_ENV=development nest start --watch",
    "start:prod": "cross-env NODE_ENV=production node dist/main.js"
  }
}
```

# 🗁 Understanding Environment Variable Precedence

Configuration may come from several sources:

* Variables already supplied by the operating environment.
* Environment files.
* Custom configuration factories.
* Application defaults.

For `ConfigModule.forRoot()`, existing `process.env` values take precedence over environment-file values by default.

For example, suppose the deployment environment provides:

```env
PORT=8080
```

And `.env` contains:

```env
PORT=3000
```

The externally supplied value is used:

```text
PORT=8080
```

This is useful because deployment infrastructure can override local development configuration without changing the application's files.

# 🗁 Creating an .env.example File

A `.env.example` file documents the environment variables required by the application.

Example:

```env
NODE_ENV=development

PORT=3000
HOST=localhost

APP_NAME=My NestJS API

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=replace_me
DATABASE_NAME=my_database

JWT_SECRET=replace_with_a_secure_secret
JWT_EXPIRES_IN=15m
```

The file should contain placeholders rather than real credentials.

New developers can create their own `.env` file from it.

```bash
cp .env.example .env
```

This is a common workflow for collaborative projects.

# 🗁 Ignoring Environment Files in Git

Real environment files should not normally be committed to version control.

Add the following rules to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

This ignores `.env` files while allowing `.env.example` to be committed.

If a secret has already been committed, deleting the file in a later commit does not remove the secret from Git history.

Rotate the exposed credential and address the repository history as necessary.

# 🗁 Using Environment Variables in Configuration Factories

For larger applications, organize environment variables into configuration factories.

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

Register it:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  load: [
    appConfig,
  ],
});
```

Access the configuration:

```typescript
const port = this.configService.get<number>(
  'app.port',
);
```

Configuration factories provide a useful place to convert environment variables into structured runtime settings.

# 🗁 Using Environment Variables in main.ts

The bootstrap process often needs configuration values before the HTTP server starts.

Example:

```typescript
import {
  NestFactory,
} from '@nestjs/core';

import {
  ConfigService,
} from '@nestjs/config';

import {
  AppModule,
} from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(
    AppModule,
  );

  const configService =
    app.get(ConfigService);

  const port = configService.getOrThrow<number>(
    'app.port',
  );

  await app.listen(port);
}

bootstrap();
```

The application starts using the configured port.

If the port is required, validate and convert it before this stage so the runtime value is genuinely numeric.

# 🗁 Using Environment Variables for Database Connections

Database connection details should be externalized.

Example:

```env
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_USER=postgres
DATABASE_PASSWORD=secret
DATABASE_NAME=my_database
```

A configuration factory can organize these values:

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

A database module can then consume these settings through `ConfigService`.

This keeps database credentials out of application business logic.

# 🗁 Using Environment Variables for Authentication

Authentication systems frequently require secrets and token settings.

Example:

```env
JWT_SECRET=replace_with_a_secure_random_secret
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
```

Access these settings through configuration:

```typescript
const jwtSecret =
  this.configService.getOrThrow<string>(
    'auth.jwtSecret',
  );

const jwtExpiresIn =
  this.configService.get<string>(
    'auth.jwtExpiresIn',
    '15m',
  );
```

Use a securely generated secret with sufficient entropy.

Keep production secrets outside source control and use an appropriate secret-management system.

Do not use development secrets in production.

# 🗁 Environment Variables in Deployment Platforms

Production applications commonly receive environment variables from their execution environment.

Examples include:

* Docker container environment settings.
* Kubernetes ConfigMaps and Secrets.
* Cloud application configuration.
* CI/CD deployment variables.
* Managed hosting environment settings.
* Dedicated secret managers.

A Docker Compose service might define:

```yaml
services:
  api:
    build: .
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_HOST: database
      DATABASE_PORT: 5432
```

For sensitive values, prefer a secure secret mechanism instead of embedding credentials directly in deployment files.

The application continues using `process.env` or `ConfigService` regardless of where the values originate.

# 🗁 Environment Variables and Configuration Validation

Environment variables are external input.

They can be missing, incorrectly formatted, or inconsistent.

For example:

```env
PORT=not-a-number
DATABASE_PORT=-100
ENABLE_CACHE=maybe
```

An application should validate important configuration values during startup.

NestJS supports configuration validation through the `validationSchema` and `validate` options.

These validation approaches are covered in the next document.

# 🗁 Environment Variables and Security

Environment variables are a useful configuration mechanism, but they are not automatically a complete secrets-management solution.

Depending on the execution environment, environment values may be accessible through process inspection, debugging tools, crash reports, or deployment metadata.

Follow these practices:

* Never commit real credentials.
* Use a dedicated secret manager for sensitive production values when available.
* Restrict access to deployment configuration.
* Avoid logging environment variables.
* Never return secrets from API endpoints.
* Rotate compromised credentials.
* Use different credentials for different environments.
* Limit the permissions associated with application credentials.
* Avoid placing secrets in command-line arguments where process listings may expose them.
* Keep `.env.example` free of real secrets.

# 🗁 Best Practices

* Use `ConfigService` for configuration access inside NestJS providers.
* Keep environment variables outside application source code.
* Use `.env` for local development.
* Maintain a safe `.env.example` file.
* Ignore real environment files in Git.
* Use separate settings for development, testing, and production.
* Understand configuration precedence.
* Convert strings into their intended runtime types.
* Validate required values during application startup.
* Avoid weak fallback values for secrets.
* Use structured configuration factories.
* Keep configuration names consistent and descriptive.
* Use deployment-provided variables in production.
* Keep sensitive configuration out of logs and API responses.

# 🗁 Key Takeaways

* Environment variables configure an application without modifying source code.
* Node.js exposes environment variables through `process.env`.
* Environment variables are strings by default.
* NestJS provides `ConfigService` for centralized configuration access.
* `ConfigModule.forRoot()` loads environment files.
* Multiple environment files can support different deployment stages.
* Existing process environment values take precedence over environment-file values by default.
* Configuration factories can convert and organize environment variables.
* `.env.example` documents required settings without exposing real secrets.
* `.gitignore` should exclude actual environment files.
* Production deployments commonly inject configuration externally.
* Configuration validation should happen before the application starts.

# 🗁 Practice Exercises

* Create a `.env` file for a NestJS application.
* Define application, database, and authentication variables.
* Load the environment file using `ConfigModule`.
* Access variables using `process.env`.
* Inject `ConfigService` into a service.
* Convert a port variable into a number.
* Parse boolean environment variables correctly.
* Create separate development, testing, and production environment files.
* Configure environment-file selection using `NODE_ENV`.
* Create a `.env.example` file.
* Configure `.gitignore` to exclude real environment files.
* Create an application configuration factory.
* Create a database configuration namespace.
* Use environment variables during application bootstrap.
* Configure a Docker service with environment variables.
* Test how missing and invalid environment variables affect startup.

The objective is to manage environment-specific settings reliably while keeping application code portable, secure, and maintainable.
