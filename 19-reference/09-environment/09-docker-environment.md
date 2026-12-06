# Docker Environment

Docker is a platform for developing, packaging, distributing, and running applications in containers.

A Docker development environment provides the tools and configuration required to build images, run containers, manage networks and volumes, configure application environments, and integrate container workflows into software development and deployment pipelines.

Docker helps developers maintain consistent application environments across local machines, testing systems, and production infrastructure.

# 🗁 Docker Environment Overview

A typical Docker development environment consists of:

| Component | Description |
|---|---|
| Docker Engine | Core container runtime and management platform |
| Docker CLI | Command-line interface for Docker |
| Docker Desktop | Desktop application for managing Docker environments |
| Docker Daemon | Background service responsible for Docker operations |
| Docker Client | Communicates with the Docker daemon or API endpoint |
| Docker Images | Templates used to create containers |
| Docker Containers | Running or stopped instances of images |
| Dockerfile | Instructions for building an image |
| Docker Compose | Tool for defining and managing multi-container applications |
| Docker Registry | Repository for storing and distributing images |
| Docker Hub | Public container image registry |
| Docker Volumes | Persistent storage managed by Docker |
| Docker Networks | Communication infrastructure for containers |
| `.dockerignore` | Excludes files from the build context |
| `compose.yaml` | Docker Compose application configuration |

# 🗁 Docker Architecture

Docker uses a client-server architecture.

The Docker CLI sends requests to the Docker daemon through the Docker Engine API. The daemon manages images, containers, networks, and volumes.

```mermaid
flowchart TD
    A["Developer"] --> B["Docker CLI"]
    B --> C["Docker Engine API"]
    C --> D["Docker Daemon"]
    D --> E["Images"]
    D --> F["Containers"]
    D --> G["Networks"]
    D --> H["Volumes"]
    D --> I["Build System"]
    I --> J["Dockerfile"]
    J --> E
```

Important architecture components:

| Component | Responsibility |
|---|---|
| Docker Client | Sends commands and API requests |
| Docker Daemon | Manages Docker objects |
| Docker Engine API | Provides communication between clients and the daemon |
| Container Runtime | Creates and runs containers |
| BuildKit | Builds container images |
| Registry | Stores and distributes images |

Docker Engine commonly uses containerd and lower-level runtime components to manage container execution.

# 🗁 Checking Docker Installation

Check whether Docker is installed:

```bash
docker --version
```

Display detailed Docker client and server information:

```bash
docker version
```

Display Docker environment information:

```bash
docker info
```

Check Docker Compose:

```bash
docker compose version
```

Check Docker Buildx:

```bash
docker buildx version
```

Display Docker CLI help:

```bash
docker --help
```

Check the Docker daemon status on Linux systems using systemd:

```bash
sudo systemctl status docker
```

Check whether Docker is responding:

```bash
docker info
```

A successful client installation does not necessarily mean the Docker daemon is running or accessible.

# 🗁 Installing Docker

Docker can be installed using Docker Engine packages, Docker Desktop, or supported operating-system package managers.

Official documentation:

<https://docs.docker.com/get-started/get-docker/>

### 🖆 Linux Installation

Docker Engine is available for several Linux distributions.

For Ubuntu, follow the official Docker Engine installation guide:

<https://docs.docker.com/engine/install/ubuntu/>

The repository-based installation generally involves:

```bash
sudo apt update
sudo apt install ca-certificates curl
```

Create the keyring directory:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's official repository signing key:

```bash
sudo curl -fsSL \
    https://download.docker.com/linux/ubuntu/gpg \
    -o /etc/apt/keyrings/docker.asc
```

Set appropriate permissions:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the Docker repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" |
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Update package information:

```bash
sudo apt update
```

Install Docker Engine and related plugins:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io \
    docker-buildx-plugin docker-compose-plugin
```

Start Docker:

```bash
sudo systemctl enable --now docker
```

Verify:

```bash
sudo docker run hello-world
```

Installation commands and package availability may vary by Ubuntu release and architecture.

### 🖆 macOS Installation

Docker Desktop provides a graphical interface and Docker Engine integration for macOS.

Download:

<https://docs.docker.com/desktop/setup/install/mac-install/>

Alternatively, install using Homebrew:

```bash
brew install --cask docker
```

Launch Docker Desktop and wait for the engine to become ready.

Verify:

```bash
docker --version
docker info
docker compose version
```

Docker Desktop supports both Apple Silicon and Intel-based Macs through appropriate installation packages.

### 🖆 Windows Installation

Docker Desktop is the common Docker development environment for Windows.

Official installation guide:

<https://docs.docker.com/desktop/setup/install/windows-install/>

Docker Desktop generally uses the Windows Subsystem for Linux 2 (WSL 2) backend where supported.

Check WSL:

```powershell
wsl --version
```

Update WSL:

```powershell
wsl --update
```

List installed WSL distributions:

```powershell
wsl --list --verbose
```

Install Docker Desktop using Windows Package Manager:

```powershell
winget install Docker.DockerDesktop
```

Launch Docker Desktop and verify:

```powershell
docker --version
docker info
docker compose version
```

Docker Desktop requires the appropriate Windows edition, virtualization support, and system configuration.

# 🗁 Docker Daemon Management

On Linux systems using systemd, Docker Engine is commonly managed through `systemctl`.

Start Docker:

```bash
sudo systemctl start docker
```

Stop Docker:

```bash
sudo systemctl stop docker
```

Restart Docker:

```bash
sudo systemctl restart docker
```

Enable Docker at system startup:

```bash
sudo systemctl enable docker
```

Enable and start Docker:

```bash
sudo systemctl enable --now docker
```

Disable automatic startup:

```bash
sudo systemctl disable docker
```

Check Docker service status:

```bash
sudo systemctl status docker
```

View Docker service logs:

```bash
sudo journalctl -u docker
```

Follow Docker service logs:

```bash
sudo journalctl -u docker -f
```

Docker Desktop manages its engine through the desktop application rather than the standard Linux system service commands.

# 🗁 Docker Environment Variables

Docker uses environment variables to configure client behavior, daemon connectivity, build settings, and container applications.

Common Docker-related environment variables include:

| Variable | Description |
|---|---|
| `DOCKER_HOST` | Docker daemon endpoint |
| `DOCKER_CONTEXT` | Docker context selection |
| `DOCKER_CONFIG` | Docker CLI configuration directory |
| `DOCKER_CERT_PATH` | Directory containing TLS certificates |
| `DOCKER_TLS_VERIFY` | Enables TLS certificate verification |
| `DOCKER_API_VERSION` | Overrides the Docker API version |
| `DOCKER_BUILDKIT` | Controls BuildKit use in supported build workflows |
| `COMPOSE_FILE` | Compose file selection |
| `COMPOSE_PROJECT_NAME` | Compose project name |
| `COMPOSE_PROFILES` | Compose profile selection |

Display environment variables:

Linux and macOS:

```bash
env | grep -E '^(DOCKER|COMPOSE)_'
```

Windows PowerShell:

```powershell
Get-ChildItem Env: |
    Where-Object { $_.Name -match '^(DOCKER|COMPOSE)_' }
```

Set the Docker daemon endpoint temporarily:

Linux and macOS:

```bash
export DOCKER_HOST="unix:///var/run/docker.sock"
```

Windows PowerShell:

```powershell
$env:DOCKER_HOST = "npipe:////./pipe/docker_engine"
```

The endpoint depends on the Docker installation and connection method.

Display the active Docker context:

```bash
docker context show
```

# 🗁 Docker CLI Configuration

Docker CLI configuration is commonly stored in:

```text
~/.docker/config.json
```

On Windows, the default location is:

```text
%USERPROFILE%\.docker\config.json
```

Display the Docker configuration directory:

```bash
docker info
```

List Docker contexts:

```bash
docker context ls
```

Display the active context:

```bash
docker context show
```

Inspect a context:

```bash
docker context inspect default
```

Create a context:

```bash
docker context create my-docker-context \
    --docker "host=unix:///var/run/docker.sock"
```

Switch contexts:

```bash
docker context use my-docker-context
```

Return to the default context:

```bash
docker context use default
```

Remove a context:

```bash
docker context rm my-docker-context
```

A Docker context identifies a Docker endpoint and related connection configuration. Context switching is useful when working with local and remote Docker environments.

# 🗁 Docker Images

Docker images contain the filesystem and metadata required to create containers.

Check available images:

```bash
docker images
```

List all images:

```bash
docker image ls
```

Pull an image:

```bash
docker pull nginx:latest
```

Pull a specific version:

```bash
docker pull nginx:1.27
```

Inspect an image:

```bash
docker image inspect nginx:latest
```

Display image history:

```bash
docker history nginx:latest
```

Remove an image:

```bash
docker image rm nginx:latest
```

Remove unused images:

```bash
docker image prune
```

Remove all unused images, including unreferenced tagged images:

```bash
docker image prune -a
```

Search Docker Hub:

```bash
docker search nginx
```

Image tags should be selected deliberately. Avoid depending on `latest` for reproducible deployments.

# 🗁 Docker Containers

Containers are isolated processes created from Docker images.

Run a container:

```bash
docker run nginx
```

Run a container in detached mode:

```bash
docker run -d nginx
```

Assign a container name:

```bash
docker run -d --name web-server nginx
```

Publish a port:

```bash
docker run -d \
    --name web-server \
    -p 8080:80 \
    nginx
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Display container details:

```bash
docker inspect web-server
```

Display container logs:

```bash
docker logs web-server
```

Follow logs:

```bash
docker logs -f web-server
```

Execute a command inside a running container:

```bash
docker exec -it web-server sh
```

Stop a container:

```bash
docker stop web-server
```

Start a stopped container:

```bash
docker start web-server
```

Restart a container:

```bash
docker restart web-server
```

Remove a stopped container:

```bash
docker rm web-server
```

Remove a running container:

```bash
docker rm -f web-server
```

# 🗁 Dockerfile Configuration

A Dockerfile contains instructions for building a Docker image.

Example:

```dockerfile
FROM python:3.13-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["python", "main.py"]
```

Build the image:

```bash
docker build -t my-python-app .
```

Build with a specific Dockerfile:

```bash
docker build -f Dockerfile.dev -t my-python-app:dev .
```

Build with a custom tag:

```bash
docker build -t my-python-app:1.0.0 .
```

Run the image:

```bash
docker run --rm my-python-app
```

Important Dockerfile instructions:

| Instruction | Purpose |
|---|---|
| `FROM` | Defines the base image |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files into the image |
| `ADD` | Copies files and supports additional source handling |
| `RUN` | Executes commands during image building |
| `ENV` | Defines image environment variables |
| `ARG` | Defines build-time arguments |
| `EXPOSE` | Documents intended container ports |
| `USER` | Sets the runtime user |
| `ENTRYPOINT` | Defines the primary executable |
| `CMD` | Provides default command or arguments |
| `HEALTHCHECK` | Defines container health-check behavior |

# 🗁 Docker Build Context

The build context is the set of files available to the Docker build process.

Build using the current directory:

```bash
docker build -t my-app .
```

Build using a different context directory:

```bash
docker build -t my-app ./app
```

Use a `.dockerignore` file to exclude unnecessary files.

Example:

```dockerignore
.git
.gitignore
node_modules
.venv
__pycache__
*.pyc
.env
.env.*
!.env.example
coverage
dist
build
```

The `.dockerignore` file reduces the build context size and helps prevent unnecessary or sensitive files from being included in the build.

Do not assume `.gitignore` rules automatically apply to Docker builds.

# 🗁 Docker Volumes and Storage

Docker supports several storage mechanisms.

Common types:

| Storage Type | Description |
|---|---|
| Named Volume | Docker-managed persistent storage |
| Bind Mount | Maps a host filesystem path into a container |
| tmpfs Mount | Stores temporary data in memory on supported Linux environments |
| Container Writable Layer | Stores changes in the container's writable layer |

List volumes:

```bash
docker volume ls
```

Create a named volume:

```bash
docker volume create app-data
```

Inspect a volume:

```bash
docker volume inspect app-data
```

Mount a named volume:

```bash
docker run -d \
    --name database \
    -v app-data:/var/lib/mysql \
    mysql:8
```

Mount a host directory:

```bash
docker run -d \
    --name web \
    --mount type=bind,source="$(pwd)/html",target=/usr/share/nginx/html,readonly \
    nginx
```

Remove a volume:

```bash
docker volume rm app-data
```

Remove unused volumes:

```bash
docker volume prune
```

Persistent data should be stored in volumes or appropriate external storage rather than relying on container writable layers.

# 🗁 Docker Networking

Docker networking allows containers to communicate with one another and with external systems.

List networks:

```bash
docker network ls
```

Create a bridge network:

```bash
docker network create app-network
```

Inspect a network:

```bash
docker network inspect app-network
```

Run a container on a network:

```bash
docker run -d \
    --name app \
    --network app-network \
    nginx
```

Connect an existing container:

```bash
docker network connect app-network app
```

Disconnect a container:

```bash
docker network disconnect app-network app
```

Remove a network:

```bash
docker network rm app-network
```

Common Docker network drivers:

| Driver | Purpose |
|---|---|
| `bridge` | Communication between containers on a Docker host |
| `host` | Uses the host network namespace on supported platforms |
| `none` | Disables normal container networking |
| `overlay` | Connects containers across Docker hosts |
| `macvlan` | Assigns containers MAC addresses on a physical network |

# 🗁 Docker Compose Configuration

Docker Compose defines and manages multi-container applications using a YAML configuration file.

A common filename is:

```text
compose.yaml
```

Example:

```yaml
services:
  web:
    image: nginx:stable
    container_name: web
    ports:
      - "8080:80"
    restart: unless-stopped

  database:
    image: postgres:17
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

Create a `.env` file:

```dotenv
POSTGRES_PASSWORD=replace-with-a-local-development-secret
```

Start the application:

```bash
docker compose up
```

Start in detached mode:

```bash
docker compose up -d
```

List services:

```bash
docker compose ps
```

Display logs:

```bash
docker compose logs
```

Follow logs:

```bash
docker compose logs -f
```

Stop services:

```bash
docker compose stop
```

Stop and remove containers and networks:

```bash
docker compose down
```

Stop and remove containers, networks, and named volumes declared in the Compose file:

```bash
docker compose down --volumes
```

The final command deletes persistent data stored in those named volumes. Use it only when that data is no longer required.

# 🗁 Docker Registry

A Docker registry stores and distributes container images.

Common registries include:

| Registry | Description |
|---|---|
| Docker Hub | Public and private image registry |
| GitHub Container Registry | Container registry integrated with GitHub |
| Amazon ECR | Amazon Elastic Container Registry |
| Google Artifact Registry | Google Cloud artifact and container registry |
| Azure Container Registry | Microsoft Azure container registry |
| Harbor | Self-hosted container registry |

Log in to Docker Hub:

```bash
docker login
```

Log in to a registry:

```bash
docker login registry.example.com
```

Tag an image:

```bash
docker tag my-app:1.0.0 registry.example.com/team/my-app:1.0.0
```

Push an image:

```bash
docker push registry.example.com/team/my-app:1.0.0
```

Pull an image:

```bash
docker pull registry.example.com/team/my-app:1.0.0
```

Log out:

```bash
docker logout
```

Use secure authentication methods such as access tokens or credential helpers. Avoid storing registry passwords directly in shell history or source code.

# 🗁 Docker Resource Configuration

Docker containers can be configured with CPU and memory limits.

Set a memory limit:

```bash
docker run -d \
    --memory=512m \
    nginx
```

Set a CPU limit:

```bash
docker run -d \
    --cpus=1.5 \
    nginx
```

Set CPU and memory limits together:

```bash
docker run -d \
    --memory=512m \
    --cpus=1.5 \
    nginx
```

Display resource usage:

```bash
docker stats
```

Display resource usage for all containers:

```bash
docker stats --all
```

Inspect container resource configuration:

```bash
docker inspect web-server
```

Resource limits help prevent a single container from consuming excessive host resources.

# 🗁 Docker Security Configuration

Docker security depends on correct configuration of the daemon, images, containers, networks, and host operating system.

Important security practices:

* Use trusted base images.
* Prefer minimal images.
* Run applications as non-root users where possible.
* Avoid privileged containers unless required.
* Limit container capabilities.
* Apply CPU and memory limits.
* Use read-only filesystems when practical.
* Store sensitive data in dedicated secret-management systems.
* Avoid embedding secrets in Dockerfiles or image layers.
* Keep Docker Engine and images updated.
* Scan images for known vulnerabilities.
* Restrict access to the Docker daemon.
* Avoid exposing the Docker API without appropriate authentication and transport security.
* Use dedicated networks to isolate application components.

Run a container as a non-root user when the image supports it:

```bash
docker run --user 1000:1000 my-app
```

Use a read-only root filesystem:

```bash
docker run --read-only nginx
```

Drop unnecessary Linux capabilities:

```bash
docker run \
    --cap-drop=ALL \
    --cap-add=NET_BIND_SERVICE \
    nginx
```

Limit process count:

```bash
docker run --pids-limit=100 nginx
```

Inspect image metadata:

```bash
docker image inspect nginx:latest
```

# 🗁 Docker Health Checks

Health checks allow Docker to monitor whether a containerized application is functioning correctly.

Example Dockerfile:

```dockerfile
FROM nginx:stable

HEALTHCHECK --interval=30s \
    --timeout=5s \
    --start-period=10s \
    --retries=3 \
    CMD nginx -t || exit 1
```

Inspect container health:

```bash
docker inspect --format='{{.State.Health.Status}}' web-server
```

Display health-check logs:

```bash
docker inspect --format='{{json .State.Health}}' web-server
```

A health check reports the container's health status. It does not automatically repair the application or guarantee that external dependencies are available.

# 🗁 Docker Development Environment Structure

A typical Docker-enabled application project may use this structure:

```text
my-project/
├── src/
├── tests/
├── docker/
│   ├── nginx/
│   │   └── default.conf
│   └── database/
├── Dockerfile
├── Dockerfile.dev
├── compose.yaml
├── .dockerignore
├── .env.example
├── .gitignore
└── README.md
```

Common configuration files:

| File | Purpose |
|---|---|
| `Dockerfile` | Production image instructions |
| `Dockerfile.dev` | Development image instructions |
| `compose.yaml` | Multi-container application configuration |
| `.dockerignore` | Build-context exclusions |
| `.env` | Local environment configuration |
| `.env.example` | Example environment variables |
| `.gitignore` | Git exclusions |

Do not commit real `.env` files containing secrets.

# 🗁 Docker Development Workflow

A common Docker development workflow involves:

```mermaid
flowchart TD
    A["Write Application Code"] --> B["Create Dockerfile"]
    B --> C["Configure .dockerignore"]
    C --> D["Build Docker Image"]
    D --> E["Run Container"]
    E --> F["Test Application"]
    F --> G{"Tests Passed?"}
    G -->|No| A
    G -->|Yes| H["Tag Image"]
    H --> I["Push to Registry"]
    I --> J["Deploy Image"]
```

Typical commands:

```bash
docker build -t my-app:dev .
```

Run the application:

```bash
docker run --rm -p 8080:8080 my-app:dev
```

Check running containers:

```bash
docker ps
```

Inspect logs:

```bash
docker logs -f <container-name>
```

Stop the container:

```bash
docker stop <container-name>
```

Tag the image:

```bash
docker tag my-app:dev my-app:1.0.0
```

Push the image to a registry after authenticating:

```bash
docker push registry.example.com/team/my-app:1.0.0
```

# 🗁 Docker Troubleshooting

### 🖆 Docker Daemon Is Not Running

**Problem:** Docker commands report that the daemon is unavailable.

On Linux:

```bash
sudo systemctl status docker
```

Start Docker:

```bash
sudo systemctl start docker
```

Check logs:

```bash
sudo journalctl -u docker -n 100
```

On Docker Desktop, open the application and verify that the engine has started.

### 🖆 Permission Denied When Running Docker

**Problem:** Docker commands fail with a permission error on Linux.

Try:

```bash
sudo docker ps
```

Inspect socket permissions:

```bash
ls -l /var/run/docker.sock
```

Linux installations may allow users in the `docker` group to access the Docker daemon:

```bash
sudo usermod -aG docker "$USER"
```

Log out and back in for the new group membership to take effect.

Membership in the Docker group grants highly privileged access to the host and should be treated as equivalent to significant administrative privileges.

### 🖆 Docker Command Not Found

**Problem:** The terminal cannot locate the Docker CLI.

Check:

```bash
command -v docker
```

On Windows PowerShell:

```powershell
Get-Command docker
```

Verify Docker installation and PATH configuration. On Docker Desktop, ensure its command-line tools are available to the terminal.

### 🖆 Cannot Connect to Docker Daemon

**Problem:** The Docker client cannot connect to the configured endpoint.

Check:

```bash
docker context ls
docker context show
docker info
```

Inspect the daemon endpoint:

```bash
echo "$DOCKER_HOST"
```

On Windows PowerShell:

```powershell
$env:DOCKER_HOST
```

Check whether an unintended `DOCKER_HOST` or Docker context is selecting the wrong endpoint.

### 🖆 Port Is Already Allocated

**Problem:** Docker cannot publish a host port because another process is using it.

Identify the process on Linux:

```bash
sudo ss -ltnp
```

On macOS:

```bash
lsof -i :8080
```

On Windows PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 8080
```

Choose another host port:

```bash
docker run -d -p 8081:80 nginx
```

### 🖆 Image Pull Fails

**Problem:** Docker cannot download an image.

Check network connectivity:

```bash
docker info
```

Try pulling the image explicitly:

```bash
docker pull nginx:stable
```

Verify:

* Image name and tag.
* Registry availability.
* Authentication requirements.
* Network and DNS configuration.
* Registry rate limits.

### 🖆 Container Exits Immediately

**Problem:** A container starts and then stops.

Check container status:

```bash
docker ps -a
```

Inspect logs:

```bash
docker logs <container-name>
```

Inspect the container configuration:

```bash
docker inspect <container-name>
```

Review the application's startup command and entrypoint.

A container normally stops when its primary process exits.

### 🖆 Docker Disk Usage Is High

**Problem:** Docker consumes excessive disk space.

Check Docker disk usage:

```bash
docker system df
```

Display detailed usage:

```bash
docker system df -v
```

Remove stopped containers:

```bash
docker container prune
```

Remove unused networks:

```bash
docker network prune
```

Remove unused images:

```bash
docker image prune
```

Remove unused build cache:

```bash
docker builder prune
```

Remove unused Docker objects:

```bash
docker system prune
```

Review the resources before using aggressive cleanup commands. Removing volumes can permanently delete application data.

### 🖆 Docker Compose Configuration Error

**Problem:** Compose cannot parse or validate the configuration.

Validate the configuration:

```bash
docker compose config
```

List services:

```bash
docker compose config --services
```

Check service status:

```bash
docker compose ps
```

Inspect logs:

```bash
docker compose logs
```

Verify YAML indentation, environment variable references, image names, volume declarations, and service dependencies.

# 🗁 Best Practices

* Use official installation instructions for the operating system.
* Keep Docker Engine, Docker Desktop, and Compose updated.
* Use versioned image tags instead of relying on `latest`.
* Use small, trusted base images.
* Prefer multi-stage builds for production images.
* Maintain a `.dockerignore` file.
* Avoid storing secrets inside Docker images.
* Run containers with the least required privileges.
* Use non-root application users where possible.
* Configure persistent data with volumes.
* Use dedicated networks for application services.
* Apply appropriate CPU and memory limits.
* Add health checks to important services.
* Use Compose for local multi-container development.
* Use image scanning and dependency auditing.
* Prefer immutable image tags for deployment.
* Monitor container logs and resource consumption.
* Back up important persistent volumes.
* Document required Docker versions and startup commands.
* Avoid granting unnecessary access to the Docker daemon.
* Review cleanup commands before removing persistent resources.

# 🗁 References

* Docker Official Website: <https://www.docker.com/>
* Docker Documentation: <https://docs.docker.com/>
* Docker Engine Installation: <https://docs.docker.com/engine/install/>
* Docker Engine Overview: <https://docs.docker.com/engine/>
* Docker CLI Reference: <https://docs.docker.com/reference/cli/docker/>
* Dockerfile Reference: <https://docs.docker.com/reference/dockerfile/>
* Docker Compose Documentation: <https://docs.docker.com/compose/>
* Docker Build Documentation: <https://docs.docker.com/build/>
* Docker Networking: <https://docs.docker.com/engine/network/>
* Docker Storage: <https://docs.docker.com/engine/storage/>
* Docker Security: <https://docs.docker.com/engine/security/>
* Docker Hub: <https://hub.docker.com/>
* Docker Buildx: <https://docs.docker.com/build/buildx/>
