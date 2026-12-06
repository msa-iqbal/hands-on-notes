# Container Commands

Docker provides a comprehensive command-line interface (CLI) for creating, managing, inspecting, monitoring, and troubleshooting containers.

Understanding container commands is essential for efficiently operating Docker environments and managing application workloads.

# 🗁 Listing Containers

The `docker ps` command displays currently running containers.

```bash
docker ps
```

Display all containers, including stopped containers:

```bash
docker ps --all
```

Display only container IDs:

```bash
docker ps --quiet
```

Display the latest created container:

```bash
docker ps --latest
```

Display the latest five created containers:

```bash
docker ps --last 5
```

Display container sizes:

```bash
docker ps --size
```

Filter containers by status:

```bash
docker ps --filter status=running
docker ps --filter status=exited
docker ps --filter status=created
```

Filter containers by name:

```bash
docker ps --filter name=web
```

Filter containers by image:

```bash
docker ps --filter ancestor=nginx
```

Combine filters:

```bash
docker ps \
  --filter status=running \
  --filter ancestor=nginx
```

# 🗁 Creating and Running Containers

The `docker run` command creates and starts a container.

Basic usage:

```bash
docker run nginx
```

Run in detached mode:

```bash
docker run -d nginx
```

Assign a container name:

```bash
docker run -d --name web-server nginx
```

Run an interactive container:

```bash
docker run -it ubuntu bash
```

Run a container and automatically remove it after termination:

```bash
docker run --rm ubuntu echo "Hello Docker"
```

Run a container with a custom hostname:

```bash
docker run -d \
  --name app \
  --hostname app-server \
  nginx
```

Specify a working directory:

```bash
docker run -it \
  --workdir /app \
  ubuntu bash
```

Override the default command:

```bash
docker run ubuntu echo "Hello from Ubuntu"
```

Override the image entrypoint:

```bash
docker run --entrypoint sh -it ubuntu
```

# 🗁 Starting and Stopping Containers

Start an existing container:

```bash
docker start web-server
```

Stop a running container:

```bash
docker stop web-server
```

Restart a container:

```bash
docker restart web-server
```

Pause a container:

```bash
docker pause web-server
```

Resume a paused container:

```bash
docker unpause web-server
```

Terminate a container immediately:

```bash
docker kill web-server
```

Stop multiple containers:

```bash
docker stop web-server database cache
```

Start multiple containers:

```bash
docker start web-server database cache
```

# 🗁 Executing Commands Inside Containers

The `docker exec` command executes a new process inside an existing running container.

Open an interactive shell:

```bash
docker exec -it web-server bash
```

Some minimal images do not include Bash. Use `sh` instead:

```bash
docker exec -it web-server sh
```

Execute a single command:

```bash
docker exec web-server ls -la
```

Execute a command with a specific working directory:

```bash
docker exec \
  --workdir /usr/share/nginx/html \
  web-server \
  ls -la
```

Execute a command with an additional environment variable:

```bash
docker exec \
  --env APP_ENV=development \
  web-server \
  printenv APP_ENV
```

Run a process as a specific user:

```bash
docker exec \
  --user 1000:1000 \
  web-server \
  whoami
```

Allocate a terminal for interactive debugging:

```bash
docker exec -it web-server sh
```

**Important:** `docker exec` starts an additional process inside a running container. It does not replace the container's primary process.

# 🗁 Attaching to Containers

The `docker attach` command connects the terminal to the primary process's standard input, output, and error streams.

```bash
docker attach web-server
```

Detach without stopping the container using the default key sequence:

```text
Ctrl + P
Ctrl + Q
```

Attach to the container's standard output:

```bash
docker attach --no-stdin web-server
```

**Difference between `exec` and `attach`:**

| Command | Purpose |
|---|---|
| `docker exec` | Starts a new process inside a running container. |
| `docker attach` | Connects to the existing primary process streams. |

Use `docker exec` for shell access and administrative commands. Use `docker attach` when you need to interact with the primary process.

# 🗁 Viewing Container Logs

The `docker logs` command displays output produced by a container's primary process.

```bash
docker logs web-server
```

Follow logs continuously:

```bash
docker logs --follow web-server
```

Display the last 100 lines:

```bash
docker logs --tail 100 web-server
```

Display timestamps:

```bash
docker logs --timestamps web-server
```

Display logs generated within a time range:

```bash
docker logs --since 30m web-server
```

```bash
docker logs --since "2026-11-29T08:00:00" web-server
```

Display logs up to a specific time:

```bash
docker logs --until 30m web-server
```

Combine options:

```bash
docker logs \
  --follow \
  --tail 50 \
  --timestamps \
  web-server
```

Docker logs primarily capture the container's standard output (`stdout`) and standard error (`stderr`). Application logging configuration and the selected Docker logging driver affect log availability.

# 🗁 Inspecting Containers

The `docker inspect` command returns detailed JSON information about a container.

```bash
docker inspect web-server
```

Display the container's IP address:

```bash
docker inspect \
  --format '{{.NetworkSettings.IPAddress}}' \
  web-server
```

Display the container's name:

```bash
docker inspect \
  --format '{{.Name}}' \
  web-server
```

Display the container's current status:

```bash
docker inspect \
  --format '{{.State.Status}}' \
  web-server
```

Display the container's restart count:

```bash
docker inspect \
  --format '{{.RestartCount}}' \
  web-server
```

Display its configured environment variables:

```bash
docker inspect \
  --format '{{json .Config.Env}}' \
  web-server
```

Display the image used by the container:

```bash
docker inspect \
  --format '{{.Config.Image}}' \
  web-server
```

Inspect multiple containers:

```bash
docker inspect web-server database
```

The `--format` option uses Go templates to extract specific information from Docker's inspection data.

# 🗁 Viewing Container Processes

The `docker top` command displays processes running inside a container.

```bash
docker top web-server
```

Display process information with selected columns:

```bash
docker top web-server -eo pid,ppid,user,comm
```

This is useful when diagnosing unexpected processes, checking application execution, or investigating resource consumption.

# 🗁 Monitoring Container Resource Usage

The `docker stats` command displays real-time resource consumption.

```bash
docker stats
```

Monitor a specific container:

```bash
docker stats web-server
```

Monitor multiple containers:

```bash
docker stats web-server database
```

Display a single snapshot instead of continuously updating:

```bash
docker stats --no-stream
```

Display only selected columns:

```bash
docker stats \
  --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}"
```

Common metrics include:

| Metric | Description |
|---|---|
| CPU % | CPU utilization. |
| MEM USAGE / LIMIT | Memory currently used and configured limit. |
| MEM % | Memory utilization percentage. |
| NET I/O | Network traffic received and transmitted. |
| BLOCK I/O | Block storage read and write activity. |
| PIDS | Number of processes and threads reported for the container. |

# 🗁 Copying Files Between Host and Container

The `docker cp` command copies files and directories between the host filesystem and a container.

Copy a file from the host to a container:

```bash
docker cp ./index.html web-server:/usr/share/nginx/html/
```

Copy a file from a container to the host:

```bash
docker cp web-server:/etc/nginx/nginx.conf ./nginx.conf
```

Copy a directory into a container:

```bash
docker cp ./config web-server:/app/
```

Copy a directory from a container:

```bash
docker cp web-server:/var/log/nginx ./nginx-logs
```

Copy from a stopped container:

```bash
docker cp web-server:/etc/nginx/nginx.conf ./nginx.conf
```

The container does not need to be running for `docker cp` to work.

# 🗁 Renaming Containers

The `docker rename` command changes a container's name.

```bash
docker rename old-name new-name
```

Example:

```bash
docker rename nginx-container web-server
```

Renaming does not recreate the container or change its image.

# 🗁 Removing Containers

Remove a stopped container:

```bash
docker rm web-server
```

Remove multiple containers:

```bash
docker rm web-server database cache
```

Force-remove a running container:

```bash
docker rm --force web-server
```

Remove a container and its anonymous volumes:

```bash
docker rm --volumes web-server
```

Remove all stopped containers:

```bash
docker container prune
```

Remove stopped containers without confirmation:

```bash
docker container prune --force
```

Remove stopped containers older than a specified duration:

```bash
docker container prune --filter "until=24h"
```

# 🗁 Container Port Management

The `docker port` command displays published port mappings.

```bash
docker port web-server
```

Display the mapping for a specific container port:

```bash
docker port web-server 80
```

Create a container with a published port:

```bash
docker run -d \
  --name web-server \
  --publish 8080:80 \
  nginx
```

The mapping follows this structure:

```text
HOST_PORT:CONTAINER_PORT
```

For example:

```text
8080:80
```

This maps host port `8080` to container port `80`.

# 🗁 Container Command Shortcuts

Docker also provides container-specific command forms.

| General Command | Container Command |
|---|---|
| `docker ps` | `docker container ls` |
| `docker create` | `docker container create` |
| `docker run` | `docker container run` |
| `docker start` | `docker container start` |
| `docker stop` | `docker container stop` |
| `docker restart` | `docker container restart` |
| `docker pause` | `docker container pause` |
| `docker unpause` | `docker container unpause` |
| `docker kill` | `docker container kill` |
| `docker rm` | `docker container rm` |
| `docker inspect` | `docker container inspect` |
| `docker logs` | `docker container logs` |
| `docker exec` | `docker container exec` |
| `docker stats` | `docker container stats` |
| `docker top` | `docker container top` |
| `docker cp` | `docker container cp` |
| `docker rename` | `docker container rename` |
| `docker port` | `docker container port` |

Both command forms provide the same corresponding functionality.

# 🗁 Practical Container Management Workflow

The following example demonstrates common operations for managing an Nginx container.

**Create and start the container:**

```bash
docker run -d \
  --name web-server \
  --publish 8080:80 \
  nginx
```

**Check container status:**

```bash
docker ps
```

**View application logs:**

```bash
docker logs web-server
```

**Execute a command inside the container:**

```bash
docker exec web-server nginx -v
```

**Open an interactive shell:**

```bash
docker exec -it web-server sh
```

**Inspect container configuration:**

```bash
docker inspect web-server
```

**Monitor resource usage:**

```bash
docker stats web-server
```

**Copy a custom HTML file into the container:**

```bash
docker cp ./index.html web-server:/usr/share/nginx/html/index.html
```

**Verify the published port:**

```bash
docker port web-server
```

**Stop and remove the container:**

```bash
docker stop web-server
docker rm web-server
```

# 🗁 Best Practices

* Use meaningful container names instead of relying on automatically generated names.
* Prefer `docker exec` for administrative tasks inside running containers.
* Use `docker logs` to investigate application errors and startup failures.
* Use `docker inspect` to examine configuration and runtime state.
* Monitor CPU, memory, network, and storage usage with `docker stats`.
* Use `docker cp` for occasional file transfers rather than treating it as a persistent synchronization mechanism.
* Prefer explicit port mappings when exposing container services.
* Use `docker rm` to clean up containers that are no longer needed.
* Avoid force-removing containers during normal application shutdown.
* Use command filters and formatting options to simplify operational scripts.

# 🗁 Key Takeaways

* `docker ps` lists containers.
* `docker run` creates and starts containers.
* `docker start`, `stop`, `restart`, `pause`, and `unpause` manage container execution.
* `docker exec` runs additional processes inside running containers.
* `docker attach` connects to the primary process streams.
* `docker logs` retrieves container output.
* `docker inspect` exposes detailed container configuration and state.
* `docker top` displays container processes.
* `docker stats` monitors resource consumption.
* `docker cp` transfers files between the host and containers.
* `docker rename` changes container names.
* `docker rm` removes containers.
* `docker port` displays published port mappings.
