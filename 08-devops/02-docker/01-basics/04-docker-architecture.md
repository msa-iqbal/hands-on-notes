# Docker Architecture

Docker uses a client-server architecture to build, distribute, and run containerized applications.

The architecture consists of several components that work together to manage container images, containers, networks, volumes, and application processes.

Understanding Docker architecture helps developers and system administrators troubleshoot container problems, optimize deployments, and design reliable container-based infrastructure.

This chapter explains Docker Engine, Docker Client, Docker Daemon, Docker Engine API, containerd, runc, image architecture, container execution, registries, and the complete Docker workflow.

# 🗁 Docker Architecture Overview

Docker architecture is based on communication between the Docker client and Docker daemon.

The Docker client sends commands through the Docker Engine API. The daemon processes those requests and manages Docker resources.

<text weight="medium">High-level Docker architecture</text>

```mermaid
flowchart TD
    A["Docker Client"] -->|"Docker Engine API"| B["Docker Daemon"]
    B --> C["Docker Images"]
    B --> D["Docker Containers"]
    B --> E["Docker Networks"]
    B --> F["Docker Volumes"]
    B <-->|"Pull / Push"| G["Docker Registry"]
    D --> H["Container Runtime"]
```

### 🖆 Main Architecture Components

| Component | Responsibility |
|---|---|
| Docker Client | Sends commands to Docker Engine. |
| Docker Daemon | Manages images, containers, networks, and volumes. |
| Docker Engine API | Provides communication between clients and the daemon. |
| Docker Engine | Provides the core Docker container-management platform. |
| containerd | Manages container lifecycle operations. |
| runc | Creates and runs containers using operating-system features. |
| Docker Registry | Stores and distributes container images. |
| BuildKit | Provides image-building capabilities. |

# 🗁 Docker Client

The Docker Client is the interface through which users interact with Docker.

The most common client is Docker CLI.

Its executable is:

```bash
docker
```

Users execute commands such as:

```bash
docker run nginx
docker ps
docker images
docker pull redis
docker build -t my-app .
```

The Docker CLI translates these commands into requests sent to the Docker Engine API.

### 🖆 Docker Client Responsibilities

* Accept user commands.
* Validate command syntax and arguments.
* Communicate with Docker Engine.
* Display command results.
* Handle API responses and errors.
* Support remote Docker daemon connections.

### 🖆 Multiple Docker Clients

Docker does not require users to interact exclusively through the CLI.

Other clients include:

* Docker Desktop.
* Docker SDK for Python.
* Docker SDK for Go.
* Docker-compatible API clients.
* Third-party container-management applications.

These clients can communicate with Docker Engine through its API.

# 🗁 Docker Daemon

The Docker daemon is the background service responsible for managing Docker objects.

Its executable is:

```text
dockerd
```

On a typical Linux installation, Docker daemon runs as a system service.

### 🖆 Docker Daemon Responsibilities

The daemon manages:

* Docker images.
* Container creation.
* Container execution.
* Container lifecycle.
* Networks.
* Volumes.
* Image building requests.
* Registry communication.
* Docker resource management.

### 🖆 Docker Daemon Configuration

On Linux, the daemon can be configured through:

```text
/etc/docker/daemon.json
```

Example:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  },
  "live-restore": true
}
```

This configuration:

* Uses the JSON file logging driver.
* Limits individual log files to 10 MB.
* Keeps up to three rotated log files.
* Enables live restoration behavior for supported daemon restart scenarios.

Restart Docker after changing daemon configuration:

```bash
sudo systemctl restart docker
```

Validate the configuration before restarting a production daemon.

# 🗁 Docker Engine API

Docker Engine API provides the communication interface between Docker clients and the Docker daemon.

The API exposes operations for managing Docker resources.

Examples of API operations include:

* Creating containers.
* Starting containers.
* Stopping containers.
* Listing images.
* Inspecting networks.
* Creating volumes.
* Building images.

### 🖆 Docker API Communication

The Docker CLI commonly communicates with the daemon through a Unix domain socket on Linux:

```text
/var/run/docker.sock
```

Remote connections can use TCP with appropriate security configuration.

### 🖆 Inspect Docker API Version

```bash
docker version
```

The output includes client and server API version information.

### 🖆 Docker Context

Docker contexts allow users to select different Docker endpoints.

List available contexts:

```bash
docker context ls
```

Display the current context:

```bash
docker context show
```

Create a context for a remote Docker daemon:

```bash
docker context create remote-server \
  --docker "host=ssh://user@server.example.com"
```

Switch to the remote context:

```bash
docker context use remote-server
```

Switch back to the default context:

```bash
docker context use default
```

Contexts make it possible to manage local and remote Docker environments through the same CLI.

# 🗁 Docker Engine

Docker Engine is the core platform responsible for building and running containers.

It provides the Docker API, daemon functionality, and integration with container-management components.

### 🖆 Docker Engine Architecture

```mermaid
flowchart TD
    A["Docker CLI / API Client"] --> B["Docker Daemon"]
    B --> C["Image Management"]
    B --> D["Network Management"]
    B --> E["Volume Management"]
    B --> F["containerd"]
    F --> G["Container Lifecycle"]
    G --> H["runc"]
    H --> I["Linux Kernel"]
```

Docker Engine coordinates several components rather than implementing every low-level container operation itself.

# 🗁 containerd

containerd is a container runtime responsible for managing container lifecycle operations.

Docker Engine commonly uses containerd to coordinate container execution.

### 🖆 containerd Responsibilities

* Managing container lifecycle.
* Managing image transfer and storage.
* Managing snapshots.
* Coordinating runtime execution.
* Managing container task processes.
* Supporting container execution through runtime integrations.

### 🖆 containerd Architecture

containerd communicates with low-level runtime implementations to create and execute containers.

```mermaid
flowchart TD
    A["Docker Daemon"] --> B["containerd"]
    B --> C["Image Management"]
    B --> D["Snapshot Management"]
    B --> E["Container Tasks"]
    E --> F["Runtime Interface"]
    F --> G["runc"]
```

containerd is also used directly by other container platforms and orchestration systems.

# 🗁 runc

runc is a low-level container runtime that implements the Open Container Initiative runtime specification.

It is responsible for creating and starting containers using operating-system features.

### 🖆 runc Responsibilities

* Creating container processes.
* Configuring namespaces.
* Applying cgroup settings.
* Configuring filesystem isolation.
* Applying security restrictions.
* Starting the container's main process.

### 🖆 containerd vs runc

| Feature | containerd | runc |
|---|---|---|
| Runtime Level | Higher-level container runtime | Low-level runtime |
| Responsibility | Container lifecycle management | Container process creation and execution |
| Image Management | Yes | No |
| Snapshot Management | Yes | No |
| Namespace Configuration | Coordinates runtime execution | Applies runtime configuration |
| Container Tasks | Manages tasks | Creates and starts processes |

The two components work together rather than competing with each other.

# 🗁 Docker Image Architecture

A Docker image is a read-only template used to create containers.

Images are constructed from filesystem layers and image configuration metadata.

### 🖆 Image Layers

Each Dockerfile instruction that changes the image filesystem can create a new layer.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Conceptually, the resulting image contains layers associated with:

1. Base image.
2. Working directory metadata and filesystem changes.
3. Package manifest files.
4. Installed dependencies.
5. Application source code.
6. Image configuration and startup metadata.

Not every Dockerfile instruction creates a filesystem layer. Some instructions modify image configuration metadata instead.

### 🖆 Image Layer Architecture

```mermaid
flowchart BT
    A["Base Image Layer"] --> B["Application Dependencies Layer"]
    B --> C["Application Source Layer"]
    C --> D["Final Image Configuration"]
    D --> E["Docker Image"]
```

### 🖆 Image Layer Reuse

Docker images can share common layers.

For example, several Node.js applications may use the same base image.

This reduces duplicated storage and can reduce image download time.

# 🗁 Docker Container Architecture

A container is created from an image.

Docker adds a writable container layer on top of the image's read-only layers.

### 🖆 Container Filesystem

```mermaid
flowchart TD
    A["Container Writable Layer"] --> B["Image Layer 3"]
    B --> C["Image Layer 2"]
    C --> D["Image Layer 1"]
    D --> E["Base Image"]
```

The image layers remain read-only while the container has its own writable layer.

Changes made inside a container's writable layer are generally removed when that container is removed.

Persistent application data should be stored in Docker volumes or bind mounts.

### 🖆 Container Isolation

Containers use operating-system features to isolate processes and resources.

Important mechanisms include:

* Linux namespaces.
* Control groups.
* Linux capabilities.
* Seccomp.
* Mandatory access control systems such as AppArmor or SELinux.
* Filesystem isolation.

The exact isolation mechanisms depend on the platform and runtime configuration.

# 🗁 Docker Registry Architecture

A Docker registry stores and distributes container images.

Docker clients communicate with registries to download and upload images.

Common registries include:

* Docker Hub.
* GitHub Container Registry.
* Amazon Elastic Container Registry.
* Google Artifact Registry.
* Azure Container Registry.
* Self-hosted private registries.

### 🖆 Registry Workflow

```mermaid
flowchart TD
    A["Developer"] --> B["Build Docker Image"]
    B --> C["Tag Image"]
    C --> D["Docker Registry"]
    D --> E["Development Server"]
    D --> F["Staging Server"]
    D --> G["Production Server"]
```

### 🖆 Pull an Image

```bash
docker pull nginx:latest
```

The Docker client requests the image from a registry.

### 🖆 Tag an Image

```bash
docker tag my-app:1.0 username/my-app:1.0
```

### 🖆 Push an Image

```bash
docker push username/my-app:1.0
```

### 🖆 Pull an Image on Another Server

```bash
docker pull username/my-app:1.0
```

The same image can then be used to create containers in another environment.

# 🗁 Docker Networking Architecture

Docker networking allows containers to communicate with one another and external systems.

Docker provides different network drivers for different connectivity requirements.

Common drivers include:

| Driver | Purpose |
|---|---|
| Bridge | Connects containers on a local Docker host. |
| Host | Uses the host network namespace on supported platforms. |
| None | Disables normal container network connectivity. |
| Overlay | Connects containers across multiple Docker hosts in supported configurations. |
| Macvlan | Assigns containers addresses on a physical network. |

### 🖆 Bridge Network Architecture

```mermaid
flowchart TD
    A["Host Network Interface"] --> B["Docker Bridge"]
    B --> C["Container 1"]
    B --> D["Container 2"]
    B --> E["Container 3"]
```

Containers connected to the same user-defined bridge network can communicate with each other.

### 🖆 Inspect Docker Networks

```bash
docker network ls
```

Inspect the default bridge:

```bash
docker network inspect bridge
```

Create a custom bridge:

```bash
docker network create app-network
```

# 🗁 Docker Volume Architecture

Docker volumes provide persistent storage independent of container lifecycle.

A volume is managed by Docker and can be mounted into one or more containers.

### 🖆 Volume Architecture

```mermaid
flowchart TD
    A["Docker Host"] --> B["Docker Volume"]
    B --> C["Container 1"]
    B --> D["Container 2"]
    C --> E["Application"]
    D --> F["Application"]
```

Both containers can access the same volume when configured appropriately.

### 🖆 Create a Volume

```bash
docker volume create app-data
```

### 🖆 Inspect a Volume

```bash
docker volume inspect app-data
```

### 🖆 Mount a Volume

```bash
docker run -d \
  --name database \
  -v app-data:/var/lib/postgresql/data \
  postgres:17
```

The volume stores database files independently of the container's writable layer.

# 🗁 Docker Build Architecture

Docker uses a build system to convert a Dockerfile and its build context into a container image.

Modern Docker builds commonly use BuildKit.

### 🖆 Build Process

The process includes:

1. Reading the Dockerfile.
2. Processing build arguments and instructions.
3. Resolving base images.
4. Processing build-context files.
5. Executing build steps.
6. Reusing eligible cached results.
7. Producing the final image.

### 🖆 BuildKit

BuildKit is a modern image-building backend with advanced build capabilities.

Its features include:

* Efficient build caching.
* Parallel build execution where possible.
* Multi-stage builds.
* Build secrets.
* SSH forwarding.
* Multiple output formats.
* Multi-platform builds.

### 🖆 Build an Image

```bash
docker build -t my-app:1.0 .
```

### 🖆 Inspect Buildx

```bash
docker buildx version
```

List available builders:

```bash
docker buildx ls
```

# 🗁 Complete Docker Request Lifecycle

Consider the following command:

```bash
docker run -d --name web-server -p 8080:80 nginx
```

Docker performs multiple operations to execute this request.

### 🖆 Step 1: Command Submission

The user enters the command through Docker CLI.

### 🖆 Step 2: API Communication

The CLI sends the corresponding request to the Docker daemon through the Docker Engine API.

### 🖆 Step 3: Image Resolution

Docker checks whether the required NGINX image is available locally.

If the image is missing, Docker retrieves it from a registry.

### 🖆 Step 4: Container Creation

Docker prepares a new container using the image.

### 🖆 Step 5: Runtime Configuration

Docker configures:

* Container filesystem.
* Network connectivity.
* Port publishing.
* Environment configuration.
* Resource restrictions.
* Runtime security settings.

### 🖆 Step 6: Container Execution

Docker coordinates with containerd and the configured low-level runtime to create and start the container process.

### 🖆 Step 7: Application Availability

The NGINX process starts inside the container and listens on port 80.

Docker publishes the container port through host port 8080.

### 🖆 Complete Workflow Diagram

```mermaid
sequenceDiagram
    actor User
    participant CLI as Docker CLI
    participant API as Docker Engine API
    participant Daemon as Docker Daemon
    participant Registry as Docker Registry
    participant Containerd
    participant Runtime as runc
    participant Container

    User->>CLI: docker run nginx
    CLI->>API: Create container request
    API->>Daemon: Process request
    Daemon->>Daemon: Check local image
    Daemon->>Registry: Pull image if required
    Registry-->>Daemon: Image layers
    Daemon->>Containerd: Create container task
    Containerd->>Runtime: Create container process
    Runtime->>Container: Start application
    Container-->>User: Application running
```

# 🗁 Docker Architecture on Linux

On Linux, Docker Engine commonly runs directly on the host operating system.

The Docker daemon communicates with containerd and the underlying Linux kernel.

```mermaid
flowchart TD
    A["Linux Hardware"] --> B["Linux Kernel"]
    B --> C["Docker Engine"]
    C --> D["Docker Daemon"]
    D --> E["containerd"]
    E --> F["runc"]
    F --> G["Container 1"]
    F --> H["Container 2"]
    F --> I["Container 3"]
```

The Linux kernel provides the isolation and resource-management mechanisms used by containers.

# 🗁 Docker Architecture on Windows

Docker Desktop on Windows commonly uses WSL 2 for Linux-container workloads.

The Linux containers run inside a Linux environment rather than directly as ordinary Windows processes.

```mermaid
flowchart TD
    A["Windows Host"] --> B["Docker Desktop"]
    B --> C["WSL 2 Backend"]
    C --> D["Linux Environment"]
    D --> E["Docker Engine"]
    E --> F["containerd"]
    F --> G["Linux Containers"]
```

Windows also supports Windows containers, which use Windows container technologies and have different compatibility requirements.

Linux containers and Windows containers should not be treated as interchangeable.

# 🗁 Docker Architecture on macOS

Docker Desktop on macOS uses a lightweight Linux environment to run Linux containers.

```mermaid
flowchart TD
    A["macOS Host"] --> B["Docker Desktop"]
    B --> C["Linux Virtual Machine"]
    C --> D["Docker Engine"]
    D --> E["containerd"]
    E --> F["Linux Containers"]
```

The Docker CLI communicates with Docker Engine through the Docker Desktop environment.

# 🗁 Docker Architecture vs Kubernetes Architecture

Docker Engine and Kubernetes serve different purposes.

Docker Engine builds and runs containers on an individual host.

Kubernetes orchestrates containerized workloads across a cluster of machines.

| Feature | Docker Engine | Kubernetes |
|---|---|---|
| Main Purpose | Build and run containers | Orchestrate containerized workloads |
| Scope | Typically a single host | Multiple nodes in a cluster |
| Container Management | Direct container lifecycle management | Workload and container orchestration |
| Scheduling | No cluster scheduler by itself | Provides workload scheduling |
| Scaling | Manual or externally automated | Declarative scaling capabilities |
| Networking | Host-level container networking | Cluster networking and service discovery |
| Desired State | Primarily direct resource operations | Declarative desired-state management |

Kubernetes does not require Docker Engine as its container runtime.

It commonly uses containerd or CRI-O through the Container Runtime Interface (CRI).

# 🗁 Docker Architecture Security

Docker architecture includes several security-sensitive components.

### 🖆 Docker Daemon Security

The Docker daemon has powerful host-level permissions in conventional rootful installations.

Best practices include:

* Restrict access to the Docker socket.
* Protect remote daemon connections.
* Use TLS for secured remote API access.
* Avoid exposing the Docker API publicly.
* Apply least-privilege access controls.

### 🖆 Container Runtime Security

Use appropriate runtime restrictions:

* Run containers as non-root users.
* Drop unnecessary Linux capabilities.
* Apply seccomp profiles.
* Use AppArmor or SELinux where supported.
* Configure resource limits.
* Avoid unnecessary privileged containers.

### 🖆 Image Security

Use trusted base images and scan them for vulnerabilities.

Avoid embedding passwords, API keys, and private credentials in image layers.

### 🖆 Rootless Docker

Rootless Docker allows Docker daemon and containers to run without a root-owned daemon.

This reduces some risks associated with a privileged Docker daemon.

Rootless mode has different networking, storage, and resource-management considerations.

# 🗁 Docker Architecture Troubleshooting

Understanding the architecture makes troubleshooting easier.

| Problem | Relevant Component | Investigation |
|---|---|---|
| CLI cannot connect | Docker Daemon / API | Check daemon status and socket permissions. |
| Image pull fails | Registry / Network | Check registry access and authentication. |
| Container fails to start | containerd / Runtime | Inspect container state and daemon logs. |
| Container cannot access network | Docker Networking | Inspect network configuration and connectivity. |
| Container loses data | Volume Management | Verify volume mounts and persistence. |
| Build fails | BuildKit / Build Context | Inspect Dockerfile and build output. |
| Container consumes excessive resources | cgroups / Runtime | Inspect resource limits and container statistics. |

### 🖆 Inspect Docker Daemon Logs

```bash
sudo journalctl -u docker -n 100 --no-pager
```

### 🖆 Inspect Container Details

```bash
docker inspect container-name
```

### 🖆 Inspect Container Logs

```bash
docker logs container-name
```

### 🖆 Inspect Container Processes

```bash
docker top container-name
```

### 🖆 Inspect Container Resource Usage

```bash
docker stats
```

# 🗁 Best Practices

* Understand the responsibilities of Docker CLI and Docker daemon.
* Keep Docker Engine and container runtime components updated.
* Restrict access to the Docker Engine API.
* Use trusted image registries.
* Prefer immutable image versions or digests for production deployments.
* Use Docker volumes for persistent application data.
* Use custom bridge networks for application communication.
* Apply appropriate container resource limits.
* Use BuildKit for modern image-building workflows.
* Avoid privileged containers unless absolutely necessary.
* Monitor daemon logs and container resource usage.
* Understand the differences between Docker Engine and Kubernetes.

# 🗁 Key Takeaways

* Docker follows a client-server architecture.
* Docker CLI communicates with Docker daemon through the Docker Engine API.
* Docker daemon manages Docker resources.
* containerd manages container lifecycle operations.
* runc creates and starts container processes.
* Docker images use reusable filesystem layers.
* Containers add a writable layer above their image layers.
* Docker registries distribute container images.
* Docker networking provides container connectivity.
* Docker volumes provide persistent storage.
* BuildKit provides modern image-building capabilities.
* Kubernetes uses container runtimes through the CRI rather than requiring Docker Engine.

# 🗁 Practice Exercises

1. Draw the complete Docker client-server architecture.
2. Explain the responsibilities of Docker CLI and Docker daemon.
3. Describe how Docker Engine API connects clients to the daemon.
4. Explain the difference between containerd and runc.
5. Describe how Docker image layers work.
6. Explain why containers have a writable layer.
7. Draw the architecture of a Docker registry workflow.
8. Explain how Docker networking connects containers.
9. Describe how Docker volumes provide persistent storage.
10. Explain the role of BuildKit in Docker image creation.
11. Trace the execution lifecycle of `docker run nginx`.
12. Explain how Docker Desktop runs Linux containers on Windows.
13. Explain how Docker Desktop runs Linux containers on macOS.
14. Compare Docker Engine with Kubernetes.
15. Identify the security risks associated with unrestricted Docker daemon access.
16. Investigate Docker daemon logs and container runtime information on a Linux system.
