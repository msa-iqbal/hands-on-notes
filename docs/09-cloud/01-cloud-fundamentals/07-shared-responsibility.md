# Shared Responsibility

The Shared Responsibility Model defines how security and operational responsibilities are divided between a cloud service provider and its customers.

In cloud computing, the provider manages certain infrastructure components, while customers remain responsible for securing and managing the resources they use.

The exact division of responsibility depends on:

* The cloud service model.
* The services being consumed.
* The provider's architecture.
* Customer configurations.
* Applicable security and compliance requirements.

Understanding shared responsibility is essential for building secure cloud environments and avoiding configuration mistakes.

# 🗁 What Is the Shared Responsibility Model?

### 🖆 Definition

The Shared Responsibility Model is a security framework that separates responsibilities between the cloud service provider and the cloud customer.

The provider is generally responsible for security *of* the cloud, while the customer is responsible for security *in* the cloud.

**Security of the Cloud**

The cloud provider protects the infrastructure that operates cloud services.

Examples include:

* Physical data centers.
* Physical servers.
* Storage hardware.
* Networking infrastructure.
* Virtualization infrastructure.
* Physical access controls.

**Security in the Cloud**

The customer protects the resources, applications, configurations, identities, and data they deploy or store in the cloud.

Examples include:

* User permissions.
* Application security.
* Data classification.
* Network configurations.
* Operating system security where applicable.
* Encryption configuration.
* Access management.

### 🖆 Shared Responsibility Architecture

```mermaid
flowchart TB
    CLOUD["Cloud Computing Environment"]

    CLOUD --> PROVIDER["Cloud Service Provider"]
    CLOUD --> CUSTOMER["Cloud Customer"]

    subgraph PROVIDER["Provider Responsibilities"]
        P1["Physical Data Centers"]
        P2["Physical Hardware"]
        P3["Physical Networking"]
        P4["Infrastructure Security"]
        P5["Virtualization Infrastructure"]
    end

    subgraph CUSTOMER["Customer Responsibilities"]
        C1["Identity and Access Management"]
        C2["Data Protection"]
        C3["Application Security"]
        C4["Resource Configuration"]
        C5["Customer-Specific Network Security"]
    end
```

The responsibility boundary changes depending on the cloud service being used.

# 🗁 Provider Responsibilities

### 🖆 Physical Infrastructure Security

Cloud providers are responsible for protecting the physical infrastructure that supports their services.

This includes:

* Data center facilities.
* Physical server hardware.
* Storage devices.
* Networking equipment.
* Power infrastructure.
* Cooling systems.
* Physical access restrictions.

Customers generally do not manage these physical components directly.

### 🖆 Infrastructure Maintenance

Providers maintain the infrastructure required to operate their cloud platforms.

Typical responsibilities include:

* Hardware replacement.
* Infrastructure maintenance.
* Physical network operations.
* Data center availability.
* Infrastructure-level monitoring.
* Platform maintenance.

### 🖆 Virtualization Infrastructure

For services that use provider-managed virtualization, the provider maintains the underlying virtualization infrastructure.

This includes the hypervisor layer and the isolation mechanisms used to separate customer workloads.

### 🖆 Provider Platform Security

Providers implement security controls to protect their cloud platforms.

These may include:

* Infrastructure access controls.
* Security monitoring.
* Vulnerability management.
* Physical security controls.
* Network protection.
* Infrastructure incident response.

# 🗁 Customer Responsibilities

### 🖆 Identity and Access Management

Customers are responsible for controlling who can access their cloud resources.

Important activities include:

* Creating user accounts.
* Assigning permissions.
* Managing roles.
* Enforcing multi-factor authentication.
* Reviewing privileged access.
* Removing unnecessary permissions.
* Managing application identities.

### 🖆 Data Protection

Customers must protect the data they store and process in cloud environments.

Important responsibilities include:

* Data classification.
* Access restrictions.
* Encryption configuration.
* Backup policies.
* Data retention.
* Data deletion.
* Data recovery.

### 🖆 Application Security

Customers are responsible for securing applications they develop or deploy.

This includes:

* Secure coding.
* Dependency management.
* Authentication.
* Authorization.
* Input validation.
* Vulnerability remediation.
* Application configuration.
* Security testing.

### 🖆 Network Configuration

Customers must correctly configure the network resources they control.

Examples include:

* Virtual networks.
* Subnets.
* Routing tables.
* Firewall rules.
* Security groups.
* Network access control lists.
* Private endpoints.
* Network segmentation.

Incorrect network configurations can expose internal services to unauthorized access.

### 🖆 Configuration Management

Customers are responsible for configuring cloud resources according to their security requirements.

Examples include:

* Storage access policies.
* Database permissions.
* Virtual machine settings.
* Logging configurations.
* Encryption settings.
* Public network access.
* Resource policies.

# 🗁 Shared Responsibility Across Cloud Service Models

The provider's responsibility increases as the customer moves from infrastructure services toward fully managed application services.

The customer's responsibility generally decreases for underlying infrastructure management, but the customer still retains responsibility for important areas such as data, identities, and appropriate usage.

### 🖆 Infrastructure as a Service

In Infrastructure as a Service (IaaS), the provider manages the physical infrastructure and virtualization platform.

The customer manages the operating system, applications, data, and many network and security configurations.

Examples:

* Amazon EC2.
* Azure Virtual Machines.
* Google Compute Engine.

Typical responsibilities:

**Provider**

* Physical data centers.
* Physical servers.
* Physical networking.
* Storage hardware.
* Hypervisor infrastructure.

**Customer**

* Guest operating system.
* Operating system patching.
* Application software.
* Application configuration.
* Data.
* User access.
* Virtual network configuration.

```mermaid
flowchart TB
    subgraph CUSTOMER["Customer Responsibilities"]
        A["Application"]
        B["Data"]
        C["Runtime and Middleware"]
        D["Guest Operating System"]
        E["Virtual Network Configuration"]
    end

    subgraph PROVIDER["Provider Responsibilities"]
        F["Virtualization"]
        G["Physical Servers"]
        H["Physical Storage"]
        I["Physical Networking"]
        J["Data Center Facilities"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
```

### 🖆 Platform as a Service

In Platform as a Service (PaaS), the provider manages the underlying infrastructure and much of the application platform.

The customer focuses on application code, data, application configuration, and access policies.

Examples:

* Azure App Service.
* Google App Engine.
* AWS Elastic Beanstalk.

Typical responsibilities:

**Provider**

* Physical infrastructure.
* Virtualization.
* Operating system platform.
* Managed runtime environment.
* Platform maintenance.

**Customer**

* Application code.
* Application configuration.
* Data.
* User permissions.
* Application-level security.

```mermaid
flowchart TB
    subgraph CUSTOMER["Customer Responsibilities"]
        A["Application Code"]
        B["Data"]
        C["Application Configuration"]
    end

    subgraph PROVIDER["Provider Responsibilities"]
        D["Runtime and Middleware"]
        E["Operating System"]
        F["Virtualization"]
        G["Physical Infrastructure"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

### 🖆 Software as a Service

In Software as a Service (SaaS), the provider manages the complete application platform and underlying infrastructure.

Customers primarily manage their users, access permissions, data usage, and application-specific configurations.

Examples:

* Microsoft 365.
* Google Workspace.
* Salesforce.

Typical responsibilities:

**Provider**

* Physical infrastructure.
* Networking infrastructure.
* Operating systems.
* Application platform.
* Application maintenance.
* Service availability.

**Customer**

* User account management.
* Access permissions.
* Data governance.
* Security settings available to customers.
* Secure usage practices.
* Configuration of available application features.

```mermaid
flowchart TB
    subgraph CUSTOMER["Customer Responsibilities"]
        A["User Accounts"]
        B["Access Permissions"]
        C["Data Governance"]
        D["Application Configuration"]
    end

    subgraph PROVIDER["Provider Responsibilities"]
        E["Application Software"]
        F["Operating System"]
        G["Virtualization"]
        H["Physical Infrastructure"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

### 🖆 Service Model Responsibility Comparison

| Responsibility | IaaS | PaaS | SaaS |
|---|---|---|---|
| Physical Data Center | Provider | Provider | Provider |
| Physical Hardware | Provider | Provider | Provider |
| Physical Networking | Provider | Provider | Provider |
| Virtualization | Provider | Provider | Provider |
| Operating System | Customer | Provider | Provider |
| Runtime and Middleware | Customer | Provider | Provider |
| Application Code | Customer | Customer | Provider |
| Application Configuration | Customer | Customer | Shared |
| Data Governance | Customer | Customer | Shared |
| User Access Management | Customer | Customer | Customer |

This table represents a simplified model. Actual responsibility boundaries depend on the specific service and provider.

# 🗁 Shared Responsibility in AWS

### 🖆 AWS Shared Responsibility Model

Amazon Web Services describes its shared responsibility model using two main categories:

* Security of the Cloud.
* Security in the Cloud.

AWS manages the infrastructure that runs AWS services, while customers manage their configurations, applications, identities, and data according to the services they use.

### 🖆 AWS Provider Responsibilities

AWS is responsible for areas such as:

* Physical data centers.
* Physical servers.
* Physical storage.
* Physical networking.
* Hardware maintenance.
* Infrastructure-level virtualization security.
* Infrastructure operations.

### 🖆 AWS Customer Responsibilities

Customers are responsible for areas such as:

* IAM users, roles, and policies.
* Data classification.
* Encryption configuration.
* Security group rules.
* Operating system patching on EC2 instances.
* Application security.
* S3 bucket permissions.
* Database access configuration.

### 🖆 AWS Responsibility Example

Consider an application running on an Amazon EC2 instance.

AWS manages:

* Physical server hardware.
* Data center facilities.
* Physical networking.
* Underlying virtualization infrastructure.

The customer manages:

* Guest operating system.
* System updates.
* Installed software.
* Application code.
* Instance-level security configuration.
* IAM permissions.
* Data protection.

Documentation: [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

# 🗁 Shared Responsibility in Microsoft Azure

### 🖆 Azure Shared Responsibility Model

Microsoft Azure divides responsibilities between Microsoft and its customers.

The responsibility boundary changes depending on whether the customer uses IaaS, PaaS, or SaaS services.

### 🖆 Azure Provider Responsibilities

Microsoft generally manages:

* Physical data centers.
* Physical infrastructure.
* Physical networking.
* Underlying virtualization.
* Managed platform infrastructure.
* SaaS application infrastructure.

### 🖆 Azure Customer Responsibilities

Customers generally manage:

* Identity and access.
* Data classification.
* Customer-managed encryption settings.
* Application code where applicable.
* Network access policies.
* Virtual machine operating systems in IaaS.
* Customer-specific resource configurations.

### 🖆 Azure Responsibility Example

Consider an Azure Virtual Machine.

Microsoft manages the physical host, data center, and underlying virtualization platform.

The customer manages the guest operating system, installed applications, user permissions, and the virtual network configuration they control.

Documentation: [Azure Shared Responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)

# 🗁 Shared Responsibility in Google Cloud

### 🖆 Google Cloud Shared Responsibility Model

Google Cloud also follows a shared responsibility approach.

Google manages the underlying cloud infrastructure, while customers remain responsible for the security and configuration of their workloads.

The exact division depends on the services being used.

### 🖆 Google Cloud Provider Responsibilities

Google generally manages:

* Physical infrastructure.
* Data center security.
* Physical networking.
* Hardware maintenance.
* Infrastructure virtualization.
* Managed platform infrastructure.

### 🖆 Google Cloud Customer Responsibilities

Customers generally manage:

* IAM policies.
* Data access permissions.
* Application security.
* Workload configuration.
* Customer-managed encryption choices.
* Network security configuration.
* Guest operating systems for self-managed virtual machines.

Documentation: [Google Cloud Shared Responsibility](https://cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate)

# 🗁 Shared Responsibility by Resource

### 🖆 Virtual Machines

For self-managed virtual machines:

**Provider**

* Physical infrastructure.
* Hypervisor.
* Host hardware.
* Data center facilities.

**Customer**

* Guest operating system.
* Operating system updates.
* Installed software.
* Application configuration.
* User accounts.
* Instance firewall settings.

### 🖆 Object Storage

For cloud object storage:

**Provider**

* Physical storage infrastructure.
* Storage platform availability.
* Underlying hardware maintenance.

**Customer**

* Bucket access policies.
* Object permissions.
* Data classification.
* Encryption configuration.
* Data retention.
* Public access configuration.

Example: A customer can accidentally make a storage bucket publicly accessible even though the provider's underlying storage infrastructure is secure.

### 🖆 Managed Databases

For managed database services:

**Provider**

* Physical infrastructure.
* Database service platform.
* Underlying operating system maintenance.
* Managed database engine maintenance, according to service configuration.

**Customer**

* Database users.
* Database permissions.
* Data protection.
* Application queries.
* Database configuration options.
* Backup and retention settings where customer-controlled.

### 🖆 Serverless Functions

For serverless services:

**Provider**

* Physical infrastructure.
* Operating system environment.
* Runtime infrastructure.
* Service platform maintenance.

**Customer**

* Function code.
* Dependencies.
* Function permissions.
* Secrets management.
* Input validation.
* Data access.
* Application-level security.

### 🖆 Responsibility Summary

| Resource | Provider Responsibilities | Customer Responsibilities |
|---|---|---|
| Virtual Machine | Physical host and hypervisor | Guest OS and applications |
| Object Storage | Storage infrastructure | Data permissions and configuration |
| Managed Database | Database platform infrastructure | Users, data, and access configuration |
| Serverless Function | Runtime infrastructure | Code, dependencies, and permissions |
| SaaS Application | Application platform | Users, data governance, and settings |

# 🗁 Security Risks Caused by Misunderstanding Responsibility

### 🖆 Misconfigured Storage

A customer may accidentally expose sensitive files through incorrect storage permissions.

The provider can maintain secure storage infrastructure while customer configuration creates a data exposure risk.

### 🖆 Unpatched Operating Systems

In an IaaS environment, customers are generally responsible for maintaining guest operating systems.

Failure to apply security updates can leave virtual machines vulnerable.

### 🖆 Excessive IAM Permissions

Overly permissive identity policies can allow users or applications to access resources they do not need.

The provider supplies the identity management platform, but customers must configure permissions appropriately.

### 🖆 Exposed Network Services

Incorrect security group or firewall rules may expose internal services to the public internet.

Customers must control the network configurations they manage.

### 🖆 Inadequate Backup Configuration

A managed storage or database service does not automatically guarantee that every required backup and recovery policy has been configured.

Customers must verify backup coverage, retention, restoration procedures, and recovery objectives.

# 🗁 Security and Compliance Responsibilities

### 🖆 Data Classification

Organizations should identify the sensitivity and business importance of their data.

Common categories include:

* Public data.
* Internal data.
* Confidential data.
* Restricted data.

Classification helps determine appropriate storage, access, encryption, and retention policies.

### 🖆 Access Control

Organizations should implement:

* Least privilege.
* Role-based access control.
* Multi-factor authentication.
* Privileged access reviews.
* Strong authentication policies.
* Periodic permission audits.

### 🖆 Encryption

Encryption protects information against unauthorized access.

Important areas include:

* Encryption at rest.
* Encryption in transit.
* Encryption key management.
* Key rotation.
* Secrets protection.

Customers should understand which encryption controls are managed automatically and which require explicit configuration.

### 🖆 Logging and Monitoring

Cloud environments should generate logs that support security monitoring and incident investigation.

Important activities include:

* Identity activity logging.
* Resource configuration monitoring.
* Network monitoring.
* Application logging.
* Security event detection.
* Audit trail retention.

### 🖆 Compliance Validation

Cloud providers may offer compliance certifications and supporting documentation.

However, provider certification does not automatically make a customer's application compliant.

Customers must configure and operate their workloads according to applicable requirements.

# 🗁 Shared Fate

### 🖆 What Is Shared Fate?

Shared Fate is a cloud security approach that emphasizes the provider's active role in helping customers achieve secure outcomes.

It extends beyond simply dividing responsibilities.

A cloud provider may offer:

* Secure default configurations.
* Security recommendations.
* Architecture guidance.
* Security monitoring tools.
* Managed security services.
* Configuration assessment.
* Security documentation.
* Incident response support.

Customers still remain responsible for their workloads and configurations.

Shared Fate encourages providers and customers to work together to improve security outcomes.

# 🗁 Responsibility Assignment Workflow

### 🖆 Identifying Responsibility Boundaries

Organizations should identify responsibilities before deploying cloud workloads.

```mermaid
flowchart TD
    START["Select Cloud Service"]
    MODEL["Identify Service Model"]
    PROVIDER["Identify Provider Responsibilities"]
    CUSTOMER["Identify Customer Responsibilities"]
    CONTROLS["Define Security Controls"]
    MONITOR["Monitor and Review"]
    IMPROVE["Improve Security Configuration"]

    START --> MODEL
    MODEL --> PROVIDER
    MODEL --> CUSTOMER
    PROVIDER --> CONTROLS
    CUSTOMER --> CONTROLS
    CONTROLS --> MONITOR
    MONITOR --> IMPROVE
    IMPROVE --> MONITOR
```

### 🖆 Responsibility Documentation

For each workload, document:

* Cloud service provider.
* Cloud service model.
* Managed infrastructure components.
* Customer-managed components.
* Identity and access responsibilities.
* Data protection requirements.
* Network security responsibilities.
* Backup and recovery ownership.
* Monitoring responsibilities.
* Incident response procedures.

A responsibility matrix can help clarify ownership between cloud providers, internal teams, and external service providers.

# 🗁 Common Misconceptions

### 🖆 The Cloud Provider Is Responsible for All Security

Cloud providers secure their infrastructure, but customers remain responsible for many workload-level security controls.

### 🖆 Using SaaS Removes Every Customer Responsibility

SaaS providers manage the application platform, but customers still need to manage users, permissions, data governance, and application-specific settings.

### 🖆 Provider Compliance Certification Guarantees Customer Compliance

Provider certifications demonstrate that certain controls have been assessed. Customers must still configure and operate their own environments appropriately.

### 🖆 Managed Services Remove the Need for Security Monitoring

Managed services reduce infrastructure management responsibilities but do not eliminate the need for access control, monitoring, data protection, and configuration reviews.

### 🖆 Responsibility Is Identical Across All Services

Responsibility boundaries vary between IaaS, PaaS, SaaS, and individual cloud services.

# 🗁 Practical Exercises

### 🖆 Exercise: Create a Responsibility Matrix

Choose an application deployed on a cloud platform.

Create a matrix containing:

* Physical infrastructure.
* Virtualization.
* Operating system.
* Runtime.
* Application.
* Data.
* Network.
* Identity.
* Monitoring.
* Backup.

Identify whether the provider or customer is responsible for each component.

### 🖆 Exercise: Analyze an EC2 Security Scenario

Assume an application runs on an AWS EC2 instance.

The operating system has not been updated for six months, and the instance has an unnecessarily open inbound security group rule.

Identify:

* Which responsibilities belong to AWS.
* Which responsibilities belong to the customer.
* The security risks.
* The corrective actions.

### 🖆 Exercise: Compare IaaS, PaaS, and SaaS

Select one service from each model.

Compare the provider's and customer's responsibilities.

Explain how the responsibility boundary changes as more infrastructure management is delegated to the provider.

### 🖆 Exercise: Review Cloud Storage Security

Create a hypothetical cloud storage configuration.

Identify the customer-controlled security settings required to protect sensitive files.

Document:

* Access policies.
* Encryption.
* Public access restrictions.
* Logging.
* Retention.
* Backup and recovery.

# 🗁 Key Takeaways

* The Shared Responsibility Model divides cloud security responsibilities between providers and customers.
* Providers are generally responsible for security of the cloud.
* Customers are responsible for security in the cloud.
* Provider responsibilities increase as services move from IaaS toward SaaS.
* Customers retain responsibility for data governance and appropriate access management.
* IaaS customers generally manage guest operating systems and applications.
* PaaS customers primarily manage application code, data, and configurations.
* SaaS customers primarily manage users, permissions, data governance, and available security settings.
* Incorrect customer configurations can create serious security vulnerabilities.
* Provider compliance certifications do not automatically make customer workloads compliant.
* Understanding responsibility boundaries is essential for secure cloud architecture.

# 🗁 Further Learning

* [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
* [Microsoft Azure Shared Responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)
* [Google Cloud Shared Responsibility](https://cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate)
* [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
