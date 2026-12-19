# Deployment

Deployment is the process of delivering an application from a development environment to an environment where users or other systems can access it.

A deployment workflow typically includes building application artifacts, configuring infrastructure, preparing runtime dependencies, managing environment variables, configuring networking, enabling HTTPS, and verifying application health.

This section contains practical deployment recipes for Node.js, Python, Docker, static websites, Nginx, systemd, domain configuration, HTTPS, zero-downtime releases, and rollback procedures.

# 🗁 Deployment Objectives

A reliable deployment process should:

* Deliver application releases consistently.
* Separate development, staging, and production environments.
* Keep application configuration outside source code.
* Manage secrets securely.
* Provide predictable application startup and shutdown.
* Configure networking, DNS, and HTTPS.
* Minimize service interruption during releases.
* Verify application health after deployment.
* Support fast and reliable rollback.
* Provide deployment logs and operational visibility.

# 🗁 Deployment Lifecycle

The deployment lifecycle describes the activities required to move an application from source code to production.

```mermaid
flowchart TD
    A["Source Code"] --> B["Install Dependencies"]
    B --> C["Run Tests"]
    C --> D["Build Application"]
    D --> E["Package Artifacts"]
    E --> F["Prepare Deployment Environment"]
    F --> G["Deploy Application"]
    G --> H["Configure Runtime"]
    H --> I["Run Health Checks"]
    I --> J{"Deployment Healthy?"}
    J -->|Yes| K["Release to Users"]
    J -->|No| L["Rollback"]
    L --> M["Investigate Failure"]
```

A deployment pipeline can automate most of these activities, reducing manual work and deployment errors.

# 🗁 Deployment Environments

Applications commonly use multiple environments to isolate development and production activities.

### 🖆 Development

The development environment is used by developers to build and test application features.

Typical characteristics:

* Frequently changing source code.
* Local databases or development services.
* Debugging enabled.
* Test credentials and configuration.
* Relaxed resource requirements.

### 🖆 Staging

Staging is a pre-production environment used to validate a release under conditions similar to production.

Typical characteristics:

* Production-like application configuration.
* Integration with staging services.
* Deployment verification.
* Acceptance and regression testing.
* Release candidate validation.

### 🖆 Production

Production is the live environment serving real users and business workloads.

Typical characteristics:

* Restricted administrative access.
* Secure configuration and secrets.
* Monitoring and alerting.
* Backups and recovery procedures.
* Controlled deployments.
* Resource and availability planning.

### 🖆 Environment Promotion

```mermaid
flowchart LR
    DEV["Development"] --> TEST["Testing"]
    TEST --> STAGE["Staging"]
    STAGE --> APPROVAL["Release Approval"]
    APPROVAL --> PROD["Production"]
    PROD --> MONITOR["Monitoring"]
```

Promote tested artifacts between environments whenever possible instead of rebuilding different artifacts for each environment.

# 🗁 Deployment Strategies

Different deployment strategies provide different trade-offs between availability, release speed, infrastructure cost, and operational complexity.

### 🖆 Recreate Deployment

The existing application is stopped before the new version is started.

```mermaid
flowchart TD
    A["Version 1 Running"] --> B["Stop Version 1"]
    B --> C["Deploy Version 2"]
    C --> D["Start Version 2"]
    D --> E["Version 2 Running"]
```

Characteristics:

* Simple implementation.
* Low infrastructure requirements.
* Possible service interruption.
* Suitable for applications that can tolerate downtime.

### 🖆 Rolling Deployment

Instances are updated gradually while other instances continue serving requests.

```mermaid
flowchart TD
    A["Version 1: All Instances"] --> B["Update Instance 1"]
    B --> C["Update Instance 2"]
    C --> D["Update Remaining Instances"]
    D --> E["Version 2: All Instances"]
```

Characteristics:

* Reduces deployment interruption.
* Requires multiple instances or replicas.
* Needs compatibility between application versions.
* Requires careful health checks and capacity planning.

### 🖆 Blue-Green Deployment

Two separate environments are maintained. Traffic is directed to the active environment, and a new release is deployed to the inactive environment.

```mermaid
flowchart TD
    USER["Users"] --> ROUTER["Traffic Router"]
    ROUTER --> BLUE["Blue Environment"]
    ROUTER -.-> GREEN["Green Environment"]
    BLUE --> OLD["Version 1"]
    GREEN --> NEW["Version 2"]
    NEW --> CHECK["Validation"]
    CHECK --> SWITCH["Switch Traffic"]
    SWITCH --> ROUTER
```

Characteristics:

* Enables fast traffic switching.
* Provides a straightforward rollback path.
* Requires additional infrastructure capacity.
* Requires compatible databases and shared resources.

### 🖆 Canary Deployment

A new version receives a small percentage of production traffic before wider release.

```mermaid
flowchart TD
    USER["Users"] --> ROUTER["Traffic Router"]
    ROUTER --> OLD["Stable Version"]
    ROUTER --> CANARY["New Version: Small Traffic Share"]
    CANARY --> METRICS["Monitor Errors and Latency"]
    METRICS --> DECISION{"Healthy?"}
    DECISION -->|Yes| EXPAND["Increase Traffic"]
    DECISION -->|No| ROLLBACK["Route Traffic Back"]
    EXPAND --> COMPLETE["Complete Rollout"]
```

Characteristics:

* Limits the impact of faulty releases.
* Supports real-world validation.
* Requires traffic routing and monitoring.
* Needs clear promotion and rollback criteria.

# 🗁 Deployment Architecture

A typical web application deployment may include the following components:

```mermaid
flowchart TB
    CLIENT["Browser / API Client"] --> DNS["DNS"]
    DNS --> FIREWALL["Firewall / Security Rules"]
    FIREWALL --> PROXY["Nginx Reverse Proxy"]
    PROXY --> APP["Application Runtime"]
    APP --> CACHE["Cache"]
    APP --> DB["Database"]
    APP --> STORAGE["File / Object Storage"]
    APP --> LOGS["Logging and Monitoring"]
```

### 🖆 Core Deployment Components

| Component | Responsibility |
|---|---|
| DNS | Resolves a domain to the service endpoint |
| Firewall | Controls allowed network traffic |
| Reverse proxy | Routes requests to application services |
| Application runtime | Executes application code |
| Database | Stores persistent application data |
| Cache | Stores frequently accessed data |
| Object storage | Stores files and static assets |
| Process manager | Keeps application processes running |
| Monitoring | Tracks application and infrastructure health |
| TLS certificate | Enables encrypted HTTPS communication |

# 🗁 Deployment Technologies

### 🖆 Linux Server

Linux servers provide a common environment for hosting web applications and services.

Common administration tasks include:

* Installing runtime dependencies.
* Creating dedicated service accounts.
* Configuring SSH access.
* Managing firewall rules.
* Setting file permissions.
* Managing application processes.
* Configuring automated backups.

### 🖆 Nginx

Nginx is commonly used as a reverse proxy and web server.

It can provide:

* HTTP request routing.
* HTTPS termination.
* Static file serving.
* Reverse proxying.
* Load balancing.
* Request size and timeout controls.

### 🖆 systemd

systemd manages Linux services and provides process supervision.

It can:

* Start applications during system boot.
* Restart failed services.
* Manage service dependencies.
* Apply execution restrictions.
* Collect service logs through the system journal.

### 🖆 Docker

Docker packages an application and its dependencies into a container image.

It provides:

* Consistent application environments.
* Repeatable deployments.
* Image versioning.
* Isolation between workloads.
* Portable application packaging.

### 🖆 Cloud Platforms

Cloud platforms provide managed infrastructure and application hosting.

Common deployment services include:

| Platform | Example Services |
|---|---|
| AWS | EC2, Elastic Beanstalk, ECS, App Runner |
| Microsoft Azure | Virtual Machines, App Service, Container Apps |
| Google Cloud | Compute Engine, Cloud Run, App Engine, GKE |

# 🗁 Configuration and Secrets Management

Applications require environment-specific configuration.

Examples include:

* Application port.
* Database connection string.
* External API endpoints.
* Authentication secrets.
* Storage configuration.
* Logging levels.
* Runtime environment.

### 🖆 Environment Variables

Example:

```env
NODE_ENV=production
PORT=3000
LOG_LEVEL=info
```

Load environment variables through the deployment platform, service manager, container runtime, or a protected configuration file.

Do not commit production credentials or secret values to source control.

### 🖆 Secret Management

Use a dedicated secret-management solution for sensitive configuration.

Examples include:

* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* HashiCorp Vault.

Restrict secret access through identity-based permissions and rotate credentials according to operational requirements.

# 🗁 Application Build and Release Artifacts

A deployment artifact is the packaged output required to run a particular application release.

Examples include:

* Compiled JavaScript or TypeScript output.
* Python application source and dependencies.
* Docker images.
* Static frontend build directories.
* Configuration templates.
* Release metadata.

A reliable release should be identifiable and reproducible.

Recommended release metadata:

```text
Application: backend-api
Version: 1.4.2
Commit: 8f21a7c
Environment: production
Build Date: 2026-12-05
```

Use immutable artifact versions and avoid relying on mutable identifiers such as `latest` for production releases.

# 🗁 Deployment Automation

Deployment automation reduces manual steps and improves consistency.

A typical automated workflow:

```mermaid
flowchart TD
    A["Developer Pushes Code"] --> B["CI Pipeline"]
    B --> C["Run Tests"]
    C --> D["Build Artifact"]
    D --> E["Publish Artifact"]
    E --> F["Deployment Pipeline"]
    F --> G["Deploy to Staging"]
    G --> H["Run Validation"]
    H --> I["Approve Production Release"]
    I --> J["Deploy to Production"]
    J --> K["Health Checks"]
    K --> L["Monitor Release"]
```

Common automation tools include:

* GitHub Actions.
* GitLab CI/CD.
* Jenkins.
* Azure Pipelines.
* AWS CodePipeline.
* Terraform.
* Ansible.

Keep build and deployment responsibilities clearly separated when that improves pipeline maintainability.

# 🗁 Health Checks and Verification

A successful deployment command does not guarantee that an application is working correctly.

Deployment verification should include:

* Process status.
* Application health endpoint.
* HTTP response status.
* Database connectivity.
* Required dependency availability.
* Application error logs.
* Request latency.
* Critical business operations.

### 🖆 Example Health Endpoint

A Node.js application can expose a basic health endpoint:

```javascript
const express = require("express");

const app = express();

app.get("/health", (req, res) => {
  res.status(200).json({
    status: "ok",
    timestamp: new Date().toISOString(),
  });
});

app.listen(process.env.PORT || 3000);
```

Test the endpoint:

```bash
curl -i http://127.0.0.1:3000/health
```

For production systems, distinguish between:

* **Liveness:** Whether the application process is functioning.
* **Readiness:** Whether the application is ready to receive traffic.
* **Dependency health:** Whether critical external services are available.

Avoid making liveness checks depend on every external dependency. A temporary database outage should not necessarily cause an application process to restart continuously.

# 🗁 Rollback and Recovery

A deployment process must include a recovery strategy.

Common rollback approaches include:

* Reverting to a previous application artifact.
* Switching traffic to a previous environment.
* Restoring a previous container image.
* Reverting a deployment configuration.
* Applying a forward fix when database changes cannot be safely reversed.

### 🖆 Rollback Workflow

```mermaid
flowchart TD
    A["New Release Deployed"] --> B["Health Checks"]
    B --> C{"Release Healthy?"}
    C -->|Yes| D["Keep Release"]
    C -->|No| E["Stop Promotion"]
    E --> F["Restore Previous Release"]
    F --> G["Verify Recovery"]
    G --> H["Investigate Failure"]
    H --> I["Prepare Corrected Release"]
```

Database migrations require special attention. Destructive schema changes can make application rollback unsafe. Prefer backward-compatible migration patterns that allow old and new application versions to operate during a transition.

# 🗁 Deployment Security

Production deployment systems should follow security best practices.

* Use SSH keys or approved identity-based access.
* Disable unnecessary remote access.
* Restrict administrative permissions.
* Use dedicated application service accounts.
* Keep secrets outside source control.
* Apply least-privilege IAM permissions.
* Enable HTTPS.
* Patch operating systems and runtime dependencies.
* Scan container images and application dependencies.
* Validate deployment artifacts.
* Audit administrative and deployment activity.
* Protect CI/CD credentials.
* Avoid exposing internal application ports publicly.

# 🗁 Deployment Monitoring

Monitor both infrastructure and application behavior after deployment.

Important measurements include:

| Category | Measurements |
|---|---|
| Availability | Uptime, health-check success |
| Performance | Request latency, throughput |
| Errors | HTTP 4xx and 5xx responses |
| Infrastructure | CPU, memory, disk, network |
| Database | Connections, query latency |
| Deployment | Release version, deployment duration |
| Reliability | Restart count, failed requests |

Compare key metrics before and after a release to detect regressions.

# 🗁 Deployment Directory Structure

A deployment repository may organize scripts, infrastructure definitions, and configuration as follows:

```text
deployment/
├── README.md
├── scripts/
│   ├── build.sh
│   ├── deploy.sh
│   ├── health-check.sh
│   └── rollback.sh
├── nginx/
│   ├── app.conf
│   └── ssl.conf
├── systemd/
│   └── app.service
├── docker/
│   └── Dockerfile
├── environments/
│   ├── staging/
│   └── production/
├── infrastructure/
│   └── terraform/
└── docs/
    ├── deployment-process.md
    └── rollback-procedure.md
```

Adapt this structure to the application architecture and deployment platform. Keep environment-specific secrets out of the repository.

# 🗁 Deployment Recipes

This directory contains the following practical guides.

| File | Description |
|---|---|
| `01-deploy-node-app.md` | Deploy a Node.js application to a server |
| `02-deploy-python-app.md` | Deploy a Python application |
| `03-deploy-docker-app.md` | Deploy an application using Docker |
| `04-deploy-static-site.md` | Deploy a static website |
| `05-deploy-with-nginx.md` | Configure Nginx for application deployment |
| `06-deploy-with-systemd.md` | Manage an application with systemd |
| `07-configure-domain.md` | Configure DNS and connect a domain |
| `08-configure-https.md` | Configure HTTPS and TLS certificates |
| `09-zero-downtime-deployment.md` | Implement deployment with minimal interruption |
| `10-rollback-deployment.md` | Restore a previous application release |

# 🗁 Recommended Learning Path

Follow the recipes in the listed order.

```mermaid
flowchart TD
    A["Deploy Node.js Application"] --> B["Deploy Python Application"]
    B --> C["Deploy Docker Application"]
    C --> D["Deploy Static Website"]
    D --> E["Configure Nginx"]
    E --> F["Manage Application with systemd"]
    F --> G["Configure Domain"]
    G --> H["Configure HTTPS"]
    H --> I["Zero-Downtime Deployment"]
    I --> J["Rollback Deployment"]
```

This sequence progresses from basic application deployment to production-oriented deployment management.

# 🗁 Production Deployment Checklist

### 🖆 Before Deployment

* [ ] Application tests pass.
* [ ] Build artifact is available.
* [ ] Release version is recorded.
* [ ] Environment configuration is prepared.
* [ ] Secrets are available through a secure mechanism.
* [ ] Database migrations are reviewed.
* [ ] Required infrastructure is available.
* [ ] Firewall and network access are configured.
* [ ] Rollback procedure is documented.

### 🖆 During Deployment

* [ ] Correct release artifact is deployed.
* [ ] Application dependencies are installed or packaged.
* [ ] Configuration is applied.
* [ ] Service starts successfully.
* [ ] Reverse proxy routes requests correctly.
* [ ] Health checks pass.
* [ ] Application logs show no critical errors.

### 🖆 After Deployment

* [ ] Production endpoint is accessible.
* [ ] HTTPS works correctly.
* [ ] Database connectivity is verified.
* [ ] Critical application features are tested.
* [ ] Monitoring and alerts are active.
* [ ] Deployment version is recorded.
* [ ] Team members are informed.
* [ ] Rollback readiness is confirmed.

# 🗁 Official Documentation

* Docker documentation: <https://docs.docker.com/>
* Nginx documentation: <https://nginx.org/en/docs/>
* systemd documentation: <https://systemd.io/>
* Node.js documentation: <https://nodejs.org/docs/>
* Python documentation: <https://docs.python.org/3/>
* GitHub Actions: <https://docs.github.com/en/actions>
* GitLab CI/CD: <https://docs.gitlab.com/ci/>
* AWS deployment documentation: <https://docs.aws.amazon.com/>
* Microsoft Azure documentation: <https://learn.microsoft.com/azure/>
* Google Cloud documentation: <https://cloud.google.com/docs>
* Let's Encrypt: <https://letsencrypt.org/docs/>
* Certbot: <https://certbot.eff.org/instructions>
