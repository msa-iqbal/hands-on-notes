# Docker Compose Environment Configuration

Environment configuration in Docker Compose allows applications to receive different settings depending on their execution environment.

A typical application may require different configuration values for:

* Development.
* Testing.
* Staging.
* Production.

Examples of configurable values include:

* Application environment.
* Database connection details.
* API endpoints.
* Application ports.
* Logging levels.
* Feature flags.
* External service credentials.

Docker Compose supports environment variables, environment files, variable interpolation, and environment-specific Compose configurations.

# 🗁 Environment Variables

Environment variables provide runtime configuration to containers.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: production
      PORT: "3000"
      LOG_LEVEL: info
```

The variables become available inside the container.

Inspect them:

```bash
docker compose exec backend printenv
```

Read a specific variable:

```bash
docker compose exec backend printenv NODE_ENV
```

Environment variables are useful for separating application configuration from application code.

# 🗁 Environment Mapping Syntax

Mapping syntax defines variables as key-value pairs.

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: production
      PORT: "3000"
      DEBUG: "false"
```

This is generally the most readable format for Compose configuration.

Quote values when their intended type or interpretation could be ambiguous.

For example:

```yaml
environment:
  PORT: "3000"
  ENABLE_FEATURE: "false"
```

Environment variables are strings inside the container, even when their values represent numbers or Boolean settings.

# 🗁 Environment List Syntax

Compose also supports list syntax.

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      - NODE_ENV=production
      - PORT=3000
      - LOG_LEVEL=info
```

Both mapping and list syntax can define container environment variables.

Prefer mapping syntax when configuration readability is important.

# 🗁 Passing Host Environment Variables

Compose can pass environment variables from the shell environment into containers.

Example:

```bash
export APP_ENV=production
export APP_PORT=3000
```

Compose configuration:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: ${APP_ENV}
      PORT: ${APP_PORT}
```

Start the application:

```bash
docker compose up -d
```

Compose interpolates the variables before creating the container.

The values are then available inside the container.

# 🗁 Variable Interpolation

Variable interpolation allows Compose configuration values to be dynamically resolved.

Basic syntax:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: ${APP_ENV}
```

Compose looks for `APP_ENV` in its interpolation environment.

Default value syntax:

```yaml
environment:
  NODE_ENV: ${APP_ENV:-development}
```

If `APP_ENV` is unset or empty, `development` is used.

Alternative default syntax:

```yaml
environment:
  NODE_ENV: ${APP_ENV-development}
```

Here, the default applies only when `APP_ENV` is unset. An explicitly empty value remains empty.

Required variable syntax:

```yaml
environment:
  DATABASE_URL: ${DATABASE_URL:?DATABASE_URL must be provided}
```

Compose reports an error if the variable is unset or empty.

Required variable without an empty-value check:

```yaml
environment:
  DATABASE_URL: ${DATABASE_URL?DATABASE_URL must be set}
```

This requires the variable to be set, but an empty value is accepted.

# 🗁 Variable Interpolation Operators

| Syntax | Behavior |
|---|---|
| `${VAR}` | Substitutes the variable value |
| `${VAR:-default}` | Uses default when unset or empty |
| `${VAR-default}` | Uses default when unset |
| `${VAR:?message}` | Errors when unset or empty |
| `${VAR?message}` | Errors when unset |
| `${VAR:+replacement}` | Uses replacement when set and non-empty |
| `${VAR+replacement}` | Uses replacement when set |

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: ${APP_ENV:-development}
      LOG_LEVEL: ${LOG_LEVEL:-info}
      DATABASE_URL: ${DATABASE_URL:?Database URL is required}
```

These expressions make configuration more flexible and help validate required settings.

# 🗁 The `.env` File

Docker Compose automatically reads a `.env` file from the project directory or working directory used for Compose configuration.

Example project:

```text
my-app/
├── compose.yaml
└── .env
```

Example `.env`:

```env
APP_ENV=development
APP_PORT=3000
LOG_LEVEL=debug
```

Compose file:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: ${APP_ENV}
      PORT: ${APP_PORT}
      LOG_LEVEL: ${LOG_LEVEL}
```

Start the application:

```bash
docker compose up -d
```

Compose uses the `.env` file to resolve variable references in the Compose configuration.

An important distinction:

**A `.env` file used for Compose interpolation does not automatically inject every variable into containers.**

To pass variables into a container, reference them through `environment` or `env_file`.

# 🗁 Environment Files

The `env_file` property loads variables from one or more files into a service container.

Example:

```text
my-app/
├── compose.yaml
├── backend.env
└── database.env
```

Compose configuration:

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - backend.env

  database:
    image: postgres:17
    env_file:
      - database.env
```

Example `backend.env`:

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

Example `database.env`:

```env
POSTGRES_USER=appuser
POSTGRES_PASSWORD=local-password
POSTGRES_DB=appdb
```

These files provide environment variables directly to their respective containers.

# 🗁 Multiple Environment Files

A service can load multiple environment files.

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - common.env
      - backend.env
      - production.env
```

When variables are defined more than once, later files generally override earlier files.

Variables explicitly declared under the service's `environment` property take precedence over values loaded through `env_file`, including empty values.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - backend.env
    environment:
      NODE_ENV: production
```

The final container value of `NODE_ENV` is `production`.

# 🗁 Optional Environment Files

Compose supports optional environment files using long syntax.

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - path: .env
        required: true
      - path: .env.local
        required: false
```

The first file is required.

The second file is optional and can be omitted when it does not exist.

This is useful when developers have local configuration files that should not be required in every environment.

# 🗁 Raw Environment Files

The `format: raw` option allows environment values to be passed without Compose interpreting their contents as interpolation expressions.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - path: backend.env
        format: raw
```

Example `backend.env`:

```env
TEMPLATE=${APP_NAME}
SECRET_TOKEN=$special-value
```

With raw format, Compose preserves the literal values rather than applying its normal interpolation rules to them.

Support depends on the installed Docker Compose version.

# 🗁 Environment Variable Precedence

Docker Compose supports several sources of environment variables.

Understanding precedence is important when multiple sources define the same variable.

A simplified precedence order, from higher to lower, is:

1. Values supplied through `docker compose run -e`.
2. Values specified through service `environment` or `env_file`, when resolved from shell or Compose environment interpolation.
3. Values specified directly in service `environment`.
4. Values loaded through service `env_file`.
5. Image-level `ENV` defaults.

The exact outcome depends on how a variable is supplied and whether it is explicitly set or inherited.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - backend.env
    environment:
      NODE_ENV: production
```

If `backend.env` contains:

```env
NODE_ENV=development
```

The container receives:

```text
NODE_ENV=production
```

The service-level `environment` declaration takes precedence over `env_file`.

# 🗁 Using Multiple Compose Files

Docker Compose can combine multiple Compose files.

This is useful for separating common application configuration from environment-specific settings.

Example structure:

```text
my-app/
├── compose.yaml
├── compose.dev.yaml
└── compose.prod.yaml
```

Base configuration:

```yaml
# compose.yaml

services:
  backend:
    build: ./backend
    environment:
      NODE_ENV: production
```

Development configuration:

```yaml
# compose.dev.yaml

services:
  backend:
    environment:
      NODE_ENV: development
    volumes:
      - ./backend:/app
    ports:
      - "3000:3000"
```

Production configuration:

```yaml
# compose.prod.yaml

services:
  backend:
    image: my-backend:1.0
    restart: unless-stopped
```

Run the development configuration:

```bash
docker compose -f compose.yaml -f compose.dev.yaml up -d
```

Run the production configuration:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

Compose merges the files in the order provided.

Later files can override or extend configuration from earlier files.

# 🗁 Compose File Merging

Compose merges configuration according to property-specific rules.

For example, a later file can override a scalar property:

Base file:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: production
```

Override file:

```yaml
services:
  backend:
    environment:
      NODE_ENV: development
```

Merged configuration:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: development
```

For sequence properties, Compose applies merge rules that depend on the property. Some sequences are combined, while others have unique deduplication or override behavior.

Always inspect the final result:

```bash
docker compose -f compose.yaml -f compose.dev.yaml config
```

# 🗁 Environment-Specific Configuration

A practical project can organize configuration by environment.

Example:

```text
my-app/
├── compose.yaml
├── compose.dev.yaml
├── compose.staging.yaml
├── compose.prod.yaml
├── .env.example
└── backend/
```

Base configuration:

```yaml
services:
  backend:
    image: my-backend:1.0
    environment:
      APP_NAME: ecommerce
```

Development override:

```yaml
services:
  backend:
    build: ./backend
    environment:
      NODE_ENV: development
      LOG_LEVEL: debug
    volumes:
      - ./backend:/app
```

Production override:

```yaml
services:
  backend:
    restart: unless-stopped
    environment:
      NODE_ENV: production
      LOG_LEVEL: warn
```

Start development:

```bash
docker compose -f compose.yaml -f compose.dev.yaml up -d
```

Start production:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

This approach keeps common configuration centralized while allowing environment-specific changes.

# 🗁 Using the `--env-file` Option

The `--env-file` option specifies an environment file used for Compose variable interpolation.

Example:

```text
my-app/
├── compose.yaml
├── .env.development
└── .env.production
```

Development environment:

```bash
docker compose --env-file .env.development up -d
```

Production environment:

```bash
docker compose --env-file .env.production up -d
```

Example `.env.development`:

```env
APP_ENV=development
APP_PORT=3000
```

Example `.env.production`:

```env
APP_ENV=production
APP_PORT=8080
```

Compose file:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: ${APP_ENV}
      PORT: ${APP_PORT}
```

The `--env-file` option controls interpolation values. It does not automatically load all variables into every container.

# 🗁 Inspecting Environment Configuration

Display the resolved Compose configuration:

```bash
docker compose config
```

Display the interpolation environment:

```bash
docker compose config --environment
```

Display service names:

```bash
docker compose config --services
```

Inspect the environment of a running container:

```bash
docker compose exec backend printenv
```

Inspect a specific variable:

```bash
docker compose exec backend printenv NODE_ENV
```

These commands help identify missing variables, incorrect defaults, and unexpected configuration overrides.

Be careful when displaying resolved configuration because it may contain sensitive values.

# 🗁 Environment Variables and Secrets

Environment variables are convenient for configuration, but they are not always the best place for sensitive information.

Examples of sensitive values include:

* Database passwords.
* API tokens.
* Private keys.
* Authentication credentials.
* Encryption keys.

For sensitive values, use Compose secrets or an external secret-management platform where appropriate.

Example:

```yaml
services:
  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

Create the secret file:

```text
local-development-password
```

The PostgreSQL image supports `POSTGRES_PASSWORD_FILE` for reading the password from a file.

Compose file-based secrets provide a controlled way to mount sensitive files into services. Their storage and security properties depend on the deployment environment.

# 🗁 Escaping Variable Interpolation

Compose uses the dollar sign for variable interpolation.

Sometimes an application needs a literal dollar sign instead.

Use `$$` to prevent Compose from interpolating the value.

Example:

```yaml
services:
  backend:
    image: alpine:latest
    command:
      - /bin/sh
      - -c
      - 'echo "$$HOME"'
```

The shell inside the container expands `$HOME`.

Without escaping, Compose may attempt to interpolate the variable before the container starts.

# 🗁 Practical Lab: Development and Production Environments

Create a Compose application that supports development and production configurations.

**Step 1: Create the project structure**

```text
environment-lab/
├── compose.yaml
├── compose.dev.yaml
├── compose.prod.yaml
├── .env.development
├── .env.production
└── backend/
    └── Dockerfile
```

**Step 2: Create the Dockerfile**

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**Step 3: Create the base Compose file**

```yaml
name: environment-lab

services:
  backend:
    build: ./backend
    environment:
      APP_NAME: environment-lab
```

**Step 4: Create the development override**

```yaml
services:
  backend:
    environment:
      NODE_ENV: development
      LOG_LEVEL: debug
      PORT: "3000"
    ports:
      - "3000:3000"
    volumes:
      - ./backend:/app
```

**Step 5: Create the production override**

```yaml
services:
  backend:
    environment:
      NODE_ENV: production
      LOG_LEVEL: warn
      PORT: "3000"
    restart: unless-stopped
```

**Step 6: Create `.env.development`**

```env
APP_ENV=development
APP_PORT=3000
```

**Step 7: Create `.env.production`**

```env
APP_ENV=production
APP_PORT=8080
```

**Step 8: Validate development configuration**

```bash
docker compose \
  --env-file .env.development \
  -f compose.yaml \
  -f compose.dev.yaml \
  config
```

**Step 9: Start development**

```bash
docker compose \
  --env-file .env.development \
  -f compose.yaml \
  -f compose.dev.yaml \
  up -d --build
```

**Step 10: Validate production configuration**

```bash
docker compose \
  --env-file .env.production \
  -f compose.yaml \
  -f compose.prod.yaml \
  config
```

**Step 11: Start production**

```bash
docker compose \
  --env-file .env.production \
  -f compose.yaml \
  -f compose.prod.yaml \
  up -d --build
```

**Step 12: Inspect the application**

```bash
docker compose ps
```

Inspect resolved configuration:

```bash
docker compose config
```

**Step 13: Clean up**

Use the same Compose files and environment options used to start the application:

```bash
docker compose \
  --env-file .env.production \
  -f compose.yaml \
  -f compose.prod.yaml \
  down
```

# 🗁 Best Practices

* Separate application configuration from source code.
* Use `.env` files for local Compose interpolation.
* Use `env_file` when variables need to be injected into containers.
* Do not assume `.env` automatically populates container environments.
* Use explicit defaults for optional variables.
* Require important configuration values rather than silently accepting missing values.
* Keep environment-specific settings separate.
* Use multiple Compose files when development and production configurations differ significantly.
* Understand environment variable precedence.
* Avoid committing credentials or private tokens to version control.
* Use secrets for sensitive configuration.
* Keep an `.env.example` file containing documented variable names and safe example values.
* Validate the resolved configuration before deployment.
* Avoid printing sensitive environment values in CI/CD logs.
* Use consistent variable naming across services and environments.

# 🗁 Summary

Docker Compose environment configuration provides flexible control over application settings.

Important concepts include:

* Container environment variables.
* Mapping and list syntax.
* Host environment variable inheritance.
* Variable interpolation.
* Default and required variable expressions.
* `.env` files.
* `env_file` configuration.
* Environment variable precedence.
* Multiple Compose files.
* Environment-specific overrides.
* The `--env-file` option.
* Configuration inspection.
* Secrets and interpolation escaping.

A well-organized environment configuration makes applications easier to develop, test, deploy, and maintain across different environments.
