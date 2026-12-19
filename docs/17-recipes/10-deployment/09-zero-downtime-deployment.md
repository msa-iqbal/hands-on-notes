# Zero-Downtime Deployment

Zero-downtime deployment is a release strategy that allows an application to be updated without interrupting service availability.

Instead of stopping the running application before deploying a new version, the deployment process prepares the new release while the current version continues serving requests. Traffic is switched only after the new version is ready.

This approach is especially useful for:

* Production web applications.
* Public APIs.
* E-commerce platforms.
* SaaS applications.
* Business-critical services.
* Applications that require continuous availability.

A zero-downtime deployment aims to avoid user-visible service interruption during application releases. It does not automatically guarantee uninterrupted service if the infrastructure, database, network, or application has an independent failure.

### 🖆 Deployment Architecture

```mermaid
flowchart TD
    A["Users"] --> B["Load Balancer or Nginx"]
    B --> C["Current Application"]
    B -.-> D["New Application Release"]
    D --> E["Health Checks"]
    E --> F{"Healthy?"}
    F -->|No| G["Keep Current Release"]
    F -->|Yes| H["Switch Traffic"]
    H --> D
    H --> I["Retire Old Release"]
```

# 🗁 Understand Deployment Strategies

Different deployment strategies provide different levels of availability, infrastructure requirements, and rollback complexity.

### 🖆 Traditional Stop-and-Start Deployment

The application is stopped, updated, and started again.

```mermaid
flowchart TD
    A["Application Running"] --> B["Stop Application"]
    B --> C["Replace Application Files"]
    C --> D["Start New Version"]
    D --> E["Application Available"]
```

Example:

```bash
sudo systemctl stop myapp

cd /var/www/myapp
git pull origin main
npm install --omit=dev

sudo systemctl start myapp
```

This method creates an interruption while the application is stopped and restarted.

It is simple, but unsuitable when uninterrupted availability is important.

### 🖆 Rolling Deployment

A rolling deployment updates application instances gradually.

For example, an application may run four instances. One instance is replaced at a time while the remaining instances continue serving traffic.

```mermaid
flowchart TD
    A["Four Old Instances"] --> B["Replace Instance 1"]
    B --> C["Replace Instance 2"]
    C --> D["Replace Instance 3"]
    D --> E["Replace Instance 4"]
    E --> F["All Instances Updated"]
```

Advantages:

* Gradual release.
* Lower additional infrastructure requirements.
* Allows health checks between updates.
* Useful for orchestrated application environments.

Limitations:

* Old and new versions run simultaneously.
* Application instances must be compatible with shared data and sessions.
* A bad release can affect traffic before the rollout is complete.

### 🖆 Blue-Green Deployment

Blue-green deployment maintains two separate application environments.

* Blue represents the currently active version.
* Green represents the new version.

The new version is deployed and tested in the inactive environment. Traffic is switched after validation.

```mermaid
flowchart TD
    A["Users"] --> B["Load Balancer"]
    B --> C["Blue Environment"]
    B -.-> D["Green Environment"]
    D --> E["Deploy New Release"]
    E --> F["Run Health Checks"]
    F --> G{"Healthy?"}
    G -->|No| H["Keep Blue Active"]
    G -->|Yes| I["Switch Traffic to Green"]
    I --> J["Green Becomes Active"]
    J --> K["Blue Retained for Rollback"]
```

Advantages:

* Clear separation between releases.
* Fast traffic switching.
* Straightforward application rollback.
* Allows production-like testing before activation.

Limitations:

* Requires additional infrastructure capacity.
* Shared databases must support both application versions during transition.
* Background jobs and scheduled tasks require careful coordination.

### 🖆 Canary Deployment

Canary deployment releases a new version to a small percentage of users before expanding traffic.

For example:

```text
Old version: 95% of traffic
New version:  5% of traffic
```

If monitoring shows healthy behavior, the new version receives progressively more traffic.

```mermaid
flowchart TD
    A["Deploy New Version"] --> B["Route 5% Traffic"]
    B --> C["Monitor Errors and Latency"]
    C --> D{"Healthy?"}
    D -->|No| E["Stop Rollout"]
    D -->|Yes| F["Increase to 25%"]
    F --> G["Monitor Again"]
    G --> H{"Healthy?"}
    H -->|No| E
    H -->|Yes| I["Increase to 100%"]
```

Advantages:

* Limits the initial impact of a faulty release.
* Uses real production traffic for validation.
* Supports gradual risk reduction.

Limitations:

* Requires traffic routing and monitoring capabilities.
* User sessions may experience different application versions.
* Requires reliable metrics and rollout criteria.

# 🗁 Choose a Deployment Strategy

| Strategy | Additional infrastructure | Traffic switching | Rollback complexity | Typical use |
|---|---|---|---|---|
| Stop-and-start | Low | Application restart | Medium | Small applications |
| Rolling | Low to medium | Gradual | Medium | Multi-instance applications |
| Blue-green | High | Immediate or controlled | Low for application version | Production services |
| Canary | Medium to high | Gradual percentage | Medium | High-traffic applications |

The appropriate strategy depends on availability requirements, infrastructure capacity, application architecture, and operational complexity.

# 🗁 Prepare the Application for Zero-Downtime Deployment

A deployment strategy cannot compensate for an application that is not designed to run safely across multiple versions.

### 🖆 Handle Application State

Avoid storing important user sessions or uploaded files only inside an individual application process.

Use shared or external storage where appropriate.

Examples:

* Redis for distributed sessions and caching.
* PostgreSQL or MySQL for persistent application data.
* Object storage for uploaded files.
* Shared storage for application assets when required.

If a user session exists only in one application instance, switching traffic may interrupt that user's session.

### 🖆 Use Graceful Shutdown

An application should stop accepting new requests and allow existing requests to finish before terminating.

Example Node.js application:

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    if (req.url === "/health") {
        res.writeHead(200, {
            "Content-Type": "application/json"
        });

        return res.end(JSON.stringify({
            status: "ok"
        }));
    }

    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Application is running");
});

const PORT = process.env.PORT || 3000;

server.listen(PORT, "127.0.0.1", () => {
    console.log(`Server listening on port ${PORT}`);
});

function shutdown(signal) {
    console.log(`${signal} received. Starting graceful shutdown.`);

    server.close((error) => {
        if (error) {
            console.error("Shutdown failed:", error);
            process.exit(1);
        }

        console.log("Server stopped gracefully.");
        process.exit(0);
    });

    setTimeout(() => {
        console.error("Graceful shutdown timeout reached.");
        process.exit(1);
    }, 30000).unref();
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

The server stops accepting new connections through `server.close()` and waits for active connections to finish.

For production applications, also handle:

* Database connection cleanup.
* Background worker shutdown.
* Message queue consumers.
* WebSocket connections.
* Long-running requests.
* In-flight transactions.

A production shutdown timeout should be coordinated with the process manager and load balancer.

### 🖆 Implement Health Checks

A health endpoint allows the deployment system to determine whether an application instance is ready.

Example:

```javascript
app.get("/health", (req, res) => {
    res.status(200).json({
        status: "healthy",
        timestamp: new Date().toISOString()
    });
});
```

A readiness check should indicate whether the instance can safely receive traffic.

A liveness check should indicate whether the application process is functioning.

These checks have different purposes:

| Check | Purpose |
|---|---|
| Liveness | Determines whether the application process is alive. |
| Readiness | Determines whether the application can accept traffic. |
| Startup | Determines whether the application has completed initialization. |

Avoid making a liveness endpoint depend on every external service. A temporary database outage should not necessarily cause every application process to restart repeatedly.

### 🖆 Ensure Database Compatibility

Database schema changes are one of the most important challenges in zero-downtime deployment.

During a rolling or blue-green release, old and new application versions may access the same database simultaneously.

Use an expand-and-contract migration strategy:

```mermaid
flowchart TD
    A["Current Schema"] --> B["Expand Schema"]
    B --> C["Deploy Compatible Application"]
    C --> D["Migrate Data"]
    D --> E["Switch All Traffic"]
    E --> F["Verify Old Code Is Retired"]
    F --> G["Contract Schema"]
```

The process generally involves:

* Adding new columns or tables without immediately removing old structures.
* Deploying code that supports both old and new schema representations.
* Migrating existing data.
* Switching application behavior to the new representation.
* Removing obsolete schema elements only after old application versions no longer depend on them.

Example PostgreSQL migration:

```sql
ALTER TABLE users
ADD COLUMN display_name VARCHAR(150);
```

The new column can initially be nullable, allowing older application code to continue working.

After deploying compatible application code and migrating data, constraints or obsolete columns can be changed in a later release.

Avoid destructive database changes in the same release that introduces new application code unless compatibility has been explicitly established.

# 🗁 Deploy Using Nginx and Multiple Application Instances

A practical zero-downtime approach for a Node.js application is to run two application instances behind Nginx.

Example:

```text
Blue application: 127.0.0.1:3001
Green application: 127.0.0.1:3002
Nginx:             Public HTTP/HTTPS entry point
```

Only one application instance receives production traffic at a time.

### 🖆 Create the Application Directory Structure

Create separate directories for releases and shared data:

```bash
sudo mkdir -p /var/www/myapp/releases
sudo mkdir -p /var/www/myapp/shared
sudo mkdir -p /var/www/myapp/shared/logs
```

Create a dedicated deployment user:

```bash
sudo adduser deploy
```

Set ownership:

```bash
sudo chown -R deploy:deploy /var/www/myapp
```

A typical directory structure:

```text
/var/www/myapp/
├── current -> releases/20261205-120000
├── releases/
│   ├── 20261205-100000/
│   ├── 20261205-120000/
│   └── 20261205-140000/
└── shared/
    ├── .env
    └── logs/
```

The `current` symbolic link identifies the active release.

Each release directory contains a separate application version.

Shared configuration and persistent data remain outside release directories.

### 🖆 Create an Application Configuration File

Create a shared environment file:

```bash
sudo nano /var/www/myapp/shared/.env
```

Example:

```env
NODE_ENV=production
PORT=3001
APP_NAME=myapp
```

Set restrictive permissions:

```bash
sudo chown deploy:deploy /var/www/myapp/shared/.env
sudo chmod 600 /var/www/myapp/shared/.env
```

Do not commit production secrets to the repository.

### 🖆 Prepare a Release

Create a release directory using a timestamp or unique release identifier:

```bash
RELEASE_ID=$(date +%Y%m%d-%H%M%S)

mkdir -p "/var/www/myapp/releases/$RELEASE_ID"
```

Clone or copy the application source into the release directory.

Example using Git:

```bash
git clone --depth 1 \
  --branch main \
  https://github.com/example/myapp.git \
  "/var/www/myapp/releases/$RELEASE_ID"
```

For private repositories, use a properly configured deployment key or secure CI/CD checkout mechanism.

Install production dependencies:

```bash
cd "/var/www/myapp/releases/$RELEASE_ID"

npm ci --omit=dev
```

Create a symbolic link to shared configuration:

```bash
ln -s /var/www/myapp/shared/.env \
  "/var/www/myapp/releases/$RELEASE_ID/.env"
```

The release is now prepared without changing the currently active application.

### 🖆 Start the New Application Instance

A deployment can run the new version on an inactive port while the current version continues serving requests.

For example:

```text
Current release: 127.0.0.1:3001
New release:     127.0.0.1:3002
```

The application must support port configuration through environment variables.

A production implementation should use a process manager such as systemd, PM2, or an orchestrator to manage both instances.

For a systemd-based implementation, create a template unit:

```bash
sudo nano /etc/systemd/system/myapp@.service
```

Add:

```ini
[Unit]
Description=MyApp instance on port %i
After=network.target

[Service]
Type=simple
User=deploy
Group=deploy
WorkingDirectory=/var/www/myapp/current

Environment=NODE_ENV=production
Environment=PORT=%i
EnvironmentFile=-/var/www/myapp/shared/.env

ExecStart=/usr/bin/node server.js

Restart=on-failure
RestartSec=5

KillSignal=SIGTERM
TimeoutStopSec=35

[Install]
WantedBy=multi-user.target
```

This example assumes:

* Node.js is installed at `/usr/bin/node`.
* The application entry point is `server.js`.
* The environment file and release layout are correctly configured.

A production deployment should ensure that the selected release directory is used as the service working directory. For independent blue-green instances, separate service definitions or explicit release-specific working directories can be used instead of relying on a shared `current` symlink.

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Start the current instance:

```bash
sudo systemctl enable --now myapp@3001
```

Start the new instance when its release is prepared:

```bash
sudo systemctl start myapp@3002
```

For a true independent blue-green setup, ensure each instance runs the intended release rather than both resolving through the same active symlink.

### 🖆 Verify the New Instance

Check the service:

```bash
sudo systemctl status myapp@3002
```

Test its health endpoint:

```bash
curl -f http://127.0.0.1:3002/health
```

Verify the expected release version:

```bash
curl -s http://127.0.0.1:3002/version
```

A version endpoint can return a build identifier:

```json
{
  "version": "20261205-140000",
  "status": "healthy"
}
```

Before switching traffic, verify:

* Application process is running.
* Health endpoint returns success.
* Required dependencies are available.
* Database compatibility is maintained.
* Expected application version is running.
* Logs contain no critical startup errors.

### 🖆 Configure Nginx Upstream

Create an Nginx upstream configuration:

```bash
sudo nano /etc/nginx/conf.d/myapp-upstream.conf
```

Add:

```nginx
upstream myapp_backend {
    server 127.0.0.1:3001;
    keepalive 32;
}
```

Configure the application virtual host:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com;

    location / {
        proxy_pass http://myapp_backend;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

For an HTTPS production site, retain the existing TLS configuration and apply the upstream change inside its HTTPS server block.

### 🖆 Switch Traffic to the New Instance

After the new application passes its health checks, update the upstream:

```nginx
upstream myapp_backend {
    server 127.0.0.1:3002;
    keepalive 32;
}
```

Validate the configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Nginx reloads its configuration gracefully. Existing workers can finish handling active connections while new workers use the updated configuration.

Verify the application:

```bash
curl -f http://example.com/health
```

Check the returned version:

```bash
curl -s http://example.com/version
```

Keep the previous application instance running until the new version has been verified.

The old instance can then be stopped:

```bash
sudo systemctl stop myapp@3001
```

The exact traffic-switching process should account for active connections, WebSockets, long-running requests, and any load balancer in front of Nginx.

# 🗁 Use Symbolic Links for Release Switching

Symbolic-link-based deployments are useful when an application is served directly from a release directory.

The active release can be changed by updating a `current` symlink.

Inspect the current release:

```bash
readlink -f /var/www/myapp/current
```

Prepare the new release:

```bash
RELEASE_ID=20261205-140000
```

Create or update the symbolic link:

```bash
ln -sfn \
  "/var/www/myapp/releases/$RELEASE_ID" \
  /var/www/myapp/current
```

The command changes the directory referenced by `current`.

For production deployments, perform the switch using a controlled deployment script that validates the release and handles failures.

If the application is managed by systemd, PM2, or another process manager, make sure the process actually starts using the new release. Changing a symlink alone does not replace the code already loaded into a running process.

# 🗁 Implement Health Checks Before Traffic Switching

Health checks are essential for deciding whether a new release can receive production traffic.

A simple shell check:

```bash
#!/usr/bin/env bash

set -euo pipefail

URL="http://127.0.0.1:3002/health"

for attempt in {1..10}; do
    if curl --fail --silent "$URL" >/dev/null; then
        echo "Application is healthy."
        exit 0
    fi

    echo "Waiting for application startup..."
    sleep 3
done

echo "Application failed health checks."
exit 1
```

Save it as:

```text
scripts/health-check.sh
```

Make it executable:

```bash
chmod +x scripts/health-check.sh
```

Run it:

```bash
./scripts/health-check.sh
```

The deployment pipeline should stop if health checks fail.

A stronger readiness check can verify critical dependencies without making temporary dependency failures cause unnecessary application restarts.

# 🗁 Automate Zero-Downtime Deployment

A deployment script can automate the release preparation and validation process.

The following example illustrates the major steps. It assumes a deployment environment where the inactive port and release-specific application process are configured correctly.

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_DIR="/var/www/myapp"
RELEASES_DIR="$APP_DIR/releases"
SHARED_DIR="$APP_DIR/shared"

RELEASE_ID=$(date +%Y%m%d-%H%M%S)
RELEASE_DIR="$RELEASES_DIR/$RELEASE_ID"

NEW_PORT=3002
OLD_PORT=3001

REPOSITORY="https://github.com/example/myapp.git"

echo "Preparing release: $RELEASE_ID"

mkdir -p "$RELEASE_DIR"

cleanup() {
    echo "Deployment failed. Cleaning up incomplete release."
    rm -rf "$RELEASE_DIR"
}

trap cleanup ERR

git clone --depth 1 \
    --branch main \
    "$REPOSITORY" \
    "$RELEASE_DIR"

cd "$RELEASE_DIR"

npm ci --omit=dev

ln -s "$SHARED_DIR/.env" "$RELEASE_DIR/.env"

echo "Release prepared."

echo "Start the new application instance using port $NEW_PORT."

# Start the release using a release-specific process configuration.
# The exact command depends on the selected process manager.

echo "Running health checks."

for attempt in {1..10}; do
    if curl --fail --silent \
        "http://127.0.0.1:$NEW_PORT/health" >/dev/null; then
        echo "New release is healthy."
        break
    fi

    if [ "$attempt" -eq 10 ]; then
        echo "Health checks failed."
        exit 1
    fi

    sleep 3
done

echo "Switching Nginx traffic to port $NEW_PORT."

# Update the Nginx upstream configuration here.
# Validate the configuration before reloading Nginx.

sudo nginx -t
sudo systemctl reload nginx

echo "Verifying production endpoint."

curl --fail --silent \
    https://example.com/health >/dev/null

echo "Deployment completed successfully."

trap - ERR
```

This is a deployment workflow template, not a drop-in production script. The process-manager start command and Nginx upstream update must be implemented for the actual environment.

A production deployment script should also:

* Acquire a deployment lock to prevent concurrent releases.
* Verify the release identifier.
* Check out an immutable commit or artifact.
* Verify dependency installation.
* Run database compatibility checks.
* Start the new application using its release-specific working directory.
* Verify readiness and application version.
* Switch traffic only after successful validation.
* Preserve the previous release.
* Handle failed traffic switches.
* Record deployment metadata.
* Avoid deleting a release that is still serving traffic.

# 🗁 Deploy with Docker

Docker supports deployment patterns where multiple containers run different application versions.

Example:

```text
Nginx
  |
  +-- myapp-blue
  |
  +-- myapp-green
```

Build a new image:

```bash
docker build \
  -t myapp:20261205-140000 \
  .
```

Start the new container:

```bash
docker run -d \
  --name myapp-green \
  --restart unless-stopped \
  -p 127.0.0.1:3002:3000 \
  myapp:20261205-140000
```

Check container status:

```bash
docker ps
```

Inspect logs:

```bash
docker logs myapp-green
```

Check health:

```bash
curl -f http://127.0.0.1:3002/health
```

After successful validation, update the reverse proxy to send traffic to the new container.

Keep the previous container available until the new release is verified.

Docker Compose can manage both application instances, but traffic switching and health-check orchestration must be explicitly configured.

### 🖆 Docker Compose Example

```yaml
services:
  app-blue:
    image: myapp:blue
    restart: unless-stopped
    expose:
      - "3000"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 10s
      timeout: 3s
      retries: 3

  app-green:
    image: myapp:green
    restart: unless-stopped
    expose:
      - "3000"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 10s
      timeout: 3s
      retries: 3
```

This defines two application services. It does not by itself provide traffic switching.

A reverse proxy must be configured to route requests to the active service. Ensure that the services are attached to the same intended Docker network.

# 🗁 Monitor a Deployment

Monitoring helps determine whether a new release is operating correctly.

Track:

* HTTP 5xx response rate.
* HTTP 4xx response rate.
* Request latency.
* Application CPU usage.
* Memory consumption.
* Container restart count.
* Database connection errors.
* Queue processing failures.
* Failed background jobs.
* Health-check status.

### 🖆 Useful Linux Commands

Check CPU and memory:

```bash
top
```

Check memory:

```bash
free -h
```

Check disk usage:

```bash
df -h
```

Check systemd application logs:

```bash
sudo journalctl -u myapp@3002 -f
```

Check Nginx logs:

```bash
sudo tail -f /var/log/nginx/access.log
```

```bash
sudo tail -f /var/log/nginx/error.log
```

Check application health:

```bash
curl -i https://example.com/health
```

A deployment should be considered successful only after the new version passes both technical health checks and relevant application-level validation.

# 🗁 Handle Background Jobs and Scheduled Tasks

Running old and new application versions simultaneously can create duplicate background processing.

For example, both versions may attempt to process the same scheduled task.

Prevent this by using:

* A dedicated worker deployment.
* Distributed locks.
* Queue-level job uniqueness.
* Database advisory locks.
* A single active scheduler.
* Explicit worker shutdown and startup procedures.

Example PostgreSQL advisory lock:

```sql
SELECT pg_try_advisory_lock(123456);
```

The application should process the protected task only if the lock is acquired.

Release the lock when the task completes:

```sql
SELECT pg_advisory_unlock(123456);
```

Use a consistent lock identifier and ensure lock lifecycle handling is correct.

For long-running workers, drain or pause the old worker before starting a replacement when duplicate processing is not safe.

# 🗁 Common Deployment Problems

### 🖆 New Release Fails Health Checks

Possible causes:

* Application startup error.
* Missing environment variables.
* Database connection failure.
* Incorrect application port.
* Dependency installation failure.
* Invalid configuration.
* Unavailable external service.

Inspect logs:

```bash
sudo journalctl -u myapp@3002 -n 100 --no-pager
```

Do not switch production traffic until the new release is healthy.

### 🖆 Nginx Returns 502 Bad Gateway

Check the upstream application:

```bash
curl -I http://127.0.0.1:3002/health
```

Check the service:

```bash
sudo systemctl status myapp@3002
```

Inspect Nginx error logs:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

Verify that Nginx points to the correct application port and that the application is listening on the expected address.

### 🖆 Requests Fail During Traffic Switching

Possible causes:

* Nginx configuration error.
* New instance is not ready.
* Old instance stops too early.
* Active connections are interrupted.
* Session state is not shared.
* Database schema is incompatible.
* WebSocket connections are not handled correctly.

Keep the previous instance available until the new release has been verified.

### 🖆 Database Migration Breaks the Previous Version

Possible causes:

* A column was removed too early.
* A required column became non-nullable before old code was updated.
* A data migration changed values unexpectedly.
* New code expects schema changes that are not deployed yet.

Use backward-compatible expand-and-contract migrations and test old and new application versions against the transition schema.

### 🖆 Duplicate Background Jobs

Possible causes:

* Multiple scheduler instances are active.
* Old and new workers process the same queue.
* Distributed locks are missing.
* A scheduled task has no uniqueness protection.

Use a single active scheduler or reliable distributed coordination.

# 🗁 Zero-Downtime Deployment Best Practices

* Use immutable release artifacts.
* Keep application instances stateless where practical.
* Store persistent data outside release directories.
* Implement graceful shutdown.
* Add readiness and liveness checks.
* Verify new releases before switching traffic.
* Keep old instances available during the transition.
* Use backward-compatible database migrations.
* Coordinate background workers and scheduled tasks.
* Monitor latency, errors, and resource usage.
* Automate deployment validation.
* Prevent concurrent deployments.
* Keep deployment logs and release identifiers.
* Test rollback procedures regularly.
* Avoid destructive changes during application rollout.
* Document the traffic-switching and recovery process.

# 🗁 Deployment Checklist

* [ ] Application supports graceful shutdown.
* [ ] Health and readiness endpoints are implemented.
* [ ] Application state is stored outside individual instances.
* [ ] Shared configuration and secrets are protected.
* [ ] Database migrations are backward-compatible.
* [ ] New release is prepared separately from the active release.
* [ ] Dependencies are installed successfully.
* [ ] New application instance starts successfully.
* [ ] Health checks pass.
* [ ] Nginx or load balancer configuration is validated.
* [ ] Traffic is switched to the new release.
* [ ] Production endpoint is verified.
* [ ] Previous release remains available during validation.
* [ ] Background jobs and scheduled tasks are coordinated.
* [ ] Logs and metrics are monitored.
* [ ] Old release is retired only after successful validation.
* [ ] Rollback procedure is documented and tested.

# 🗁 Official Documentation

* [Nginx Documentation](https://nginx.org/en/docs/)
* [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
* [Docker Documentation](https://docs.docker.com/)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
* [Node.js HTTP Documentation](https://nodejs.org/api/http.html)
* [systemd Documentation](https://www.freedesktop.org/software/systemd/man/latest/)
* [PostgreSQL Documentation](https://www.postgresql.org/docs/)
* [Kubernetes Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
