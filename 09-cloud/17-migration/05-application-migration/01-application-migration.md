# Application Migration

Application migration is the process of moving an application from one computing environment, platform, or infrastructure to another.

In cloud computing, application migration commonly involves moving applications from on-premises servers or existing hosting platforms to cloud infrastructure, managed application platforms, containers, or serverless services.

Application migration is more than copying application files. It requires understanding application architecture, runtime dependencies, configuration, data access, networking, security, integrations, and deployment processes.

A successful migration preserves application functionality while improving scalability, availability, security, maintainability, and operational efficiency.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain application migration and its objectives.
* Identify application components and dependencies.
* Assess application readiness for cloud migration.
* Understand different application migration strategies.
* Migrate application runtimes and configurations.
* Manage application data and external integrations.
* Plan application deployment and cutover.
* Validate application functionality after migration.
* Understand rollback, monitoring, and optimization.

# 🗁 Application Migration Fundamentals

### 🖆 What Is Application Migration?

Application migration transfers an application from its existing environment to a target environment.

The migration may involve:

* Application source code.
* Compiled binaries.
* Runtime environments.
* Frameworks and libraries.
* Configuration files.
* Environment variables.
* Database connections.
* File storage.
* Network endpoints.
* Authentication integrations.
* Background workers.
* Scheduled jobs.
* Monitoring and logging agents.

The target environment may be a virtual machine, container platform, managed application service, Kubernetes cluster, or serverless platform.

### 🖆 Application Migration Architecture

```mermaid
flowchart LR
    subgraph Source["Source Environment"]
        CLIENT1[Users]
        APP1[Application]
        DB1[(Database)]
        FILE1[(File Storage)]
        APP1 --> DB1
        APP1 --> FILE1
        CLIENT1 --> APP1
    end

    MIGRATION[Application Migration]

    subgraph Target["Target Cloud Environment"]
        CLIENT2[Users]
        APP2[Cloud Application]
        DB2[(Cloud Database)]
        FILE2[(Cloud Storage)]
        APP2 --> DB2
        APP2 --> FILE2
        CLIENT2 --> APP2
    end

    Source --> MIGRATION
    MIGRATION --> Target
```

### 🖆 Application Migration vs. Server Migration

| Area | Application Migration | Server Migration |
|---|---|---|
| Main focus | Application behavior and deployment | Server infrastructure |
| Components | Code, runtime, dependencies, configuration | OS, CPU, memory, disks, network |
| Migration approach | Redeploy, rebuild, refactor, replatform | Image transfer, replication, rebuild |
| Validation | Business workflows and application behavior | OS, services, storage, connectivity |
| Modernization | Commonly includes architecture changes | May preserve existing architecture |

A server migration may carry an application to a new environment without changing its architecture. Application migration may involve rebuilding the application for a cloud-native platform.

### 🖆 Application Components

A typical business application may contain:

| Component | Responsibility |
|---|---|
| Frontend | User interface |
| Backend | Business logic and API processing |
| Runtime | Executes application code |
| Database | Stores structured information |
| Cache | Stores frequently accessed data |
| Object storage | Stores files and media |
| Message broker | Handles asynchronous communication |
| Authentication | Manages user identity |
| Load balancer | Distributes incoming traffic |
| Monitoring | Tracks health and performance |

# 🗁 Application Discovery and Assessment

### 🖆 Application Inventory

Create an inventory of applications before migration.

| Field | Description |
|---|---|
| Application name | Application identifier |
| Business owner | Responsible business team |
| Technical owner | Responsible engineering team |
| Architecture | Monolith, microservices, or distributed |
| Programming language | JavaScript, Python, Java, .NET, etc. |
| Framework | Express, Django, Spring, ASP.NET, etc. |
| Runtime version | Required runtime version |
| Database | Database engine and version |
| Dependencies | Libraries and external services |
| Deployment model | VM, container, platform, or serverless |
| Criticality | Business importance |
| Availability requirement | Required uptime or recovery target |
| Data classification | Sensitivity of application data |

### 🖆 Dependency Discovery

Applications depend on other services and infrastructure components.

Identify:

* Database connections.
* Authentication providers.
* External APIs.
* Internal APIs.
* File systems.
* Shared storage.
* Message queues.
* DNS records.
* SMTP services.
* Payment gateways.
* Third-party integrations.
* Scheduled tasks.

```mermaid
flowchart TD
    USER[User]
    FRONTEND[Frontend]
    API[Backend API]
    AUTH[Identity Provider]
    DB[(Database)]
    CACHE[(Cache)]
    QUEUE[Message Broker]
    STORAGE[(Object Storage)]
    EXT[External API]

    USER --> FRONTEND
    FRONTEND --> API
    API --> AUTH
    API --> DB
    API --> CACHE
    API --> QUEUE
    API --> STORAGE
    API --> EXT
```

### 🖆 Application Compatibility Assessment

Evaluate whether the application can operate in the target environment.

Check:

* Programming language support.
* Runtime compatibility.
* Framework compatibility.
* Operating system dependencies.
* CPU architecture.
* Required system packages.
* Native libraries.
* Database driver compatibility.
* File system assumptions.
* Network access requirements.
* Application licensing.
* Third-party service availability.

### 🖆 Application Readiness Assessment

A readiness assessment should identify:

* Applications suitable for direct migration.
* Applications requiring configuration changes.
* Applications requiring platform changes.
* Applications requiring code modifications.
* Applications requiring architectural redesign.
* Applications that should be replaced or retired.

Document all compatibility issues before selecting the migration strategy.

# 🗁 Application Migration Strategies

### 🖆 Rehost

Rehosting moves an application to a new infrastructure environment with minimal application changes.

Example:

* Move an application from an on-premises virtual machine to a cloud virtual machine.
* Preserve the existing runtime and application deployment.

Advantages:

* Relatively fast migration.
* Minimal code changes.
* Familiar operational model.

Limitations:

* Existing architectural problems remain.
* Cloud-native capabilities may not be fully utilized.
* Infrastructure management may remain complex.

### 🖆 Replatform

Replatforming moves an application to a more suitable managed platform while keeping most application logic unchanged.

Example:

* Move a web application from a manually managed server to a managed application platform.
* Move an application database to a managed database service.

Advantages:

* Reduced infrastructure administration.
* Better integration with cloud services.
* Improved operational consistency.

Limitations:

* Platform compatibility work may be required.
* Platform-specific constraints may apply.
* Some configuration changes are necessary.

### 🖆 Refactor

Refactoring modifies application architecture or code to take better advantage of cloud capabilities.

Examples:

* Breaking a monolith into services.
* Replacing local file storage with object storage.
* Moving background processing to event-driven functions.
* Introducing managed caching.
* Decoupling synchronous operations with message queues.

Advantages:

* Improved scalability.
* Better maintainability.
* Greater architectural flexibility.
* More effective use of managed services.

Limitations:

* Higher development effort.
* More testing requirements.
* Increased migration complexity.
* Potential changes to operational processes.

### 🖆 Repurchase

Repurchasing replaces an existing application with a commercial or SaaS product.

Examples:

* Replacing a self-hosted CRM with a SaaS CRM.
* Replacing a custom collaboration application with a managed collaboration platform.

Consider data migration, integration compatibility, licensing, vendor lock-in, and user adoption.

### 🖆 Retain and Retire

Some applications should remain in their existing environment temporarily or permanently.

Other applications may no longer provide sufficient business value and can be retired.

Document the business rationale, dependencies, security requirements, and lifecycle decisions.

### 🖆 Strategy Selection Workflow

```mermaid
flowchart TD
    START[Assess Application]
    COMPAT{Cloud Compatible?}
    REHOST[Rehost]
    PLATFORM{Managed Platform Suitable?}
    REPLATFORM[Replatform]
    REFACTOR{Modernization Valuable?}
    REFACTORAPP[Refactor]
    REPLACE[Repurchase]
    RETAIN[Retain]
    RETIRE[Retire]

    START --> COMPAT
    COMPAT -->|Yes| REHOST
    COMPAT -->|No| PLATFORM
    PLATFORM -->|Yes| REPLATFORM
    PLATFORM -->|No| REFACTOR
    REFACTOR -->|Yes| REFACTORAPP
    REFACTOR -->|No| REPLACE
    START --> RETAIN
    START --> RETIRE
```

# 🗁 Application Architecture Preparation

### 🖆 Monolithic Applications

A monolithic application packages multiple application responsibilities into a single deployable unit.

Characteristics:

* Shared codebase.
* Common deployment lifecycle.
* Frequently shared database.
* Centralized application logic.

A monolith can often be migrated without immediately converting it into microservices.

First establish a stable cloud deployment. Modernization can follow as a separate controlled initiative.

### 🖆 Three-Tier Applications

A traditional three-tier application separates presentation, application logic, and data storage.

```mermaid
flowchart TD
    USER[User]
    PRESENTATION[Presentation Layer]
    APPLICATION[Application Layer]
    DATA[(Data Layer)]

    USER --> PRESENTATION
    PRESENTATION --> APPLICATION
    APPLICATION --> DATA
```

During migration, each tier may move independently if connectivity, security, and application compatibility are maintained.

### 🖆 Microservices Applications

Microservices divide application functionality into independently deployable services.

Migration considerations include:

* Service discovery.
* API gateways.
* Inter-service communication.
* Authentication.
* Distributed tracing.
* Message brokers.
* Data ownership.
* Deployment orchestration.

```mermaid
flowchart TD
    USER[User]
    GATEWAY[API Gateway]
    AUTH[Authentication Service]
    ORDER[Order Service]
    PAYMENT[Payment Service]
    INVENTORY[Inventory Service]
    DB1[(Order Database)]
    DB2[(Payment Database)]
    DB3[(Inventory Database)]

    USER --> GATEWAY
    GATEWAY --> AUTH
    GATEWAY --> ORDER
    GATEWAY --> PAYMENT
    GATEWAY --> INVENTORY

    ORDER --> DB1
    PAYMENT --> DB2
    INVENTORY --> DB3
```

# 🗁 Runtime and Dependency Migration

### 🖆 Runtime Compatibility

An application runtime executes application code.

Examples include:

* Node.js.
* Python.
* Java Virtual Machine.
* .NET.
* PHP.
* Ruby.

Verify the supported runtime version in the target environment.

Avoid migrating an application with an unsupported runtime unless an appropriate upgrade or compatibility plan exists.

### 🖆 Dependency Management

Review:

* Package dependencies.
* Dependency versions.
* Native modules.
* System libraries.
* Build tools.
* Runtime extensions.
* Framework plugins.

Use lockfiles and reproducible builds where supported.

Examples:

```bash
# Node.js
npm ci

# Python
pip install -r requirements.txt

# Java with Maven
mvn clean package

# .NET
dotnet restore
dotnet publish -c Release
```

### 🖆 Environment Configuration

Separate environment-specific configuration from application code.

Common configuration includes:

* Database URLs.
* API endpoints.
* Application ports.
* Feature flags.
* Logging levels.
* Cache endpoints.
* External service URLs.

Do not store production credentials directly in source code or container images.

### 🖆 Secret Management

Use a dedicated secret-management service or secure platform integration for:

* Database passwords.
* API keys.
* Access tokens.
* TLS private keys.
* Signing credentials.

Configure access permissions using least privilege and rotate credentials according to organizational policy.

# 🗁 Application Data and Storage Migration

### 🖆 Database Connectivity

Update application configuration to use the target database endpoint.

Validate:

* DNS resolution.
* Network routes.
* TLS settings.
* Database credentials.
* Connection pooling.
* Query compatibility.
* Transaction behavior.

### 🖆 File Storage Migration

Applications may use local file systems for uploads, documents, reports, or media.

When moving to cloud environments, evaluate:

* Object storage.
* Shared file systems.
* Persistent block storage.
* File access permissions.
* Metadata preservation.
* File consistency.
* Access patterns.

### 🖆 Session Management

Applications that store user sessions in local memory may experience problems when deployed across multiple instances.

Possible solutions:

* Shared session storage.
* Managed cache.
* Database-backed sessions.
* Stateless authentication tokens.

```mermaid
flowchart TD
    USER[User Request]
    LB[Load Balancer]
    APP1[Application Instance 1]
    APP2[Application Instance 2]
    SESSION[(Shared Session Store)]

    USER --> LB
    LB --> APP1
    LB --> APP2
    APP1 --> SESSION
    APP2 --> SESSION
```

### 🖆 Background Jobs

Identify scheduled tasks and background workers.

Examples:

* Email delivery.
* Report generation.
* Data synchronization.
* Payment processing.
* Cleanup jobs.
* Scheduled imports.

Ensure that jobs are not accidentally executed twice during migration or when multiple application instances are active.

# 🗁 Application Deployment Migration

### 🖆 Deployment Models

Applications can be deployed using different models.

| Model | Description |
|---|---|
| Virtual machine | Application runs directly on a server |
| Container | Application runs inside a container image |
| Managed platform | Provider manages much of the application infrastructure |
| Kubernetes | Application runs as orchestrated containers |
| Serverless | Application code executes through managed event-driven services |

### 🖆 Build and Deployment Pipeline

A CI/CD pipeline can automate application migration and deployment.

```mermaid
flowchart TD
    CODE[Source Code]
    BUILD[Build Application]
    TEST[Automated Tests]
    SCAN[Security Scanning]
    PACKAGE[Package Artifact]
    DEPLOY[Deploy to Target]
    VALIDATE[Health Validation]
    RELEASE[Production Release]

    CODE --> BUILD
    BUILD --> TEST
    TEST --> SCAN
    SCAN --> PACKAGE
    PACKAGE --> DEPLOY
    DEPLOY --> VALIDATE
    VALIDATE --> RELEASE
```

### 🖆 Example Dockerfile

A Node.js application can be packaged into a container.

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 3000

CMD ["node", "server.js"]
```

Use a supported runtime version appropriate for the application. Production images should be built, tested, scanned, and versioned through a controlled pipeline.

### 🖆 Kubernetes Deployment Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: application
spec:
  replicas: 3
  selector:
    matchLabels:
      app: application
  template:
    metadata:
      labels:
        app: application
    spec:
      containers:
        - name: application
          image: example/application:1.0.0
          ports:
            - containerPort: 3000
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
```

The example defines three replicas and a readiness probe. Production deployments should also define resource requests and limits, security context, configuration, and appropriate health checks.

# 🗁 Application Network Migration

### 🖆 Application Endpoints

Applications may communicate through:

* Public endpoints.
* Private endpoints.
* Internal service names.
* DNS records.
* API gateways.
* Load balancers.

Update endpoint configuration when moving services to the target environment.

### 🖆 Inbound Traffic

Review:

* Public IP addresses.
* DNS records.
* TLS certificates.
* Load balancer listeners.
* Firewall rules.
* Web application firewall policies.
* API gateway routes.

### 🖆 Outbound Traffic

Review:

* External API access.
* SMTP connectivity.
* Payment provider endpoints.
* Third-party authentication.
* Webhook destinations.
* Package repositories.

### 🖆 Network Architecture

```mermaid
flowchart TD
    INTERNET[Internet]
    DNS[DNS]
    WAF[Web Application Firewall]
    LB[Load Balancer]
    APP[Application Service]
    DB[(Private Database)]
    CACHE[(Private Cache)]
    EXT[External Services]

    INTERNET --> DNS
    DNS --> WAF
    WAF --> LB
    LB --> APP
    APP --> DB
    APP --> CACHE
    APP --> EXT
```

# 🗁 Application Security Migration

### 🖆 Identity and Authentication

Review:

* User authentication.
* Service identities.
* OAuth and OpenID Connect configuration.
* SAML integrations.
* API authentication.
* Session expiration.
* Multi-factor authentication.

### 🖆 Authorization

Verify:

* Role definitions.
* Application permissions.
* Service-to-service access.
* Administrative privileges.
* Resource-level access control.

### 🖆 Application Security Controls

Implement or validate:

* HTTPS.
* Secure cookie settings.
* Input validation.
* Output encoding.
* CSRF protection.
* CORS policies.
* Rate limiting.
* Security headers.
* Dependency vulnerability scanning.
* Audit logging.

### 🖆 Secure Configuration

Keep secrets outside application source code.

Example environment configuration:

```bash
NODE_ENV=production
PORT=3000
DATABASE_HOST=database.internal
DATABASE_NAME=application
```

Inject sensitive credentials securely through the deployment platform or secret manager rather than adding them to a committed environment file.

# 🗁 Application Testing and Validation

### 🖆 Functional Testing

Verify that application functionality works correctly.

Examples:

* Login and logout.
* Create and update records.
* Search.
* File uploads.
* Report generation.
* Payment workflows.
* Notifications.

### 🖆 Integration Testing

Test communication with:

* Databases.
* Internal APIs.
* External APIs.
* Message brokers.
* Identity providers.
* Object storage.

### 🖆 Performance Testing

Measure:

* Response time.
* Throughput.
* Concurrent users.
* CPU utilization.
* Memory usage.
* Database latency.
* Error rate.

Compare results against the source environment and defined service objectives.

### 🖆 Security Testing

Perform:

* Dependency scanning.
* Configuration review.
* Authentication testing.
* Authorization testing.
* API security testing.
* TLS verification.
* Access-control validation.

### 🖆 Acceptance Testing

Business stakeholders should validate important workflows before approving production cutover.

# 🗁 Application Cutover and Rollback

### 🖆 Cutover Planning

Define:

* Migration schedule.
* Application freeze window.
* Data synchronization process.
* Deployment sequence.
* DNS or traffic changes.
* Validation checklist.
* Communication plan.
* Approval requirements.

### 🖆 Blue-Green Deployment

Blue-green deployment maintains two application environments.

One environment serves production traffic while the other is prepared and validated.

```mermaid
flowchart TD
    USER[Users]
    ROUTER[Traffic Router]
    BLUE[Blue Environment]
    GREEN[Green Environment]

    USER --> ROUTER
    ROUTER --> BLUE
    ROUTER -.-> GREEN

    BLUE -->|Initial Production| ACTIVE[Production Traffic]
    GREEN -->|After Validation| ACTIVE
```

Traffic is switched to the new environment after validation. The previous environment can remain available for rollback, subject to data consistency and compatibility requirements.

### 🖆 Canary Deployment

Canary deployment gradually directs a portion of production traffic to the new application version.

```mermaid
flowchart TD
    USER[Production Traffic]
    ROUTER[Traffic Router]
    OLD[Existing Version]
    NEW[New Version]
    MONITOR[Monitor Metrics]
    DECISION{Healthy?}
    INCREASE[Increase New Version Traffic]
    ROLLBACK[Return Traffic to Existing Version]

    USER --> ROUTER
    ROUTER --> OLD
    ROUTER --> NEW
    OLD --> MONITOR
    NEW --> MONITOR
    MONITOR --> DECISION
    DECISION -->|Yes| INCREASE
    DECISION -->|No| ROLLBACK
```

Canary releases reduce deployment risk by exposing the new version to a limited portion of traffic first.

### 🖆 Rollback Considerations

A rollback plan should include:

* Previous application version.
* Previous configuration.
* Database compatibility.
* Data changes after cutover.
* Traffic routing.
* DNS changes.
* Background jobs.
* External integrations.

Application rollback is not always sufficient when database schema or data has changed. Use backward-compatible database changes where possible.

# 🗁 Post-Migration Monitoring

### 🖆 Application Health

Monitor:

* Application availability.
* Health endpoint status.
* Error rate.
* Request latency.
* Throughput.
* Failed transactions.
* Active sessions.

### 🖆 Infrastructure Health

Monitor:

* CPU.
* Memory.
* Disk.
* Network.
* Container restarts.
* Instance health.
* Autoscaling activity.

### 🖆 Application Logging

Centralize logs from application instances.

Useful log fields include:

* Timestamp.
* Application name.
* Environment.
* Severity.
* Request ID.
* Trace ID.
* User or service identity where appropriate.
* Error details.

Avoid logging credentials, access tokens, or unnecessary sensitive data.

### 🖆 Distributed Tracing

Use distributed tracing to follow requests across services.

It helps identify latency and failures in applications that use multiple services or external dependencies.

# 🗁 Common Application Migration Challenges

### 🖆 Hardcoded Configuration

Applications may contain fixed server addresses, file paths, or environment-specific values.

Solution:

* Externalize configuration.
* Use environment variables.
* Use service discovery.
* Store secrets securely.

### 🖆 Local File System Dependencies

An application may rely on local disk storage that is unavailable or temporary in the target platform.

Solution:

* Identify file access patterns.
* Move shared files to appropriate storage.
* Update application paths.
* Validate permissions and consistency.

### 🖆 Session Management Problems

Local session storage may fail when requests are distributed across multiple instances.

Solution:

* Use shared session storage.
* Make application services stateless where practical.
* Validate authentication and session behavior.

### 🖆 Runtime Incompatibility

The target platform may not support the existing runtime or libraries.

Solution:

* Assess compatibility early.
* Upgrade dependencies.
* Build reproducible artifacts.
* Test in the target runtime.

### 🖆 External Integration Failures

Applications may lose access to third-party services after migration.

Solution:

* Inventory integrations.
* Validate firewall and DNS rules.
* Review credentials.
* Test API connectivity.
* Verify webhook endpoints.

### 🖆 Database Migration Problems

Application behavior may change because of SQL differences, latency, connection limits, or transaction semantics.

Solution:

* Test against the target database.
* Review queries.
* Validate connection pooling.
* Benchmark critical workflows.

# 🗁 Practical Labs

### 🖆 Lab: Application Discovery

Select a web application and document:

* Architecture.
* Programming language.
* Framework.
* Runtime.
* Dependencies.
* Database.
* Storage.
* External integrations.
* Deployment model.
* Security requirements.

### 🖆 Lab: Containerize an Application

1. Select a simple backend application.
2. Create a Dockerfile.
3. Build a container image.
4. Run the application locally.
5. Configure environment variables.
6. Test the health endpoint.
7. Push the image to a container registry.

### 🖆 Lab: Deploy to a Cloud Platform

Deploy the application to a cloud VM, managed application service, or Kubernetes environment.

Configure networking, secrets, monitoring, and health checks.

### 🖆 Lab: Implement Blue-Green Deployment

Create two deployment environments.

Deploy a new version to the inactive environment, validate it, and switch traffic.

Document the rollback procedure.

### 🖆 Lab: Application Migration Assessment

Create a migration plan for an existing monolithic application.

Include:

* Source environment.
* Target environment.
* Dependencies.
* Migration strategy.
* Configuration changes.
* Data requirements.
* Security controls.
* Testing.
* Cutover.
* Rollback.

# 🗁 Best Practices

* Discover application dependencies before migration.
* Assess runtime and framework compatibility.
* Separate application configuration from code.
* Keep secrets in secure secret-management systems.
* Use reproducible builds and versioned artifacts.
* Automate deployment through CI/CD.
* Prefer stateless application designs when practical.
* Use managed storage for shared application data.
* Validate database and external service connectivity.
* Implement health checks and centralized monitoring.
* Test application functionality and performance.
* Use staged deployments for critical applications.
* Maintain backward compatibility during database changes.
* Define rollback procedures before cutover.
* Obtain business acceptance before completing migration.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is application migration?
2. How is application migration different from server migration?
3. Why is application dependency discovery important?
4. What are the major application migration strategies?
5. What is the difference between rehosting and refactoring?
6. Why should application configuration be externalized?
7. What problems can local session storage create?
8. What is the purpose of a CI/CD pipeline?
9. How does blue-green deployment support rollback?
10. Why must database compatibility be considered during application migration?

### 🖆 Practical Assignment

Plan the migration of a monolithic web application from an on-premises server to a cloud environment.

Your project must include:

* Application inventory.
* Architecture diagram.
* Dependency map.
* Runtime compatibility assessment.
* Target architecture.
* Database and storage strategy.
* Configuration and secret management.
* Network design.
* Security controls.
* CI/CD pipeline.
* Testing strategy.
* Deployment method.
* Cutover plan.
* Rollback plan.
* Monitoring and optimization.

Use Mermaid diagrams for all architecture and process diagrams.

# 🗁 Summary

Application migration moves an application and its required components to a new infrastructure or platform.

It requires more than transferring code. Runtime compatibility, dependencies, configuration, data, storage, networking, security, deployment, and application behavior must all be considered.

Strategies such as rehosting, replatforming, refactoring, and repurchasing provide different levels of change and modernization.

A successful migration combines careful assessment, automated deployment, comprehensive testing, controlled cutover, rollback planning, and continuous monitoring.
