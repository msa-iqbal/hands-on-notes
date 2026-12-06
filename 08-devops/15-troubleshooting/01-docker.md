# Docker Troubleshooting

Docker troubleshooting is the process of diagnosing and resolving problems involving Docker Engine, images, containers, networks, volumes, and containerized applications.

Docker failures can originate from the host operating system, Docker daemon, container configuration, application code, resource constraints, storage, or network connectivity.

Effective troubleshooting requires identifying which layer is failing and collecting evidence before applying corrective actions.

# 🗁 Docker Architecture Review

Docker troubleshooting becomes easier when the relationship between Docker components is understood.

The main components include:

* Docker CLI: Sends commands to the Docker daemon.
* Docker daemon: Manages Docker objects and operations.
* Docker images: Provide application and runtime filesystems.
* Containers: Run isolated application processes.
* Networks: Provide communication between containers and external systems.
* Volumes: Provide persistent storage.

```mermaid
flowchart TD
    A[Docker CLI] --> B[Docker API]
    B --> C[Docker Daemon]
    C --> D[Images]
    C --> E[Containers]
    C --> F[Networks]
    C --> G[Volumes]
    E --> H[Application Process]
    H --> I[Application Logs]
```

A failure in one component can affect other Docker operations.

# 🗁 Docker Troubleshooting Workflow

Follow a structured process:

```mermaid
flowchart TD
    A[Docker Problem Detected] --> B[Check Docker Service]
    B --> C[Check Container Status]
    C --> D[Inspect Logs and Configuration]
    D --> E[Check Resources and Networking]
    E --> F{Root Cause Identified?}
    F -->|No| G[Collect More Evidence]
    G --> D
    F -->|Yes| H[Apply Correction]
    H --> I[Restart or Recreate if Required]
    I --> J[Verify Application]
    J --> K[Document Resolution]
```

# 🗁 Checking Docker Installation

Start by verifying that Docker is installed and available.

Check the Docker version:

```bash
docker --version
```

Display client and server information:

```bash
docker version
```

Display detailed Docker environment information:

```bash
docker info
```

Check the Docker CLI help:

```bash
docker --help
```

If the Docker client is available but the server information cannot be retrieved, the Docker daemon may be stopped or inaccessible.

# 🗁 Docker Daemon Not Running

**Symptoms**

Commands such as `docker ps` fail with errors similar to:

```text
Cannot connect to the Docker daemon
```

**Possible Causes**

* Docker service is stopped.
* Docker Engine failed during startup.
* Docker socket permissions are incorrect.
* Docker daemon configuration is invalid.
* Storage or filesystem problems prevent startup.

**Check Docker Service**

On systems using systemd:

```bash
sudo systemctl status docker
```

Start Docker:

```bash
sudo systemctl start docker
```

Enable Docker at system startup:

```bash
sudo systemctl enable docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Inspect Docker service logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Follow logs continuously:

```bash
sudo journalctl -u docker -f
```

If Docker fails to start, inspect the service logs and configuration instead of repeatedly restarting it.

# 🗁 Docker Permission Denied

**Symptoms**

A non-root user receives an error such as:

```text
permission denied while trying to connect to the Docker daemon socket
```

**Cause**

The user may not have permission to access the Docker Unix socket.

Check socket permissions:

```bash
ls -l /var/run/docker.sock
```

Check current groups:

```bash
groups
```

On a system where Docker group access is permitted, add the user:

```bash
sudo usermod -aG docker "$USER"
```

Apply the new group membership by logging out and logging back in, or use:

```bash
newgrp docker
```

Verify:

```bash
docker ps
```

Access to the Docker daemon is highly privileged and can effectively grant root-level control over the host. Only grant it to trusted users.

# 🗁 Docker Command Not Found

**Symptoms**

The terminal reports:

```text
docker: command not found
```

**Possible Causes**

* Docker CLI is not installed.
* Docker executable is missing from `PATH`.
* Docker installation is incomplete.
* The terminal environment does not include the expected executable.

Check executable availability:

```bash
command -v docker
```

Inspect the PATH:

```bash
echo "$PATH"
```

On Debian-based systems, inspect installed Docker packages:

```bash
dpkg -l | grep -i docker
```

Install Docker Engine and its CLI using the official instructions for the operating system.

# 🗁 Container Exits Immediately

**Symptoms**

A container starts and exits shortly afterward.

Inspect running containers:

```bash
docker ps
```

Inspect all containers:

```bash
docker ps -a
```

Check the exit code:

```bash
docker inspect \
  --format='{{.State.ExitCode}}' \
  container-name
```

Inspect the container state:

```bash
docker inspect \
  --format='{{json .State}}' \
  container-name
```

Read container logs:

```bash
docker logs container-name
```

Follow logs:

```bash
docker logs -f container-name
```

**Possible Causes**

* Application startup failure.
* Invalid command or entrypoint.
* Missing environment variables.
* Missing configuration files.
* Application dependency unavailable.
* Incorrect file permissions.
* Process exits normally after completing its task.

A container remains running only while its primary process remains active. A container that runs a short-lived command may exit successfully without any failure.

# 🗁 Container Restarting Continuously

**Symptoms**

Docker shows a container with a status such as:

```text
Restarting (1) 5 seconds ago
```

Inspect restart policy:

```bash
docker inspect \
  --format='{{.HostConfig.RestartPolicy.Name}}' \
  container-name
```

Check logs:

```bash
docker logs --tail 100 container-name
```

Inspect restart count:

```bash
docker inspect \
  --format='{{.RestartCount}}' \
  container-name
```

Inspect the container state:

```bash
docker inspect container-name
```

**Possible Causes**

* Application crashes during startup.
* Invalid environment configuration.
* Missing dependencies.
* Database connection failure.
* Insufficient resources.
* Incorrect health-related orchestration behavior.

Fix the underlying problem before changing the restart policy. A restart policy does not correct application failures.

# 🗁 Container Cannot Be Found

**Symptoms**

Docker reports:

```text
No such container
```

List all containers:

```bash
docker ps -a
```

Find containers by name:

```bash
docker ps -a --filter "name=my-app"
```

Inspect container names and IDs:

```bash
docker ps -a --format \
  "table {{.ID}}\t{{.Names}}\t{{.Status}}"
```

Remember that `docker ps` displays running containers only. A stopped container may still exist and can be inspected using `docker ps -a`.

# 🗁 Image Not Found

**Symptoms**

Docker reports an error similar to:

```text
Unable to find image locally
```

List local images:

```bash
docker images
```

Pull the image:

```bash
docker pull nginx:alpine
```

Inspect an image:

```bash
docker image inspect nginx:alpine
```

**Possible Causes**

* Image name is incorrect.
* Tag does not exist.
* Image has not been pulled.
* Registry authentication failed.
* Registry is unavailable.
* Network connectivity is interrupted.

Verify the repository and tag before attempting another pull.

# 🗁 Docker Image Build Failure

**Symptoms**

A Docker build fails during one of its instructions.

Build with detailed output:

```bash
docker build --progress=plain -t my-app .
```

Disable the build cache:

```bash
docker build --no-cache -t my-app .
```

Inspect available images:

```bash
docker images
```

**Common Causes**

* Missing Dockerfile.
* Incorrect build context.
* Invalid Dockerfile instructions.
* Missing files.
* Dependency installation failures.
* Network errors during package installation.
* Incorrect file permissions.
* Unsupported base image.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["npm", "start"]
```

Build from the directory containing the Dockerfile:

```bash
docker build -t my-app .
```

The final `.` represents the build context.

# 🗁 Docker Build Context Problems

**Symptoms**

Docker cannot find a file referenced by `COPY` or `ADD`.

Example error:

```text
COPY failed: file not found in build context
```

**Possible Causes**

* The file is outside the build context.
* Incorrect relative path.
* Incorrect filename capitalization.
* File excluded by `.dockerignore`.
* Build command executed from the wrong directory.

Check the current directory:

```bash
pwd
```

List files:

```bash
ls -la
```

Inspect `.dockerignore`:

```bash
cat .dockerignore
```

Example `.dockerignore`:

```text
node_modules
.git
.env
coverage
dist
```

Remember that files outside the build context cannot be copied into an image using ordinary Dockerfile `COPY` instructions.

# 🗁 Docker Container Port Mapping Problems

**Symptoms**

The container is running, but the application cannot be accessed from the host.

Inspect published ports:

```bash
docker ps
```

Inspect port bindings:

```bash
docker port container-name
```

Inspect container network configuration:

```bash
docker inspect container-name
```

Start a container with port mapping:

```bash
docker run -d \
  --name web \
  -p 8080:80 \
  nginx:alpine
```

Test from the host:

```bash
curl -I http://localhost:8080
```

**Common Causes**

* Port mapping is missing.
* Host port is already in use.
* Application listens on the wrong container port.
* Application binds only to `127.0.0.1` inside the container.
* Firewall blocks the host port.
* The container is not running.

For services intended to accept connections from outside the container, the application generally needs to bind to `0.0.0.0` inside the container.

# 🗁 Docker Container Network Problems

**Symptoms**

Containers cannot communicate with each other.

List Docker networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect bridge
```

Inspect container network configuration:

```bash
docker inspect \
  --format='{{json .NetworkSettings.Networks}}' \
  container-name
```

Create a custom bridge network:

```bash
docker network create app-network
```

Run containers on the same network:

```bash
docker run -d \
  --name api \
  --network app-network \
  my-api:latest
```

```bash
docker run -d \
  --name web \
  --network app-network \
  nginx:alpine
```

Containers connected to the same user-defined bridge network can generally resolve each other using container names.

Test connectivity from an appropriate diagnostic container:

```bash
docker run --rm \
  --network app-network \
  busybox \
  nslookup api
```

**Common Causes**

* Containers use different networks.
* Incorrect service hostname.
* DNS resolution failure.
* Application listens on an incorrect interface.
* Firewall or host network restrictions.
* Network isolation rules.

# 🗁 Docker DNS Resolution Problems

**Symptoms**

Containers cannot resolve hostnames or service names.

Test DNS from a container:

```bash
docker exec container-name \
  cat /etc/resolv.conf
```

Use a diagnostic container:

```bash
docker run --rm \
  --network app-network \
  busybox \
  nslookup api
```

Check the Docker network:

```bash
docker network inspect app-network
```

**Possible Causes**

* Containers are not connected to the same user-defined network.
* Incorrect hostname.
* DNS server is unavailable.
* Host DNS configuration is incorrect.
* Custom DNS settings are invalid.

Use service names or container names instead of hardcoding dynamic container IP addresses.

# 🗁 Docker Volume Problems

**Symptoms**

Application data disappears, cannot be written, or is not visible inside the container.

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect app-data
```

Inspect container mounts:

```bash
docker inspect \
  --format='{{json .Mounts}}' \
  container-name
```

Create a named volume:

```bash
docker volume create app-data
```

Mount it:

```bash
docker run -d \
  --name app \
  -v app-data:/var/lib/app \
  my-app:latest
```

**Common Causes**

* Incorrect mount destination.
* Host directory permissions.
* Volume not attached.
* Incorrect filesystem ownership.
* Application writes to a different directory.
* Volume accidentally removed.

Do not remove volumes during troubleshooting unless their data is confirmed to be unnecessary or safely backed up.

# 🗁 Docker Storage Exhaustion

**Symptoms**

Docker cannot create containers or images because storage is exhausted.

Check filesystem usage:

```bash
df -h
```

Check Docker disk usage:

```bash
docker system df
```

Show detailed disk usage:

```bash
docker system df -v
```

List containers:

```bash
docker ps -a
```

List images:

```bash
docker images
```

Inspect volumes:

```bash
docker volume ls
```

**Possible Causes**

* Unused images.
* Stopped containers.
* Large build cache.
* Excessive container logs.
* Unused volumes.
* Host filesystem exhaustion.

Review storage usage before removing Docker objects.

Remove unused build cache:

```bash
docker builder prune
```

Remove unused images:

```bash
docker image prune
```

Remove stopped containers:

```bash
docker container prune
```

These commands can delete reusable data. Avoid broad cleanup commands until the affected resources and their retention requirements are understood.

# 🗁 Docker Container Out of Memory

**Symptoms**

A container unexpectedly stops, becomes unresponsive, or reports an out-of-memory event.

Check container resource usage:

```bash
docker stats
```

Inspect container state:

```bash
docker inspect \
  --format='{{json .State}}' \
  container-name
```

Inspect the OOM-killed status:

```bash
docker inspect \
  --format='{{.State.OOMKilled}}' \
  container-name
```

Check host memory:

```bash
free -h
```

Check kernel logs for OOM activity:

```bash
sudo journalctl -k --since "30 minutes ago"
```

**Possible Causes**

* Application memory leak.
* Insufficient memory limit.
* Unexpected workload growth.
* Excessive concurrency.
* Memory-intensive processing.
* Host memory exhaustion.

Configure a container memory limit:

```bash
docker run -d \
  --name app \
  --memory=512m \
  my-app:latest
```

Set a memory limit appropriate to the application's workload and monitor its actual usage.

# 🗁 Docker CPU Problems

**Symptoms**

Applications become slow or unresponsive under load.

Check container resource usage:

```bash
docker stats
```

Inspect host CPU usage:

```bash
top
```

Inspect running processes:

```bash
ps aux
```

Run a container with a CPU quota:

```bash
docker run -d \
  --name app \
  --cpus="1.5" \
  my-app:latest
```

**Possible Causes**

* CPU-intensive application tasks.
* Excessive background processing.
* Infinite loops.
* High request volume.
* Insufficient CPU allocation.
* Host CPU contention.

Use application profiling and monitoring to identify the process or operation responsible for excessive CPU consumption.

# 🗁 Docker Health Check Problems

**Symptoms**

A container is running but its health status is `unhealthy`.

Inspect health status:

```bash
docker inspect \
  --format='{{json .State.Health}}' \
  container-name
```

Inspect recent health-check output:

```bash
docker inspect container-name
```

Example Dockerfile health check:

```dockerfile
FROM nginx:alpine

HEALTHCHECK \
  --interval=30s \
  --timeout=5s \
  --retries=3 \
  CMD wget -q --spider http://127.0.0.1/ || exit 1
```

**Possible Causes**

* Application is not ready.
* Health endpoint is incorrect.
* Health-check command is missing.
* Required diagnostic utility is unavailable.
* Health-check timeout is too short.
* Application is overloaded.

A Docker health check reports application health but does not automatically restart an unhealthy container. Restart policies primarily respond to container process termination.

# 🗁 Docker Environment Variable Problems

**Symptoms**

The application fails because configuration values are missing or incorrect.

Inspect container environment variables:

```bash
docker inspect \
  --format='{{json .Config.Env}}' \
  container-name
```

Run a container with environment variables:

```bash
docker run -d \
  --name app \
  -e NODE_ENV=production \
  -e PORT=3000 \
  my-app:latest
```

Use an environment file:

```bash
docker run -d \
  --name app \
  --env-file .env \
  my-app:latest
```

**Common Causes**

* Variable name mismatch.
* Missing environment file.
* Incorrect variable value.
* Variables defined only on the host.
* Configuration not loaded by the application.
* Incorrect environment-specific settings.

Avoid printing secrets into logs or exposing them through diagnostic reports.

# 🗁 Docker Container Command and Entrypoint Problems

**Symptoms**

A container fails immediately with an executable or command error.

Inspect image configuration:

```bash
docker image inspect \
  --format='{{json .Config.Entrypoint}} {{json .Config.Cmd}}' \
  my-app:latest
```

Inspect container command configuration:

```bash
docker inspect \
  --format='{{json .Config.Entrypoint}} {{json .Config.Cmd}}' \
  container-name
```

Run a container with an alternate command for diagnosis:

```bash
docker run --rm -it \
  --entrypoint sh \
  my-app:latest
```

**Common Causes**

* Executable does not exist.
* Incorrect executable path.
* File is not executable.
* Script has invalid line endings.
* Shell is unavailable in a minimal image.
* Incorrect command arguments.

Distroless and other minimal images may not include a shell. In those cases, use an appropriate diagnostic image or inspect the image and process configuration through other tools.

# 🗁 Docker Registry Authentication Problems

**Symptoms**

Docker reports errors such as:

```text
unauthorized: authentication required
```

Authenticate with the registry:

```bash
docker login
```

Log in to a specific registry:

```bash
docker login registry.example.com
```

Inspect available authentication configuration:

```bash
docker info
```

Pull the image:

```bash
docker pull registry.example.com/team/app:1.0
```

**Possible Causes**

* Incorrect credentials.
* Expired access token.
* Missing repository permissions.
* Incorrect registry hostname.
* Missing image pull permissions.
* Registry access restrictions.

Use credential helpers or an appropriate secret manager instead of storing registry passwords directly in scripts.

# 🗁 Dockerfile Permission Problems

**Symptoms**

An application cannot read or write files inside its container.

Inspect container user:

```bash
docker exec container-name id
```

Inspect file permissions:

```bash
docker exec container-name \
  ls -la /app
```

Set ownership in a Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY --chown=node:node . .

USER node

CMD ["node", "server.js"]
```

**Possible Causes**

* Incorrect file ownership.
* Missing executable permission.
* Host bind-mount permissions.
* Application runs under an unexpected user.
* Read-only filesystem configuration.

Use a dedicated non-root application user and grant only the filesystem permissions required by the application.

# 🗁 Docker Logging Problems

**Symptoms**

Container logs are missing, incomplete, or difficult to inspect.

Inspect logs:

```bash
docker logs container-name
```

Show recent logs:

```bash
docker logs --tail 100 container-name
```

Follow logs:

```bash
docker logs -f container-name
```

Include timestamps:

```bash
docker logs -t container-name
```

Inspect the logging configuration:

```bash
docker inspect \
  --format='{{json .HostConfig.LogConfig}}' \
  container-name
```

**Possible Causes**

* Application writes logs only to files.
* Incorrect logging driver.
* Container process exits before expected output.
* Log rotation removes older records.
* Logging service is unavailable.
* Application logging level suppresses messages.

Containerized applications commonly write operational logs to standard output and standard error so that Docker can collect them.

# 🗁 Docker API and Socket Problems

**Symptoms**

Docker CLI commands cannot communicate with the daemon even though Docker is installed.

Check the Docker context:

```bash
docker context ls
```

Inspect the active context:

```bash
docker context show
```

Inspect Docker endpoint configuration:

```bash
docker context inspect
```

Check socket availability:

```bash
ls -l /var/run/docker.sock
```

**Possible Causes**

* Incorrect Docker context.
* Remote Docker endpoint unavailable.
* Docker socket permission problems.
* Docker daemon stopped.
* Incorrect `DOCKER_HOST` environment variable.

Inspect the environment variable:

```bash
echo "$DOCKER_HOST"
```

If an incorrect override is configured, remove it from the current shell:

```bash
unset DOCKER_HOST
```

Then verify the active Docker context and retry the command.

# 🗁 Docker Compose Troubleshooting

Docker Compose introduces additional configuration and service dependencies.

Check Compose version:

```bash
docker compose version
```

Validate the Compose configuration:

```bash
docker compose config
```

List services:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Follow service logs:

```bash
docker compose logs -f api
```

Inspect service processes:

```bash
docker compose top
```

Restart a service:

```bash
docker compose restart api
```

Recreate services after configuration changes:

```bash
docker compose up -d
```

**Common Problems**

* Invalid Compose YAML.
* Missing environment variables.
* Incorrect service names.
* Port conflicts.
* Database readiness problems.
* Missing volumes.
* Incorrect network configuration.
* Dependency startup failures.

Remember that `depends_on` controls service startup ordering but does not automatically guarantee that a dependency is ready to accept requests. Use health checks and appropriate readiness handling.

# 🗁 Docker Compose Dependency Failure

Consider an application that depends on PostgreSQL.

Example:

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: example
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 10s
      timeout: 5s
      retries: 5

  api:
    build: .
    depends_on:
      db:
        condition: service_healthy
    environment:
      DATABASE_HOST: db
      DATABASE_PORT: 5432
```

Inspect the database service:

```bash
docker compose logs db
```

Inspect the application service:

```bash
docker compose logs api
```

Check database readiness:

```bash
docker compose exec db \
  pg_isready -U app -d app
```

The application should also implement connection retry logic because dependencies can become unavailable after startup.

# 🗁 Docker Cleanup Problems

Unnecessary Docker resources can consume significant storage.

Inspect disk usage:

```bash
docker system df
```

List stopped containers:

```bash
docker ps -a
```

List dangling images:

```bash
docker images --filter dangling=true
```

Remove a specific stopped container:

```bash
docker rm container-name
```

Remove a specific unused image:

```bash
docker rmi image-name:tag
```

Remove unused build cache:

```bash
docker builder prune
```

Before cleanup, verify whether resources are needed for recovery, rollback, or investigation.

Avoid removing named volumes unless their data is no longer required and an appropriate backup exists.

# 🗁 Docker Troubleshooting Command Reference

| Command | Purpose |
|---|---|
| `docker version` | Check Docker client and server |
| `docker info` | Inspect Docker Engine information |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker logs` | Inspect container logs |
| `docker inspect` | Examine object configuration |
| `docker stats` | Monitor container resources |
| `docker events` | Observe Docker events |
| `docker images` | List images |
| `docker network ls` | List networks |
| `docker volume ls` | List volumes |
| `docker system df` | Inspect Docker disk usage |
| `docker compose config` | Validate Compose configuration |
| `docker compose logs` | Inspect Compose service logs |

# 🗁 Practical Docker Troubleshooting Scenario

**Scenario: A Web Application Is Not Accessible**

Suppose a Dockerized web application should be available at:

```text
http://localhost:8080
```

However, the browser reports that the connection was refused.

**Step 1: Check Container Status**

```bash
docker ps -a
```

Confirm that the container is running.

**Step 2: Inspect Logs**

```bash
docker logs web-app
```

Look for startup errors and application exceptions.

**Step 3: Inspect Port Mapping**

```bash
docker port web-app
```

Verify that host port `8080` maps to the correct container port.

**Step 4: Check Listening Ports**

```bash
docker exec web-app ss -tulpn
```

Confirm that the application listens on the expected port and interface.

If `ss` is unavailable in the image, use another suitable diagnostic method.

**Step 5: Test the Application Inside the Container**

```bash
docker exec web-app \
  wget -qO- http://127.0.0.1:3000
```

Replace `3000` with the actual application port.

**Step 6: Test from the Host**

```bash
curl -v http://localhost:8080
```

**Step 7: Correct the Configuration**

If the application listens on port `3000`, configure the mapping accordingly:

```bash
docker run -d \
  --name web-app \
  -p 8080:3000 \
  my-app:latest
```

**Step 8: Verify**

```bash
curl -I http://localhost:8080
```

Confirm that the application responds successfully and monitor its logs.

# 🗁 Docker Troubleshooting Best Practices

* Check Docker Engine health before investigating individual containers.
* Use `docker ps -a` to include stopped containers.
* Inspect container logs before restarting or recreating containers.
* Use `docker inspect` to examine detailed configuration and state.
* Monitor CPU, memory, and disk utilization.
* Verify container ports and network membership.
* Check volume mounts and filesystem permissions.
* Validate Dockerfiles and Compose configurations.
* Avoid deleting volumes during routine troubleshooting.
* Preserve useful logs and events before cleanup.
* Use diagnostic containers when application images lack troubleshooting tools.
* Avoid exposing Docker daemon access to untrusted users.
* Automate health checks and operational monitoring.
* Document recurring failures and their root causes.

# 🗁 Practical Docker Troubleshooting Checklist

* [ ] Docker CLI is installed and accessible.
* [ ] Docker daemon is running.
* [ ] Docker socket permissions are correct.
* [ ] Container status is healthy.
* [ ] Container logs have been reviewed.
* [ ] Image and tag are correct.
* [ ] Dockerfile and build context are valid.
* [ ] Environment variables are configured.
* [ ] Container ports are mapped correctly.
* [ ] Network connectivity and DNS resolution work.
* [ ] Volume mounts and permissions are correct.
* [ ] CPU and memory usage are acceptable.
* [ ] Host and Docker storage have sufficient capacity.
* [ ] Health checks are functioning.
* [ ] Application functionality has been verified.

# 🗁 Key Takeaways

* Docker troubleshooting involves diagnosing the Engine, images, containers, networks, volumes, and applications.
* Start with Docker service status and container state.
* Container logs and inspection data are essential diagnostic sources.
* Containers can exit normally when their primary process completes.
* Restart loops usually indicate an underlying application or configuration problem.
* Port mapping and network configuration are common connectivity failure points.
* Volume permissions and storage exhaustion can affect application behavior.
* CPU and memory constraints can cause performance problems and container termination.
* Docker Compose introduces additional service dependency and configuration concerns.
* Preserve evidence before restarting, deleting, or recreating resources.
* Verify application functionality after applying corrective actions.
