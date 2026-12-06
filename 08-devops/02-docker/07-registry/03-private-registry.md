# Private Container Registry

A private container registry is a container image storage service that restricts access to authorized users, applications, and infrastructure.

Organizations use private registries to store and distribute internal application images, custom base images, proprietary software, and production deployment artifacts.

Unlike public repositories, private registries require authentication and authorization before users can access protected images.

# 🗁 Why Use a Private Registry?

Private registries provide centralized control over container image distribution.

Common use cases include:

* Hosting proprietary application images.
* Storing internal microservice images.
* Managing organization-specific base images.
* Distributing production release artifacts.
* Sharing images across development and deployment environments.
* Integrating image publishing with CI/CD pipelines.
* Enforcing image access and retention policies.

A private registry helps organizations control which images can be published, downloaded, and deployed.

# 🗁 Private Registry Architecture

A typical private registry workflow involves developers, CI/CD pipelines, the registry service, and deployment servers.

```mermaid
flowchart TD
    A["Developer"] --> B["Build Container Image"]
    B --> C["Authenticate"]
    C --> D["Private Container Registry"]
    E["CI/CD Pipeline"] --> C
    D --> F["Staging Server"]
    D --> G["Production Server"]
    F --> H["Run Containers"]
    G --> H
```

The registry acts as a central distribution point.

The CI/CD pipeline publishes approved images, while deployment environments retrieve those images using authorized credentials.

# 🗁 Docker Distribution Registry

Docker Distribution is an open-source implementation of the Docker Registry HTTP API.

It can be deployed as a self-hosted registry service.

The registry supports:

* Image storage.
* Repository management.
* Image manifests.
* Layer distribution.
* Docker-compatible push and pull operations.
* Integration with authentication mechanisms.

The official registry image is:

```text
registry:3
```

A self-hosted registry is useful when an organization needs control over image storage and distribution infrastructure.

# 🗁 Running a Basic Private Registry

A basic registry can be started using Docker.

Pull the registry image:

```bash
docker pull registry:3
```

Run the registry:

```bash
docker run -d \
  --name private-registry \
  --restart unless-stopped \
  -p 5000:5000 \
  registry:3
```

Verify the container:

```bash
docker ps
```

The registry is now listening on port `5000`.

Its local endpoint is:

```text
http://localhost:5000
```

This basic configuration is suitable for local testing. It does not provide production-grade transport security or access control.

# 🗁 Testing the Registry API

The Docker Registry HTTP API provides endpoints for interacting with registry repositories and image manifests.

Check the registry endpoint:

```bash
curl http://localhost:5000/v2/
```

A successful response is generally:

```json
{}
```

List repositories:

```bash
curl http://localhost:5000/v2/_catalog
```

A registry with no repositories may return:

```json
{
  "repositories": []
}
```

The registry API is useful for testing connectivity and inspecting registry behavior.

# 🗁 Pushing an Image to a Private Registry

Before pushing an image, create a registry-qualified image reference.

Pull an example image:

```bash
docker pull nginx:1.27
```

Tag it for the private registry:

```bash
docker tag \
  nginx:1.27 \
  localhost:5000/nginx:1.27
```

Push the image:

```bash
docker push localhost:5000/nginx:1.27
```

Docker uploads the image manifest and required layers to the registry.

Verify the repository:

```bash
curl http://localhost:5000/v2/_catalog
```

Check the available tags:

```bash
curl http://localhost:5000/v2/nginx/tags/list
```

Example response:

```json
{
  "name": "nginx",
  "tags": [
    "1.27"
  ]
}
```

# 🗁 Pulling an Image from a Private Registry

Another Docker host can download the published image if it can reach the registry and satisfies its access requirements.

Example:

```bash
docker pull registry.example.com:5000/nginx:1.27
```

Run the image:

```bash
docker run -d \
  --name nginx-test \
  -p 8080:80 \
  registry.example.com:5000/nginx:1.27
```

The registry hostname must resolve to the registry server, and the required network port must be reachable.

# 🗁 Persistent Registry Storage

A registry must retain uploaded image data even when its container is recreated.

Without persistent storage, registry data stored inside the container's writable layer can be lost when the container is removed.

A named volume provides persistent storage.

```bash
docker volume create registry-data
```

Run the registry with the volume:

```bash
docker run -d \
  --name private-registry \
  --restart unless-stopped \
  -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  registry:3
```

The registry stores its data under:

```text
/var/lib/registry
```

Inspect the volume:

```bash
docker volume inspect registry-data
```

Persistent storage should be included in the registry backup and recovery strategy.

# 🗁 Configuring a Registry with Docker Compose

Docker Compose provides a convenient way to define the registry service and its persistent storage.

Example project structure:

```text
private-registry/
├── compose.yaml
└── data/
```

Example `compose.yaml`:

```yaml
services:
  registry:
    image: registry:3
    container_name: private-registry
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - registry-data:/var/lib/registry

volumes:
  registry-data:
```

Start the registry:

```bash
docker compose up -d
```

Check its status:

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

The named volume remains available after the containers are removed.

# 🗁 Securing a Private Registry with TLS

Production registries should use HTTPS to protect communication between Docker clients and the registry.

TLS provides:

* Encryption of network traffic.
* Server identity verification.
* Protection against network interception.
* A foundation for certificate-based authentication.

A common architecture places a reverse proxy in front of the registry.

```mermaid
flowchart TD
    A["Docker Client"] -->|"HTTPS :443"| B["Nginx Reverse Proxy"]
    B -->|"Internal HTTP"| C["Registry :5000"]
    C --> D["Persistent Storage"]
    E["TLS Certificate"] --> B
```

Example Nginx configuration:

```nginx
server {
    listen 443 ssl;
    server_name registry.example.com;

    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    client_max_body_size 0;

    location /v2/ {
        proxy_pass http://registry:5000;

        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;

        proxy_read_timeout 900;
        proxy_send_timeout 900;
        proxy_request_buffering off;
    }
}
```

The registry service should be reachable by the reverse proxy through a private Docker network.

The proxy configuration must support large image uploads and long-running requests.

For production, use valid certificates and configure automatic renewal and monitoring.

# 🗁 Configuring Basic Authentication

A private registry can use HTTP Basic Authentication through an authentication middleware configuration.

The registry supports the `htpasswd` authentication mechanism.

Create an authentication directory:

```bash
mkdir -p auth
```

Generate an `htpasswd` file using a compatible Apache `htpasswd` utility:

```bash
htpasswd -Bbn registryuser 'replace-with-a-strong-password' > auth/htpasswd
```

The `-B` option selects bcrypt password hashing.

Avoid placing real passwords directly in shell history or automation logs. Use a secure interactive or secret-management process to generate credentials.

Configure the registry:

```yaml
version: 0.1

auth:
  htpasswd:
    realm: Registry Realm
    path: /auth/htpasswd

storage:
  filesystem:
    rootdirectory: /var/lib/registry

http:
  addr: :5000
```

Mount the configuration and authentication file into the registry container:

```yaml
services:
  registry:
    image: registry:3
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./config.yml:/etc/distribution/config.yml:ro
      - ./auth:/auth:ro
    command:
      - /etc/distribution/config.yml

volumes:
  registry-data:
```

Authenticate from a Docker client:

```bash
docker login registry.example.com
```

Docker prompts for the registry username and password.

**Important:** Basic Authentication must be protected by TLS in production. Do not expose registry credentials over unencrypted HTTP.

# 🗁 Using a Private Registry with Docker Clients

A Docker client must be able to resolve and connect to the registry hostname.

For example:

```bash
docker login registry.example.com
```

Push an image:

```bash
docker tag \
  nginx:1.27 \
  registry.example.com/library/nginx:1.27

docker push registry.example.com/library/nginx:1.27
```

Pull the image:

```bash
docker pull registry.example.com/library/nginx:1.27
```

For private registries, Docker uses the credentials associated with the registry hostname.

The hostname used during login should match the hostname in the image reference.

# 🗁 HTTP Registries and Insecure Registry Configuration

Docker expects registries to use HTTPS by default.

For isolated development environments, an HTTP registry may be configured as an insecure registry on the Docker daemon.

Example Docker Engine configuration:

```json
{
  "insecure-registries": [
    "registry.example.com:5000"
  ]
}
```

The configuration is commonly stored in:

```text
/etc/docker/daemon.json
```

After modifying the daemon configuration, restart Docker:

```bash
sudo systemctl restart docker
```

Verify the daemon configuration:

```bash
docker info
```

Insecure registry configuration should be limited to controlled development or testing environments. Production registries should use HTTPS with trusted certificates.

# 🗁 Registry Storage and Backup

Registry storage contains image layers, manifests, and related metadata.

A backup strategy should protect the complete registry storage state.

Important practices:

* Use persistent storage.
* Schedule regular backups.
* Protect backup files.
* Monitor storage capacity.
* Test restoration procedures.
* Coordinate backups with registry writes.
* Define retention and cleanup policies.

For a filesystem-backed registry, copying its storage directory while writes are occurring may produce an inconsistent backup.

Use a controlled backup procedure, such as temporarily stopping writes or using a storage snapshot mechanism that provides a consistent point-in-time view.

Example backup of a stopped registry:

```bash
docker compose stop registry

docker run --rm \
  -v registry-data:/source:ro \
  -v "$(pwd)/backup:/backup" \
  alpine \
  tar -czf /backup/registry-data.tar.gz -C /source .

docker compose start registry
```

The backup should be stored separately from the registry host and periodically tested through restoration.

# 🗁 Registry Garbage Collection

Deleting an image tag does not necessarily remove its underlying image layers from registry storage.

Garbage collection removes unreferenced blobs that are no longer needed by retained manifests.

For Docker Distribution, garbage collection should be performed according to the registry version's supported procedures.

A safe general process is:

1. Stop or otherwise prevent registry writes.
2. Remove obsolete manifests or tags using a supported deletion mechanism.
3. Run the registry garbage collector.
4. Verify repository availability.
5. Resume normal registry operations.

For example, the registry garbage collector can be invoked using the registry image:

```bash
docker exec private-registry \
  bin/registry garbage-collect \
  /etc/distribution/config.yml
```

The exact command and configuration path depend on the registry image and deployment setup.

Garbage collection should be planned carefully. Running it while registry writes are occurring can cause consistency problems.

# 🗁 Registry Access Control

Authentication establishes who is accessing the registry. Authorization controls what they can do.

Common permission levels include:

| Role | Typical permissions |
|---|---|
| Reader | Pull images |
| Publisher | Push and pull images |
| Administrator | Manage repositories and policies |
| CI/CD identity | Publish approved build artifacts |
| Deployment identity | Pull approved production images |

Use the principle of least privilege.

For example:

* Developers may push images to development repositories.
* CI/CD identities may publish release images.
* Production servers may only pull approved images.
* Registry administrators may manage access and retention policies.

Avoid sharing one administrator credential across multiple systems.

# 🗁 Common Private Registry Problems

**Connection refused**

Possible causes:

* Registry container is stopped.
* Incorrect port mapping.
* Firewall restrictions.
* Registry service is not listening.

Check:

```bash
docker ps
docker compose logs registry
```

**Unauthorized: authentication required**

Possible causes:

* Client is not authenticated.
* Credentials are incorrect.
* Access permissions are insufficient.

Authenticate:

```bash
docker login registry.example.com
```

**Certificate verification failure**

Possible causes:

* Expired certificate.
* Hostname mismatch.
* Missing certificate authority.
* Incorrect certificate chain.

Verify that the certificate matches the registry hostname and is trusted by the Docker client.

**Insufficient storage**

Possible causes:

* Registry storage is full.
* Old image layers are retained.
* Storage volume capacity is too small.

Inspect host storage:

```bash
df -h
docker system df
docker volume inspect registry-data
```

Expand storage or implement an appropriate retention and garbage-collection strategy.

**Image push fails during upload**

Possible causes:

* Reverse proxy upload limits.
* Proxy timeout.
* Network interruption.
* Insufficient registry storage.

Check reverse proxy settings, registry logs, network connectivity, and available storage.

# 🗁 Production Deployment Checklist

Before operating a private registry in production, verify:

* [ ] Registry is deployed on reliable infrastructure.
* [ ] Persistent storage is configured.
* [ ] HTTPS is enabled with valid certificates.
* [ ] Authentication is enabled.
* [ ] Authorization follows least privilege.
* [ ] CI/CD credentials are protected.
* [ ] Registry storage is monitored.
* [ ] Backups are scheduled and tested.
* [ ] Retention and garbage-collection policies are defined.
* [ ] Registry access is logged and monitored.
* [ ] Image vulnerability scanning is integrated.
* [ ] Registry upgrades are planned and tested.

# 🗁 Summary

A private container registry provides controlled storage and distribution for internal container images.

Important concepts include:

* Docker Distribution registry.
* Registry deployment with Docker and Docker Compose.
* Persistent image storage.
* Image push and pull operations.
* HTTPS and TLS certificates.
* Basic authentication.
* Registry access control.
* Backup and recovery.
* Garbage collection.
* Production registry operations.

A properly secured private registry becomes a reliable foundation for distributing application images throughout an organization's development, testing, and production environments.
