# Docker Compose File

A Docker Compose file is a YAML configuration file used to define and manage multi-container applications.

It describes the services, networks, volumes, configurations, and other resources required by an application.

Instead of manually creating containers through individual Docker commands, you declare the desired application configuration in one file.

Docker Compose reads this configuration and uses the Docker Engine to create and manage the required resources.

The conventional filename is:

```text
compose.yaml
```

Other supported filenames include:

```text
compose.yml
docker-compose.yaml
docker-compose.yml
```

# 🗁 Compose File Structure

A Compose file contains top-level properties that define the application.

Example:

```yaml
name: my-application

services:
  frontend:
    image: nginx:alpine

  backend:
    image: node:22-alpine

  database:
    image: postgres:17

networks:
  app-network:
    driver: bridge

volumes:
  database-data:
```

Important top-level properties include:

| Property | Purpose |
|---|---|
| `name` | Defines the Compose project name |
| `services` | Defines application services |
| `networks` | Defines application networks |
| `volumes` | Defines named volumes |
| `configs` | Defines configuration resources |
| `secrets` | Defines sensitive configuration resources |
| `include` | Includes additional Compose applications |
| `x-*` | Defines custom extension fields |

Not every application needs all these properties.

# 🗁 Compose File Version

Older Docker Compose files commonly used a top-level `version` property.

Example of an older format:

```yaml
version: "3.8"

services:
  web:
    image: nginx:alpine
```

Modern Docker Compose uses the Compose Specification.

The top-level `version` property is obsolete and does not select a particular schema version. Modern Compose implementations may display a warning when it is present.

Recommended modern format:

```yaml
services:
  web:
    image: nginx:alpine
```

For new projects, omit the obsolete `version` property.

# 🗁 Project Name

The project name identifies the Compose application and helps group its resources.

Define it directly in the Compose file:

```yaml
name: ecommerce

services:
  web:
    image: nginx:alpine
```

Alternatively, provide the project name through the command line:

```bash
docker compose -p ecommerce up -d
```

Or use an environment variable:

```bash
COMPOSE_PROJECT_NAME=ecommerce docker compose up -d
```

Compose uses the project name when generating resource names unless resource naming is explicitly overridden.

# 🗁 Services Section

The `services` section is the central part of a Compose file.

Each service defines an application component that Compose manages.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine

  backend:
    image: node:22-alpine

  database:
    image: postgres:17
```

Each service can define its own:

* Image.
* Build configuration.
* Container name.
* Ports.
* Environment variables.
* Volumes.
* Networks.
* Dependencies.
* Health checks.
* Resource constraints.
* Restart policies.
* Security settings.

A service may create one or more containers depending on its configuration and scaling requirements.

# 🗁 Image Property

The `image` property specifies the container image used by a service.

Example:

```yaml
services:
  web:
    image: nginx:alpine

  database:
    image: postgres:17

  cache:
    image: redis:7-alpine
```

Specify an exact image tag when reproducibility is important.

You can also use an image digest:

```yaml
services:
  web:
    image: nginx@sha256:REPLACE_WITH_ACTUAL_DIGEST
```

The digest must be replaced with a valid image digest.

Pull images before starting services:

```bash
docker compose pull
```

# 🗁 Build Property

The `build` property defines how Compose builds an image from a Dockerfile.

Example:

```yaml
services:
  backend:
    build:
      context: .
      dockerfile: Dockerfile
```

The `context` property specifies the build context directory.

The `dockerfile` property identifies the Dockerfile relative to the build context.

A shorter form is also supported:

```yaml
services:
  backend:
    build: .
```

This uses the default Dockerfile in the specified build context.

You can configure build arguments:

```yaml
services:
  backend:
    build:
      context: .
      args:
        NODE_ENV: production
```

Build arguments are available during image building. They should not be used to store secrets because build arguments may be exposed through image build metadata or logs.

# 🗁 Container Name

The `container_name` property assigns a custom container name.

Example:

```yaml
services:
  web:
    image: nginx:alpine
    container_name: web-server
```

Inspect the container:

```bash
docker ps
```

Custom container names can make identification easier.

However, explicitly setting `container_name` can prevent Compose from scaling that service beyond one container and can reduce portability. Prefer Compose-generated names unless a fixed name is genuinely required.

# 🗁 Ports Property

The `ports` property publishes container ports to the host.

Example:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

The mapping means:

```text
Host port: 8080
Container port: 80
```

Access the application:

```text
http://localhost:8080
```

You can specify a host IP address:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
```

This binds the published port to the host's loopback interface.

You can also specify a protocol:

```yaml
services:
  dns:
    image: your-dns-image
    ports:
      - "5353:53/udp"
```

# 🗁 Expose Property

The `expose` property documents or exposes container ports for communication within connected networks without publishing them to the host.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    expose:
      - "80"
```

Other containers connected to the same network can communicate with the backend on port `80`, provided the application is listening.

Important distinction:

| Property | Purpose |
|---|---|
| `ports` | Publishes a container port to the host |
| `expose` | Declares container ports for internal communication |

Containers on the same Docker network can generally communicate over listening ports even when `expose` is omitted.

# 🗁 Environment Property

The `environment` property defines environment variables inside a container.

Example using mapping syntax:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: production
      PORT: "3000"
      LOG_LEVEL: info
```

Example using list syntax:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      - NODE_ENV=production
      - PORT=3000
      - LOG_LEVEL=info
```

Environment variables can also reference values from the shell or `.env` files:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: ${APP_ENV:-development}
      PORT: ${APP_PORT:-3000}
```

The default value is used when the variable is unset or empty.

# 🗁 Env File Property

The `env_file` property loads environment variables from external files.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - .env
      - .env.production
```

Example `.env` file:

```env
APP_ENV=production
APP_PORT=3000
DATABASE_HOST=database
```

The files are loaded into the container environment.

You can mark an environment file as optional:

```yaml
services:
  backend:
    image: node:22-alpine
    env_file:
      - path: .env
        required: false
```

When using `env_file`, distinguish between variables passed into the container and variables used by Compose itself for configuration interpolation.

These are related but separate mechanisms.

# 🗁 Working Directory

The `working_dir` property specifies the working directory inside the container.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    working_dir: /app
```

Commands executed by the container use `/app` as their working directory unless they specify another location.

# 🗁 Command Property

The `command` property overrides the default command defined by the image.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    command: node server.js
```

You can also use list syntax:

```yaml
services:
  backend:
    image: node:22-alpine
    command:
      - node
      - server.js
```

Compose does not automatically run the command through a shell in every case.

If shell expansion or shell operators are required, invoke a shell explicitly:

```yaml
services:
  backend:
    image: alpine:latest
    command: ["/bin/sh", "-c", "echo Starting application && sleep infinity"]
```

# 🗁 Entrypoint Property

The `entrypoint` property overrides the image's default entrypoint.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    entrypoint: ["node"]
    command: ["server.js"]
```

The resulting process is equivalent to:

```bash
node server.js
```

The relationship between `entrypoint` and `command` is important:

* `entrypoint` defines the executable or startup entrypoint.
* `command` supplies or overrides its default arguments.

# 🗁 Restart Property

The `restart` property defines when Docker should restart a container after it exits.

Supported restart policies include:

| Policy | Behavior |
|---|---|
| `no` | Do not automatically restart |
| `always` | Always restart the container after it exits, subject to manual stop behavior |
| `on-failure` | Restart when the container exits with a non-zero status |
| `unless-stopped` | Restart unless explicitly stopped by the user |

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    restart: unless-stopped
```

For a database:

```yaml
services:
  database:
    image: postgres:17
    restart: unless-stopped
```

Restart policies help improve availability but do not replace application-level error handling or health monitoring.

# 🗁 Depends On Property

The `depends_on` property defines startup and shutdown dependency relationships between services.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    depends_on:
      - database

  database:
    image: postgres:17
```

Compose starts the database before the backend.

However, short-form `depends_on` does not guarantee that the database is ready to accept connections. It only establishes a dependency and startup ordering.

Use health checks and long-form dependency conditions when readiness matters.

# 🗁 Healthcheck Property

The `healthcheck` property defines how Docker determines whether a container's application is healthy.

Example:

```yaml
services:
  database:
    image: postgres:17
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s
```

Important options:

| Option | Purpose |
|---|---|
| `test` | Command used to check application health |
| `interval` | Time between checks |
| `timeout` | Maximum time allowed for a check |
| `retries` | Consecutive failures before marking unhealthy |
| `start_period` | Initial startup grace period |

Health checks report container health status.

They do not automatically restart an unhealthy container under the normal Docker restart policy. Restart behavior requires additional orchestration or monitoring logic.

# 🗁 Volumes Property

The `volumes` property mounts storage into a container.

Example using a named volume:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

A bind mount can also be used:

```yaml
services:
  backend:
    image: node:22-alpine
    volumes:
      - ./src:/app/src
```

Long syntax provides more explicit configuration:

```yaml
services:
  backend:
    image: node:22-alpine
    volumes:
      - type: bind
        source: ./src
        target: /app/src
        read_only: true
```

Named volumes are generally suitable for persistent application data, while bind mounts are commonly used for development and direct host-file access.

# 🗁 Networks Property

The `networks` property connects services to Docker networks.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - frontend-network

  backend:
    image: nginx:alpine
    networks:
      - frontend-network
      - backend-network

  database:
    image: postgres:17
    networks:
      - backend-network

networks:
  frontend-network:
    driver: bridge

  backend-network:
    driver: bridge
```

The frontend and backend share one network.

The backend and database share another.

This structure creates network segmentation between application components.

# 🗁 Network Aliases

A service can have additional DNS names on a network through aliases.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    networks:
      app-network:
        aliases:
          - api
          - internal-api

networks:
  app-network:
    driver: bridge
```

Other services connected to `app-network` can resolve the backend through its service name or configured aliases.

# 🗁 Logging Property

The `logging` property configures the container logging driver.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

This configuration limits the size and number of rotated JSON log files.

The logging configuration can help prevent container logs from consuming excessive disk space.

Inspect logs:

```bash
docker compose logs backend
```

# 🗁 Resource Constraints

Compose supports resource-related configuration for controlling service resource usage.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    mem_limit: 512m
    cpus: 1.0
```

This limits the service container to approximately 512 MB of memory and one CPU's worth of processing capacity.

Resource configuration should be selected according to application requirements and host capacity.

Additional deployment-oriented resource settings may have different behavior depending on the Compose implementation and deployment platform.

# 🗁 Security Configuration

Compose supports several security-related service properties.

Example:

```yaml
services:
  backend:
    image: nginx:alpine
    user: "1000:1000"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

These options provide additional restrictions:

| Property | Purpose |
|---|---|
| `user` | Sets the process user and group |
| `read_only` | Makes the container root filesystem read-only |
| `cap_drop` | Removes Linux capabilities |
| `cap_add` | Adds specific Linux capabilities |
| `security_opt` | Configures supported security options |
| `privileged` | Enables privileged container operation |

A read-only filesystem may require writable temporary directories or explicit volume mounts.

Security settings should be tested against application requirements before deployment.

# 🗁 Profiles

Profiles allow optional services to be enabled only when explicitly requested.

Example:

```yaml
services:
  web:
    image: nginx:alpine

  database:
    image: postgres:17

  adminer:
    image: adminer
    profiles:
      - tools
```

Start the normal application:

```bash
docker compose up -d
```

Start the application with the tools profile:

```bash
docker compose --profile tools up -d
```

Profiles are useful for optional development tools, debugging utilities, and administrative interfaces.

# 🗁 Extension Fields

Compose supports custom extension fields beginning with `x-`.

They can be used to organize reusable configuration fragments.

Example:

```yaml
x-common-settings: &common-settings
  restart: unless-stopped
  environment:
    NODE_ENV: production

services:
  api:
    image: node:22-alpine
    <<: *common-settings

  worker:
    image: node:22-alpine
    <<: *common-settings
```

The YAML anchor `&common-settings` defines reusable configuration.

The YAML merge key `<<` reuses that configuration in multiple services.

Extension fields are ignored as application resources by Compose itself, while YAML anchors and aliases provide configuration reuse.

# 🗁 Configuration Validation

Validate and render the Compose configuration:

```bash
docker compose config
```

Check service names:

```bash
docker compose config --services
```

Check configured images:

```bash
docker compose config --images
```

Check the configuration without resolving image pulls:

```bash
docker compose config --no-interpolate
```

The `--no-interpolate` option prevents Compose variable interpolation in the displayed configuration.

Validation should be part of the normal development and deployment workflow.

# 🗁 Practical Lab: Build a Complete Compose File

This lab creates a small application stack containing:

* Nginx frontend.
* PostgreSQL database.
* Dedicated application network.
* Persistent database volume.
* Environment configuration.
* Database health check.
* Service dependency.

**Step 1: Create a project directory**

```bash
mkdir compose-file-lab
cd compose-file-lab
```

**Step 2: Create a `.env` file**

```env
POSTGRES_USER=appuser
POSTGRES_PASSWORD=local-development-password
POSTGRES_DB=appdb
```

**Step 3: Create `compose.yaml`**

```yaml
name: compose-file-lab

services:
  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"
    restart: unless-stopped
    networks:
      - frontend-network

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - database-data:/var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U "$$POSTGRES_USER" -d "$$POSTGRES_DB"
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s
    networks:
      - backend-network

networks:
  frontend-network:
    driver: bridge

  backend-network:
    driver: bridge
    internal: true

volumes:
  database-data:
```

The frontend and database are deliberately placed on separate networks. This lab demonstrates configuration structure rather than direct application connectivity between them.

**Step 4: Validate the configuration**

```bash
docker compose config
```

**Step 5: Start the application**

```bash
docker compose up -d
```

**Step 6: Check service status**

```bash
docker compose ps
```

**Step 7: Inspect the database health status**

```bash
docker inspect \
  --format '{{.State.Health.Status}}' \
  "$(docker compose ps -q database)"
```

**Step 8: Access Nginx**

Open:

```text
http://localhost:8080
```

**Step 9: Inspect the networks**

```bash
docker network ls
```

Inspect the project networks:

```bash
docker network inspect compose-file-lab_frontend-network
```

```bash
docker network inspect compose-file-lab_backend-network
```

Actual network names depend on the resolved Compose project name and configuration.

**Step 10: Inspect the named volume**

```bash
docker volume ls
```

**Step 11: Stop and remove the application**

```bash
docker compose down
```

The named volume remains available.

Remove the volume as well:

```bash
docker compose down -v
```

# 🗁 Best Practices

* Use the modern Compose Specification without the obsolete `version` property.
* Keep Compose files readable and logically organized.
* Use meaningful service and network names.
* Use explicit image tags or digests.
* Separate environment-specific configuration from the Compose file.
* Use `.env` files for non-sensitive interpolation values.
* Avoid committing credentials to version control.
* Use Docker secrets or an appropriate secret-management system for sensitive values.
* Define health checks for services that require readiness detection.
* Use `depends_on` health conditions when startup readiness is important.
* Prefer named volumes for persistent application data.
* Use explicit network segmentation for multi-tier applications.
* Avoid unnecessary `container_name` declarations.
* Apply resource constraints where appropriate.
* Run containers with minimal privileges.
* Validate configuration before deployment.
* Review volume deletion commands carefully.

# 🗁 Summary

A Docker Compose file describes the configuration of a multi-container application using YAML.

Important concepts include:

* Compose Specification and file structure.
* Project names and services.
* Image and build configuration.
* Container names and port publishing.
* Environment variables and environment files.
* Commands and entrypoints.
* Restart policies and service dependencies.
* Health checks.
* Volumes and networks.
* Logging and resource constraints.
* Security settings.
* Profiles and extension fields.
* Configuration validation.

A well-structured Compose file makes an application easier to configure, reproduce, operate, and maintain.
