# Docker Compose Basics

Docker Compose is a tool for defining and running multi-container Docker applications.

Instead of creating and managing each container separately with multiple `docker run` commands, Docker Compose allows you to describe an entire application in a YAML configuration file.

With a single command, you can create, start, stop, and manage the application's services.

Docker Compose is especially useful for:

* Multi-container applications.
* Local development environments.
* Microservices architectures.
* Testing environments.
* Application stacks containing databases, APIs, and frontends.
* Reproducible development and deployment configurations.

# 🗁 What Is Docker Compose?

Docker Compose provides a declarative way to define application infrastructure.

You describe the desired application configuration, and Compose uses the Docker Engine to create and manage the required resources.

A typical Compose application can contain:

* Services.
* Containers.
* Networks.
* Volumes.
* Environment variables.
* Health checks.
* Configuration settings.
* Secrets.

For example, a web application might contain:

```mermaid
flowchart TD
    A[Docker Compose]
    A --> B[Frontend Service]
    A --> C[Backend Service]
    A --> D[Database Service]
    B --> E[Application Network]
    C --> E
    D --> E
    D --> F[Persistent Volume]
```

Compose coordinates these components through a single application definition.

# 🗁 Docker Compose vs Docker CLI

Docker CLI allows you to manage containers individually.

For example:

```bash
docker network create app-network

docker volume create database-data

docker run -d \
  --name database \
  --network app-network \
  -v database-data:/var/lib/postgresql/data \
  postgres:17

docker run -d \
  --name backend \
  --network app-network \
  nginx:alpine
```

Docker Compose allows you to describe the same application in a configuration file.

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - database-data:/var/lib/postgresql/data

  backend:
    image: nginx:alpine

volumes:
  database-data:
```

Start the application:

```bash
docker compose up -d
```

Compose automatically creates the application network and required volume.

| Feature | Docker CLI | Docker Compose |
|---|---|---|
| Container management | Individual commands | Application-level management |
| Configuration | Command-line arguments | YAML configuration |
| Multi-container applications | Manual coordination | Declarative configuration |
| Networks | Manual creation and connection | Defined in configuration |
| Volumes | Manual management | Defined in configuration |
| Reproducibility | Requires command documentation | Configuration can be version-controlled |
| Startup | Multiple commands | One command |

# 🗁 Docker Compose Installation

Docker Compose is commonly distributed as the Compose plugin for Docker CLI.

Verify Docker installation:

```bash
docker --version
```

Check Compose:

```bash
docker compose version
```

Example output:

```text
Docker Compose version v2.x.x
```

The exact version depends on the installed Docker distribution.

# 🗁 Docker Compose Plugin

Modern Docker installations use the Compose plugin.

Its command syntax is:

```bash
docker compose
```

Examples:

```bash
docker compose up
```

```bash
docker compose down
```

```bash
docker compose ps
```

The older standalone command:

```bash
docker-compose
```

belongs to the legacy Compose V1 workflow. New projects should generally use the modern Compose plugin.

# 🗁 What Is a Compose File?

A Compose file describes the application's services and supporting resources.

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

Example:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

The file defines a service named `web` that runs an Nginx container and publishes host port `8080` to container port `80`.

Start the application:

```bash
docker compose up -d
```

Open:

```text
http://localhost:8080
```

# 🗁 Basic Compose File Structure

A Compose file can contain several top-level sections.

```yaml
name: my-application

services:
  web:
    image: nginx:alpine

  database:
    image: postgres:17

networks:
  app-network:

volumes:
  database-data:
```

Main sections:

| Section | Purpose |
|---|---|
| `name` | Sets the Compose project name |
| `services` | Defines application services |
| `networks` | Defines application networks |
| `volumes` | Defines named volumes |
| `configs` | Defines configuration objects |
| `secrets` | Defines secret resources |

The exact sections required depend on the application.

# 🗁 Understanding Services

A service represents a component of an application.

Examples include:

* Frontend.
* Backend API.
* Database.
* Redis cache.
* Message broker.
* Reverse proxy.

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

Compose manages the containers associated with these services.

A service definition is not itself a container. Compose creates containers from the service configuration.

# 🗁 Understanding the Project Name

Compose groups resources into a project.

The project name is used to organize and identify resources created by Compose.

For example:

```yaml
name: ecommerce
```

Compose may create resources with names such as:

```text
ecommerce_default
ecommerce_frontend_1
ecommerce_backend_1
```

Actual container naming conventions can vary with Compose configuration and version.

Set the project name through the CLI:

```bash
docker compose -p ecommerce up -d
```

Set it through an environment variable:

```bash
COMPOSE_PROJECT_NAME=ecommerce docker compose up -d
```

The top-level `name` property provides a project name in the Compose configuration.

# 🗁 Starting an Application

Start all services defined in the Compose file:

```bash
docker compose up
```

Start services in detached mode:

```bash
docker compose up -d
```

Detached mode runs containers in the background.

Start a specific service:

```bash
docker compose up -d web
```

Build images before starting:

```bash
docker compose up --build
```

Force recreation of containers:

```bash
docker compose up -d --force-recreate
```

Compose determines which resources need to be created or updated based on the configuration and existing project state.

# 🗁 Stopping an Application

Stop all running services:

```bash
docker compose stop
```

Stop a specific service:

```bash
docker compose stop web
```

Stopped containers remain available and can be started again.

Start previously stopped services:

```bash
docker compose start
```

Start a specific service:

```bash
docker compose start web
```

# 🗁 Restarting Services

Restart all services:

```bash
docker compose restart
```

Restart one service:

```bash
docker compose restart backend
```

Restarting containers does not automatically apply every change made to the Compose configuration.

If the service configuration has changed, use:

```bash
docker compose up -d
```

Compose can recreate containers when required by the updated configuration.

# 🗁 Removing an Application

Stop and remove containers and networks created for the Compose project:

```bash
docker compose down
```

Remove project containers, networks, and associated orphan containers:

```bash
docker compose down --remove-orphans
```

Remove named volumes as well:

```bash
docker compose down -v
```

Remove images used by services:

```bash
docker compose down --rmi all
```

Be careful with volume removal because named volumes may contain persistent database data.

# 🗁 Viewing Running Services

Display services and their container status:

```bash
docker compose ps
```

Display all containers, including stopped containers:

```bash
docker compose ps -a
```

Display service names:

```bash
docker compose config --services
```

Display the project configuration:

```bash
docker compose config
```

These commands help inspect the current Compose application.

# 🗁 Viewing Container Logs

Display logs from all services:

```bash
docker compose logs
```

Follow logs continuously:

```bash
docker compose logs -f
```

Display logs for one service:

```bash
docker compose logs backend
```

Follow logs from a specific service:

```bash
docker compose logs -f backend
```

Limit the number of displayed lines:

```bash
docker compose logs --tail 100
```

Add timestamps:

```bash
docker compose logs -t
```

Logs are essential for identifying startup failures, application errors, and connectivity problems.

# 🗁 Executing Commands in Containers

Execute a command inside a running service:

```bash
docker compose exec backend sh
```

Run a command without opening an interactive shell:

```bash
docker compose exec backend node --version
```

Execute a command as a specific user:

```bash
docker compose exec -u root backend whoami
```

The `exec` command requires the target service to be running.

# 🗁 Running One-Time Commands

Use `docker compose run` to execute a one-time command using a service's configuration.

Example:

```bash
docker compose run --rm backend npm install
```

This creates a new container based on the backend service configuration, executes the command, and removes the container after completion when `--rm` is used.

Difference between `exec` and `run`:

| Command | Purpose |
|---|---|
| `docker compose exec` | Executes a command inside an existing running container |
| `docker compose run` | Creates a new one-off container for a command |

# 🗁 Validating Compose Configuration

Validate and render the Compose configuration:

```bash
docker compose config
```

Check service definitions:

```bash
docker compose config --services
```

Check resolved images:

```bash
docker compose config --images
```

Validate the configuration before deployment to identify YAML errors, invalid options, and unresolved configuration values.

# 🗁 Docker Compose Environment Variables

Compose supports environment variables for configuring applications.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: production
      PORT: 3000
```

Variables can also be supplied through the shell or an environment file.

Example `.env`:

```env
APP_ENV=production
APP_PORT=3000
```

Use the variables in the Compose file:

```yaml
services:
  backend:
    image: node:22-alpine
    environment:
      NODE_ENV: ${APP_ENV}
      PORT: ${APP_PORT}
```

Compose supports variable interpolation when processing the configuration.

# 🗁 Default Network Behavior

Compose automatically creates a default network for an application unless configured otherwise.

Services connected to the default network can discover one another through service names.

Example:

```yaml
services:
  backend:
    image: nginx:alpine

  frontend:
    image: nginx:alpine
```

The frontend can resolve the backend using:

```text
backend
```

This behavior allows services to communicate without manually assigning container IP addresses.

# 🗁 Basic Volume Configuration

Compose supports named volumes for persistent storage.

Example:

```yaml
services:
  database:
    image: postgres:17
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

Compose creates the named volume when necessary.

The database data remains available when the container is recreated, provided the volume is retained.

# 🗁 Docker Compose and Image Building

Compose can build images from Dockerfiles.

Example project structure:

```text
application/
├── compose.yaml
├── Dockerfile
└── src/
    └── server.js
```

Compose configuration:

```yaml
services:
  backend:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
```

Build and start:

```bash
docker compose up -d --build
```

Compose uses the specified build context and Dockerfile to build the service image.

# 🗁 Docker Compose Application Lifecycle

A typical application lifecycle follows these steps:

```mermaid
flowchart TD
    A[Create Compose File]
    B[Validate Configuration]
    C[Build Images]
    D[Create Networks and Volumes]
    E[Create Containers]
    F[Start Services]
    G[Monitor Application]
    H[Stop Application]
    I[Remove Resources]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
```

Common commands:

| Lifecycle Stage | Command |
|---|---|
| Validate | `docker compose config` |
| Build | `docker compose build` |
| Start | `docker compose up -d` |
| Inspect | `docker compose ps` |
| Logs | `docker compose logs` |
| Stop | `docker compose stop` |
| Remove | `docker compose down` |

# 🗁 Docker Compose Best Practices

* Use `compose.yaml` for new projects.
* Keep Compose files in version control.
* Use meaningful service names.
* Separate application configuration from source code.
* Use environment variables for configurable values.
* Avoid storing sensitive credentials directly in Compose files.
* Use named volumes for persistent application data.
* Use explicit image tags instead of relying on `latest`.
* Define application networks when isolation is required.
* Validate configuration with `docker compose config`.
* Use health checks for services that require readiness detection.
* Review the effects of `docker compose down -v` before running it.
* Keep production configuration separate from development configuration when their requirements differ.

# 🗁 Practical Lab: Run a Multi-Container Application

This lab creates a simple application stack using Nginx and PostgreSQL.

**Step 1: Create a project directory**

```bash
mkdir compose-lab
cd compose-lab
```

**Step 2: Create `compose.yaml`**

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - database

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: example-password
      POSTGRES_DB: appdb
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

**Step 3: Validate the configuration**

```bash
docker compose config
```

**Step 4: Start the application**

```bash
docker compose up -d
```

**Step 5: Check service status**

```bash
docker compose ps
```

**Step 6: Access Nginx**

Open:

```text
http://localhost:8080
```

**Step 7: View application logs**

```bash
docker compose logs
```

**Step 8: Access the database container**

```bash
docker compose exec database \
  psql -U admin -d appdb
```

Inside PostgreSQL, execute:

```sql
SELECT current_database();
```

Exit:

```sql
\q
```

**Step 9: Stop the application**

```bash
docker compose stop
```

**Step 10: Remove the application**

```bash
docker compose down
```

The named database volume remains available.

To remove it as well:

```bash
docker compose down -v
```

This lab demonstrates basic multi-container orchestration. The web and database services are running independently; application-level database connectivity would require an actual backend configured to connect to PostgreSQL.

# 🗁 Summary

Docker Compose simplifies the management of multi-container Docker applications through declarative YAML configuration.

Important concepts include:

* Compose installation and CLI usage.
* Compose files and project structure.
* Services and application resources.
* Project naming.
* Starting, stopping, and removing applications.
* Logs and command execution.
* Configuration validation.
* Environment variable interpolation.
* Automatic network creation.
* Named volumes.
* Image building.
* Application lifecycle management.

Docker Compose provides a practical foundation for defining, running, and maintaining multi-container applications.
