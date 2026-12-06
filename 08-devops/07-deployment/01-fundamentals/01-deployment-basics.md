# Deployment Basics

Deployment is the process of installing, configuring, and running an application in a target environment so that users or other systems can access its functionality.

In DevOps, deployment is not simply copying application files to a server. It is a controlled process involving application packaging, infrastructure preparation, configuration, execution, verification, and ongoing operation.

A well-designed deployment process makes software delivery repeatable, predictable, observable, and recoverable.

# 🗁 Understanding Deployment

### 🖆 What Is Deployment?

Deployment moves an application from a development or build environment into an environment where it can execute.

A deployment may involve:

* Transferring application artifacts.
* Pulling container images.
* Installing application dependencies.
* Configuring environment variables.
* Provisioning infrastructure.
* Updating database schemas.
* Starting or restarting services.
* Configuring reverse proxies and load balancers.
* Running health checks.
* Verifying application functionality.

Example:

```text
Developer
    │
    ▼
Source Code
    │
    ▼
CI Pipeline
    │
    ▼
Build Artifact
    │
    ▼
Deployment Pipeline
    │
    ▼
Production Server
    │
    ▼
Running Application
```

### 🖆 Deployment vs Release

Deployment and release are related but different concepts.

| Concept | Meaning |
|---|---|
| Deployment | Installing or updating software in an environment |
| Release | Making a particular software version available to users |
| Rollout | Gradually increasing the availability of a new version |
| Rollback | Returning to a previously deployed version |

An application can be deployed without being immediately released to all users.

For example, a new application version may be deployed behind a feature flag while the feature remains disabled.

### 🖆 Deployment vs Delivery

**Continuous Delivery** ensures that software is always maintained in a deployable state. Production deployment may require manual approval.

**Continuous Deployment** automatically deploys qualifying changes to production after successful pipeline execution.

Deployment is the execution process shared by both approaches.

# 🗁 Deployment Lifecycle

### 🖆 Main Deployment Stages

A typical deployment lifecycle contains the following stages:

1. Source preparation.
2. Application build.
3. Automated testing.
4. Artifact creation.
5. Environment preparation.
6. Configuration injection.
7. Application deployment.
8. Service startup.
9. Health verification.
10. Monitoring and validation.

### 🖆 Deployment Lifecycle Diagram

```mermaid
flowchart TD
    A[Source Code] --> B[Build]
    B --> C[Automated Tests]
    C --> D[Package Artifact]
    D --> E[Prepare Environment]
    E --> F[Apply Configuration]
    F --> G[Deploy Application]
    G --> H[Start Services]
    H --> I[Health Checks]
    I --> J{Deployment Healthy?}
    J -->|Yes| K[Monitor Application]
    J -->|No| L[Rollback or Remediate]
    L --> M[Investigate Failure]
```

### 🖆 Source Preparation

The deployment process begins with a known source revision.

Source preparation includes:

* Selecting the correct Git commit.
* Checking the target branch or release tag.
* Reviewing changes.
* Identifying dependencies.
* Confirming required configuration.

A production deployment should reference a traceable source revision.

### 🖆 Build and Packaging

The application is compiled or prepared for execution.

Examples:

```bash
npm run build
```

```bash
mvn package
```

```bash
docker build -t my-app:1.0.0 .
```

The output may be:

* Static application files.
* Executable binaries.
* JAR or WAR files.
* Python packages.
* Container images.
* Deployment archives.

### 🖆 Environment Preparation

The target environment must have the required infrastructure and runtime dependencies.

Examples:

* Linux server.
* Container runtime.
* Kubernetes cluster.
* Database.
* Network connectivity.
* Storage.
* Reverse proxy.
* TLS certificates.

Infrastructure preparation can be automated using Terraform, Ansible, cloud provisioning tools, or other infrastructure management systems.

### 🖆 Application Deployment

The application artifact is delivered to the target environment.

Common deployment mechanisms include:

* SSH-based deployment.
* Container image deployment.
* Kubernetes manifests.
* Helm charts.
* Platform-specific deployment services.
* Automated release tools.

### 🖆 Deployment Verification

After deployment, verify that the application is functioning correctly.

Checks may include:

* Process availability.
* HTTP response status.
* Application health endpoint.
* Database connectivity.
* Dependency availability.
* Error logs.
* Critical business operations.

A successful deployment command does not necessarily mean the application is healthy.

# 🗁 Deployment Types

### 🖆 Manual Deployment

Manual deployment involves executing deployment steps directly.

Example:

```bash
ssh deploy@example.com

cd /var/www/my-app

git pull origin main

npm ci

npm run build

sudo systemctl restart my-app
```

Advantages:

* Simple for small projects.
* Direct operational control.
* Useful for learning and experimentation.

Disadvantages:

* Human error.
* Difficult to reproduce consistently.
* Limited scalability.
* Poor auditability when undocumented.
* Risk of configuration differences.

Manual deployment should be replaced with controlled automation as application complexity increases.

### 🖆 Automated Deployment

Automated deployment executes predefined steps using a deployment pipeline or automation tool.

Example GitHub Actions workflow:

```yaml
name: Deploy Application

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Deploy Application
        run: |
          echo "Deploying application..."
          ./scripts/deploy.sh
```

Advantages:

* Repeatable deployment.
* Reduced human error.
* Faster delivery.
* Consistent execution.
* Better integration with testing and approvals.

### 🖆 Container-Based Deployment

Container-based deployment packages an application and its runtime dependencies into a container image.

Example:

```bash
docker build -t my-app:1.0.0 .

docker run -d \
  --name my-app \
  -p 3000:3000 \
  my-app:1.0.0
```

Benefits:

* Consistent runtime environments.
* Application isolation.
* Portable deployment artifacts.
* Easier scaling.
* Integration with container orchestration platforms.

### 🖆 Cloud-Based Deployment

Cloud deployment runs applications using cloud infrastructure and managed services.

Common deployment targets include:

* Virtual machines.
* Managed container platforms.
* Kubernetes services.
* Serverless platforms.
* Platform-as-a-Service environments.
* Object storage and static hosting.

Cloud platforms provide infrastructure capabilities without requiring every component to be operated directly by the application team.

# 🗁 Deployment Artifacts

### 🖆 What Is a Deployment Artifact?

A deployment artifact is a versioned output produced by the build process and used during deployment.

Examples:

| Artifact | Typical Use |
|---|---|
| ZIP archive | Application distribution |
| JAR file | Java application |
| WAR file | Java web application |
| Docker image | Container deployment |
| Static files | Frontend hosting |
| Binary executable | Native application |
| Package | Language-specific distribution |

### 🖆 Artifact Versioning

Artifacts should have identifiable versions.

Example:

```text
my-app:1.0.0
my-app:1.0.1
my-app:1.1.0
```

Avoid relying exclusively on mutable tags such as `latest` for production deployments.

A deployment should use an immutable artifact reference whenever possible.

For container images, a digest provides a content-addressed reference:

```text
ghcr.io/example/my-app@sha256:<digest>
```

This improves deployment reproducibility by identifying the exact image content.

### 🖆 Build Once, Deploy Many

A recommended deployment practice is to build an artifact once and promote that same artifact through different environments.

```mermaid
flowchart TD
    A[Source Code] --> B[Build Artifact]
    B --> C[Development]
    C --> D[Staging]
    D --> E[Production]
```

The artifact should not be rebuilt separately for each environment unless the build process explicitly requires environment-specific outputs.

Environment-specific configuration should generally be supplied at deployment or runtime.

Benefits:

* Consistent application binaries.
* Reduced environment differences.
* Better traceability.
* More reliable rollback.
* Stronger release provenance.

# 🗁 Deployment Architecture

### 🖆 Single-Server Deployment

A single-server deployment runs the application and potentially its supporting services on one server.

```text
Users
  │
  ▼
Server
  │
  ├── Web Server
  │
  ├── Application
  │
  └── Database
```

Advantages:

* Simple architecture.
* Low infrastructure cost.
* Easy initial setup.

Disadvantages:

* Single point of failure.
* Limited scalability.
* Resource contention.
* More difficult maintenance without interruption.

### 🖆 Multi-Server Deployment

A multi-server deployment distributes application components across multiple machines.

```text
             Users
               │
               ▼
         Load Balancer
          │         │
          ▼         ▼
       Server 1  Server 2
          │         │
          └────┬────┘
               │
               ▼
           Database
```

Advantages:

* Improved availability.
* Horizontal scalability.
* Separation of responsibilities.
* Independent resource scaling.

### 🖆 Containerized Deployment Architecture

```text
Users
  │
  ▼
Load Balancer
  │
  ▼
Container Platform
  │
  ├── Application Container 1
  │
  ├── Application Container 2
  │
  └── Application Container 3
           │
           ▼
        Database
```

Container orchestration platforms can manage scheduling, scaling, service discovery, and workload recovery.

### 🖆 Microservices Deployment

Microservices applications consist of independently deployable services.

```text
              API Gateway
                   │
       ┌───────────┼───────────┐
       │           │           │
       ▼           ▼           ▼
   User Service Order Service Payment Service
       │           │           │
       ▼           ▼           ▼
   User DB      Order DB    Payment DB
```

Each service may have its own:

* Deployment pipeline.
* Container image.
* Runtime configuration.
* Scaling policy.
* Health checks.
* Release schedule.

Microservices increase deployment flexibility but also introduce distributed system complexity.

# 🗁 Deployment Reliability

### 🖆 Deployment Consistency

A reliable deployment should produce predictable results across repeated executions.

Achieve consistency through:

* Version-controlled deployment scripts.
* Infrastructure as Code.
* Configuration management.
* Immutable artifacts.
* Automated tests.
* Standardized environments.

### 🖆 Deployment Idempotency

An idempotent deployment operation can be executed multiple times without producing unintended changes after the desired state has been reached.

For example, configuring a service to be enabled and running is preferable to blindly creating duplicate service configurations on every execution.

Idempotency is important for automation because pipelines may be retried after temporary failures.

### 🖆 Deployment Observability

Deployment observability helps operators understand what happened during and after a release.

Useful information includes:

* Deployment start and completion times.
* Application version.
* Source commit.
* Deployment environment.
* Failed pipeline stage.
* Health-check results.
* Application logs.
* Metrics and traces.

### 🖆 Deployment Recovery

A deployment process should define how to recover from failures.

Recovery mechanisms include:

* Rollback to a previous version.
* Redeployment of a known-good artifact.
* Traffic switching.
* Container replacement.
* Infrastructure restoration.
* Database recovery procedures.

Recovery plans should be tested before a production incident occurs.

# 🗁 Deployment Best Practices

### 🖆 Use Versioned Artifacts

Build and publish uniquely identifiable application artifacts.

### 🖆 Automate Repetitive Tasks

Automate building, testing, packaging, deployment, and verification.

### 🖆 Separate Application and Configuration

Keep environment-specific settings outside application binaries whenever practical.

### 🖆 Protect Production Access

Use least-privilege permissions, protected environments, and controlled deployment credentials.

### 🖆 Validate Before Production

Use automated tests and staging environments to detect problems before production deployment.

### 🖆 Monitor After Deployment

Observe application health, errors, resource usage, and critical business functionality.

### 🖆 Prepare Rollback Procedures

Maintain access to previous artifacts and document recovery steps.

### 🖆 Record Deployment History

Track the application version, commit, environment, deployment result, and responsible automation or operator.

# 🗁 Practical Exercises

### 🖆 Exercise: Manual Application Deployment

1. Create a simple Node.js application.
2. Prepare a Linux server.
3. Install Node.js.
4. Transfer the application files.
5. Install dependencies.
6. Start the application.
7. Verify access through HTTP.
8. Restart the service.

### 🖆 Exercise: Automated Deployment

1. Create a GitHub repository.
2. Add a deployment script.
3. Create a GitHub Actions workflow.
4. Configure deployment credentials.
5. Trigger the workflow through a push.
6. Inspect the execution logs.
7. Verify the deployed application.

### 🖆 Exercise: Container Deployment

1. Create a Dockerfile.
2. Build an application image.
3. Assign a version tag.
4. Run the container.
5. Test the application endpoint.
6. Stop the container.
7. Deploy a newer image version.

### 🖆 Exercise: Build Once, Deploy Many

1. Build an application artifact.
2. Publish it to an artifact repository.
3. Deploy it to development.
4. Promote the same artifact to staging.
5. Deploy the same artifact to production.
6. Verify that the artifact digest remains unchanged.

# 🗁 Key Takeaways

* Deployment delivers an application into an executable target environment.
* Deployment and release are related but distinct concepts.
* A deployment lifecycle includes building, packaging, configuration, execution, and verification.
* Deployment can be manual, automated, container-based, or cloud-based.
* Deployment artifacts should be versioned and traceable.
* Build-once-deploy-many improves consistency across environments.
* Deployment architecture depends on availability, scalability, and operational requirements.
* Idempotency makes automated deployment safer and more repeatable.
* Observability and recovery procedures are essential for production reliability.
* Every deployment should have a verification and failure-recovery strategy.
