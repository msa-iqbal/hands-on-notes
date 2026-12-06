# Docker

Docker is a platform for developing, shipping, and running applications inside containers.

Containers package an application with its required dependencies, libraries, runtime, and configuration so that it can run consistently across different environments.

Docker is widely used in modern DevOps workflows because it simplifies application deployment, improves portability, and supports automated CI/CD pipelines.

This section covers Docker fundamentals, images, containers, volumes, networking, Docker Compose, registries, and container security.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Understand containerization and its benefits.
* Explain Docker architecture and its components.
* Install and configure Docker.
* Work with Docker CLI commands.
* Build and manage Docker images.
* Create, run, and manage containers.
* Manage persistent container data.
* Configure container networking.
* Define multi-container applications with Docker Compose.
* Work with container registries.
* Apply Docker security best practices.

# 🗁 Docker Learning Roadmap

```mermaid
flowchart TD
    A["Docker"] --> B["01. Basics"]
    A --> C["02. Images"]
    A --> D["03. Containers"]
    A --> E["04. Volumes"]
    A --> F["05. Networks"]
    A --> G["06. Compose"]
    A --> H["07. Registry"]
    A --> I["08. Security"]

    B --> B1["Concepts and Architecture"]
    C --> C1["Dockerfiles and Image Building"]
    D --> D1["Lifecycle and Management"]
    E --> E1["Persistent Storage"]
    F --> F1["Container Communication"]
    G --> G1["Multi-Container Applications"]
    H --> H1["Image Distribution"]
    I --> I1["Secure Container Operations"]
```

# 🗁 Prerequisites

Before learning Docker, you should understand:

* Basic Linux commands.
* File systems and directory structures.
* Processes and environment variables.
* Networking fundamentals.
* Application development concepts.
* Basic command-line operations.
* Git and version control fundamentals.

Knowledge of Linux is particularly useful because Linux containers rely on operating-system-level isolation mechanisms.

# 🗁 What Is Docker?

Docker is a containerization platform that provides tools for building, distributing, and running containerized applications.

A Docker container includes an application and the dependencies needed to execute it.

For example, a Node.js application may require:

* Node.js runtime.
* Application source code.
* NPM dependencies.
* Environment configuration.
* Startup command.

Docker packages these components into an image that can be used to create containers.

### 🖆 Traditional Application Deployment

In traditional deployment, applications are installed directly onto a server or virtual machine.

Different applications may require different runtime versions and system dependencies.

This can create conflicts between applications.

### 🖆 Container-Based Deployment

With Docker, applications run in isolated containers while sharing the host operating system kernel.

```mermaid
flowchart TD
    A["Physical or Virtual Server"] --> B["Host Operating System"]
    B --> C["Container Runtime"]
    C --> D["Application Container"]
    C --> E["Database Container"]
    C --> F["Worker Container"]
```

Each container has its own isolated execution environment.

# 🗁 Benefits of Docker

| Benefit | Description |
|---|---|
| Portability | Containers can run across compatible environments. |
| Consistency | Applications use predictable dependencies and configurations. |
| Isolation | Applications have separated execution environments. |
| Efficiency | Containers generally use fewer resources than full virtual machines. |
| Scalability | Containerized workloads can be replicated and orchestrated. |
| Automation | Containers integrate naturally with CI/CD pipelines. |
| Versioning | Images can be tagged and distributed as versioned artifacts. |
| Faster Deployment | Containers can be created and started quickly. |

# 🗁 Docker Use Cases

Docker is commonly used for:

### 🖆 Development Environments

Developers can run consistent application environments without manually installing every dependency.

### 🖆 Microservices

Each microservice can be packaged and deployed independently.

### 🖆 CI/CD Pipelines

Build systems can use containers to execute tests, compile applications, and generate deployment artifacts.

### 🖆 Application Deployment

Applications can be deployed consistently across development, staging, and production.

### 🖆 Testing

Temporary containers can provide isolated environments for automated testing.

### 🖆 Local Infrastructure

Developers can run supporting services such as PostgreSQL, Redis, MongoDB, and message brokers locally.

# 🗁 Docker Architecture Overview

Docker uses a client-server architecture.

Its major components include:

* Docker Client.
* Docker Daemon.
* Docker Engine API.
* Docker Images.
* Docker Containers.
* Docker Registries.

```mermaid
flowchart TD
    A["Docker Client"] -->|"Docker CLI / API"| B["Docker Daemon"]
    B --> C["Images"]
    B --> D["Containers"]
    B --> E["Networks"]
    B --> F["Volumes"]
    B <-->|"Pull / Push"| G["Docker Registry"]
```

The Docker client communicates with the Docker daemon to perform container-management operations.

The daemon manages Docker objects such as images, containers, networks, and volumes.

# 🗁 Docker Components

### 🖆 Docker Client

The Docker client is the interface used to interact with Docker.

The command-line interface is commonly invoked through:

```bash
docker
```

Examples:

```bash
docker version
docker info
docker ps
docker images
docker run hello-world
```

### 🖆 Docker Daemon

The Docker daemon is responsible for managing Docker resources.

On Linux, the daemon commonly runs as:

```text
dockerd
```

It handles operations such as:

* Building images.
* Creating containers.
* Starting and stopping containers.
* Managing networks.
* Managing volumes.
* Communicating with registries.

### 🖆 Docker Engine

Docker Engine is the core technology responsible for building and running containers.

It includes the Docker daemon, APIs, and associated components.

### 🖆 Docker Registry

A Docker registry stores and distributes container images.

Examples include:

* Docker Hub.
* GitHub Container Registry.
* Amazon Elastic Container Registry.
* Google Artifact Registry.
* Azure Container Registry.
* Private self-hosted registries.

### 🖆 Docker Image

A Docker image is an immutable, versioned template used to create containers.

It contains application files, dependencies, metadata, and configuration.

### 🖆 Docker Container

A Docker container is a running or stopped instance created from an image.

Multiple containers can be created from the same image.

# 🗁 Docker and Virtual Machines

Docker containers and virtual machines provide isolation, but they use different architectures.

<text weight="medium">Virtual machine architecture</text>

```mermaid
flowchart TD
    A["Physical Hardware"] --> B["Host Operating System"]
    B --> C["Hypervisor"]
    C --> D["Virtual Machine 1"]
    C --> E["Virtual Machine 2"]
    D --> F["Guest OS"]
    E --> G["Guest OS"]
    F --> H["Application"]
    G --> I["Application"]
```

<text weight="medium">Container architecture</text>

```mermaid
flowchart TD
    A["Physical Hardware"] --> B["Host Operating System"]
    B --> C["Container Runtime"]
    C --> D["Container 1"]
    C --> E["Container 2"]
    D --> F["Application"]
    E --> G["Application"]
```

| Feature | Containers | Virtual Machines |
|---|---|---|
| Architecture | Share host kernel | Run separate guest operating systems |
| Startup | Generally faster | Generally slower |
| Resource Usage | Usually lower | Usually higher |
| Isolation | Operating-system-level | Hardware virtualization |
| Portability | High across compatible container environments | High across compatible hypervisors |
| Operating System | Uses compatible host kernel | Can run a different guest OS |
| Typical Use | Application packaging and deployment | Full operating-system virtualization |

Containers are lightweight, but virtual machines generally provide a stronger operating-system boundary.

# 🗁 Docker and Containerization Technologies

Docker is an ecosystem of tools and technologies rather than a single isolated runtime.

Important related technologies include:

| Technology | Purpose |
|---|---|
| OCI | Defines open container image and runtime specifications. |
| containerd | Container runtime used to manage container lifecycle operations. |
| runc | Low-level container runtime commonly used by containerd. |
| BuildKit | Modern image-building backend. |
| Docker Compose | Defines and manages multi-container applications. |
| Docker Desktop | Desktop application for running Docker development environments. |

Understanding these components helps explain how Docker interacts with the broader container ecosystem.

# 🗁 Docker Learning Structure

The remaining chapters are organized into the following areas:

| Section | Main Topics |
|---|---|
| Basics | Concepts, installation, CLI, architecture |
| Images | Images, Dockerfiles, layers, build context, cache, multi-stage builds |
| Containers | Lifecycle, commands, environment variables, resources, health checks |
| Volumes | Persistent storage, bind mounts, named volumes, backups |
| Networks | Bridge, host, DNS, service discovery |
| Compose | Compose files, services, networks, volumes, environments |
| Registry | Registries, push, pull, private registries, tagging |
| Security | Container security, image security, secrets, rootless containers |

# 🗁 Practical Exercise

Prepare your development environment for Docker.

1. Identify your operating system.
2. Check whether hardware virtualization is available.
3. Learn the difference between a Docker image and a container.
4. Install Docker using the appropriate installation guide for your operating system.
5. Verify Docker installation using `docker version`.
6. Run the official `hello-world` container.
7. Inspect the downloaded image using `docker images`.
8. Inspect the container using `docker ps -a`.

# 🗁 Key Takeaways

* Docker is a platform for building, distributing, and running containers.
* Containers package applications and their dependencies.
* Docker uses a client-server architecture.
* Docker images are templates used to create containers.
* Docker containers provide isolated application environments.
* Containers share the host operating system kernel.
* Docker integrates with CI/CD, microservices, and modern deployment workflows.
* Docker technologies include Docker Engine, containerd, BuildKit, and Docker Compose.
