# Cloud Compute

Cloud compute provides the processing resources required to run applications, services, workloads, and operating systems in cloud environments.

Instead of purchasing and maintaining physical servers, organizations can provision computing resources from cloud providers and manage them through web consoles, command-line interfaces, APIs, and infrastructure-as-code tools.

Cloud compute includes several service categories:

* Virtual machines.
* Containers.
* Managed container platforms.
* Serverless functions.
* Application hosting platforms.
* Auto-scaling infrastructure.
* Load balancing.
* High-performance computing.

Understanding cloud compute requires knowledge of compute resources, virtualization, capacity planning, scaling, availability, performance, and operational management.

# 🗁 Learning Objectives

By the end of this section, you should be able to:

* Understand cloud compute architecture.
* Explain virtual machines and compute instances.
* Understand machine images and instance types.
* Select appropriate compute resources.
* Perform compute capacity planning.
* Understand compute lifecycle management.
* Compare horizontal and vertical scaling.
* Understand load balancing and health checks.
* Design stateless and stateful compute architectures.
* Build scalable and highly available compute environments.
* Understand compute pricing and optimization.

# 🗁 What Is Cloud Compute?

Cloud compute is the delivery of processing capacity through cloud infrastructure.

A cloud provider manages the underlying physical infrastructure, while customers provision and manage the compute resources exposed by the provider.

Examples include:

* Creating a Linux virtual machine.
* Hosting a web application.
* Running background workers.
* Executing containerized services.
* Processing scheduled workloads.
* Running machine learning workloads.
* Deploying distributed application components.

# 🗁 Cloud Compute Architecture

A typical cloud compute architecture contains physical infrastructure, virtualization or isolation technologies, compute resources, and application workloads.

```mermaid
flowchart TD
    A["Cloud Provider Infrastructure"] --> B["Physical Data Center"]
    B --> C["Compute Hardware"]
    C --> D["Virtualization and Isolation"]
    D --> E["Compute Resources"]
    E --> F["Virtual Machines"]
    E --> G["Containers"]
    E --> H["Serverless Functions"]
    E --> I["Managed Application Platforms"]
    F --> J["Application Workloads"]
    G --> J
    H --> J
    I --> J
```

The cloud provider operates the underlying infrastructure, while responsibility for operating systems, runtime environments, application code, and configuration depends on the selected service model.

# 🗁 Major Cloud Compute Categories

| Category | Description | Typical Use Cases |
|---|---|---|
| Virtual Machines | Virtualized servers with configurable resources | Traditional applications and databases |
| Containers | Isolated application execution environments | Microservices and portable workloads |
| Managed Containers | Provider-managed container execution | Containerized APIs and applications |
| Serverless Functions | Event-driven application execution | Background tasks and event processing |
| Application Platforms | Managed environments for application hosting | Web applications and APIs |
| High-Performance Computing | Compute resources optimized for demanding workloads | Scientific computing and simulations |

# 🗁 Virtual Machines

A virtual machine (VM) is a software-defined computer that runs on physical infrastructure.

A VM typically includes:

* Virtual CPU.
* Memory.
* Virtual disks.
* Network interfaces.
* Operating system.
* Application software.

Cloud providers allow customers to select machine configurations based on workload requirements.

Examples of VM services:

* Amazon EC2.
* Azure Virtual Machines.
* Google Compute Engine.

# 🗁 Containers

Containers package applications and their dependencies into isolated execution environments.

Unlike traditional virtual machines, containers generally share the host operating system kernel.

Common container technologies include:

* Docker.
* containerd.
* Kubernetes.
* Managed container services.

Containers are useful for portable deployments, microservices, application consistency, and efficient resource utilization.

# 🗁 Serverless Compute

Serverless compute allows developers to execute application code without directly managing the underlying server infrastructure.

The cloud provider manages infrastructure provisioning, runtime execution, and supported scaling behavior.

Common characteristics include:

* Managed infrastructure.
* Event-driven execution.
* Automatic or configurable scaling.
* Usage-based billing.
* Reduced server administration.

Serverless does not mean that servers do not exist. It means infrastructure management is abstracted from the application developer.

# 🗁 Compute Service Selection

Selecting a compute service depends on application architecture and operational requirements.

| Requirement | Suitable Compute Category |
|---|---|
| Full operating system control | Virtual Machines |
| Portable application packaging | Containers |
| Managed container execution | Managed Container Platforms |
| Event-driven execution | Serverless Functions |
| Managed web application hosting | Application Platforms |
| Large-scale orchestration | Kubernetes or Managed Container Platforms |
| Specialized hardware acceleration | GPU or Accelerator-Optimized Compute |

A workload should not automatically be deployed to virtual machines simply because traditional infrastructure uses physical servers.

Choose the service that provides the necessary control, flexibility, operational simplicity, and cost efficiency.

# 🗁 Compute Resource Components

A compute instance commonly contains several configurable components.

```mermaid
flowchart TD
    A["Compute Instance"] --> B["CPU"]
    A --> C["Memory"]
    A --> D["Storage"]
    A --> E["Networking"]
    A --> F["Operating System"]
    A --> G["Identity and Access"]
    A --> H["Monitoring"]
```

**CPU**

Handles application instructions and processing tasks.

**Memory**

Stores active application data and runtime state.

**Storage**

Provides persistent or temporary data storage.

**Networking**

Enables communication with users, applications, and other infrastructure.

**Operating System**

Provides the environment in which applications and services execute.

**Identity and Access**

Controls how the compute resource authenticates and accesses other services.

**Monitoring**

Provides visibility into resource utilization, availability, and performance.

# 🗁 Compute Workload Types

Cloud compute supports different workload characteristics.

| Workload | Characteristics | Examples |
|---|---|---|
| Web Applications | Request-response processing | Websites and REST APIs |
| Background Processing | Asynchronous task execution | Email processing and report generation |
| Batch Processing | Large groups of scheduled tasks | Data transformation |
| Stateful Applications | Maintain application state | Traditional application servers |
| Stateless Applications | Process requests without relying on local persistent state | API services |
| High-Performance Workloads | Require significant processing capacity | Scientific simulations |
| Machine Learning | Often uses specialized accelerators | Model training and inference |

Understanding workload behavior helps determine the appropriate compute architecture.

# 🗁 Cloud Compute Lifecycle

Compute resources typically pass through a lifecycle that includes provisioning, configuration, execution, scaling, maintenance, and termination.

```mermaid
flowchart TD
    A["Plan Compute Requirements"] --> B["Provision Resources"]
    B --> C["Configure Instance"]
    C --> D["Deploy Application"]
    D --> E["Run Workload"]
    E --> F["Monitor Performance"]
    F --> G{"Change Required?"}
    G -->|Scale| H["Adjust Capacity"]
    G -->|Maintain| I["Update or Repair"]
    G -->|Terminate| J["Delete Resources"]
    H --> E
    I --> E
```

A proper lifecycle strategy prevents unnecessary resource consumption and supports predictable operations.

# 🗁 Compute Scalability

Scalability is the ability of a system to handle changes in workload demand.

Cloud compute supports two primary scaling approaches:

* Horizontal scaling.
* Vertical scaling.

**Horizontal scaling** increases or decreases the number of compute instances.

**Vertical scaling** increases or decreases the resources assigned to an existing instance.

```mermaid
flowchart TD
    A["Application Workload"] --> B["Scaling Decision"]
    B --> C["Horizontal Scaling"]
    B --> D["Vertical Scaling"]
    C --> E["Add or Remove Instances"]
    D --> F["Increase or Decrease CPU and Memory"]
    E --> G["Distributed Capacity"]
    F --> H["Larger or Smaller Instance"]
```

Horizontal scaling is commonly used for distributed applications, while vertical scaling is useful when an application benefits from a larger individual instance.

# 🗁 Compute Availability

Compute availability describes the ability of an application or workload to remain accessible.

Availability can be improved through:

* Multiple instances.
* Multiple availability zones.
* Load balancing.
* Automatic recovery.
* Health checks.
* Redundant storage.
* Fault-tolerant application design.
* Disaster recovery planning.

Running multiple instances does not automatically guarantee high availability. Application dependencies, data storage, network configuration, and failure domains must also be considered.

# 🗁 Compute Security

Compute security protects virtual machines, containers, application runtimes, and associated infrastructure.

Important practices include:

* Apply least-privilege access.
* Use managed identities or service accounts.
* Avoid exposing administrative ports publicly.
* Apply operating system security updates.
* Use trusted machine images.
* Protect application secrets.
* Encrypt sensitive data.
* Monitor system and application logs.
* Restrict network access.
* Maintain vulnerability management processes.

Compute security must cover the operating system, application, identity, network, storage, and management interfaces.

# 🗁 Compute Monitoring

Monitoring helps operators understand resource utilization and application health.

Common metrics include:

| Metric | Purpose |
|---|---|
| CPU Utilization | Measures processor usage |
| Memory Utilization | Measures memory consumption |
| Disk I/O | Measures storage read and write activity |
| Disk Utilization | Measures storage capacity usage |
| Network Throughput | Measures transmitted and received data |
| Network Latency | Measures communication delay |
| Instance Availability | Indicates compute resource availability |
| Application Response Time | Measures application responsiveness |

Monitoring should combine infrastructure metrics with application-level telemetry.

# 🗁 Compute Cost Considerations

Cloud compute pricing depends on multiple factors.

* Instance type.
* CPU and memory configuration.
* Operating system licensing.
* Runtime duration.
* Storage capacity.
* Network traffic.
* Specialized accelerators.
* Regional pricing.
* Reservation or commitment arrangements.
* Managed service pricing model.

Common cost optimization techniques include:

* Right-sizing instances.
* Using automatic scaling.
* Stopping unused development resources.
* Selecting appropriate compute families.
* Using committed-use or reserved capacity when suitable.
* Applying workload scheduling.
* Monitoring idle resources.
* Using interruptible capacity for fault-tolerant workloads.

The cheapest instance is not always the most cost-effective choice. Evaluate cost alongside performance, reliability, and operational effort.

# 🗁 Cloud Compute Best Practices

* Select compute services based on workload requirements.
* Define CPU and memory requirements before provisioning.
* Use trusted and maintained machine images.
* Separate development, staging, and production workloads.
* Prefer automation over manual provisioning.
* Implement monitoring and alerting.
* Design for horizontal scaling where appropriate.
* Use health checks and load balancing.
* Avoid unnecessary public exposure.
* Apply least-privilege access.
* Use managed identity mechanisms.
* Plan backups and recovery.
* Review compute utilization regularly.
* Remove unused resources.
* Document compute architecture and operational procedures.

# 🗁 Knowledge Check

1. What is cloud compute?
2. What is the difference between physical and virtual computing resources?
3. What are the main components of a virtual machine?
4. How do containers differ from virtual machines?
5. What is serverless compute?
6. What are the main cloud compute service categories?
7. What is the difference between horizontal and vertical scaling?
8. What is a compute workload?
9. Why is workload analysis important when selecting compute resources?
10. What is the purpose of a machine image?
11. Why are health checks important?
12. How can load balancing improve compute availability?
13. What is the difference between stateless and stateful compute?
14. Which metrics are useful for monitoring compute resources?
15. What factors affect cloud compute pricing?
16. How does right-sizing improve cost efficiency?
17. Why should compute workloads use least-privilege access?
18. What is the purpose of automatic scaling?
19. Why is monitoring application performance as important as monitoring infrastructure?
20. What factors should be considered when designing a highly available compute environment?

# 🗁 Official Documentation

* [Amazon EC2](https://docs.aws.amazon.com/ec2/)
* [Azure Virtual Machines](https://learn.microsoft.com/azure/virtual-machines/)
* [Google Compute Engine](https://cloud.google.com/compute/docs)
* [Docker Documentation](https://docs.docker.com/)
* [Kubernetes Documentation](https://kubernetes.io/docs/)
* [AWS Lambda](https://docs.aws.amazon.com/lambda/)
* [Azure Functions](https://learn.microsoft.com/azure/azure-functions/)
* [Google Cloud Run](https://cloud.google.com/run/docs)
* [AWS Compute Optimizer](https://docs.aws.amazon.com/compute-optimizer/)
* [Azure Advisor](https://learn.microsoft.com/azure/advisor/)
* [Google Cloud Recommender](https://cloud.google.com/recommender/docs)
