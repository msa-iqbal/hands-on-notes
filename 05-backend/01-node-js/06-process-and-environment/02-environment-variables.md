# Node.js Environment Variables

Environment variables are configuration values provided to a running process by its operating system or execution environment.

Node.js applications use environment variables to access configuration without hardcoding environment-specific values into source code.

They are commonly used to configure:

* Application environments.
* Server ports.
* Database connections.
* API credentials.
* Authentication secrets.
* Logging levels.
* External service URLs.
* Feature flags.
* Deployment-specific settings.

Environment variables are especially important in backend development because the same application may run in development, testing, staging, and production environments.

# 🗁 What Are Environment Variables?

An environment variable is a named value associated with a process.

For example:

```text
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://localhost:5432/mydb
```

These values can be provided when starting a Node.js application.

Node.js accesses them through `process.env`.

Example:

```javascript
console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
```

Environment variables allow an application to change its behavior without modifying its source code.

# 🗁 Why Environment Variables Matter

Consider an application that connects to a database.

Hardcoding the connection string is problematic:

```javascript
const databaseUrl =
  "postgresql://admin:password123@localhost:5432/mydb";
```

This creates several problems:

* Credentials become part of the source code.
* Different environments require source-code changes.
* Secrets can accidentally be committed to Git.
* Configuration becomes difficult to manage.
* Deployment becomes less flexible.

Instead, use an environment variable:

```javascript
const databaseUrl = process.env.DATABASE_URL;
```

Now the database connection can be configured externally.

This separates application code from environment-specific configuration.

# 🗁 Accessing Environment Variables with process.env

Node.js exposes environment variables through the global `process.env` object.

Example:

```javascript
console.log(process.env);
```

This returns an object containing the environment variables available to the current process.

Access an individual variable:

```javascript
const environment = process.env.NODE_ENV;

console.log(environment);
```

Access multiple variables:

```javascript
const port = process.env.PORT;

const databaseUrl = process.env.DATABASE_URL;

const environment = process.env.NODE_ENV;

console.log({
  port,
  databaseUrl,
  environment,
});
```

Environment variable names are conventionally written in uppercase with underscores separating words.

Examples:

```text
NODE_ENV
DATABASE_URL
JWT_SECRET
API_BASE_URL
MAX_CONNECTIONS
```

# 🗁 Environment Variable Values Are Strings

Values accessed through `process.env` are represented as strings.

Example:

```javascript
process.env.PORT = "3000";

console.log(typeof process.env.PORT);
```

Output:

```text
string
```

Even values that look like numbers or booleans are strings.

```javascript
process.env.DEBUG = "true";
process.env.MAX_CONNECTIONS = "10";

console.log(typeof process.env.DEBUG);
console.log(typeof process.env.MAX_CONNECTIONS);
```

Both results are:

```text
string
```

Convert values to their intended types before using them.

Example:

```javascript
const port = Number(process.env.PORT);

const debug = process.env.DEBUG === "true";

const maxConnections = Number(
  process.env.MAX_CONNECTIONS
);
```

# 🗁 Setting Environment Variables on Linux and macOS

You can define environment variables directly in the terminal.

Example:

```bash
NODE_ENV=development node app.js
```

Multiple variables can be provided in the same command:

```bash
NODE_ENV=production PORT=3000 node app.js
```

These variables are available to the launched process and its child processes that inherit the environment.

They do not permanently modify your operating system's environment.

# 🗁 Setting Environment Variables on Windows PowerShell

In PowerShell, use the `$env:` syntax.

Example:

```powershell
$env:NODE_ENV="development"

node app.js
```

Set multiple variables:

```powershell
$env:NODE_ENV="production"

$env:PORT="3000"

node app.js
```

The variables remain available in the current PowerShell session until they are changed, removed, or the session ends.

Remove a variable:

```powershell
Remove-Item Env:NODE_ENV
```

# 🗁 Setting Environment Variables on Windows Command Prompt

In Windows Command Prompt, use the `set` command.

Example:

```cmd
set NODE_ENV=development

node app.js
```

Set multiple variables:

```cmd
set NODE_ENV=production

set PORT=3000

node app.js
```

To set a variable for a single command:

```cmd
set NODE_ENV=production&&node app.js
```

The `set` command modifies the environment of the current Command Prompt session.

# 🗁 Reading Environment Variables in Node.js

Example application:

```javascript
const environment = process.env.NODE_ENV ?? "development";

const port = Number(process.env.PORT ?? 3000);

console.log("Environment:", environment);

console.log("Port:", port);
```

If the variables are not provided, the application uses the fallback values.

The nullish coalescing operator (`??`) uses the fallback only when the left-hand value is `null` or `undefined`.

An empty string does not trigger the fallback.

# 🗁 Using Default Values

Environment variables are not always defined.

You should provide sensible defaults for optional configuration.

Example:

```javascript
const config = {
  host: process.env.HOST ?? "127.0.0.1",

  port: Number(process.env.PORT ?? 3000),

  environment: process.env.NODE_ENV ?? "development",

  logLevel: process.env.LOG_LEVEL ?? "info",
};

console.log(config);
```

For required configuration, do not silently substitute a default that could hide a deployment mistake.

Example:

```javascript
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is required");
}
```

This causes the application to fail during startup rather than running with an invalid configuration.

# 🗁 Understanding NODE_ENV

`NODE_ENV` is a commonly used environment variable in Node.js applications.

It identifies the environment in which the application is running.

Common values include:

| Value | Purpose |
| --- | --- |
| `development` | Local development |
| `test` | Automated testing |
| `production` | Production deployment |

Example:

```javascript
const environment = process.env.NODE_ENV;

if (environment === "production") {
  console.log("Production configuration enabled");
} else if (environment === "test") {
  console.log("Test configuration enabled");
} else {
  console.log("Development configuration enabled");
}
```

Node.js itself does not automatically configure every application based on `NODE_ENV`.

Libraries and frameworks may use it to enable or disable specific behavior.

# 🗁 Environment-Specific Configuration

Applications often require different configuration values in different environments.

Example:

| Configuration | Development | Production |
| --- | --- | --- |
| `NODE_ENV` | `development` | `production` |
| `PORT` | `3000` | `8080` |
| `LOG_LEVEL` | `debug` | `info` |
| Database | Local database | Managed database |
| Debugging | Enabled | Restricted |
| Error details | Detailed | Sanitized |

The application code can remain the same while the execution environment supplies different values.

# 🗁 Using .env Files

A `.env` file is a text file commonly used to store environment-variable definitions for local development.

Example project structure:

```text
project/
├── src/
│   └── app.js
├── .env
├── .env.example
├── .gitignore
└── package.json
```

Example `.env`:

```dotenv
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/mydb
LOG_LEVEL=debug
```

A `.env` file does not automatically become available through `process.env` merely because it exists.

You must load it using a supported mechanism.

# 🗁 Loading .env Files with Node.js

Modern Node.js provides native support for loading `.env` files.

Use the `--env-file` command-line option:

```bash
node --env-file=.env src/app.js
```

Node.js loads the variables from the specified file into the process environment.

Your application can then access them normally:

```javascript
console.log(process.env.PORT);

console.log(process.env.DATABASE_URL);
```

You can also use the programmatic API:

```javascript
import { loadEnvFile } from "node:process";

loadEnvFile();

console.log(process.env.PORT);
```

The default file is `.env` in the current working directory.

You can specify another file:

```javascript
import { loadEnvFile } from "node:process";

loadEnvFile(".env.production");
```

The native `.env` support is available in modern Node.js releases. Check the documentation for the exact version requirements and current stability status when targeting older runtimes.

# 🗁 Understanding .env File Syntax

A `.env` file generally contains key-value pairs.

Example:

```dotenv
PORT=3000

NODE_ENV=development

APP_NAME=My Backend Application

DEBUG=true

DATABASE_URL="postgresql://localhost:5432/mydb"
```

Common syntax rules:

* Use `KEY=VALUE` format.
* Each variable normally occupies its own line.
* Quotes can be used for values containing spaces.
* Empty values are allowed.
* Comments can be written using `#`.
* Values are interpreted as strings.
* Do not write JavaScript assignments such as `const PORT = 3000`.

Example with comments:

```dotenv
# Application configuration

NODE_ENV=development

# Server configuration

PORT=3000

# Logging configuration

LOG_LEVEL=debug
```

# 🗁 Understanding .env.example

An `.env.example` file documents the environment variables required by the application.

Example:

```dotenv
NODE_ENV=development

PORT=3000

DATABASE_URL=

JWT_SECRET=

LOG_LEVEL=debug
```

It should contain variable names and safe example values, not real production credentials.

This file helps developers understand the configuration needed to run the project.

# 🗁 Protecting .env Files with .gitignore

Real `.env` files may contain sensitive information.

They should normally not be committed to version control.

Add the following to `.gitignore`:

```gitignore
.env

.env.*

!.env.example
```

This ignores `.env` and environment-specific `.env` files while allowing `.env.example` to be committed.

If a secret has already been committed, adding it to `.gitignore` does not remove it from Git history.

Rotate the exposed credential and handle repository history separately.

# 🗁 Understanding Environment Variable Precedence

Environment variables can come from multiple sources:

* Variables inherited from the operating system.
* Variables assigned in the shell.
* Variables provided by a process manager.
* Variables loaded from `.env` files.
* Variables provided by a container or deployment platform.

Precedence depends on the mechanism used.

For Node.js's native `--env-file` option, variables already present in the process environment take precedence over values from the file.

Example:

```bash
PORT=5000 node --env-file=.env app.js
```

If `.env` contains:

```dotenv
PORT=3000
```

The application sees:

```javascript
console.log(process.env.PORT);
```

Output:

```text
5000
```

When using multiple environment files, understand their loading order and precedence rather than assuming every tool behaves identically.

# 🗁 Using Multiple .env Files

A project may use separate files for different environments.

Example:

```text
.env
.env.development
.env.test
.env.production
```

You can select a specific file when starting the application.

```bash
node --env-file=.env.development src/app.js
```

Production deployment should generally receive configuration from its deployment environment or secret-management system rather than depending on a production `.env` file stored in the application repository.

# 🗁 Validating Environment Variables

Environment configuration should be validated before the application starts.

A missing or invalid variable can cause runtime failures that are difficult to diagnose.

Example:

```javascript
const requiredVariables = [
  "DATABASE_URL",
  "JWT_SECRET",
];

for (const variable of requiredVariables) {
  if (!process.env[variable]) {
    throw new Error(
      `Missing required environment variable: ${variable}`
    );
  }
}
```

Validate numeric values as well.

```javascript
const port = Number(process.env.PORT ?? 3000);

if (
  !Number.isInteger(port) ||
  port < 1 ||
  port > 65535
) {
  throw new Error("PORT must be a valid TCP port");
}
```

For larger applications, use a schema-validation library such as Zod or Joi.

Example with Zod:

```javascript
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum([
    "development",
    "test",
    "production",
  ]).default("development"),

  PORT: z.coerce
    .number()
    .int()
    .min(1)
    .max(65535)
    .default(3000),

  DATABASE_URL: z.string().min(1),

  JWT_SECRET: z.string().min(32),
});

const env = envSchema.parse(process.env);

export const config = {
  environment: env.NODE_ENV,

  port: env.PORT,

  databaseUrl: env.DATABASE_URL,

  jwtSecret: env.JWT_SECRET,
};
```

The schema ensures that configuration is checked once, during application initialization.

# 🗁 Creating a Centralized Configuration Module

Instead of accessing `process.env` throughout the application, create a dedicated configuration module.

Example project structure:

```text
src/
├── config/
│   └── env.js
├── services/
├── routes/
└── app.js
```

Example `src/config/env.js`:

```javascript
import { z } from "zod";

const schema = z.object({
  NODE_ENV: z.enum([
    "development",
    "test",
    "production",
  ]).default("development"),

  PORT: z.coerce
    .number()
    .int()
    .min(1)
    .max(65535)
    .default(3000),

  DATABASE_URL: z.string().min(1),
});

const parsed = schema.safeParse(process.env);

if (!parsed.success) {
  console.error(
    "Invalid environment configuration:",
    parsed.error.flatten().fieldErrors
  );

  process.exitCode = 1;

  throw new Error("Environment configuration is invalid");
}

export const env = Object.freeze({
  environment: parsed.data.NODE_ENV,

  port: parsed.data.PORT,

  databaseUrl: parsed.data.DATABASE_URL,
});
```

Use the configuration elsewhere:

```javascript
import { env } from "./config/env.js";

console.log(env.environment);

console.log(env.port);
```

Benefits:

* Centralized configuration.
* Consistent validation.
* Easier testing.
* Fewer direct dependencies on `process.env`.
* Better separation between infrastructure and application logic.

# 🗁 Handling Secrets and Sensitive Configuration

Environment variables are commonly used to provide secrets to applications.

Examples include:

```text
DATABASE_URL
JWT_SECRET
API_KEY
SMTP_PASSWORD
```

However, environment variables are not a complete secrets-management solution.

Depending on the operating system and deployment environment, process environments may be accessible through diagnostic tools, process inspection, crash reports, or privileged accounts.

Production applications should use appropriate secret-management facilities when available.

Examples include:

* Cloud secret managers.
* Container orchestration secrets.
* Dedicated secrets-management platforms.
* Restricted deployment configuration.
* Runtime secret injection.

Important practices:

* Never commit real secrets to Git.
* Do not print secrets in application logs.
* Restrict access to deployment configuration.
* Rotate credentials when they are exposed.
* Use separate credentials for different environments.
* Avoid passing secrets through command-line arguments when they may appear in process listings.
* Use least-privilege credentials.
* Keep `.env` files out of public repositories.

# 🗁 Environment Variables in Child Processes

Child processes generally inherit the parent process environment unless configured otherwise.

Example:

```javascript
import { spawn } from "node:child_process";

const child = spawn(
  "node",
  ["worker.js"],
  {
    env: {
      ...process.env,
      WORKER_MODE: "background",
    },

    stdio: "inherit",
  }
);

child.on("exit", (code) => {
  console.log("Worker exited:", code);
});
```

The child process receives the inherited environment plus the additional `WORKER_MODE` variable.

You can also provide a completely different environment:

```javascript
spawn("node", ["worker.js"], {
  env: {
    NODE_ENV: "production",
    WORKER_MODE: "isolated",
  },
});
```

In that case, only the explicitly provided environment variables are passed.

Be careful not to accidentally omit variables required by the child process.

# 🗁 Modifying Environment Variables at Runtime

You can assign values to `process.env` during execution.

Example:

```javascript
process.env.APP_MODE = "background";

console.log(process.env.APP_MODE);
```

However, modifying `process.env` is not the same as changing the operating system's persistent environment configuration.

The change affects the current process environment and may be inherited by subsequently created child processes.

Do not use runtime mutation as a substitute for a well-defined configuration system.

# 🗁 Environment Variables and Docker

Docker containers commonly receive configuration through environment variables.

Example:

```bash
docker run \
  -e NODE_ENV=production \
  -e PORT=3000 \
  my-backend-image
```

You can also provide an environment file:

```bash
docker run \
  --env-file .env \
  my-backend-image
```

Inside the container, Node.js can access the variables normally:

```javascript
console.log(process.env.NODE_ENV);

console.log(process.env.PORT);
```

For sensitive production values, use the deployment platform's secret-management capabilities rather than treating a plain environment file as a secure vault.

# 🗁 Environment Variables in Production

Production applications should receive configuration from their deployment environment.

Common production configuration includes:

* Database connection strings.
* Server ports.
* Authentication secrets.
* External API credentials.
* Logging levels.
* Cache connection settings.
* Message broker configuration.
* Service endpoints.

A typical production startup command might be:

```bash
NODE_ENV=production node src/app.js
```

On Windows, configure the variables using the appropriate shell or deployment platform.

For production deployments, the process manager, container platform, or hosting provider usually supplies these values.

# 🗁 Common Mistakes

**Hardcoding secrets**

```javascript
const secret = "my-super-secret-key";
```

Use externally supplied configuration instead.

**Assuming environment variables are numbers**

```javascript
const port = process.env.PORT;
```

Convert and validate the value before using it.

**Assuming .env files load automatically**

A `.env` file requires a loader, such as Node.js's `--env-file` option.

**Committing .env files**

Real credentials should not be committed to version control.

**Using empty values as valid configuration**

An empty string may pass a simple existence check if the application only checks whether a variable is defined.

Validate the actual content.

**Logging sensitive configuration**

Avoid printing complete environment objects because they may contain credentials.

**Using development configuration in production**

Keep environment-specific values separate and validate the production configuration at startup.

**Relying on defaults for required secrets**

A missing authentication secret or database connection string should normally prevent the application from starting.

# 🗁 Best Practices

* Access environment variables through `process.env`.
* Use uppercase variable names with underscores.
* Convert string values to the required data types.
* Validate configuration during application startup.
* Use sensible defaults only for optional settings.
* Keep configuration in a centralized module.
* Use `.env` files primarily for local development.
* Commit `.env.example`, not real `.env` files.
* Add environment files containing secrets to `.gitignore`.
* Use secret managers or platform-provided secrets for production.
* Never expose secrets through logs or error messages.
* Keep separate configurations for development, testing, staging, and production.
* Understand environment-variable precedence.
* Pass only the necessary environment variables to child processes.
* Avoid changing configuration unpredictably at runtime.

# 🗁 Practical Exercises

* Read `NODE_ENV` using `process.env`.
* Set environment variables in Linux or macOS.
* Set environment variables using Windows PowerShell.
* Set environment variables using Windows Command Prompt.
* Create a `.env` file for a Node.js application.
* Load `.env` using Node.js's `--env-file` option.
* Load an environment file programmatically.
* Create a `.env.example` file.
* Configure `.gitignore` to exclude real environment files.
* Convert `PORT` from a string to a number.
* Validate a required `DATABASE_URL`.
* Build a centralized configuration module.
* Validate configuration using Zod.
* Configure different values for development and production.
* Pass environment variables to a child process.
* Run a Node.js application inside Docker with environment variables.
* Identify and remove sensitive information from application logs.
* Build a small application that refuses to start when required configuration is missing.

# 🗁 Key Takeaways

* Environment variables provide runtime configuration to processes.
* Node.js accesses environment variables through `process.env`.
* Environment variable values are strings.
* Numeric and boolean values must be converted explicitly.
* `NODE_ENV` is commonly used to identify application environments.
* `.env` files provide a convenient local configuration mechanism.
* Modern Node.js supports `.env` loading through `--env-file` and `node:process`.
* `.env` files do not load automatically without a supported loading mechanism.
* `.env.example` documents required configuration without exposing real credentials.
* Real `.env` files should normally be excluded from Git.
* Environment-variable validation prevents invalid application startup.
* Centralized configuration improves maintainability and testability.
* Production secrets should be managed through appropriate deployment and secret-management systems.
* Child processes can inherit environment variables from their parent process.
* Separating configuration from application code makes backend applications easier to deploy and maintain.
