# Environment Configuration

**Environment Configuration** is the process of managing application settings that vary depending on where and how an application runs.

A backend application usually runs in multiple environments:

* Development.
* Testing.
* Staging.
* Production.

Each environment may require different database connections, API endpoints, credentials, logging levels, feature flags, and resource settings.

Instead of hardcoding these values into application source code, applications should load them from external configuration sources.

For example:

```typescript
const databaseUrl = process.env.DATABASE_URL;
const port = Number(process.env.PORT ?? 3000);
```

This approach allows the same application code to run in different environments without modification.

# 🗁 Why Environment Configuration Matters

Environment configuration helps applications remain portable, secure, and maintainable.

**Security**

Sensitive values such as database passwords, API keys, and authentication secrets should not be embedded in source code.

**Portability**

The same application can run locally, in staging, or in production with different configuration values.

**Maintainability**

Configuration changes do not require modifying application logic.

**Consistency**

Standardized configuration makes deployments more predictable.

**Scalability**

Different instances can use environment-specific resource settings without changing the application.

# 🗁 Common Environment Variables

A backend application may require the following configuration values:

| Variable | Purpose | Example |
| --- | --- | --- |
| `NODE_ENV` | Application environment | `production` |
| `PORT` | HTTP server port | `3000` |
| `DATABASE_URL` | Database connection | PostgreSQL URL |
| `REDIS_URL` | Redis connection | Redis URL |
| `JWT_SECRET` | Token signing secret | Secret value |
| `LOG_LEVEL` | Logging verbosity | `info` |
| `CORS_ORIGIN` | Allowed frontend origin | `https://example.com` |
| `API_BASE_URL` | External API endpoint | API URL |
| `SMTP_HOST` | Email server hostname | `smtp.example.com` |
| `SMTP_PORT` | Email server port | `587` |

Example `.env` file:

```env
NODE_ENV=development
PORT=3000

DATABASE_URL=postgresql://postgres:password@localhost:5432/myapp
REDIS_URL=redis://localhost:6379

JWT_SECRET=development-secret
LOG_LEVEL=debug

CORS_ORIGIN=http://localhost:5173
```

These values are illustrative. Never commit real production credentials or secrets to a repository.

# 🗁 Environment Variables

Environment variables are key-value pairs made available to a running process by its operating system or deployment environment.

They are commonly used for application configuration because they separate configuration from application code.

**Linux and macOS**

Set a variable temporarily in the current shell:

```bash
export NODE_ENV=development
export PORT=3000
```

Run an application with a variable:

```bash
NODE_ENV=production node dist/main.js
```

**Windows PowerShell**

```powershell
$env:NODE_ENV = "development"
$env:PORT = "3000"
```

**Windows Command Prompt**

```cmd
set NODE_ENV=development
set PORT=3000
```

Environment variables set this way are generally limited to the current shell session and its child processes.

# 🗁 Accessing Environment Variables in Node.js

Node.js exposes environment variables through `process.env`.

Example:

```typescript
const environment = process.env.NODE_ENV;
const port = process.env.PORT;

console.log(environment);
console.log(port);
```

Environment variable values are strings or undefined.

Even numeric values must be converted before arithmetic or numeric validation.

```typescript
const port = Number(process.env.PORT ?? 3000);
```

A common mistake is assuming environment variables automatically have the correct data type.

```typescript
const enabled = Boolean(process.env.FEATURE_ENABLED);
```

This is incorrect for interpreting string-based boolean configuration because `Boolean("false")` evaluates to `true`.

Use explicit parsing instead.

```typescript
function parseBoolean(
  value: string | undefined,
  defaultValue = false
): boolean {
  if (value === undefined) {
    return defaultValue;
  }

  if (value === "true") {
    return true;
  }

  if (value === "false") {
    return false;
  }

  throw new Error(`Invalid boolean value: ${value}`);
}
```

# 🗁 Using dotenv

The `dotenv` package loads variables from a `.env` file into `process.env`.

Install it:

```bash
npm install dotenv
```

Create a `.env` file:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/myapp
```

Load the configuration:

```typescript
import "dotenv/config";

console.log(process.env.PORT);
```

Alternatively:

```typescript
import dotenv from "dotenv";

dotenv.config();
```

Load environment configuration before importing modules that depend on it.

Modern Node.js versions also provide built-in support for loading environment files through the `--env-file` option:

```bash
node --env-file=.env dist/main.js
```

Check the Node.js documentation for the supported options in your runtime version.

# 🗁 Environment-Specific Configuration

Different environments require different values.

Example:

**Development**

```env
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug
DATABASE_URL=postgresql://localhost:5432/myapp_dev
```

**Testing**

```env
NODE_ENV=test
PORT=3001
LOG_LEVEL=error
DATABASE_URL=postgresql://localhost:5432/myapp_test
```

**Staging**

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
DATABASE_URL=postgresql://staging-db:5432/myapp
```

**Production**

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=warn
DATABASE_URL=postgresql://production-db:5432/myapp
```

Notice that staging and production may both use `NODE_ENV=production`.

`NODE_ENV` describes the application's runtime mode. It does not need to represent every deployment environment.

If an application needs to distinguish staging from production, introduce a separate variable such as `APP_ENV`.

```env
NODE_ENV=production
APP_ENV=staging
```

# 🗁 Managing Multiple Environment Files

A project may use separate files for different environments.

```text
project/
│
├── .env
├── .env.development
├── .env.test
├── .env.staging
├── .env.production
├── .env.example
│
├── src/
├── package.json
└── tsconfig.json
```

Each file can contain the configuration required by its environment.

However, environment-file loading is not automatically standardized across every tool.

Choose a loading strategy explicitly and understand its precedence rules.

For example, you can select a file based on an application environment variable:

```typescript
import dotenv from "dotenv";

const appEnv = process.env.APP_ENV ?? "development";

dotenv.config({
  path: `.env.${appEnv}`,
});
```

The environment selector itself must be available before loading the selected file.

For production, prefer deployment-provided environment variables or a secrets manager instead of relying on a production `.env` file stored on the server.

# 🗁 Configuration Validation

Configuration should be validated when the application starts.

Without validation, an application may start successfully with missing or invalid settings and fail later when a request uses them.

A basic validation approach:

```typescript
function requireEnv(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(
      `Missing required environment variable: ${name}`
    );
  }

  return value;
}

const databaseUrl = requireEnv("DATABASE_URL");
const jwtSecret = requireEnv("JWT_SECRET");
```

Validate numeric values as well:

```typescript
function getPort(): number {
  const value = process.env.PORT ?? "3000";
  const port = Number(value);

  if (
    !Number.isInteger(port) ||
    port < 1 ||
    port > 65535
  ) {
    throw new Error("PORT must be a valid TCP port");
  }

  return port;
}
```

For larger applications, use a schema-validation library such as Zod.

Install:

```bash
npm install zod
```

Define a configuration schema:

```typescript
import { z } from "zod";

const configSchema = z.object({
  NODE_ENV: z.enum([
    "development",
    "test",
    "production",
  ]).default("development"),

  PORT: z.coerce.number()
    .int()
    .min(1)
    .max(65535)
    .default(3000),

  DATABASE_URL: z.string().min(1),

  JWT_SECRET: z.string().min(32),

  LOG_LEVEL: z.enum([
    "debug",
    "info",
    "warn",
    "error",
  ]).default("info"),
});

const config = configSchema.parse(process.env);

export default config;
```

If validation fails, Zod throws an error containing details about the invalid configuration.

# 🗁 Centralized Configuration Module

Avoid accessing `process.env` throughout the entire application.

Instead, create a centralized configuration module.

Example project structure:

```text
src/
│
├── config/
│   ├── env.ts
│   ├── database.ts
│   ├── redis.ts
│   └── index.ts
│
├── modules/
├── infrastructure/
└── main.ts
```

`env.ts`:

```typescript
import { z } from "zod";

const schema = z.object({
  NODE_ENV: z.enum([
    "development",
    "test",
    "production",
  ]).default("development"),

  PORT: z.coerce.number()
    .int()
    .min(1)
    .max(65535)
    .default(3000),

  DATABASE_URL: z.string().min(1),

  REDIS_URL: z.string().optional(),

  JWT_SECRET: z.string().min(32),

  LOG_LEVEL: z.enum([
    "debug",
    "info",
    "warn",
    "error",
  ]).default("info"),
});

export const env = schema.parse(process.env);
```

`database.ts`:

```typescript
import { env } from "./env.js";

export const databaseConfig = {
  connectionString: env.DATABASE_URL,
};
```

`redis.ts`:

```typescript
import { env } from "./env.js";

export const redisConfig = {
  url: env.REDIS_URL,
};
```

`index.ts`:

```typescript
export { env } from "./env.js";
export { databaseConfig } from "./database.js";
export { redisConfig } from "./redis.js";
```

The `.js` import extensions are commonly used in TypeScript projects configured for Node.js ESM with appropriate module-resolution settings. Adjust imports to match the project's module system.

Centralized configuration provides:

* One place for environment validation.
* Consistent configuration access.
* Better type safety.
* Easier testing.
* Less coupling to `process.env`.

# 🗁 Configuration vs Secrets

Not all configuration values are equally sensitive.

**Regular Configuration**

Examples:

* Application port.
* Logging level.
* Feature flags.
* Public API endpoint.
* CORS origins.

These values generally do not need to be treated as secrets.

**Sensitive Configuration**

Examples:

* Database passwords.
* JWT signing keys.
* Private API tokens.
* SMTP passwords.
* Cloud provider credentials.
* Encryption keys.

These values require secure storage and access control.

A secret should never be:

* Committed to Git.
* Included in public documentation.
* Exposed through API responses.
* Printed in application logs.
* Embedded in a frontend bundle.
* Shared through insecure communication channels.

If a secret is accidentally exposed, rotate or revoke it. Removing it from the latest source file does not invalidate the exposed credential.

# 🗁 Secrets Management

Production systems should use a dedicated mechanism for managing sensitive configuration.

Common solutions include:

* AWS Secrets Manager.
* AWS Systems Manager Parameter Store.
* Azure Key Vault.
* Google Cloud Secret Manager.
* HashiCorp Vault.
* Platform-provided secret management.

A typical workflow:

```text
Application Startup
       │
       ▼
Authenticate Workload
       │
       ▼
Retrieve Required Secrets
       │
       ▼
Validate Configuration
       │
       ▼
Initialize Dependencies
       │
       ▼
Start Application
```

Use workload identities or appropriately scoped service credentials when supported.

Grant each application only the permissions it needs.

# 🗁 Configuration Precedence

Applications may receive the same configuration value from multiple sources.

For example:

* Default application values.
* Configuration files.
* `.env` files.
* Operating system environment variables.
* Container environment settings.
* Deployment platform settings.
* Secret management systems.

Define an explicit precedence policy.

A common approach is:

```text
Deployment Secrets / Environment Variables
                 │
                 ▼
       Environment File Values
                 │
                 ▼
        Application Defaults
```

In this example, externally supplied deployment values take priority over `.env` values, which take priority over application defaults.

The exact behavior depends on the configuration loader and deployment platform.

For example, `dotenv.config()` does not override existing environment variables by default.

Do not assume every configuration library follows the same precedence rules.

# 🗁 Feature Flags

A **Feature Flag** is a configuration-controlled switch that enables or disables a feature without requiring a new application build.

Example:

```env
ENABLE_NEW_CHECKOUT=true
```

Read the setting:

```typescript
const enableNewCheckout =
  process.env.ENABLE_NEW_CHECKOUT === "true";

if (enableNewCheckout) {
  console.log("New checkout enabled");
}
```

Feature flags can support:

* Gradual feature rollouts.
* A/B testing.
* Emergency feature disabling.
* Environment-specific functionality.
* Controlled releases.

For larger applications, use a feature-flag service or centralized configuration system.

Feature flags should have clear ownership and cleanup plans. Permanent accumulation of obsolete flags creates unnecessary complexity.

# 🗁 Docker Environment Configuration

Docker allows environment variables to be passed into containers.

Example `Dockerfile`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "dist/main.js"]
```

The `ENV` instruction sets an image-level default.

Runtime configuration can override or supplement these defaults.

Example:

```bash
docker run \
  -e NODE_ENV=production \
  -e PORT=3000 \
  -e DATABASE_URL="postgresql://db:5432/app" \
  my-backend
```

Using Docker Compose:

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: ${DATABASE_URL}
```

The values can come from the environment in which Docker Compose runs.

For local development, Compose can also use an environment file:

```yaml
services:
  api:
    build: .
    env_file:
      - .env
```

Do not bake production secrets into Docker image layers using `ENV` or `ARG`.

Use runtime secret injection or the deployment platform's secret-management facilities.

# 🗁 Kubernetes Configuration

Kubernetes provides separate resources for regular configuration and sensitive data.

**ConfigMap**

Stores non-sensitive configuration.

Example:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: backend-config
data:
  NODE_ENV: production
  PORT: "3000"
  LOG_LEVEL: info
```

**Secret**

Stores sensitive configuration values.

Example:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: backend-secrets
type: Opaque
stringData:
  DATABASE_PASSWORD: example-password
```

A Deployment can expose these values as environment variables:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: example/backend:latest
          envFrom:
            - configMapRef:
                name: backend-config
            - secretRef:
                name: backend-secrets
```

Kubernetes Secrets are not automatically a complete secrets-management solution. Configure encryption at rest, restrict access with RBAC, and consider an external secrets provider for sensitive production workloads.

# 🗁 Configuration Testing

Configuration should be tested independently from business logic.

Useful test scenarios include:

* Required variables are present.
* Missing required variables cause startup failure.
* Invalid numeric values are rejected.
* Invalid boolean values are rejected.
* Defaults are applied correctly.
* Environment-specific settings are loaded.
* Secrets are not included in application logs.
* Configuration values have the expected types.

Example:

```typescript
import { describe, expect, it } from "vitest";

describe("parseBoolean", () => {
  it("parses true", () => {
    expect(parseBoolean("true")).toBe(true);
  });

  it("parses false", () => {
    expect(parseBoolean("false")).toBe(false);
  });

  it("rejects invalid values", () => {
    expect(() => parseBoolean("yes")).toThrow();
  });
});
```

Testing configuration validation reduces deployment failures caused by incorrect environment settings.

# 🗁 Common Environment Configuration Mistakes

**Committing `.env` Files**

Real secrets should not be stored in source control.

Add local environment files to `.gitignore`.

```gitignore
.env
.env.*
!.env.example
```

This example ignores environment-specific files while allowing the shared example file. Adjust the patterns if your project uses additional environment-file naming conventions.

**Using One Configuration for Every Environment**

Development and production should not share inappropriate settings or credentials.

**Not Validating Configuration**

Missing or invalid values can cause failures after the application has already started.

**Treating Every Value as a String**

Environment variables require explicit conversion and validation.

**Hardcoding Secrets**

Credentials should come from secure external configuration sources.

**Exposing Secrets in Logs**

Avoid logging entire configuration objects.

**Using Frontend Environment Variables for Backend Secrets**

Frontend environment variables may be embedded in browser-delivered bundles. Never place private backend credentials in client-side configuration.

**Assuming `.env` Is a Secrets Manager**

A `.env` file is a convenient local configuration mechanism, not a complete production security system.

**Ignoring Configuration Precedence**

Conflicting values can cause an application to connect to the wrong database or use unexpected settings.

# 🗁 Best Practices

* Keep application configuration outside source code.
* Use environment variables for deployment-specific settings.
* Maintain an `.env.example` file with safe placeholder values.
* Add real `.env` files to `.gitignore`.
* Validate configuration during application startup.
* Convert and validate numeric and boolean values explicitly.
* Centralize configuration access.
* Separate ordinary configuration from sensitive secrets.
* Use a dedicated secrets-management solution in production.
* Apply least-privilege access to secrets.
* Define configuration precedence clearly.
* Avoid exposing secrets in logs or error messages.
* Keep development, testing, staging, and production settings separate.
* Use feature flags for controlled feature activation.
* Test missing, invalid, and default configuration values.
* Document every required environment variable.

# 🗁 Practical Exercises

**Exercise: Create an Environment Configuration**

Create a Node.js and TypeScript backend with these variables:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/myapp
JWT_SECRET=replace-with-a-secure-development-secret
LOG_LEVEL=debug
```

Read the values through `process.env`.

**Exercise: Implement Configuration Validation**

Use Zod to validate:

* Environment name.
* Port number.
* Database URL.
* JWT secret.
* Logging level.

Make the application fail immediately when required configuration is invalid.

**Exercise: Support Multiple Environments**

Create separate development and testing configurations.

Verify that each environment connects to the correct database.

**Exercise: Build a Centralized Config Module**

Create a `src/config/` directory.

Move all environment access into one module and export validated configuration.

**Exercise: Add Docker Configuration**

Create a Dockerfile and Docker Compose configuration.

Pass environment variables into the container without embedding secrets in the image.

**Exercise: Implement Feature Flags**

Create a feature flag that enables a new checkout workflow.

Test enabling and disabling the feature through environment configuration.

**Exercise: Configure Production Secrets**

Use a secrets-management solution or your deployment platform's secret mechanism.

Ensure the application can retrieve the required secrets without committing them to Git.

# 🗁 Key Takeaways

* Environment configuration controls how an application behaves in different environments.
* Environment variables separate deployment-specific settings from application source code.
* Node.js exposes environment variables through `process.env`.
* Environment variable values require explicit parsing and validation.
* `dotenv` loads local environment files into `process.env`.
* Centralized configuration improves consistency and type safety.
* Regular configuration and sensitive secrets require different handling.
* Production secrets should be managed securely outside source control.
* Docker and Kubernetes provide mechanisms for injecting configuration into applications.
* Feature flags allow controlled activation of application functionality.
* Configuration should be validated before application startup.

# 🗁 Further Reading

* [Node.js Environment Variables](https://nodejs.org/api/environment_variables.html)
* [dotenv Documentation](https://github.com/motdotla/dotenv)
* [Zod Documentation](https://zod.dev/)
* [The Twelve-Factor App: Config](https://12factor.net/config)
* [Docker: Environment Variables](https://docs.docker.com/compose/how-tos/environment-variables/)
* [Kubernetes: ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
* [Kubernetes: Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
