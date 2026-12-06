# Docker Container Not Starting

A Docker container may fail to start when its image, startup command, environment variables, dependencies, filesystem permissions, resource limits, or runtime configuration are incorrect.

A container can also start successfully and then exit immediately because its main process terminates.

Common symptoms include:

* Container exits immediately after starting.
* Container remains in the `Created` state.
* Container repeatedly restarts.
* Container enters a restart loop.
* Docker reports an invalid entrypoint or command.
* Container exits with a non-zero exit code.
* Application crashes during initialization.
* Required environment variables are missing.
* A required file or executable cannot be found.
* Container startup fails because of insufficient resources.

The first step is to determine whether Docker cannot create the container, cannot start its process, or starts the process successfully but the application terminates.

# 🗁 Understand the Container Lifecycle

A Docker container passes through several lifecycle states.

| State | Description |
|---|---|
| `created` | Container has been created but not started |
| `running` | Main container process is running |
| `paused` | Container processes are suspended |
| `restarting` | Docker is attempting to restart the container |
| `exited` | Main container process has terminated |
| `dead` | Container is in an unrecoverable runtime state |

Typical lifecycle:

```mermaid
flowchart TD
    A["Image Available"] --> B["Create Container"]
    B --> C["Created"]
    C --> D["Start Container"]
    D --> E["Running"]
    E --> F{"Main Process"}
    F -->|Continues| E
    F -->|Terminates| G["Exited"]
    G --> H{"Restart Policy"}
    H -->|Restart Required| I["Restarting"]
    I --> D
    H -->|No Restart| J["Stopped"]
```

Understanding the current state helps narrow down the problem.

# 🗁 Inspect the Container State

List running containers:

```bash
docker ps
```

List all containers, including stopped containers:

```bash
docker ps -a
```

Display container status:

```bash
docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Image}}"
```

Inspect a specific container:

```bash
docker inspect <container-name>
```

Display only its state:

```bash
docker inspect --format '{{.State.Status}}' <container-name>
```

Display the exit code:

```bash
docker inspect --format '{{.State.ExitCode}}' <container-name>
```

Display the error field:

```bash
docker inspect --format '{{.State.Error}}' <container-name>
```

Display the container's startup and termination timestamps:

```bash
docker inspect --format 'Started={{.State.StartedAt}} Finished={{.State.FinishedAt}}' <container-name>
```

These commands help determine whether the container was created, started, or terminated.

# 🗁 Inspect Container Logs

Application logs are often the fastest way to identify startup failures.

Display container logs:

```bash
docker logs <container-name>
```

Display the latest 100 lines:

```bash
docker logs --tail 100 <container-name>
```

Follow logs continuously:

```bash
docker logs -f <container-name>
```

Display timestamps:

```bash
docker logs -t <container-name>
```

Display logs from the last 10 minutes:

```bash
docker logs --since 10m <container-name>
```

Combine useful options:

```bash
docker logs --tail 100 --timestamps <container-name>
```

Typical application errors include:

```text
Error: Database connection refused
```

```text
Error: Missing required environment variable
```

```text
/bin/sh: 1: node: not found
```

```text
Permission denied
```

```text
Error: Cannot find module
```

Use the actual application error to identify the required correction rather than repeatedly restarting the container.

Some containers produce no logs because their logging driver is configured differently or the failure occurs before the application writes output.

# 🗁 Check the Container Exit Code

Inspect the exit code:

```bash
docker inspect --format '{{.State.ExitCode}}' <container-name>
```

Common exit codes:

| Exit code | Possible meaning |
|---|---|
| `0` | Main process completed successfully |
| `1` | General application error |
| `2` | Incorrect command usage or invalid arguments |
| `126` | Command exists but cannot be executed |
| `127` | Command not found |
| `128` | Invalid exit argument or termination condition |
| `137` | Process terminated by SIGKILL |
| `139` | Segmentation fault |
| `143` | Process terminated by SIGTERM |

Exit codes are diagnostic clues, not definitive root-cause explanations.

For example, exit code `137` can occur because of an out-of-memory termination, but it can also result from an external SIGKILL.

Check the container state and host logs before concluding that memory exhaustion is responsible.

# 🗁 Check Whether the Docker Image Exists

A container cannot start if its required image is unavailable.

List local images:

```bash
docker images
```

Inspect a specific image:

```bash
docker image inspect <image-name>
```

Check the image ID:

```bash
docker image inspect --format '{{.Id}}' <image-name>
```

If the image is missing, pull it:

```bash
docker pull <image-name>:<tag>
```

For example:

```bash
docker pull nginx:stable
```

Verify that the container references the intended image and tag.

An incorrect image name or tag may cause Docker to fail before the container starts.

# 🗁 Check the Container Startup Command

Docker containers execute a main process defined by the image's `ENTRYPOINT` and `CMD` instructions or by runtime overrides.

Inspect the configured entrypoint:

```bash
docker inspect --format '{{json .Config.Entrypoint}}' <container-name>
```

Inspect the configured command:

```bash
docker inspect --format '{{json .Config.Cmd}}' <container-name>
```

Inspect the image configuration:

```bash
docker image inspect <image-name>
```

Common problems include:

* Incorrect executable path.
* Missing startup script.
* Invalid command arguments.
* Missing executable permissions.
* Incorrect shell invocation.
* A command that finishes immediately.
* An overridden entrypoint that prevents normal initialization.

For example, a Node.js application may use:

```dockerfile
CMD ["node", "server.js"]
```

If `server.js` does not exist in the container's working directory, the application exits.

Check the Dockerfile, build context, working directory, and copied application files.

# 🗁 Fix a Missing Executable

A container may report:

```text
exec: "node": executable file not found in $PATH
```

or:

```text
exec /app/start.sh: no such file or directory
```

Possible causes:

* The executable was not installed.
* The executable is outside the container's `PATH`.
* The startup script was not copied into the image.
* The script has an incorrect interpreter path.
* The executable permission is missing.
* The file uses incompatible line endings.
* The image was built from an unexpected base image.

Inspect the image:

```bash
docker run --rm --entrypoint sh <image-name> -c 'ls -la /app'
```

Check executable availability:

```bash
docker run --rm --entrypoint sh <image-name> -c 'command -v node'
```

If the image does not contain a shell, use an available diagnostic utility or inspect its filesystem through an appropriate debugging image.

Example Dockerfile correction:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

Rebuild the image after correcting the Dockerfile:

```bash
docker build -t my-app:latest .
```

# 🗁 Fix Startup Script Permission Problems

A startup script may exist but cannot be executed.

Example error:

```text
exec /app/start.sh: permission denied
```

Inspect its permissions in the build context:

```bash
ls -l start.sh
```

Make it executable:

```bash
chmod +x start.sh
```

Or set the permission during image construction:

```dockerfile
COPY start.sh /app/start.sh

RUN chmod +x /app/start.sh

CMD ["/app/start.sh"]
```

Ensure the script has a valid interpreter declaration:

```bash
#!/bin/sh
```

If the script was created on Windows, convert CRLF line endings to LF.

For example:

```bash
sed -i 's/\r$//' start.sh
```

Then rebuild the image.

# 🗁 Fix Incorrect Working Directory

A container may start with an unexpected working directory.

Inspect the configured working directory:

```bash
docker inspect --format '{{.Config.WorkingDir}}' <container-name>
```

Check the Dockerfile:

```dockerfile
WORKDIR /app
```

Ensure that the application files are copied into the expected location:

```dockerfile
COPY . /app
```

A typical application configuration:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

If the application entrypoint references a file that does not exist under `/app`, correct the working directory or file path.

# 🗁 Check Environment Variables

Applications frequently require environment variables during initialization.

A missing variable may cause the application to exit immediately.

Inspect configured environment variables:

```bash
docker inspect --format '{{json .Config.Env}}' <container-name>
```

Check the application configuration and identify required variables.

Example:

```bash
docker run -d \
  --name my-app \
  -e NODE_ENV=production \
  -e PORT=3000 \
  -e DATABASE_URL="postgresql://user:password@db:5432/app" \
  my-app:latest
```

For multiple variables, use an environment file:

```bash
docker run -d \
  --name my-app \
  --env-file .env \
  my-app:latest
```

Example `.env`:

```env
NODE_ENV=production
PORT=3000
DATABASE_HOST=db
DATABASE_PORT=5432
```

Avoid storing sensitive credentials in Dockerfiles or exposing them through logs.

When changing environment variables, recreate the container with the updated configuration. Restarting an existing container does not change its original environment configuration.

# 🗁 Check Application Dependencies

A container may exit because required dependencies are unavailable.

Common dependencies include:

* Database servers.
* Redis.
* Message brokers.
* External APIs.
* Configuration services.
* Required files and directories.

For example, an application may start before its database is ready.

Inspect the logs:

```bash
docker logs <container-name>
```

Check whether the dependency is running:

```bash
docker ps -a
```

Test network connectivity from the application container when it is running or through a temporary diagnostic container attached to the same network.

For a database dependency, verify:

* Database container state.
* Database service readiness.
* Hostname resolution.
* Port availability.
* Credentials.
* Database name.
* Network attachment.

Application-level retry logic is preferable to assuming that a dependency is ready immediately after its container starts.

# 🗁 Fix Database Dependency Startup Problems

A common Docker deployment contains an application and a database.

The application may fail when it attempts to connect before the database is ready.

A basic Docker Compose configuration can express the dependency:

```yaml
services:
  app:
    build: .
    depends_on:
      - db

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: example
```

However, ordinary `depends_on` controls startup ordering and does not necessarily guarantee that the database is ready to accept connections.

Use a health check:

```yaml
services:
  app:
    build: .
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: example
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
```

The application should also implement connection retries because dependencies can become unavailable after initial startup.

# 🗁 Fix Port Binding Conflicts

A container may fail to start because the requested host port is already allocated.

Example error:

```text
driver failed programming external connectivity:
Bind for 0.0.0.0:8080 failed: port is already allocated
```

Inspect running containers:

```bash
docker ps
```

Check host port usage on Linux:

```bash
sudo ss -ltnp
```

Find the process using a specific port:

```bash
sudo lsof -i :8080
```

If another application is using the port, either stop that application when appropriate or choose a different host port.

Example:

```bash
docker run -d \
  --name my-app \
  -p 8081:3000 \
  my-app:latest
```

Here:

* `8081` is the host port.
* `3000` is the container port.

Changing port publication generally requires recreating the container.

# 🗁 Fix Container Permission Problems

A container may fail because its application process cannot access required files or directories.

Common examples:

```text
Permission denied
```

```text
EACCES: permission denied
```

Inspect the configured user:

```bash
docker inspect --format '{{.Config.User}}' <container-name>
```

Inspect the image user:

```bash
docker image inspect --format '{{.Config.User}}' <image-name>
```

Check file ownership and permissions inside the image:

```bash
docker run --rm --entrypoint sh <image-name> -c 'id && ls -ld /app'
```

A Dockerfile can create an appropriate application user:

```dockerfile
FROM node:22-alpine

WORKDIR /app

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --chown=appuser:appgroup . .

USER appuser

CMD ["node", "server.js"]
```

Ensure that the application user has the permissions required to read, write, and execute necessary files.

Avoid using root privileges as a permanent workaround for application permission problems.

# 🗁 Investigate Memory-Related Startup Failures

A container may terminate when the host or container reaches its memory limit.

Inspect resource usage:

```bash
docker stats
```

Inspect the container memory limit:

```bash
docker inspect --format '{{.HostConfig.Memory}}' <container-name>
```

Inspect the container state:

```bash
docker inspect --format '{{json .State}}' <container-name>
```

On Linux, inspect kernel messages:

```bash
sudo journalctl -k --no-pager | grep -i -E 'oom|out of memory|killed process'
```

Check whether the container has an appropriate memory limit.

Example:

```bash
docker run -d \
  --name my-app \
  --memory=512m \
  --memory-swap=512m \
  my-app:latest
```

The example sets both the memory limit and the total memory-plus-swap limit to 512 MB.

Choose resource limits based on actual application requirements. A limit that is too low can cause startup failures or application instability.

# 🗁 Fix Architecture Compatibility Problems

An image built for an incompatible CPU architecture may fail to execute.

Common error:

```text
exec format error
```

Inspect the host architecture:

```bash
uname -m
```

Inspect the image architecture:

```bash
docker image inspect --format '{{.Os}}/{{.Architecture}}' <image-name>
```

Build an image for a specific platform:

```bash
docker build --platform linux/amd64 -t my-app:latest .
```

Pull an image for a specific platform:

```bash
docker pull --platform linux/amd64 <image-name>:<tag>
```

For multi-platform images, build and publish supported architectures:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t username/my-app:latest \
  --push .
```

Ensure that the executable binaries and base image support the target platform.

# 🗁 Check Docker Restart Policies

A container may repeatedly restart because its restart policy instructs Docker to restart it after termination.

Inspect the restart policy:

```bash
docker inspect --format '{{.HostConfig.RestartPolicy.Name}}' <container-name>
```

Common policies:

| Policy | Behavior |
|---|---|
| `no` | Do not automatically restart |
| `on-failure` | Restart after a non-zero exit |
| `always` | Restart whenever the container stops |
| `unless-stopped` | Restart unless explicitly stopped |

Inspect the restart count:

```bash
docker inspect --format '{{.RestartCount}}' <container-name>
```

Inspect logs:

```bash
docker logs --tail 100 <container-name>
```

A restart policy does not fix an application startup problem. Identify and resolve the underlying failure before relying on automatic restarts.

Update a container's restart policy:

```bash
docker update --restart unless-stopped <container-name>
```

# 🗁 Diagnose a Restart Loop

A restart loop occurs when a container repeatedly starts and exits.

Possible causes:

* Application startup exception.
* Missing environment variables.
* Database unavailable.
* Incorrect startup command.
* Memory exhaustion.
* Invalid configuration.
* Failed health-dependent application initialization.

Inspect the container:

```bash
docker ps -a
```

Check restart count:

```bash
docker inspect --format '{{.RestartCount}}' <container-name>
```

Read recent logs:

```bash
docker logs --tail 200 <container-name>
```

If automatic restarting makes diagnosis difficult, temporarily disable the restart policy:

```bash
docker update --restart=no <container-name>
```

Stop the container when necessary:

```bash
docker stop <container-name>
```

Inspect the image and configuration, then run a temporary diagnostic container if appropriate:

```bash
docker run --rm -it \
  --entrypoint sh \
  <image-name>
```

This can help inspect files, environment assumptions, and executable availability without relying on the original startup command.

Restore the intended restart policy after fixing the problem.

# 🗁 Fix Containers That Exit Immediately

A Docker container remains running only while its main process is active.

For example:

```dockerfile
FROM alpine:latest

CMD ["echo", "Hello Docker"]
```

The command prints a message and exits successfully. Therefore, the container enters the `Exited` state.

This is expected behavior, not necessarily a Docker failure.

For a long-running application, configure a process that remains active while providing the intended service.

Example:

```dockerfile
FROM nginx:stable

EXPOSE 80
```

The NGINX service remains active as its main process runs in the foreground.

Do not use artificial commands such as `tail -f /dev/null` as a production fix for an application whose real process is terminating unexpectedly.

# 🗁 Fix Containers Stuck in Created State

A container in the `Created` state has been created but has not successfully entered the running state.

Inspect it:

```bash
docker inspect <container-name>
```

Try starting it:

```bash
docker start <container-name>
```

Inspect the resulting state:

```bash
docker ps -a
```

Check daemon logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Possible causes include:

* Runtime configuration errors.
* Storage-driver problems.
* Resource limitations.
* Invalid container metadata.
* Docker daemon or container runtime failures.

If the container cannot be started, preserve any required data and inspect the underlying Docker Engine error before recreating it.

# 🗁 Use Interactive Debugging

An interactive shell can help inspect a container image.

Start a temporary container:

```bash
docker run --rm -it \
  --entrypoint sh \
  <image-name>
```

Inspect the application directory:

```bash
ls -la
```

Check the current user:

```bash
id
```

Inspect environment variables:

```bash
env
```

Check executable availability:

```bash
command -v node
```

Inspect a startup script:

```bash
cat /app/start.sh
```

If the original container has already exited, its filesystem may still be inspectable using:

```bash
docker cp <container-name>:/app ./recovered-app
```

This copies the specified directory from the container to the host.

Interactive debugging is particularly useful when the container's configured startup command fails before an application shell can be opened.

# 🗁 Diagnose Container Startup Problems

```mermaid id="x9f4qn"
flowchart TD
    A["Container Does Not Start"] --> B["Run docker ps -a"]
    B --> C["Inspect Container State"]
    C --> D{"Container Exists?"}
    D -->|No| E["Check Image and Create Command"]
    D -->|Yes| F{"Current State"}
    F -->|Created| G["Inspect Runtime and Daemon Errors"]
    F -->|Exited| H["Check Exit Code and Logs"]
    F -->|Restarting| I["Investigate Restart Loop"]
    F -->|Running| J["Check Application Health"]
    H --> K{"Root Cause"}
    I --> K
    G --> K
    E --> K
    K -->|Command Error| L["Fix ENTRYPOINT or CMD"]
    K -->|Missing Dependency| M["Fix Application Configuration"]
    K -->|Permission Error| N["Fix Ownership or Permissions"]
    K -->|Resource Error| O["Review CPU and Memory"]
    K -->|Image Error| P["Correct or Rebuild Image"]
    L --> Q["Recreate or Restart Container"]
    M --> Q
    N --> Q
    O --> Q
    P --> Q
    Q --> R["Verify Container Startup"]
```

# 🗁 Common Mistakes

Avoid these mistakes when troubleshooting containers:

* Repeatedly restarting a container without inspecting its logs.
* Assuming an exited container always indicates a Docker Engine failure.
* Ignoring the container exit code.
* Using an incorrect image tag.
* Assuming `depends_on` guarantees dependency readiness.
* Forgetting required environment variables.
* Overriding the image entrypoint unintentionally.
* Ignoring file ownership and executable permissions.
* Running an application from the wrong working directory.
* Using an image built for an incompatible architecture.
* Setting memory limits too low.
* Treating restart policies as a replacement for application error handling.
* Deleting containers before preserving important data.
* Using root privileges to bypass every permission issue.
* Assuming `docker restart` applies updated environment variables or port mappings.

# 🗁 Best Practices

* Use `docker ps -a` to inspect all container states.
* Read application logs before modifying container configuration.
* Use `docker inspect` to examine runtime settings.
* Use explicit image tags.
* Validate Dockerfiles before building images.
* Configure environment variables consistently.
* Use health checks for services that need readiness monitoring.
* Implement application-level dependency retries.
* Use non-root users where practical.
* Set appropriate resource limits.
* Keep application processes in the foreground.
* Use restart policies intentionally.
* Preserve persistent data in volumes.
* Recreate containers when immutable runtime configuration changes.
* Keep a record of the root cause and corrective action.

# 🗁 Verification Checklist

After resolving a container startup problem, verify:

* [ ] The Docker daemon is running.
* [ ] The correct Docker context is active.
* [ ] The required image exists.
* [ ] The image architecture is compatible.
* [ ] The container configuration is correct.
* [ ] The startup command and entrypoint are valid.
* [ ] Required application files exist.
* [ ] Required environment variables are configured.
* [ ] Dependencies are reachable and ready.
* [ ] File ownership and permissions are correct.
* [ ] Host ports are available.
* [ ] Memory and CPU resources are sufficient.
* [ ] The container reaches the `Running` state.
* [ ] The application logs show successful initialization.
* [ ] The application responds to health checks.
* [ ] The restart count remains stable.
* [ ] Persistent data remains accessible.

# 🗁 Summary

Docker containers fail to start for several reasons, including invalid startup commands, missing dependencies, incorrect environment variables, permission problems, incompatible image architectures, and insufficient resources.

A reliable troubleshooting process is:

1. Inspect all container states using `docker ps -a`.
2. Check the container state and exit code.
3. Review application logs.
4. Inspect image and startup configuration.
5. Verify environment variables and dependencies.
6. Check permissions, ports, and resource availability.
7. Apply the appropriate correction.
8. Recreate or restart the container when necessary.
9. Verify application health and runtime stability.

The key is to identify whether the failure originates from Docker itself, the container configuration, or the application process. Correcting the actual cause prevents repeated failures and unnecessary container recreation.
