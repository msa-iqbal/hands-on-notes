# Amazon Web Services (AWS)

Amazon Web Services (AWS) is a cloud computing platform provided by Amazon. It offers a broad collection of on-demand infrastructure, platform, database, networking, security, analytics, and application services.

AWS enables organizations and developers to build, deploy, and operate applications without purchasing and maintaining all the underlying physical infrastructure.

AWS follows a pay-as-you-go pricing model for many services, allowing customers to pay according to resource consumption and selected pricing options.

### 🖆 What You Will Learn

This section covers the fundamental concepts and practical usage of AWS, including:

* AWS platform architecture.
* AWS account setup and management.
* Regions and Availability Zones.
* AWS Management Console.
* AWS Command Line Interface (CLI).
* AWS SDKs.
* Compute services.
* Storage services.
* Database services.
* Networking and content delivery.
* Serverless computing.
* Identity and access management.
* Monitoring and logging.
* Troubleshooting.

# 🗁 Introduction to AWS

### 🖆 What Is AWS?

AWS is a collection of cloud services that provides computing resources over the internet.

Instead of purchasing physical servers, organizations can provision virtual machines, databases, storage, networks, and other services through AWS.

For example, a web application hosted on AWS might use:

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Run application servers |
| Amazon S3 | Store static files and backups |
| Amazon RDS | Manage relational databases |
| Amazon VPC | Provide isolated networking |
| Elastic Load Balancing | Distribute incoming traffic |
| Amazon Route 53 | Manage DNS |
| AWS IAM | Manage identities and permissions |
| Amazon CloudWatch | Monitor infrastructure and applications |
| AWS Lambda | Execute serverless functions |

### 🖆 AWS Service Categories

AWS services are commonly organized into functional categories.

| Category | Description | Example Services |
|---|---|---|
| Compute | Run applications and workloads | EC2, Lambda, ECS |
| Storage | Store files, objects, and disks | S3, EBS, EFS |
| Database | Store and manage application data | RDS, DynamoDB |
| Networking | Connect and isolate resources | VPC, Route 53 |
| Security | Protect resources and identities | IAM, KMS, WAF |
| Monitoring | Observe infrastructure and applications | CloudWatch, CloudTrail |
| Analytics | Process and analyze data | Athena, Glue, Redshift |
| Integration | Connect distributed applications | SQS, SNS, EventBridge |
| Management | Manage cloud resources | CloudFormation, Systems Manager |

# 🗁 AWS Global Infrastructure

### 🖆 Regions

An AWS Region is a separate geographical area containing multiple Availability Zones.

Examples include:

* US East (N. Virginia) — `us-east-1`
* US West (Oregon) — `us-west-2`
* Europe (Ireland) — `eu-west-1`
* Asia Pacific (Singapore) — `ap-southeast-1`
* Asia Pacific (Mumbai) — `ap-south-1`

A region is selected according to factors such as:

* User location.
* Application latency.
* Data residency requirements.
* Service availability.
* Regulatory requirements.
* Pricing.
* Disaster recovery requirements.

### 🖆 Availability Zones

An Availability Zone (AZ) consists of one or more discrete data centers within a Region, designed with independent infrastructure and fault isolation.

Deploying resources across multiple Availability Zones can improve application availability.

### 🖆 Edge Locations

AWS edge locations support services such as Amazon CloudFront by caching and delivering content closer to end users.

They help reduce latency for content delivery.

### 🖆 Global Infrastructure Relationship

```mermaid
flowchart TB
    AWS["AWS Global Infrastructure"]

    AWS --> REG1["Region: us-east-1"]
    AWS --> REG2["Region: ap-southeast-1"]

    REG1 --> AZ1["Availability Zone A"]
    REG1 --> AZ2["Availability Zone B"]
    REG1 --> AZ3["Availability Zone C"]

    REG2 --> AZ4["Availability Zone A"]
    REG2 --> AZ5["Availability Zone B"]

    AWS --> EDGE["Edge Locations"]
```

# 🗁 Ways to Access AWS

### 🖆 AWS Management Console

The AWS Management Console is a browser-based interface for managing AWS services.

It provides graphical access to resources such as:

* EC2 instances.
* S3 buckets.
* RDS databases.
* VPC networks.
* IAM users and roles.
* CloudWatch dashboards.

It is useful for learning, administration, and interactive resource management.

### 🖆 AWS Command Line Interface

The AWS CLI allows users to manage AWS resources through terminal commands.

Example:

```bash
aws sts get-caller-identity
```

This command displays information about the identity associated with the configured AWS credentials.

Another example:

```bash
aws s3 ls
```

This lists accessible S3 buckets.

### 🖆 AWS SDKs

AWS Software Development Kits allow applications to interact with AWS services programmatically.

Supported programming languages include:

* JavaScript and TypeScript.
* Python.
* Java.
* .NET.
* Go.
* PHP.
* Ruby.

For example, the AWS SDK for JavaScript can be used to upload files to S3 or invoke other AWS services from an application.

# 🗁 AWS Account and Resource Organization

### 🖆 AWS Account

An AWS account provides a security and administrative boundary for AWS resources.

An account has:

* An account ID.
* Billing information.
* Root user credentials.
* IAM identities and permissions.
* Service configurations.
* Resource ownership.

AWS accounts can be used independently or organized through AWS Organizations.

### 🖆 AWS Organizations

AWS Organizations allows organizations to centrally manage multiple AWS accounts.

It supports:

* Centralized account management.
* Consolidated billing.
* Organizational Units (OUs).
* Service Control Policies (SCPs).
* Account-level governance.

A multi-account structure can separate production, development, testing, security, and shared infrastructure.

### 🖆 AWS Identity and Access Management

AWS Identity and Access Management (IAM) controls access to AWS resources.

It supports:

* Users.
* Groups.
* Roles.
* Policies.
* Permissions.
* Federation.

IAM policies define which actions an identity can perform on which resources, subject to applicable conditions and permission boundaries.

# 🗁 Shared Responsibility Model

AWS uses a shared responsibility model to define security responsibilities between AWS and its customers.

### 🖆 Security of the Cloud

AWS is responsible for protecting the underlying cloud infrastructure.

Examples include:

* Physical data centers.
* Physical servers.
* Networking infrastructure.
* Hardware.
* Foundational infrastructure facilities.

### 🖆 Security in the Cloud

Customers are responsible for securing their workloads and configurations according to the services they use.

Examples include:

* IAM permissions.
* Application security.
* Data protection.
* Network configuration.
* Operating system updates for customer-managed instances.
* Resource access policies.

The division of responsibility varies by service. Managed services generally reduce some infrastructure responsibilities but do not eliminate customer security responsibilities.

# 🗁 AWS Pricing

### 🖆 Pay-as-You-Go

Many AWS services charge according to actual resource consumption.

Examples include:

* Compute time.
* Storage capacity.
* API requests.
* Data transfer.
* Database capacity.

The exact billing model depends on the service and configuration.

### 🖆 AWS Free Tier

AWS offers Free Tier benefits for eligible services and accounts under defined terms.

Free Tier offers and eligibility can change. Always review current service pricing and account-specific Free Tier conditions before creating resources.

### 🖆 Cost Management

AWS provides tools for monitoring and controlling cloud spending.

Examples include:

* AWS Budgets.
* AWS Cost Explorer.
* AWS Cost and Usage Reports.
* Cost allocation tags.
* Billing and invoicing tools.

# 🗁 Common AWS Architecture

### 🖆 Three-Tier Web Application

A common AWS architecture separates an application into three logical tiers:

* Presentation tier.
* Application tier.
* Data tier.

Example:

```mermaid
flowchart TB
    USER["Users"]
    DNS["Amazon Route 53"]
    CDN["Amazon CloudFront"]
    ALB["Application Load Balancer"]

    subgraph VPC["Amazon VPC"]
        subgraph PUBLIC["Public Subnets"]
            ALB
        end

        subgraph PRIVATE_APP["Private Application Subnets"]
            APP1["EC2 Instance"]
            APP2["EC2 Instance"]
        end

        subgraph PRIVATE_DB["Private Database Subnets"]
            DB["Amazon RDS"]
        end
    end

    USER --> DNS
    DNS --> CDN
    CDN --> ALB
    ALB --> APP1
    ALB --> APP2
    APP1 --> DB
    APP2 --> DB
```

This architecture separates application responsibilities and supports independent scaling and security controls.

# 🗁 AWS Learning Path

The AWS curriculum is organized into the following topics.

### 🖆 AWS Fundamentals

* AWS overview.
* Account setup.
* Regions and Availability Zones.
* AWS Management Console.
* AWS CLI.
* AWS SDKs.

### 🖆 AWS Compute

* Amazon EC2.
* Amazon Machine Images.
* Auto Scaling.
* Elastic Load Balancing.
* Amazon Lightsail.

### 🖆 AWS Storage

* Amazon S3.
* Amazon EBS.
* Amazon EFS.
* S3 storage classes.

### 🖆 AWS Database

* Amazon RDS.
* Amazon Aurora.
* Amazon DynamoDB.
* Amazon ElastiCache.
* Database migration.

### 🖆 AWS Networking

* Amazon VPC.
* Subnets.
* Route tables.
* Internet Gateway.
* NAT Gateway.
* Security Groups.
* Network ACLs.
* Amazon Route 53.
* VPC Peering.

### 🖆 AWS Serverless

* AWS Lambda.
* Amazon API Gateway.
* Amazon EventBridge.
* AWS Step Functions.

### 🖆 AWS IAM

* IAM users.
* IAM groups.
* IAM roles.
* IAM policies.
* IAM permissions.

### 🖆 AWS Monitoring

* Amazon CloudWatch.
* AWS CloudTrail.
* Logging.

### 🖆 AWS Troubleshooting

* EC2 troubleshooting.
* S3 troubleshooting.
* Networking troubleshooting.
* IAM troubleshooting.

# 🗁 Prerequisites

Before studying AWS, it is useful to understand:

* Basic networking.
* IP addressing and DNS.
* Linux command-line fundamentals.
* HTTP and HTTPS.
* Virtualization.
* Basic database concepts.
* Programming fundamentals.
* Git and version control.

These subjects make cloud architecture and troubleshooting easier to understand.

# 🗁 Practical Learning Environment

### 🖆 Recommended Tools

* AWS Management Console.
* AWS CLI.
* A code editor such as Visual Studio Code.
* Git.
* A terminal.
* An SSH client.
* A web browser.

### 🖆 Learning Approach

For each AWS service:

1. Understand the service's purpose.
2. Study its architecture and terminology.
3. Identify its security responsibilities.
4. Learn its pricing model.
5. Create a small practical resource.
6. Configure access and networking.
7. Monitor its behavior.
8. Test failure and recovery scenarios.
9. Clean up resources that are no longer needed.

# 🗁 Key Takeaways

* AWS is a broad cloud computing platform offering infrastructure and managed services.
* AWS resources are deployed in geographical Regions and Availability Zones.
* The Management Console, CLI, and SDKs provide different ways to interact with AWS.
* AWS accounts provide administrative and security boundaries.
* IAM manages identities and permissions.
* AWS and customers share cloud security responsibilities.
* AWS pricing depends on service-specific usage and purchasing options.
* Multi-tier architectures help organize application components.
* Practical experience is essential for understanding AWS services.

# 🗁 Further Learning

* [Official AWS Website](https://aws.amazon.com/)
* [AWS Documentation](https://docs.aws.amazon.com/)
* [AWS Architecture Center](https://aws.amazon.com/architecture/)
* [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
* [AWS Training and Certification](https://aws.amazon.com/training/)
* [AWS Pricing](https://aws.amazon.com/pricing/)
