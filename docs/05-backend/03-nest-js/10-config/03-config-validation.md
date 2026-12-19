# NestJS Configuration Validation

Configuration validation is the process of checking application configuration values before the application starts.

Backend applications depend on environment variables for settings such as:

* Application ports.
* Database connection details.
* Authentication secrets.
* API credentials.
* Redis configuration.
* External service URLs.
* Logging levels.
* Feature flags.

These values may be missing, incorrectly formatted, or outside their expected ranges.

Without validation, an application might start successfully but fail later when it tries to use invalid configuration.

NestJS supports configuration validation through the `@nestjs/config` package.

The package provides two primary approaches:

* `validationSchema`: Validate environment variables using a schema, commonly with Joi.
* `validate`: Validate and transform environment variables using a custom function.

Both approaches allow invalid configuration to be detected during application initialization.

# 🗁 Why Configuration Validation Matters

Consider this environment configuration:

```env
PORT=not-a-number
DATABASE_PORT=-500
DATABASE_HOST=
JWT_SECRET=
```

The application may encounter problems such as:

* Invalid server port.
* Failed database connection.
* Missing database hostname.
* Missing authentication secret.
* Unexpected runtime behavior.

Configuration validation detects these problems before the application starts accepting requests.

A reliable configuration system should:

* Verify required variables exist.
* Validate data types.
* Check numeric ranges.
* Validate accepted values.
* Apply appropriate defaults.
* Reject invalid configuration.
* Provide understandable error messages.

# 🗁 Understanding Validation During Startup

Configuration validation happens when NestJS initializes its configuration module.

```text
Application Startup
        |
        v
  Load Environment
     Variables
        |
        v
  Load .env Files
        |
        v
 Validate Configuration
        |
   +----+----+
   |         |
   v         v
 Valid     Invalid
   |         |
   v         v
 Continue   Throw Error
 Startup    Stop Startup
   |
   v
Initialize NestJS Application
```

If validation fails, the application should not continue with invalid settings.

This is especially important for production environments.

# 🗁 Installing Joi

Joi is a schema validation library that can validate environment variables.

Install Joi:

```bash
npm install joi
```

Joi provides a declarative way to describe expected configuration values.

Example:

```typescript
import Joi from 'joi';

const schema = Joi.object({
  PORT: Joi.number()
    .port()
    .default(3000),

  NODE_ENV: Joi.string()
    .valid(
      'development',
      'production',
      'test',
    )
    .default('development'),

  DATABASE_HOST: Joi.string()
    .required(),

  DATABASE_PORT: Joi.number()
    .port()
    .default(5432),

  DATABASE_NAME: Joi.string()
    .required(),
});
```

The schema defines which variables are expected and how they should be validated.

# 🗁 Using validationSchema

NestJS supports Joi validation through the `validationSchema` option of `ConfigModule.forRoot()`.

Example:

`app.module.ts`

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  ConfigModule,
} from '@nestjs/config';

import Joi from 'joi';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,

      validationSchema: Joi.object({
        NODE_ENV: Joi.string()
          .valid(
            'development',
            'production',
            'test',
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

        DATABASE_USER: Joi.string()
          .required(),

        DATABASE_PASSWORD: Joi.string()
          .required(),
      }),
    }),
  ],
})
export class AppModule {}
```

When NestJS initializes `ConfigModule`, it validates the environment variables against the Joi schema.

If a required variable is missing or a value is invalid, initialization fails.

# 🗁 Understanding Joi Validation Methods

Joi provides several methods for defining validation rules.

| Method | Purpose |
| --- | --- |
| `Joi.string()` | Requires a string |
| `Joi.number()` | Requires a numeric value |
| `Joi.boolean()` | Requires a boolean value |
| `Joi.array()` | Requires an array |
| `Joi.object()` | Requires an object |
| `.required()` | Requires the value |
| `.optional()` | Allows the value to be absent |
| `.default(value)` | Supplies a default value |
| `.valid(...values)` | Restricts accepted values |
| `.min(value)` | Defines a minimum |
| `.max(value)` | Defines a maximum |
| `.port()` | Validates a valid port number |
| `.email()` | Validates an email address |
| `.uri()` | Validates a URI |
| `.pattern(regex)` | Validates against a regular expression |

Example:

```typescript
const schema = Joi.object({
  APP_NAME: Joi.string()
    .min(2)
    .max(100)
    .required(),

  PORT: Joi.number()
    .port()
    .default(3000),

  DEBUG: Joi.boolean()
    .default(false),

  NODE_ENV: Joi.string()
    .valid(
      'development',
      'production',
      'test',
    )
    .default('development'),
});
```

These methods make configuration requirements explicit.

# 🗁 Validating Required Environment Variables

Use `.required()` when an environment variable must exist.

Example:

```typescript
const schema = Joi.object({
  DATABASE_HOST: Joi.string()
    .required(),

  DATABASE_USER: Joi.string()
    .required(),

  DATABASE_PASSWORD: Joi.string()
    .required(),
});
```

If any required variable is missing, validation fails.

This is useful for configuration values that cannot safely be omitted.

For example, a production application should not start without its required database credentials.

# 🗁 Providing Default Configuration Values

Some environment variables are optional and can have sensible defaults.

Example:

```typescript
const schema = Joi.object({
  PORT: Joi.number()
    .port()
    .default(3000),

  DATABASE_PORT: Joi.number()
    .port()
    .default(5432),

  LOG_LEVEL: Joi.string()
    .valid(
      'error',
      'warn',
      'info',
      'debug',
    )
    .default('info'),
});
```

When these variables are missing, Joi supplies their default values.

Defaults should only be used when they represent safe and intentional application behavior.

Do not use weak defaults for secrets or credentials.

# 🗁 Validating Environment Values

Environment variables are strings, but Joi can validate and convert supported values.

For example:

```env
PORT=3000
DEBUG=true
```

A schema can validate them:

```typescript
const schema = Joi.object({
  PORT: Joi.number()
    .required(),

  DEBUG: Joi.boolean()
    .required(),
});
```

Joi conversion is enabled by default.

You can control conversion through its validation options.

When using custom validation, explicitly parse values and reject invalid conversions.

# 🗁 Validating Application Environments

An application commonly supports three environments:

* Development.
* Testing.
* Production.

Validate the accepted values:

```typescript
const schema = Joi.object({
  NODE_ENV: Joi.string()
    .valid(
      'development',
      'test',
      'production',
    )
    .default('development'),
});
```

This prevents unsupported environment names from being accepted accidentally.

For example:

```env
NODE_ENV=developement
```

The misspelled value fails validation.

# 🗁 Validating Database Configuration

Database settings should be validated before the application attempts to connect.

Example:

```typescript
const schema = Joi.object({
  DATABASE_HOST: Joi.string()
    .hostname()
    .required(),

  DATABASE_PORT: Joi.number()
    .port()
    .default(5432),

  DATABASE_USER: Joi.string()
    .required(),

  DATABASE_PASSWORD: Joi.string()
    .required(),

  DATABASE_NAME: Joi.string()
    .required(),
});
```

This schema validates:

* Database hostname.
* Database port.
* Database username.
* Database password.
* Database name.

A successful configuration validation does not guarantee that the database is reachable.

It only verifies that the supplied configuration satisfies the defined rules.

Connection availability should be checked separately.

# 🗁 Validating Authentication Configuration

Authentication settings often contain sensitive values and should be validated carefully.

Example:

```typescript
const schema = Joi.object({
  JWT_SECRET: Joi.string()
    .min(32)
    .required(),

  JWT_EXPIRES_IN: Joi.string()
    .default('15m'),

  JWT_REFRESH_EXPIRES_IN: Joi.string()
    .default('7d'),
});
```

The minimum length check is only a basic constraint.

For production, use a securely generated secret with sufficient entropy and follow the requirements of the signing algorithm.

Do not generate a production secret from a predictable string.

# 🗁 Configuring Validation Options

`ConfigModule.forRoot()` supports `validationOptions`.

Example:

```typescript
ConfigModule.forRoot({
  isGlobal: true,

  validationSchema: Joi.object({
    PORT: Joi.number()
      .port()
      .default(3000),
  }),

  validationOptions: {
    allowUnknown: true,
    abortEarly: false,
  },
});
```

Important options include:

| Option | Description |
| --- | --- |
| `allowUnknown` | Allows environment variables that are not defined in the schema |
| `abortEarly` | Controls whether validation stops after the first error |
| `convert` | Controls supported type conversion |
| `presence` | Controls the default required/optional presence behavior |

With `abortEarly: false`, validation reports multiple errors instead of stopping at the first one.

With `allowUnknown: true`, variables not included in the schema are accepted.

This is useful when the environment contains variables managed by deployment infrastructure.

However, unknown variables should not be confused with required application configuration.

# 🗁 Handling Unknown Environment Variables

There are two common approaches.

Allow unknown variables:

```typescript
validationOptions: {
  allowUnknown: true,
}
```

Reject unknown variables:

```typescript
validationOptions: {
  allowUnknown: false,
}
```

Allowing unknown variables is often practical because operating systems and deployment environments may provide additional variables.

Rejecting unknown variables can help enforce a strict configuration contract, but it may require explicitly accounting for every variable supplied to the process.

Choose the behavior based on the deployment environment.

# 🗁 Using a Custom validate Function

Joi is not the only way to validate configuration.

NestJS also supports a custom `validate` function.

This function receives the environment configuration and returns the validated configuration object.

Example:

```typescript
function validate(config: Record<string, unknown>) {
  const port = Number(config.PORT ?? 3000);

  if (
    !Number.isInteger(port) ||
    port < 1 ||
    port > 65535
  ) {
    throw new Error(
      'PORT must be a valid port number',
    );
  }

  if (!config.DATABASE_HOST) {
    throw new Error(
      'DATABASE_HOST is required',
    );
  }

  return {
    ...config,
    PORT: port,
  };
}
```

Register the function:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  validate,
});
```

The returned object becomes the validated environment configuration.

A custom validation function is useful when validation requires logic that is easier to express in ordinary TypeScript.

# 🗁 Creating a Dedicated Validation File

For larger applications, keep validation logic separate from the root module.

Example structure:

```text
src/
├── config/
│   ├── app.config.ts
│   ├── database.config.ts
│   └── validation.ts
├── app.module.ts
└── main.ts
```

Create:

`config/validation.ts`

```typescript
import Joi from 'joi';

export const validationSchema = Joi.object({
  NODE_ENV: Joi.string()
    .valid(
      'development',
      'production',
      'test',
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

  DATABASE_USER: Joi.string()
    .required(),

  DATABASE_PASSWORD: Joi.string()
    .required(),

  DATABASE_NAME: Joi.string()
    .required(),

  JWT_SECRET: Joi.string()
    .min(32)
    .required(),

  JWT_EXPIRES_IN: Joi.string()
    .default('15m'),
});
```

Register the schema in `app.module.ts`:

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  ConfigModule,
} from '@nestjs/config';

import {
  validationSchema,
} from './config/validation';

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
      validationSchema,
      validationOptions: {
        abortEarly: false,
        allowUnknown: true,
      },
    }),
  ],
})
export class AppModule {}
```

This keeps the root module focused on module composition rather than validation details.

# 🗁 Validating Custom Configuration Factories

Environment validation and custom configuration factories serve related but different purposes.

A validation schema checks the environment configuration.

A configuration factory transforms and organizes values into application configuration objects.

For example:

```typescript
import {
  registerAs,
} from '@nestjs/config';

export default registerAs(
  'database',
  () => ({
    host: process.env.DATABASE_HOST,
    port: Number(process.env.DATABASE_PORT),
    username: process.env.DATABASE_USER,
    password: process.env.DATABASE_PASSWORD,
    database: process.env.DATABASE_NAME,
  }),
);
```

Register both validation and configuration loading:

```typescript
ConfigModule.forRoot({
  isGlobal: true,
  validationSchema,
  load: [
    databaseConfig,
  ],
});
```

The validation schema ensures required environment values are valid before the application relies on them.

The configuration factory organizes those values into a structured namespace.

# 🗁 Using Validated Configuration with ConfigService

After configuration validation, inject `ConfigService` into application providers.

```typescript
import {
  Injectable,
} from '@nestjs/common';

import {
  ConfigService,
} from '@nestjs/config';

@Injectable()
export class DatabaseSettingsService {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  getDatabaseSettings() {
    return {
      host: this.configService.getOrThrow<string>(
        'DATABASE_HOST',
      ),

      port: this.configService.get<number>(
        'DATABASE_PORT',
      ),

      username: this.configService.getOrThrow<string>(
        'DATABASE_USER',
      ),

      database: this.configService.getOrThrow<string>(
        'DATABASE_NAME',
      ),
    };
  }
}
```

The application can now consume centralized configuration values.

Remember that TypeScript generic types do not perform runtime conversion by themselves. Ensure values are converted by the validation or configuration process.

# 🗁 Understanding Validation Errors

Configuration validation errors should explain what is wrong without exposing sensitive values.

For example:

```text
Configuration validation failed:

- PORT must be a valid port number.
- DATABASE_HOST is required.
- JWT_SECRET is too short.
```

Useful validation errors help developers identify configuration problems quickly.

Avoid printing complete environment objects when debugging.

They may contain database passwords, authentication secrets, and third-party credentials.

# 🗁 Configuration Validation in Different Environments

Different environments may require different configuration rules.

For example:

| Configuration | Development | Production |
| --- | --- | --- |
| `PORT` | Optional default | Deployment supplied |
| `DATABASE_HOST` | Required | Required |
| `DATABASE_PASSWORD` | Local credential | Secure production secret |
| `JWT_SECRET` | Development secret | Strong production secret |
| `DEBUG` | Often enabled | Usually disabled |

Avoid weakening production validation simply to make local development easier.

Instead, use separate environment files and appropriately scoped validation rules.

For conditional validation, Joi supports methods such as `.when()`.

Example:

```typescript
const schema = Joi.object({
  NODE_ENV: Joi.string()
    .valid(
      'development',
      'production',
      'test',
    )
    .required(),

  DEBUG: Joi.boolean()
    .default(false),

  JWT_SECRET: Joi.when('NODE_ENV', {
    is: 'production',
    then: Joi.string()
      .min(32)
      .required(),
    otherwise: Joi.string()
      .default('development-only-secret'),
  }),
});
```

In real production deployments, always supply a securely generated secret rather than relying on a development fallback.

# 🗁 Common Configuration Validation Mistakes

**Not validating required variables**

A missing database hostname may only become visible when the application attempts a connection.

**Treating environment variables as numbers**

```typescript
const port = process.env.PORT;
```

This produces a string, not a number.

**Using Boolean() for boolean strings**

```typescript
Boolean('false');
```

This evaluates to `true`.

**Providing weak secret defaults**

Authentication secrets should not silently fall back to predictable values in production.

**Allowing invalid configuration to reach runtime**

Configuration problems should be detected during startup.

**Printing the complete environment**

This can expose sensitive credentials in logs.

**Confusing validation with connectivity checks**

A valid database hostname does not prove that the database is reachable.

**Using TypeScript types as runtime validation**

Type annotations disappear at runtime and cannot validate environment variables by themselves.

# 🗁 Best Practices

* Validate configuration during application initialization.
* Use Joi schemas or custom validation functions.
* Require essential database and authentication settings.
* Convert environment variables into appropriate runtime types.
* Use explicit defaults for optional settings.
* Validate numeric ranges and accepted string values.
* Report multiple validation errors when practical.
* Keep validation logic in a dedicated file.
* Separate validation from configuration organization.
* Avoid exposing secret values in error messages.
* Use environment-specific validation rules when necessary.
* Do not confuse configuration validity with external service availability.
* Fail fast when essential configuration is invalid.

# 🗁 Key Takeaways

* Configuration validation verifies environment values before application startup.
* `validationSchema` integrates Joi with NestJS configuration.
* `validate` supports custom TypeScript validation logic.
* Joi provides rules for strings, numbers, booleans, objects, and more.
* `.required()` enforces mandatory variables.
* `.default()` supplies values for missing optional variables.
* `validationOptions` controls validation behavior.
* Configuration factories organize validated values into namespaces.
* `ConfigService` provides access to application configuration.
* Runtime validation is necessary because TypeScript types do not validate external values.
* Invalid configuration should prevent the application from starting.
* Sensitive values should never be exposed through validation logs.

# 🗁 Practice Exercises

* Install Joi in a NestJS project.
* Create a Joi schema for application configuration.
* Validate `PORT` as a valid port number.
* Validate `NODE_ENV` against accepted environments.
* Require database connection variables.
* Add default values for optional settings.
* Validate a JWT secret.
* Configure `abortEarly` to report multiple errors.
* Experiment with `allowUnknown`.
* Create a custom `validate` function.
* Move the validation schema into a separate file.
* Combine validation with custom configuration factories.
* Access validated values through `ConfigService`.
* Create different validation requirements for development and production.
* Test startup behavior with missing and invalid environment variables.

The objective is to make configuration errors visible at startup and ensure that NestJS applications run only with valid, predictable configuration.
