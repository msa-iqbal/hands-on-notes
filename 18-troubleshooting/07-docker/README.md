# Docker Troubleshooting

Docker troubleshooting is the process of identifying, diagnosing, and resolving problems involving Docker Engine, images, containers, networks, volumes, registries, and Docker Compose.

Docker provides containerization for applications by packaging application code, dependencies, and runtime requirements into portable containers.

However, problems can occur at different layers of the Docker environment.

Common Docker troubleshooting areas include:

* Containers failing to start.
* Docker image build failures.
* Image pull failures.
* Published ports not being accessible.
* Container networking problems.
* Volume permission errors.
* Volumes not mounting correctly.
* Excessive container memory usage.
* Excessive container CPU usage.
* Docker Compose failures.
* Container registry authentication problems.

Effective troubleshooting requires understanding Docker architecture, container lifecycle, image management, networking, storage, and runtime configuration.

# 🗁 Docker Architecture for Troubleshooting

Docker uses a client-server architecture.

The Docker CLI communicates with the Docker daemon through the Docker API. The daemon manages images, containers, networks, and volumes.

```mermaid
flowchart TD
    A["Docker CLI"] --> B["Docker API"]
    B --> C["Docker Daemon"]
    C --> D["Images"]
    C --> E["Containers"]
    C --> F["Networks"]
    C --> G["Volumes"]
    C --> H["Container Registry"]
```

Important Docker components:

| Component | Responsibility |
|---|---|
| Docker CLI | Executes Docker commands |
| Docker Daemon | Manages Docker resources |
| Docker API | Provides communication between clients and the daemon |
| Docker Images | Store application templates |
| Docker Containers | Run isolated application processes |
| Docker Networks | Enable container communication |
| Docker Volumes | Persist container data |
| Docker Registry | Stores and distributes images |

A failure in one component can affect other Docker operations.

# 🗁 Understand the Docker Troubleshooting Layers

Docker problems can be investigated through several layers.

| Layer | What to investigate |
|---|---|
| Host operating system | Disk space, memory, CPU, kernel, permissions |
| Docker Engine | Daemon status, configuration, API connectivity |
| Images | Availability, architecture, layers, build configuration |
| Containers | Lifecycle, startup command, environment, exit status |
| Networking | Ports, DNS, bridge networks, firewall |
| Storage | Volumes, bind mounts, ownership, filesystem |
| Registry | Authentication, repository access, image tags |
| Compose | YAML syntax, services, dependencies, environment |

A useful troubleshooting strategy is to start with the host and Docker daemon, then inspect the affected resource.

# 🗁 Verify Docker Installation

Check whether Docker is installed:

```bash
docker --version
```

Check the Docker Compose plugin:

```bash
docker compose version
```

Check the Docker CLI installation:

```bash
which docker
```

Display Docker installation and runtime information:

```bash
docker version
```

The command displays client and server information.

If the Docker client is installed but the daemon is unavailable, `docker version` may report a server connection error.

# 🗁 Check Docker Daemon Status

On Linux systems using systemd, inspect the Docker service:

```bash
sudo systemctl status docker
```

Check whether Docker is enabled at startup:

```bash
sudo systemctl is-enabled docker
```

Start Docker:

```bash
sudo systemctl start docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Enable Docker at system startup:

```bash
sudo systemctl enable docker
```

Inspect recent Docker service logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Follow Docker logs in real time:

```bash
sudo journalctl -u docker -f
```

These commands help identify daemon startup failures, configuration problems, storage errors, and runtime issues.

# 🗁 Check Docker Engine Connectivity

Check whether the Docker daemon responds:

```bash
docker info
```

If Docker cannot communicate with the daemon, an error may look like:

```text
Cannot connect to the Docker daemon
```

Check the Docker service:

```bash
sudo systemctl status docker
```

Check the Docker socket:

```bash
ls -l /var/run/docker.sock
```

Check the configured Docker endpoint:

```bash
docker context ls
```

Inspect the active context:

```bash
docker context show
```

Inspect the endpoint configuration:

```bash
docker context inspect
```

A Docker client can be configured to connect to a remote daemon or a non-default socket. Verify the active context before assuming the local daemon is the target.

# 🗁 Check Docker System Resources

Docker containers share the host's underlying CPU, memory, storage, and kernel resources.

Inspect overall Docker usage:

```bash
docker system df
```

Display detailed storage usage:

```bash
docker system df -v
```

Check host disk space:

```bash
df -h
```

Check filesystem inode availability:

```bash
df -i
```

Check memory:

```bash
free -h
```

Check CPU and process usage:

```bash
top
```

Check running Docker containers:

```bash
docker ps
```

Display all containers, including stopped containers:

```bash
docker ps -a
```

Resource exhaustion can cause image builds to fail, containers to exit, and Docker operations to become unresponsive.

# 🗁 Essential Docker Inspection Commands

The following commands are useful during everyday Docker troubleshooting.

| Command | Purpose |
|---|---|
| `docker version` | Display client and server versions |
| `docker info` | Display Docker Engine information |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker images` | List local images |
| `docker image inspect IMAGE` | Inspect an image |
| `docker container inspect CONTAINER` | Inspect a container |
| `docker logs CONTAINER` | Display container logs |
| `docker stats` | Monitor container resources |
| `docker network ls` | List Docker networks |
| `docker volume ls` | List Docker volumes |
| `docker system df` | Display Docker disk usage |
| `docker events` | Display Docker events |

# 🗁 Inspect Container Logs

Container logs are one of the most useful sources of diagnostic information.

Display logs:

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

Combine options:

```bash
docker logs --tail 100 --timestamps <container-name>
```

Logs can reveal:

* Application startup failures.
* Missing environment variables.
* Database connection errors.
* Permission problems.
* Dependency failures.
* Application exceptions.
* Port binding errors.

Container logs may be unavailable or incomplete depending on the logging driver and application configuration.

# 🗁 Inspect Container Details

Use the inspect command to examine a container's configuration and runtime state:

```bash
docker inspect <container-name>
```

Display only the container state:

```bash
docker inspect --format '{{.State.Status}}' <container-name>
```

Display its exit code:

```bash
docker inspect --format '{{.State.ExitCode}}' <container-name>
```

Display the container IP address:

```bash
docker inspect --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container-name>
```

Display its restart count:

```bash
docker inspect --format '{{.RestartCount}}' <container-name>
```

Inspecting the container helps identify incorrect configuration, failed startup commands, network assignments, and runtime restrictions.

# 🗁 Understand Container Exit Codes

A container's exit code indicates how its main process terminated.

| Exit code | Common interpretation |
|---|---|
| `0` | Process completed successfully |
| `1` | General application error |
| `2` | Incorrect application usage or invalid arguments |
| `126` | Command exists but cannot be executed |
| `127` | Command not found |
| `128` | Invalid exit argument or termination condition |
| `137` | Process terminated by SIGKILL; often associated with OOM termination |
| `139` | Segmentation fault |
| `143` | Process terminated by SIGTERM |

Exit codes provide clues rather than definitive explanations.

For example, exit code `137` does not automatically prove an out-of-memory condition. The process may have received SIGKILL for another reason.

Inspect the container state and host logs to determine the actual cause.

# 🗁 Monitor Container Resource Usage

Display live resource statistics:

```bash
docker stats
```

Monitor a specific container:

```bash
docker stats <container-name>
```

Display a single snapshot:

```bash
docker stats --no-stream
```

Useful metrics include:

| Metric | Meaning |
|---|---|
| CPU % | Container CPU utilization |
| MEM USAGE | Current memory consumption |
| MEM LIMIT | Memory limit available to the container |
| MEM % | Memory usage relative to its limit |
| NET I/O | Network traffic |
| BLOCK I/O | Storage read and write activity |
| PIDS | Number of processes and threads |

High resource consumption can indicate application inefficiency, unexpected workload, memory leaks, or insufficient resource limits.

# 🗁 Inspect Docker Networks

List available networks:

```bash
docker network ls
```

Inspect a network:

```bash
docker network inspect <network-name>
```

Display network drivers:

```bash
docker network ls --format '{{.Name}} {{.Driver}}'
```

Check container network configuration:

```bash
docker inspect <container-name>
```

Network troubleshooting should examine:

* Network attachment.
* Container IP addresses.
* DNS resolution.
* Published ports.
* Firewall rules.
* Network driver configuration.
* Host and container routing.

# 🗁 Inspect Docker Volumes

List volumes:

```bash
docker volume ls
```

Inspect a volume:

```bash
docker volume inspect <volume-name>
```

Display volume information:

```bash
docker inspect <container-name>
```

Check the volume mount configuration:

```bash
docker inspect --format '{{json .Mounts}}' <container-name>
```

Volume troubleshooting should examine:

* Volume existence.
* Mount destination.
* Source path.
* Read/write mode.
* File ownership.
* Filesystem permissions.
* SELinux or other host security restrictions.

# 🗁 Docker Events for Runtime Diagnostics

Docker events provide information about changes in Docker resources.

Display recent events:

```bash
docker events
```

Filter events for a container:

```bash
docker events --filter container=<container-name>
```

Filter events by type:

```bash
docker events --filter type=container
```

Display events for the last 10 minutes:

```bash
docker events --since 10m
```

Useful events include:

* `create`
* `start`
* `die`
* `stop`
* `restart`
* `destroy`
* `oom`
* `health_status`

Events can help identify container lifecycle problems and unexpected restarts.

# 🗁 Docker Disk Space Management

Docker stores images, containers, writable layers, volumes, and build cache.

Inspect Docker disk usage:

```bash
docker system df
```

Display detailed usage:

```bash
docker system df -v
```

Remove unused containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused networks:

```bash
docker network prune
```

Remove unused build cache:

```bash
docker builder prune
```

Remove unused Docker resources:

```bash
docker system prune
```

Remove unused images as well:

```bash
docker system prune -a
```

These cleanup commands can remove resources that are no longer referenced by Docker. Review their effects before execution.

Do not use volume-pruning commands without confirming that the affected volumes do not contain required persistent data.

# 🗁 Understand Docker Troubleshooting Workflow

A consistent workflow prevents unnecessary changes and destructive operations.

```mermaid
flowchart TD
    A["Docker Problem"] --> B["Identify Affected Resource"]
    B --> C["Check Docker Engine"]
    C --> D{"Daemon Available?"}
    D -->|No| E["Inspect Service and Daemon Logs"]
    D -->|Yes| F["Inspect Container, Image, Network, or Volume"]
    E --> G["Resolve Engine Problem"]
    G --> C
    F --> H["Check Logs and Resource Usage"]
    H --> I["Identify Root Cause"]
    I --> J["Apply Targeted Fix"]
    J --> K["Restart or Recreate if Required"]
    K --> L["Verify Application"]
```

# 🗁 Common Docker Error Messages

| Error | Possible cause |
|---|---|
| `Cannot connect to the Docker daemon` | Docker daemon unavailable or incorrect endpoint |
| `No such container` | Incorrect container name or container does not exist |
| `No such image` | Image missing locally |
| `pull access denied` | Registry authentication or repository permission problem |
| `port is already allocated` | Host port already in use |
| `permission denied` | Filesystem, socket, or security permission problem |
| `no space left on device` | Storage or inode exhaustion |
| `exec format error` | Incompatible image architecture or executable format |
| `container exited` | Main process terminated |
| `network not found` | Referenced Docker network does not exist |
| `volume not found` | Referenced Docker volume does not exist |
| `manifest unknown` | Requested image tag or manifest is unavailable |

The exact root cause should be established from the relevant logs and configuration.

# 🗁 Docker Troubleshooting Best Practices

* Check Docker Engine availability before debugging individual containers.
* Inspect container logs before restarting services.
* Use `docker inspect` to verify runtime configuration.
* Monitor resource usage with `docker stats`.
* Check disk space and inode availability.
* Verify image tags and image architecture.
* Use persistent volumes for important application data.
* Avoid modifying Docker's internal storage directories manually.
* Avoid deleting volumes without checking their contents.
* Use health checks for services that require runtime monitoring.
* Use explicit image tags instead of relying on mutable tags such as `latest`.
* Keep Docker Engine and Compose versions compatible with the deployment.
* Use resource limits appropriate to the application.
* Maintain backups of important volumes and configuration.
* Apply targeted fixes instead of repeatedly restarting the Docker daemon.
* Record the root cause and corrective action after resolving incidents.

# 🗁 Docker Troubleshooting Checklist

Use this checklist when investigating a Docker incident.

**Docker Engine**

* [ ] Docker is installed.
* [ ] Docker CLI can communicate with the daemon.
* [ ] Docker service is running.
* [ ] Docker context is correct.
* [ ] Docker logs do not show unresolved daemon errors.

**Host Resources**

* [ ] Disk space is available.
* [ ] Inodes are available.
* [ ] Memory is sufficient.
* [ ] CPU resources are available.
* [ ] Storage health is acceptable.

**Container**

* [ ] Container exists.
* [ ] Container state is understood.
* [ ] Exit code has been inspected.
* [ ] Application logs have been reviewed.
* [ ] Environment variables are correct.
* [ ] Startup command is valid.
* [ ] Resource limits are appropriate.

**Image**

* [ ] Required image exists.
* [ ] Image tag is correct.
* [ ] Image architecture is compatible.
* [ ] Image build is successful.
* [ ] Registry access is available.

**Networking**

* [ ] Required network exists.
* [ ] Container is attached to the correct network.
* [ ] Ports are published correctly.
* [ ] DNS resolution works.
* [ ] Firewall rules permit required traffic.

**Storage**

* [ ] Required volumes exist.
* [ ] Mount paths are correct.
* [ ] Permissions are appropriate.
* [ ] Persistent data is protected.

**Final Verification**

* [ ] The root cause has been identified.
* [ ] The corrective action has been applied.
* [ ] The application starts successfully.
* [ ] Required services are reachable.
* [ ] Persistent data remains available.
* [ ] Logs show no unresolved critical errors.
* [ ] Recovery actions are documented.

# 🗁 Summary

Docker troubleshooting involves diagnosing failures across the Docker Engine, images, containers, networks, volumes, registries, and host operating system.

A reliable troubleshooting process begins by verifying Docker Engine connectivity, inspecting the affected resource, reviewing logs, checking resource availability, and identifying the actual root cause.

Use Docker's built-in inspection and diagnostic commands before applying changes. Preserve important images, containers, volumes, and application data during recovery.

The following files cover specific Docker problems and their targeted solutions:

* `01-container-not-starting.md`
* `02-image-build-failure.md`
* `03-image-pull-failure.md`
* `04-port-not-accessible.md`
* `05-container-networking.md`
* `06-volume-permission.md`
* `07-volume-not-mounted.md`
* `08-container-memory-problem.md`
* `09-container-cpu-problem.md`
* `10-docker-compose-failure.md`
* `11-registry-authentication-failure.md`
