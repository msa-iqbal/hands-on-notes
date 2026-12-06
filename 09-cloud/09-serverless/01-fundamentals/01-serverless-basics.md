# Serverless Computing Basics

Serverless computing is a cloud computing execution model in which the cloud provider manages the underlying infrastructure, including server provisioning, operating system maintenance, runtime infrastructure, and much of the operational scaling.

Developers focus primarily on application code, business logic, and service integration instead of managing servers.

Despite its name, serverless computing does not mean that applications run without servers. Servers still exist, but infrastructure management is abstracted away from application developers.

Serverless computing is commonly associated with Function as a Service (FaaS), managed application platforms, event-driven execution, and serverless databases.

# 🗁 What Is Serverless Computing?

Serverless computing allows applications to execute code or provide services without requiring developers to provision and maintain dedicated server infrastructure.

The cloud provider dynamically manages the resources required to execute workloads.

Key characteristics include:

* Infrastructure abstraction.
* Automatic scaling.
* Event-driven execution.
* Usage-based billing.
* Managed runtime environments.
* Reduced infrastructure administration.
* Integration with managed cloud services.

For example, an application might execute a function whenever a user uploads an image. The cloud platform automatically invokes the function, provides the required execution environment, and scales according to incoming events.

# 🗁 Why Serverless Computing Exists

Traditional application hosting requires organizations to manage infrastructure even when applications receive little or no traffic.

This creates several operational challenges:

* Provisioning servers before workloads need them.
* Maintaining operating systems and runtime environments.
* Configuring load balancing and scaling.
* Managing server capacity during traffic spikes.
* Paying for provisioned infrastructure during idle periods.
* Monitoring and maintaining distributed infrastructure.

Serverless computing addresses many of these challenges by transferring infrastructure responsibilities to the cloud provider.

# 🗁 Traditional Computing vs Serverless Computing

| Area | Traditional Computing | Serverless Computing |
|---|---|---|
| Infrastructure | Customer-managed or partially managed | Provider-managed |
| Server provisioning | Usually required | Generally abstracted |
| Scaling | Manual or configured autoscaling | Platform-managed scaling |
| Execution | Long-running processes or services | Often event-driven or request-driven |
| Billing | Often based on allocated resources and time | Commonly based on requests and resource consumption |
| Maintenance | Customer manages much of the stack | Provider manages infrastructure |
| Runtime control | Usually greater | Depends on platform |
| Operational responsibility | Higher infrastructure responsibility | Lower infrastructure responsibility |

Serverless platforms do not eliminate all operational responsibilities. Developers remain responsible for application architecture, security configuration, data management, observability, and workload reliability.

# 🗁 How Serverless Computing Works

A typical serverless execution flow begins when an event or request reaches a cloud service.

The platform identifies the configured handler, provides an execution environment, runs the application code, and returns or stores the result.

The execution environment may be reused for subsequent invocations, but applications must not assume that it will remain available indefinitely.

```mermaid
flowchart TD
    A["Client or External Event"] --> B["API Gateway or Event Source"]
    B --> C["Serverless Platform"]
    C --> D["Function Invocation"]
    D --> E["Application Logic"]
    E --> F["Managed Database or Storage"]
    E --> G["External Service"]
    F --> H["Result or Event Response"]
    G --> H
    H --> I["Client or Downstream Consumer"]
```

# 🗁 Main Components of Serverless Architecture

**Function as a Service (FaaS)**

FaaS allows developers to deploy individual functions that execute in response to events or requests.

Examples include:

* AWS Lambda.
* Azure Functions.
* Google Cloud Run functions.

**API Gateway**

An API gateway provides an HTTP interface to backend services and functions.

Common responsibilities include:

* Request routing.
* Authentication and authorization integration.
* Request validation.
* Rate limiting.
* API versioning.
* Request and response transformation.

Examples include Amazon API Gateway and Azure API Management.

**Event Sources**

Event sources initiate serverless execution.

Examples include:

* HTTP requests.
* Object storage uploads.
* Database changes.
* Message queue events.
* Scheduled events.
* Streaming data.

**Managed Databases**

Serverless applications frequently use managed databases to avoid maintaining database servers.

Examples include:

* Amazon DynamoDB.
* Amazon Aurora Serverless.
* Azure Cosmos DB.
* Google Cloud Firestore.
* Google Cloud Spanner.

**Object Storage**

Object storage provides durable storage for files and application objects.

Examples include:

* Amazon S3.
* Azure Blob Storage.
* Google Cloud Storage.

**Identity and Access Management**

IAM controls which functions, users, and services can access cloud resources.

Examples include:

* AWS IAM roles.
* Azure managed identities.
* Google Cloud service accounts.

# 🗁 Serverless Execution Models

Serverless computing includes several execution models.

**Function as a Service**

FaaS executes application functions in response to events or requests.

Typical characteristics:

* Event-driven invocation.
* Platform-managed execution environments.
* Automatic scaling.
* Execution-based billing.
* Short-lived or bounded execution workloads, depending on the platform.

**Serverless Containers**

Serverless container platforms execute containerized applications without requiring users to manage the underlying server infrastructure.

Examples include:

* AWS Fargate.
* Azure Container Apps.
* Google Cloud Run.

Unlike traditional function platforms, these services can run containerized web applications, APIs, background workers, and other workloads.

**Serverless Databases**

Serverless databases provide managed data services with capacity management and scaling abstractions.

Depending on the database, billing may be based on requests, consumed capacity, storage, provisioned units, or other usage measurements.

**Backend as a Service (BaaS)**

BaaS provides managed backend capabilities such as:

* Authentication.
* Database access.
* File storage.
* Push notifications.
* API services.

Examples include Firebase and Supabase.

BaaS and FaaS are related approaches but are not identical. BaaS provides managed backend capabilities, while FaaS provides an execution model for application code.

# 🗁 Serverless Architecture Example

Consider an image-processing application.

Users upload images to object storage. The upload event triggers a function that validates the image, generates thumbnails, and stores the processed files.

```mermaid
flowchart TD
    A["User Uploads Image"] --> B["Object Storage"]
    B --> C["Upload Event"]
    C --> D["Serverless Function"]
    D --> E["Validate Image"]
    E --> F["Generate Thumbnail"]
    F --> G["Store Processed Image"]
    G --> H["Update Database"]
    H --> I["Notify Application"]
```

This architecture separates file storage, processing, metadata management, and notification responsibilities.

Each component can scale independently according to its workload.

# 🗁 Serverless Characteristics

**No Server Management**

The provider manages the underlying compute infrastructure.

Developers generally do not need to:

* Provision virtual machines.
* Install operating systems.
* Configure host-level patching.
* Maintain physical servers.
* Manage server capacity directly.

**Automatic Scaling**

Serverless platforms can increase or decrease execution capacity according to incoming workload demand.

Scaling behavior depends on platform limits, concurrency settings, quotas, and workload characteristics.

**Event-Driven Execution**

Functions commonly execute in response to events.

This makes serverless suitable for asynchronous processing, automation, and event-driven architectures.

**Usage-Based Billing**

Many serverless services charge according to actual usage.

Billing dimensions can include:

* Number of invocations.
* Execution duration.
* Allocated memory or compute resources.
* Requests processed.
* Data storage.
* Network data transfer.
* Provisioned or minimum capacity.

Usage-based billing does not necessarily mean that every serverless service has zero cost while idle.

**Managed Runtime**

The provider manages the infrastructure and execution environment. The developer selects from supported runtimes, configurations, or container images depending on the platform.

**Stateless Execution**

Serverless functions should generally be designed to operate without depending on persistent local execution state.

Persistent application data should be stored in external services such as databases, object storage, or managed caches.

**Infrastructure Abstraction**

Developers interact with platform APIs, deployment configurations, and managed services instead of managing physical infrastructure.

# 🗁 Serverless vs Virtual Machines

Virtual machines provide isolated operating system environments with greater infrastructure control.

Serverless computing abstracts much of the infrastructure management.

| Feature | Virtual Machines | Serverless |
|---|---|---|
| OS management | Customer-managed | Provider-managed |
| Server configuration | Extensive control | Platform-dependent |
| Scaling | Manual or autoscaling | Platform-managed |
| Runtime duration | Suitable for long-running workloads | Depends on service execution limits |
| Infrastructure control | High | Lower |
| Operational overhead | Higher | Generally lower |
| Workload flexibility | Broad | Depends on supported execution model |
| Billing | Often based on instance allocation and runtime | Often usage-based |

Choose virtual machines when workloads require operating system control, specialized software, persistent processes, or specific infrastructure configurations.

Choose serverless when workloads benefit from managed execution, event-driven processing, and automatic scaling.

# 🗁 Serverless vs Containers

Containers package applications and their dependencies into portable execution environments.

Serverless platforms can execute functions or containers without requiring users to manage the underlying servers.

| Feature | Self-Managed Containers | Serverless Platforms |
|---|---|---|
| Container management | Customer-managed | Provider-managed in managed offerings |
| Orchestration | Often required | Platform-provided |
| Scaling | Configured by operator or orchestrator | Usually platform-managed |
| Infrastructure maintenance | Customer responsibility | Provider responsibility |
| Runtime control | High | Platform-dependent |
| Deployment flexibility | High | Depends on service |
| Billing | Often based on allocated capacity | Often usage-based or capacity-based |

Serverless containers combine container portability with managed infrastructure operations.

# 🗁 Popular Serverless Platforms

**Amazon Web Services**

<text> </text>

| Service | Purpose |
|---|---|
| AWS Lambda | Function execution |
| Amazon API Gateway | API management |
| AWS Fargate | Serverless container execution |
| Amazon S3 | Object storage |
| Amazon DynamoDB | Managed NoSQL database |
| Amazon EventBridge | Event routing |
| AWS Step Functions | Workflow orchestration |

**Microsoft Azure**

| Service | Purpose |
|---|---|
| Azure Functions | Function execution |
| Azure Container Apps | Managed container applications |
| Azure Logic Apps | Workflow automation |
| Azure API Management | API management |
| Azure Blob Storage | Object storage |
| Azure Cosmos DB | Managed distributed database |
| Azure Service Bus | Messaging |

**Google Cloud Platform**

| Service | Purpose |
|---|---|
| Cloud Run functions | Function-oriented serverless execution |
| Cloud Run | Managed container execution |
| API Gateway | API management |
| Cloud Storage | Object storage |
| Firestore | Managed NoSQL database |
| Eventarc | Event routing |
| Workflows | Workflow orchestration |

Cloud service names, capabilities, execution limits, and regional availability can change over time.

# 🗁 Serverless Request Lifecycle

A typical HTTP-triggered serverless function follows this sequence:

1. A client sends an HTTP request.
2. An API gateway or serverless HTTP endpoint receives the request.
3. The platform authenticates or authorizes the request according to its configuration.
4. The platform selects the appropriate function.
5. An execution environment is allocated or reused.
6. The function executes application logic.
7. The function communicates with required services.
8. The platform returns the response.
9. Execution metrics and logs are made available for monitoring.

```mermaid
sequenceDiagram
    participant Client
    participant API as API Gateway
    participant Platform as Serverless Platform
    participant Function
    participant DB as Managed Database

    Client->>API: HTTP Request
    API->>Platform: Invoke Function
    Platform->>Function: Start or Reuse Execution
    Function->>DB: Query Data
    DB-->>Function: Return Data
    Function-->>Platform: Function Result
    Platform-->>API: HTTP Response
    API-->>Client: Response
```

# 🗁 Serverless Use Cases

Serverless computing is useful for workloads that benefit from event-driven execution and managed infrastructure.

**REST APIs**

Functions can implement backend endpoints for web and mobile applications.

**File Processing**

Functions can process uploaded documents, images, videos, and archives.

**Scheduled Automation**

Scheduled functions can perform recurring tasks such as:

* Sending notifications.
* Generating reports.
* Cleaning temporary files.
* Synchronizing external systems.
* Running periodic maintenance jobs.

**Data Processing**

Serverless functions can process events, transform records, validate data, and integrate with streaming pipelines.

**IoT Applications**

Device events can trigger functions that process telemetry, update databases, and generate notifications.

**Webhook Processing**

Functions can receive webhooks from external services and execute corresponding business logic.

**Application Integration**

Functions can connect independent cloud services and coordinate data exchange.

# 🗁 Serverless Benefits

* **Reduced infrastructure management:** Developers spend less time maintaining servers.
* **Automatic scaling:** Execution capacity can adapt to changing traffic.
* **Cost efficiency:** Suitable workloads can avoid paying for continuously allocated compute capacity.
* **Faster development:** Managed services reduce infrastructure implementation work.
* **Event-driven integration:** Functions integrate naturally with messaging, storage, and event services.
* **High availability options:** Cloud providers offer managed infrastructure across supported failure domains.
* **Operational simplicity:** Infrastructure provisioning and maintenance responsibilities are reduced.

# 🗁 Serverless Limitations

Serverless computing also introduces architectural and operational constraints.

**Cold Starts**

A cold start occurs when a platform must initialize an execution environment before processing an invocation.

Initialization may involve:

* Allocating execution resources.
* Starting the runtime.
* Loading application dependencies.
* Initializing application components.

Cold-start behavior varies by platform, runtime, configuration, and workload.

**Execution Limits**

Function platforms commonly impose limits on execution duration, memory, concurrency, deployment size, and other resources.

Applications must be designed around the limits of their selected service.

**Vendor Lock-In**

Applications can become dependent on provider-specific APIs, event formats, IAM models, and deployment configurations.

Using standard protocols, portable application code, infrastructure as code, and clear service boundaries can reduce migration complexity.

**Distributed Debugging**

Serverless applications often consist of multiple functions and managed services.

Debugging requires distributed tracing, centralized logging, correlation identifiers, and structured observability.

**Limited Infrastructure Control**

Developers cannot always control operating systems, runtime internals, network configurations, or execution environments.

**Cost Unpredictability**

Unexpected traffic, inefficient execution, excessive retries, and data transfer can increase costs.

**State Management**

Function instances should not be treated as reliable persistent storage. Applications need external state management.

**Concurrency and Downstream Limits**

Automatic scaling can increase simultaneous requests against databases and external services.

Applications must control concurrency, connection usage, retries, and backpressure.

# 🗁 Serverless Architecture Principles

Follow these principles when designing serverless applications:

* Keep functions focused on a clear responsibility.
* Design functions to be stateless where possible.
* Store persistent state in managed external services.
* Make event processing idempotent.
* Implement appropriate timeout and retry policies.
* Use asynchronous processing for long-running workflows.
* Apply least-privilege IAM permissions.
* Validate and sanitize incoming requests.
* Use structured logging and distributed tracing.
* Monitor concurrency, latency, errors, and cost.
* Avoid unnecessary synchronous service dependencies.
* Design for duplicate and out-of-order event delivery where applicable.
* Apply quotas and rate limits to protect downstream services.

# 🗁 Practical Example: Serverless Image Processing

Consider a system that automatically generates thumbnails whenever users upload images.

The architecture contains:

* Object storage for uploaded files.
* An event notification mechanism.
* A serverless function for image processing.
* A database for image metadata.
* Logging and monitoring services.

The processing sequence is:

```mermaid
flowchart TD
    A["Upload Image"] --> B["Object Storage"]
    B --> C["Object Created Event"]
    C --> D["Image Processing Function"]
    D --> E["Validate File"]
    E --> F["Generate Thumbnail"]
    F --> G["Save Thumbnail"]
    G --> H["Save Metadata"]
    H --> I["Complete Processing"]
```

A production implementation should also consider unsupported file types, duplicate events, corrupted files, processing failures, retry behavior, and dead-letter handling.

# 🗁 Hands-On Lab: Understand a Serverless Function

This lab introduces a simple serverless function using Python.

**Create the function**

```python
def handler(event, context):
    name = event.get("name", "Guest")

    return {
        "statusCode": 200,
        "body": {
            "message": f"Hello, {name}!"
        }
    }
```

The function receives an event object and returns a response.

**Test the function locally**

```python
event = {
    "name": "Developer"
}

response = handler(event, None)

print(response)
```

Expected output:

```python
{
    "statusCode": 200,
    "body": {
        "message": "Hello, Developer!"
    }
}
```

This is a simplified handler example. Actual event structures, return formats, and handler signatures depend on the selected cloud platform and integration type.

**Understand the execution flow**

1. The platform receives an event.
2. The platform invokes the handler.
3. The handler extracts the input.
4. Application logic processes the input.
5. The handler returns the result.

**Lab exercises**

* Change the input name.
* Add a second event property.
* Validate missing input values.
* Return a different HTTP status code.
* Add structured logging.
* Handle invalid input.
* Consider how the function would access a managed database.

# 🗁 Knowledge Check

1. What does serverless computing mean?
2. Does serverless computing eliminate physical servers?
3. What is Function as a Service?
4. How does a serverless function get invoked?
5. What is the purpose of an API gateway?
6. Why should serverless functions generally be stateless?
7. What is a cold start?
8. How does serverless billing commonly differ from VM billing?
9. What is the difference between FaaS and BaaS?
10. Which responsibilities remain with developers when using serverless platforms?

# 🗁 Summary

Serverless computing is a cloud execution model that abstracts infrastructure management and allows developers to focus on application functionality.

Its major capabilities include managed execution environments, automatic scaling, event-driven processing, and usage-based billing.

Common serverless building blocks include functions, API gateways, event sources, managed databases, object storage, and identity services.

Serverless is particularly effective for APIs, automation, event processing, integrations, and variable workloads. However, successful implementations require careful attention to execution limits, cold starts, distributed observability, concurrency, security, and cost management.

Understanding these fundamentals provides the foundation for learning serverless characteristics, functions, event processing, API gateways, and serverless application architecture.
