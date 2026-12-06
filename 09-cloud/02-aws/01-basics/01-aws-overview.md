# AWS Overview

Amazon Web Services (AWS) is a cloud computing platform that provides on-demand infrastructure, managed services, and development tools through a global network of data centers.

AWS allows individuals, developers, startups, and enterprises to build and operate applications without owning and maintaining all the physical infrastructure required to run them.

AWS services can be accessed through:

* AWS Management Console.
* AWS Command Line Interface (CLI).
* AWS Software Development Kits (SDKs).
* AWS service APIs.
* Infrastructure as Code tools.

AWS supports multiple computing models, including virtual machines, containers, serverless functions, and managed application platforms.

# 🗁 What Is Amazon Web Services?

### 🖆 Definition

AWS is a collection of cloud services that provides computing, storage, databases, networking, security, analytics, application integration, and other capabilities.

Instead of purchasing physical infrastructure, customers can provision resources on demand and pay according to the applicable service pricing model.

For example, a developer can deploy a web application using:

* Amazon EC2 for application servers.
* Amazon S3 for static assets.
* Amazon RDS for relational database storage.
* Amazon VPC for network isolation.
* Elastic Load Balancing for traffic distribution.
* Amazon Route 53 for DNS management.
* AWS IAM for identity and access management.
* Amazon CloudWatch for monitoring.

### 🖆 Traditional Infrastructure vs AWS

In traditional infrastructure, an organization generally purchases, installs, and maintains its own hardware.

With AWS, much of the underlying infrastructure is provided as an on-demand service.

| Area | Traditional Infrastructure | AWS |
|---|---|---|
| Hardware | Purchased by organization | Provided by AWS |
| Provisioning | Often requires physical installation | Usually provisioned through APIs or console |
| Scaling | Requires additional infrastructure | Supports elastic capacity |
| Maintenance | Organization manages physical hardware | AWS manages underlying facilities |
| Payment | Capital and operational expenditure | Service-specific usage and pricing models |
| Availability | Designed and maintained by organization | Supported by regional and service-level capabilities |
| Access | Usually through organizational networks | Through authorized cloud interfaces |

AWS does not eliminate infrastructure management. Customers remain responsible for configuring and operating their workloads according to the services they select.

# 🗁 History and Evolution

### 🖆 AWS Background

Amazon Web Services began offering cloud infrastructure services in the mid-2000s.

Amazon S3 and Amazon EC2 were among its early foundational services.

Over time, AWS expanded into a broad cloud platform supporting:

* Compute.
* Storage.
* Databases.
* Networking.
* Security.
* Analytics.
* Machine learning.
* Internet of Things.
* Application integration.
* Developer tools.

### 🖆 Evolution of Cloud Computing

Cloud computing has evolved from basic infrastructure provisioning to highly managed and automated application platforms.

```mermaid
flowchart TD
    A["Traditional Data Centers"] --> B["Virtualized Infrastructure"]
    B --> C["Infrastructure as a Service"]
    C --> D["Managed Cloud Platforms"]
    D --> E["Containers and Orchestration"]
    E --> F["Serverless and Cloud-Native Systems"]
```

AWS provides services across these different models, allowing organizations to choose the appropriate level of infrastructure control.

# 🗁 Core AWS Characteristics

### 🖆 On-Demand Provisioning

AWS allows customers to provision many resources when needed.

Examples include:

* Creating an EC2 instance.
* Deploying an RDS database.
* Creating an S3 bucket.
* Configuring a VPC.
* Deploying a Lambda function.

Resources can generally be created and managed without purchasing physical hardware.

### 🖆 Elasticity

Elasticity is the ability to increase or decrease resources according to workload demand.

For example, an application may increase its EC2 capacity during a traffic spike and reduce capacity when demand decreases.

Elasticity helps align infrastructure capacity with changing workload requirements.

### 🖆 Scalability

Scalability is the ability of a system to handle increased workload by adding resources or improving existing resources.

Two common approaches are:

**Vertical Scaling**

Increasing the capacity of an existing resource.

For example, changing an EC2 instance to a larger instance type.

**Horizontal Scaling**

Adding more resource instances to distribute workload.

For example, running multiple EC2 instances behind an Application Load Balancer.

```mermaid
flowchart TB
    subgraph VERTICAL["Vertical Scaling"]
        V1["Small EC2 Instance"] --> V2["Larger EC2 Instance"]
    end

    subgraph HORIZONTAL["Horizontal Scaling"]
        H3["Load Balancer"] --> H4["EC2 Instance 1"]
        H3 --> H5["EC2 Instance 2"]
        H3 --> H6["EC2 Instance 3"]
    end
```

### 🖆 Pay-as-You-Go Pricing

Many AWS services use usage-based pricing.

Depending on the service, charges may depend on:

* Compute duration.
* Storage consumption.
* API requests.
* Data transfer.
* Database capacity.
* Provisioned resources.

Some services also offer reserved capacity, savings plans, subscriptions, or other pricing options.

Always evaluate the service-specific pricing model.

### 🖆 Global Reach

AWS operates infrastructure in multiple geographical Regions and provides edge infrastructure for services such as content delivery.

Organizations can deploy applications closer to users and design architectures across multiple geographical locations.

# 🗁 AWS Service Categories

### 🖆 Compute Services

Compute services provide processing capacity for applications and workloads.

Common services include:

| Service | Purpose |
|---|---|
| Amazon EC2 | Virtual machine instances |
| AWS Lambda | Serverless function execution |
| Amazon ECS | Container orchestration |
| Amazon EKS | Managed Kubernetes |
| AWS Fargate | Serverless compute for containers |
| AWS Elastic Beanstalk | Managed application deployment |
| Amazon Lightsail | Simplified virtual private servers |

### 🖆 Storage Services

Storage services provide different ways to store application data.

| Service | Purpose |
|---|---|
| Amazon S3 | Object storage |
| Amazon EBS | Block storage for EC2 |
| Amazon EFS | Managed elastic file storage |
| Amazon FSx | Managed file systems |
| AWS Backup | Centralized backup management |
| S3 Glacier storage classes | Long-term archival storage |

### 🖆 Database Services

AWS provides managed relational, NoSQL, caching, and specialized database services.

| Service | Purpose |
|---|---|
| Amazon RDS | Managed relational databases |
| Amazon Aurora | Relational database compatible with MySQL and PostgreSQL |
| Amazon DynamoDB | Managed NoSQL database |
| Amazon ElastiCache | Managed in-memory caching |
| Amazon DocumentDB | Document database service |
| Amazon Neptune | Graph database service |

### 🖆 Networking Services

Networking services connect AWS resources and provide controlled communication.

| Service | Purpose |
|---|---|
| Amazon VPC | Isolated virtual networking |
| Amazon Route 53 | DNS and domain routing |
| Elastic Load Balancing | Distribute incoming traffic |
| AWS Direct Connect | Dedicated network connectivity |
| AWS Site-to-Site VPN | Encrypted network connectivity |
| Amazon CloudFront | Content delivery network |
| AWS Transit Gateway | Connect multiple networks |

### 🖆 Security and Identity Services

Security services help protect identities, applications, infrastructure, and data.

| Service | Purpose |
|---|---|
| AWS IAM | Identity and access management |
| AWS KMS | Encryption key management |
| AWS Secrets Manager | Secret storage and rotation |
| AWS Certificate Manager | TLS certificate management |
| AWS WAF | Web application firewall |
| AWS Shield | Managed DDoS protection |
| Amazon GuardDuty | Threat detection |
| AWS Security Hub | Centralized security findings |

### 🖆 Monitoring and Management Services

These services help operate, monitor, and manage AWS environments.

| Service | Purpose |
|---|---|
| Amazon CloudWatch | Metrics, logs, alarms, and dashboards |
| AWS CloudTrail | Account activity and API auditing |
| AWS Config | Resource configuration tracking |
| AWS Systems Manager | Operational resource management |
| AWS CloudFormation | Infrastructure as Code |
| AWS Trusted Advisor | Recommendations for AWS environments |

### 🖆 Analytics and Integration Services

AWS provides services for data processing, analytics, messaging, and application integration.

Examples include:

* Amazon Athena.
* AWS Glue.
* Amazon Redshift.
* Amazon Kinesis.
* Amazon SQS.
* Amazon SNS.
* Amazon EventBridge.
* AWS Step Functions.

# 🗁 AWS Global Infrastructure

### 🖆 Regions

An AWS Region is a geographical area containing multiple Availability Zones.

Each Region operates as a separate geographical infrastructure location.

Examples include:

| Region | Region Code |
|---|---|
| US East (N. Virginia) | `us-east-1` |
| US West (Oregon) | `us-west-2` |
| Europe (Ireland) | `eu-west-1` |
| Asia Pacific (Singapore) | `ap-southeast-1` |
| Asia Pacific (Mumbai) | `ap-south-1` |

Region selection should consider:

* User proximity.
* Application latency.
* Data residency.
* Regulatory requirements.
* Service availability.
* Pricing.
* Disaster recovery architecture.

### 🖆 Availability Zones

An Availability Zone is an isolated location within an AWS Region.

A Region typically contains multiple Availability Zones.

Deploying application components across multiple Availability Zones can reduce the impact of an individual location failure.

### 🖆 Edge Locations

AWS edge locations are infrastructure locations used by services such as Amazon CloudFront to deliver content closer to users.

They support lower-latency content delivery through distributed caching.

### 🖆 Global Infrastructure Architecture

```mermaid
flowchart TB
    AWS["AWS Global Infrastructure"]

    AWS --> R1["Region: us-east-1"]
    AWS --> R2["Region: ap-southeast-1"]

    R1 --> AZ1["Availability Zone A"]
    R1 --> AZ2["Availability Zone B"]
    R1 --> AZ3["Availability Zone C"]

    R2 --> AZ4["Availability Zone A"]
    R2 --> AZ5["Availability Zone B"]

    AWS --> EDGE["Edge Locations"]
```

# 🗁 AWS Access Methods

### 🖆 AWS Management Console

The AWS Management Console is a browser-based interface for interacting with AWS services.

It provides graphical access to:

* Compute resources.
* Storage resources.
* Databases.
* Networking.
* IAM.
* Monitoring.
* Billing.

It is useful for learning, administration, troubleshooting, and interactive resource management.

### 🖆 AWS CLI

The AWS Command Line Interface allows users to interact with AWS services through terminal commands.

Example:

```bash
aws sts get-caller-identity
```

This command returns identity information associated with the credentials used by the CLI.

Another example:

```bash
aws ec2 describe-instances
```

This command retrieves information about EC2 instances accessible to the configured identity.

### 🖆 AWS SDKs

AWS SDKs allow applications to communicate with AWS services through programming languages.

Common SDKs include:

* AWS SDK for JavaScript.
* AWS SDK for Python (Boto3).
* AWS SDK for Java.
* AWS SDK for .NET.
* AWS SDK for Go.
* AWS SDK for PHP.

Example using Python and Boto3:

```python
import boto3

sts = boto3.client("sts")

identity = sts.get_caller_identity()

print(identity)
```

This example retrieves the AWS identity associated with the configured SDK credentials.

### 🖆 AWS APIs

AWS services expose APIs that allow authorized clients to perform service operations.

The Console, CLI, and SDKs ultimately interact with AWS service APIs.

```mermaid
flowchart TD
    USER["Developer or Administrator"]

    USER --> CONSOLE["Management Console"]
    USER --> CLI["AWS CLI"]
    USER --> SDK["AWS SDK"]

    CONSOLE --> API["AWS Service APIs"]
    CLI --> API
    SDK --> API

    API --> SERVICES["AWS Resources and Services"]
```

# 🗁 AWS Shared Responsibility Model

AWS and its customers share responsibility for security.

### 🖆 Security of the Cloud

AWS is responsible for protecting the infrastructure that operates AWS services.

This includes responsibilities related to:

* Physical data centers.
* Physical servers.
* Hardware.
* Foundational networking infrastructure.
* Physical access controls.
* Infrastructure facilities.

### 🖆 Security in the Cloud

Customers are responsible for securing their applications, data, identities, and configurations according to the services they use.

Customer responsibilities may include:

* IAM permissions.
* Application security.
* Data encryption configuration.
* Network access rules.
* Operating system patching on customer-managed instances.
* Application updates.
* Backup configuration.

The exact division of responsibilities varies by service. Using managed services changes the customer's operational responsibilities but does not remove responsibility for securing data and access.

# 🗁 AWS Account and Resource Management

### 🖆 AWS Account

An AWS account provides a security and administrative boundary for AWS resources.

It includes:

* A unique account ID.
* Root user.
* IAM configuration.
* Billing relationship.
* Resource ownership.
* Service configurations.

### 🖆 AWS Organizations

AWS Organizations provides centralized management for multiple AWS accounts.

It supports:

* Organizational Units.
* Centralized account administration.
* Consolidated billing.
* Service Control Policies.
* Account-level governance.

A multi-account architecture can separate production, development, testing, security, and shared infrastructure.

### 🖆 Resource Identification

AWS resources can have unique identifiers, names, ARNs, or other service-specific identifiers.

An Amazon Resource Name (ARN) uniquely identifies many AWS resources.

A typical ARN format is:

```text
arn:partition:service:region:account-id:resource
```

Example:

```text
arn:aws:s3:::example-bucket
```

ARN formats vary according to the service and resource type.

# 🗁 AWS Pricing Fundamentals

### 🖆 Usage-Based Pricing

Many AWS services charge according to resource consumption.

Examples include:

* EC2 instance runtime.
* S3 storage usage.
* Data transfer.
* API requests.
* Database capacity.
* Provisioned throughput.

### 🖆 Pricing Models

Depending on the service, pricing options may include:

* On-Demand.
* Reserved Instances.
* Savings Plans.
* Spot Instances.
* Capacity-based pricing.
* Request-based pricing.

Each model has different flexibility, commitment, availability, and cost characteristics.

### 🖆 Cost Management Tools

Useful AWS cost management tools include:

* AWS Cost Explorer.
* AWS Budgets.
* AWS Cost and Usage Reports.
* Cost allocation tags.

These tools help organizations understand spending, allocate costs, and identify optimization opportunities.

# 🗁 Common AWS Use Cases

### 🖆 Website Hosting

AWS can host websites using services such as:

* Amazon S3.
* Amazon CloudFront.
* Amazon Route 53.
* Amazon EC2.
* AWS Elastic Beanstalk.

### 🖆 Web Application Hosting

A web application can use EC2 or container services for application execution, RDS for relational data, and an Application Load Balancer for traffic distribution.

### 🖆 Backup and Disaster Recovery

Amazon S3, AWS Backup, and database backup capabilities can support data protection and recovery strategies.

### 🖆 Serverless Applications

AWS Lambda, API Gateway, DynamoDB, and EventBridge can be combined to build event-driven serverless applications.

### 🖆 Data Analytics

Services such as Amazon S3, AWS Glue, Athena, and Redshift can support data ingestion, transformation, querying, and analytics.

# 🗁 Practical Example: AWS Web Application

Consider a web application deployed on AWS.

The architecture contains:

* Route 53 for DNS.
* CloudFront for content delivery.
* Application Load Balancer for traffic distribution.
* EC2 instances for application execution.
* RDS for relational data.
* VPC for network isolation.
* IAM for access control.
* CloudWatch for monitoring.

```mermaid
flowchart TB
    USER["Users"]
    DNS["Amazon Route 53"]
    CDN["Amazon CloudFront"]
    ALB["Application Load Balancer"]

    subgraph VPC["Amazon VPC"]
        subgraph APP["Private Application Subnets"]
            EC1["EC2 Instance 1"]
            EC2["EC2 Instance 2"]
        end

        subgraph DATA["Private Database Subnets"]
            DB["Amazon RDS"]
        end
    end

    USER --> DNS
    DNS --> CDN
    CDN --> ALB
    ALB --> EC1
    ALB --> EC2
    EC1 --> DB
    EC2 --> DB
```

This design separates traffic management, application processing, and data storage.

It can be extended with multiple Availability Zones, autoscaling, caching, and disaster recovery mechanisms.

# 🗁 Practical Exercises

### 🖆 Explore AWS Service Categories

Open the AWS Management Console and identify services in these categories:

* Compute.
* Storage.
* Database.
* Networking.
* Security.
* Monitoring.

Write down the purpose of at least two services from each category.

### 🖆 Compare AWS Access Methods

Use the Management Console, CLI, and an SDK to retrieve information about your configured AWS identity.

Compare the authentication and interaction mechanisms.

### 🖆 Investigate AWS Global Infrastructure

Explore the available Regions and identify:

* Region codes.
* Availability Zones.
* Service availability.
* Geographic considerations.

### 🖆 Design a Basic AWS Architecture

Create an architecture for a small web application.

Include:

* DNS.
* Load balancing.
* Compute.
* Database.
* Network isolation.
* IAM.
* Monitoring.

Explain the purpose of every service.

### 🖆 Explore AWS Pricing

Use the AWS Pricing Calculator to estimate the cost of a basic application environment.

Include compute, storage, database, and data transfer assumptions.

# 🗁 Key Takeaways

* AWS provides a broad collection of cloud computing services.
* Customers can provision infrastructure without purchasing physical hardware.
* AWS supports compute, storage, databases, networking, security, analytics, and application integration.
* Regions and Availability Zones provide geographical infrastructure and fault isolation.
* The Console, CLI, SDKs, and APIs provide different access methods.
* AWS and customers share security responsibilities.
* AWS accounts provide administrative and security boundaries.
* Resource selection and architecture should reflect workload requirements.
* Pricing varies by service, usage, and purchasing model.

# 🗁 Further Learning

* [AWS Official Website](https://aws.amazon.com/)
* [AWS Documentation](https://docs.aws.amazon.com/)
* [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
* [AWS Architecture Center](https://aws.amazon.com/architecture/)
* [AWS Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)
* [AWS Pricing Calculator](https://calculator.aws/)
* [AWS Cloud Practitioner Learning Plan](https://skillbuilder.aws/)
