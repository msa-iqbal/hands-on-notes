# Cloud Service Models

Cloud service models describe the level of computing resources and services delivered by a cloud provider and the responsibilities retained by the customer.

The three fundamental cloud service models are:

* **Infrastructure as a Service (IaaS):** Provides virtualized computing infrastructure.
* **Platform as a Service (PaaS):** Provides a managed platform for developing, running, and deploying applications.
* **Software as a Service (SaaS):** Provides ready-to-use software applications over a network.

These models differ in how much infrastructure the provider manages and how much control the customer retains.

Understanding these differences is essential when selecting cloud services, designing application architectures, estimating operational responsibilities, and planning infrastructure management.

# 🗁 Understanding the Service Model Layers

A traditional application environment contains several technology layers:

1. Physical infrastructure.
2. Virtualization.
3. Operating system.
4. Middleware and runtime.
5. Application code.
6. Application data.

The service model determines which layers are managed by the provider and which remain the customer's responsibility.

```mermaid
flowchart TB
    subgraph IaaS["Infrastructure as a Service"]
        I1["Application"]
        I2["Data"]
        I3["Runtime"]
        I4["Middleware"]
        I5["Operating System"]
        I6["Virtualization"]
        I7["Servers, Storage and Networking"]
    end

    subgraph PaaS["Platform as a Service"]
        P1["Application"]
        P2["Data"]
        P3["Runtime"]
        P4["Middleware"]
        P5["Operating System"]
        P6["Virtualization and Infrastructure"]
    end

    subgraph SaaS["Software as a Service"]
        S1["Application"]
        S2["Data"]
        S3["Runtime"]
        S4["Middleware"]
        S5["Operating System"]
        S6["Virtualization and Infrastructure"]
    end
```

The diagram illustrates responsibility boundaries conceptually. Actual responsibilities vary by provider, product, configuration, and service agreement.

# 🗁 Infrastructure as a Service (IaaS)

Infrastructure as a Service provides virtualized computing resources over a network.

The cloud provider manages the underlying physical infrastructure, while the customer provisions and manages virtualized resources and the software running on them.

IaaS typically provides:

* Virtual machines.
* Virtual CPUs and memory.
* Virtual disks and storage volumes.
* Virtual networks.
* Network interfaces.
* Firewalls and security controls.
* Load balancing services.
* Public and private IP addressing.

# 🗁 How IaaS Works

A customer selects infrastructure specifications and provisions the required resources through a cloud console, API, CLI, or infrastructure-as-code tool.

For example, a developer may create a virtual machine with:

* 2 virtual CPUs.
* 4 GB RAM.
* 50 GB storage.
* A Linux operating system image.
* A network interface.
* A security policy.

The provider allocates the underlying physical resources and exposes the virtual machine to the customer.

```mermaid
flowchart TD
    USER["Customer"] --> PORTAL["Cloud Console, CLI or API"]
    PORTAL --> VM["Virtual Machine Provisioning"]

    subgraph PROVIDER["Provider Managed Infrastructure"]
        HW["Physical Servers"]
        NET["Physical Networking"]
        ST["Physical Storage"]
        HV["Hypervisor"]
    end

    HW --> HV
    NET --> HV
    ST --> HV
    HV --> VM

    VM --> OS["Customer Managed Operating System"]
    OS --> APP["Customer Application"]
    APP --> DATA["Customer Data"]
```

# 🗁 IaaS Responsibility Model

In a typical IaaS environment, responsibilities are divided as follows:

| Component | Provider | Customer |
|---|---|---|
| Physical data center | Managed | Not managed |
| Physical servers | Managed | Not managed |
| Physical networking | Managed | Not managed |
| Physical storage hardware | Managed | Not managed |
| Virtualization layer | Managed | Not managed |
| Virtual machines | Infrastructure provided | Configuration and administration |
| Operating system | Infrastructure support | Installation, configuration, and patching |
| Middleware | Infrastructure support | Installation and maintenance |
| Runtime | Infrastructure support | Configuration and maintenance |
| Application | Infrastructure support | Development and maintenance |
| Application data | Infrastructure support | Data management and protection |
| Identity and access | Platform capabilities | User access and permissions configuration |

The exact division depends on the IaaS product and any additional managed services being used.

# 🗁 IaaS Advantages

* High control over virtual machine configuration.
* Flexibility to choose operating systems.
* Support for custom software stacks.
* Ability to configure virtual networks.
* Dynamic infrastructure provisioning.
* Suitable for migrating existing applications.
* No direct responsibility for maintaining physical servers.

# 🗁 IaaS Disadvantages

* Requires operating system administration.
* Requires security patching and maintenance.
* Customers must manage application availability.
* Infrastructure configuration can become complex.
* Poor resource sizing can increase costs.
* Customers remain responsible for many operational tasks.

# 🗁 IaaS Use Cases

IaaS is appropriate for workloads requiring infrastructure-level control.

Examples include:

* Hosting web applications.
* Running custom backend services.
* Hosting databases on virtual machines.
* Migrating legacy applications.
* Building development and testing environments.
* Running custom networking appliances.
* Creating disaster recovery infrastructure.

# 🗁 IaaS Examples

| Provider | Service | Description |
|---|---|---|
| AWS | Amazon EC2 | Resizable virtual compute instances |
| Azure | Azure Virtual Machines | Virtual machines in Azure |
| GCP | Compute Engine | Virtual machine instances |
| Oracle Cloud | Compute | Cloud compute instances |
| DigitalOcean | Droplets | Virtual private servers |

# 🗁 Platform as a Service (PaaS)

Platform as a Service provides a managed environment for developing, deploying, and running applications.

The provider manages the underlying infrastructure and much of the application platform, allowing developers to focus primarily on application code and data.

PaaS commonly includes:

* Application runtime environments.
* Managed operating systems.
* Web application hosting.
* Application deployment tools.
* Middleware.
* Runtime configuration.
* Automatic scaling capabilities.
* Application monitoring integrations.

Depending on the service, PaaS may also provide build pipelines, deployment slots, managed databases, and integrated development tools.

# 🗁 How PaaS Works

A developer creates an application and deploys it to a managed application platform.

The provider handles the underlying infrastructure and supported runtime environment.

For example, a developer can deploy a Node.js application without manually creating a virtual machine, installing the operating system, configuring a web server, or maintaining the host infrastructure.

```mermaid
flowchart TD
    DEV["Developer"] --> CODE["Application Code"]
    CODE --> DEPLOY["Application Deployment"]

    DEPLOY --> PLATFORM["Managed PaaS Platform"]

    subgraph PROVIDER["Provider Managed Environment"]
        INFRA["Physical Infrastructure"]
        VIRT["Virtualization"]
        OS["Operating System"]
        RUNTIME["Runtime and Middleware"]
        SCALE["Platform Scaling and Availability"]
    end

    INFRA --> VIRT
    VIRT --> OS
    OS --> RUNTIME
    RUNTIME --> PLATFORM
    SCALE --> PLATFORM

    PLATFORM --> APP["Running Application"]
    APP --> DATA["Application Data"]
```

# 🗁 PaaS Responsibility Model

In a typical PaaS environment:

| Component | Provider | Customer |
|---|---|---|
| Physical data center | Managed | Not managed |
| Physical servers | Managed | Not managed |
| Physical networking | Managed | Not managed |
| Virtualization | Managed | Not managed |
| Operating system | Managed | Limited configuration |
| Middleware | Managed | Service-dependent configuration |
| Runtime | Managed | Application-level configuration |
| Application | Platform provided | Development and maintenance |
| Application data | Platform capabilities | Data management and protection |
| User access | Platform capabilities | Application and service access configuration |

The provider's management scope is generally greater than in IaaS.

# 🗁 PaaS Advantages

* Developers focus on application development.
* Reduced infrastructure administration.
* Faster application deployment.
* Managed runtime environments.
* Integrated scaling capabilities.
* Simplified application operations.
* Less need to maintain operating systems and middleware.

# 🗁 PaaS Disadvantages

* Less infrastructure-level control.
* Runtime and framework restrictions may apply.
* Provider-specific platform features can introduce dependency.
* Custom operating system configuration may be unavailable.
* Platform quotas and scaling limits must be considered.
* Troubleshooting can be constrained by platform abstraction.

# 🗁 PaaS Use Cases

PaaS is suitable when developers want to deploy applications without managing the underlying infrastructure.

Examples include:

* Web application hosting.
* REST API deployment.
* Backend application development.
* Development and testing platforms.
* Microservice hosting.
* Rapid application prototyping.
* Managed application environments.

# 🗁 PaaS Examples

| Provider | Service | Description |
|---|---|---|
| AWS | Elastic Beanstalk | Managed application deployment platform |
| Azure | Azure App Service | Managed web application hosting |
| GCP | App Engine | Managed application platform |
| Heroku | Heroku Platform | Managed application deployment platform |
| Red Hat | OpenShift | Container application platform with managed offerings |

Some services combine characteristics of multiple service models. Their classification depends on the specific capabilities and management boundaries being used.

# 🗁 Software as a Service (SaaS)

Software as a Service provides complete software applications that customers access over a network.

The cloud provider operates the application and its underlying infrastructure. Customers generally configure the application, manage users, and control their own data and usage.

SaaS applications are commonly accessed through:

* Web browsers.
* Desktop clients.
* Mobile applications.
* APIs.
* Integrated productivity tools.

Customers generally do not manage the operating system, runtime, middleware, or physical infrastructure.

# 🗁 How SaaS Works

The provider develops, hosts, maintains, and operates the application.

Customers access the application through an interface and use its available features.

For example, an organization can use a cloud-based email platform without installing and maintaining its own email server infrastructure.

```mermaid
flowchart TD
    USER["Customer or Organization"] --> CLIENT["Browser or Application"]
    CLIENT --> AUTH["Authentication"]
    AUTH --> SAAS["SaaS Application"]

    subgraph PROVIDER["Provider Managed Environment"]
        APP["Application Software"]
        DATA["Application Data Services"]
        RUNTIME["Runtime and Middleware"]
        OS["Operating System"]
        INFRA["Compute, Storage and Networking"]
    end

    SAAS --> APP
    APP --> DATA
    APP --> RUNTIME
    RUNTIME --> OS
    OS --> INFRA
```

# 🗁 SaaS Responsibility Model

In a typical SaaS environment:

| Component | Provider | Customer |
|---|---|---|
| Physical data center | Managed | Not managed |
| Physical servers | Managed | Not managed |
| Networking infrastructure | Managed | Not managed |
| Virtualization | Managed | Not managed |
| Operating system | Managed | Not managed |
| Middleware | Managed | Not managed |
| Runtime | Managed | Not managed |
| Application software | Managed | Configuration and usage |
| User accounts | Platform capabilities | User and access administration |
| Customer data | Application data services | Data ownership and governance responsibilities |
| Application security settings | Platform capabilities | Customer-specific configuration |

The provider manages most of the technology stack, but customers still have important responsibilities involving account security, permissions, data governance, and appropriate application configuration.

# 🗁 SaaS Advantages

* Ready-to-use applications.
* Minimal infrastructure management.
* Access through supported devices.
* Provider-managed updates.
* Centralized application administration.
* Subscription-based pricing options.
* Simplified collaboration between users.

# 🗁 SaaS Disadvantages

* Limited control over application internals.
* Dependence on provider availability.
* Data portability may require additional planning.
* Customization is limited to supported features.
* Subscription costs can grow with user count.
* Integration may depend on provider APIs.

# 🗁 SaaS Use Cases

SaaS is appropriate when organizations need complete applications without managing the underlying software infrastructure.

Examples include:

* Email and collaboration.
* Customer relationship management.
* Enterprise resource planning.
* Project management.
* Document management.
* Video conferencing.
* Online accounting.
* Customer support platforms.

# 🗁 SaaS Examples

| Provider | Service | Description |
|---|---|---|
| Microsoft | Microsoft 365 | Productivity and collaboration software |
| Google | Google Workspace | Cloud-based productivity applications |
| Salesforce | Salesforce CRM | Customer relationship management |
| Atlassian | Jira Cloud | Project and issue management |
| Dropbox | Dropbox | Cloud-based file storage and collaboration |
| Zoom | Zoom Workplace | Communication and collaboration platform |

# 🗁 Comparison of IaaS, PaaS, and SaaS

| Characteristic | IaaS | PaaS | SaaS |
|---|---|---|---|
| Full form | Infrastructure as a Service | Platform as a Service | Software as a Service |
| Primary offering | Virtualized infrastructure | Application development and hosting platform | Complete software application |
| Infrastructure management | Provider | Provider | Provider |
| Operating system management | Customer | Provider | Provider |
| Runtime management | Customer | Provider | Provider |
| Application management | Customer | Customer | Provider |
| Infrastructure control | High | Limited | Very limited |
| Development responsibility | Customer | Customer | Usually provider |
| Infrastructure administration | Higher | Lower | Minimal |
| Typical users | Infrastructure and system administrators | Developers and application teams | End users and organizations |

# 🗁 Responsibility Comparison

The following diagram provides a simplified view of responsibility distribution.

```mermaid
flowchart TD
    subgraph IaaS
        I1["Customer: Applications, Data, Runtime, Middleware, OS"]
        I2["Provider: Virtualization and Physical Infrastructure"]
    end

    subgraph PaaS
        P1["Customer: Applications and Data"]
        P2["Provider: Runtime, Middleware, OS, Virtualization and Infrastructure"]
    end

    subgraph SaaS
        S1["Customer: Usage, Access Configuration and Data Governance"]
        S2["Provider: Application and Underlying Technology Stack"]
    end

    I1 --> I2
    P1 --> P2
    S1 --> S2
```

This is a conceptual comparison, not a universal security or compliance responsibility matrix. Actual responsibilities depend on each provider's service documentation and configuration.

# 🗁 Understanding the Abstraction Levels

The service models can also be understood through the amount of abstraction they provide.

* IaaS provides infrastructure building blocks.
* PaaS provides an application platform built on infrastructure.
* SaaS provides a complete application built on a managed platform.

As the abstraction level increases, customers generally perform fewer infrastructure management tasks but have less control over the underlying technology.

```mermaid
flowchart BT
    INFRA["Infrastructure"]
    PLATFORM["Application Platform"]
    SOFTWARE["Complete Software"]

    INFRA --> PLATFORM
    PLATFORM --> SOFTWARE

    INFRA --- A["More infrastructure control"]
    PLATFORM --- B["Balanced abstraction"]
    SOFTWARE --- C["More provider management"]
```

# 🗁 Choosing the Appropriate Service Model

The appropriate service model depends on application requirements, development capabilities, infrastructure control, and operational responsibilities.

Choose IaaS when:

* You need operating system control.
* You require custom software installation.
* You need to configure infrastructure-level networking.
* You are migrating applications that expect traditional server environments.
* Your team can manage operating systems and application infrastructure.

Choose PaaS when:

* You want to focus on application development.
* You do not want to manage operating systems.
* You need a managed runtime.
* You want simplified deployment and scaling.
* Your application fits the platform's supported technologies.

Choose SaaS when:

* You need a ready-to-use application.
* You do not want to develop or operate the application.
* Your requirements match an existing software product.
* You prefer provider-managed updates and operations.
* You need application access for multiple users.

# 🗁 Decision-Making Flow

```mermaid
flowchart TD
    START["Identify Application Requirement"] --> READY{"Is a complete application available?"}

    READY -->|Yes| SAAS["Choose SaaS"]
    READY -->|No| CONTROL{"Do you need OS and infrastructure control?"}

    CONTROL -->|Yes| IAAS["Choose IaaS"]
    CONTROL -->|No| PLATFORM{"Can the application use a managed platform?"}

    PLATFORM -->|Yes| PAAS["Choose PaaS"]
    PLATFORM -->|No| IAAS
```

# 🗁 Real-World Application Example

Consider a company that wants to provide an online customer management system.

The company has three possible approaches.

**Approach A: IaaS**

The company provisions virtual machines, installs an operating system, configures a web server, deploys the application, and manages its runtime and infrastructure.

**Approach B: PaaS**

The company develops the application and deploys it to a managed application hosting platform. The provider manages the operating system and supported runtime environment.

**Approach C: SaaS**

The company subscribes to an existing customer management application and configures it for its users.

The business objective may be similar in all three cases, but the development effort, infrastructure control, and operational responsibilities are different.

# 🗁 Combining Service Models

Organizations frequently combine IaaS, PaaS, and SaaS within the same architecture.

For example, an application may use:

* IaaS virtual machines for specialized backend processing.
* PaaS for hosting its main application API.
* SaaS for email, collaboration, and customer support.
* Managed database services for application persistence.

```mermaid
flowchart TD
    USER["Application Users"] --> WEB["Web Application"]

    WEB --> PAAS["PaaS Application Hosting"]
    PAAS --> IAAS["IaaS Compute Service"]
    PAAS --> DB["Managed Database Service"]

    WEB --> SAAS["SaaS Business Services"]
    SAAS --> EMAIL["Email and Collaboration"]
    SAAS --> CRM["Customer Management"]
```

Combining service models allows organizations to select different management boundaries for different components.

# 🗁 Managed Services and Their Relationship to Service Models

Managed services are cloud services in which the provider operates some or most of the underlying technology.

A managed database, for example, may provide database provisioning, automated backups, monitoring, and software maintenance.

Managed services do not always fit neatly into only one traditional category. Their classification depends on what is being delivered and which responsibilities are delegated to the provider.

Examples include:

* Managed relational databases.
* Managed Kubernetes platforms.
* Managed message queues.
* Managed caching services.
* Managed application hosting.
* Managed monitoring platforms.

When evaluating a managed service, identify exactly what the provider manages and what the customer must still configure and operate.

# 🗁 Practical Exercises

**Exercise: Classify Cloud Services**

Classify each service as IaaS, PaaS, or SaaS based on its primary offering.

| Service | Expected Model |
|---|---|
| Amazon EC2 | IaaS |
| Azure App Service | PaaS |
| Google Workspace | SaaS |
| Google Compute Engine | IaaS |
| Salesforce CRM | SaaS |
| Heroku | PaaS |

**Exercise: Select a Service Model**

For each requirement, choose an appropriate service model and explain your decision.

* A developer needs complete control over a Linux server.
* A team wants to deploy a Node.js API without maintaining the operating system.
* A company needs an online email and collaboration platform.
* An organization wants to migrate a legacy application that requires custom server configuration.
* A startup wants to deploy a web application with minimal infrastructure administration.

**Exercise: Analyze Responsibilities**

Create a responsibility matrix for an application deployed using IaaS, PaaS, and SaaS.

Include:

* Infrastructure provisioning.
* Operating system updates.
* Runtime maintenance.
* Application deployment.
* User management.
* Data protection.
* Security configuration.
* Monitoring.

**Exercise: Design a Combined Architecture**

Design an architecture that uses:

* IaaS for a custom background processing service.
* PaaS for a web API.
* A managed database.
* SaaS for business collaboration.

Identify the provider and customer responsibilities for each component.

# 🗁 Key Terminology

| Term | Meaning |
|---|---|
| Cloud Service Model | Describes the level of cloud services provided to customers |
| IaaS | Delivery of virtualized computing infrastructure |
| PaaS | Delivery of a managed application development and hosting platform |
| SaaS | Delivery of complete software applications over a network |
| Abstraction | Hiding underlying implementation details behind a simpler interface |
| Runtime | Environment in which application code executes |
| Middleware | Software that connects applications, services, or system components |
| Managed Service | Service operated or maintained by a provider |
| Provisioning | Creating and configuring cloud resources |
| Responsibility Model | Defines provider and customer operational responsibilities |
| Application Hosting | Providing an environment in which applications execute |
| Vendor Lock-In | Difficulty of moving away from a provider's technology or services |

# 🗁 Summary

Cloud service models define how computing capabilities are delivered and which responsibilities belong to the cloud provider and the customer.

The three fundamental models are:

* **IaaS:** Provides virtualized infrastructure and gives customers substantial control over operating systems, applications, and infrastructure configuration.
* **PaaS:** Provides a managed application platform so developers can focus on application development and deployment.
* **SaaS:** Provides complete software applications operated by the cloud provider.

IaaS offers greater infrastructure control, PaaS reduces platform administration, and SaaS minimizes the need to manage application infrastructure.

Organizations can combine these models to build architectures that balance control, development speed, operational effort, and business requirements.
