# Run a Docker Development Environment

A Docker development environment provides a consistent workspace for developing, testing, and debugging applications without requiring every developer to install the same runtime, database, cache, or supporting services directly on their host machine.

Docker Compose makes it possible to define an entire development stack in a single configuration file. Developers can start the application and its dependencies with one command, share the same service configuration, and keep development environments isolated from one another.

This guide demonstrates how to build a practical development environment using Docker Compose, including application containers, databases, environment variables, bind mounts, hot reloading, networking, debugging, and persistent storage.

# 🗁 Learning Objectives

By the end of this guide, you will be able to:

* Design a containerized development environment.
* Configure multiple services with Docker Compose.
* Mount source code into containers.
* Enable application hot reloading.
* Connect an application to a database.
* Configure development environment variables.
* Persist database data using named volumes.
* Debug application containers.
* Run development commands inside containers.
* Separate development and production configurations.

# 🗁 Prerequisites

You should have:

* Docker Engine installed and running.
* Docker Compose v2 available.
* Basic knowledge of Dockerfiles.
* Basic knowledge of Docker networking and volumes.
* Familiarity with Node.js, Python, or another application runtime.

Verify the installation:

```bash
docker --version
docker compose version
```

# 🗁 Understand a Containerized Development Environment

A typical development environment contains several cooperating services:

* Application service: runs the application code.
* Database service: stores application data.
* Cache service: provides temporary or frequently accessed data.
* Supporting services: provide additional development functionality.

The services communicate through a Docker network.

```mermaid
flowchart TD
    A["Developer / IDE"] --> B["Application Source Code"]
    B --> C["Application Container"]
    C --> D["Docker Network"]
    D --> E["Database Container"]
    D --> F["Redis Container"]
    C --> G["Application Logs"]
    E --> H["Persistent Database Volume"]
    F --> I["Persistent Redis Volume"]
```

The host machine provides the development tools and source code, while Docker provides isolated runtime environments.

# 🗁 Create a Development Project

Create a project directory:

```bash
mkdir docker-dev-environment
cd docker-dev-environment
```

Create the following structure:

```text
docker-dev-environment/
├── app/
│   ├── package.json
│   └── server.js
├── docker/
│   └── Dockerfile.dev
├── .dockerignore
├── .env
├── .env.example
├── compose.yaml
└── README.md
```

The `app` directory contains application source code.

The `docker` directory contains Docker-specific build configuration.

The Compose file defines the development services and their relationships.

# 🗁 Create a Sample Node.js Application

Initialize the application:

```bash
mkdir app
cd app
npm init -y
npm install express
cd ..
```

Create `app/server.js`:

```javascript
const express = require("express");

const app = express();

const port = process.env.PORT || 3000;
const environment = process.env.NODE_ENV || "development";

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Docker development environment is running",
    environment,
  });
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "healthy",
  });
});

app.listen(port, "0.0.0.0", () => {
  console.log(`Server listening on port ${port}`);
});
```

The application listens on `0.0.0.0`, allowing it to accept connections from outside the container.

Listening only on `localhost` or `127.0.0.1` inside the container would prevent normal access through the published container port.

Update `app/package.json` with a development script:

```json
{
  "name": "docker-dev-environment",
  "version": "1.0.0",
  "description": "Docker development environment example",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "node --watch server.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Generate and retain `package-lock.json`:

```bash
cd app
npm install
cd ..
```

The lockfile makes dependency installation more reproducible.

# 🗁 Create a Development Dockerfile

Create `docker/Dockerfile.dev`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY app/package*.json ./

RUN npm ci

COPY app/ ./

EXPOSE 3000

CMD ["npm", "run", "dev"]
```

This Dockerfile:

* Uses a Node.js Alpine base image.
* Sets `/app` as the working directory.
* Copies dependency manifests.
* Installs dependencies, including development dependencies.
* Copies the application source.
* Documents the application port.
* Starts the application in watch mode.

The development image intentionally includes development dependencies.

Production images should normally use a separate build process and install only the dependencies required at runtime.

# 🗁 Create a .dockerignore File

Create `.dockerignore`:

```dockerignore
.git
.gitignore
node_modules
**/node_modules
.env
.env.*
!.env.example
npm-debug.log
coverage
dist
```

This prevents unnecessary files from being sent to the Docker build context.

In particular, excluding local `node_modules` avoids copying host-installed dependencies into the image.

The `.dockerignore` file is not a replacement for proper secret management. Keep credentials out of source control and image layers.

# 🗁 Configure Environment Variables

Create `.env.example`:

```env
NODE_ENV=development
PORT=3000

POSTGRES_DB=appdb
POSTGRES_USER=appuser
POSTGRES_PASSWORD=change-this-local-password

REDIS_HOST=redis
REDIS_PORT=6379
```

Create `.env` using appropriate local development values:

```env
NODE_ENV=development
PORT=3000

POSTGRES_DB=appdb
POSTGRES_USER=appuser
POSTGRES_PASSWORD=local-development-password

REDIS_HOST=redis
REDIS_PORT=6379
```

Add `.env` to `.gitignore`:

```gitignore
.env
.env.*
!.env.example
```

The `.env.example` file documents the required variables without exposing local credentials.

Docker Compose automatically reads a project-level `.env` file for Compose variable interpolation. That does not automatically inject every variable into every container. Container variables must be explicitly configured through `environment` or `env_file`.

# 🗁 Configure Docker Compose

Create `compose.yaml`:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile.dev

    container_name: dev-app

    command: npm run dev

    ports:
      - "${PORT:-3000}:3000"

    environment:
      NODE_ENV: development
      PORT: 3000
      POSTGRES_HOST: postgres
      POSTGRES_PORT: 5432
      POSTGRES_DB: ${POSTGRES_DB:-appdb}
      POSTGRES_USER: ${POSTGRES_USER:-appuser}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
      REDIS_HOST: redis
      REDIS_PORT: 6379

    volumes:
      - ./app:/app
      - app_node_modules:/app/node_modules

    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy

    networks:
      - dev-network

  postgres:
    image: postgres:17-alpine

    container_name: dev-postgres

    environment:
      POSTGRES_DB: ${POSTGRES_DB:-appdb}
      POSTGRES_USER: ${POSTGRES_USER:-appuser}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}

    ports:
      - "127.0.0.1:5432:5432"

    volumes:
      - postgres_data:/var/lib/postgresql/data

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U "$$POSTGRES_USER" -d "$$POSTGRES_DB"
      interval: 5s
      timeout: 5s
      retries: 10

    networks:
      - dev-network

  redis:
    image: redis:7-alpine

    container_name: dev-redis

    ports:
      - "127.0.0.1:6379:6379"

    volumes:
      - redis_data:/data

    command: redis-server --appendonly yes

    healthcheck:
      test:
        - CMD
        - redis-cli
        - ping
      interval: 5s
      timeout: 3s
      retries: 10

    networks:
      - dev-network

volumes:
  app_node_modules:
  postgres_data:
  redis_data:

networks:
  dev-network:
    driver: bridge
```

This configuration defines three services:

| Service | Purpose | Internal Port |
|---|---|---:|
| `app` | Node.js application | 3000 |
| `postgres` | PostgreSQL database | 5432 |
| `redis` | Redis cache | 6379 |

Important configuration details:

* `build` specifies how to create the application image.
* `ports` publishes container ports to the host.
* `environment` supplies container environment variables.
* `volumes` mounts application source code and persists data.
* `depends_on` controls startup ordering.
* `healthcheck` determines whether supporting services are ready.
* `networks` provides service-to-service communication.

The database and Redis ports are bound to host loopback addresses, making them accessible from the local development machine without exposing them on every network interface.

The application reaches PostgreSQL through the hostname `postgres` and Redis through `redis`. Container-to-container communication uses service names and container ports, not host-published ports.

# 🗁 Validate the Compose Configuration

Before starting services, validate the Compose file:

```bash
docker compose config
```

This command resolves Compose configuration and variable interpolation.

If the configuration references a missing required variable, Compose reports an error.

Check the service list:

```bash
docker compose config --services
```

Expected services:

```text
app
postgres
redis
```

# 🗁 Build and Start the Development Environment

Build the application image:

```bash
docker compose build
```

Start all services:

```bash
docker compose up -d
```

Build and start in one command:

```bash
docker compose up -d --build
```

Check service status:

```bash
docker compose ps
```

Follow application logs:

```bash
docker compose logs -f app
```

Follow logs for all services:

```bash
docker compose logs -f
```

The development environment is ready when the supporting services are healthy and the application has started successfully.

# 🗁 Understand Bind Mounts

A bind mount connects a directory or file on the host machine to a path inside a container.

The application service uses:

```yaml
volumes:
  - ./app:/app
```

This maps the local `app` directory to `/app` inside the container.

When a developer changes `server.js`, the container sees the updated file without rebuilding the image.

Bind mounts are particularly useful for:

* Application source code.
* Configuration files.
* Development scripts.
* Test files.
* Local debugging.

A bind mount can also hide files that were originally present at the target path in the image. This matters when mounting a source directory over a directory that already contains installed dependencies.

# 🗁 Preserve Container Dependencies with a Named Volume

The Compose configuration also includes:

```yaml
volumes:
  - ./app:/app
  - app_node_modules:/app/node_modules
```

The source directory is bind-mounted into the container, while `node_modules` is stored in a separate named volume.

This prevents the host's `node_modules` directory from replacing the dependencies installed inside the container.

The named volume is managed by Docker.

List volumes:

```bash
docker volume ls
```

Inspect the dependency volume:

```bash
docker volume inspect docker-dev-environment_app_node_modules
```

The exact volume name depends on the Compose project name.

# 🗁 Enable Hot Reloading

Hot reloading or automatic restart allows developers to see code changes without manually restarting the application.

The example uses Node.js watch mode:

```json
{
  "scripts": {
    "dev": "node --watch server.js"
  }
}
```

The Dockerfile starts the development script:

```dockerfile
CMD ["npm", "run", "dev"]
```

The Compose configuration mounts the source directory:

```yaml
volumes:
  - ./app:/app
  - app_node_modules:/app/node_modules
```

Edit `app/server.js` and save the file.

Follow the logs:

```bash
docker compose logs -f app
```

Node.js should detect the source change and restart the application.

For larger applications, frameworks such as Vite, Next.js, NestJS, and other development servers provide their own watch and hot-module-replacement mechanisms.

File change detection can behave differently on Docker Desktop, network-mounted directories, or certain host operating systems. If file watching fails, configure the framework's polling mode where appropriate.

# 🗁 Connect the Application to PostgreSQL

The Compose service name acts as the hostname inside the Docker network.

The application should use:

```env
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
POSTGRES_DB=appdb
POSTGRES_USER=appuser
POSTGRES_PASSWORD=local-development-password
```

Do not use `localhost` as the database hostname from inside the application container. Inside a container, `localhost` refers to that same container.

For example, a Node.js application can connect using the `pg` package.

Install it:

```bash
cd app
npm install pg
cd ..
```

Create `app/db.js`:

```javascript
const { Pool } = require("pg");

const pool = new Pool({
  host: process.env.POSTGRES_HOST || "postgres",
  port: Number(process.env.POSTGRES_PORT || 5432),
  database: process.env.POSTGRES_DB,
  user: process.env.POSTGRES_USER,
  password: process.env.POSTGRES_PASSWORD,
});

module.exports = pool;
```

Add a database health endpoint to `server.js`:

```javascript
const pool = require("./db");

app.get("/db-health", async (req, res) => {
  try {
    await pool.query("SELECT 1");

    res.status(200).json({
      database: "connected",
    });
  } catch (error) {
    console.error("Database connection failed:", error.message);

    res.status(503).json({
      database: "unavailable",
    });
  }
});
```

Restart the application if required:

```bash
docker compose restart app
```

Test the database endpoint:

```bash
curl http://localhost:3000/db-health
```

A successful response confirms that the application can reach PostgreSQL.

# 🗁 Connect the Application to Redis

The Redis service is reachable using its Compose service name.

Install a Redis client:

```bash
cd app
npm install redis
cd ..
```

Create `app/redis.js`:

```javascript
const { createClient } = require("redis");

const client = createClient({
  socket: {
    host: process.env.REDIS_HOST || "redis",
    port: Number(process.env.REDIS_PORT || 6379),
  },
});

client.on("error", (error) => {
  console.error("Redis error:", error.message);
});

module.exports = client;
```

Connect the Redis client during application startup:

```javascript
const redisClient = require("./redis");

async function startServer() {
  await redisClient.connect();

  app.listen(port, "0.0.0.0", () => {
    console.log(`Server listening on port ${port}`);
  });
}

startServer().catch((error) => {
  console.error("Application startup failed:", error);
  process.exit(1);
});
```

A real application should also close database and Redis connections gracefully when it receives termination signals.

# 🗁 Execute Commands Inside Containers

Run a command inside the running application container:

```bash
docker compose exec app sh
```

Inspect the application directory:

```bash
pwd
ls -la
```

Check the Node.js version:

```bash
node --version
```

Check installed dependencies:

```bash
npm list --depth=0
```

Exit the shell:

```bash
exit
```

Run a one-time command without entering an interactive shell:

```bash
docker compose exec app npm --version
```

Execute a command in a service that is not running:

```bash
docker compose run --rm app npm install
```

The `run` command creates a temporary container using the service configuration. The `--rm` option removes it after the command finishes.

# 🗁 Debug the Development Environment

Inspect running services:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs app
```

Follow application logs:

```bash
docker compose logs -f app
```

Inspect the application container:

```bash
docker inspect dev-app
```

Inspect resource usage:

```bash
docker stats
```

Open a shell in the application container:

```bash
docker compose exec app sh
```

Test the application from the host:

```bash
curl http://localhost:3000
```

Test PostgreSQL readiness:

```bash
docker compose exec postgres pg_isready
```

Open a PostgreSQL shell:

```bash
docker compose exec postgres \
  psql -U appuser -d appdb
```

Test Redis:

```bash
docker compose exec redis redis-cli ping
```

Expected Redis response:

```text
PONG
```

Inspect network configuration:

```bash
docker network ls
```

Inspect the Compose network:

```bash
docker network inspect docker-dev-environment_dev-network
```

The actual network name depends on the Compose project name.

# 🗁 Configure Development and Production Separately

Development and production environments have different requirements.

| Area | Development | Production |
|---|---|---|
| Source code | Bind-mounted | Included in image |
| Dependencies | Development dependencies included | Production dependencies |
| File watching | Enabled | Usually disabled |
| Debugging | Enabled | Restricted |
| Port exposure | Local development ports | Controlled ingress |
| Secrets | Local environment configuration | Secret management |
| Image | Development image | Optimized production image |
| Logging | Developer-friendly output | Centralized logging |
| Restart behavior | Developer-controlled | Deployment-managed |

Avoid using the development Dockerfile as the production image definition.

A development image may include:

* Compilers and build tools.
* Development dependencies.
* Debugging utilities.
* Source code mounted from the host.
* File-watching processes.

Production images should be built with a separate Dockerfile or production build target.

# 🗁 Use a Separate Compose Override

Compose supports multiple configuration files.

Keep the base configuration in `compose.yaml` and create `compose.override.yaml` for local development-specific settings.

Example `compose.override.yaml`:

```yaml
services:
  app:
    command: npm run dev

    volumes:
      - ./app:/app
      - app_node_modules:/app/node_modules

    environment:
      NODE_ENV: development
```

Start with both files:

```bash
docker compose \
  -f compose.yaml \
  -f compose.override.yaml \
  up -d --build
```

Compose merges the configuration files.

The override file can be used for local development settings while the base file defines shared service configuration.

Be aware that Docker Compose automatically discovers the conventional `compose.override.yaml` file in supported default project configurations. When specifying multiple files explicitly, include each file in the intended order.

# 🗁 Use Development Profiles

Compose profiles allow optional services to be started only when needed.

For example, add a database administration interface:

```yaml
services:
  adminer:
    image: adminer:latest

    profiles:
      - tools

    ports:
      - "127.0.0.1:8080:8080"

    depends_on:
      - postgres

    networks:
      - dev-network
```

Start the normal development environment:

```bash
docker compose up -d
```

Start the environment with the optional tools profile:

```bash
docker compose --profile tools up -d
```

Open the administration interface:

```text
http://localhost:8080
```

Use the PostgreSQL service name `postgres` as the database server hostname in the administration interface.

Optional tools should remain disabled unless they are needed.

# 🗁 Manage Database Data

The PostgreSQL service uses a named volume:

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

This stores database files outside the container's writable layer.

Restarting or recreating the container does not normally remove the named volume.

List volumes:

```bash
docker volume ls
```

Inspect database volume details:

```bash
docker volume inspect docker-dev-environment_postgres_data
```

Create a database backup:

```bash
docker compose exec -T postgres \
  pg_dump -U appuser appdb \
  > backup.sql
```

Restore a backup into the database:

```bash
docker compose exec -T postgres \
  psql -U appuser -d appdb \
  < backup.sql
```

For a clean development reset, remove the stack and its named volumes only when the stored data is no longer needed.

# 🗁 Stop and Restart the Environment

Stop services without removing containers:

```bash
docker compose stop
```

Start stopped services:

```bash
docker compose start
```

Restart services:

```bash
docker compose restart
```

Stop and remove containers and networks:

```bash
docker compose down
```

Remove containers, networks, and named volumes:

```bash
docker compose down -v
```

The `-v` option removes the Compose-managed named volumes. This permanently removes the corresponding stored database and cache data unless it has been backed up.

Do not use it casually when you need to preserve development data.

# 🗁 Rebuild After Configuration Changes

Rebuild the application image:

```bash
docker compose build app
```

Recreate the application container:

```bash
docker compose up -d --no-deps app
```

Rebuild and recreate all services:

```bash
docker compose up -d --build
```

A bind-mounted source file change normally does not require an image rebuild. A change to the Dockerfile or installed dependencies may require rebuilding the image and recreating the container.

# 🗁 Troubleshoot Common Development Environment Problems

**1. Application is not accessible from the host**

Check whether the container is running:

```bash
docker compose ps
```

Check the application logs:

```bash
docker compose logs app
```

Verify that the application listens on `0.0.0.0` inside the container and that the host port is published correctly.

**2. Application cannot connect to PostgreSQL**

Check the database service:

```bash
docker compose ps postgres
```

Check readiness:

```bash
docker compose exec postgres pg_isready
```

Verify the application uses:

```text
POSTGRES_HOST=postgres
POSTGRES_PORT=5432
```

Do not use `localhost` as the database hostname from inside the application container.

**3. Application cannot find installed dependencies**

A bind mount can hide files that were present in the image.

Check the dependency directory:

```bash
docker compose exec app ls -la /app/node_modules
```

If dependencies are missing, recreate the dependency volume or install them in the container:

```bash
docker compose exec app npm install
```

If you intentionally need to reset the dependency volume, identify and remove only the correct volume before rebuilding the environment.

**4. Source code changes are not detected**

Check the development command:

```bash
docker compose exec app npm run
```

Verify the source bind mount:

```bash
docker inspect dev-app
```

If file notifications are unreliable on the host platform, configure the development framework to poll for changes.

**5. Port is already in use**

Example error:

```text
Bind for 0.0.0.0:3000 failed: port is already allocated
```

Find the process using the port on Linux:

```bash
sudo ss -ltnp | grep ':3000'
```

Change the host port in `.env`:

```env
PORT=3001
```

The Compose mapping `${PORT:-3000}:3000` publishes host port `3001` to container port `3000`.

**6. Database data disappears**

Check that the database uses a named volume:

```bash
docker compose config
```

Inspect existing volumes:

```bash
docker volume ls
```

Avoid running:

```bash
docker compose down -v
```

when you need to retain database data.

**7. Environment variables are missing**

Inspect the application's environment:

```bash
docker compose exec app printenv
```

Verify that variables are explicitly configured under the service's `environment` or `env_file` settings.

Remember that Compose project-level `.env` values are primarily used for Compose interpolation; they are not automatically passed into every container.

**8. Services start before dependencies are ready**

Use health checks for services that support them and configure:

```yaml
depends_on:
  postgres:
    condition: service_healthy
```

Startup ordering alone does not guarantee that a service is ready to accept connections.

Applications should also handle temporary dependency failures and retry connections when appropriate.

# 🗁 Development Environment Command Reference

| Task | Command |
|---|---|
| Validate Compose configuration | `docker compose config` |
| List services | `docker compose config --services` |
| Build images | `docker compose build` |
| Start environment | `docker compose up -d` |
| Build and start | `docker compose up -d --build` |
| View status | `docker compose ps` |
| View all logs | `docker compose logs -f` |
| View application logs | `docker compose logs -f app` |
| Enter application container | `docker compose exec app sh` |
| Run a one-time command | `docker compose run --rm app COMMAND` |
| Restart services | `docker compose restart` |
| Stop services | `docker compose stop` |
| Remove containers and networks | `docker compose down` |
| Remove volumes too | `docker compose down -v` |
| Inspect Docker resources | `docker stats` |

# 🗁 Best Practices

* Keep development and production Dockerfiles separate.
* Use Docker Compose to define related development services.
* Store local configuration in environment files excluded from Git.
* Commit `.env.example` with documented variable names.
* Use bind mounts for application source code.
* Use named volumes for dependencies and persistent service data where appropriate.
* Avoid mounting host `node_modules` into a Linux container.
* Use service names for container-to-container communication.
* Bind development-only database ports to host loopback when possible.
* Add health checks to supporting services.
* Do not assume that startup order means service readiness.
* Use automatic reload tools for efficient development.
* Keep development images separate from production images.
* Avoid exposing debugging services outside the local development environment.
* Back up database data before destructive volume operations.
* Use separate credentials for development and production.
* Keep Docker images and dependencies updated.
* Avoid storing credentials in Dockerfiles, image layers, or source control.
* Document the commands required to start, stop, and debug the environment.

# 🗁 Complete Development Environment Workflow

```mermaid
flowchart TD
    A["Create Application Project"] --> B["Write Application Code"]
    B --> C["Create Development Dockerfile"]
    C --> D["Configure Environment Variables"]
    D --> E["Define Compose Services"]
    E --> F["Configure Bind Mounts and Volumes"]
    F --> G["Validate Compose Configuration"]
    G --> H["Build Development Images"]
    H --> I["Start Services"]
    I --> J["Check Health and Logs"]
    J --> K["Develop and Test Application"]
    K --> L["Debug or Modify Source Code"]
    L --> M["Hot Reload"]
    M --> K
    K --> N["Stop Development Environment"]
```

# 🗁 Summary

A Docker-based development environment provides a repeatable and isolated workspace for application development.

Docker Compose coordinates the application, database, cache, and supporting services. Bind mounts make source code changes available inside containers, while named volumes preserve dependencies and application data.

Environment variables configure each service, service names provide internal network discovery, and health checks help coordinate startup.

A well-designed development environment should be easy to start, easy to debug, safe to reset, and clearly separated from production deployment configuration.
