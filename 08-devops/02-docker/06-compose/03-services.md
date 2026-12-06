# Docker Compose Services

Services are the fundamental building blocks of a Docker Compose application.

A service represents an application component that Compose can build, create, start, stop, and manage.

A typical application may contain multiple services, such as:

* Frontend application.
* Backend API.
* Database.
* Cache.
* Message broker.
* Background worker.
* Reverse proxy.

Each service defines how its containers should be configured and executed.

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

Compose uses these definitions to manage the application as a coordinated group.

# 🗁 Service Names

Each service is identified by a unique name within the Compose project.

```yaml
services:
  web:
    image: nginx:alpine

  api:
    image: node:22-alpine

  db:
    image: postgres:17
```

Here:

| Service | Responsibility |
|---|---|
| `web` | Serves frontend content |
| `api` | Runs backend application logic |
| `db` | Stores application data |

Service names are important because they are used in:

* Compose commands.
* Service dependencies.
* Network communication.
* Configuration references.
* Container identification.

Other containers connected to the same Compose network can normally reach a service using its service name as a DNS hostname.

For example:

```text
http://api:3000
```

# 🗁 Service Configuration

A service can define many configuration properties.

```yaml
services:
  backend:
    image: node:22-alpine
    container_name: backend-container
    working_dir: /app
    command: node server.js
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
    volumes:
      - ./backend:/app
    networks:
      - app-network
```

Important service properties include:

| Property | Purpose |
|---|---|
| `image` | Specifies the container image |
| `build` | Builds an image from a Dockerfile |
| `container_name` | Assigns a custom container name |
| `command` | Overrides the default command |
| `entrypoint` | Overrides the image entrypoint |
| `environment` | Defines container environment variables |
| `env_file` | Loads environment variables from files |
| `ports` | Publishes container ports |
| `expose` | Documents or exposes internal service ports |
| `volumes` | Mounts persistent or host storage |
| `networks` | Connects services to networks |
| `depends_on` | Defines service dependencies |
| `healthcheck` | Configures health monitoring |
| `restart` | Defines restart behavior |
| `deploy` | Defines deployment-oriented configuration |
| `profiles` | Controls optional service activation |

# 🗁 Image-Based Services

A service can use an existing image from a container registry.

```yaml
services:
  web:
    image: nginx:alpine

  database:
    image: postgres:17

  cache:
    image: redis:7-alpine
```

Compose pulls images when necessary.

Pull all configured service images:

```bash
docker compose pull
```

Start the application:

```bash
docker compose up -d
```

Using explicit image tags improves reproducibility compared with relying on mutable tags such as `latest`.

For stronger image integrity, use image digests.

# 🗁 Build-Based Services

A service can build its image from a local Dockerfile.

Project structure:

```text
my-app/
├── compose.yaml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
└── frontend/
    ├── Dockerfile
    └── index.html
```

Compose configuration:

```yaml
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
```

Build all service images:

```bash
docker compose build
```

Build and start services:

```bash
docker compose up -d --build
```

A service can use both `build` and `image`:

```yaml
services:
  backend:
    image: my-backend:1.0
    build:
      context: ./backend
```

Here, `image` specifies the resulting image name and tag, while `build` specifies how the image is produced.

# 🗁 Service Dependencies

The `depends_on` property defines relationships between services.

Example:

```yaml
services:
  backend:
    image: my-backend:1.0
    depends_on:
      - database

  database:
    image: postgres:17
```

Compose starts `database` before `backend`.

However, startup order does not guarantee application readiness.

A database container may be running while PostgreSQL is still initializing.

# 🗁 Dependency Conditions

Long-form `depends_on` supports conditions that control when dependent services can start.

```yaml
services:
  backend:
    image: my-backend:1.0
    depends_on:
      database:
        condition: service_healthy

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: local-password
      POSTGRES_DB: appdb
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U appuser -d appdb
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s
```

Supported conditions include:

| Condition | Meaning |
|---|---|
| `service_started` | Dependency has started |
| `service_healthy` | Dependency has become healthy |
| `service_completed_successfully` | Dependency has exited successfully |

`service_healthy` requires the dependency to define a health check.

`service_completed_successfully` is useful for one-time initialization or migration services.

Example:

```yaml
services:
  migration:
    image: my-backend:1.0
    command: npm run migrate
    depends_on:
      database:
        condition: service_healthy

  backend:
    image: my-backend:1.0
    depends_on:
      migration:
        condition: service_completed_successfully
      database:
        condition: service_healthy

  database:
    image: postgres:17
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser"]
      interval: 10s
      timeout: 5s
      retries: 5
```

This creates the intended startup sequence:

1. Database becomes healthy.
2. Migration service executes.
3. Backend starts after successful migration.

Applications should still implement connection retries because dependencies can become unavailable after startup.

# 🗁 Service Networking

Services connected to the same network can communicate using service names.

```yaml
services:
  frontend:
    image: nginx:alpine
    networks:
      - app-network

  backend:
    image: my-backend:1.0
    networks:
      - app-network

  database:
    image: postgres:17
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

The backend can connect to PostgreSQL using:

```text
Host: database
Port: 5432
```

The frontend can communicate with the backend using:

```text
http://backend:3000
```

Inside a container, `localhost` refers to that same container, not another service.

This distinction is essential when configuring multi-container applications.

# 🗁 Service Scaling

Compose can run multiple container instances of a service.

Example:

```bash
docker compose up -d --scale backend=3
```

This creates three backend containers, assuming the service configuration permits scaling.

Inspect running services:

```bash
docker compose ps
```

A scaled service typically receives container names such as:

```text
myapp-backend-1
myapp-backend-2
myapp-backend-3
```

Important considerations:

* Avoid fixed `container_name` values for services that need scaling.
* Do not publish the same fixed host port from every replica.
* Ensure the application supports multiple instances.
* Use a load balancer or reverse proxy to distribute requests.
* Ensure shared state is stored outside individual containers when necessary.

Scaling a service does not automatically configure an external load balancer.

# 🗁 Deploy Replicas

The `deploy.replicas` property can express a desired replica count in deployment-oriented Compose configurations.

Example:

```yaml
services:
  backend:
    image: my-backend:1.0
    deploy:
      replicas: 3
```

For ordinary local Docker Compose workflows, use the `--scale` command when explicitly scaling a service:

```bash
docker compose up -d --scale backend=3
```

Deployment-oriented properties may have different support depending on the Compose implementation and target platform.

# 🗁 One-Off Services

A one-off service runs a task without requiring a continuously running application container.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    working_dir: /app
    volumes:
      - ./backend:/app
    command: node server.js
```

Run a one-off command using the service configuration:

```bash
docker compose run --rm backend npm install
```

Execute a command in an existing running service container:

```bash
docker compose exec backend node --version
```

The difference:

| Command | Behavior |
|---|---|
| `docker compose run` | Creates a new one-off container |
| `docker compose exec` | Executes a command in an existing running container |

`docker compose run` does not publish configured service ports by default. Use `--service-ports` when the one-off container should publish them.

# 🗁 Service Profiles

Profiles allow optional services to be activated selectively.

```yaml
services:
  backend:
    image: my-backend:1.0

  database:
    image: postgres:17

  adminer:
    image: adminer
    profiles:
      - development

  debug:
    image: alpine:latest
    profiles:
      - debugging
```

Start the default application:

```bash
docker compose up -d
```

Start the application with development tools:

```bash
docker compose --profile development up -d
```

Enable multiple profiles:

```bash
docker compose --profile development --profile debugging up -d
```

Profiles are useful for optional services such as:

* Database administration tools.
* Debugging utilities.
* Development-only services.
* Test runners.
* Monitoring tools.

# 🗁 Service Lifecycle Commands

Docker Compose provides commands for managing individual services.

Start a specific service and its required dependencies:

```bash
docker compose up -d backend
```

Stop a specific service:

```bash
docker compose stop backend
```

Start a stopped service:

```bash
docker compose start backend
```

Restart a service:

```bash
docker compose restart backend
```

Remove a stopped service container:

```bash
docker compose rm backend
```

View service logs:

```bash
docker compose logs backend
```

Follow service logs:

```bash
docker compose logs -f backend
```

Execute a command inside a service:

```bash
docker compose exec backend sh
```

List service names:

```bash
docker compose config --services
```

# 🗁 Service Configuration Inspection

Inspect the resolved Compose configuration:

```bash
docker compose config
```

List configured services:

```bash
docker compose config --services
```

List images used by services:

```bash
docker compose config --images
```

View running containers:

```bash
docker compose ps
```

Inspect a specific container:

```bash
docker inspect "$(docker compose ps -q backend)"
```

These commands help diagnose incorrect service definitions, environment interpolation, image configuration, and runtime behavior.

# 🗁 Practical Lab: Multi-Service Application

Create a Compose application containing:

* Nginx frontend.
* Node.js backend.
* PostgreSQL database.
* Dedicated application network.
* Persistent database storage.
* Database health checks.
* Backend dependency conditions.

**Step 1: Create the project structure**

```text
multi-service-app/
├── compose.yaml
└── backend/
    ├── Dockerfile
    ├── package.json
    └── server.js
```

**Step 2: Create the backend Dockerfile**

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

**Step 3: Create `package.json`**

```json
{
  "name": "compose-backend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^5.0.0",
    "pg": "^8.0.0"
  }
}
```

**Step 4: Create `server.js`**

```javascript
const express = require("express");
const { Pool } = require("pg");

const app = express();
const port = 3000;

const pool = new Pool({
  host: process.env.DB_HOST || "database",
  port: Number(process.env.DB_PORT || 5432),
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  database: process.env.DB_NAME,
});

app.get("/", async (req, res) => {
  try {
    const result = await pool.query("SELECT NOW() AS server_time");

    res.json({
      message: "Backend is running",
      databaseTime: result.rows[0].server_time,
    });
  } catch (error) {
    res.status(503).json({
      message: "Database is unavailable",
    });
  }
});

app.listen(port, "0.0.0.0", () => {
  console.log(`Backend listening on port ${port}`);
});
```

**Step 5: Create `compose.yaml`**

```yaml
name: multi-service-app

services:
  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - backend
    networks:
      - frontend-network

  backend:
    build:
      context: ./backend
    environment:
      DB_HOST: database
      DB_PORT: "5432"
      DB_USER: appuser
      DB_PASSWORD: local-development-password
      DB_NAME: appdb
    depends_on:
      database:
        condition: service_healthy
    networks:
      - frontend-network
      - backend-network

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: local-development-password
      POSTGRES_DB: appdb
    volumes:
      - database-data:/var/lib/postgresql/data
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U appuser -d appdb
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

**Step 6: Start the application**

```bash
docker compose up -d --build
```

**Step 7: Check the services**

```bash
docker compose ps
```

**Step 8: Inspect backend logs**

```bash
docker compose logs -f backend
```

**Step 9: Test backend connectivity**

```bash
curl http://localhost:3000
```

The backend does not publish port `3000` in this configuration. For direct host testing, temporarily add this to the backend service:

```yaml
ports:
  - "3000:3000"
```

Then recreate the application:

```bash
docker compose up -d
```

Test:

```bash
curl http://localhost:3000
```

**Step 10: Clean up**

```bash
docker compose down
```

Remove persistent database storage as well:

```bash
docker compose down -v
```

# 🗁 Best Practices

* Use meaningful service names.
* Keep each service focused on one primary responsibility.
* Prefer explicit image tags or digests.
* Use build contexts carefully.
* Avoid unnecessary fixed container names.
* Use health checks for important dependencies.
* Distinguish service startup order from application readiness.
* Use service names for internal DNS-based communication.
* Separate application networks when appropriate.
* Store persistent data in named volumes.
* Use environment variables for configurable application settings.
* Keep credentials out of source-controlled Compose files.
* Use profiles for optional services.
* Scale stateless services when the application supports multiple instances.
* Use reverse proxies or load balancers for traffic distribution.
* Inspect resolved configuration before deployment.
* Implement application-level retries for transient dependency failures.

# 🗁 Summary

Docker Compose services represent the individual components of a multi-container application.

Important service concepts include:

* Service names and configuration.
* Image-based and build-based services.
* Dependency management.
* Health-based startup conditions.
* Service networking.
* Scaling and replicas.
* One-off service containers.
* Profiles.
* Service lifecycle commands.
* Configuration inspection.

Understanding service configuration makes it possible to design modular, maintainable, and scalable containerized applications.
