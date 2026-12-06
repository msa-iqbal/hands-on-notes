# Environment Variables

Environment variables are key-value pairs provided to a running process by its operating system or execution environment. Applications commonly use them to configure runtime behavior, connect to external services, and receive credentials without embedding those values directly into source code.

They are widely used in Node.js applications, Docker containers, Kubernetes workloads, CI/CD pipelines, cloud platforms, and traditional server deployments.

Environment variables provide a convenient configuration mechanism, but they are not automatically secure. Their values can potentially be exposed through process inspection, diagnostic output, logs, crash reports, deployment systems, or application vulnerabilities.

Understanding their behavior and limitations is essential for implementing secure application configuration and secrets management.

# 🗁 Learning Objectives

After completing this document, you should understand:

* What environment variables are and how they work.
* How operating systems provide environment variables to processes.
* The difference between configuration and secrets.
* How Node.js accesses environment variables.
* How `.env` files work.
* How environment variables are used in development and production.
* Security risks associated with environment variables.
* How to validate and manage environment-based configuration.
* How Docker, Kubernetes, and CI/CD systems provide environment variables.
* When a dedicated secrets manager is preferable.

# 🗁 What Are Environment Variables?

Environment variables are named values associated with a process environment.

They allow applications to receive configuration without hardcoding values into application source code.

Example:

```env
APP_NAME=inventory-api
APP_ENV=production
APP_PORT=3000
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=inventory
```

A Node.js application can access these values through `process.env`.

```typescript
console.log(process.env.APP_NAME);
console.log(process.env.APP_ENV);
console.log(process.env.APP_PORT);
```

Environment variables are commonly used for:

* Application configuration.
* Database connection settings.
* API endpoints.
* Feature flags.
* Authentication credentials.
* Encryption keys.
* Logging configuration.
* Deployment-specific settings.

# 🗁 How Environment Variables Work

An operating system maintains an environment for each process.

When a process starts, it typically receives an environment derived from its parent process, with modifications made by the process launcher or runtime.

```mermaid id="n1bf2x"
flowchart TD
    A[Operating System] --> B[Parent Process]
    B --> C[Set Environment Variables]
    C --> D[Start Application Process]
    D --> E[Application Runtime]
    E --> F[Read process.env]
    F --> G[Application Configuration]
```

For example, a shell can provide environment variables to a Node.js application:

```bash
APP_ENV=development APP_PORT=3000 node server.js
```

The application receives both values when it starts.

On Windows PowerShell:

```powershell
$env:APP_ENV = "development"
$env:APP_PORT = "3000"

node server.js
```

Environment variables are generally inherited by child processes unless the launcher changes the environment passed to them.

# 🗁 Environment Variables in Node.js

Node.js exposes environment variables through the global `process.env` object.

Example:

```javascript
console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
console.log(process.env.DATABASE_URL);
```

Environment variables are represented as strings.

For example:

```bash
APP_PORT=3000
APP_DEBUG=false
```

Reading them:

```javascript
console.log(typeof process.env.APP_PORT);
// string

console.log(typeof process.env.APP_DEBUG);
// string
```

This distinction is important because strings must be explicitly converted before being used as numbers or booleans.

# 🗁 Reading Environment Variables Safely

Do not assume that required environment variables always exist.

A basic helper function can enforce required values.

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
```

This prevents the application from silently starting with missing critical configuration.

For optional configuration, provide explicit defaults.

```typescript
const port = Number(
  process.env.APP_PORT ?? 3000
);
```

Validate the converted value before using it.

# 🗁 Environment Variables Are Strings

Environment variables do not preserve JavaScript data types.

Consider:

```env
APP_PORT=3000
APP_DEBUG=false
MAX_CONNECTIONS=20
```

Incorrect boolean conversion:

```typescript
const debug = Boolean(process.env.APP_DEBUG);

console.log(debug);
// true
```

The string `"false"` is non-empty, so JavaScript treats it as truthy.

A better implementation:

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

  throw new Error(
    `Invalid boolean value: ${value}`
  );
}

const debug = parseBoolean(
  process.env.APP_DEBUG
);
```

For numeric values, validate the result:

```typescript
function parsePort(
  value: string | undefined
): number {
  const port = Number(value ?? 3000);

  if (
    !Number.isInteger(port) ||
    port < 1 ||
    port > 65535
  ) {
    throw new Error("Invalid application port");
  }

  return port;
}
```

# 🗁 Naming Conventions

Use descriptive, consistent environment-variable names.

Common conventions include:

* Uppercase letters.
* Underscores between words.
* Names that identify the application or subsystem.
* Clear separation between configuration and credentials.

Examples:

```env
APP_NAME=inventory-api
APP_ENV=production
APP_PORT=3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=inventory
DATABASE_USERNAME=inventory_user
DATABASE_PASSWORD=secret-value

JWT_ISSUER=https://auth.example.com
JWT_AUDIENCE=https://api.example.com
JWT_PRIVATE_KEY=secret-value
```

Avoid ambiguous names such as:

```env
KEY=value
URL=value
PASSWORD=value
SECRET=value
```

Names should communicate their purpose without revealing the secret itself.

# 🗁 Using .env Files

A `.env` file stores environment-variable definitions in a simple text format.

It is commonly used for local development.

Example:

```env
APP_NAME=inventory-api
APP_ENV=development
APP_PORT=3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=inventory_dev
DATABASE_USERNAME=dev_user
DATABASE_PASSWORD=local-password
```

A `.env` file is not inherently encrypted or protected. It is an ordinary file and must be handled accordingly.

Recommended practices:

* Keep local `.env` files out of version control.
* Restrict filesystem permissions.
* Never include production secrets in shared development files.
* Avoid distributing `.env` files through chat or email.
* Use a safe example file containing placeholders.
* Prefer managed secret injection in production.

# 🗁 Configure .gitignore

Add local environment files to `.gitignore`.

```gitignore
# Local environment configuration
.env
.env.*
!.env.example
```

This prevents matching untracked files from being added accidentally.

Important: `.gitignore` does not remove files that are already tracked by Git. If a secret has been committed, revoke or rotate it and remove the exposed content from the repository history where appropriate.

# 🗁 Create .env.example

An example environment file documents the required configuration without exposing actual credentials.

```env
APP_NAME=inventory-api
APP_ENV=development
APP_PORT=3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=inventory_dev
DATABASE_USERNAME=your_database_username
DATABASE_PASSWORD=your_database_password

JWT_ISSUER=https://auth.example.com
JWT_AUDIENCE=https://api.example.com
JWT_PRIVATE_KEY=your_private_key
```

Commit this example file to the repository when useful.

It helps developers understand which configuration values are required while keeping actual credentials outside version control.

Never place real production credentials in `.env.example`.

# 🗁 Loading .env Files in Node.js

Node.js supports loading environment variables from a file using its built-in environment-file functionality in supported versions.

For example:

```bash
node --env-file=.env src/server.js
```

For TypeScript projects, the same option can be used with an appropriate TypeScript runtime or compiled JavaScript entry point.

Alternatively, use the `dotenv` package:

```bash
npm install dotenv
```

Load the file before accessing configuration:

```typescript
import "dotenv/config";

console.log(process.env.APP_NAME);
```

Or explicitly:

```typescript
import dotenv from "dotenv";

dotenv.config({
  path: ".env",
});
```

Choose one clear loading strategy and ensure configuration is loaded before dependent modules initialize.

# 🗁 Build a Centralized Configuration Module

Avoid accessing `process.env` throughout the entire application.

Centralize configuration parsing and validation.

Example:

```typescript
// src/config/env.ts

function requireEnv(name: string): string {
  const value = process.env[name];

  if (!value) {
    throw new Error(
      `Missing required environment variable: ${name}`
    );
  }

  return value;
}

function parsePort(
  value: string | undefined
): number {
  const port = Number(value ?? 3000);

  if (
    !Number.isInteger(port) ||
    port < 1 ||
    port > 65535
  ) {
    throw new Error("Invalid APP_PORT");
  }

  return port;
}

export const env = Object.freeze({
  appName: requireEnv("APP_NAME"),

  appEnvironment:
    process.env.APP_ENV ?? "development",

  port: parsePort(process.env.APP_PORT),

  database: {
    host: requireEnv("DATABASE_HOST"),
    port: parsePort(
      process.env.DATABASE_PORT
    ),
    name: requireEnv("DATABASE_NAME"),
    username: requireEnv("DATABASE_USERNAME"),
    password: requireEnv("DATABASE_PASSWORD"),
  },
});
```

Application modules can import the validated configuration:

```typescript
import { env } from "./config/env.js";

console.log(env.appName);
console.log(env.port);
```

This provides:

* Centralized configuration.
* Consistent validation.
* Early failure when required values are missing.
* Better testability.
* Reduced direct dependency on `process.env`.

For larger applications, use a schema-validation library such as Zod to validate configuration types, formats, and constraints.

# 🗁 Validate Configuration with Zod

Install Zod:

```bash
npm install zod
```

Define a configuration schema:

```typescript
// src/config/env.ts

import { z } from "zod";

const envSchema = z.object({
  APP_NAME: z.string().min(1),

  APP_ENV: z.enum([
    "development",
    "test",
    "staging",
    "production",
  ]),

  APP_PORT: z.coerce
    .number()
    .int()
    .min(1)
    .max(65535)
    .default(3000),

  DATABASE_HOST: z.string().min(1),

  DATABASE_PORT: z.coerce
    .number()
    .int()
    .min(1)
    .max(65535),

  DATABASE_NAME: z.string().min(1),

  DATABASE_USERNAME: z.string().min(1),

  DATABASE_PASSWORD: z.string().min(1),
});

const result = envSchema.safeParse(process.env);

if (!result.success) {
  throw new Error(
    `Invalid application configuration: ${
      result.error.issues
        .map(issue => issue.path.join("."))
        .join(", ")
    }`
  );
}

export const env = Object.freeze(result.data);
```

Schema validation is particularly useful when an application has many configuration values and multiple deployment environments.

Avoid printing the entire environment or validation input because it may contain secrets.

# 🗁 Environment Variables and Frontend Applications

Frontend environment variables require special attention.

Values embedded during frontend builds are generally included in the generated client-side assets.

For example:

```env
VITE_API_BASE_URL=https://api.example.com
VITE_PAYMENT_SECRET=secret-value
```

A frontend build system may expose variables with its designated public prefix.

The `VITE_PAYMENT_SECRET` value must not be treated as private merely because it originated from an environment variable.

Users can inspect browser-delivered JavaScript and network requests.

Safe frontend configuration generally includes:

* Public API endpoints.
* Public application identifiers.
* Feature flags that are intended to be visible.
* Public analytics configuration.

Never expose:

* Private API keys.
* Database passwords.
* JWT private signing keys.
* OAuth client secrets.
* Cloud access credentials.
* Encryption keys.

Privileged operations should be performed by trusted backend services.

# 🗁 Environment Variables in Docker

Docker allows environment variables to be provided when a container starts.

Example:

```bash
docker run \
  -e APP_ENV=production \
  -e APP_PORT=3000 \
  inventory-api
```

Multiple variables can be provided using an environment file:

```bash
docker run \
  --env-file .env \
  inventory-api
```

However, environment variables passed through Docker configuration may be visible through container inspection or other administrative interfaces.

Do not assume that `--env-file` encrypts the values.

For sensitive production credentials, prefer supported Docker secret mechanisms or an external secrets manager.

# 🗁 Environment Variables in Docker Compose

Docker Compose supports environment configuration.

Example:

```yaml
services:
  api:
    image: inventory-api
    environment:
      APP_ENV: production
      APP_PORT: 3000
      DATABASE_HOST: database
      DATABASE_PORT: 5432

  database:
    image: postgres:17
    environment:
      POSTGRES_DB: inventory
      POSTGRES_USER: inventory_user
```

This example intentionally omits database passwords.

For local development, Compose can read an environment file:

```yaml
services:
  api:
    image: inventory-api
    env_file:
      - .env
```

Remember that environment files are a configuration convenience, not a secret-storage security boundary.

For production deployments, use an appropriate secret-delivery mechanism.

# 🗁 Environment Variables in Kubernetes

Kubernetes can expose ConfigMap and Secret values as environment variables.

Example using a ConfigMap:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: inventory-config
data:
  APP_ENV: production
  APP_PORT: "3000"
```

A Deployment can consume these values:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: inventory-api
spec:
  replicas: 2
  selector:
    matchLabels:
      app: inventory-api
  template:
    metadata:
      labels:
        app: inventory-api
    spec:
      containers:
        - name: api
          image: inventory-api:latest
          envFrom:
            - configMapRef:
                name: inventory-config
```

For sensitive values, Kubernetes provides the Secret resource.

However, Kubernetes Secret objects are not automatically equivalent to a fully managed encrypted vault. Their security depends on API access controls, encryption-at-rest configuration, node security, and secret-delivery practices.

For stronger protection, consider external secret-management integrations and workload identity.

# 🗁 Environment Variables in CI/CD

CI/CD platforms often provide environment variables to build and deployment jobs.

Typical uses include:

* Registry authentication.
* Deployment credentials.
* Cloud authentication.
* Application configuration.
* Test database connection settings.

Recommended practices:

* Use protected secret variables.
* Restrict access to trusted branches and workflows.
* Prefer short-lived federated credentials where supported.
* Avoid exposing secrets to untrusted pull requests.
* Mask secrets in logs.
* Never echo secret values.
* Use separate credentials for different environments.
* Limit production access to approved deployment jobs.

A pipeline should receive only the credentials needed for its current task.

# 🗁 Security Risks of Environment Variables

Environment variables are convenient, but they have important limitations.

**Process inspection**

Users with sufficient operating-system privileges may inspect process environments.

**Application logging**

Debugging code may accidentally print configuration values.

**Crash reports**

Diagnostic tools may collect environment data.

**Container inspection**

Container configuration may expose environment values to authorized administrators.

**Child-process inheritance**

Child processes may inherit credentials they do not need.

**Frontend exposure**

Build-time variables may become public browser assets.

**CI/CD leakage**

Secrets may appear in pipeline output or job metadata.

**Host compromise**

An attacker with sufficient access to the host may obtain environment values from running processes or other system interfaces.

# 🗁 Reduce Environment Variable Exposure

Apply these practices:

* Use environment variables for runtime configuration, not as a universal secret vault.
* Restrict host and container administrative access.
* Avoid logging `process.env`.
* Redact credentials from error reporting.
* Limit the environment passed to child processes.
* Avoid passing secrets as command-line arguments.
* Never expose privileged values in frontend builds.
* Use dedicated secrets managers for sensitive production credentials.
* Rotate secrets if exposure is suspected.
* Keep deployment permissions tightly controlled.

Example of limiting child-process environment inheritance:

```typescript
import { spawn } from "node:child_process";

const child = spawn(
  "node",
  ["worker.js"],
  {
    env: {
      PATH: process.env.PATH ?? "",
      NODE_ENV: "production",
      WORKER_MODE: "background",
    },
    stdio: "inherit",
  }
);
```

This explicitly passes only the required environment values instead of inheriting the entire parent environment.

# 🗁 Environment Variables vs Secrets Managers

| Feature | Environment variables | Secrets manager |
|---|---|---|
| Configuration delivery | Built-in process mechanism | Dedicated service or integration |
| Encryption at rest | Depends on the storage and deployment mechanism | Commonly supported |
| Access control | Usually inherited from process and deployment permissions | Fine-grained identity and policy controls |
| Rotation | Usually requires deployment or injection changes | Often supports automated workflows |
| Auditing | Limited without external controls | Usually includes access auditing |
| Dynamic credentials | Requires additional implementation | Often supported |
| Versioning | External implementation | Commonly supported |
| Centralized inventory | Not inherent | Usually supported |
| Runtime retrieval | Possible through process environment | Often supported through APIs or agents |

Environment variables are useful for ordinary runtime configuration and some deployment-specific credentials.

A secrets manager is preferable when centralized access control, rotation, auditing, dynamic credentials, and controlled distribution are required.

# 🗁 Testing Environment Configuration

Applications should test both valid and invalid configuration.

Important test scenarios:

| Test | Expected behavior |
|---|---|
| Required variable missing | Application startup fails |
| Invalid port | Validation fails |
| Invalid boolean value | Validation fails |
| Missing database password | Startup fails |
| Unsupported environment name | Validation fails |
| Optional variable missing | Documented default is applied |
| Malformed URL | Configuration validation fails |
| Production secret absent | Deployment fails safely |

A configuration-validation test:

```typescript
import { describe, it, expect } from "vitest";

describe("Environment configuration", () => {
  it("rejects an invalid port", () => {
    const port = Number("invalid");

    expect(Number.isInteger(port)).toBe(false);
  });

  it("converts a valid port", () => {
    const port = Number("3000");

    expect(port).toBe(3000);
  });
});
```

For larger applications, isolate schema parsing into a function so tests can supply different environment objects without modifying global process state.

# 🗁 Production Deployment Checklist

**Configuration**

* [ ] Required variables are documented.
* [ ] Variable names follow consistent conventions.
* [ ] Values are validated during startup.
* [ ] Numeric and boolean values are explicitly parsed.
* [ ] Configuration is centralized.
* [ ] Defaults are appropriate for the deployment environment.

**Secret protection**

* [ ] Local `.env` files are excluded from Git.
* [ ] Production secrets are not committed.
* [ ] Secrets are not embedded in frontend bundles.
* [ ] Secret values are not printed in logs.
* [ ] Administrative access to runtime environments is restricted.
* [ ] Sensitive production credentials use an approved secret-delivery mechanism.

**Deployment**

* [ ] Development and production configurations are separated.
* [ ] CI/CD secret access is restricted.
* [ ] Container images do not contain credentials.
* [ ] Child processes receive only necessary environment values.
* [ ] Secret rotation and revocation procedures exist.
* [ ] Deployment failures do not reveal sensitive values.

# 🗁 Common Mistakes

| Mistake | Better practice |
|---|---|
| Assuming environment variables are encrypted | Use an appropriate secure storage and delivery mechanism |
| Committing `.env` files | Exclude local secret files from version control |
| Using production secrets locally | Create isolated development credentials |
| Exposing frontend secrets | Keep privileged credentials on the backend |
| Treating `"false"` as a boolean | Parse and validate values explicitly |
| Printing `process.env` | Log only approved non-sensitive configuration |
| Using environment variables as a complete vault | Use a dedicated secrets manager when needed |
| Passing every variable to child processes | Provide an explicit minimal environment |
| Assuming Docker `env_file` is secure storage | Use supported secret mechanisms |
| Ignoring configuration validation | Fail early when required configuration is invalid |

# 🗁 Summary

Environment variables provide a standard way to configure applications independently of their source code.

They are particularly useful for deployment-specific settings, runtime configuration, and controlled credential injection.

However, environment variables are not inherently encrypted, centrally managed, or protected against privileged process inspection.

Use them thoughtfully, validate their values, restrict access to execution environments, and use dedicated secrets-management platforms when stronger storage, auditing, rotation, and access-control capabilities are required.

# 🗁 References

* [Node.js — Environment Variables](https://nodejs.org/api/environment_variables.html)
* [Node.js — Process Environment](https://nodejs.org/api/process.html#processenv)
* [Node.js — CLI Environment File Options](https://nodejs.org/api/cli.html#--env-filefile)
* [Docker — Environment Variables](https://docs.docker.com/compose/how-tos/environment-variables/)
* [Docker — Secrets](https://docs.docker.com/engine/swarm/secrets/)
* [Kubernetes — ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
* [Kubernetes — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
* [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
* [OWASP Configuration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Configuration_Cheat_Sheet.html)
* [Twelve-Factor App — Config](https://12factor.net/config)
