# Container Health Checks

Container health checks allow Docker to monitor whether an application inside a container is functioning correctly.

A container can be running without its application being healthy. For example, an application process may remain active while its HTTP server is unresponsive, its database connection is unavailable, or an internal dependency has failed.

Docker provides the `HEALTHCHECK` instruction and corresponding runtime configuration to detect these conditions.

# 🗁 Understanding Container Health

Docker distinguishes between container execution state and application health.

| State | Description |
|---|---|
| Running | The container's primary process is executing. |
| Healthy | The configured health check succeeds. |
| Unhealthy | The configured health check repeatedly fails. |
| Starting | Docker is still within the health-check startup period. |

A container can be running but unhealthy.

For example:

```text
Container Status: Running
Health Status: Unhealthy
```

This means the container process is still executing, but its health check is failing.

# 🗁 Why Health Checks Are Important

Health checks help detect application-level failures that process monitoring alone cannot identify.

Common use cases include:

* Checking whether an HTTP application responds.
* Verifying database connectivity.
* Testing whether a service is ready to accept requests.
* Monitoring application initialization.
* Detecting failed internal dependencies.
* Identifying unresponsive services.
* Improving container monitoring and troubleshooting.

# 🗁 Docker HEALTHCHECK Instruction

The Dockerfile `HEALTHCHECK` instruction defines a command that Docker periodically executes inside a container.

Basic syntax:

```dockerfile
HEALTHCHECK [OPTIONS] CMD command
```

Disable an inherited health check:

```dockerfile
HEALTHCHECK NONE
```

Example:

```dockerfile
FROM nginx:alpine

HEALTHCHECK CMD wget -q --spider http://127.0.0.1/ || exit 1
```

Docker executes the command periodically.

* Exit code `0`: Health check succeeds.
* Exit code `1`: Health check fails.
* Exit code `2`: Reserved by Docker; should not be used.

After enough consecutive failures, Docker marks the container as unhealthy.

# 🗁 HEALTHCHECK Options

Docker supports several options for configuring health checks.

| Option | Description | Default |
|---|---|---|
| `--interval` | Time between health checks | 30 seconds |
| `--timeout` | Maximum time allowed for a check | 30 seconds |
| `--start-period` | Initialization period during which failures do not count toward the failure threshold | 0 seconds |
| `--start-interval` | Time between checks during the startup period | 5 seconds |
| `--retries` | Consecutive failures required to mark the container unhealthy | 3 |

Example:

```dockerfile
HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --start-period=60s \
  --start-interval=5s \
  --retries=3 \
  CMD wget -q --spider http://127.0.0.1/ || exit 1
```

This configuration:

* Runs checks every 30 seconds during normal operation.
* Allows each check up to 5 seconds.
* Provides a 60-second startup period.
* Uses a 5-second interval during startup.
* Requires three consecutive failures before reporting an unhealthy state.

`--start-interval` is supported by modern Docker Engine versions. Check the installed Docker version when using it.

# 🗁 Health Check with HTTP Requests

For an HTTP application, a health check can verify that the local endpoint returns a successful response.

Example using `curl`:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --start-period=20s \
  --retries=3 \
  CMD curl -fsS http://127.0.0.1:3000/health || exit 1

EXPOSE 3000

CMD ["node", "server.js"]
```

The `curl` options mean:

* `-f`: Fail when the HTTP response indicates an error.
* `-s`: Run silently.
* `-S`: Display errors even when silent mode is enabled.

The health endpoint should return a successful HTTP response when the application is operational.

**Important:** The base image must contain `curl`. If it does not, install it or use another available health-check utility.

# 🗁 Health Check with wget

A lightweight alternative is `wget`.

Example:

```dockerfile
FROM nginx:alpine

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --retries=3 \
  CMD wget -q --spider http://127.0.0.1/ || exit 1
```

The `--spider` option checks whether a resource is accessible without downloading its content.

This is useful for basic HTTP availability checks.

# 🗁 Health Check with a Shell Command

Docker can also execute shell commands to verify application availability.

Example:

```dockerfile
FROM alpine

RUN apk add --no-cache curl

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --retries=3 \
  CMD curl -fsS http://127.0.0.1:8080/health || exit 1

CMD ["sh", "-c", "while true; do sleep 3600; done"]
```

The health-check command is executed inside the container.

Shell-based checks are useful when multiple commands or conditional logic are required.

# 🗁 HEALTHCHECK Shell and Exec Forms

Docker supports shell and exec forms for health checks.

**Shell form:**

```dockerfile
HEALTHCHECK CMD curl -fsS http://127.0.0.1:3000/health || exit 1
```

The command runs through the container's default shell.

**Exec form:**

```dockerfile
HEALTHCHECK CMD ["curl", "-f", "http://127.0.0.1:3000/health"]
```

The command is executed directly without an additional shell.

Use exec form when shell features are unnecessary. Use shell form when command chaining, pipes, or shell operators are required.

# 🗁 Configuring Health Checks at Runtime

Health checks can also be configured when creating a container.

Example:

```bash
docker run -d \
  --name web-server \
  --health-cmd="wget -q --spider http://127.0.0.1/ || exit 1" \
  --health-interval=30s \
  --health-timeout=5s \
  --health-start-period=20s \
  --health-retries=3 \
  nginx:alpine
```

The runtime health-check options correspond to the Dockerfile `HEALTHCHECK` options.

Disable a health check inherited from an image:

```bash
docker run -d \
  --name web-server \
  --no-healthcheck \
  nginx
```

# 🗁 Inspecting Container Health

Use `docker inspect` to examine the health status of a container.

Display its health status:

```bash
docker inspect \
  --format '{{.State.Health.Status}}' \
  web-server
```

Possible output:

```text
healthy
```

Display the complete health-check information:

```bash
docker inspect \
  --format '{{json .State.Health}}' \
  web-server
```

Display health-check execution history:

```bash
docker inspect \
  --format '{{range .State.Health.Log}}{{.Start}} ExitCode={{.ExitCode}} Output={{.Output}}{{println}}{{end}}' \
  web-server
```

This information helps identify:

* When health checks were executed.
* Whether individual checks succeeded or failed.
* The exit code returned by each check.
* Diagnostic output from the health-check command.

# 🗁 Filtering Healthy and Unhealthy Containers

Docker supports filtering containers by health status.

Display healthy containers:

```bash
docker ps --filter health=healthy
```

Display unhealthy containers:

```bash
docker ps --filter health=unhealthy
```

Display containers whose health checks are still starting:

```bash
docker ps --filter health=starting
```

Combine health and execution-state filters:

```bash
docker ps \
  --filter status=running \
  --filter health=unhealthy
```

These filters are useful for operational scripts and troubleshooting workflows.

# 🗁 Health Checks and Restart Policies

A Docker health check does not automatically restart a container when it becomes unhealthy.

These are separate mechanisms:

* Health checks report application health.
* Restart policies respond to container process termination.

For example:

```bash
docker run -d \
  --name web-server \
  --restart unless-stopped \
  --health-cmd="wget -q --spider http://127.0.0.1/ || exit 1" \
  --health-interval=30s \
  --health-retries=3 \
  nginx:alpine
```

If the health check fails repeatedly, Docker marks the container unhealthy. The restart policy does not restart it solely because of that unhealthy status.

Automated recovery based on health status requires additional orchestration or monitoring logic.

# 🗁 Health Checks with Docker Compose

Docker Compose supports health checks through the `healthcheck` service property.

Example:

**`compose.yaml`**

```yaml
services:
  app:
    image: nginx:alpine
    container_name: web-server
    ports:
      - "8080:80"
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1/"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
      start_interval: 5s
```

The `test` property defines the health-check command.

Docker Compose supports three common test forms:

**Exec form:**

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://127.0.0.1:3000/health"]
```

**Shell form:**

```yaml
healthcheck:
  test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:3000/health || exit 1"]
```

**Disable inherited health check:**

```yaml
healthcheck:
  disable: true
```

Start the services:

```bash
docker compose up -d
```

Check their status:

```bash
docker compose ps
```

Inspect a specific container:

```bash
docker inspect web-server \
  --format '{{.State.Health.Status}}'
```

# 🗁 Health Checks and Service Dependencies

Docker Compose can use health status to control service startup dependencies.

For example, an application may need a database to become healthy before the application starts.

```yaml
services:
  database:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: example
      POSTGRES_DB: application
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U app -d application
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s

  app:
    image: my-application
    depends_on:
      database:
        condition: service_healthy
```

The dependency condition:

```yaml
condition: service_healthy
```

tells Docker Compose to wait for the database health check to succeed before starting the dependent application service.

This controls startup ordering. It does not guarantee that the database will remain healthy throughout the application's lifetime.

Applications should still implement connection retries and handle temporary dependency failures.

# 🗁 Startup Period and Failure Threshold

The startup period is useful for applications that need additional time to initialize.

Consider:

```dockerfile
HEALTHCHECK \
  --interval=10s \
  --timeout=3s \
  --start-period=60s \
  --retries=3 \
  CMD curl -fsS http://127.0.0.1:3000/health || exit 1
```

During the startup period, failures do not count toward the retry threshold until a health check succeeds. Once a check succeeds, subsequent failures count normally.

If the application needs more time to initialize, increase the startup period or use a startup-aware health endpoint.

# 🗁 Designing Effective Health Endpoints

A well-designed health endpoint should report whether the application can perform its intended work.

Common endpoint patterns include:

| Endpoint | Purpose |
|---|---|
| `/health` | General application health |
| `/health/live` | Whether the process is alive |
| `/health/ready` | Whether the application can accept traffic |
| `/health/startup` | Whether application initialization has completed |

For example, a Node.js application can expose health and readiness endpoints.

```javascript
const http = require("node:http");

let databaseConnected = true;

const server = http.createServer((req, res) => {
  if (req.url === "/health/live") {
    res.writeHead(200);
    return res.end("alive");
  }

  if (req.url === "/health/ready") {
    if (!databaseConnected) {
      res.writeHead(503);
      return res.end("not ready");
    }

    res.writeHead(200);
    return res.end("ready");
  }

  res.writeHead(404);
  res.end("not found");
});

server.listen(3000, "0.0.0.0");
```

In a production application, `databaseConnected` should reflect actual dependency state rather than a hardcoded value.

Health endpoints should:

* Respond quickly.
* Avoid expensive operations.
* Return meaningful HTTP status codes.
* Avoid exposing credentials or sensitive internal information.
* Distinguish process liveness from application readiness.
* Check only dependencies that are relevant to the endpoint's purpose.

# 🗁 Troubleshooting Unhealthy Containers

When a container becomes unhealthy, investigate the health-check command and its output.

**Check the container status:**

```bash
docker ps -a
```

**Inspect health status:**

```bash
docker inspect \
  --format '{{.State.Health.Status}}' \
  web-server
```

**Review health-check history:**

```bash
docker inspect \
  --format '{{json .State.Health.Log}}' \
  web-server
```

**Check application logs:**

```bash
docker logs web-server
```

**Check whether the health-check executable exists:**

```bash
docker exec web-server which curl
```

**Test the health endpoint manually:**

```bash
docker exec web-server \
  wget -q --spider http://127.0.0.1/ 
```

Common causes of unhealthy containers include:

* Health-check command is missing from the image.
* Incorrect health endpoint or port.
* Application has not completed initialization.
* Application process is running but not responding.
* Required dependencies are unavailable.
* Health-check timeout is too short.
* Application returns an unexpected HTTP status code.
* Health-check command uses an unavailable shell or utility.

# 🗁 Practical Example: Health-Checked Node.js Container

Create an application:

**`server.js`**

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, {
      "Content-Type": "application/json",
    });

    return res.end(JSON.stringify({
      status: "healthy",
    }));
  }

  res.writeHead(200, {
    "Content-Type": "text/plain",
  });

  res.end("Application is running");
});

server.listen(3000, "0.0.0.0", () => {
  console.log("Server listening on port 3000");
});
```

Create a Dockerfile:

**`Dockerfile`**

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY server.js .

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --start-period=10s \
  --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

EXPOSE 3000

CMD ["node", "server.js"]
```

Build the image:

```bash
docker build -t node-health-app .
```

Run the container:

```bash
docker run -d \
  --name node-health-app \
  --publish 3000:3000 \
  node-health-app
```

Check its status:

```bash
docker ps
```

Inspect its health:

```bash
docker inspect \
  --format '{{.State.Health.Status}}' \
  node-health-app
```

Test the health endpoint from the host:

```bash
curl http://localhost:3000/health
```

Expected response:

```json
{
  "status": "healthy"
}
```

View health-check history:

```bash
docker inspect \
  --format '{{json .State.Health.Log}}' \
  node-health-app
```

Remove the container:

```bash
docker stop node-health-app
docker rm node-health-app
```

# 🗁 Best Practices

* Define health checks for long-running application containers.
* Use lightweight health-check commands.
* Ensure required utilities are installed in the image.
* Set reasonable intervals, timeouts, and retry thresholds.
* Configure a suitable startup period for applications with slow initialization.
* Separate liveness and readiness checks when the application architecture requires it.
* Avoid expensive database queries or external API calls in frequent health checks.
* Use health status to improve monitoring and service dependency management.
* Remember that an unhealthy container is not automatically restarted by Docker.
* Investigate health-check history before changing application configuration.
* Avoid exposing sensitive application information through health endpoints.

# 🗁 Key Takeaways

* Docker health checks monitor application health inside containers.
* `HEALTHCHECK` defines a health-check command in a Dockerfile.
* Health checks return success or failure through process exit codes.
* Docker tracks `starting`, `healthy`, and `unhealthy` health states.
* `--interval`, `--timeout`, `--start-period`, `--start-interval`, and `--retries` control health-check behavior.
* Runtime health checks can be configured with `docker run`.
* Docker Compose supports health checks through the `healthcheck` property.
* Compose can wait for dependencies using `condition: service_healthy`.
* Health checks do not automatically restart unhealthy containers.
* Proper health endpoints improve observability and application reliability.
