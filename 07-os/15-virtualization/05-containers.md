# Containers

Containers are lightweight, isolated environments used to run applications and their dependencies.

Unlike traditional virtual machines, containers generally share the host operating system's kernel rather than running a separate guest operating system kernel for each application.

Containers are widely used in application development, deployment, microservices, cloud computing, and DevOps workflows.

# 🗁 What Is a Container?

A container packages an application together with the dependencies and configuration it needs to run.

A containerized application can include:

* Application code.
* Runtime environment.
* Libraries and dependencies.
* Configuration files.
* Environment variables.
* Required system utilities.

A container image provides the filesystem and metadata used to create a container.

A running container is an instance of that image with its own process and resource environment.

# 🗁 Container Architecture

Containers use operating system-level virtualization.

The container runtime works with the host operating system kernel to create isolated execution environments.

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Host Operating System Kernel]
    B --> C[Container Runtime]

    C --> D[Container 1]
    C --> E[Container 2]
    C --> F[Container 3]

    D --> G[Application A]
    E --> H[Application B]
    F --> I[Application C]

    D --> J[Container Libraries]
    E --> K[Container Libraries]
    F --> L[Container Libraries]
```

Each container has an isolated user-space environment, but containers on the same host generally share the host kernel.

# 🗁 Containers vs Virtual Machines

Containers and virtual machines provide different approaches to workload isolation.

### 🖆 Virtual Machine Architecture

A virtual machine includes virtual hardware and normally runs its own guest operating system.

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Hypervisor]

    B --> C[VM 1]
    B --> D[VM 2]

    C --> E[Guest OS 1]
    D --> F[Guest OS 2]

    E --> G[Application 1]
    F --> H[Application 2]
```

### 🖆 Container Architecture

Containers share the host operating system kernel.

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Host OS Kernel]
    B --> C[Container Runtime]

    C --> D[Container 1]
    C --> E[Container 2]

    D --> F[Application 1]
    E --> G[Application 2]
```

### 🖆 Comparison

| Feature | Virtual Machines | Containers |
|---|---|---|
| Virtualization type | Hardware virtualization | OS-level virtualization |
| Kernel | Usually separate guest kernel | Shared host kernel |
| Operating system | Each VM has its own guest OS | Uses host kernel |
| Startup | Usually slower | Usually faster |
| Resource consumption | Generally higher | Generally lower |
| Isolation | Virtual hardware boundary | Kernel-based isolation mechanisms |
| Portability | Depends on VM image and hypervisor | Depends on image and compatible runtime |
| Typical use | Different operating systems and strong VM isolation | Application packaging and deployment |

Containers are not simply smaller virtual machines. They use a different architecture and isolation model.

# 🗁 Containerization Technologies

Several technologies work together to create and manage containers.

### 🖆 Namespaces

Linux namespaces provide isolation by giving processes separate views of system resources.

Common namespace types include:

| Namespace | Purpose |
|---|---|
| PID | Process ID isolation |
| NET | Network isolation |
| MNT | Mount point isolation |
| UTS | Hostname and domain name isolation |
| IPC | Inter-process communication isolation |
| USER | User and group ID isolation |
| CGROUP | Cgroup namespace isolation |

Namespaces help make processes behave as though they are running in separate system environments.

### 🖆 Control Groups

Control groups, commonly called cgroups, manage and account for resource usage by groups of processes.

They can control resources such as:

* CPU time.
* Memory.
* I/O bandwidth.
* Process counts.

Cgroups help prevent one container from consuming excessive host resources.

### 🖆 Union and Layered Filesystems

Container images commonly use layered filesystems.

Each image layer represents a set of filesystem changes.

When a container starts, its writable layer is added on top of the image's read-only layers.

This enables image reuse and reduces duplicate storage.

### 🖆 Capabilities

Linux capabilities divide traditional root privileges into smaller permissions.

Container runtimes can restrict the capabilities available to container processes.

### 🖆 Seccomp

Seccomp is a Linux kernel facility that filters system calls.

Container runtimes can use seccomp profiles to restrict which system calls container processes may execute.

### 🖆 Linux Security Modules

Linux Security Modules provide additional access control mechanisms.

Examples include:

* SELinux.
* AppArmor.

They can enforce security policies for container processes and resources.

# 🗁 Container Runtime

A container runtime is responsible for running containers.

It handles tasks such as:

* Creating container environments.
* Configuring namespaces.
* Applying resource limits.
* Preparing container filesystems.
* Starting and stopping container processes.
* Managing container lifecycle operations.

### 🖆 Container Runtime Types

**Low-level runtimes**

Low-level runtimes create and execute containers using operating system facilities.

Examples:

* `runc`
* `crun`

**High-level runtimes**

High-level runtimes manage image retrieval, container lifecycle, and integration with other container management systems.

Examples:

* `containerd`
* `CRI-O`

### 🖆 Docker

Docker provides tools for building, distributing, and running containerized applications.

Its ecosystem includes:

* Docker Engine.
* Docker CLI.
* Docker images.
* Docker containers.
* Docker Compose.
* Docker registries.

Docker Engine commonly uses containerd and a low-level runtime such as runc to execute containers.

### 🖆 Podman

Podman is a container management tool that supports daemonless operation and rootless containers.

It provides commands similar to Docker for many common container workflows.

# 🗁 Container Images

A container image is a read-only template used to create containers.

It contains the filesystem layers and metadata required to start an application environment.

### 🖆 Image Characteristics

* Images are commonly built in layers.
* Layers can be shared between images.
* Images can be distributed through registries.
* Images are immutable during normal container execution.
* Running containers receive a writable layer.

### 🖆 Image Layers

```mermaid
flowchart TD
    A[Application Layer] --> B[Dependency Layer]
    B --> C[Runtime Layer]
    C --> D[Base Image Layer]

    D --> E[Container Image]
    C --> E
    B --> E
    A --> E

    E --> F[Running Container]
```

### 🖆 Image Registries

An image registry stores and distributes container images.

Examples include:

* Docker Hub.
* GitHub Container Registry.
* Amazon Elastic Container Registry.
* Google Artifact Registry.
* Azure Container Registry.

# 🗁 Container Networking

Containers use virtual networking to communicate with other containers, the host, and external networks.

### 🖆 Bridge Networking

Bridge networking connects containers through a virtual bridge.

On Linux, Docker commonly creates a bridge network for containers.

Containers connected to the same bridge network can communicate according to the network configuration and firewall rules.

### 🖆 Host Networking

Host networking allows a container to use the host's network namespace.

The container does not receive the same network isolation provided by a separate network namespace.

### 🖆 None Networking

A container using no network mode has no normal external network connectivity.

This can be useful for isolated workloads.

### 🖆 Overlay Networking

Overlay networks connect containers across multiple hosts through a virtual network.

They are commonly used in distributed container environments.

### 🖆 Port Publishing

Port publishing exposes a container service through a host port.

For example:

```bash
docker run -d -p 8080:80 nginx
```

This maps host port `8080` to container port `80`.

# 🗁 Container Storage

Containers use several storage mechanisms.

### 🖆 Writable Container Layer

Each running container normally receives a writable layer on top of its image.

Changes made inside this layer are generally removed when the container is deleted.

### 🖆 Volumes

Volumes provide persistent storage managed by the container platform.

They are useful for:

* Database files.
* Application uploads.
* Persistent configuration.
* Shared application data.

### 🖆 Bind Mounts

Bind mounts connect a specific host filesystem path to a path inside a container.

Example:

```bash
docker run -d \
  --name web \
  -v /srv/web-data:/usr/share/nginx/html \
  nginx
```

### 🖆 tmpfs Mounts

A tmpfs mount stores temporary data in memory rather than persistent disk storage.

It is useful for temporary files and data that should not persist after the container stops.

### 🖆 Storage Comparison

| Storage Type | Location | Persistence |
|---|---|---|
| Writable layer | Container filesystem | Until container removal |
| Volume | Container-managed storage | Independent of container lifecycle |
| Bind mount | Host filesystem path | Independent of container lifecycle |
| tmpfs | Memory-backed filesystem | Temporary |

# 🗁 Container Lifecycle

A container typically moves through several lifecycle states.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Running
    Running --> Paused
    Paused --> Running
    Running --> Stopped
    Stopped --> Running
    Running --> Deleted
    Stopped --> Deleted
    Created --> Deleted
    Deleted --> [*]
```

### 🖆 Created

The container configuration has been prepared, but its main process has not started.

### 🖆 Running

The container's main process is executing.

### 🖆 Paused

The container's processes are temporarily frozen.

### 🖆 Stopped

The container's main process has exited or the container has been stopped.

### 🖆 Deleted

The container instance has been removed.

The image and separately managed volumes may remain.

# 🗁 Docker Fundamentals

Docker is one of the most widely used container platforms.

### 🖆 Install and Verify Docker

On a supported Linux distribution, install Docker Engine using the official installation instructions for that distribution.

Verify the installation:

```bash
docker --version
```

Check Docker Engine:

```bash
docker info
```

Check whether the Docker service is running:

```bash
systemctl status docker
```

### 🖆 Download an Image

```bash
docker pull nginx
```

### 🖆 List Images

```bash
docker images
```

### 🖆 Run a Container

```bash
docker run -d --name web-server -p 8080:80 nginx
```

### 🖆 List Running Containers

```bash
docker ps
```

### 🖆 List All Containers

```bash
docker ps -a
```

### 🖆 Stop a Container

```bash
docker stop web-server
```

### 🖆 Start a Container

```bash
docker start web-server
```

### 🖆 Restart a Container

```bash
docker restart web-server
```

### 🖆 Remove a Container

```bash
docker rm web-server
```

### 🖆 Remove an Image

```bash
docker rmi nginx
```

An image cannot normally be removed while a container still references it.

# 🗁 Dockerfile

A Dockerfile is a text file containing instructions for building a container image.

It describes the base image, application files, dependencies, configuration, and startup command.

### 🖆 Example Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install --omit=dev

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

### 🖆 Common Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| FROM | Defines the base image |
| WORKDIR | Sets the working directory |
| COPY | Copies files into the image |
| ADD | Copies files and supports additional extraction features |
| RUN | Executes commands during image building |
| ENV | Defines environment variables |
| ARG | Defines build-time variables |
| EXPOSE | Documents the intended container port |
| USER | Sets the process user |
| ENTRYPOINT | Defines the main executable |
| CMD | Defines the default command or arguments |

### 🖆 Build an Image

```bash
docker build -t my-node-app .
```

### 🖆 Run the Image

```bash
docker run -d \
  --name node-app \
  -p 3000:3000 \
  my-node-app
```

# 🗁 Docker Compose

Docker Compose defines and manages multi-container applications using a YAML configuration file.

It is useful when an application requires multiple services such as:

* Web servers.
* Application servers.
* Databases.
* Caches.
* Message brokers.

### 🖆 Example Compose File

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    depends_on:
      - app

  app:
    image: node:22-alpine
    working_dir: /app
    command: node server.js
    volumes:
      - ./app:/app

  database:
    image: postgres:17
    environment:
      POSTGRES_DB: application
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: change-this-password
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

This example demonstrates service definitions and volume configuration. A production deployment should use securely managed credentials and a complete application configuration.

### 🖆 Start Services

```bash
docker compose up -d
```

### 🖆 List Services

```bash
docker compose ps
```

### 🖆 View Logs

```bash
docker compose logs
```

### 🖆 Stop Services

```bash
docker compose down
```

# 🗁 Container Orchestration

Container orchestration automates the deployment and management of containers across infrastructure.

It handles tasks such as:

* Scheduling containers.
* Scaling workloads.
* Service discovery.
* Load balancing.
* Health monitoring.
* Rolling updates.
* Failure recovery.
* Configuration management.

### 🖆 Kubernetes

Kubernetes is a container orchestration platform used to manage containerized workloads across clusters.

Important Kubernetes concepts include:

* Cluster.
* Node.
* Pod.
* Deployment.
* Service.
* Namespace.
* ConfigMap.
* Secret.
* PersistentVolume.
* PersistentVolumeClaim.

A Kubernetes Pod is the smallest deployable unit in the platform and can contain one or more closely related containers.

### 🖆 Container Orchestration Architecture

```mermaid
flowchart TD
    A[Control Plane] --> B[Worker Node 1]
    A --> C[Worker Node 2]

    B --> D[Pod 1]
    B --> E[Pod 2]

    C --> F[Pod 3]
    C --> G[Pod 4]

    D --> H[Container]
    E --> I[Container]
    F --> J[Container]
    G --> K[Container]
```

# 🗁 Container Security

Containers share the host kernel, making kernel security an important part of container isolation.

### 🖆 Image Security

* Use trusted image sources.
* Prefer official or verified images.
* Pin image versions or digests where appropriate.
* Scan images for vulnerabilities.
* Remove unnecessary packages.
* Rebuild images regularly.

### 🖆 Runtime Security

* Avoid privileged containers unless necessary.
* Run processes as non-root users.
* Drop unnecessary Linux capabilities.
* Apply seccomp profiles.
* Use SELinux or AppArmor where appropriate.
* Apply CPU and memory limits.
* Restrict container access to host resources.

### 🖆 Network Security

* Expose only required ports.
* Use dedicated container networks.
* Restrict inter-container communication.
* Apply host firewall rules.
* Avoid exposing container management interfaces.

### 🖆 Secrets Management

Do not store sensitive credentials directly in Dockerfiles or public image layers.

Use appropriate secret management mechanisms and restrict access to credentials.

# 🗁 Containers and Virtualization

Containers and VMs can work together.

A common infrastructure design runs containers inside virtual machines.

```mermaid
flowchart TD
    A[Physical Hardware] --> B[Hypervisor]
    B --> C[Linux Virtual Machine]
    B --> D[Windows Virtual Machine]

    C --> E[Linux Kernel]
    E --> F[Container Runtime]

    F --> G[Web Container]
    F --> H[Database Container]
    F --> I[Cache Container]

    D --> J[Windows Applications]
```

This architecture provides VM-level infrastructure isolation while using containers for application deployment inside the guest operating system.

# 🗁 Practical Laboratory

### 🖆 Lab: Run an Nginx Container

Download the image:

```bash
docker pull nginx:alpine
```

Start a container:

```bash
docker run -d \
  --name nginx-lab \
  -p 8080:80 \
  nginx:alpine
```

Verify the container:

```bash
docker ps
```

Test the web server:

```bash
curl http://localhost:8080
```

View container logs:

```bash
docker logs nginx-lab
```

Inspect container configuration:

```bash
docker inspect nginx-lab
```

Open an interactive shell if the image includes one:

```bash
docker exec -it nginx-lab sh
```

Stop the container:

```bash
docker stop nginx-lab
```

Remove the container:

```bash
docker rm nginx-lab
```

### 🖆 Lab: Build a Custom Container Image

Create a project directory:

```bash
mkdir container-lab
cd container-lab
```

Create an `index.html` file:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Container Lab</title>
</head>
<body>
    <h1>Hello from a Docker Container!</h1>
</body>
</html>
```

Create a `Dockerfile`:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

Build the image:

```bash
docker build -t container-lab .
```

Run the container:

```bash
docker run -d \
  --name container-lab-web \
  -p 8080:80 \
  container-lab
```

Test the application:

```bash
curl http://localhost:8080
```

### 🖆 Lab: Inspect Container Resource Usage

Display live resource statistics:

```bash
docker stats
```

Display a container's processes:

```bash
docker top container-lab-web
```

Inspect resource configuration:

```bash
docker inspect container-lab-web
```

# 🗁 Troubleshooting

### 🖆 Container Exits Immediately

Investigate:

* Main process configuration.
* Application errors.
* Missing dependencies.
* Invalid startup commands.
* Container logs.

```bash
docker logs container-name
```

### 🖆 Image Pull Fails

Investigate:

* Network connectivity.
* Registry availability.
* Image name and tag.
* Authentication requirements.
* Rate limits.

### 🖆 Port Is Already in Use

Identify the process listening on a port:

```bash
sudo ss -lntp
```

Choose another host port when starting the container.

### 🖆 Container Cannot Access Files

Investigate:

* Volume mount paths.
* File ownership.
* File permissions.
* Container user.
* SELinux or AppArmor policies.

### 🖆 Container Uses Too Much Memory

Inspect resource consumption:

```bash
docker stats
```

Configure a memory limit when starting a container:

```bash
docker run -d \
  --name limited-app \
  --memory 512m \
  nginx:alpine
```

### 🖆 Container Cannot Resolve DNS

Investigate:

* Container network configuration.
* DNS server availability.
* Host network settings.
* Firewall rules.
* Docker daemon DNS configuration.

# 🗁 Best Practices

* Use minimal and trusted base images.
* Build images using reproducible Dockerfiles.
* Avoid unnecessary packages.
* Run containers as non-root users.
* Use resource limits.
* Store persistent data in volumes.
* Keep application data outside disposable container layers.
* Use health checks for long-running services.
* Apply image vulnerability scanning.
* Avoid embedding secrets in images.
* Monitor container logs and resource usage.
* Use orchestration for complex distributed workloads.

# 🗁 Completion Criteria

You should be able to:

* Explain containers and OS-level virtualization.
* Compare containers with virtual machines.
* Understand Linux namespaces and cgroups.
* Describe container runtimes.
* Explain container images and layered filesystems.
* Understand container networking and storage.
* Manage container lifecycle operations.
* Build images using Dockerfiles.
* Run multi-container applications with Docker Compose.
* Understand container orchestration and Kubernetes.
* Apply basic container security practices.
* Troubleshoot common container problems.
