# Deploy a Docker Application

Deploying an application with Docker packages the application and its runtime dependencies into a container image. The same image can then run consistently across development, staging, and production environments.

This guide demonstrates how to build, configure, deploy, expose, monitor, and maintain a Dockerized application on an Ubuntu Linux server using Docker Engine and Docker Compose.

# 🗁 Objectives

By completing this guide, you will know how to:

* Prepare a Linux server for Docker-based deployment.
* Build a production-ready Docker image.
* Configure environment variables and secrets.
* Publish an image to a container registry.
* Deploy an application using Docker Compose.
* Configure persistent storage and networking.
* Put Nginx in front of the application as a reverse proxy.
* Configure HTTPS.
* Monitor application health and container logs.
* Update and roll back application versions.
* Apply production security and operational practices.

# 🗁 Deployment Architecture

The following architecture illustrates a typical single-server deployment.

```mermaid
flowchart TD
    U[Users] --> DNS[Domain DNS]
    DNS --> FW[Server Firewall]
    FW --> N[Nginx Reverse Proxy]
    N --> APP[Application Container]
    APP --> DB[(Database)]
    APP --> V[Persistent Volume]
    REG[Container Registry] --> DEP[Deployment Process]
    DEP --> APP
    MON[Monitoring and Logs] --> APP
```

The container registry stores versioned images. The deployment process pulls the selected image and starts the application. Nginx handles incoming HTTP and HTTPS traffic and forwards requests to the application container.

# 🗁 Prerequisites

You need:

* An Ubuntu Linux server.
* SSH access with a user who can run administrative commands.
* A domain name pointed at the server's public IP address, if deploying a public application.
* A Docker Hub account or another container registry account.
* A Dockerized application with a working Dockerfile.
* Basic familiarity with Linux, Docker, and networking.

Example deployment values used throughout this guide:

| Setting | Example |
|---|---|
| Server OS | Ubuntu 24.04 LTS |
| Application | Node.js API |
| Application port | `3000` |
| Container name | `myapp` |
| Compose project | `myapp` |
| Domain | `app.example.com` |
| Registry image | `docker.io/exampleuser/myapp` |
| Deployment directory | `/opt/myapp` |

Replace these example values with your actual application details.

# 🗁 Prepare the Server

Connect to the server:

```bash
ssh deploy@SERVER_IP
```

Update the package index and installed packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install basic utilities:

```bash
sudo apt install -y \
  ca-certificates \
  curl \
  gnupg \
  git \
  ufw
```

Check the operating system:

```bash
cat /etc/os-release
```

Check available disk space:

```bash
df -h
```

Check memory:

```bash
free -h
```

# 🗁 Install Docker Engine

Install Docker using its official APT repository.

Remove conflicting packages if they are installed:

```bash
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do
  sudo apt remove -y "$pkg" 2>/dev/null || true
done
```

Create the directory for APT repository keys:

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```

Download Docker's official repository key:

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
```

Set readable permissions:

```bash
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

Add the Docker repository:

```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Update the package index:

```bash
sudo apt update
```

Install Docker Engine, CLI, containerd, Buildx, and the Compose plugin:

```bash
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

Enable and start Docker:

```bash
sudo systemctl enable --now docker
```

Verify the installation:

```bash
sudo docker version
sudo docker compose version
sudo docker info
```

Run a test container:

```bash
sudo docker run --rm hello-world
```

# 🗁 Configure Docker Permissions

By default, Docker commands require root privileges or membership in the `docker` group.

To allow the deployment user to run Docker commands:

```bash
sudo usermod -aG docker "$USER"
```

Apply the new group membership by logging out and logging in again, or run:

```bash
newgrp docker
```

Verify:

```bash
docker ps
```

Membership in the `docker` group effectively grants root-level control over the host. Only trusted administrators and deployment accounts should receive this permission.

For environments with stricter privilege separation, use a controlled deployment mechanism rather than granting unrestricted Docker access.

# 🗁 Prepare the Application

A Docker deployment should use an application that listens on a container-accessible interface.

For example, a Node.js application should listen on `0.0.0.0` rather than only `127.0.0.1`.

```javascript
const http = require("node:http");

const port = Number(process.env.PORT || 3000);

const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ status: "ok" }));
    return;
  }

  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Application is running inside Docker.\n");
});

server.listen(port, "0.0.0.0", () => {
  console.log(`Server listening on port ${port}`);
});
```

The health endpoint provides a simple way to verify application availability.

A production application should also handle graceful shutdown signals so it can finish active requests and close connections when Docker stops the container.

# 🗁 Create a Production Dockerfile

Example project structure:

```text
myapp/
├── src/
│   └── server.js
├── package.json
├── package-lock.json
├── .dockerignore
└── Dockerfile
```

Create a Dockerfile:

```dockerfile
FROM node:22-alpine

ENV NODE_ENV=production
ENV PORT=3000

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev \
    && npm cache clean --force

COPY --chown=node:node src/ ./src/

USER node

EXPOSE 3000

CMD ["node", "src/server.js"]
```

Important considerations:

* Use a supported, maintained base image.
* Prefer a specific version or digest rather than an unpinned `latest` tag.
* Install only production dependencies.
* Run the application as a non-root user.
* Keep build-time tools out of the runtime image where practical.
* Do not copy credentials or local environment files into the image.
* Use a multi-stage build when the application requires compilation.

`EXPOSE` documents the intended container port. It does not publish the port to the host.

# 🗁 Create a Docker Ignore File

Create `.dockerignore`:

```text
node_modules
npm-debug.log
.git
.gitignore
.env
.env.*
!.env.example
Dockerfile*
docker-compose*.yml
README.md
coverage
dist
```

Adjust the exclusions to match the application. Do not exclude files that the runtime needs.

A `.dockerignore` file reduces the build context, improves build performance, and helps prevent accidental inclusion of sensitive or unnecessary files.

# 🗁 Build the Docker Image

From the project directory:

```bash
docker build -t myapp:1.0.0 .
```

Inspect the image:

```bash
docker images
```

View image details:

```bash
docker image inspect myapp:1.0.0
```

Check image layers:

```bash
docker history myapp:1.0.0
```

Run a local test:

```bash
docker run --rm \
  --name myapp-test \
  -p 3000:3000 \
  -e PORT=3000 \
  myapp:1.0.0
```

Open another terminal and test the application:

```bash
curl http://localhost:3000/health
```

Stop the test container with `Ctrl+C` if it is running in the foreground.

# 🗁 Use Multi-Stage Builds When Needed

Applications that require compilation can use separate build and runtime stages.

Example for a Node.js TypeScript application:

```dockerfile
FROM node:22-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS runtime

ENV NODE_ENV=production
ENV PORT=3000

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev \
    && npm cache clean --force

COPY --from=build --chown=node:node /app/dist ./dist

USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

Build the image:

```bash
docker build -t myapp:1.0.0 .
```

The build stage contains development dependencies and compilation tools. The runtime stage contains only the files and dependencies needed to execute the application.

# 🗁 Create a Container Registry Repository

A registry stores Docker images so deployment servers can download them.

Common registry options include:

* Docker Hub.
* GitHub Container Registry.
* Amazon Elastic Container Registry.
* Azure Container Registry.
* Google Artifact Registry.
* A privately managed OCI-compatible registry.

Create a repository in your chosen registry.

For Docker Hub, authenticate from the build environment:

```bash
docker login
```

For automated environments, use a registry access token or a short-lived credential instead of an account password.

Avoid placing registry credentials directly in shell scripts or source control.

# 🗁 Tag the Docker Image

Tag the local image with the registry repository name:

```bash
docker tag myapp:1.0.0 \
  docker.io/exampleuser/myapp:1.0.0
```

You can also create a release-specific tag:

```bash
docker tag myapp:1.0.0 \
  docker.io/exampleuser/myapp:release-2026-12-05
```

Use immutable version tags for production deployments.

Avoid relying only on the `latest` tag because it can point to different image contents over time.

# 🗁 Push the Image to the Registry

Push the versioned image:

```bash
docker push docker.io/exampleuser/myapp:1.0.0
```

Verify that the image exists in the registry.

For stronger release traceability, record the image digest:

```bash
docker image inspect \
  docker.io/exampleuser/myapp:1.0.0 \
  --format='{{index .RepoDigests 0}}'
```

A digest identifies the exact image content. Deploying by digest avoids ambiguity if a mutable tag is later moved to another image.

# 🗁 Prepare the Deployment Directory

Connect to the production server and create the application directory:

```bash
sudo mkdir -p /opt/myapp
```

Set ownership for the deployment account:

```bash
sudo chown -R "$USER":"$USER" /opt/myapp
```

Move into the directory:

```bash
cd /opt/myapp
```

The deployment directory will contain:

```text
/opt/myapp/
├── compose.yaml
├── .env
└── nginx/
    └── default.conf
```

Keep application configuration and deployment files separate from the application image.

# 🗁 Configure Registry Authentication on the Server

Authenticate the production server with the registry:

```bash
docker login
```

Use an access token with the minimum permissions required to pull the image.

For automated deployments, configure credentials through a secure CI/CD mechanism or a credential helper.

Do not commit Docker authentication files or tokens to Git.

# 🗁 Configure Environment Variables

Create the environment file:

```bash
nano /opt/myapp/.env
```

Example:

```dotenv
NODE_ENV=production
PORT=3000

APP_NAME=myapp

DATABASE_HOST=db.example.internal
DATABASE_PORT=5432
DATABASE_NAME=myapp
DATABASE_USER=myapp_user
DATABASE_PASSWORD=replace-with-a-secure-secret
```

Set restrictive permissions:

```bash
chmod 600 /opt/myapp/.env
```

The values above are examples. Replace them with the actual production configuration.

Important practices:

* Never commit `.env` files containing production secrets.
* Do not bake secrets into Docker images.
* Restrict access to environment files.
* Use a dedicated secret-management system for production credentials where possible.
* Rotate credentials periodically and when exposure is suspected.
* Avoid printing secrets in application logs or deployment output.

Docker Compose environment variables are visible to users who have sufficient Docker access on the host. Treat access to the Docker daemon as privileged.

# 🗁 Create the Docker Compose Configuration

Create `/opt/myapp/compose.yaml`:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0
    container_name: myapp
    restart: unless-stopped

    env_file:
      - .env

    expose:
      - "3000"

    networks:
      - app-network

    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"

networks:
  app-network:
    driver: bridge
```

This configuration:

* Uses the published application image.
* Loads runtime configuration from `.env`.
* Restarts the container after unexpected termination.
* Makes the application port available to containers on the Compose network.
* Defines a health check.
* Limits the size and number of container log files.

The health-check command assumes the image contains Node.js and the application exposes `/health`. Adapt it for other runtimes and health endpoints.

The `expose` setting does not publish the application port on the host. This is intentional when Nginx runs in another container on the same network or when the application is accessed through an internal Docker network.

# 🗁 Validate the Compose Configuration

Move into the deployment directory:

```bash
cd /opt/myapp
```

Validate the configuration:

```bash
docker compose config
```

Check the rendered configuration carefully. It may contain interpolated environment values, so do not publish its output if it includes secrets.

Pull the image:

```bash
docker compose pull
```

# 🗁 Deploy the Application

Start the application:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

Check the application logs:

```bash
docker compose logs -f app
```

Inspect the container:

```bash
docker inspect myapp
```

Check its health status:

```bash
docker inspect \
  --format='{{.State.Health.Status}}' \
  myapp
```

Test the application from inside the container:

```bash
docker exec myapp node -e \
  "fetch('http://127.0.0.1:3000/health').then(async r => console.log(r.status, await r.text())).catch(e => { console.error(e); process.exit(1); })"
```

A successful deployment should have a running container and a healthy application endpoint.

# 🗁 Understand Docker Compose Networking

Docker Compose creates a project network by default. Containers attached to the same network can communicate using service names as DNS names.

For example, if the Compose file contains services named `app` and `db`, the application can connect to the database using hostname `db`.

```mermaid
flowchart LR
    N[Nginx Container] -->|HTTP| A[Application Container]
    A -->|PostgreSQL| D[Database Container]
    N --- NET[Docker Bridge Network]
    A --- NET
    D --- NET
```

Avoid using a container's dynamically assigned IP address in application configuration. Use service names instead.

If the database is managed outside Docker, configure its hostname and network access appropriately.

# 🗁 Add a Database Container When Required

For a self-contained deployment, a database can run as a separate service.

Example PostgreSQL service:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DATABASE_HOST: db
      DATABASE_PORT: 5432
    depends_on:
      db:
        condition: service_healthy
    networks:
      - app-network

  db:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: myapp_user
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U "$$POSTGRES_USER" -d "$$POSTGRES_DB"
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

Add `POSTGRES_PASSWORD` to the deployment environment or a protected environment file.

The example demonstrates container networking and persistent storage. For production, use a secret-management solution, configure database backups, restrict database access, and evaluate whether a managed database service is more appropriate.

`depends_on` with `condition: service_healthy` delays application startup until the database health check succeeds. Applications should still implement connection retries because dependencies can become unavailable after startup.

# 🗁 Configure Persistent Storage

Container writable layers are temporary. Data that must survive container replacement should be stored in a volume or an appropriate external storage service.

Create a named volume:

```bash
docker volume create myapp-data
```

Inspect it:

```bash
docker volume inspect myapp-data
```

Use it in Compose:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0
    volumes:
      - myapp-data:/app/storage

volumes:
  myapp-data:
```

For database data, use a dedicated volume such as `postgres-data`.

Do not assume that a Docker volume is a backup. Back up persistent data independently and test restoration procedures.

# 🗁 Configure Nginx as a Reverse Proxy

Nginx can receive public traffic and forward requests to the application.

There are two common deployment arrangements:

* Run Nginx directly on the host and publish the application to a loopback address.
* Run Nginx in a container and connect it to the application through a shared Docker network.

The following example uses host-installed Nginx.

Update the application service in `compose.yaml` to publish the port only on loopback:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0
    container_name: myapp
    restart: unless-stopped

    env_file:
      - .env

    ports:
      - "127.0.0.1:3000:3000"

    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

Apply the configuration:

```bash
docker compose up -d
```

Binding the host port to `127.0.0.1` prevents direct access through the server's public network interfaces.

Install Nginx:

```bash
sudo apt update
sudo apt install -y nginx
```

Create a site configuration:

```bash
sudo nano /etc/nginx/sites-available/myapp
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name app.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 10s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

Enable the site:

```bash
sudo ln -s /etc/nginx/sites-available/myapp \
  /etc/nginx/sites-enabled/myapp
```

Remove the default site if it is not needed:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Test the reverse proxy locally:

```bash
curl -I http://127.0.0.1
```

Test the domain after DNS has been configured:

```bash
curl -I http://app.example.com
```

# 🗁 Configure the Firewall

Allow SSH:

```bash
sudo ufw allow OpenSSH
```

Allow HTTP and HTTPS:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable UFW:

```bash
sudo ufw enable
```

Check the firewall:

```bash
sudo ufw status verbose
```

Do not expose the application's internal port publicly when Nginx is intended to be the only public entry point.

Docker manipulates host networking rules and can affect how traffic interacts with UFW. Verify actual reachability from an external machine and apply appropriate host firewall or network-level filtering. Do not rely on UFW rules alone to protect ports published by Docker.

# 🗁 Configure HTTPS

For a public domain, configure TLS using Let's Encrypt and Certbot.

Install Certbot and its Nginx integration:

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Ensure the domain resolves to the server and that ports 80 and 443 are reachable.

Request a certificate:

```bash
sudo certbot --nginx -d app.example.com
```

Follow the interactive prompts.

Verify HTTPS:

```bash
curl -I https://app.example.com
```

Check certificate information:

```bash
sudo certbot certificates
```

Test automatic renewal:

```bash
sudo certbot renew --dry-run
```

Certbot normally installs a renewal timer. Verify that it is enabled:

```bash
systemctl list-timers | grep certbot
```

For production systems, monitor certificate expiration and ensure renewal failures generate an alert.

# 🗁 Configure Application Updates

A deployment should use a controlled release process rather than modifying a running container manually.

For a new release:

* Build a new image.
* Assign a unique version tag.
* Push the image to the registry.
* Update the Compose image reference.
* Pull the new image.
* Recreate the application container.
* Verify health and application behavior.

For example, change the image reference in `compose.yaml`:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.1.0
```

Pull the new image:

```bash
docker compose pull app
```

Recreate the application:

```bash
docker compose up -d --no-deps app
```

Check the deployment:

```bash
docker compose ps
docker compose logs --tail=100 app
```

Test the health endpoint through the reverse proxy:

```bash
curl -fsS https://app.example.com/health
```

A successful container start does not guarantee that the application is functioning correctly. Verify the application's actual behavior after each deployment.

# 🗁 Implement a Simple Deployment Script

A deployment script can standardize the update process.

Create `/opt/myapp/deploy.sh`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_DIR="/opt/myapp"
COMPOSE_FILE="${APP_DIR}/compose.yaml"
SERVICE="app"

cd "$APP_DIR"

echo "Validating Compose configuration..."
docker compose -f "$COMPOSE_FILE" config --quiet

echo "Pulling application image..."
docker compose -f "$COMPOSE_FILE" pull "$SERVICE"

echo "Updating application..."
docker compose -f "$COMPOSE_FILE" up -d \
  --no-deps "$SERVICE"

echo "Waiting for application health..."

for attempt in $(seq 1 30); do
  status="$(
    docker inspect \
      --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
      myapp 2>/dev/null || true
  )"

  if [ "$status" = "healthy" ]; then
    echo "Application is healthy."
    exit 0
  fi

  sleep 2
done

echo "Application did not become healthy."
docker compose -f "$COMPOSE_FILE" logs --tail=100 "$SERVICE"
exit 1
```

Make it executable:

```bash
chmod 750 /opt/myapp/deploy.sh
```

Run it:

```bash
/opt/myapp/deploy.sh
```

This script assumes the container is named `myapp` and has a Docker health check. If the container name or health-check configuration changes, update the script accordingly.

For critical production deployments, extend the process with:

* A deployment lock to prevent concurrent releases.
* A recorded previous image digest.
* Application-level smoke tests.
* A failure notification.
* A rollback procedure.
* A maintenance strategy for database migrations.

# 🗁 Configure Automated Deployment with CI/CD

A CI/CD pipeline can build and publish the image automatically and deploy it to the server.

A typical workflow:

```mermaid
flowchart TD
    A[Developer Pushes Code] --> B[CI Pipeline]
    B --> C[Run Tests]
    C --> D[Build Docker Image]
    D --> E[Scan Image]
    E --> F[Push Versioned Image]
    F --> G[Deployment Approval]
    G --> H[Server Pulls Image]
    H --> I[Recreate Container]
    I --> J[Health Check]
    J --> K{Healthy?}
    K -->|Yes| L[Deployment Successful]
    K -->|No| M[Rollback and Alert]
```

A practical pipeline should:

* Run tests before building a release image.
* Scan dependencies and the resulting image.
* Authenticate to the registry using protected credentials.
* Use immutable release tags or image digests.
* Require approval for production when appropriate.
* Deploy through SSH or a controlled deployment agent.
* Verify the application after deployment.
* Record the deployed image version.

Do not expose the Docker daemon directly to the public internet for CI/CD access.

# 🗁 Monitor Containers

List running containers:

```bash
docker ps
```

Include stopped containers:

```bash
docker ps -a
```

View resource usage:

```bash
docker stats
```

View application logs:

```bash
docker compose logs app
```

Follow logs:

```bash
docker compose logs -f app
```

Show recent logs:

```bash
docker compose logs --tail=100 app
```

Inspect container state:

```bash
docker inspect myapp
```

Check restart count:

```bash
docker inspect \
  --format='{{.RestartCount}}' \
  myapp
```

Check Docker service status:

```bash
sudo systemctl status docker
```

Check Docker daemon logs:

```bash
sudo journalctl -u docker -n 100 --no-pager
```

Monitor at least:

* Container availability.
* Application health-check status.
* CPU and memory consumption.
* Disk usage.
* Restart counts.
* Application errors.
* HTTP response status and latency.
* Registry pull and deployment failures.
* TLS certificate expiration.

# 🗁 Configure Docker Log Rotation

Docker's `json-file` logging driver can consume significant disk space if logs are not rotated.

The Compose configuration can limit log size:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0

    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
```

This configuration limits each container's retained JSON log files to approximately five files of up to 10 MB each.

For larger deployments, consider a centralized logging platform and configure retention, access controls, and alerting.

# 🗁 Manage Disk Space

Check filesystem usage:

```bash
df -h
```

Check Docker disk usage:

```bash
docker system df
```

Inspect detailed Docker disk usage:

```bash
docker system df -v
```

List images:

```bash
docker image ls
```

List volumes:

```bash
docker volume ls
```

Remove unused build cache:

```bash
docker builder prune
```

Remove unused images:

```bash
docker image prune
```

Remove stopped containers and unused networks:

```bash
docker container prune
docker network prune
```

Review all cleanup operations before confirming them.

Avoid blindly running:

```bash
docker system prune -a --volumes
```

This can remove resources needed by other applications and may delete volumes containing persistent data. Never remove production database volumes as part of routine cleanup.

# 🗁 Back Up Persistent Data

A deployment is not production-ready without a tested backup strategy.

For a PostgreSQL container, create a logical backup:

```bash
docker compose exec -T db \
  pg_dump -U myapp_user -d myapp \
  > myapp-backup.sql
```

Restore into an appropriate database:

```bash
cat myapp-backup.sql | \
  docker compose exec -T db \
  psql -U myapp_user -d myapp
```

These commands assume the Compose service is named `db` and that the database credentials and permissions are configured correctly.

For production:

* Store backups outside the application server.
* Encrypt backups at rest and in transit.
* Restrict backup access.
* Define retention periods.
* Automate backup verification.
* Test restoration regularly.
* Consider point-in-time recovery for critical databases.

A Docker volume alone is not a backup strategy.

# 🗁 Roll Back to a Previous Image

Keep the previous image version available in the registry.

If release `1.1.0` causes a problem, change the Compose file back to the previous version:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0
```

Pull the previous image:

```bash
docker compose pull app
```

Recreate the application:

```bash
docker compose up -d --no-deps app
```

Verify:

```bash
docker compose ps
docker compose logs --tail=100 app
curl -fsS https://app.example.com/health
```

Rollback is not always as simple as changing the image tag. Database migrations and persistent data changes may not be backward-compatible.

Use backward-compatible migration patterns, such as expand-and-contract migrations, when application releases need to coexist with old and new database schemas.

# 🗁 Troubleshoot Common Problems

### 🖆 Container Exits Immediately

Inspect the container:

```bash
docker ps -a
```

Check logs:

```bash
docker logs myapp
```

Inspect the exit code:

```bash
docker inspect \
  --format='{{.State.ExitCode}}' \
  myapp
```

Common causes:

* Application startup errors.
* Missing environment variables.
* Incorrect startup command.
* Missing runtime dependencies.
* Incorrect file permissions.
* Failed database connections.

### 🖆 Application Is Not Reachable

Check container status:

```bash
docker compose ps
```

Check whether the application listens inside the container:

```bash
docker exec myapp \
  node -e "fetch('http://127.0.0.1:3000/health').then(r => console.log(r.status)).catch(console.error)"
```

Check host port mappings:

```bash
docker port myapp
```

Check the host listener:

```bash
sudo ss -lntp
```

Verify:

* The application listens on `0.0.0.0` inside the container.
* The correct container port is used.
* The host port mapping is correct.
* Nginx points to the correct upstream.
* Firewall and cloud network rules permit the intended traffic.

### 🖆 Image Pull Fails

Check the image reference:

```bash
docker compose config
```

Authenticate again if necessary:

```bash
docker login
```

Try pulling the image manually:

```bash
docker pull docker.io/exampleuser/myapp:1.0.0
```

Common causes include incorrect repository names, missing tags, insufficient registry permissions, expired credentials, and network connectivity problems.

### 🖆 Container Cannot Connect to Database

Inspect the application and database networks:

```bash
docker network ls
docker network inspect myapp_app-network
```

Check DNS resolution from the application container:

```bash
docker exec myapp node -e \
  "require('node:dns').lookup('db', console.log)"
```

Verify:

* Both services share a network.
* The database service name is correct.
* The database listens on the expected port.
* Credentials and database names are correct.
* The database is ready to accept connections.
* Host firewall or external network policies permit the connection when using an external database.

### 🖆 Container Keeps Restarting

Inspect restart count and state:

```bash
docker inspect \
  --format='{{.State.Status}} {{.RestartCount}}' \
  myapp
```

Review logs:

```bash
docker logs --tail=200 myapp
```

Investigate:

* Application crashes.
* Invalid configuration.
* Memory exhaustion.
* Failed dependency connections.
* Incorrect health checks.
* Host resource shortages.

### 🖆 Nginx Returns 502 Bad Gateway

Check Nginx logs:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Check the application port:

```bash
curl -v http://127.0.0.1:3000/health
```

Verify that the application container is running, the host port is correctly published, and the Nginx upstream address matches the actual binding.

### 🖆 Docker Runs Out of Disk Space

Check disk usage:

```bash
df -h
docker system df
```

Identify large log files and unused images. Apply safe cleanup procedures and review volume usage before deleting anything.

# 🗁 Production Security Best Practices

**Image security**

* Use trusted and maintained base images.
* Pin production images to immutable versions or digests.
* Scan images for known vulnerabilities.
* Rebuild images regularly to include security updates.
* Keep runtime images minimal.
* Avoid embedding secrets in image layers.

**Container security**

* Run processes as non-root users.
* Avoid privileged containers.
* Drop unnecessary Linux capabilities.
* Use read-only filesystems where practical.
* Apply resource limits.
* Restrict host mounts.
* Avoid mounting the Docker socket into application containers.

**Network security**

* Publish only required ports.
* Bind internal application ports to loopback when using host Nginx.
* Separate application and database networks where appropriate.
* Restrict database access.
* Use HTTPS for public traffic.
* Do not expose the Docker daemon publicly.

**Host security**

* Keep the operating system and Docker Engine updated.
* Restrict SSH access.
* Use key-based SSH authentication.
* Apply firewall and cloud network rules.
* Monitor authentication and system logs.
* Maintain tested backups.

**Operational security**

* Use separate deployment and application identities.
* Restrict registry credentials.
* Store secrets in a dedicated secret-management system.
* Use immutable image references.
* Record deployments and changes.
* Test rollback procedures.
* Monitor application health and resource consumption.

# 🗁 Configure Resource Limits

Docker Compose supports CPU and memory constraints.

Example:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0

    mem_limit: 512m
    cpus: 1.0

    restart: unless-stopped
```

These limits help prevent one container from consuming all available host resources.

Choose values based on measured application requirements. A memory limit that is too low can cause the application to be terminated, while an unnecessarily high limit can reduce capacity available to other services.

# 🗁 Configure Graceful Shutdown

Docker sends a termination signal to the container's main process when stopping it. The application should handle the signal and close resources cleanly.

Example Node.js shutdown handling:

```javascript
const shutdown = async (signal) => {
  console.log(`${signal} received. Shutting down...`);

  server.close((error) => {
    if (error) {
      console.error("Shutdown failed:", error);
      process.exit(1);
    }

    console.log("HTTP server closed.");
    process.exit(0);
  });
};

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

Configure a suitable grace period:

```yaml
services:
  app:
    image: docker.io/exampleuser/myapp:1.0.0
    stop_grace_period: 30s
```

The application should stop accepting new requests, finish or safely terminate active work, close database connections, and exit before the grace period expires.

# 🗁 Understand Deployment Availability

A basic single-container Compose deployment usually recreates the application container during an update. Requests may fail briefly while the replacement starts.

For higher availability, consider:

* Multiple application replicas behind a load balancer.
* Rolling or blue-green deployment strategies.
* Externalized session and application state.
* Readiness checks before routing traffic.
* Database migration compatibility.
* Multiple hosts or an orchestration platform such as Kubernetes.

Docker Compose is suitable for many single-host applications, but it is not a complete multi-host orchestration system.

# 🗁 Deployment Checklist

Use this checklist before and after a production deployment.

* [ ] Server packages are updated.
* [ ] Docker Engine and Compose are installed.
* [ ] Docker permissions are restricted.
* [ ] Application image builds successfully.
* [ ] Image is tagged with a unique release version.
* [ ] Image has been pushed to the registry.
* [ ] Registry authentication works.
* [ ] Production environment variables are configured securely.
* [ ] Compose configuration passes validation.
* [ ] Persistent data storage is configured.
* [ ] Database connectivity is verified.
* [ ] Application health check is working.
* [ ] Nginx reverse proxy is configured.
* [ ] Firewall rules expose only required ports.
* [ ] HTTPS certificate is installed and renewal is configured.
* [ ] Logs and resource usage are monitored.
* [ ] Backups are configured and restoration is tested.
* [ ] Rollback procedure is documented and tested.
* [ ] Application behavior is verified after deployment.

# 🗁 Useful Docker Commands

| Task | Command |
|---|---|
| Show Docker version | `docker version` |
| Show Compose version | `docker compose version` |
| List running containers | `docker ps` |
| List all containers | `docker ps -a` |
| List images | `docker image ls` |
| Pull an image | `docker pull IMAGE` |
| Build an image | `docker build -t NAME:TAG .` |
| Start Compose services | `docker compose up -d` |
| Stop Compose services | `docker compose down` |
| Restart a service | `docker compose restart SERVICE` |
| Pull Compose images | `docker compose pull` |
| View Compose logs | `docker compose logs -f` |
| Inspect a container | `docker inspect CONTAINER` |
| View resource usage | `docker stats` |
| List volumes | `docker volume ls` |
| List networks | `docker network ls` |
| Check Docker disk usage | `docker system df` |

# 🗁 Clean Up the Deployment

To stop and remove the Compose containers and networks:

```bash
cd /opt/myapp
docker compose down
```

This does not normally remove named volumes.

To remove the deployment's containers, networks, and its declared named volumes:

```bash
docker compose down --volumes
```

Use the second command only when you intentionally want to delete the associated persistent volume data.

Remove an unused image when appropriate:

```bash
docker image rm myapp:1.0.0
```

Do not remove images or volumes that are still required by other deployments.

# 🗁 Official Documentation

* [Docker Engine Installation on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
* [Docker Engine](https://docs.docker.com/engine/)
* [Docker Compose](https://docs.docker.com/compose/)
* [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)
* [Docker Build](https://docs.docker.com/build/)
* [Docker Networking](https://docs.docker.com/engine/network/)
* [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
* [Docker Security](https://docs.docker.com/engine/security/)
* [Docker Logging](https://docs.docker.com/engine/logging/)
* [Nginx Documentation](https://nginx.org/en/docs/)
* [Certbot Documentation](https://eff-certbot.readthedocs.io/)

# 🗁 Summary

A reliable Docker deployment involves more than starting a container. It requires a reproducible image build, controlled registry publishing, secure runtime configuration, persistent storage, network isolation, reverse proxy configuration, HTTPS, health checks, monitoring, backups, and a tested rollback process.

Docker Compose provides a practical way to manage application containers and their dependencies on a single server. For larger or highly available environments, use an orchestration and deployment strategy that supports the required scaling, resilience, and operational controls.
