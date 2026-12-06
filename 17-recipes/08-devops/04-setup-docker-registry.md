# Set Up Docker Registry

A Docker registry is a service used to store, distribute, and manage container images.

Container images are built from Dockerfiles and pushed to a registry. Other systems can then pull those images to run containers.

Docker registries are essential for container-based development and deployment workflows because they provide a centralized location for storing and distributing application images.

Common registry use cases include:

* Storing application images.
* Sharing images between development teams.
* Distributing images across environments.
* Integrating container builds with CI/CD pipelines.
* Managing image versions and tags.
* Storing private application images.
* Supporting production deployments.
* Managing image retention and vulnerability scanning.

This recipe explains how to configure a Docker registry, authenticate users, push and pull images, secure registry access, and integrate registries with Docker-based deployment pipelines.

# 🗁 Learning Objectives

After completing this recipe, you should be able to:

* Understand Docker registry architecture.
* Understand registry repositories and image tags.
* Use Docker Hub.
* Configure a private Docker registry.
* Run a registry using Docker.
* Configure persistent registry storage.
* Configure authentication.
* Enable HTTPS using TLS certificates.
* Push and pull images.
* Configure registry access control.
* Manage image retention and cleanup.
* Integrate a registry with CI/CD pipelines.
* Troubleshoot registry problems.

# 🗁 Prerequisites

* Docker Engine installed.
* Basic Docker and container knowledge.
* Basic Linux command-line knowledge.
* A Docker Hub account or access to a registry service.
* A server or virtual machine for a self-hosted registry.
* Basic knowledge of DNS, networking, and TLS.

# 🗁 Understand Docker Registry

A Docker registry is a service that stores container images and makes them available to Docker clients.

A registry organizes images into repositories. Each repository can contain multiple versions identified by tags.

For example:

```text
registry.example.com/
└── my-team/
    └── my-application/
        ├── latest
        ├── 1.0.0
        ├── 1.1.0
        └── 2.0.0
```

The registry stores image manifests, configuration metadata, and image layers.

# 🗁 Understand Docker Registry Architecture

A registry typically includes:

* Registry API.
* Repository management.
* Image manifests.
* Image layer storage.
* Authentication and authorization.
* Storage backend.
* TLS termination or reverse proxy.

```mermaid
flowchart TD
    A["Developer / CI Pipeline"] --> B["Docker Client"]
    B --> C["Registry API"]
    C --> D["Authentication"]
    C --> E["Repository Management"]
    E --> F["Image Manifests"]
    E --> G["Image Layers"]
    G --> H["Storage Backend"]
    I["Deployment Server"] --> B
```

The Docker client communicates with the registry API to authenticate, push images, and pull images.

# 🗁 Understand Registry Components

**Registry**

The registry is the service responsible for storing and distributing images.

**Repository**

A repository is a collection of related images.

Example:

```text
my-team/backend
my-team/frontend
my-team/worker
```

**Image tag**

A tag identifies a particular image reference.

Example:

```text
my-team/backend:1.0.0
my-team/backend:latest
```

**Image digest**

A digest is a content-derived identifier used to reference an exact image manifest or other content object.

Example:

```text
my-team/backend@sha256:0123456789abcdef...
```

Digests provide immutable references to specific image content.

**Image manifest**

A manifest describes an image's configuration and associated filesystem layers.

**Image layers**

Layers contain filesystem changes that form the container image.

# 🗁 Understand Registry Naming

A Docker image reference commonly follows this structure:

```text
[REGISTRY_HOST[:PORT]/][NAMESPACE/]REPOSITORY[:TAG]
```

Examples:

```text
nginx:latest
docker.io/library/nginx:latest
docker.io/myusername/backend:1.0.0
registry.example.com/my-team/backend:1.0.0
registry.example.com:5000/backend:latest
```

The components represent:

| Component | Example | Description |
|---|---|---|
| Registry | `registry.example.com` | Registry hostname |
| Port | `5000` | Registry port |
| Namespace | `my-team` | Image owner or organization |
| Repository | `backend` | Image repository |
| Tag | `1.0.0` | Image version |

If the registry is omitted, Docker normally uses Docker Hub.

# 🗁 Understand Registry Options

Several registry services are available.

| Registry | Description |
|---|---|
| Docker Hub | Public and private container image registry |
| GitHub Container Registry | Container registry integrated with GitHub |
| Amazon ECR | Container registry integrated with AWS |
| Azure Container Registry | Managed registry service on Azure |
| Google Artifact Registry | Managed artifact and container registry on Google Cloud |
| Harbor | Open-source registry platform with enterprise features |
| Docker Registry | Open-source registry implementation |

Choose a registry based on infrastructure, security, cost, access requirements, and integration needs.

# 🗁 Understand Docker Hub

Docker Hub is a hosted registry service for storing and distributing container images.

It supports:

* Public repositories.
* Private repositories.
* Organizations and teams.
* Access tokens.
* Image tags.
* Automated builds and integrations.
* Image discovery.

Open:

<https://hub.docker.com/>

Create an account if you do not already have one.

# 🗁 Authenticate with Docker Hub

Authenticate using the Docker CLI:

```bash
docker login
```

Docker prompts for the username and password or supported authentication method.

For automation, use a Docker Hub access token instead of an account password.

Create an access token from Docker Hub account security settings.

Authenticate interactively:

```bash
docker login --username YOUR_DOCKERHUB_USERNAME
```

Enter the access token when prompted.

For non-interactive automation, use standard input:

```bash
echo "$DOCKERHUB_TOKEN" | docker login \
  --username "$DOCKERHUB_USERNAME" \
  --password-stdin
```

Avoid placing passwords or tokens directly in shell command arguments because they may be exposed through shell history or process information.

Verify authentication:

```bash
docker info
```

Docker stores authentication information in its configured credential store or Docker configuration file.

# 🗁 Build an Application Image

Create a sample project:

```bash
mkdir docker-registry-demo
cd docker-registry-demo
```

Create `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Registry Demo</title>
</head>
<body>
    <h1>Hello from Docker Registry</h1>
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
docker build -t registry-demo:1.0.0 .
```

Verify the image:

```bash
docker images
```

# 🗁 Tag an Image for Docker Hub

Docker Hub image references usually follow this structure:

```text
USERNAME/REPOSITORY:TAG
```

Tag the local image:

```bash
docker tag registry-demo:1.0.0 \
  YOUR_DOCKERHUB_USERNAME/registry-demo:1.0.0
```

Optionally add a `latest` tag:

```bash
docker tag registry-demo:1.0.0 \
  YOUR_DOCKERHUB_USERNAME/registry-demo:latest
```

Verify the tags:

```bash
docker images
```

Both tags reference the same image content unless the image is subsequently changed.

# 🗁 Push an Image to Docker Hub

Push the versioned image:

```bash
docker push YOUR_DOCKERHUB_USERNAME/registry-demo:1.0.0
```

Push the latest tag:

```bash
docker push YOUR_DOCKERHUB_USERNAME/registry-demo:latest
```

After the push completes, open Docker Hub and inspect the repository.

The uploaded image should be available for authorized users to pull.

# 🗁 Pull an Image from Docker Hub

Pull the image:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/registry-demo:1.0.0
```

Run a container:

```bash
docker run -d \
  --name registry-demo \
  -p 8080:80 \
  YOUR_DOCKERHUB_USERNAME/registry-demo:1.0.0
```

Open:

```text
http://localhost:8080
```

Verify the running container:

```bash
docker ps
```

# 🗁 Understand Docker Registry API

Docker Registry HTTP API V2 provides endpoints for registry operations.

Common endpoints include:

| Endpoint | Method | Purpose |
|---|---|---|
| `/v2/` | GET | Check registry API availability |
| `/v2/_catalog` | GET | List repositories, when supported and authorized |
| `/v2/REPOSITORY/tags/list` | GET | List repository tags |
| `/v2/REPOSITORY/manifests/TAG` | GET | Retrieve an image manifest |
| `/v2/REPOSITORY/blobs/DIGEST` | GET | Retrieve an image blob |

Check registry API availability:

```bash
curl -i https://registry.example.com/v2/
```

A successful registry API response may return:

```http
HTTP/1.1 200 OK
Docker-Distribution-Api-Version: registry/2.0
```

An unauthenticated request may return `401 Unauthorized` with an authentication challenge. That does not necessarily mean the registry is unavailable.

# 🗁 Set Up a Private Docker Registry

Docker provides an official open-source registry implementation.

The registry image is:

```text
registry:2
```

For a basic test environment, run:

```bash
docker run -d \
  --name docker-registry \
  -p 5000:5000 \
  registry:2
```

Verify the container:

```bash
docker ps
```

Check the registry API:

```bash
curl http://localhost:5000/v2/
```

A successful response should return an empty JSON object:

```json
{}
```

This basic configuration is suitable for local testing only. It does not provide persistent storage configuration, authentication, or HTTPS.

# 🗁 Understand Private Registry Architecture

A production registry should use a secure network endpoint, persistent storage, authentication, and an appropriate access-control strategy.

```mermaid
flowchart TD
    A["Developer / CI Runner"] --> B["HTTPS Endpoint"]
    B --> C["Reverse Proxy"]
    C --> D["Registry Service"]
    D --> E["Authentication"]
    D --> F["Image Manifests"]
    D --> G["Image Layers"]
    G --> H["Persistent Storage"]
    I["Deployment Server"] --> B
```

A reverse proxy can terminate TLS and forward authorized requests to the registry service.

# 🗁 Prepare a Registry Server

The following example assumes an Ubuntu server.

Update the system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install Docker Engine if it is not already installed.

Verify Docker:

```bash
docker --version
docker compose version
```

Create registry directories:

```bash
sudo mkdir -p /opt/docker-registry/data
sudo mkdir -p /opt/docker-registry/auth
sudo mkdir -p /opt/docker-registry/certs
```

These directories will hold image data, authentication files, and TLS certificates.

# 🗁 Configure Persistent Registry Storage

Container storage should persist independently of the registry container lifecycle.

Without persistent storage, removing or recreating a container can result in image data loss if the data exists only in the container's writable layer.

Use a bind mount:

```bash
docker run -d \
  --name docker-registry \
  --restart unless-stopped \
  -p 5000:5000 \
  -v /opt/docker-registry/data:/var/lib/registry \
  registry:2
```

The registry stores its data under:

```text
/var/lib/registry
```

The host directory:

```text
/opt/docker-registry/data
```

contains the persistent image data.

Verify the mount:

```bash
docker inspect docker-registry
```

Inspect the host directory:

```bash
sudo du -sh /opt/docker-registry/data
```

For production, consider dedicated storage, filesystem monitoring, backups, and a documented recovery process.

# 🗁 Configure Docker Compose for the Registry

Docker Compose simplifies registry deployment and management.

Create the project directory:

```bash
mkdir -p /opt/docker-registry
cd /opt/docker-registry
```

Create `compose.yaml`:

```yaml
services:
  registry:
    image: registry:2
    container_name: docker-registry

    restart: unless-stopped

    ports:
      - "5000:5000"

    volumes:
      - ./data:/var/lib/registry

    environment:
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
```

Start the registry:

```bash
docker compose up -d
```

Check service status:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f registry
```

Stop the service:

```bash
docker compose down
```

The bind-mounted data directory remains on the host when the container is stopped or removed.

# 🗁 Configure Registry Authentication

A registry exposed to a network should not allow unrestricted image access unless that is an intentional policy.

The registry supports HTTP Basic authentication using an `htpasswd` file.

Install the required utility:

```bash
sudo apt install apache2-utils -y
```

Create the authentication file:

```bash
sudo htpasswd -Bbn registryuser 'CHANGE_THIS_PASSWORD' \
  | sudo tee /opt/docker-registry/auth/htpasswd >/dev/null
```

Set appropriate permissions:

```bash
sudo chown root:root /opt/docker-registry/auth/htpasswd
sudo chmod 640 /opt/docker-registry/auth/htpasswd
```

The `-B` option uses bcrypt password hashing.

Use a strong password and avoid including real credentials in scripts, shell history, or source control.

# 🗁 Configure Authentication in Docker Compose

Update `compose.yaml`:

```yaml
services:
  registry:
    image: registry:2
    container_name: docker-registry

    restart: unless-stopped

    ports:
      - "5000:5000"

    volumes:
      - ./data:/var/lib/registry
      - ./auth:/auth:ro

    environment:
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry Realm
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
```

Restart the registry:

```bash
docker compose up -d
```

Check the logs:

```bash
docker compose logs registry
```

# 🗁 Authenticate with a Private Registry

Log in to the private registry:

```bash
docker login registry.example.com
```

Enter the configured username and password.

For automation:

```bash
echo "$REGISTRY_PASSWORD" | docker login registry.example.com \
  --username "$REGISTRY_USERNAME" \
  --password-stdin
```

Verify the registry authentication:

```bash
docker info
```

Docker stores registry authentication information in its credential store or Docker configuration file.

# 🗁 Configure HTTPS for a Private Registry

Production registries should use HTTPS.

Plain HTTP can expose authentication credentials and image data to network interception.

A typical production setup uses:

* A domain name.
* A valid TLS certificate.
* A private registry service.
* A reverse proxy.
* Persistent image storage.
* Authentication.

Example registry hostname:

```text
registry.example.com
```

Create or obtain a TLS certificate for the hostname.

For a certificate issued by a trusted certificate authority, use the appropriate certificate and private key files.

Example file locations:

```text
/opt/docker-registry/
├── auth/
│   └── htpasswd
├── certs/
│   ├── fullchain.pem
│   └── privkey.pem
├── data/
└── compose.yaml
```

Keep the private key accessible only to the services and administrators that require it.

# 🗁 Configure Registry TLS

The registry can terminate TLS itself.

Update `compose.yaml`:

```yaml
services:
  registry:
    image: registry:2
    container_name: docker-registry

    restart: unless-stopped

    ports:
      - "443:5000"

    volumes:
      - ./data:/var/lib/registry
      - ./auth:/auth:ro
      - ./certs:/certs:ro

    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/fullchain.pem
      REGISTRY_HTTP_TLS_KEY: /certs/privkey.pem

      REGISTRY_STORAGE_DELETE_ENABLED: "true"

      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: Registry Realm
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
```

Start the registry:

```bash
docker compose up -d
```

The registry listens on port `5000` inside the container, while the host exposes HTTPS on port `443`.

Check the endpoint:

```bash
curl -i https://registry.example.com/v2/
```

A properly configured client should trust the certificate's issuing certificate authority and validate the hostname.

# 🗁 Configure Docker to Trust a Private Certificate Authority

When using a private certificate authority, Docker clients must trust the appropriate CA certificate.

On Linux, create a registry-specific certificate directory:

```bash
sudo mkdir -p \
  /etc/docker/certs.d/registry.example.com
```

For a registry using a custom port:

```bash
sudo mkdir -p \
  /etc/docker/certs.d/registry.example.com:5000
```

Copy the CA certificate:

```bash
sudo cp ca.crt \
  /etc/docker/certs.d/registry.example.com/ca.crt
```

For a custom port, use the corresponding directory.

Restart Docker if required by the client environment:

```bash
sudo systemctl restart docker
```

Do not disable TLS verification as a permanent solution to certificate errors.

# 🗁 Configure Registry with NGINX Reverse Proxy

NGINX can act as a reverse proxy in front of a private registry.

A reverse proxy can provide:

* TLS termination.
* Hostname-based routing.
* Request forwarding.
* Access restrictions.
* Centralized logging.

An example NGINX configuration:

```nginx
server {
    listen 443 ssl;
    server_name registry.example.com;

    ssl_certificate /etc/letsencrypt/live/registry.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/registry.example.com/privkey.pem;

    client_max_body_size 0;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_read_timeout 900;
        proxy_send_timeout 900;
        proxy_request_buffering off;
    }
}
```

The registry service should listen on the host loopback interface only when NGINX is running on the same server.

For example, publish the registry port as:

```yaml
ports:
  - "127.0.0.1:5000:5000"
```

Validate the NGINX configuration:

```bash
sudo nginx -t
```

Reload NGINX:

```bash
sudo systemctl reload nginx
```

The `client_max_body_size 0` directive removes NGINX's request body size limit. Apply this only when the registry needs large image uploads, and protect the endpoint with appropriate access controls and storage limits.

# 🗁 Push Images to a Private Registry

Build an image:

```bash
docker build -t my-application:1.0.0 .
```

Tag it for the private registry:

```bash
docker tag my-application:1.0.0 \
  registry.example.com/my-team/my-application:1.0.0
```

Authenticate:

```bash
docker login registry.example.com
```

Push the image:

```bash
docker push \
  registry.example.com/my-team/my-application:1.0.0
```

The registry stores the uploaded manifest and image layers.

# 🗁 Pull Images from a Private Registry

Authenticate on the deployment server:

```bash
docker login registry.example.com
```

Pull the image:

```bash
docker pull \
  registry.example.com/my-team/my-application:1.0.0
```

Run the container:

```bash
docker run -d \
  --name my-application \
  -p 8080:80 \
  registry.example.com/my-team/my-application:1.0.0
```

Verify:

```bash
docker ps
```

# 🗁 Manage Image Tags

Tags provide human-readable identifiers for image versions.

Examples:

```text
registry.example.com/my-team/backend:latest
registry.example.com/my-team/backend:1.0.0
registry.example.com/my-team/backend:1.1.0
registry.example.com/my-team/backend:production
registry.example.com/my-team/backend:develop
```

Create a versioned tag:

```bash
docker tag backend:latest \
  registry.example.com/my-team/backend:1.0.0
```

Push the versioned image:

```bash
docker push \
  registry.example.com/my-team/backend:1.0.0
```

Avoid relying exclusively on the `latest` tag for production deployments because it is mutable and does not identify a specific release.

Prefer explicit version tags or immutable digest references.

# 🗁 Inspect Image Digests

An image digest identifies content using a cryptographic hash.

Inspect an image:

```bash
docker inspect \
  --format='{{index .RepoDigests 0}}' \
  nginx:latest
```

A digest-based image reference looks like:

```text
nginx@sha256:0123456789abcdef...
```

Pull an image using its digest:

```bash
docker pull \
  nginx@sha256:0123456789abcdef...
```

Use the actual digest returned by the registry or image inspection command.

Digest references improve deployment reproducibility because they identify exact image content independently of mutable tags.

# 🗁 List Registry Repositories

The Docker Registry API supports repository catalog requests.

Example:

```bash
curl -u registryuser \
  https://registry.example.com/v2/_catalog
```

Depending on authentication and registry configuration, the response may look like:

```json
{
  "repositories": [
    "my-team/backend",
    "my-team/frontend"
  ]
}
```

The catalog endpoint may be disabled, restricted, or limited by the registry implementation.

Do not assume that every registry exposes an unrestricted repository catalog.

# 🗁 List Repository Tags

Retrieve tags for a repository:

```bash
curl -u registryuser \
  https://registry.example.com/v2/my-team/backend/tags/list
```

Example response:

```json
{
  "name": "my-team/backend",
  "tags": [
    "1.0.0",
    "1.1.0",
    "latest"
  ]
}
```

For registries requiring authentication, provide credentials securely rather than embedding passwords directly in reusable scripts.

# 🗁 Configure Image Deletion

The Docker Distribution registry supports deletion when storage deletion is enabled.

The registry configuration includes:

```yaml
environment:
  REGISTRY_STORAGE_DELETE_ENABLED: "true"
```

Restart the registry after changing its configuration.

Image deletion through the Registry API requires the manifest digest.

First, retrieve the manifest digest using an appropriate manifest request:

```bash
curl -I \
  -u registryuser \
  -H "Accept: application/vnd.oci.image.manifest.v1+json" \
  https://registry.example.com/v2/my-team/backend/manifests/1.0.0
```

The response may include:

```http
Docker-Content-Digest: sha256:...
```

Delete the manifest by digest:

```bash
curl -X DELETE \
  -u registryuser \
  https://registry.example.com/v2/my-team/backend/manifests/sha256:...
```

Manifest deletion does not necessarily remove all underlying layer data immediately.

Registry storage garbage collection is required to reclaim unreferenced layer data.

# 🗁 Understand Registry Garbage Collection

Docker Distribution registries can retain blobs that are no longer referenced by image manifests.

Garbage collection identifies unreferenced data and removes it from storage.

Important considerations:

* Schedule garbage collection during a maintenance window.
* Back up registry storage before destructive maintenance.
* Follow the registry version's supported garbage collection procedure.
* Prevent writes during garbage collection.
* Confirm that deleted manifests and tags are no longer needed.

For the standard filesystem storage driver, a typical offline garbage collection command is:

```bash
docker exec docker-registry \
  registry garbage-collect /etc/distribution/config.yml
```

This example assumes the registry configuration file exists at that path in the container.

Run garbage collection only when registry writes are stopped or the registry is in an appropriate read-only maintenance mode. Follow the documentation for the deployed registry version before executing it.

# 🗁 Configure Registry Backups

Registry storage contains important application release artifacts.

A backup plan should include:

* Image layer data.
* Repository manifests.
* Registry configuration.
* Authentication files.
* TLS certificates and private keys.
* Deployment metadata where applicable.

For a filesystem-based registry, stop or place the registry into a supported maintenance mode before creating a consistent backup.

Example:

```bash
sudo tar -czf registry-backup.tar.gz \
  -C /opt/docker-registry \
  data auth certs compose.yaml
```

Store backups in a separate protected location.

For larger registries, use storage snapshots or a supported object-storage backup strategy.

Test restoration periodically rather than assuming that a successful backup archive guarantees recoverability.

# 🗁 Restore Registry Data

Restore a backup into the registry directory.

Example:

```bash
sudo mkdir -p /opt/docker-registry

sudo tar -xzf registry-backup.tar.gz \
  -C /opt/docker-registry
```

Check directory ownership and permissions:

```bash
sudo ls -la /opt/docker-registry
```

Start the registry:

```bash
cd /opt/docker-registry
docker compose up -d
```

Verify the registry API:

```bash
curl -i https://registry.example.com/v2/
```

Test authentication and pull a known image:

```bash
docker login registry.example.com

docker pull \
  registry.example.com/my-team/backend:1.0.0
```

# 🗁 Configure Registry Monitoring

A registry should be monitored for availability, storage usage, and operational errors.

Useful monitoring areas include:

| Metric | Purpose |
|---|---|
| Registry availability | Confirms API responsiveness |
| Disk usage | Detects storage exhaustion |
| Upload failures | Identifies push problems |
| Pull failures | Identifies distribution problems |
| Authentication failures | Detects credential or access issues |
| Request latency | Measures registry response time |
| Container health | Monitors registry process status |

Check the API:

```bash
curl --fail \
  https://registry.example.com/v2/
```

Check container status:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs --tail=100 registry
```

Check storage:

```bash
df -h
du -sh /opt/docker-registry/data
```

For production environments, integrate registry metrics and logs into an existing monitoring platform.

# 🗁 Configure a Registry Health Check

Docker Compose can define a health check for a registry service.

Example:

```yaml
services:
  registry:
    image: registry:2
    container_name: docker-registry

    restart: unless-stopped

    ports:
      - "127.0.0.1:5000:5000"

    volumes:
      - ./data:/var/lib/registry

    healthcheck:
      test:
        - CMD
        - wget
        - --quiet
        - --tries=1
        - --spider
        - http://127.0.0.1:5000/v2/

      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
```

The example assumes that `wget` is available inside the registry image. If it is not available in the selected image, use a compatible health-check method or monitor the API from an external monitoring service.

Inspect health status:

```bash
docker inspect \
  --format='{{.State.Health.Status}}' \
  docker-registry
```

# 🗁 Integrate a Registry with GitHub Actions

GitHub Actions can build container images and push them to a registry automatically.

For Docker Hub, create repository secrets:

```text
DOCKERHUB_USERNAME
DOCKERHUB_TOKEN
```

Create `.github/workflows/docker-publish.yml`:

```yaml
name: Build and Publish Docker Image

on:
  push:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

jobs:
  publish:
    name: Build and Publish
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/my-application:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/my-application:${{ github.sha }}
```

This workflow builds the Docker image and pushes two tags:

* `latest`
* The Git commit SHA.

The commit SHA tag helps identify the image produced by a particular source revision.

For production pipelines, consider adding vulnerability scanning, provenance generation, immutable release tags, and environment-specific deployment approval.

# 🗁 Integrate a Private Registry with GitHub Actions

For a self-hosted registry, create GitHub secrets:

```text
REGISTRY_HOST
REGISTRY_USERNAME
REGISTRY_PASSWORD
```

Example workflow:

```yaml
name: Publish to Private Registry

on:
  push:
    branches:
      - main

permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to private registry
        uses: docker/login-action@v3
        with:
          registry: ${{ secrets.REGISTRY_HOST }}
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}

      - name: Build and push image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.REGISTRY_HOST }}/my-team/backend:latest
            ${{ secrets.REGISTRY_HOST }}/my-team/backend:${{ github.sha }}
```

The GitHub-hosted runner must be able to reach the registry over the network.

For a private registry available only inside an internal network, use an appropriately secured self-hosted runner or another supported private connectivity arrangement.

# 🗁 Understand Docker Buildx

Docker Buildx is a Docker CLI plugin that provides advanced image building capabilities through BuildKit.

It supports:

* Multi-platform builds.
* Build caching.
* Advanced build configuration.
* Build secrets.
* Image export.
* Registry publishing.

Create a builder:

```bash
docker buildx create \
  --name mybuilder \
  --use
```

Inspect the builder:

```bash
docker buildx inspect --bootstrap
```

Build and push an image:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.com/my-team/backend:1.0.0 \
  --push \
  .
```

Multi-platform builds are useful when deployment infrastructure uses different CPU architectures.

# 🗁 Understand Multi-Platform Images

A multi-platform image supports multiple CPU architectures under a single image reference.

For example:

```text
linux/amd64
linux/arm64
```

A registry can store an image index that references architecture-specific manifests.

```mermaid
flowchart TD
    A["Image Index"] --> B["linux/amd64 Manifest"]
    A --> C["linux/arm64 Manifest"]
    B --> D["AMD64 Image Layers"]
    C --> E["ARM64 Image Layers"]
    F["Docker Client"] --> A
    F --> G["Select Matching Platform"]
    G --> B
    G --> C
```

Build and push a multi-platform image:

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t registry.example.com/my-team/backend:1.0.0 \
  --push \
  .
```

Docker selects a compatible platform image when pulling the reference.

# 🗁 Configure Registry Access Control

A production registry should restrict access based on user or service identity.

Typical access policies include:

| Role | Typical Permissions |
|---|---|
| Administrator | Manage registry configuration and users |
| Developer | Push and pull assigned repositories |
| Deployment service | Pull approved application images |
| Auditor | Inspect registry metadata and logs |

The basic Docker Distribution `htpasswd` authentication mechanism verifies credentials but does not provide fine-grained per-repository role-based authorization.

For advanced access control, use a registry platform such as Harbor or a managed registry service with appropriate authorization capabilities.

# 🗁 Understand Registry Security

Important registry security practices include:

* Use HTTPS for all production registry traffic.
* Require authentication for private repositories.
* Use strong passwords or access tokens.
* Apply least-privilege access policies.
* Protect registry credentials.
* Restrict network access.
* Keep registry software updated.
* Scan images for vulnerabilities.
* Avoid publishing sensitive files in images.
* Use immutable image digests for production deployments.
* Back up registry storage.
* Monitor authentication and API activity.
* Apply storage quotas and retention policies.

Do not expose an unauthenticated registry to an untrusted network.

# 🗁 Troubleshoot Common Registry Problems

**Authentication denied**

Possible causes:

* Incorrect username or password.
* Expired access token.
* Missing repository permissions.
* Incorrect registry hostname.
* Incorrect authentication configuration.

Verify the credentials and authenticate again:

```bash
docker logout registry.example.com
docker login registry.example.com
```

**Image push denied**

Possible causes:

* Incorrect image namespace.
* Missing repository permissions.
* Repository does not exist.
* Registry authentication failure.
* Storage backend failure.

Verify the image reference:

```bash
docker image inspect \
  registry.example.com/my-team/backend:1.0.0
```

**Registry connection refused**

Possible causes:

* Registry container is stopped.
* Incorrect port mapping.
* Firewall blocks access.
* Registry process failed to start.
* Reverse proxy is unavailable.

Check:

```bash
docker ps -a
docker compose logs registry
sudo ss -lntp
```

**TLS certificate error**

Possible causes:

* Expired certificate.
* Incorrect hostname.
* Missing certificate chain.
* Untrusted private CA.
* Incorrect certificate configuration.

Inspect the certificate:

```bash
openssl s_client \
  -connect registry.example.com:443 \
  -servername registry.example.com
```

**Image pull fails**

Possible causes:

* Image tag does not exist.
* Repository permissions are insufficient.
* Registry is unavailable.
* Image reference is incorrect.
* Client does not trust the registry certificate.

Verify the repository and tag:

```bash
docker pull \
  registry.example.com/my-team/backend:1.0.0
```

**Registry storage is full**

Possible causes:

* Too many image versions.
* Old manifests and layers retained.
* Missing garbage collection.
* Insufficient storage capacity.

Check:

```bash
df -h
du -sh /opt/docker-registry/data
```

Implement a retention policy and schedule appropriate cleanup.

**Docker reports an insecure registry**

Possible causes:

* Registry is using plain HTTP.
* Client does not trust the certificate.
* Registry endpoint is incorrectly configured.

Use HTTPS with a trusted certificate instead of disabling certificate verification.

# 🗁 Docker Registry Best Practices

**Image management**

* Use meaningful repository names.
* Apply consistent versioning.
* Avoid depending exclusively on `latest`.
* Use commit SHA tags for traceability.
* Prefer immutable digests for production deployment.
* Remove obsolete images according to a retention policy.

**Security**

* Enable HTTPS.
* Configure authentication.
* Apply least-privilege access.
* Protect credentials.
* Scan images for vulnerabilities.
* Use trusted base images.
* Keep registry software updated.
* Restrict public access.

**Storage and reliability**

* Use persistent storage.
* Monitor disk usage.
* Configure backups.
* Test restoration.
* Plan garbage collection.
* Monitor registry availability.
* Protect registry configuration and certificates.

**CI/CD integration**

* Build images automatically.
* Run tests before publishing.
* Use versioned image tags.
* Publish only approved images.
* Record the source commit.
* Deploy using immutable image references.
* Keep development and production credentials separate.

# 🗁 Recommended Private Registry Project Structure

A self-hosted registry using Docker Compose might use:

```text
/opt/docker-registry/
├── auth/
│   └── htpasswd
├── certs/
│   ├── fullchain.pem
│   └── privkey.pem
├── data/
├── backups/
└── compose.yaml
```

Keep the directory restricted to authorized administrators.

Do not commit authentication files, private keys, or registry credentials to source control.

# 🗁 Verification Checklist

* [ ] Docker Engine is installed.
* [ ] Registry service is running.
* [ ] Registry API responds successfully.
* [ ] Registry storage is persistent.
* [ ] Authentication is configured.
* [ ] HTTPS is enabled.
* [ ] TLS certificate is valid.
* [ ] Docker clients trust the registry certificate.
* [ ] Image can be tagged correctly.
* [ ] Image can be pushed.
* [ ] Image can be pulled.
* [ ] Repository access is restricted appropriately.
* [ ] Image versions are managed consistently.
* [ ] Registry backups are configured.
* [ ] Restoration has been tested.
* [ ] Storage usage is monitored.
* [ ] Garbage collection is planned.
* [ ] CI/CD integration works.
* [ ] Registry logs and errors are monitored.

# 🗁 Useful References

* [Docker Registry Documentation](https://distribution.github.io/distribution/)
* [Docker Hub Documentation](https://docs.docker.com/docker-hub/)
* [Docker Image Documentation](https://docs.docker.com/get-started/docker-concepts/building-images/)
* [Docker Login Documentation](https://docs.docker.com/reference/cli/docker/login/)
* [Docker Push Documentation](https://docs.docker.com/reference/cli/docker/image/push/)
* [Docker Pull Documentation](https://docs.docker.com/reference/cli/docker/image/pull/)
* [Docker Buildx Documentation](https://docs.docker.com/build/buildx/)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
* [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
* [GitHub Actions Docker Publishing](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images)
* [Harbor Documentation](https://goharbor.io/docs/)
