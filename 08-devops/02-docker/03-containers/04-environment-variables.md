# Container Environment Variables

Environment variables are key-value pairs used to configure applications and processes at runtime.

In Docker, environment variables provide a convenient way to pass configuration into containers without hardcoding environment-specific values into application code or container images.

They are commonly used for:

* Application configuration.
* Database connection settings.
* Runtime environment selection.
* Feature flags.
* Service endpoints.
* Logging configuration.
* Application behavior customization.

# 🗁 Understanding Environment Variables

An environment variable consists of a name and a value.

```text
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=info
```

Applications can read these values from their process environment.

For example, a Node.js application can access environment variables through `process.env`:

```javascript
const environment = process.env.APP_ENV || "development";
const port = Number(process.env.APP_PORT || 3000);

console.log(`Environment: ${environment}`);
console.log(`Port: ${port}`);
```

Docker allows environment variables to be configured when creating containers.

# 🗁 Setting Environment Variables with `-e`

The `-e` or `--env` option passes environment variables to a container.

```bash
docker run -d \
  --name app \
  -e APP_ENV=production \
  -e APP_PORT=3000 \
  nginx
```

Set a single environment variable:

```bash
docker run -e APP_ENV=development ubuntu
```

Set multiple environment variables:

```bash
docker run \
  -e APP_ENV=production \
  -e LOG_LEVEL=info \
  -e DEBUG=false \
  ubuntu
```

Variable values are passed as strings. Applications are responsible for interpreting values such as `false`, `3000`, or `true` as appropriate data types.

# 🗁 Passing Host Environment Variables

Docker can pass an environment variable from the host into a container.

First, define a variable on the host:

```bash
export APP_ENV=production
```

Pass it into the container:

```bash
docker run \
  -e APP_ENV \
  ubuntu \
  printenv APP_ENV
```

Docker uses the host variable's value because no explicit value is provided after the variable name.

You can also explicitly reference a host variable:

```bash
docker run \
  -e APP_ENV="$APP_ENV" \
  ubuntu \
  printenv APP_ENV
```

If the host variable is not defined, the container may receive an empty value depending on how the command is constructed.

# 🗁 Using the `--env-file` Option

The `--env-file` option loads environment variables from a file.

Create an environment file:

**`.env`**

```dotenv
APP_ENV=production
APP_PORT=3000
LOG_LEVEL=info
DEBUG=false
```

Run a container using this file:

```bash
docker run -d \
  --name app \
  --env-file .env \
  nginx
```

Docker reads the variables and makes them available inside the container.

Use a different environment file:

```bash
docker run -d \
  --name app \
  --env-file .env.production \
  nginx
```

Multiple environment files can be supplied:

```bash
docker run -d \
  --name app \
  --env-file .env \
  --env-file .env.production \
  nginx
```

When the same variable appears in multiple files, the later file takes precedence.

Explicit `-e` options also take precedence over values loaded from environment files.

# 🗁 Environment File Syntax

Docker environment files generally use `KEY=VALUE` entries.

```dotenv
APP_NAME=my-application
APP_ENV=production
APP_PORT=3000
```

Comments can be included:

```dotenv
# Application configuration
APP_ENV=production

# Logging configuration
LOG_LEVEL=info
```

Avoid spaces around variable names and values unless they are intentionally part of the value.

For portable Docker environment files, use simple `KEY=VALUE` entries and verify quoting behavior when values contain special characters.

# 🗁 Defining Environment Variables in a Dockerfile

The `ENV` instruction defines environment variables in an image.

```dockerfile
FROM node:22-alpine

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=3000

COPY package*.json ./

RUN npm install

COPY . .

CMD ["node", "server.js"]
```

You can also define multiple variables in one instruction:

```dockerfile
ENV NODE_ENV=production \
    PORT=3000 \
    LOG_LEVEL=info
```

Build the image:

```bash
docker build -t my-node-app .
```

Run a container:

```bash
docker run -d \
  --name node-app \
  my-node-app
```

The container inherits the environment variables defined in the image.

Override an image-defined environment variable at runtime:

```bash
docker run -d \
  --name node-app \
  -e NODE_ENV=development \
  -e PORT=4000 \
  my-node-app
```

Runtime environment variables override the corresponding image defaults.

# 🗁 Inspecting Environment Variables

Use `docker exec` to display environment variables inside a running container.

Display all environment variables:

```bash
docker exec app printenv
```

Display one variable:

```bash
docker exec app printenv APP_ENV
```

Use `env`:

```bash
docker exec app env
```

Use `printenv` with multiple variable names:

```bash
docker exec app printenv APP_ENV APP_PORT
```

You can also inspect the environment configuration stored in Docker's container configuration:

```bash
docker inspect \
  --format '{{json .Config.Env}}' \
  app
```

Format the output for readability with `jq`:

```bash
docker inspect app | jq '.[0].Config.Env'
```

The inspection output reflects the container's configured environment. It does not necessarily represent changes made later by processes inside the container.

# 🗁 Environment Variable Precedence

Docker environment variables can originate from multiple configuration sources.

For a container created using `docker run`, the main precedence relationship is:

1. Runtime variables supplied through `-e` or `--env`.
2. Variables loaded through `--env-file`.
3. Default variables defined using Dockerfile `ENV`.

For example, consider a Dockerfile:

```dockerfile
FROM alpine

ENV APP_ENV=development
ENV APP_PORT=3000

CMD ["sh", "-c", "echo $APP_ENV:$APP_PORT"]
```

Build the image:

```bash
docker build -t env-demo .
```

Run the container with an environment file:

**`.env`**

```dotenv
APP_ENV=staging
APP_PORT=4000
```

```bash
docker run --rm \
  --env-file .env \
  env-demo
```

Output:

```text
staging:4000
```

Override one variable at runtime:

```bash
docker run --rm \
  --env-file .env \
  -e APP_ENV=production \
  env-demo
```

Output:

```text
production:4000
```

The runtime value overrides the environment file value, while the environment file value overrides the Dockerfile default.

# 🗁 Removing or Unsetting Environment Variables

Docker does not provide a general-purpose `docker run` option to remove an environment variable inherited from an image.

If an image defines a variable through `ENV`, passing an empty value:

```bash
docker run -e APP_ENV= my-image
```

sets the variable to an empty string; it does not remove it.

To remove an inherited variable from the process environment, use a command that explicitly unsets it:

```bash
docker run my-image sh -c 'unset APP_ENV; exec my-application'
```

The exact command depends on the image's available shell and application startup process.

# 🗁 Environment Variables with Docker Compose

Docker Compose supports environment variable configuration through the `environment` and `env_file` properties.

Using the `environment` property:

**`compose.yaml`**

```yaml
services:
  app:
    image: nginx
    environment:
      APP_ENV: production
      APP_PORT: "3000"
      LOG_LEVEL: info
```

Using list syntax:

```yaml
services:
  app:
    image: nginx
    environment:
      - APP_ENV=production
      - APP_PORT=3000
      - LOG_LEVEL=info
```

Using an environment file:

```yaml
services:
  app:
    image: nginx
    env_file:
      - .env
```

You can combine both approaches:

```yaml
services:
  app:
    image: nginx
    env_file:
      - .env
    environment:
      APP_ENV: production
```

Values specified through `environment` take precedence over values loaded through `env_file`.

# 🗁 Compose Variable Interpolation

Docker Compose can substitute host environment variables into the Compose configuration.

Create a `.env` file:

```dotenv
APP_IMAGE=nginx
APP_PORT=8080
APP_ENV=production
```

Use the variables in `compose.yaml`:

```yaml
services:
  app:
    image: ${APP_IMAGE}
    ports:
      - "${APP_PORT}:80"
    environment:
      APP_ENV: ${APP_ENV}
```

Start the application:

```bash
docker compose up -d
```

Compose substitutes the variables before creating the containers.

Provide a default value:

```yaml
services:
  app:
    image: nginx
    environment:
      APP_ENV: ${APP_ENV:-development}
```

The expression `${APP_ENV:-development}` uses `development` when `APP_ENV` is unset or empty.

Use `${APP_ENV-deve­lopment}` when the default should apply only if the variable is unset, not when it is empty:

```yaml
environment:
  APP_ENV: ${APP_ENV-development}
```

Validate the resolved Compose configuration:

```bash
docker compose config
```

This command is particularly useful for troubleshooting variable substitution and configuration precedence.

# 🗁 Build-Time Arguments vs Runtime Environment Variables

Docker provides two different mechanisms for passing configuration during image creation and container execution.

| Feature | `ARG` | `ENV` |
|---|---|---|
| Purpose | Build-time configuration | Image and runtime environment configuration |
| Available during build | Yes | Yes |
| Available at container runtime by default | No | Yes |
| Defined in | Dockerfile | Dockerfile |
| Overridable during build | `--build-arg` | Not through `--build-arg` |
| Typical use | Build options and version selection | Application runtime defaults |

Example using `ARG`:

```dockerfile
FROM alpine

ARG APP_VERSION=1.0.0

RUN echo "Building version ${APP_VERSION}"
```

Build with a custom argument:

```bash
docker build \
  --build-arg APP_VERSION=2.0.0 \
  -t my-app .
```

Example using `ARG` to define an `ENV` default:

```dockerfile
FROM alpine

ARG APP_ENV=production

ENV APP_ENV=${APP_ENV}

CMD ["sh", "-c", "echo $APP_ENV"]
```

Build:

```bash
docker build \
  --build-arg APP_ENV=staging \
  -t env-app .
```

Run:

```bash
docker run --rm env-app
```

Output:

```text
staging
```

The build argument is used to initialize the image's environment variable.

# 🗁 Environment Variables and Sensitive Configuration

Environment variables are convenient for configuration, but they are not a secure secret-management mechanism.

Container environment variables may be exposed through:

* Container inspection output.
* Process environments.
* Application diagnostic endpoints.
* Logs and debugging output.
* Host-level administrative access.

Avoid embedding passwords, API keys, and other sensitive values directly into Dockerfiles:

```dockerfile
# Avoid this approach
ENV DATABASE_PASSWORD=my-secret-password
```

Instead, use dedicated secret-management mechanisms such as:

* Docker secrets where supported.
* Docker Compose secrets.
* External secret managers.
* Orchestrator-managed secrets.
* Secure runtime secret injection.

For example, Docker Compose can mount a secret as a file:

```yaml
services:
  app:
    image: my-application
    secrets:
      - database_password

secrets:
  database_password:
    file: ./secrets/database_password.txt
```

The application can read the secret from:

```text
/run/secrets/database_password
```

This approach avoids placing the secret directly in the container's environment variable configuration.

# 🗁 Practical Example: Node.js Application

Consider a Node.js application that uses environment variables for runtime configuration.

**`server.js`**

```javascript
const http = require("node:http");

const host = process.env.HOST || "0.0.0.0";
const port = Number(process.env.PORT || 3000);
const environment = process.env.NODE_ENV || "development";

const server = http.createServer((req, res) => {
  res.writeHead(200, {
    "Content-Type": "application/json",
  });

  res.end(
    JSON.stringify({
      message: "Application is running",
      environment,
      port,
    })
  );
});

server.listen(port, host, () => {
  console.log(`Server running at http://${host}:${port}`);
});
```

**`Dockerfile`**

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY server.js .

ENV NODE_ENV=production
ENV PORT=3000
ENV HOST=0.0.0.0

EXPOSE 3000

CMD ["node", "server.js"]
```

Build the image:

```bash
docker build -t node-env-app .
```

Create an environment file:

**`.env`**

```dotenv
NODE_ENV=staging
PORT=4000
HOST=0.0.0.0
```

Run the container:

```bash
docker run -d \
  --name node-env-app \
  --env-file .env \
  --publish 4000:4000 \
  node-env-app
```

Inspect the container:

```bash
docker inspect node-env-app \
  --format '{{json .Config.Env}}'
```

View application logs:

```bash
docker logs node-env-app
```

Test the application:

```bash
curl http://localhost:4000
```

Expected response:

```json
{
  "message": "Application is running",
  "environment": "staging",
  "port": 4000
}
```

# 🗁 Best Practices

* Use environment variables for environment-specific application configuration.
* Keep application defaults in the application or Dockerfile where appropriate.
* Use `.env` files for local development configuration.
* Avoid committing files containing credentials to version control.
* Add sensitive environment files to `.gitignore`.
* Use explicit variable names such as `DATABASE_HOST` and `REDIS_PORT`.
* Document required environment variables for application deployment.
* Use runtime configuration instead of rebuilding images for every environment.
* Validate required environment variables during application startup.
* Use dedicated secret-management systems for sensitive information.
* Avoid printing credentials or tokens in application logs.
* Remember that environment variables are strings and must be parsed when numeric or Boolean values are required.

# 🗁 Key Takeaways

* Environment variables configure applications at runtime.
* Docker's `-e` option passes individual variables into containers.
* `--env-file` loads multiple variables from a file.
* Dockerfile `ENV` defines image-level environment defaults.
* Runtime values override image defaults.
* Docker Compose supports `environment`, `env_file`, and variable interpolation.
* `ARG` is intended for build-time configuration, while `ENV` persists into the runtime environment.
* `docker exec`, `printenv`, and `docker inspect` help examine container environment variables.
* Environment variables should not be treated as secure storage for sensitive credentials.
