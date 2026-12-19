# Set Up Docker Compose

Docker Compose is a tool for defining and running multi-container Docker applications. It allows you to describe application services, networks, volumes, environment variables, and dependencies in a single YAML configuration file.

Instead of starting containers individually with long `docker run` commands, you define the application architecture in `compose.yaml` and manage the entire environment through a consistent set of commands.

# 🗁 Learning Objectives

By the end of this guide, you will be able to:

* Understand Docker Compose and its architecture.
* Install and verify Docker Compose.
* Create a Compose configuration file.
* Define multiple application services.
* Configure networks, volumes, and environment variables.
* Start, stop, inspect, and rebuild services.
* Troubleshoot common Docker Compose problems.
* Apply production-oriented configuration practices.

# 🗁 Prerequisites

You should have:

* Docker Engine or Docker Desktop installed.
* Docker Compose v2 available as a Docker CLI plugin.
* Basic knowledge of Docker images and containers.
* A basic understanding of YAML syntax.
* An application or project that can run inside a container.

# 🗁 What Is Docker Compose?

Docker Compose is a declarative tool for managing multi-container applications.

A Compose configuration describes the desired state of an application. Docker Compose reads that configuration and creates or updates the required containers, networks, and volumes.

For example, a web application might require:

* A frontend service.
* A backend API service.
* A PostgreSQL database.
* A Redis cache.
* A shared Docker network.
* Persistent database storage.

Compose allows you to define these components together.

# 🗁 Docker Compose Architecture

The following diagram illustrates a typical multi-service application managed by Docker Compose.

```mermaid
flowchart TB
    USER["User / Browser"]

    subgraph COMPOSE["Docker Compose Application"]
        FRONTEND["Frontend Container"]
        BACKEND["Backend API Container"]
        DATABASE["PostgreSQL Container"]
        REDIS["Redis Container"]

        NETWORK["Application Network"]
        VOLUME["Persistent Database Volume"]

        FRONTEND --> NETWORK
        BACKEND --> NETWORK
        DATABASE --> NETWORK
        REDIS --> NETWORK
        DATABASE --> VOLUME
    end

    USER --> FRONTEND
    FRONTEND --> BACKEND
    BACKEND --> DATABASE
    BACKEND --> REDIS
```

Compose coordinates the lifecycle of these resources based on the configuration file.

# 🗁 Docker Compose File

Docker Compose uses a YAML file to describe application services and their configuration.

The conventional filename is:

```text
compose.yaml
```

Other commonly supported filenames include:

```text
compose.yml
docker-compose.yaml
docker-compose.yml
```

The modern recommended filename is `compose.yaml`.

A typical project structure looks like this:

```text
my-application/
├── backend/
│   ├── Dockerfile
│   └── src/
├── frontend/
│   ├── Dockerfile
│   └── src/
├── .env
├── .gitignore
└── compose.yaml
```

# 🗁 Verify Docker Compose Installation

Check the installed Docker version:

```bash
docker --version
```

Check the Docker Compose version:

```bash
docker compose version
```

Check whether Docker Engine is running:

```bash
docker info
```

Docker Compose v2 is integrated into the Docker CLI and uses the following command format:

```bash
docker compose
```

The older standalone Compose command uses:

```bash
docker-compose
```

Prefer the modern `docker compose` syntax for new projects.

# 🗁 Create a Basic Compose Project

Create a project directory:

```bash
mkdir docker-compose-demo
cd docker-compose-demo
```

Create a file named `compose.yaml`:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    restart: unless-stopped
```

This configuration defines one service named `web`.

Explanation:

| Property | Purpose |
|---|---|
| `services` | Defines application services |
| `web` | Name of the service |
| `image` | Docker image used by the service |
| `ports` | Maps a host port to a container port |
| `restart` | Defines the container restart policy |

# 🗁 Start the Application

Run the application in detached mode:

```bash
docker compose up -d
```

Compose will:

1. Read `compose.yaml`.
2. Pull the required image if it is unavailable locally.
3. Create the required network.
4. Create the service container.
5. Start the container.

Check the running services:

```bash
docker compose ps
```

Open the application in a browser:

```text
http://localhost:8080
```

You should see the default Nginx welcome page.

# 🗁 Run Compose in the Foreground

To start the application and display container logs directly in the terminal:

```bash
docker compose up
```

Press `Ctrl+C` to stop the foreground process. Compose normally stops the attached application containers when the command is interrupted.

To run the application in the background, use:

```bash
docker compose up -d
```

# 🗁 Configure Multiple Services

A practical application usually contains multiple services.

The following example defines:

* A Node.js backend.
* A PostgreSQL database.
* A Redis cache.

Create the following `compose.yaml` file:

```yaml
services:
  api:
    image: node:22-alpine
    working_dir: /app
    command: sh -c "npm install && npm run dev"
    volumes:
      - ./api:/app
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: development
      PORT: 3000
      DATABASE_URL: postgres://appuser:change-me@db:5432/appdb
      REDIS_URL: redis://redis:6379
    depends_on:
      - db
      - redis

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-me
      POSTGRES_DB: appdb
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine

volumes:
  postgres_data:
```

This example assumes that the `api` directory contains a valid Node.js application with a `package.json` file and a development script.

The database and Redis services are accessible to the API through their Compose service names.

For example:

```text
db:5432
redis:6379
```

Do not use `localhost` to connect from one Compose container to another. Inside a container, `localhost` refers to that same container.

# 🗁 Understand Service Dependencies

The `depends_on` property controls service startup and shutdown ordering.

Example:

```yaml
services:
  api:
    image: my-api:latest
    depends_on:
      - db

  db:
    image: postgres:17-alpine
```

This tells Compose to start the database service before starting the API service.

However, basic `depends_on` does not guarantee that the database is ready to accept connections. It only controls startup order.

To wait for database readiness, configure a health check and use the `service_healthy` condition.

```yaml
services:
  api:
    image: my-api:latest
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-me
      POSTGRES_DB: appdb
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U appuser -d appdb
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
```

The API service starts after the database reports a healthy status.

Applications should still implement connection retry logic because a database can become unavailable after startup.

# 🗁 Configure Environment Variables

Environment variables allow you to separate application configuration from the Compose file.

Create a `.env` file:

```env
POSTGRES_USER=appuser
POSTGRES_PASSWORD=change-me
POSTGRES_DB=appdb
API_PORT=3000
```

Update `compose.yaml`:

```yaml
services:
  api:
    image: my-api:latest
    ports:
      - "${API_PORT:-3000}:3000"
    environment:
      DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
```

Compose automatically reads a project-level `.env` file for variable interpolation.

You can also pass a different environment file:

```bash
docker compose --env-file .env.development up -d
```

Inspect the resolved configuration:

```bash
docker compose config
```

The resolved configuration can contain sensitive values. Avoid publishing its output or committing it to source control.

Add environment files containing secrets to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

Provide a safe example file for other developers:

```env
POSTGRES_USER=appuser
POSTGRES_PASSWORD=replace-this-value
POSTGRES_DB=appdb
API_PORT=3000
```

For production, prefer a secrets-management solution rather than storing sensitive credentials in plain-text environment files.

# 🗁 Configure Persistent Volumes

Containers are replaceable. Data stored only in a container's writable filesystem can be lost when that container is removed.

Named volumes provide persistent storage managed by Docker.

Example:

```yaml
services:
  db:
    image: postgres:17-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

The `postgres_data` volume stores database files independently of the database container's lifecycle.

List available volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect postgres_data
```

Do not remove a volume containing important data unless you have verified that it is no longer needed or have a reliable backup.

# 🗁 Configure Application Networks

Compose automatically creates a default network for an application unless network configuration is overridden.

Services attached to the same Compose network can communicate using their service names.

You can define a custom network explicitly:

```yaml
services:
  api:
    image: my-api:latest
    networks:
      - app_network

  db:
    image: postgres:17-alpine
    networks:
      - app_network

networks:
  app_network:
    driver: bridge
```

The API can connect to the database using:

```text
db:5432
```

For more complex applications, you can separate public-facing services from internal services:

```yaml
services:
  frontend:
    image: my-frontend:latest
    networks:
      - public_network
      - internal_network

  api:
    image: my-api:latest
    networks:
      - internal_network
      - database_network

  db:
    image: postgres:17-alpine
    networks:
      - database_network

networks:
  public_network:
  internal_network:
    internal: true
  database_network:
    internal: true
```

This configuration restricts direct network connectivity between services that do not share a network.

Network isolation should be combined with appropriate application authentication and host-level security controls.

# 🗁 Manage Compose Services

You can manage individual services without restarting the entire application.

Start a specific service:

```bash
docker compose start api
```

Stop a specific service:

```bash
docker compose stop api
```

Restart a service:

```bash
docker compose restart api
```

Rebuild and recreate a service:

```bash
docker compose up -d --build api
```

View logs for a specific service:

```bash
docker compose logs api
```

Follow live logs:

```bash
docker compose logs -f api
```

Execute a command inside a running service container:

```bash
docker compose exec api sh
```

Run a one-time command in a new container for a service:

```bash
docker compose run --rm api npm test
```

# 🗁 Common Docker Compose Commands

| Command | Description |
|---|---|
| `docker compose up` | Create and start services |
| `docker compose up -d` | Start services in detached mode |
| `docker compose down` | Stop and remove containers and project networks |
| `docker compose ps` | List project containers |
| `docker compose logs` | Display service logs |
| `docker compose logs -f` | Follow service logs |
| `docker compose start` | Start existing stopped containers |
| `docker compose stop` | Stop running containers |
| `docker compose restart` | Restart services |
| `docker compose pull` | Pull service images |
| `docker compose build` | Build or rebuild service images |
| `docker compose up -d --build` | Build and start services |
| `docker compose exec` | Execute a command in a running container |
| `docker compose run` | Run a one-time command |
| `docker compose config` | Validate and display resolved configuration |
| `docker compose config --services` | List configured services |
| `docker compose top` | Display running processes |
| `docker compose images` | List images used by services |

# 🗁 Stop and Remove the Application

Stop running services:

```bash
docker compose stop
```

Start them again:

```bash
docker compose start
```

Stop and remove the project containers and its default network:

```bash
docker compose down
```

Remove containers, networks, and associated anonymous volumes:

```bash
docker compose down --volumes
```

The `--volumes` option can permanently delete application data stored in those volumes. Named volumes declared by the project can also be removed with this option.

Use it only when deleting the associated data is intentional.

# 🗁 Validate Compose Configuration

Before starting an application, validate the Compose configuration:

```bash
docker compose config --quiet
```

This checks whether the configuration can be parsed and resolved.

Display the complete resolved configuration:

```bash
docker compose config
```

List configured services:

```bash
docker compose config --services
```

Validation is especially useful when using environment variable interpolation, multiple Compose files, and service overrides.

# 🗁 Use Multiple Compose Files

Compose supports combining multiple configuration files.

For example:

```text
project/
├── compose.yaml
├── compose.dev.yaml
└── compose.prod.yaml
```

The base file can define shared application services:

```yaml
services:
  api:
    build:
      context: ./api
    ports:
      - "3000:3000"
```

A development override can enable source-code mounting:

```yaml
services:
  api:
    volumes:
      - ./api:/app
    command: npm run dev
```

Run the development configuration:

```bash
docker compose -f compose.yaml -f compose.dev.yaml up -d
```

A production override can use a production command:

```yaml
services:
  api:
    command: npm start
    restart: unless-stopped
```

Run the production configuration:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

When multiple files are provided, Compose merges them in the order specified. Later files can override or extend settings from earlier files.

# 🗁 Run Compose with a Different Project Name

Compose groups resources under a project name.

By default, the project name is generally derived from the project directory.

Specify a project name explicitly:

```bash
docker compose -p my-application up -d
```

You can also define a project name in the top-level Compose configuration:

```yaml
name: my-application

services:
  web:
    image: nginx:alpine
```

Project names help isolate multiple deployments of the same application on one Docker host.

# 🗁 Development and Production Considerations

Development and production environments often require different configurations.

| Area | Development | Production |
|---|---|---|
| Source code | Bind-mounted | Built into image |
| Application command | Development server | Production command |
| Debugging | Enabled | Restricted |
| Database | Local or development database | Managed or secured database |
| Secrets | Local environment file | Secrets manager |
| Logging | Interactive and detailed | Centralized and structured |
| Restart policy | Optional | Explicitly configured |
| Image version | Development tag | Controlled release tag |

A Compose file can be useful in production, but it does not automatically provide production-grade orchestration, high availability, or deployment automation.

Evaluate operational requirements before using it as a production platform.

# 🗁 Troubleshooting Common Problems

**1. Docker daemon is not running**

Check Docker status:

```bash
docker info
```

On a system using systemd:

```bash
sudo systemctl status docker
```

Start Docker if necessary:

```bash
sudo systemctl start docker
```

**2. Port is already allocated**

Example error:

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Find the process using the port:

```bash
sudo ss -ltnp | grep ':8080'
```

Change the host-side port in the Compose file:

```yaml
ports:
  - "8081:80"
```

**3. Container cannot connect to the database**

Check the database service:

```bash
docker compose ps
```

Inspect database logs:

```bash
docker compose logs db
```

Verify that the application uses the Compose service name rather than `localhost`.

For example:

```text
db:5432
```

Also verify database credentials, network membership, and database readiness.

**4. Environment variables are missing**

Inspect the resolved configuration:

```bash
docker compose config
```

Verify that the `.env` file is in the expected project directory and that variable names match the Compose configuration.

**5. Changes to the Dockerfile are not reflected**

Rebuild the affected service:

```bash
docker compose build api
```

Recreate the service:

```bash
docker compose up -d --force-recreate api
```

If necessary, rebuild without using the build cache:

```bash
docker compose build --no-cache api
docker compose up -d api
```

**6. Container exits immediately**

Inspect its status:

```bash
docker compose ps -a
```

Read its logs:

```bash
docker compose logs api
```

Check the configured command, entrypoint, required environment variables, and application startup errors.

**7. Data disappears after container recreation**

Verify that persistent storage is configured:

```bash
docker compose config
docker volume ls
```

Ensure that important data is stored in a named volume or an appropriately managed external storage system rather than only in the container filesystem.

# 🗁 Best Practices

* Use `compose.yaml` as the standard configuration filename.
* Keep application configuration in environment variables.
* Do not commit real credentials or secrets to source control.
* Use named volumes for persistent application data.
* Define explicit networks when service isolation is required.
* Add health checks for services that other services depend on.
* Implement application-level retry logic for dependent services.
* Pin image versions instead of relying on the mutable `latest` tag.
* Use multi-stage Docker builds to reduce production image size.
* Avoid exposing database and cache ports publicly unless required.
* Use `.dockerignore` to exclude unnecessary files from build contexts.
* Validate configuration with `docker compose config`.
* Monitor service logs and container health.
* Back up persistent data independently of container lifecycle.
* Use separate development and production configuration where appropriate.
* Document required environment variables in an `.env.example` file.
* Review the effects of `docker compose down --volumes` before running it.

# 🗁 Security Considerations

Docker Compose configuration should follow the principle of least privilege.

Important practices include:

* Avoid running application processes as root when possible.
* Use trusted and maintained base images.
* Keep Docker images and dependencies updated.
* Avoid exposing internal service ports unnecessarily.
* Store sensitive credentials outside version-controlled files.
* Use Docker secrets or an external secrets manager where supported by the deployment environment.
* Apply resource limits where appropriate.
* Restrict container capabilities when possible.
* Avoid mounting the Docker socket into application containers.
* Review bind mounts to ensure containers cannot modify unintended host files.

# 🗁 Complete Workflow

The following diagram summarizes a typical Docker Compose development workflow.

```mermaid
flowchart TD
    A["Create Application Project"] --> B["Create Dockerfile"]
    B --> C["Create compose.yaml"]
    C --> D["Define Services and Dependencies"]
    D --> E["Configure Networks and Volumes"]
    E --> F["Configure Environment Variables"]
    F --> G["Validate Configuration"]
    G --> H{"Configuration Valid?"}
    H -->|No| I["Fix Configuration"]
    I --> G
    H -->|Yes| J["Run docker compose up -d"]
    J --> K["Inspect Containers and Logs"]
    K --> L{"Application Working?"}
    L -->|No| M["Troubleshoot Services"]
    M --> K
    L -->|Yes| N["Develop and Test Application"]
    N --> O["Stop or Update Services"]
```

# 🗁 Quick Reference

**Create and start the application:**

```bash
docker compose up -d
```

**Check running services:**

```bash
docker compose ps
```

**Follow application logs:**

```bash
docker compose logs -f
```

**Execute a shell inside a service:**

```bash
docker compose exec api sh
```

**Rebuild and restart services:**

```bash
docker compose up -d --build
```

**Validate the configuration:**

```bash
docker compose config --quiet
```

**Stop the application:**

```bash
docker compose stop
```

**Remove containers and networks:**

```bash
docker compose down
```

# 🗁 Summary

Docker Compose simplifies the management of applications that require multiple containers. It provides a declarative YAML configuration for defining services, networks, volumes, environment variables, and dependencies.

With Docker Compose, developers can create repeatable development environments, coordinate service startup, manage persistent storage, and operate multi-container applications through a consistent command-line interface.

Understanding Compose is an important step toward building, testing, and deploying containerized applications.
