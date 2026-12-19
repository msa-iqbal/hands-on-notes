# Production Docker Compose

Production Docker Compose is used to define, deploy, and operate multi-container applications in production environments. Unlike development configurations, production deployments require stronger security, predictable behavior, reliable storage, controlled resource usage, health monitoring, and operational consistency.

A production Compose configuration should make application behavior explicit and minimize dependencies on manual intervention.

# 🗁 Production vs. Development Configuration

Development environments prioritize convenience and fast feedback. Production environments prioritize reliability, security, and operational control.

| Concern | Development | Production |
|---|---|---|
| Source code | Bind-mounted | Included in immutable images |
| Debugging | Debug tools enabled | Debug tools disabled |
| Secrets | Local environment files | Managed secret storage |
| Logging | Human-readable output | Structured logs |
| Restart behavior | Often manual | Explicit restart policies |
| Resource limits | Often unrestricted | Controlled limits |
| Image versions | Frequently updated | Pinned versions |
| Exposure | Development ports | Only required services exposed |
| Monitoring | Basic checks | Health checks and external monitoring |

A single Compose file can support multiple environments, but production-specific settings should be separated from development settings when their requirements differ significantly.

# 🗁 Production Compose File Structure

A production Compose file commonly defines:

* Application services.
* Database and supporting services.
* Persistent storage.
* Internal networks.
* Health checks.
* Restart policies.
* Resource constraints.
* Logging configuration.
* Environment-specific configuration.

Example:

```yaml
services:
  app:
    image: example-app:1.0.0
    restart: unless-stopped
    init: true
    environment:
      NODE_ENV: production
      PORT: 3000
    expose:
      - "3000"
    depends_on:
      database:
        condition: service_healthy
    networks:
      - frontend
      - backend
    healthcheck:
      test: ["CMD", "node", "-e", "fetch('http://127.0.0.1:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s

  database:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s

  proxy:
    image: nginx:stable
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx:/etc/nginx/conf.d:ro
    depends_on:
      app:
        condition: service_healthy
    networks:
      - frontend

volumes:
  postgres_data:

networks:
  frontend:
  backend:
    internal: true
```

This example illustrates a common architecture:

* Nginx handles external HTTP and HTTPS traffic.
* The application is accessible through an internal Compose network.
* PostgreSQL is isolated from direct external access.
* Database data is stored in a named volume.
* Health checks determine when dependent services can start.
* Restart policies help recover services after failures.

The application image, database version, and Nginx version should be selected and tested according to the deployment environment.

# 🗁 Separate Production Compose Files

A practical approach is to maintain a base Compose file and a production override.

Example directory structure:

```text
project/
├── compose.yaml
├── compose.dev.yaml
├── compose.prod.yaml
├── .env
├── .env.example
├── Dockerfile
└── nginx/
    └── default.conf
```

The base file contains shared service definitions.

The production override adds production-specific settings:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    restart: unless-stopped
    environment:
      NODE_ENV: production
    ports: []
    volumes: []

  database:
    restart: unless-stopped
```

Run the application using both files:

```bash
docker compose \
  -f compose.yaml \
  -f compose.prod.yaml \
  up -d
```

Compose merges files in the order they are supplied. Later files can override or extend earlier definitions.

The final configuration can be inspected with:

```bash
docker compose \
  -f compose.yaml \
  -f compose.prod.yaml \
  config
```

This is useful for detecting unexpected configuration overrides before deployment.

# 🗁 Immutable Image Deployment

Production deployments should use prebuilt application images rather than building application images directly on production servers whenever possible.

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
```

Build and publish the image in a CI/CD pipeline:

```bash
docker build -t registry.example.com/my-app:1.0.0 .
docker push registry.example.com/my-app:1.0.0
```

Deploy it:

```bash
docker compose pull
docker compose up -d
```

For stronger reproducibility, production deployments can reference an image digest:

```yaml
services:
  app:
    image: registry.example.com/my-app@sha256:IMAGE_DIGEST
```

An image digest identifies an immutable image content reference, unlike a mutable tag.

Benefits include:

* Consistent deployments across environments.
* Easier rollback to previously tested images.
* Reduced dependency on production build tools.
* Better integration with automated release pipelines.
* Improved deployment traceability.

# 🗁 Environment Configuration

Production configuration should be supplied externally rather than embedded in application images.

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    environment:
      NODE_ENV: production
      DATABASE_HOST: database
      DATABASE_PORT: 5432
      DATABASE_NAME: ${DB_NAME:-appdb}
      DATABASE_USER: ${DB_USER:-appuser}
      DATABASE_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD is required}
```

Example `.env` file:

```dotenv
DB_NAME=appdb
DB_USER=appuser
DB_PASSWORD=replace-with-a-secure-value
```

Do not commit production `.env` files containing credentials to version control.

A `.env.example` file can document the required variable names without containing real secrets.

```dotenv
DB_NAME=
DB_USER=
DB_PASSWORD=
```

For sensitive credentials, prefer dedicated secret-management mechanisms rather than ordinary environment variables.

# 🗁 Secrets Management

Passwords, API tokens, certificates, and private keys must be protected.

Docker Compose supports secrets that can be mounted into containers as files.

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    secrets:
      - database_password

secrets:
  database_password:
    file: ./secrets/database_password.txt
```

Inside the container, the secret is available at:

```text
/run/secrets/database_password
```

The application must explicitly read the secret file.

Important considerations:

* Restrict access to secret files on the host.
* Never commit secret files to source control.
* Rotate credentials periodically.
* Avoid printing secret values in application logs.
* Use an external secret manager when appropriate.

Compose file-based secrets are useful for local and single-host deployments, but their protection depends on host filesystem security and deployment practices. They should not be confused with the encrypted, distributed secret management provided by Docker Swarm.

# 🗁 Restart Policies

Restart policies define how Docker handles containers that stop.

Common policies:

| Policy | Behavior |
|---|---|
| `no` | Do not automatically restart |
| `always` | Restart whenever the container stops |
| `unless-stopped` | Restart unless explicitly stopped |
| `on-failure` | Restart when the container exits unsuccessfully |

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    restart: unless-stopped
```

For most long-running production services, `unless-stopped` is a reasonable default.

Restart policies improve availability but do not replace application-level resilience, monitoring, or incident handling.

# 🗁 Resource Limits

Production containers should have appropriate CPU and memory constraints.

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    cpus: 1.5
    mem_limit: 1g
    mem_reservation: 512m

  database:
    image: postgres:17
    cpus: 2.0
    mem_limit: 2g
```

Resource constraints help prevent a single service from consuming all available host resources.

Important considerations:

* Set memory limits based on measured application requirements.
* Leave sufficient memory for the operating system and Docker.
* Monitor CPU throttling and memory pressure.
* Account for database cache requirements.
* Test limits under realistic workloads.

A container exceeding its memory limit may be terminated by the kernel's out-of-memory handling.

# 🗁 Health Checks and Service Dependencies

Health checks determine whether a container's application is functioning as expected.

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 20s
```

A service can depend on another service becoming healthy:

```yaml
services:
  app:
    depends_on:
      database:
        condition: service_healthy
```

This improves startup coordination, but it does not guarantee that the database will remain available throughout the application's lifetime.

Applications should implement:

* Connection retry logic.
* Database reconnection.
* Request timeouts.
* Graceful handling of temporary dependency failures.

Health checks should test meaningful application functionality rather than merely checking whether a process exists.

# 🗁 Network Isolation

Production services should only expose the network interfaces required by their roles.

A typical architecture separates public-facing and internal services:

```yaml
services:
  proxy:
    image: nginx:stable
    ports:
      - "80:80"
      - "443:443"
    networks:
      - frontend

  app:
    image: registry.example.com/my-app:1.0.0
    expose:
      - "3000"
    networks:
      - frontend
      - backend

  database:
    image: postgres:17
    networks:
      - backend

networks:
  frontend:
  backend:
    internal: true
```

Key principles:

* Publish ports only when external access is required.
* Use `expose` for documenting container ports intended for other services.
* Keep databases on internal networks.
* Avoid unnecessary host networking.
* Restrict inbound traffic through host firewalls.

`expose` does not publish a port to the host. Services sharing a network can generally communicate using their Compose service names.

# 🗁 Logging Configuration

Production applications should write logs to standard output and standard error so Docker can collect them.

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "5"
```

This configuration limits the size and number of retained log files for the container.

Inspect logs:

```bash
docker compose logs
docker compose logs app
docker compose logs -f app
docker compose logs --tail=100 app
```

Production logging should also consider:

* Structured JSON logs.
* Centralized log aggregation.
* Log retention requirements.
* Sensitive information redaction.
* Correlation identifiers for tracing requests.

Local Docker log rotation does not replace centralized log storage.

# 🗁 Graceful Shutdown

Applications should handle termination signals correctly.

When Docker stops a container, it normally sends a termination signal and waits for the configured grace period before forcibly terminating the process.

Example:

```yaml
services:
  app:
    image: registry.example.com/my-app:1.0.0
    stop_signal: SIGTERM
    stop_grace_period: 30s
    init: true
```

A well-designed application should:

1. Stop accepting new requests.
2. Finish or safely cancel active requests.
3. Close database connections.
4. Flush pending logs and data.
5. Exit within the configured grace period.

The `init: true` setting provides a small init process that helps manage child processes and signal forwarding.

# 🗁 Deployment Commands

Common production deployment commands include:

Validate the configuration:

```bash
docker compose -f compose.yaml -f compose.prod.yaml config
```

Pull updated images:

```bash
docker compose -f compose.yaml -f compose.prod.yaml pull
```

Start or update services:

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
```

Check running containers:

```bash
docker compose ps
```

Inspect application logs:

```bash
docker compose logs -f app
```

Inspect resource consumption:

```bash
docker stats
```

Restart a service:

```bash
docker compose restart app
```

Stop the application:

```bash
docker compose down
```

The `down` command removes containers and networks created by the Compose project. Named volumes are retained unless `--volumes` or `-v` is specified.

# 🗁 Deployment Workflow

A reliable production deployment should follow a controlled sequence.

```mermaid
flowchart TD
    A["Code Change"] --> B["CI Pipeline"]
    B --> C["Build Image"]
    C --> D["Run Automated Tests"]
    D --> E["Security and Dependency Scanning"]
    E --> F["Push Image to Registry"]
    F --> G["Validate Production Compose"]
    G --> H["Pull Approved Image"]
    H --> I["Deploy Services"]
    I --> J["Verify Health Checks"]
    J --> K{"Deployment Healthy?"}
    K -->|Yes| L["Monitor Application"]
    K -->|No| M["Investigate and Roll Back"]
    M --> L
```

Recommended deployment stages:

1. Build the application image.
2. Execute automated tests.
3. Scan images and dependencies.
4. Publish a versioned image.
5. Validate the production Compose configuration.
6. Back up critical persistent data when required.
7. Pull the approved image.
8. Deploy the application.
9. Verify service health and application behavior.
10. Monitor logs, metrics, and user-facing functionality.

Database migrations should be planned carefully because rolling back application images does not automatically reverse database schema changes.

# 🗁 Production Readiness Checklist

Before deploying a Compose application, verify the following:

* [ ] Application images use tested, explicit versions or digests.
* [ ] Production configuration is separated from development configuration.
* [ ] Credentials are not committed to source control.
* [ ] Secrets are stored and delivered securely.
* [ ] Database data uses persistent storage.
* [ ] Backup and recovery procedures have been tested.
* [ ] Only required ports are published.
* [ ] Internal services use isolated networks.
* [ ] Restart policies are configured.
* [ ] CPU and memory usage are controlled.
* [ ] Health checks test meaningful functionality.
* [ ] Applications handle termination signals.
* [ ] Logs have rotation and retention policies.
* [ ] Monitoring and alerting are configured.
* [ ] Deployment and rollback procedures are documented.
* [ ] Database migration compatibility is considered.
* [ ] Production configuration has been validated.

# 🗁 Important Production Limitations

Docker Compose is particularly useful for single-host deployments and relatively small application environments.

However, it does not provide all the capabilities of a full container orchestration platform.

| Requirement | Compose consideration |
|---|---|
| Single-host application deployment | Well suited |
| Multi-container application management | Supported |
| Basic service dependency ordering | Supported |
| Automatic container restart | Supported |
| Multi-host scheduling | Not provided by ordinary Compose |
| Built-in distributed service orchestration | Not provided |
| Automatic horizontal scaling across hosts | Not provided |
| Advanced rolling deployments | Requires additional tooling and procedures |
| Distributed high availability | Requires additional infrastructure |

For larger systems requiring multi-node scheduling, automated failover, advanced deployment strategies, and cluster-wide orchestration, Kubernetes or another orchestration platform may be more appropriate.

# 🗁 Summary

Production Docker Compose configurations should prioritize security, reliability, reproducibility, and operational visibility.

The most important practices are:

* Deploy immutable, tested images.
* Separate production configuration from development configuration.
* Protect credentials and secrets.
* Persist and back up important data.
* Isolate internal services through networks.
* Configure health checks and restart policies.
* Apply resource constraints.
* Implement structured logging and monitoring.
* Support graceful shutdown and controlled deployments.

A well-designed production Compose environment provides a predictable foundation for deploying and maintaining containerized applications on a Docker host.
