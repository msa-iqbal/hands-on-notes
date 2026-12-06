# Environment Variables

Environment variables are key-value pairs provided to a running process by its operating environment. They are commonly used to configure applications without hardcoding environment-specific values into source code.

In DevOps, environment variables are widely used to configure application ports, runtime modes, database connections, service endpoints, feature flags, and credentials.

They allow the same application artifact to run in development, testing, staging, and production environments with different configurations.

# 🗁 What Are Environment Variables?

An environment variable consists of a name and a value.

Example:

```env
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=info
DATABASE_HOST=localhost
```

An application reads these values at runtime and uses them to determine its behavior.

For example:

```javascript
const port = process.env.APP_PORT || 3000;

console.log(`Application port: ${port}`);
```

Environment variables are usually inherited by child processes when they are started, unless the parent process changes or removes them.

# 🗁 Why Environment Variables Matter

Environment variables provide a flexible configuration mechanism for modern applications.

| Purpose | Example |
|---|---|
| Application Configuration | `APP_PORT=3000` |
| Runtime Environment | `NODE_ENV=production` |
| Database Configuration | `DATABASE_HOST=db.internal` |
| API Configuration | `API_BASE_URL=https://api.example.com` |
| Feature Flags | `ENABLE_CACHE=true` |
| Logging Configuration | `LOG_LEVEL=debug` |
| Credentials | `DATABASE_PASSWORD` |
| Deployment Configuration | `DEPLOY_REGION=ap-southeast-1` |

Benefits include:

* Separating configuration from application code.
* Supporting multiple deployment environments.
* Simplifying container configuration.
* Integrating with CI/CD pipelines.
* Allowing runtime configuration changes without modifying source code.
* Supporting automated infrastructure deployments.

# 🗁 Environment Variables vs. Hardcoded Configuration

Hardcoded configuration embeds values directly into application source code.

Example:

```javascript
const databaseHost = "localhost";
const databasePassword = "my-password";
const port = 3000;
```

This approach creates problems when the application moves between environments.

Using environment variables:

```javascript
const databaseHost = process.env.DATABASE_HOST;
const databasePassword = process.env.DATABASE_PASSWORD;
const port = Number(process.env.APP_PORT || 3000);
```

Now the same application code can run with different values.

| Feature | Hardcoded Configuration | Environment Variables |
|---|---|---|
| Configuration Changes | Requires source modification | Can change outside source code |
| Environment Separation | Difficult | Straightforward |
| Deployment Flexibility | Limited | High |
| Source Code Reuse | Reduced | Improved |
| Secret Handling | Often unsafe | More flexible, but requires protection |

Environment variables improve configuration management, but they do not automatically provide secure secret storage.

# 🗁 Environment Variables in Linux

Linux provides several commands for working with environment variables.

Display a variable:

```bash
echo "$HOME"
```

Display all exported environment variables:

```bash
printenv
```

Display a specific variable:

```bash
printenv PATH
```

Create a shell variable:

```bash
APP_ENV=development
```

Export a variable to child processes:

```bash
export APP_ENV=development
```

Run a command with a temporary environment variable:

```bash
APP_ENV=production node server.js
```

Remove an exported variable:

```bash
unset APP_ENV
```

A shell variable that has not been exported is generally not inherited by child processes.

# 🗁 Temporary and Persistent Environment Variables

Environment variables can be configured temporarily or persistently.

**Temporary Variables**

Temporary variables exist within the current shell session or a process environment.

Example:

```bash
export APP_ENV=development
```

The variable remains available in the current shell and its child processes. It normally disappears when the shell session ends.

**Persistent Variables**

Persistent variables are configured through shell startup files, operating-system configuration, or service-management configuration.

For example, a Bash user can add:

```bash
export APP_ENV=development
```

to:

```text
~/.bashrc
```

Reload the configuration:

```bash
source ~/.bashrc
```

For login-shell configuration, `~/.profile` or `~/.bash_profile` may be more appropriate depending on the shell and operating system.

System-wide environment configuration may be provided through files such as:

```text
/etc/environment
```

The exact mechanism depends on the process manager and operating environment.

# 🗁 Environment Variables in Windows

Windows supports environment variables at process, user, and system levels.

Display an environment variable in Command Prompt:

```cmd
echo %PATH%
```

Set a temporary variable:

```cmd
set APP_ENV=development
```

Display all variables:

```cmd
set
```

In PowerShell:

```powershell
$env:APP_ENV = "development"
```

Read a variable:

```powershell
$env:APP_ENV
```

Remove a variable from the current PowerShell process:

```powershell
Remove-Item Env:APP_ENV
```

Set a persistent user-level variable:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    "production",
    "User"
)
```

Set a persistent machine-level variable from an appropriately privileged PowerShell session:

```powershell
[Environment]::SetEnvironmentVariable(
    "APP_ENV",
    "production",
    "Machine"
)
```

Persistent changes generally affect newly started processes rather than automatically updating existing process environments.

# 🗁 Environment Variables in Node.js

Node.js exposes environment variables through `process.env`.

Read a variable:

```javascript
console.log(process.env.NODE_ENV);
```

Read a variable with a default:

```javascript
const port = process.env.PORT || "3000";
```

Convert a numeric variable:

```javascript
const port = Number(process.env.PORT ?? 3000);
```

Validate a required variable:

```javascript
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is required");
}
```

Environment variable values are represented as strings in `process.env`.

For example:

```env
APP_PORT=3000
ENABLE_CACHE=true
MAX_CONNECTIONS=20
```

Read and convert them explicitly:

```javascript
const port = Number(process.env.APP_PORT);
const enableCache = process.env.ENABLE_CACHE === "true";
const maxConnections = Number(process.env.MAX_CONNECTIONS);
```

Do not assume that a string containing `"false"` behaves like the boolean `false`.

# 🗁 Environment Variables in Node.js with dotenv

The `dotenv` package loads values from a `.env` file into `process.env`.

Install it:

```bash
npm install dotenv
```

Create a `.env` file:

```env
APP_ENV=development
APP_PORT=3000
DATABASE_URL=postgresql://localhost:5432/app
```

Load the file:

```javascript
import "dotenv/config";

console.log(process.env.APP_ENV);
console.log(process.env.APP_PORT);
```

Alternatively:

```javascript
import dotenv from "dotenv";

dotenv.config();

console.log(process.env.DATABASE_URL);
```

The package is useful for local development. In production, environment variables are commonly injected by the deployment platform, container runtime, or secret-management system.

# 🗁 The .env File

A `.env` file stores environment-specific key-value pairs.

Example:

```env
APP_NAME=MyApplication
APP_ENV=development
APP_PORT=3000

DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=application_db

ENABLE_CACHE=true
LOG_LEVEL=debug
```

A `.env` file is commonly used for local development and testing.

A project may contain multiple environment-specific files:

```text
.env
.env.development
.env.test
.env.production
.env.example
```

Loading precedence depends on the framework, library, and deployment setup. Do not assume that every environment file is automatically loaded.

# 🗁 The .env.example File

A `.env.example` file documents the variables required by an application without exposing actual secret values.

Example:

```env
APP_ENV=
APP_PORT=

DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=
DATABASE_USER=
DATABASE_PASSWORD=

PAYMENT_API_KEY=
```

This file can be committed to version control.

Developers can copy it to create their local configuration:

```bash
cp .env.example .env
```

The actual `.env` file should normally remain outside source control.

# 🗁 .gitignore for Environment Files

Environment files may contain credentials and sensitive configuration.

Add appropriate patterns to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

This prevents matching environment files from being added to Git by default.

Check whether a file is ignored:

```bash
git check-ignore -v .env
```

If a sensitive file has already been tracked, remove it from Git's index:

```bash
git rm --cached .env
```

Then commit the change.

Removing the file from the current Git tree does not remove it from previous commits. If credentials were exposed, revoke or rotate them and follow an appropriate repository-history cleanup process.

# 🗁 Environment Variable Naming Conventions

Consistent naming makes application configuration easier to understand.

Recommended conventions:

* Use descriptive names.
* Prefer uppercase letters for application-level variables.
* Use underscores to separate words.
* Use consistent prefixes.
* Avoid ambiguous abbreviations.
* Document required and optional variables.
* Avoid including sensitive values in variable names.

Examples:

```env
APP_ENV=production
APP_PORT=3000
DATABASE_URL=
DATABASE_POOL_SIZE=20
REDIS_HOST=redis.internal
REDIS_PORT=6379
PAYMENT_API_KEY=
SMTP_USERNAME=
SMTP_PASSWORD=
```

A prefix can group variables belonging to the same component.

```env
DATABASE_HOST=
DATABASE_PORT=
DATABASE_NAME=

REDIS_HOST=
REDIS_PORT=
REDIS_PASSWORD=
```

# 🗁 Environment-Specific Configuration

Applications usually run in multiple environments.

| Environment | Purpose |
|---|---|
| Development | Local application development |
| Testing | Automated and integration testing |
| Staging | Production-like validation |
| Production | Live application workloads |

Example:

**Development**

```env
APP_ENV=development
APP_DEBUG=true
DATABASE_HOST=localhost
LOG_LEVEL=debug
```

**Staging**

```env
APP_ENV=staging
APP_DEBUG=false
DATABASE_HOST=staging-db.internal
LOG_LEVEL=info
```

**Production**

```env
APP_ENV=production
APP_DEBUG=false
DATABASE_HOST=production-db.internal
LOG_LEVEL=warn
```

Production credentials should be separate from development and staging credentials.

# 🗁 Environment Variables in Docker

Docker supports passing environment variables to containers.

Using the `-e` option:

```bash
docker run -d \
  --name my-app \
  -e APP_ENV=production \
  -e APP_PORT=3000 \
  my-application:latest
```

Passing variables from the host:

```bash
export APP_ENV=production

docker run \
  -e APP_ENV \
  my-application:latest
```

Using an environment file:

```bash
docker run \
  --env-file .env \
  my-application:latest
```

Inspect container configuration:

```bash
docker inspect my-app
```

Container inspection can expose configured environment values to users with sufficient Docker access.

Avoid treating Docker environment variables as a secure secret-management system.

# 🗁 Environment Variables in Docker Compose

Docker Compose supports environment variables through several mechanisms.

Using the `environment` property:

```yaml
services:
  app:
    image: my-application:latest
    environment:
      APP_ENV: production
      APP_PORT: "3000"
```

Using an environment file:

```yaml
services:
  app:
    image: my-application:latest
    env_file:
      - .env
```

Using variable interpolation:

```yaml
services:
  app:
    image: my-application:${APP_VERSION}
    environment:
      APP_ENV: ${APP_ENV:-development}
```

Create a `.env` file:

```env
APP_VERSION=1.0.0
APP_ENV=production
```

Docker Compose uses a project environment file for interpolation and supports service-level `env_file` for supplying variables to containers. These are related but distinct mechanisms.

# 🗁 Environment Variables in Kubernetes

Kubernetes supports environment variables through Pod specifications.

Direct configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application
spec:
  containers:
    - name: app
      image: my-application:latest
      env:
        - name: APP_ENV
          value: production
        - name: APP_PORT
          value: "3000"
```

Load multiple values from a ConfigMap:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application
spec:
  containers:
    - name: app
      image: my-application:latest
      envFrom:
        - configMapRef:
            name: app-config
```

Load a specific value:

```yaml
env:
  - name: DATABASE_HOST
    valueFrom:
      configMapKeyRef:
        name: app-config
        key: database-host
```

Use Kubernetes Secrets for sensitive values:

```yaml
env:
  - name: DATABASE_PASSWORD
    valueFrom:
      secretKeyRef:
        name: app-secrets
        key: database-password
```

ConfigMaps are intended for non-confidential configuration. Sensitive values should use appropriate secret-management mechanisms.

# 🗁 Environment Variables in CI/CD

CI/CD platforms use environment variables to configure build and deployment processes.

Example GitHub Actions workflow:

```yaml
name: Build Application

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    env:
      NODE_ENV: production

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Install Dependencies
        run: npm ci

      - name: Build
        run: npm run build
```

A variable can be defined at workflow, job, or step scope.

Example step-level configuration:

```yaml
- name: Run Tests
  env:
    TEST_DATABASE_URL: ${{ vars.TEST_DATABASE_URL }}
  run: npm test
```

For sensitive credentials, use the platform's protected secret mechanism rather than ordinary configuration variables.

# 🗁 Environment Variables in Nginx

Nginx has its own configuration model and does not automatically expand arbitrary shell environment variables in every directive.

For example, a shell variable:

```bash
export BACKEND_HOST=backend.internal
```

cannot simply be assumed to work in a normal Nginx configuration file:

```nginx
proxy_pass http://$BACKEND_HOST;
```

Common approaches include:

* Generating configuration files from templates.
* Using supported environment substitution mechanisms in container images.
* Configuring upstream addresses explicitly.
* Managing configuration through deployment automation.

Example configuration template:

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://${BACKEND_HOST};
    }
}
```

A deployment process can substitute the variable before Nginx loads the generated configuration.

# 🗁 Environment Variables in Systemd

Systemd services can receive environment variables through unit configuration.

Example:

```ini
[Unit]
Description=Node.js Application

[Service]
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/node server.js
Environment=APP_ENV=production
Environment=APP_PORT=3000
EnvironmentFile=/etc/myapp/myapp.env
Restart=always
User=myapp

[Install]
WantedBy=multi-user.target
```

Example environment file:

```env
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=info
```

Reload systemd configuration:

```bash
sudo systemctl daemon-reload
```

Restart the application:

```bash
sudo systemctl restart myapp
```

Check service status:

```bash
sudo systemctl status myapp
```

Environment files used by systemd should have appropriate ownership and permissions. Do not assume they provide encryption.

# 🗁 Required and Optional Environment Variables

Applications should distinguish between required and optional configuration.

Required variables must be present for the application to operate correctly.

Optional variables can have safe defaults.

Example:

```javascript
const requiredVariables = [
  "DATABASE_URL",
  "PAYMENT_API_KEY",
];

for (const name of requiredVariables) {
  if (!process.env[name]) {
    throw new Error(`Missing required environment variable: ${name}`);
  }
}

const port = Number(process.env.APP_PORT ?? 3000);
const logLevel = process.env.LOG_LEVEL ?? "info";
```

This prevents an application from silently running with incomplete production configuration.

# 🗁 Environment Variable Validation

Environment variables are external input and should be validated.

A simple validation example:

```javascript
const port = Number(process.env.APP_PORT);

if (!Number.isInteger(port) || port < 1 || port > 65535) {
  throw new Error("APP_PORT must be a valid TCP port");
}

const environment = process.env.APP_ENV;

const allowedEnvironments = [
  "development",
  "test",
  "staging",
  "production",
];

if (!allowedEnvironments.includes(environment)) {
  throw new Error("APP_ENV is invalid");
}
```

For larger applications, configuration libraries such as Zod, Joi, or Envalid can provide structured validation.

Example using Zod:

```javascript
import { z } from "zod";

const configSchema = z.object({
  APP_ENV: z.enum([
    "development",
    "test",
    "staging",
    "production",
  ]),
  APP_PORT: z.coerce.number().int().min(1).max(65535),
  DATABASE_URL: z.string().url(),
});

const config = configSchema.parse(process.env);

console.log(config.APP_ENV);
```

Validation should happen early during application initialization.

# 🗁 Environment Variable Precedence

Applications may receive the same variable from multiple sources.

For example:

```text
Default Configuration
        |
        v
Configuration File
        |
        v
Environment Variables
        |
        v
Runtime Overrides
```

The actual precedence depends on the framework and application design.

A common approach is:

1. Define safe application defaults.
2. Load non-sensitive configuration files if needed.
3. Apply deployment-provided environment variables.
4. Validate the final configuration.
5. Start the application.

Document precedence clearly to prevent unexpected behavior.

# 🗁 Environment Variables and Security

Environment variables are convenient but are not automatically secure.

Potential exposure paths include:

* Process inspection.
* Container inspection.
* Debugging tools.
* Crash reports.
* Diagnostic output.
* Application logs.
* CI/CD execution logs.
* Child processes.
* Misconfigured deployment systems.

Security practices:

* Never print sensitive environment values.
* Use dedicated secret managers for important credentials.
* Restrict access to process and container inspection.
* Avoid exposing environment configuration through public endpoints.
* Use separate credentials for each environment.
* Rotate credentials after accidental exposure.
* Avoid passing secrets through shell command arguments when safer mechanisms exist.
* Restrict CI/CD log access.
* Validate environment variable input.

Environment variables are a configuration delivery mechanism, not a replacement for secret management.

# 🗁 Environment Variables and Twelve-Factor Applications

The Twelve-Factor App methodology recommends storing deploy-specific configuration in the environment.

This approach separates code from deployment-specific settings.

For example:

```text
Same Application Artifact
        |
        +---- Development Environment
        |
        +---- Staging Environment
        |
        +---- Production Environment
```

Each environment supplies its own configuration without requiring application code changes.

This improves portability and makes deployments easier to automate.

# 🗁 Common Environment Variable Problems

| Problem | Cause | Solution |
|---|---|---|
| Variable is undefined | Not exported or injected | Check process environment |
| Incorrect application port | String or invalid value | Validate and convert types |
| Wrong configuration loaded | Unexpected precedence | Document loading order |
| Secrets committed to Git | Missing ignore rules | Configure `.gitignore` and rotate exposed credentials |
| Container cannot access variable | Incorrect Compose or Docker configuration | Inspect runtime environment configuration |
| Kubernetes Pod has missing value | Incorrect ConfigMap or Secret reference | Validate resource names and keys |
| Service ignores changes | Process was not restarted or reloaded | Restart or reload the service |
| Boolean behaves unexpectedly | String values are not parsed | Convert explicitly |
| Production uses development settings | Incorrect deployment configuration | Validate environment-specific settings |
| Variable appears in logs | Unsafe diagnostic output | Redact sensitive values |

# 🗁 Environment Variables Best Practices

* Separate application configuration from source code.
* Use descriptive and consistent variable names.
* Document required and optional variables.
* Provide a `.env.example` template.
* Keep real `.env` files out of source control.
* Validate configuration during startup.
* Convert strings into appropriate data types.
* Use safe defaults only for genuinely optional values.
* Keep credentials separate across environments.
* Prefer dedicated secret managers for sensitive production credentials.
* Avoid logging environment values.
* Restrict access to process and container inspection.
* Document configuration precedence.
* Restart or reload processes when configuration changes require it.
* Review environment configuration during deployment audits.

# 🗁 Practical Environment Configuration Workflow

A typical application deployment can follow this workflow:

```mermaid id="m74s8j"
flowchart TD
    A["Define Configuration Schema"] --> B["Prepare Environment Values"]
    B --> C["Inject Configuration"]
    C --> D["Retrieve Secret Values"]
    D --> E["Validate Configuration"]
    E --> F{"Configuration Valid?"}
    F -->|No| G["Fail Application Startup"]
    F -->|Yes| H["Initialize Application"]
    H --> I["Run Health Checks"]
    I --> J["Monitor Application"]
```

This ensures that an application starts only when its required configuration is available and valid.

# 🗁 Key Takeaways

* Environment variables provide runtime configuration to processes.
* They separate application code from environment-specific settings.
* Linux, Windows, Node.js, Docker, Kubernetes, and CI/CD systems support environment variables.
* `.env` files are useful for local development.
* `.env.example` documents configuration without exposing credentials.
* Environment variable values are generally strings and require explicit type conversion.
* Required configuration should be validated during startup.
* Docker Compose and Kubernetes provide mechanisms for injecting configuration.
* Environment variables are not encrypted secret storage.
* Production credentials should use appropriate secret-management mechanisms.
* Consistent naming, validation, access control, and documentation improve configuration reliability.
