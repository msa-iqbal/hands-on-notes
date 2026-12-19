# Deployment Troubleshooting

Deployment troubleshooting is the process of identifying and resolving problems that prevent an application or infrastructure change from being successfully released into an environment.

Deployment problems can occur during artifact transfer, configuration loading, application startup, database migration, traffic switching, or post-deployment verification.

A successful deployment does not necessarily mean that an application is functioning correctly. The application must also start successfully, become healthy, accept requests, communicate with its dependencies, and satisfy operational requirements.

Common deployment problems include:

* Deployment process failures.
* Incorrect environment configuration.
* Missing application dependencies.
* Authentication and authorization errors.
* Failed database migrations.
* Incorrect file permissions.
* Port conflicts.
* Application startup failures.
* Reverse proxy misconfiguration.
* Unhealthy containers or Kubernetes workloads.
* DNS and network connectivity problems.
* Insufficient infrastructure resources.
* Incomplete or failed rollback operations.

# 🗁 Understanding the Deployment Process

A typical application deployment involves several stages:

```mermaid
flowchart TD
    A["Prepare Release"] --> B["Build Application"]
    B --> C["Create Artifact"]
    C --> D["Deploy Artifact"]
    D --> E["Load Configuration"]
    E --> F["Run Database Migrations"]
    F --> G["Start Application"]
    G --> H["Run Health Checks"]
    H --> I{"Application Healthy?"}
    I -->|Yes| J["Route Production Traffic"]
    I -->|No| K["Investigate Failure"]
    K --> L["Fix or Roll Back"]
    L --> M["Verify Recovery"]
```

Each stage has different failure modes and requires appropriate diagnostic techniques.

# 🗁 Initial Deployment Diagnostics

Start by collecting information about the failed release.

Determine:

* Application name and version.
* Target environment.
* Deployment timestamp.
* Source commit or artifact identifier.
* Deployment strategy.
* Failed deployment stage.
* Recent configuration changes.
* Infrastructure and application status.
* Whether the previous release was healthy.

For Linux-based application servers, inspect service status:

```bash
sudo systemctl status myapp
```

Inspect recent service logs:

```bash
sudo journalctl -u myapp -n 100 --no-pager
```

Follow application service logs:

```bash
sudo journalctl -u myapp -f
```

Check active processes:

```bash
ps aux | grep '[m]yapp'
```

Check listening ports:

```bash
sudo ss -tulpn
```

Inspect disk and memory:

```bash
df -h
free -h
```

These checks establish whether the problem is related to application execution, system resources, or network availability.

# 🗁 Troubleshooting Deployment Script Failures

Deployment scripts automate operations such as copying artifacts, installing dependencies, updating configurations, restarting services, and verifying application health.

Common causes of script failures include:

* Incorrect shell syntax.
* Missing commands.
* Incorrect working directory.
* Missing environment variables.
* Permission errors.
* Invalid file paths.
* Unexpected command exit codes.
* Interactive commands that cannot run unattended.

Run scripts with shell tracing:

```bash
bash -x deploy.sh
```

Check the script syntax:

```bash
bash -n deploy.sh
```

Inspect file permissions:

```bash
ls -l deploy.sh
```

Make the script executable when required:

```bash
chmod +x deploy.sh
```

Use predictable error handling:

```bash
#!/usr/bin/env bash

set -Eeuo pipefail

APP_DIR="/opt/myapp"

cd "$APP_DIR"

echo "Starting deployment"

# Deployment commands go here.

echo "Deployment completed"
```

`set -e` helps stop execution after certain command failures, `set -u` detects unset variables, and `pipefail` makes a pipeline fail when a command within it fails.

For complex deployment operations, explicitly handle errors and cleanup rather than relying exclusively on shell defaults.

# 🗁 Troubleshooting Artifact and Package Problems

A deployment may fail because the required application artifact is missing, corrupted, incompatible, or incorrectly versioned.

Examples include:

* Missing executable files.
* Incorrect archive structure.
* Incomplete uploads.
* Wrong artifact version.
* Incorrect file ownership.
* Missing runtime dependencies.
* Incompatible application build.

Inspect the deployment package:

```bash
ls -lh application.tar.gz
```

Validate a compressed archive:

```bash
tar -tzf application.tar.gz
```

Extract it:

```bash
mkdir -p /opt/myapp/releases/new
tar -xzf application.tar.gz -C /opt/myapp/releases/new
```

Verify artifact integrity with a checksum:

```bash
sha256sum application.tar.gz
```

Compare the checksum against the trusted artifact metadata.

For release management, use versioned directories:

```text
/opt/myapp/
├── releases/
│   ├── 1.0.0/
│   ├── 1.1.0/
│   └── 1.2.0/
└── current -> releases/1.2.0/
```

This approach supports controlled releases and makes switching between application versions easier.

# 🗁 Troubleshooting Environment Configuration

Applications often behave differently between development, staging, and production because their configurations differ.

Common configuration failures include:

* Missing environment variables.
* Incorrect database connection strings.
* Wrong API endpoints.
* Invalid port numbers.
* Incorrect application mode.
* Missing configuration files.
* Incorrect file permissions.
* Environment-specific values applied to the wrong environment.

Inspect configuration file existence:

```bash
ls -la /etc/myapp/
```

Verify a required variable without displaying its value:

```bash
if [ -z "${DATABASE_URL:-}" ]; then
    echo "DATABASE_URL is missing"
    exit 1
fi
```

Check application configuration loading and validation.

Example configuration:

```env
NODE_ENV=production
PORT=3000
APP_URL=https://example.com
```

Do not commit production secrets into source control.

Use environment-specific configuration management and validate required settings before starting the application.

# 🗁 Troubleshooting Application Startup Failures

An application may deploy successfully but fail when its service starts.

Common causes:

* Missing runtime.
* Incorrect startup command.
* Missing dependencies.
* Invalid application configuration.
* Database connection failure.
* Port already in use.
* Permission restrictions.
* Runtime compatibility problems.

For Node.js:

```bash
node --version
npm --version
npm start
```

For Python:

```bash
python --version
python app.py
```

For Java:

```bash
java -version
java -jar application.jar
```

Check systemd service configuration:

```bash
sudo systemctl cat myapp
```

Example service:

```ini
[Unit]
Description=My Application
After=network.target

[Service]
User=myapp
WorkingDirectory=/opt/myapp/current
ExecStart=/usr/bin/node /opt/myapp/current/server.js
Restart=on-failure
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

Validate service configuration and reload systemd when unit files change:

```bash
sudo systemd-analyze verify /etc/systemd/system/myapp.service
sudo systemctl daemon-reload
```

Restart and inspect the service:

```bash
sudo systemctl restart myapp
sudo systemctl status myapp
```

# 🗁 Troubleshooting Port Conflicts

Applications cannot bind to a port that is already occupied by another process unless the application and operating system support an appropriate sharing mechanism.

Typical error:

```text
Error: listen EADDRINUSE: address already in use :::3000
```

Identify the process:

```bash
sudo ss -tulpn | grep ':3000'
```

Alternatively:

```bash
sudo lsof -i :3000
```

Inspect the process:

```bash
ps -fp PROCESS_ID
```

Resolve the conflict by correcting the service configuration, selecting an appropriate port, or stopping an unintended process.

Do not terminate an unknown process without identifying its purpose.

# 🗁 Troubleshooting File Permissions and Ownership

Applications may fail after deployment because files or directories are inaccessible to the application service account.

Common symptoms include:

```text
Permission denied
```

Inspect permissions:

```bash
ls -la /opt/myapp/
```

Inspect all parent directories:

```bash
namei -l /opt/myapp/current/server.js
```

Check the application service identity:

```bash
ps -eo user,pid,cmd | grep '[n]ode'
```

Example ownership correction:

```bash
sudo chown -R myapp:myapp /opt/myapp/releases
```

Example permission configuration:

```bash
sudo find /opt/myapp/releases -type d -exec chmod 755 {} \;
sudo find /opt/myapp/releases -type f -exec chmod 644 {} \;
```

Executable files may require executable permissions.

Avoid recursively changing permissions or ownership without understanding the application's requirements.

# 🗁 Troubleshooting Database Connectivity

Applications frequently depend on databases, caches, message brokers, and external services.

A deployment may fail because the application cannot establish connections to these dependencies.

Common causes:

* Database server unavailable.
* Incorrect connection string.
* Invalid credentials.
* Firewall restrictions.
* DNS resolution failure.
* Connection pool exhaustion.
* TLS configuration mismatch.
* Database connection limits reached.

For PostgreSQL:

```bash
pg_isready -h localhost -p 5432
```

Test connectivity:

```bash
psql "$DATABASE_URL" -c "SELECT 1;"
```

Check database service status:

```bash
sudo systemctl status postgresql
```

Check listening ports:

```bash
sudo ss -tulpn | grep ':5432'
```

Verify that the application uses the correct database endpoint and credentials.

When troubleshooting production database connections, inspect connection limits and active sessions rather than repeatedly restarting the database.

# 🗁 Troubleshooting Database Migration Failures

Database migrations can fail during deployment because of schema conflicts, incompatible data, insufficient privileges, long-running transactions, or application version mismatches.

Common symptoms:

```text
relation already exists
```

```text
column does not exist
```

```text
deadlock detected
```

A systematic investigation should include:

1. Identify the migration that failed.
2. Inspect its SQL or migration code.
3. Check whether the migration partially executed.
4. Inspect the current database schema.
5. Check active transactions and locks.
6. Determine whether the application is compatible with the current schema.
7. Define a safe recovery procedure.

Recommended practices:

* Back up important data before risky migrations.
* Test migrations with realistic data.
* Use backward-compatible schema changes.
* Avoid long-running production locks.
* Make migrations observable and repeatable.
* Separate schema expansion from destructive cleanup.
* Define recovery procedures before deployment.

A migration should not be blindly rerun when its previous execution may have partially modified the database.

# 🗁 Troubleshooting Reverse Proxy and Load Balancer Issues

Applications may be healthy locally but inaccessible through Nginx, a cloud load balancer, or another proxy.

Common causes:

* Incorrect upstream address.
* Wrong application port.
* Missing forwarded headers.
* Incorrect TLS termination.
* Health check failures.
* Incorrect path rewriting.
* Firewall restrictions.
* DNS configuration errors.

Inspect Nginx configuration:

```bash
sudo nginx -t
sudo nginx -T
```

Test the application directly:

```bash
curl -v http://127.0.0.1:3000/
```

Test through the reverse proxy:

```bash
curl -v https://example.com/
```

Inspect Nginx error logs:

```bash
sudo tail -n 100 /var/log/nginx/error.log
```

A typical reverse proxy configuration:

```nginx
location / {
    proxy_pass http://127.0.0.1:3000;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Verify that the application trusts forwarded headers only from known proxy infrastructure.

# 🗁 Troubleshooting DNS and Network Connectivity

Deployment failures may occur because the application cannot resolve or reach external services.

Test DNS resolution:

```bash
dig example.com
```

Test HTTPS connectivity:

```bash
curl -I https://example.com
```

Test a TCP connection:

```bash
nc -vz example.com 443
```

Inspect routes:

```bash
ip route
```

Inspect network interfaces:

```bash
ip addr
```

Check firewall rules using the host's configured firewall tooling.

Common problems include:

* Incorrect DNS records.
* Unavailable DNS servers.
* Firewall restrictions.
* Invalid routes.
* Proxy configuration errors.
* Network segmentation.
* TLS certificate validation failures.

For distributed deployments, verify connectivity from the actual deployment environment rather than relying on tests performed from a developer workstation.

# 🗁 Troubleshooting Container Deployment

Container deployment failures can originate from image availability, runtime configuration, container health, networking, or storage.

Inspect containers:

```bash
docker ps -a
```

Inspect container logs:

```bash
docker logs --tail 100 myapp
```

Inspect container configuration:

```bash
docker inspect myapp
```

Inspect resource usage:

```bash
docker stats
```

Check container health:

```bash
docker inspect --format='{{.State.Health.Status}}' myapp
```

Common problems:

* Image pull failures.
* Incorrect image tags.
* Missing environment variables.
* Invalid volume mounts.
* Port mapping errors.
* Failed health checks.
* Container restart loops.
* Resource exhaustion.

For a container that exits immediately, inspect its logs and exit status:

```bash
docker inspect --format='{{.State.ExitCode}}' myapp
docker logs myapp
```

Do not assume that a running container means the application inside it is healthy.

# 🗁 Troubleshooting Kubernetes Deployments

Kubernetes deployments introduce additional diagnostic areas involving Pods, Deployments, Services, Ingress resources, scheduling, and cluster infrastructure.

Check deployment status:

```bash
kubectl get deployments -n production
```

Inspect Pods:

```bash
kubectl get pods -n production -o wide
```

Inspect a specific Pod:

```bash
kubectl describe pod POD_NAME -n production
```

Inspect application logs:

```bash
kubectl logs POD_NAME -n production
```

Inspect previous container logs after a restart:

```bash
kubectl logs POD_NAME -n production --previous
```

Common Pod states:

| State | Meaning | Investigation |
|---|---|---|
| Pending | Pod has not started running | Scheduling and resource availability |
| ImagePullBackOff | Image cannot be pulled | Image name and registry credentials |
| CrashLoopBackOff | Container repeatedly exits | Application logs and startup configuration |
| ErrImagePull | Image pull operation failed | Registry connectivity and image reference |
| CreateContainerConfigError | Container configuration failed | Secrets, ConfigMaps, and Pod specification |
| Running but not Ready | Pod is running but not ready | Readiness probe and application health |

Inspect recent events:

```bash
kubectl get events -n production --sort-by=.lastTimestamp
```

Inspect Service endpoints:

```bash
kubectl get services -n production
kubectl get endpointslices -n production
```

Check rollout status:

```bash
kubectl rollout status deployment/myapp -n production
```

Inspect rollout history:

```bash
kubectl rollout history deployment/myapp -n production
```

Roll back when an appropriate previous ReplicaSet is available and the rollback is operationally safe:

```bash
kubectl rollout undo deployment/myapp -n production
```

A Kubernetes rollout rollback does not automatically reverse database migrations or other external side effects.

# 🗁 Troubleshooting Health Check Failures

Health checks determine whether an application is available and suitable for receiving traffic.

A deployment may fail when a load balancer, container runtime, or orchestrator considers the application unhealthy.

Common causes:

* Incorrect health check endpoint.
* Application startup takes longer than expected.
* Health check timeout is too short.
* Application dependencies are unavailable.
* Incorrect HTTP status code.
* Wrong container port.
* Network restrictions.

Test the endpoint directly:

```bash
curl -i http://127.0.0.1:3000/health
```

A simple Node.js health endpoint might return:

```json
{
  "status": "ok"
}
```

Different health checks have different responsibilities:

* Liveness: determines whether the application process should be restarted.
* Readiness: determines whether the application should receive traffic.
* Startup: allows sufficient time for initialization before other checks begin.

Avoid making liveness checks depend on every external service. A temporary database outage should not necessarily cause every application instance to restart continuously.

# 🗁 Troubleshooting Zero-Downtime Deployment

Zero-downtime deployment problems occur when a release interrupts active requests or leaves the application temporarily unavailable.

Common causes:

* Restarting all application instances simultaneously.
* Insufficient healthy instances.
* Abrupt process termination.
* Incompatible database migrations.
* Incorrect load balancer health checks.
* Failed traffic switching.
* Long-running requests interrupted during shutdown.

Investigate:

* Number of healthy instances.
* Active connections.
* Deployment readiness.
* Load balancer target health.
* Graceful shutdown behavior.
* Database compatibility.

Recommended practices:

* Deploy gradually using rolling or canary strategies.
* Keep sufficient application capacity during releases.
* Use readiness checks before routing traffic.
* Implement graceful shutdown.
* Maintain backward-compatible database changes.
* Monitor error rates during traffic transitions.

# 🗁 Troubleshooting Deployment Strategies

Different deployment strategies have different failure characteristics.

| Strategy | Common failure | Diagnostic focus |
|---|---|---|
| Recreate | Application downtime | Startup and shutdown sequence |
| Rolling | Mixed application versions | Instance health and version compatibility |
| Blue-green | Incorrect traffic switching | Target environment and routing |
| Canary | Increased errors on new version | Traffic distribution and metrics |
| Shadow | Unexpected side effects | Isolation and read-only behavior |

**Rolling deployment**

Inspect the number of available and updated instances. Verify that the new version becomes ready before old instances are terminated.

**Blue-green deployment**

Verify that the new environment is healthy before switching production traffic. Confirm that rollback can restore the previous environment.

**Canary deployment**

Compare error rates, latency, resource consumption, and business metrics between the canary and stable versions.

**Shadow deployment**

Ensure shadow traffic does not trigger duplicate writes, payments, notifications, or other unintended side effects.

# 🗁 Troubleshooting Rollback Failures

Rollback restores a previous application version or deployment configuration when a release causes problems.

Rollback failures may occur because:

* The previous artifact is unavailable.
* Configuration has changed incompatibly.
* Database schema changes are not backward-compatible.
* Deployment credentials are unavailable.
* The previous infrastructure version no longer exists.
* External side effects cannot be reversed.

Before rollback:

1. Identify the last known-good release.
2. Verify artifact availability.
3. Confirm compatibility with the current database schema.
4. Check whether configuration can be restored.
5. Determine whether data changes need separate recovery.
6. Define how traffic will be restored.

Example application release switching with symbolic links:

```bash
ln -sfn /opt/myapp/releases/1.1.0 /opt/myapp/current
sudo systemctl restart myapp
```

Verify the restored release:

```bash
readlink -f /opt/myapp/current
sudo systemctl status myapp
```

Use a controlled deployment mechanism in production and verify that the previous version is actually healthy after rollback.

# 🗁 Troubleshooting TLS and Certificate Problems

Applications may become unavailable after deployment because of certificate expiration, incorrect certificate paths, hostname mismatch, or incomplete certificate chains.

Inspect certificate information:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

Inspect certificate expiration:

```bash
openssl x509 -in certificate.crt -noout -dates
```

Check certificate hostname coverage:

```bash
openssl x509 -in certificate.crt -noout -ext subjectAltName
```

Verify that:

* The certificate is valid.
* The certificate matches the hostname.
* The certificate chain is complete.
* The private key corresponds to the certificate.
* The reverse proxy references the correct files.
* The application or proxy can read the required files.

# 🗁 Troubleshooting Resource Exhaustion

Deployment may fail because the target server does not have sufficient CPU, memory, disk space, or process capacity.

Inspect system resources:

```bash
top
free -h
df -h
```

Check inode availability:

```bash
df -i
```

Inspect process counts:

```bash
ps -e --no-headers | wc -l
```

Check application resource consumption:

```bash
ps aux --sort=-%mem | head
```

Common symptoms:

* Processes terminated by the out-of-memory killer.
* Application startup failures.
* Slow health checks.
* Container eviction.
* Disk write failures.
* Insufficient temporary storage.

On Linux, inspect kernel messages:

```bash
sudo journalctl -k -n 100 --no-pager
```

For memory-related process termination, look for OOM killer events.

Resolve the underlying resource problem by adjusting capacity, application resource limits, deployment concurrency, or resource consumption.

# 🗁 Deployment Troubleshooting Workflow

```mermaid
flowchart TD
    A["Deployment Failure"] --> B["Identify Release and Environment"]
    B --> C["Inspect Deployment Logs"]
    C --> D{"Failure Stage?"}
    D -->|Artifact| E["Verify Artifact and Version"]
    D -->|Configuration| F["Validate Environment Settings"]
    D -->|Startup| G["Inspect Application Logs"]
    D -->|Infrastructure| H["Check Resources and Connectivity"]
    D -->|Health Check| I["Test Readiness and Liveness"]
    D -->|Traffic Routing| J["Inspect Proxy and Load Balancer"]
    E --> K["Identify Root Cause"]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L{"Can It Be Safely Fixed?"}
    L -->|Yes| M["Apply Targeted Correction"]
    L -->|No| N["Execute Rollback"]
    M --> O["Redeploy or Restart"]
    N --> P["Restore Previous Release"]
    O --> Q["Verify Application"]
    P --> Q
    Q --> R{"Healthy?"}
    R -->|No| C
    R -->|Yes| S["Monitor and Document"]
```

# 🗁 Practical Troubleshooting Scenarios

**Scenario 1: Deployment completes, but the application returns HTTP 502**

Symptoms:

```text
502 Bad Gateway
```

Investigation:

```bash
sudo systemctl status myapp
sudo ss -tulpn | grep ':3000'
curl -v http://127.0.0.1:3000/
sudo tail -n 100 /var/log/nginx/error.log
```

Possible resolution:

* Start the application service.
* Correct the upstream port.
* Verify application bind address.
* Check reverse proxy configuration.
* Confirm application readiness.

**Scenario 2: Application fails after a new release**

Investigation:

```bash
sudo journalctl -u myapp -n 100 --no-pager
sudo systemctl status myapp
readlink -f /opt/myapp/current
```

Possible resolution:

* Identify the failing startup dependency.
* Correct the new release configuration.
* Verify artifact compatibility.
* Restore the previous release if recovery cannot be achieved quickly and safely.

**Scenario 3: Kubernetes deployment remains unavailable**

Investigation:

```bash
kubectl get pods -n production
kubectl describe deployment myapp -n production
kubectl get events -n production --sort-by=.lastTimestamp
kubectl rollout status deployment/myapp -n production
```

Possible resolution:

* Fix image references.
* Correct missing secrets.
* Resolve scheduling constraints.
* Correct failed health probes.
* Verify application resource limits.

**Scenario 4: Database migration blocks deployment**

Investigation:

* Inspect migration output.
* Verify the current schema version.
* Check database locks.
* Determine whether partial changes occurred.
* Test compatibility with the previous application version.

Possible resolution:

* Repair the migration state.
* Apply a safe corrective migration.
* Restore the previous application version if compatible.
* Recover database data only through a planned procedure.

# 🗁 Deployment Troubleshooting Checklist

* [ ] Identify the release version and target environment.
* [ ] Record the deployment timestamp and commit SHA.
* [ ] Inspect deployment logs.
* [ ] Verify artifact integrity and availability.
* [ ] Check environment configuration.
* [ ] Verify secrets and deployment permissions.
* [ ] Inspect application startup logs.
* [ ] Check service status and listening ports.
* [ ] Verify database connectivity and migrations.
* [ ] Check reverse proxy and load balancer routing.
* [ ] Validate TLS certificates.
* [ ] Inspect container or Kubernetes health.
* [ ] Check CPU, memory, disk, and network resources.
* [ ] Verify application health endpoints.
* [ ] Evaluate rollback requirements.
* [ ] Confirm production traffic reaches healthy instances.
* [ ] Monitor errors and latency after deployment.
* [ ] Document the root cause and corrective action.

# 🗁 Best Practices

* Use immutable, versioned deployment artifacts.
* Keep a known-good release available for recovery.
* Separate deployment configuration from application code.
* Validate configuration before restarting services.
* Use automated health checks.
* Implement graceful shutdown.
* Apply backward-compatible database migrations.
* Use rolling, blue-green, or canary deployments when appropriate.
* Monitor application behavior during releases.
* Define rollback criteria before deployment.
* Test rollback procedures regularly.
* Keep deployment logs and release metadata.
* Use least-privilege deployment credentials.
* Avoid manual production changes that bypass deployment automation.
* Verify application functionality after every release.

# 🗁 Summary

Deployment troubleshooting requires examining the complete release lifecycle, including artifact delivery, configuration, application startup, dependencies, database migrations, infrastructure, and traffic routing.

The most important diagnostic tools include:

* `systemctl` and `journalctl` for service management and logs.
* `ss` and `lsof` for port inspection.
* `curl` for HTTP and health checks.
* `openssl` for TLS diagnostics.
* `df`, `free`, and `top` for resource analysis.
* `docker` for container diagnostics.
* `kubectl` for Kubernetes deployment inspection.

A reliable deployment process includes automated validation, observable health checks, controlled traffic transitions, and a tested recovery strategy.
