# Docker Containers

Docker containers are lightweight, isolated environments used to run applications and their dependencies.

A container packages an application with the components required to execute it, while sharing the host operating system's kernel.

Containers provide a consistent execution environment across development, testing, staging, and production systems.

They are widely used in:

* Application deployment.
* Microservices architecture.
* Development environments.
* CI/CD pipelines.
* Cloud-native applications.
* Automated testing.
* Distributed systems.

Understanding containers is fundamental to working with Docker and modern infrastructure.

# 🗁 What Is a Docker Container?

A Docker container is a running or stopped instance of an image.

A Docker image provides the filesystem and configuration used to create a container.

A container adds an isolated execution environment in which application processes run.

Example:

```bash
docker run nginx:alpine
```

This command instructs Docker to create and start a container from the `nginx:alpine` image.

### 🖆 Container Characteristics

Docker containers provide:

* Process isolation.
* Filesystem isolation.
* Network isolation.
* Resource controls.
* Application packaging.
* Portable execution environments.
* Fast startup compared with many traditional virtual machines.

Containers are generally more lightweight than virtual machines because they share the host kernel instead of running a separate guest operating system kernel.

# 🗁 Container Architecture

A simplified Docker container architecture:

```mermaid
flowchart TD
    A["Host Operating System"] --> B["Docker Engine"]
    B --> C["Container Runtime"]
    C --> D["Container A"]
    C --> E["Container B"]
    C --> F["Container C"]
    D --> G["Application A"]
    E --> H["Application B"]
    F --> I["Application C"]
```

Each container runs its own isolated application processes.

The containers share the host operating system kernel.

# 🗁 Docker Image vs Container

Docker images and containers are closely related but have different responsibilities.

| Feature | Docker Image | Docker Container |
|---|---|---|
| Definition | Application template | Instance created from an image |
| State | Immutable image layers | Runtime state can change |
| Execution | Cannot run directly | Executes application processes |
| Filesystem | Read-only image layers | Image layers plus writable layer |
| Lifecycle | Stored and distributed | Created, started, stopped, removed |
| Persistence | Image content remains unchanged | Writable-layer data is removed with the container |
| Multiple instances | One image can be reused | Multiple containers can use the same image |

Example:

```bash
docker pull nginx:alpine

docker run -d --name web-1 nginx:alpine

docker run -d --name web-2 nginx:alpine
```

Both containers use the same image.

Each container has its own runtime state and writable layer.

# 🗁 Container Filesystem

A container filesystem is commonly composed of read-only image layers and a writable container layer.

When a container starts, Docker provides a writable layer above the image's read-only layers.

Changes made inside the container's writable layer are specific to that container.

### 🖆 Filesystem Structure

```mermaid
flowchart TD
    A["Container Filesystem"] --> B["Writable Container Layer"]
    A --> C["Read-Only Image Layer"]
    C --> D["Base Image Layer"]
    C --> E["Application Layer"]
    C --> F["Dependency Layer"]
```

### 🖆 Read-Only Image Layers

Image layers contain filesystem changes created during image construction.

They are shared by containers using the same image when possible.

### 🖆 Writable Container Layer

The writable layer stores changes made after container creation.

Examples include:

* Modified configuration files.
* Generated temporary files.
* Application logs written inside the container.
* Files created during runtime.

These changes are not automatically saved back into the original image.

### 🖆 Container Data Persistence

Data stored only in the writable container layer is lost when the container is removed.

For persistent data, use Docker volumes or bind mounts.

Example:

```bash
docker run -d \
  --name database \
  -v database-data:/var/lib/postgresql/data \
  postgres:17
```

The named volume stores database files independently of the container lifecycle.

# 🗁 Container Isolation

Docker containers use Linux kernel features to provide isolation.

Two important technologies are namespaces and control groups.

### 🖆 Namespaces

Namespaces isolate system resources and provide containers with separate views of those resources.

Important Linux namespaces include:

| Namespace | Responsibility |
|---|---|
| PID | Process ID isolation |
| NET | Network interface and networking isolation |
| MNT | Mount and filesystem mount isolation |
| UTS | Hostname and domain-name isolation |
| IPC | Interprocess communication isolation |
| USER | User and group identity mapping isolation |
| CGROUP | Control-group namespace visibility |

Namespaces help ensure that processes inside a container operate within their assigned environment.

### 🖆 Control Groups

Control groups, commonly called cgroups, manage and account for resource usage.

They can control resources such as:

* CPU.
* Memory.
* Block I/O.
* Process counts.

Example:

```bash
docker run -d \
  --name limited-app \
  --memory=512m \
  --cpus=1.0 \
  nginx:alpine
```

This container is configured with a memory limit of 512 MB and a CPU limit of one CPU.

### 🖆 Namespaces vs Control Groups

| Feature | Namespaces | Control Groups |
|---|---|---|
| Main purpose | Isolation | Resource management |
| Processes | Isolate process visibility | Limit process-related resource usage |
| Networking | Isolate network resources | Account for or control relevant resource usage |
| Memory | Provide isolation context | Enforce memory limits |
| CPU | Not primarily responsible | Control CPU allocation |

Namespaces isolate resources, while cgroups manage resource consumption.

# 🗁 Container Runtime

A container runtime is responsible for running containers.

Docker uses several components to manage container execution.

Important technologies include:

* Docker Engine.
* containerd.
* runc.
* OCI specifications.

### 🖆 containerd

`containerd` is a container runtime daemon responsible for managing container lifecycle operations.

Its responsibilities include:

* Image transfer and storage integration.
* Container execution management.
* Container lifecycle coordination.
* Snapshot management.
* Runtime integration.

### 🖆 runc

`runc` is a low-level container runtime that creates and runs containers according to OCI runtime specifications.

It works with Linux kernel capabilities such as namespaces and cgroups.

### 🖆 OCI

The Open Container Initiative defines standards for container image formats and runtime behavior.

Two important specifications are:

* OCI Image Specification.
* OCI Runtime Specification.

These standards help different container tools work with compatible images and runtime configurations.

# 🗁 Container Lifecycle Overview

Containers move through different states during their lifecycle.

Common states include:

* Created.
* Running.
* Paused.
* Restarting.
* Exited.
* Dead.

A simplified lifecycle:

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Running: Start
    Running --> Paused: Pause
    Paused --> Running: Unpause
    Running --> Exited: Stop
    Running --> Restarting: Restart
    Restarting --> Running
    Exited --> Running: Start
    Created --> Removed: Remove
    Exited --> Removed: Remove
    Removed --> [*]
```

A container's lifecycle is managed through Docker commands and runtime events.

Detailed lifecycle operations are covered in the next document.

# 🗁 Creating and Running Containers

The `docker run` command creates and starts a container.

Syntax:

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
```

### 🖆 Run a Simple Container

```bash
docker run nginx:alpine
```

This creates and starts an Nginx container in the foreground.

### 🖆 Run in Detached Mode

```bash
docker run -d nginx:alpine
```

The `-d` option starts the container in the background.

### 🖆 Assign a Container Name

```bash
docker run -d \
  --name my-nginx \
  nginx:alpine
```

A custom name makes container management easier.

### 🖆 Publish a Port

```bash
docker run -d \
  --name web-server \
  -p 8080:80 \
  nginx:alpine
```

The mapping follows this format:

```text
HOST_PORT:CONTAINER_PORT
```

The Nginx service is accessible through:

```text
http://localhost:8080
```

### 🖆 Run an Interactive Container

```bash
docker run -it alpine:3.21 sh
```

Options:

* `-i`: Keeps standard input open.
* `-t`: Allocates a pseudo-terminal.

This opens a shell inside the container.

# 🗁 Inspecting Containers

Docker provides commands for inspecting container information.

### 🖆 List Running Containers

```bash
docker ps
```

### 🖆 List All Containers

```bash
docker ps -a
```

### 🖆 Inspect Container Configuration

```bash
docker inspect my-nginx
```

### 🖆 View Container Logs

```bash
docker logs my-nginx
```

Follow logs continuously:

```bash
docker logs -f my-nginx
```

### 🖆 View Container Processes

```bash
docker top my-nginx
```

### 🖆 View Container Resource Usage

```bash
docker stats
```

### 🖆 Display Container Resource Usage Once

```bash
docker stats --no-stream
```

These commands help administrators understand container configuration, execution state, and resource consumption.

# 🗁 Executing Commands Inside Containers

The `docker exec` command executes a new process inside an already running container.

Syntax:

```bash
docker exec [OPTIONS] CONTAINER COMMAND
```

Example:

```bash
docker exec my-nginx nginx -v
```

Open an interactive shell:

```bash
docker exec -it my-nginx sh
```

For images containing Bash:

```bash
docker exec -it my-container bash
```

`docker exec` starts an additional process. It does not replace the container's primary process.

# 🗁 Container Networking

Containers can communicate through Docker networking.

Docker provides different network drivers, including:

* Bridge.
* Host.
* None.
* Overlay.
* Macvlan.
* IPvlan.

Example:

```bash
docker network create app-network
```

Run two containers on the same user-defined bridge network:

```bash
docker run -d \
  --name web \
  --network app-network \
  nginx:alpine

docker run -d \
  --name app \
  --network app-network \
  alpine:3.21 \
  sleep infinity
```

The `app` container can reach the `web` container using its container name:

```bash
docker exec app wget -qO- http://web
```

User-defined bridge networks provide automatic DNS resolution between connected containers.

# 🗁 Container Environment Variables

Environment variables configure application behavior at runtime.

Example:

```bash
docker run -d \
  --name node-app \
  -e NODE_ENV=production \
  -e PORT=3000 \
  node:22-alpine
```

The `-e` option defines environment variables.

You can also load variables from a file:

```bash
docker run -d \
  --name node-app \
  --env-file .env \
  node:22-alpine
```

Environment variables are useful for non-sensitive configuration.

For sensitive information, use appropriate secret-management mechanisms.

# 🗁 Container Resource Management

Containers can be configured with resource limits.

### 🖆 Memory Limit

```bash
docker run -d \
  --name memory-limited \
  --memory=512m \
  nginx:alpine
```

### 🖆 CPU Limit

```bash
docker run -d \
  --name cpu-limited \
  --cpus=1.5 \
  nginx:alpine
```

### 🖆 Memory Reservation

```bash
docker run -d \
  --name reserved-memory \
  --memory=1g \
  --memory-reservation=512m \
  nginx:alpine
```

### 🖆 Process Limit

```bash
docker run -d \
  --name process-limited \
  --pids-limit=100 \
  nginx:alpine
```

Resource limits help prevent one container from consuming excessive host resources.

# 🗁 Container Health

Docker supports health checks to determine whether an application is functioning as expected.

A health check can be configured in a Dockerfile:

```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s \
  --timeout=5s \
  --start-period=10s \
  --retries=3 \
  CMD wget -q --spider http://127.0.0.1/ || exit 1
```

Inspect health information:

```bash
docker inspect \
  --format='{{.State.Health.Status}}' \
  my-nginx
```

Common health states include:

* Starting.
* Healthy.
* Unhealthy.

Health checks provide application-health information beyond whether the container's primary process is still running.

# 🗁 Container Security Fundamentals

Containers provide isolation, but they still require appropriate security controls.

Important practices include:

* Run applications as non-root users when possible.
* Use trusted and maintained base images.
* Keep images and dependencies updated.
* Apply CPU and memory limits.
* Avoid privileged containers unless necessary.
* Limit Linux capabilities.
* Use read-only filesystems when practical.
* Avoid embedding credentials in images.
* Use appropriate network isolation.
* Scan images for known vulnerabilities.

Example of running a container with a non-root user:

```bash
docker run -d \
  --name secure-nginx \
  --user 1000:1000 \
  nginx:alpine
```

The selected user must have permission to access required application files and resources. Not every image supports arbitrary user IDs without additional configuration.

# 🗁 Containers vs Virtual Machines

Containers and virtual machines provide different isolation models.

```mermaid
flowchart TD
    A["Physical Hardware"] --> B["Host Operating System"]
    B --> C["Container Runtime"]
    C --> D["Container 1"]
    C --> E["Container 2"]
    C --> F["Container 3"]
    A --> G["Hypervisor"]
    G --> H["Virtual Machine 1"]
    G --> I["Virtual Machine 2"]
    H --> J["Guest OS"]
    I --> K["Guest OS"]
```

| Feature | Containers | Virtual Machines |
|---|---|---|
| Kernel | Share host kernel | Each VM has its own guest OS kernel |
| Startup | Usually faster | Usually slower |
| Resource usage | Generally lower | Generally higher |
| Isolation | Process and resource isolation | Hardware-level virtualization |
| Operating system | Must be compatible with host kernel | Can run different guest operating systems supported by the hypervisor |
| Portability | Image-based packaging | VM image-based packaging |
| Typical use | Application deployment | Full operating-system environments |

Containers and virtual machines can also be used together.

For example, a Kubernetes cluster may run on virtual machines, with application workloads running in containers.

# 🗁 Container Use Cases

### 🖆 Microservices

Each service can run in its own container.

```mermaid
flowchart TD
    A["Client"] --> B["API Gateway"]
    B --> C["User Service"]
    B --> D["Order Service"]
    B --> E["Payment Service"]
    C --> F["User Database"]
    D --> G["Order Database"]
    E --> H["Payment Database"]
```

This enables independent deployment and scaling of services.

### 🖆 Development Environments

Containers provide consistent development environments.

Developers can run databases, message brokers, and application dependencies without installing every service directly on their operating system.

### 🖆 CI/CD Pipelines

Containers provide repeatable build and test environments.

CI/CD systems can create temporary containers to execute tests and build artifacts.

### 🖆 Application Deployment

Applications can be packaged into images and deployed consistently across different environments.

# 🗁 Practical Example: Run a Web Application

This exercise demonstrates creating, starting, inspecting, accessing, and removing a container.

### 🖆 Step 1: Pull an Nginx Image

```bash
docker pull nginx:alpine
```

### 🖆 Step 2: Create and Start a Container

```bash
docker run -d \
  --name hands-on-web \
  -p 8080:80 \
  nginx:alpine
```

### 🖆 Step 3: Check Container Status

```bash
docker ps
```

### 🖆 Step 4: Test the Web Server

```bash
curl http://localhost:8080
```

You should receive the default Nginx HTML response.

### 🖆 Step 5: Inspect the Container

```bash
docker inspect hands-on-web
```

### 🖆 Step 6: View Logs

```bash
docker logs hands-on-web
```

### 🖆 Step 7: Execute a Command

```bash
docker exec hands-on-web nginx -v
```

### 🖆 Step 8: Monitor Resources

```bash
docker stats --no-stream hands-on-web
```

### 🖆 Step 9: Stop the Container

```bash
docker stop hands-on-web
```

### 🖆 Step 10: Remove the Container

```bash
docker rm hands-on-web
```

The image remains available even after the container is removed.

# 🗁 Common Container Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Container exits immediately | Main process finishes or crashes | Inspect logs and container command |
| Port is inaccessible | Incorrect port mapping or application binding | Verify `-p` and application listening address |
| Container cannot resolve another service | Incorrect network configuration | Connect containers to the same network |
| Permission denied | Incorrect filesystem or user permissions | Review ownership and user configuration |
| Data disappears after removal | Data was stored only in the writable layer | Use volumes or bind mounts |
| Container uses excessive memory | Missing or insufficient resource limits | Configure memory limits |
| Application is unhealthy | Health check fails | Inspect health-check output and application logs |
| Container cannot start | Invalid image or runtime configuration | Inspect Docker events and container configuration |

# 🗁 Best Practices

* Use one primary application responsibility per container.
* Keep containers as lightweight as practical.
* Use named containers for easier management.
* Use volumes for persistent data.
* Use user-defined networks for service communication.
* Configure health checks for important services.
* Apply resource limits where appropriate.
* Prefer non-root application users.
* Use trusted and maintained images.
* Keep credentials outside container images.
* Use structured application logs directed to standard output and standard error.
* Make container startup and shutdown behavior predictable.
* Avoid manually modifying containers as a replacement for updating their image definitions.

# 🗁 Key Takeaways

* A Docker container is an instance of an image.
* Containers provide isolated application execution environments.
* Containers share the host operating system kernel.
* Image layers are read-only, while each container has a writable layer.
* Container writable-layer data is not persistent after container removal.
* Volumes and bind mounts provide persistent storage.
* Linux namespaces provide isolation.
* Control groups manage and limit resource consumption.
* Docker uses container runtime components such as containerd and runc.
* Containers can communicate through Docker networks.
* Environment variables configure runtime behavior.
* Health checks provide application-health information.
* Containers are generally lighter than virtual machines, but both technologies serve important infrastructure purposes.

# 🗁 Practice Exercises

1. Explain what a Docker container is.
2. Describe the difference between an image and a container.
3. Create two containers from the same image.
4. Run a container in detached mode.
5. Assign a custom name to a container.
6. Publish a container port to the host.
7. Open an interactive shell inside an Alpine container.
8. Inspect container configuration using `docker inspect`.
9. Execute a command using `docker exec`.
10. Explain the purpose of namespaces and cgroups.
11. Explain the difference between a container's writable layer and a Docker volume.
12. Create two containers on the same user-defined network and test communication.
13. Configure memory and CPU limits.
14. Add a health check to an application image.
15. Compare containers and virtual machines.
16. Deploy a simple web server and complete its full container lifecycle.
