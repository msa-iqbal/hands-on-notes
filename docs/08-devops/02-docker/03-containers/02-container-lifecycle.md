# Container Lifecycle

The **container lifecycle** describes the stages a Docker container passes through, from creation and startup to execution, stopping, restarting, and removal.

Understanding these states is essential for operating containers, diagnosing failures, managing application availability, and automating containerized workloads.

# 🗁 Container Lifecycle Overview

A Docker container typically moves through the following states:

| State | Description |
|---|---|
| Created | Container has been created but not started. |
| Running | Container's primary process is executing. |
| Paused | Container processes are temporarily frozen. |
| Restarting | Docker is restarting the container. |
| Exited | Container's primary process has terminated. |
| Dead | Container is in an unrecoverable state, usually due to an error during removal. |

A simplified lifecycle:

```mermaid
flowchart TD
    A[Image] --> B[Create Container]
    B --> C[Created]
    C --> D[Start]
    D --> E[Running]
    E --> F[Pause]
    F --> G[Paused]
    G --> H[Unpause]
    H --> E
    E --> I[Stop]
    I --> J[Exited]
    J --> K[Start Again]
    K --> E
    J --> L[Remove]
    C --> L
```

# 🗁 Creating a Container

The `docker create` command creates a container from an image without starting it.

```bash
docker create --name my-container nginx
```

Docker creates the container and assigns it an identifier.

Inspect the created container:

```bash
docker ps -a
```

The container appears with the `Created` status.

A created container can be started later:

```bash
docker start my-container
```

# 🗁 Starting a Container

The `docker start` command starts an existing stopped or created container.

```bash
docker start my-container
```

Start multiple containers:

```bash
docker start container1 container2
```

Start a container interactively with attached output:

```bash
docker start -a my-container
```

The `-a` option attaches the terminal to the container's standard output and standard error streams.

# 🗁 Running a Container

The `docker run` command combines container creation and startup.

```bash
docker run nginx
```

Its general execution flow is:

1. Docker checks whether the requested image is available locally.
2. Docker pulls the image if necessary.
3. Docker creates a new container.
4. Docker configures its filesystem, networking, and runtime settings.
5. Docker starts the container's primary process.

Run a container in detached mode:

```bash
docker run -d --name web-server nginx
```

The `-d` option runs the container in the background.

Check running containers:

```bash
docker ps
```

# 🗁 Stopping a Container

The `docker stop` command gracefully stops a running container.

```bash
docker stop web-server
```

Docker sends a termination signal (normally `SIGTERM`) to the container's main process and waits for it to exit.

If the process does not stop within the configured timeout, Docker sends `SIGKILL`.

Specify a timeout:

```bash
docker stop --time 30 web-server
```

This gives the application up to 30 seconds to shut down gracefully.

Stop multiple containers:

```bash
docker stop web-server database
```

# 🗁 Killing a Container

The `docker kill` command immediately sends a signal to a container's main process.

```bash
docker kill web-server
```

By default, Docker sends `SIGKILL`.

Send a different signal:

```bash
docker kill --signal SIGTERM web-server
```

**Difference between stop and kill:**

| Command | Behavior |
|---|---|
| `docker stop` | Attempts graceful shutdown before forcing termination. |
| `docker kill` | Sends a signal immediately, using `SIGKILL` by default. |

Use `docker stop` for normal application shutdown. Use `docker kill` when immediate termination is necessary.

# 🗁 Restarting a Container

The `docker restart` command stops and starts an existing container.

```bash
docker restart web-server
```

Specify the shutdown timeout:

```bash
docker restart --time 15 web-server
```

Restart multiple containers:

```bash
docker restart web-server database
```

Restarting does not create a new container. It reuses the existing container configuration and writable layer.

# 🗁 Pausing and Unpausing a Container

Docker can temporarily freeze all processes inside a running container.

Pause:

```bash
docker pause web-server
```

Unpause:

```bash
docker unpause web-server
```

A paused container remains allocated and its processes are frozen rather than terminated.

**Pause versus stop:**

| Feature | Pause | Stop |
|---|---|---|
| Processes | Frozen | Terminated |
| Container state | Paused | Exited |
| Memory allocation | Retained | Released when processes exit |
| Resume behavior | Unpause | Start |
| Application shutdown | Not performed | Graceful shutdown attempted |

Pausing is useful for temporarily suspending execution, but it is not a substitute for graceful application shutdown.

# 🗁 Removing a Container

The `docker rm` command removes a stopped container.

```bash
docker rm web-server
```

Remove multiple containers:

```bash
docker rm container1 container2
```

Force-remove a running container:

```bash
docker rm --force web-server
```

Force removal terminates the container before removing it.

Remove a container and its anonymous volumes:

```bash
docker rm --volumes web-server
```

Named volumes are not automatically removed by this option.

# 🗁 Container Exit Codes

When a container's main process terminates, Docker records its exit code.

Common exit codes include:

| Exit Code | Meaning |
|---|---|
| `0` | Process completed successfully. |
| `1` | General application error. |
| `2` | Incorrect usage or invalid arguments, commonly application-defined. |
| `125` | Docker encountered an error while executing the command. |
| `126` | Container command could not be invoked. |
| `127` | Container command was not found. |
| `137` | Process terminated with `SIGKILL` in the common Unix convention. |
| `143` | Process terminated with `SIGTERM` in the common Unix convention. |

These values provide diagnostic clues, but their meaning can depend on the application and termination circumstances.

Inspect a container's exit code:

```bash
docker inspect web-server --format '{{.State.ExitCode}}'
```

Inspect its complete state:

```bash
docker inspect web-server --format '{{json .State}}'
```

# 🗁 Restart Policies

Docker supports restart policies that control whether containers restart after exiting.

| Policy | Description |
|---|---|
| `no` | Do not automatically restart. |
| `always` | Always restart the container when it stops, subject to Docker daemon behavior. |
| `unless-stopped` | Restart unless the container was explicitly stopped. |
| `on-failure` | Restart when the container exits with a non-zero exit code. |

Set a restart policy when creating a container:

```bash
docker run -d \
  --name web-server \
  --restart unless-stopped \
  nginx
```

Use `on-failure` with a maximum retry count:

```bash
docker run -d \
  --name worker \
  --restart on-failure:5 \
  my-worker-image
```

Update an existing container's restart policy:

```bash
docker update --restart unless-stopped web-server
```

Inspect the configured restart policy:

```bash
docker inspect web-server \
  --format '{{.HostConfig.RestartPolicy.Name}}'
```

Restart policies are useful for improving service availability, but they do not replace application health monitoring or orchestration.

# 🗁 Inspecting Container State

The `docker inspect` command provides detailed information about a container.

Display its state:

```bash
docker inspect web-server \
  --format '{{.State.Status}}'
```

Check whether it is running:

```bash
docker inspect web-server \
  --format '{{.State.Running}}'
```

Check whether it is paused:

```bash
docker inspect web-server \
  --format '{{.State.Paused}}'
```

Check its restart count:

```bash
docker inspect web-server \
  --format '{{.RestartCount}}'
```

Check its start time:

```bash
docker inspect web-server \
  --format '{{.State.StartedAt}}'
```

Check its finish time:

```bash
docker inspect web-server \
  --format '{{.State.FinishedAt}}'
```

# 🗁 Monitoring Container Lifecycle

Use `docker ps` to view running containers:

```bash
docker ps
```

Include stopped containers:

```bash
docker ps --all
```

Display only container IDs:

```bash
docker ps --quiet
```

Filter containers by status:

```bash
docker ps --filter status=running
```

```bash
docker ps --filter status=exited
```

View real-time container events:

```bash
docker events
```

Filter events for a specific container:

```bash
docker events --filter container=web-server
```

View application logs:

```bash
docker logs web-server
```

Follow logs continuously:

```bash
docker logs --follow web-server
```

These commands help identify startup failures, unexpected exits, restart loops, and other lifecycle-related problems.

# 🗁 Practical Lifecycle Example

The following commands demonstrate a complete container lifecycle using Nginx.

**Create a container:**

```bash
docker create --name lifecycle-demo nginx
```

**Start the container:**

```bash
docker start lifecycle-demo
```

**Check its status:**

```bash
docker ps
```

**Pause the container:**

```bash
docker pause lifecycle-demo
```

**Resume the container:**

```bash
docker unpause lifecycle-demo
```

**Restart the container:**

```bash
docker restart lifecycle-demo
```

**Stop the container:**

```bash
docker stop lifecycle-demo
```

**Inspect its exit status:**

```bash
docker inspect lifecycle-demo \
  --format '{{.State.Status}}'
```

**Remove the container:**

```bash
docker rm lifecycle-demo
```

Verify removal:

```bash
docker ps --all
```

# 🗁 Best Practices

* Use `docker stop` instead of forcefully terminating containers during normal operations.
* Configure appropriate restart policies for long-running services.
* Give applications enough time to shut down gracefully.
* Use meaningful container names for easier management.
* Monitor container exit codes and restart counts.
* Inspect container state when troubleshooting unexpected behavior.
* Keep persistent application data in volumes rather than relying on the container writable layer.
* Remove unused containers to keep the Docker environment manageable.
* Avoid treating a running container as proof that its application is healthy; use health checks when appropriate.

# 🗁 Key Takeaways

* A container is created from an image and managed through its lifecycle states.
* `docker run` creates and starts a container.
* `docker start` starts an existing container.
* `docker stop` attempts graceful termination.
* `docker kill` sends a signal immediately.
* `docker restart` stops and starts an existing container.
* `docker pause` and `docker unpause` freeze and resume container processes.
* `docker rm` removes a container.
* Restart policies automate container recovery after termination.
* `docker inspect`, `docker ps`, and `docker events` help monitor lifecycle behavior.
