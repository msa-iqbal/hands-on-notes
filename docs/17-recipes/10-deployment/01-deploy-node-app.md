# Deploy a Node.js Application

Deploying a Node.js application involves preparing the production environment, installing the required runtime, configuring application settings, managing dependencies, starting the application as a service, and exposing it through a web server or reverse proxy.

This guide demonstrates how to deploy a Node.js application to an Ubuntu Linux server using:

* Node.js LTS.
* npm for dependency management.
* A dedicated Linux deployment user.
* systemd for process management.
* Nginx as a reverse proxy.
* UFW for firewall management.
* Environment variables for configuration.
* HTTPS as the next deployment stage.

The approach is suitable for Express applications, REST APIs, backend services, and other Node.js web applications.

# 🗁 Deployment Architecture

The browser or API client connects to the server through HTTPS. Nginx receives the request and forwards it to the Node.js application running on an internal port.

```mermaid
flowchart TD
    CLIENT["Browser / API Client"] --> DNS["Domain DNS"]
    DNS --> FIREWALL["Server Firewall"]
    FIREWALL --> NGINX["Nginx Reverse Proxy"]
    NGINX --> APP["Node.js Application"]
    APP --> DB["Database"]
    APP --> CACHE["Cache"]
    APP --> LOGS["Application Logs"]
```

The Node.js application should normally listen on localhost rather than exposing its application port directly to the public internet.

# 🗁 Prerequisites

Before deployment, prepare the following:

* An Ubuntu server with administrative access.
* A public IP address or accessible private network.
* SSH access to the server.
* A Node.js application stored in a Git repository.
* A valid `package.json` file.
* A domain name, if public domain-based access is required.
* Database credentials and other required configuration values.
* An application entry point or production start script.

Update the server packages:

```bash
sudo apt update
sudo apt upgrade -y
```

Install basic utilities:

```bash
sudo apt install -y \
  curl \
  git \
  ca-certificates \
  build-essential \
  nginx \
  ufw
```

# 🗁 Prepare a Dedicated Deployment User

Avoid running the application as `root`.

Create a dedicated user:

```bash
sudo adduser --disabled-password --gecos "" deploy
```

Create the application directory:

```bash
sudo mkdir -p /var/www/node-app
sudo chown deploy:deploy /var/www/node-app
```

Create a release directory and shared configuration directory:

```bash
sudo -u deploy mkdir -p /var/www/node-app/releases
sudo -u deploy mkdir -p /var/www/node-app/shared
```

The deployment user should own application files but should not receive unrestricted administrative privileges.

# 🗁 Install Node.js

Install a supported Node.js LTS release using a trusted installation method.

Check the current Node.js release information:

<https://nodejs.org/en/about/previous-releases>

For Ubuntu, one installation approach is the official NodeSource repository.

Install the repository setup package for the selected supported major version. For example, replace `22` with the LTS major version selected for your application:

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x \
  | sudo -E bash -
```

Install Node.js:

```bash
sudo apt install -y nodejs
```

Verify the installation:

```bash
node --version
npm --version
```

Check the executable paths:

```bash
which node
which npm
```

The installed Node.js version should satisfy the `engines` requirement defined by the application.

Example `package.json`:

```json
{
  "name": "node-app",
  "version": "1.0.0",
  "private": true,
  "engines": {
    "node": ">=22"
  },
  "scripts": {
    "start": "node src/server.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Use a Node.js version supported by the application's dependencies and deployment platform rather than assuming every application supports the newest runtime.

# 🗁 Prepare the Node.js Application

The following example uses Express.

A simple project structure:

```text
node-app/
├── package.json
├── package-lock.json
├── .gitignore
├── .env.example
└── src/
    └── server.js
```

Create the application entry point:

```javascript
const express = require("express");

const app = express();

const PORT = Number(process.env.PORT) || 3000;
const HOST = process.env.HOST || "127.0.0.1";

app.use(express.json());

app.get("/", (req, res) => {
  res.json({
    message: "Node.js application is running",
    environment: process.env.NODE_ENV,
  });
});

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString(),
  });
});

const server = app.listen(PORT, HOST, () => {
  console.log(`Server listening on ${HOST}:${PORT}`);
});

function shutdown(signal) {
  console.log(`${signal} received. Shutting down...`);

  server.close((error) => {
    if (error) {
      console.error("Error during shutdown:", error);
      process.exitCode = 1;
    }

    process.exit();
  });

  setTimeout(() => {
    console.error("Graceful shutdown timed out");
    process.exit(1);
  }, 10000).unref();
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

The application listens on `127.0.0.1`, allowing Nginx to communicate with it locally without exposing port `3000` publicly.

The shutdown handler gives the server an opportunity to finish active HTTP connections before exiting. Production applications should also close database pools, message consumers, and other resources during shutdown.

# 🗁 Configure Environment Variables

Application configuration should be external to the application source code.

Create an example configuration file in the repository:

```env
NODE_ENV=production
HOST=127.0.0.1
PORT=3000
```

Store actual production configuration outside the Git repository.

Create a protected environment file:

```bash
sudo nano /var/www/node-app/shared/.env
```

Example:

```env
NODE_ENV=production
HOST=127.0.0.1
PORT=3000
DATABASE_URL=postgresql://app_user:replace-me@127.0.0.1:5432/app_db
```

Set ownership and permissions:

```bash
sudo chown root:deploy /var/www/node-app/shared/.env
sudo chmod 640 /var/www/node-app/shared/.env
```

The `deploy` group can read the file, while other local users cannot.

Do not commit production `.env` files to Git.

For sensitive production credentials, use a dedicated secret-management system when available.

# 🗁 Clone the Application Repository

Switch to the deployment user:

```bash
sudo -iu deploy
```

Clone the repository into a release directory:

```bash
cd /var/www/node-app/releases

git clone https://github.com/example/node-app.git 20261205-001
```

Replace the repository URL and release directory name with the actual values.

Enter the application directory:

```bash
cd /var/www/node-app/releases/20261205-001
```

For private repositories, configure a dedicated deploy key or another approved authentication mechanism. Avoid embedding access tokens in repository URLs or shell history.

# 🗁 Install Production Dependencies

Install dependencies using the committed lockfile:

```bash
npm ci --omit=dev
```

`npm ci` provides a reproducible installation based on `package-lock.json` and fails when the lockfile does not match `package.json`.

The `--omit=dev` option excludes development dependencies from the installed production dependency tree.

If the application requires a build step, install the required build dependencies in a controlled build environment, run the build, and deploy the resulting production artifact.

For example:

```bash
npm ci
npm run build
npm prune --omit=dev
```

This example assumes the application has a valid build script and that the resulting production output does not require omitted development dependencies at runtime.

Test the application locally on the server:

```bash
NODE_ENV=production \
PORT=3000 \
HOST=127.0.0.1 \
node src/server.js
```

In another SSH session, test the endpoint:

```bash
curl -i http://127.0.0.1:3000/health
```

Stop the manually started application before configuring systemd.

# 🗁 Configure the Application Release

Use a stable directory structure that separates release files from shared configuration.

```text
/var/www/node-app/
├── current -> releases/20261205-001
├── releases/
│   ├── 20261205-001/
│   └── 20261205-002/
└── shared/
    └── .env
```

Create the shared environment file link inside the release:

```bash
ln -sfn /var/www/node-app/shared/.env \
  /var/www/node-app/releases/20261205-001/.env
```

Activate the release:

```bash
ln -sfn /var/www/node-app/releases/20261205-001 \
  /var/www/node-app/current
```

The `current` symbolic link provides a stable path for systemd and makes release switching easier.

Ensure the application does not overwrite or delete shared configuration during deployment.

# 🗁 Configure systemd

systemd can manage the Node.js process and start it automatically when the server boots.

Create a service file:

```bash
sudo nano /etc/systemd/system/node-app.service
```

Add the following configuration:

```ini
[Unit]
Description=Node.js Production Application
Documentation=https://nodejs.org/docs/
After=network.target

[Service]
Type=simple

User=deploy
Group=deploy

WorkingDirectory=/var/www/node-app/current

Environment=NODE_ENV=production
EnvironmentFile=/var/www/node-app/shared/.env

ExecStart=/usr/bin/node src/server.js

Restart=on-failure
RestartSec=5

KillSignal=SIGTERM
TimeoutStopSec=15

NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Verify the Node.js executable path:

```bash
which node
```

If the executable is not `/usr/bin/node`, update `ExecStart` accordingly.

The `EnvironmentFile` setting loads the application configuration. Ensure the environment file uses systemd-compatible `KEY=value` syntax.

Set appropriate ownership and permissions for the service file:

```bash
sudo chmod 644 /etc/systemd/system/node-app.service
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Enable the service at boot:

```bash
sudo systemctl enable node-app
```

Start the application:

```bash
sudo systemctl start node-app
```

Check the service status:

```bash
sudo systemctl status node-app
```

Restart the application:

```bash
sudo systemctl restart node-app
```

Stop the application:

```bash
sudo systemctl stop node-app
```

View application logs:

```bash
sudo journalctl -u node-app -f
```

View recent logs:

```bash
sudo journalctl -u node-app -n 100 --no-pager
```

# 🗁 Configure Nginx Reverse Proxy

Nginx receives external HTTP requests and forwards them to the Node.js application.

Create a site configuration:

```bash
sudo nano /etc/nginx/sites-available/node-app
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

Replace the example domain names with the actual domain.

Enable the configuration:

```bash
sudo ln -s /etc/nginx/sites-available/node-app \
  /etc/nginx/sites-enabled/node-app
```

Optionally remove the default site if it is no longer needed:

```bash
sudo rm -f /etc/nginx/sites-enabled/default
```

Test the Nginx configuration:

```bash
sudo nginx -t
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

# 🗁 Configure the Firewall

Allow SSH before enabling the firewall to avoid losing remote access.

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

Check firewall rules:

```bash
sudo ufw status verbose
```

Do not expose port `3000` publicly when Nginx is the public entry point.

If the server uses a cloud firewall or security group, configure the equivalent inbound rules there as well.

# 🗁 Configure Domain DNS

For a domain-based deployment, create DNS records pointing to the server's public IP address.

Typical records:

| Record | Name | Value |
|---|---|---|
| A | `@` | Server IPv4 address |
| A | `www` | Server IPv4 address |
| AAAA | `@` | Server IPv6 address, if configured |
| AAAA | `www` | Server IPv6 address, if configured |

Verify DNS resolution:

```bash
dig example.com
dig www.example.com
```

Alternatively:

```bash
nslookup example.com
```

DNS propagation and resolver caching may affect how quickly changes become visible.

Make sure the DNS records point to the intended server before requesting a TLS certificate.

# 🗁 Verify the Deployment

Check the application service:

```bash
sudo systemctl is-active node-app
```

Check Nginx:

```bash
sudo systemctl is-active nginx
```

Test the application directly:

```bash
curl -i http://127.0.0.1:3000/health
```

Test through Nginx:

```bash
curl -i http://127.0.0.1/health \
  -H "Host: example.com"
```

Test the public domain:

```bash
curl -i http://example.com/health
```

Check listening ports:

```bash
sudo ss -tulpn
```

Inspect logs if a request fails:

```bash
sudo journalctl -u node-app -n 100 --no-pager
```

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

```bash
sudo tail -n 100 /var/log/nginx/access.log
```

# 🗁 Deployment Using a New Release

For subsequent deployments, create a new release directory rather than modifying the active release in place.

A basic release process:

```bash
sudo -iu deploy

cd /var/www/node-app/releases

git clone https://github.com/example/node-app.git 20261205-002

cd 20261205-002

npm ci --omit=dev

ln -sfn /var/www/node-app/shared/.env .env

node --check src/server.js

exit
```

After validating the new release, activate it:

```bash
sudo -u deploy ln -sfn \
  /var/www/node-app/releases/20261205-002 \
  /var/www/node-app/current
```

Restart the application:

```bash
sudo systemctl restart node-app
```

Verify the service and health endpoint:

```bash
sudo systemctl is-active node-app

curl -fsS http://127.0.0.1:3000/health
```

If the deployment fails, switch the `current` link back to the previous release and restart the service.

For production automation, use a deployment script that records the previous release, validates the candidate release, activates it, performs health checks, and restores the previous release if verification fails.

A symlink switch alone does not guarantee zero downtime. Restarting a single systemd-managed process can interrupt active requests. Use multiple application instances and a traffic-routing strategy when uninterrupted service is required.

# 🗁 Deployment Script Example

The following script demonstrates a basic release activation with automatic rollback if the service fails to become healthy.

Save it as `/usr/local/bin/deploy-node-app`:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_DIR="/var/www/node-app"
RELEASES_DIR="$APP_DIR/releases"
CURRENT_LINK="$APP_DIR/current"

SERVICE="node-app"
HEALTH_URL="http://127.0.0.1:3000/health"

NEW_RELEASE="${1:?Usage: deploy-node-app RELEASE_DIRECTORY}"

NEW_RELEASE="$(realpath "$NEW_RELEASE")"

case "$NEW_RELEASE" in
  "$RELEASES_DIR"/*)
    ;;
  *)
    echo "Release must be inside $RELEASES_DIR"
    exit 1
    ;;
esac

if [[ ! -d "$NEW_RELEASE" ]]; then
  echo "Release directory does not exist"
  exit 1
fi

PREVIOUS_RELEASE=""

if [[ -L "$CURRENT_LINK" ]]; then
  PREVIOUS_RELEASE="$(readlink -f "$CURRENT_LINK")"
fi

if [[ ! -f "$NEW_RELEASE/.env" ]]; then
  echo "Missing release environment configuration"
  exit 1
fi

switch_release() {
  local release="$1"

  ln -sfn "$release" "$CURRENT_LINK"
  systemctl restart "$SERVICE"
}

check_health() {
  local attempt

  for attempt in $(seq 1 15); do
    if curl --fail --silent "$HEALTH_URL" >/dev/null; then
      return 0
    fi

    sleep 2
  done

  return 1
}

echo "Activating release: $NEW_RELEASE"

switch_release "$NEW_RELEASE"

if check_health; then
  echo "Deployment successful"
  exit 0
fi

echo "Health check failed"

if [[ -n "$PREVIOUS_RELEASE" ]]; then
  echo "Restoring previous release: $PREVIOUS_RELEASE"

  switch_release "$PREVIOUS_RELEASE"

  if check_health; then
    echo "Rollback successful"
  else
    echo "Rollback health check failed"
  fi
else
  echo "No previous release is available"
fi

exit 1
```

Set executable permissions:

```bash
sudo chmod 750 /usr/local/bin/deploy-node-app
sudo chown root:root /usr/local/bin/deploy-node-app
```

Run the script with a prepared release directory:

```bash
sudo /usr/local/bin/deploy-node-app \
  /var/www/node-app/releases/20261205-002
```

The script must run with sufficient privileges to change the release link and restart systemd.

This is a basic example. A production deployment system should also validate dependencies, handle concurrent deployments, preserve release metadata, capture logs, and define an explicit recovery policy.

# 🗁 Common Deployment Problems

### 🖆 Application Does Not Start

Inspect the service:

```bash
sudo systemctl status node-app
```

Inspect logs:

```bash
sudo journalctl -u node-app -n 100 --no-pager
```

Possible causes:

* Incorrect Node.js executable path.
* Invalid application entry point.
* Missing dependencies.
* Incorrect working directory.
* Invalid environment variables.
* File permission problems.

### 🖆 Port Already in Use

Check which process is using the port:

```bash
sudo ss -tulpn | grep ':3000'
```

Stop the conflicting process or configure the application to use another available port.

### 🖆 Nginx Returns 502 Bad Gateway

Check the Node.js service:

```bash
sudo systemctl status node-app
```

Check the application endpoint:

```bash
curl -i http://127.0.0.1:3000/health
```

Check Nginx error logs:

```bash
sudo tail -f /var/log/nginx/error.log
```

Common causes include:

* Node.js application is stopped.
* Nginx is forwarding to the wrong port.
* Application listens on an unexpected interface.
* Local connection is blocked.
* Application startup failed.

### 🖆 Environment Variables Are Missing

Inspect the systemd service configuration:

```bash
sudo systemctl cat node-app
```

Check the environment file:

```bash
sudo ls -l /var/www/node-app/shared/.env
```

Ensure the file exists, has the correct permissions, and uses valid `KEY=value` entries.

After changing systemd service configuration, reload systemd and restart the service:

```bash
sudo systemctl daemon-reload
sudo systemctl restart node-app
```

Changes to the application environment file also require restarting the application process.

### 🖆 Permission Denied

Inspect ownership:

```bash
sudo ls -ld /var/www/node-app
sudo ls -ld /var/www/node-app/current
sudo ls -l /var/www/node-app/shared/.env
```

Ensure the deployment user can read application files and the environment file.

Avoid solving permission problems by recursively assigning unrestricted permissions.

### 🖆 Application Works Locally but Not Through Nginx

Check:

* Nginx site configuration.
* `server_name` value.
* `proxy_pass` destination.
* Application listening address.
* Firewall rules.
* DNS resolution.
* Nginx service status.

Test the configuration:

```bash
sudo nginx -t
```

# 🗁 Production Best Practices

### 🖆 Application Process Management

* Use systemd or a suitable process manager.
* Run the application under a dedicated unprivileged account.
* Configure restart policies.
* Handle graceful shutdown.
* Set appropriate service resource limits.
* Keep application processes separate from administrative tasks.

### 🖆 Release Management

* Use a separate directory for every release.
* Keep production configuration outside release directories.
* Use lockfiles for dependency installation.
* Record the Git commit and release version.
* Validate a release before activation.
* Retain a limited number of previous releases.
* Define a tested rollback procedure.

### 🖆 Security

* Do not run Node.js as `root`.
* Do not expose internal application ports unnecessarily.
* Protect environment files and credentials.
* Keep Node.js and dependencies updated.
* Use HTTPS for public traffic.
* Restrict SSH access.
* Apply least-privilege permissions.
* Monitor authentication and application errors.

### 🖆 Reliability

* Implement health endpoints.
* Monitor CPU, memory, disk, and request latency.
* Configure application and system logs.
* Use database backups.
* Test recovery procedures.
* Use multiple instances when availability requirements demand it.
* Avoid destructive database migrations during application releases.

### 🖆 Performance

* Use production builds where applicable.
* Avoid unnecessary runtime dependencies.
* Configure suitable connection pooling.
* Use caching where appropriate.
* Set request and timeout limits.
* Monitor memory usage and event-loop latency.

# 🗁 Final Deployment Checklist

### 🖆 Server Preparation

* [ ] Ubuntu packages are updated.
* [ ] Node.js supported runtime is installed.
* [ ] Dedicated deployment user exists.
* [ ] Application directories have correct ownership.
* [ ] Firewall rules are configured.

### 🖆 Application Preparation

* [ ] Source code is available.
* [ ] Lockfile is committed.
* [ ] Production dependencies are installed.
* [ ] Build output is available if required.
* [ ] Environment variables are configured.
* [ ] Application starts successfully.

### 🖆 Service Configuration

* [ ] systemd service file is configured.
* [ ] Application starts automatically at boot.
* [ ] Restart policy is configured.
* [ ] Application logs are accessible.
* [ ] Graceful shutdown is supported.

### 🖆 Web Server Configuration

* [ ] Nginx is installed.
* [ ] Reverse proxy is configured.
* [ ] Nginx configuration passes validation.
* [ ] HTTP requests reach the application.
* [ ] Internal application port is not publicly exposed.

### 🖆 Verification

* [ ] Health endpoint returns a successful response.
* [ ] Application service is active.
* [ ] Nginx service is active.
* [ ] Domain resolves to the correct server.
* [ ] Production functionality is tested.
* [ ] Logs and monitoring are available.
* [ ] Rollback procedure is documented and tested.

# 🗁 Official Documentation

* Node.js: <https://nodejs.org/docs/>
* npm: <https://docs.npmjs.com/>
* Express: <https://expressjs.com/>
* Ubuntu Server: <https://documentation.ubuntu.com/server/>
* Nginx: <https://nginx.org/en/docs/>
* systemd: <https://systemd.io/>
* UFW: <https://help.ubuntu.com/community/UFW>
* Let's Encrypt: <https://letsencrypt.org/docs/>
* Certbot: <https://certbot.eff.org/instructions>
