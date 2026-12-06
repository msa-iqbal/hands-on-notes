# Cloud Native

Cloud-native is an approach to designing, building, deploying, and operating applications specifically to take advantage of cloud computing environments.

Cloud-native applications are designed around capabilities such as:

* Elastic scalability.
* Automated infrastructure provisioning.
* Containerization.
* Microservices architecture.
* Continuous integration and delivery.
* Infrastructure as Code.
* Resilience and fault tolerance.
* Observability.
* Automated operations.

Rather than simply moving traditional applications to cloud infrastructure, cloud-native development focuses on building applications that can adapt to dynamic, distributed, and automated environments.

# 🗁 What Is Cloud Native?

### 🖆 Definition

Cloud-native is a software architecture and engineering approach that uses cloud technologies and practices to deliver scalable, resilient, manageable, and loosely coupled applications.

Cloud-native applications are commonly built using:

* Microservices.
* Containers.
* Container orchestration.
* Service discovery.
* API-based communication.
* DevOps practices.
* Continuous delivery.
* Declarative infrastructure management.

Cloud-native does not mean that an application must use every technology in this list. The architecture should be selected according to the application's requirements.

### 🖆 Traditional vs Cloud-Native Applications

**Traditional Applications**

Traditional applications are often deployed as large, tightly coupled systems.

They may depend on:

* Dedicated physical or virtual servers.
* Manual infrastructure provisioning.
* Monolithic application architectures.
* Manual deployment procedures.
* Limited automated scaling.
* Infrastructure-specific configurations.

**Cloud-Native Applications**

Cloud-native applications are designed for distributed infrastructure and automated operations.

They commonly use:

* Independently deployable services.
* Containerized workloads.
* Automated infrastructure provisioning.
* Dynamic resource allocation.
* Automated deployment pipelines.
* Centralized observability.
* Distributed resilience mechanisms.

### 🖆 Architectural Comparison

```mermaid
flowchart TB
    subgraph TRADITIONAL["Traditional Application"]
        U1["Users"] --> LB1["Load Balancer"]
        LB1 --> APP1["Monolithic Application"]
        APP1 --> DB1["Database"]
    end

    subgraph CLOUDNATIVE["Cloud-Native Application"]
        U2["Users"] --> LB2["API Gateway"]
        LB2 --> S1["User Service"]
        LB2 --> S2["Order Service"]
        LB2 --> S3["Payment Service"]
        S1 --> DB2["User Database"]
        S2 --> DB3["Order Database"]
        S3 --> DB4["Payment Database"]
    end
```

The traditional architecture commonly packages multiple application functions into one deployment unit, while the cloud-native example separates application capabilities into independently deployable services.

# 🗁 Cloud-Native Principles

### 🖆 Microservices Architecture

Microservices architecture divides an application into smaller, independently deployable services.

Each service handles a specific business capability and communicates with other services through well-defined interfaces.

Examples include:

* User management.
* Authentication.
* Product catalog.
* Order processing.
* Payment processing.
* Notification delivery.

Benefits include:

* Independent deployment.
* Independent scaling.
* Clearer service ownership.
* Technology flexibility.
* Smaller application release units.
* Better isolation of certain failures.

Microservices also introduce distributed system complexity, including network communication, service discovery, data consistency, and operational overhead.

### 🖆 Containerization

Containerization packages an application with its runtime dependencies into a standardized container image.

Containers provide consistent execution environments across development, testing, and production.

Common technologies include:

* Docker.
* containerd.
* Podman.
* Buildah.

Benefits include:

* Application portability.
* Consistent runtime environments.
* Efficient resource utilization.
* Simplified deployment.
* Reproducible application packaging.

### 🖆 Dynamic Orchestration

Container orchestration platforms automate the deployment, scaling, networking, and management of containerized applications.

Kubernetes is a widely used container orchestration platform.

Typical orchestration capabilities include:

* Container scheduling.
* Service discovery.
* Load balancing.
* Horizontal scaling.
* Health checks.
* Automated restarts.
* Rolling deployments.
* Configuration management.

### 🖆 Automation

Cloud-native environments rely heavily on automation.

Automation reduces manual operational work and improves deployment consistency.

Common automation areas include:

* Infrastructure provisioning.
* Application deployment.
* Configuration management.
* Testing.
* Security validation.
* Monitoring.
* Scaling.
* Backup operations.

### 🖆 Resilience

Cloud-native applications should be designed to tolerate infrastructure and application failures.

Common resilience mechanisms include:

* Multiple application instances.
* Health checks.
* Automatic restarts.
* Load balancing.
* Retry policies.
* Timeouts.
* Circuit breakers.
* Redundant infrastructure.
* Graceful degradation.

### 🖆 Observability

Observability provides insight into the internal behavior of distributed applications.

The three common observability signals are:

* **Metrics:** Numerical measurements of system behavior.
* **Logs:** Records of application and infrastructure events.
* **Traces:** Information describing requests as they travel through distributed services.

These signals help teams understand performance, detect failures, and investigate incidents.

# 🗁 Cloud-Native Architecture

### 🖆 Typical Architecture

A cloud-native application commonly contains multiple layers of infrastructure and application services.

```mermaid
flowchart TB
    USERS["Users"]
    DNS["DNS / Global Traffic Management"]
    EDGE["CDN / Web Application Firewall"]
    LB["Load Balancer / API Gateway"]

    USERS --> DNS
    DNS --> EDGE
    EDGE --> LB

    subgraph PLATFORM["Cloud-Native Platform"]
        S1["User Service"]
        S2["Order Service"]
        S3["Payment Service"]
        S4["Notification Service"]

        S1 <--> S2
        S2 <--> S3
        S2 --> S4
    end

    LB --> S1
    LB --> S2
    LB --> S3

    subgraph DATA["Data Layer"]
        DB1["User Database"]
        DB2["Order Database"]
        DB3["Payment Database"]
        CACHE["Distributed Cache"]
        MQ["Message Broker"]
    end

    S1 --> DB1
    S2 --> DB2
    S3 --> DB3
    S1 --> CACHE
    S2 --> MQ
    MQ --> S4
```

### 🖆 Architecture Components

**Traffic Management**

DNS, content delivery networks, web application firewalls, load balancers, and API gateways control how requests reach application services.

**Application Services**

Independent services implement business capabilities and communicate through APIs or asynchronous messaging.

**Data Layer**

Databases, caches, object storage, and message brokers provide persistent storage and communication mechanisms.

**Container Platform**

A container orchestration platform schedules and manages application workloads.

**Observability Platform**

Metrics, logs, and traces provide operational visibility across distributed services.

**Automation Platform**

CI/CD pipelines and infrastructure automation manage application delivery and infrastructure changes.

# 🗁 Cloud-Native Technologies

### 🖆 Containers

Containers package applications and their dependencies into isolated execution environments.

Important container technologies include:

* Docker Engine.
* containerd.
* Podman.
* Buildah.
* Open Container Initiative (OCI) specifications.

Containers are commonly used to package microservices and other application workloads.

### 🖆 Kubernetes

Kubernetes automates the deployment, scaling, and management of containerized applications.

Important Kubernetes concepts include:

* Pods.
* Deployments.
* Services.
* ConfigMaps.
* Secrets.
* Ingress.
* StatefulSets.
* Persistent Volumes.
* Horizontal Pod Autoscaler.

Kubernetes provides a declarative platform for managing containerized workloads.

### 🖆 Service Mesh

A service mesh manages service-to-service communication in distributed applications.

Common capabilities include:

* Traffic routing.
* Mutual TLS.
* Service discovery.
* Retries.
* Timeouts.
* Load balancing.
* Traffic observability.

Popular service mesh technologies include:

* Istio.
* Linkerd.
* Consul service mesh.

A service mesh is useful when the operational complexity of service communication justifies its additional infrastructure and management overhead.

### 🖆 API Gateway

An API gateway provides a controlled entry point for client requests to backend services.

Common capabilities include:

* Request routing.
* Authentication.
* Authorization.
* Rate limiting.
* Request transformation.
* API version management.
* Monitoring.

Examples include:

* Kong.
* NGINX.
* Envoy Gateway.
* Amazon API Gateway.
* Azure API Management.

### 🖆 Message Brokers

Message brokers enable asynchronous communication between distributed application components.

Common technologies include:

* Apache Kafka.
* RabbitMQ.
* NATS.
* Amazon SQS.
* Google Cloud Pub/Sub.

Message-based communication helps decouple services and supports event-driven architectures.

# 🗁 Cloud-Native Application Design

### 🖆 Twelve-Factor App Methodology

The Twelve-Factor App methodology describes principles for building modern software-as-a-service applications.

It provides useful guidance for cloud-native application development.

The twelve factors are:

| Factor | Principle | Description |
|---|---|---|
| Codebase | One codebase | Track one codebase in version control with multiple deployments |
| Dependencies | Explicitly declare | Declare and isolate dependencies |
| Config | Store in environment | Separate configuration from application code |
| Backing Services | Treat as attached resources | Access databases and other services through configuration |
| Build, Release, Run | Separate stages | Separate build, release, and execution |
| Processes | Stateless processes | Avoid relying on local process state |
| Port Binding | Export services | Expose services through network ports |
| Concurrency | Scale through processes | Scale by running additional process instances |
| Disposability | Fast startup and graceful shutdown | Support rapid startup and reliable termination |
| Dev/Prod Parity | Keep environments similar | Reduce differences between development and production |
| Logs | Treat logs as event streams | Send logs to an execution environment |
| Admin Processes | Run administrative tasks as one-off processes | Execute management tasks separately from application processes |

Reference: [The Twelve-Factor App](https://12factor.net/)

### 🖆 Stateless Application Design

A stateless application does not depend on local process memory to preserve user session state between requests.

Instead, session data is stored in external systems such as:

* Redis.
* Distributed caches.
* Databases.
* Dedicated session stores.
* Signed client-side tokens.

Stateless services are easier to scale horizontally because requests can be handled by different application instances.

### 🖆 Externalized Configuration

Application configuration should be separated from application code.

Examples include:

* Database connection strings.
* API endpoints.
* Feature flags.
* Environment-specific settings.
* Service credentials.
* Runtime options.

Sensitive configuration values should be stored in appropriate secrets management systems rather than committed to source control.

### 🖆 Graceful Shutdown

Cloud-native applications should handle termination signals correctly.

A graceful shutdown process generally involves:

1. Stop accepting new requests.
2. Allow active requests to complete within a defined period.
3. Close database connections.
4. Flush pending operations.
5. Release application resources.
6. Exit cleanly.

This behavior is important during rolling deployments, scaling operations, and infrastructure maintenance.

# 🗁 Cloud-Native Deployment Strategies

### 🖆 Rolling Deployment

A rolling deployment gradually replaces existing application instances with new instances.

```mermaid
flowchart TD
    A["Version 1 Running"]
    B["Start Version 2 Instance"]
    C["Verify Version 2 Health"]
    D["Replace Another Version 1 Instance"]
    E["Complete Replacement"]
    F["Version 2 Running"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

Advantages:

* Gradual application replacement.
* Reduced deployment interruption.
* Controlled resource transition.

Considerations:

* Application versions may temporarily coexist.
* Database schema changes must support compatibility.
* Rollback procedures should be defined.

### 🖆 Blue-Green Deployment

Blue-green deployment maintains two production-like environments.

One environment handles production traffic while the other receives the new application version.

```mermaid
flowchart TB
    USERS["Users"]
    ROUTER["Traffic Router"]

    USERS --> ROUTER

    ROUTER --> BLUE["Blue Environment"]
    ROUTER -.-> GREEN["Green Environment"]

    BLUE --> V1["Application Version 1"]
    GREEN --> V2["Application Version 2"]

    ROUTER --> SWITCH["Traffic Switch"]
    SWITCH -.-> GREEN
```

Advantages:

* Fast traffic switching.
* Easier rollback.
* Production-like validation before release.

Considerations:

* Additional infrastructure costs.
* Data compatibility.
* Database migration coordination.
* Shared dependency management.

### 🖆 Canary Deployment

A canary deployment releases a new application version to a small percentage of users before expanding the rollout.

```mermaid
flowchart TD
    USERS["Production Traffic"]
    ROUTER["Traffic Router"]

    USERS --> ROUTER

    ROUTER --> OLD["Stable Version"]
    ROUTER --> CANARY["Canary Version"]

    CANARY --> METRICS["Monitor Errors and Performance"]
    METRICS --> DECISION{"Deployment Healthy?"}

    DECISION -->|"Yes"| EXPAND["Increase Canary Traffic"]
    DECISION -->|"No"| ROLLBACK["Return Traffic to Stable Version"]

    EXPAND --> COMPLETE["Complete Rollout"]
```

Advantages:

* Reduced release risk.
* Real production feedback.
* Gradual traffic migration.

Considerations:

* Requires traffic control.
* Requires reliable monitoring.
* May need user or session consistency.
* Rollback procedures must be automated or clearly defined.

# 🗁 Cloud-Native DevOps

### 🖆 DevOps Integration

Cloud-native development commonly uses DevOps practices to connect software development and operations.

The goal is to deliver software reliably through collaboration, automation, feedback, and continuous improvement.

Common practices include:

* Version control.
* Automated testing.
* Continuous integration.
* Continuous delivery.
* Infrastructure as Code.
* Configuration automation.
* Monitoring.
* Incident management.

### 🖆 CI/CD Pipeline

A CI/CD pipeline automates the process of building, testing, packaging, and deploying applications.

```mermaid
flowchart LR
    DEV["Developer Commit"]
    BUILD["Build"]
    TEST["Automated Tests"]
    SCAN["Security Scanning"]
    IMAGE["Build Container Image"]
    REGISTRY["Container Registry"]
    DEPLOY["Deploy to Platform"]
    MONITOR["Monitor Application"]

    DEV --> BUILD
    BUILD --> TEST
    TEST --> SCAN
    SCAN --> IMAGE
    IMAGE --> REGISTRY
    REGISTRY --> DEPLOY
    DEPLOY --> MONITOR
```

### 🖆 GitOps

GitOps is an operational approach that uses Git repositories as the source of truth for declarative infrastructure and application configurations.

A GitOps controller continuously compares the desired state stored in Git with the actual state of the environment.

When differences are detected, the controller works to reconcile the environment.

Common GitOps tools include:

* Argo CD.
* Flux.

Benefits include:

* Version-controlled configuration.
* Auditable infrastructure changes.
* Repeatable deployments.
* Automated reconciliation.
* Improved deployment consistency.

# 🗁 Cloud-Native Scalability

### 🖆 Horizontal Scaling

Horizontal scaling increases capacity by adding more application instances.

For example:

* One instance handles normal traffic.
* Additional instances are created when demand increases.
* Instances are removed when demand decreases.

```mermaid
flowchart TB
    LB["Load Balancer"]

    LB --> A["Instance 1"]
    LB --> B["Instance 2"]
    LB --> C["Instance 3"]
    LB --> D["Instance 4"]

    subgraph SCALE["Horizontal Scaling"]
        A
        B
        C
        D
    end
```

Horizontal scaling is particularly useful for stateless services.

### 🖆 Vertical Scaling

Vertical scaling increases the resources assigned to an existing instance.

Examples:

* Increasing CPU allocation.
* Increasing memory.
* Selecting a larger virtual machine.
* Increasing storage performance.

Vertical scaling can be useful when an application cannot easily distribute its workload across multiple instances.

However, it is limited by available machine sizes and may require restarts or maintenance.

### 🖆 Autoscaling

Autoscaling automatically adjusts infrastructure capacity according to workload conditions.

Common scaling metrics include:

* CPU utilization.
* Memory utilization.
* Request rate.
* Queue length.
* Network throughput.
* Custom application metrics.

A cloud-native platform may use multiple scaling mechanisms, such as application-level autoscaling and cluster-level node autoscaling.

# 🗁 Cloud-Native Resilience

### 🖆 Health Checks

Health checks determine whether an application instance is functioning correctly.

Common health check types include:

**Liveness Check**

Determines whether an application is running and should continue operating.

**Readiness Check**

Determines whether an application is ready to receive traffic.

**Startup Check**

Determines whether an application has completed its initial startup process.

In Kubernetes, these are implemented through liveness, readiness, and startup probes.

### 🖆 Circuit Breaker Pattern

A circuit breaker prevents repeated requests to a service that is experiencing failures.

It commonly operates in three states:

* **Closed:** Requests are allowed.
* **Open:** Requests are temporarily blocked.
* **Half-Open:** A limited number of requests are allowed to test recovery.

```mermaid
stateDiagram-v2
    [*] --> Closed

    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Recovery timeout
    HalfOpen --> Closed: Requests succeed
    HalfOpen --> Open: Requests fail
```

Circuit breakers help prevent cascading failures in distributed systems.

### 🖆 Retry and Timeout

Retries allow applications to repeat failed operations when errors are temporary.

Timeouts limit how long an application waits for an external service.

Retries should be designed carefully:

* Use bounded retry attempts.
* Apply exponential backoff where appropriate.
* Add jitter to reduce synchronized retries.
* Avoid retrying non-idempotent operations without safeguards.
* Set reasonable request timeouts.

### 🖆 Bulkhead Pattern

The bulkhead pattern isolates application components so that failure in one component does not consume all available resources.

For example, an application can use separate connection pools for payment processing and reporting operations.

This prevents excessive demand in one subsystem from exhausting resources needed by another subsystem.

# 🗁 Cloud-Native Observability

### 🖆 Metrics

Metrics provide numerical measurements of system performance and behavior.

Examples include:

* CPU utilization.
* Memory usage.
* Request rate.
* Error rate.
* Request latency.
* Queue depth.
* Database connections.

Prometheus is commonly used for metrics collection and monitoring.

### 🖆 Logs

Logs record application and infrastructure events.

Useful log information includes:

* Timestamp.
* Log severity.
* Service name.
* Request identifier.
* Trace identifier.
* Error details.
* Relevant application context.

Structured logging, commonly using JSON, makes logs easier to search and analyze.

### 🖆 Distributed Tracing

Distributed tracing follows a request as it moves through multiple services.

A trace contains spans that represent individual operations.

For example, an order request may travel through:

1. API Gateway.
2. Authentication Service.
3. Order Service.
4. Payment Service.
5. Notification Service.

Tracing helps identify slow services, communication failures, and performance bottlenecks.

### 🖆 OpenTelemetry

OpenTelemetry is an open-source observability framework for generating, collecting, and exporting telemetry data.

It supports:

* Metrics.
* Logs.
* Distributed traces.

It helps standardize instrumentation across different programming languages and infrastructure environments.

Reference: [OpenTelemetry Documentation](https://opentelemetry.io/docs/)

# 🗁 Cloud-Native Security

### 🖆 Identity and Access Management

Cloud-native applications use identity and access management to control access to services and resources.

Important practices include:

* Least privilege.
* Role-based access control.
* Workload identities.
* Short-lived credentials.
* Multi-factor authentication.
* Automated credential rotation.

Applications should avoid embedding permanent cloud credentials in container images or source code.

### 🖆 Secrets Management

Secrets include sensitive information such as:

* Database passwords.
* API keys.
* Authentication tokens.
* Private keys.
* Service credentials.

Secrets should be stored in dedicated secrets management systems.

Examples include:

* AWS Secrets Manager.
* Azure Key Vault.
* Google Cloud Secret Manager.
* HashiCorp Vault.

### 🖆 Container Security

Container security should cover the complete container lifecycle.

Important practices include:

* Use trusted base images.
* Scan images for vulnerabilities.
* Keep dependencies updated.
* Run containers as non-root users where practical.
* Minimize image size.
* Restrict container privileges.
* Apply resource limits.
* Protect container registries.
* Sign and verify images where appropriate.

### 🖆 Software Supply Chain Security

A software supply chain includes the tools, dependencies, build processes, artifacts, and repositories used to produce an application.

Security practices include:

* Dependency scanning.
* Source code analysis.
* Build pipeline protection.
* Artifact integrity verification.
* Software Bill of Materials (SBOM).
* Image signing.
* Provenance verification.

# 🗁 Cloud-Native vs Cloud-Based vs Cloud-Ready

### 🖆 Cloud-Based

A cloud-based application is hosted or operated using cloud infrastructure.

It may still use traditional architecture and deployment practices.

### 🖆 Cloud-Ready

A cloud-ready application is suitable for deployment in a cloud environment but may not fully use cloud-native design principles.

For example, a traditional monolithic application may be migrated to a cloud virtual machine without significant architectural changes.

### 🖆 Cloud-Native

A cloud-native application is designed to take advantage of cloud capabilities such as automation, elasticity, resilience, and distributed architecture.

### 🖆 Comparison

| Characteristic | Cloud-Based | Cloud-Ready | Cloud-Native |
|---|---|---|---|
| Runs in Cloud | Yes | Yes | Yes |
| Cloud-Specific Design | Not required | Some | Deliberate |
| Automation | Optional | Often partial | Common |
| Containers | Optional | Optional | Common |
| Microservices | Not required | Not required | Common, not mandatory |
| Elastic Scaling | Depends on design | Supported where configured | Common architectural goal |
| Resilience | Depends on design | Improved for cloud deployment | Designed into the system |
| DevOps Integration | Optional | Often partial | Common |

# 🗁 Cloud-Native Challenges

### 🖆 Distributed System Complexity

Microservices introduce network communication, distributed transactions, partial failures, and service dependencies.

### 🖆 Operational Overhead

Container orchestration, service meshes, monitoring systems, and deployment pipelines require maintenance and specialist knowledge.

### 🖆 Security Complexity

Multiple services and deployment environments increase the number of identities, endpoints, configurations, and potential attack surfaces.

### 🖆 Data Consistency

Distributed services may maintain separate databases.

Maintaining consistency across services requires deliberate strategies such as events, sagas, and eventual consistency.

### 🖆 Debugging Difficulty

A single user request may pass through many services, making root-cause analysis more difficult without centralized logs and distributed tracing.

### 🖆 Cost Management

Over-provisioned clusters, excessive replicas, unnecessary managed services, and cross-service communication can increase costs.

### 🖆 Microservices Are Not Always Necessary

A well-structured monolithic application may be more appropriate for a small application or a team with limited operational resources.

Cloud-native engineering is about choosing suitable cloud capabilities, not introducing architectural complexity without a clear benefit.

# 🗁 Cloud-Native Best Practices

### 🖆 Design for Failure

Assume that individual services, containers, networks, and infrastructure components can fail.

Implement health checks, timeouts, retries, redundancy, and recovery mechanisms.

### 🖆 Automate Everything Practical

Automate repeatable tasks such as infrastructure provisioning, testing, deployment, and configuration management.

### 🖆 Keep Services Loosely Coupled

Define clear service boundaries and minimize unnecessary dependencies between application components.

### 🖆 Externalize Configuration

Keep environment-specific configuration outside application code and manage secrets securely.

### 🖆 Implement Observability Early

Introduce metrics, structured logging, and distributed tracing during application development.

### 🖆 Secure the Software Supply Chain

Scan dependencies, protect build pipelines, validate artifacts, and maintain software provenance.

### 🖆 Design for Horizontal Scaling

Use stateless application services and external state management where appropriate.

### 🖆 Use Declarative Infrastructure

Define the desired infrastructure and application state through version-controlled configuration.

### 🖆 Establish Cost Controls

Use resource limits, autoscaling policies, monitoring, and regular cost reviews.

### 🖆 Avoid Unnecessary Complexity

Adopt containers, microservices, service meshes, and orchestration platforms when their benefits justify their operational costs.

# 🗁 Practical Exercises

### 🖆 Exercise: Design a Cloud-Native Application

Design an e-commerce application using the following services:

* User Service.
* Product Service.
* Order Service.
* Payment Service.
* Notification Service.

Define:

* Service responsibilities.
* API communication.
* Database ownership.
* Container deployment.
* Service discovery.
* Authentication.
* Monitoring.

Draw the architecture using Mermaid.

### 🖆 Exercise: Containerize an Application

Choose a simple application written in Node.js, Python, or another programming language.

Create:

* A Dockerfile.
* A container image.
* Environment-based configuration.
* A health endpoint.
* A container runtime configuration.

Run the application locally and verify that it works independently of your development environment.

### 🖆 Exercise: Design a CI/CD Pipeline

Create a pipeline that performs:

* Source code checkout.
* Dependency installation.
* Automated tests.
* Static analysis.
* Security scanning.
* Container image creation.
* Image publishing.
* Deployment.

Document how failed stages prevent an unsafe release.

### 🖆 Exercise: Implement Observability

Instrument a sample application with:

* Structured logs.
* Application metrics.
* Distributed tracing.

Identify how a request can be traced across multiple services.

### 🖆 Exercise: Implement Resilience Patterns

Implement or simulate:

* Health checks.
* Request timeouts.
* Retry policies.
* Circuit breakers.
* Graceful shutdown.

Document how each mechanism handles a failure scenario.

# 🗁 Key Takeaways

* Cloud-native is an approach to designing and operating applications specifically for cloud environments.
* Common principles include automation, scalability, resilience, and observability.
* Microservices divide applications into independently deployable services.
* Containers provide consistent application packaging and execution environments.
* Kubernetes automates container orchestration.
* CI/CD and GitOps improve deployment automation and consistency.
* Stateless design supports horizontal scaling.
* Rolling, blue-green, and canary deployments are common release strategies.
* Metrics, logs, and traces provide observability.
* Security must cover applications, containers, identities, infrastructure, and software supply chains.
* Cloud-native architecture introduces operational and distributed-system complexity.
* Not every application needs microservices or Kubernetes.

# 🗁 Further Learning

* [Cloud Native Computing Foundation](https://www.cncf.io/)
* [CNCF Cloud Native Definition](https://github.com/cncf/toc/blob/main/DEFINITION.md)
* [Kubernetes Documentation](https://kubernetes.io/docs/)
* [Docker Documentation](https://docs.docker.com/)
* [The Twelve-Factor App](https://12factor.net/)
* [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
* [CNCF Landscape](https://landscape.cncf.io/)
