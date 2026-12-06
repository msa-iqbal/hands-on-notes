# Terraform

Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp. It allows infrastructure to be defined, provisioned, modified, and managed using declarative configuration files.

Instead of manually creating servers, networks, databases, and other infrastructure components, engineers describe the desired infrastructure state in configuration files. Terraform then determines the changes required to make the actual infrastructure match that desired state.

Terraform supports multiple infrastructure providers, including AWS, Azure, Google Cloud, Kubernetes, Docker, and many other platforms.

# 🗁 Why Terraform Matters

Modern applications depend on infrastructure that must be consistent, scalable, and reproducible.

Manually managing infrastructure creates several challenges:

* Inconsistent environments.
* Repetitive provisioning tasks.
* Configuration mistakes.
* Difficult infrastructure auditing.
* Unreliable environment recreation.
* Complex infrastructure changes.
* Poor collaboration between engineering teams.

Terraform addresses these challenges by treating infrastructure configuration as code.

### 🖆 Main Benefits

**Infrastructure automation**

Provision and manage infrastructure through configuration files.

**Reproducibility**

Create consistent infrastructure across development, staging, and production environments.

**Version control**

Track infrastructure changes using Git and other version-control systems.

**Declarative configuration**

Describe the desired infrastructure state instead of manually defining every operational step.

**Multi-cloud support**

Manage resources across different cloud providers and infrastructure platforms.

**Change planning**

Review proposed infrastructure changes before applying them.

**Collaboration**

Share infrastructure definitions and workflows across engineering teams.

# 🗁 Terraform Fundamentals

Terraform uses a declarative approach to infrastructure management.

You describe the resources you want, and Terraform determines how to create or modify them.

### 🖆 Infrastructure as Code

Infrastructure as Code means managing infrastructure through machine-readable configuration files rather than relying entirely on manual operations.

Example infrastructure requirements:

```text
- Create one virtual machine.
- Create a virtual network.
- Create a storage resource.
- Configure network access.
- Associate the virtual machine with the network.
```

Terraform represents these requirements using configuration files.

### 🖆 Declarative vs Imperative Infrastructure

| Approach | Description |
|---|---|
| Declarative | Define the desired final state |
| Imperative | Define the sequence of operations |

Declarative example:

```hcl
resource "example_server" "app" {
  name = "production-server"
  size = "small"
}
```

The configuration describes the desired server.

Terraform determines the required operations based on the configuration and its state information.

### 🖆 Terraform Workflow

The standard Terraform workflow consists of three primary commands:

```text
terraform init
terraform plan
terraform apply
```

* `init` initializes the working directory and downloads required providers and modules.
* `plan` calculates the proposed infrastructure changes.
* `apply` executes the approved changes.

The workflow can also include validation, formatting, testing, state management, and destruction operations.

# 🗁 Terraform Architecture

Terraform consists of several important components that work together to manage infrastructure.

### 🖆 Core Components

**Terraform CLI**

The command-line interface used to initialize, validate, plan, apply, and manage infrastructure.

**Providers**

Plugins that allow Terraform to communicate with infrastructure platforms and services.

**Resources**

Infrastructure objects that Terraform creates and manages.

**Data Sources**

Allow Terraform to retrieve information about existing infrastructure.

**Modules**

Reusable collections of Terraform configuration files.

**State**

Stores Terraform's record of managed infrastructure and its relationship with configuration.

**Backend**

Defines where Terraform stores and accesses its state.

### 🖆 Terraform Architecture Diagram

```mermaid
flowchart TD
    A[Terraform Configuration] --> B[Terraform CLI]
    B --> C[Configuration Evaluation]
    C --> D[Dependency Graph]
    D --> E[Plan Generation]
    E --> F[Terraform Apply]
    F --> G[Provider Plugins]
    G --> H[Cloud or Infrastructure APIs]
    H --> I[Managed Infrastructure]
    B <--> J[Terraform State]
    F --> J
```

# 🗁 Terraform Configuration Language

Terraform uses HashiCorp Configuration Language (HCL) for defining infrastructure.

HCL is designed to be readable and expressive.

### 🖆 Basic Configuration

```hcl
terraform {
  required_version = ">= 1.0.0"
}

resource "local_file" "example" {
  filename = "example.txt"
  content  = "Managed by Terraform"
}
```

### 🖆 HCL Building Blocks

| Component | Purpose |
|---|---|
| Blocks | Define configuration structures |
| Arguments | Assign values to configuration attributes |
| Expressions | Calculate or reference values |
| Variables | Provide configurable input |
| Locals | Define reusable expressions |
| Outputs | Expose useful values |
| Functions | Transform and calculate values |
| Resources | Define managed infrastructure |
| Data Sources | Read existing information |

# 🗁 Terraform Providers

Providers are plugins that connect Terraform to external infrastructure platforms.

Examples include:

* AWS.
* Microsoft Azure.
* Google Cloud.
* Kubernetes.
* Docker.
* Cloudflare.
* GitHub.
* DigitalOcean.

A provider defines the resource types and data sources available for a particular platform.

Example:

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}
```

Provider configurations and credentials depend on the target platform.

# 🗁 Terraform Resources

Resources represent infrastructure objects managed by Terraform.

Examples include:

* Virtual machines.
* Cloud storage buckets.
* Virtual networks.
* Firewalls.
* Databases.
* DNS records.
* Containers.
* Kubernetes resources.

Example:

```hcl
resource "local_file" "configuration" {
  filename = "config.txt"
  content  = "Application configuration"
}
```

The resource block defines a resource type, a local Terraform name, and its configuration.

# 🗁 Terraform State

Terraform state records the infrastructure objects Terraform manages.

It helps Terraform determine the relationship between configuration and real infrastructure.

### 🖆 State File

Terraform commonly stores state in a file named:

```text
terraform.tfstate
```

The state file can contain:

* Resource identifiers.
* Resource attributes.
* Provider information.
* Dependency information.
* Metadata required for resource management.

State files may contain sensitive information, so they must be protected.

### 🖆 Local and Remote State

**Local state**

Stored in the Terraform working directory.

**Remote state**

Stored in a remote backend, such as an object-storage service or a supported remote Terraform platform.

Remote state is commonly used in collaborative and production environments.

# 🗁 Terraform Modules

Modules are reusable collections of Terraform configuration files.

They allow infrastructure patterns to be organized and shared.

Example structure:

```text
modules/
└── network/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

A root configuration can call the module:

```hcl
module "network" {
  source = "./modules/network"
}
```

Modules improve consistency and reduce duplicated infrastructure configuration.

# 🗁 Terraform Project Structure

A Terraform project can be organized into multiple files.

Example:

```text
terraform-project/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
├── locals.tf
├── versions.tf
├── terraform.tfvars
├── modules/
│   └── network/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── README.md
```

Terraform automatically loads relevant `.tf` files in the working directory.

The file structure is an organizational convention rather than a requirement that every project use these exact filenames.

# 🗁 Terraform vs Other Infrastructure Tools

Different infrastructure tools solve related but distinct problems.

### 🖆 Terraform vs Ansible

| Feature | Terraform | Ansible |
|---|---|---|
| Primary purpose | Infrastructure provisioning and lifecycle management | Configuration management and automation |
| Approach | Declarative | Procedural task execution with declarative modules |
| State | Maintains infrastructure state | Generally operates without a persistent resource state model |
| Typical use | Create networks, servers, databases | Configure servers, install software, deploy applications |
| Language | HCL | YAML |
| Execution model | Plans and applies infrastructure changes | Executes playbooks and tasks |

Terraform and Ansible can complement each other.

Terraform can provision infrastructure, while Ansible configures the resulting servers.

### 🖆 Terraform vs CloudFormation

| Feature | Terraform | AWS CloudFormation |
|---|---|---|
| Provider ecosystem | Multi-provider | AWS-focused |
| Configuration | HCL | YAML or JSON |
| State management | Terraform state | AWS-managed stack state |
| Portability | Supports many platforms | Designed for AWS resources |
| Main purpose | Multi-platform IaC | AWS infrastructure management |

### 🖆 Terraform vs Pulumi

| Feature | Terraform | Pulumi |
|---|---|---|
| Configuration | HCL | General-purpose programming languages |
| Language support | HCL | TypeScript, Python, Go, C#, Java, and others |
| State management | Terraform state | Pulumi state |
| Provider ecosystem | Terraform providers | Pulumi providers and integrations |
| Programming model | Declarative configuration | Infrastructure defined through programming languages |

# 🗁 Terraform Curriculum Roadmap

This Terraform curriculum progresses from foundational concepts to infrastructure automation and operational workflows.

### 🖆 Basics

Learn the core concepts required to work with Terraform.

* Terraform fundamentals.
* Installation.
* Providers.
* Resources.
* Data sources.

### 🖆 Configuration

Learn how to organize and express infrastructure configuration.

* Input variables.
* Local values.
* Outputs.
* Expressions.
* Built-in functions.

### 🖆 State Management

Understand how Terraform tracks and manages infrastructure.

* State fundamentals.
* State files.
* Remote state.
* State locking.
* State management operations.

### 🖆 Modules

Learn how to build reusable infrastructure components.

* Module fundamentals.
* Module structure.
* Reusable modules.
* Module versioning.

### 🖆 Terraform Workflow

Learn how to operate Terraform safely.

* Initialization.
* Planning.
* Applying changes.
* Destroying infrastructure.
* Importing existing resources.

# 🗁 Prerequisites

The following knowledge will help you understand Terraform more effectively.

### 🖆 Linux and Command Line

Understand:

* Terminal commands.
* Files and directories.
* Environment variables.
* Process management.
* SSH connectivity.

### 🖆 Networking

Understand:

* IP addressing.
* Subnets.
* DNS.
* Routing.
* Firewalls.
* Ports and protocols.

### 🖆 Cloud Computing

Understand basic cloud concepts:

* Virtual machines.
* Storage.
* Virtual networks.
* Security groups.
* Identity and access management.
* Cloud APIs.

### 🖆 Git and GitHub

Understand:

* Repositories.
* Branches.
* Commits.
* Pull requests.
* Code reviews.
* CI/CD workflows.

### 🖆 YAML and JSON

These formats are frequently encountered in cloud platforms, CI/CD systems, and infrastructure integrations.

# 🗁 Development Environment

You can practice Terraform using local infrastructure providers or cloud platforms.

### 🖆 Local Development

Useful tools include:

* Terraform CLI.
* Visual Studio Code.
* Terraform language extensions.
* Docker.
* Git.

Local providers are useful for learning resource configuration without immediately provisioning cloud infrastructure.

### 🖆 Cloud Development

Common cloud platforms include:

* AWS.
* Microsoft Azure.
* Google Cloud.
* DigitalOcean.

Cloud environments allow you to practice provisioning real infrastructure resources.

### 🖆 Recommended Learning Approach

1. Learn Terraform syntax.
2. Install the Terraform CLI.
3. Configure a local provider.
4. Create your first resource.
5. Run initialization and validation.
6. Generate and inspect a plan.
7. Apply the configuration.
8. Inspect the resulting state.
9. Modify the configuration.
10. Practice safe infrastructure updates and cleanup.

# 🗁 Terraform Best Practices

### 🖆 Use Version Control

Store Terraform configuration files in Git.

### 🖆 Pin Provider Versions

Specify appropriate provider version constraints to improve reproducibility.

### 🖆 Use Variables

Avoid hardcoding environment-specific values throughout configuration files.

### 🖆 Organize Modules

Separate reusable infrastructure components into well-defined modules.

### 🖆 Protect State Files

Restrict access to state files and use secure remote storage when appropriate.

### 🖆 Use Remote State for Teams

Choose a backend that supports the required collaboration and locking behavior.

### 🖆 Review Plans Before Applying

Inspect infrastructure changes before executing them.

### 🖆 Avoid Committing Secrets

Keep credentials out of configuration files, version control, and unprotected state storage.

### 🖆 Use Automated Validation

Run formatting, validation, and appropriate tests through CI/CD pipelines.

### 🖆 Document Infrastructure

Explain module inputs, outputs, dependencies, and deployment requirements.

# 🗁 Practical Projects

### 🖆 Project: Local File Provisioning

1. Install Terraform.
2. Configure the local provider.
3. Create a local file resource.
4. Initialize Terraform.
5. Generate a plan.
6. Apply the configuration.
7. Inspect the generated file.
8. Destroy the resource.

### 🖆 Project: Docker Infrastructure

1. Install Docker.
2. Configure the Docker provider.
3. Create a Docker image resource.
4. Create a Docker container resource.
5. Configure container ports.
6. Apply the infrastructure.
7. Inspect the running container.
8. Destroy the infrastructure.

### 🖆 Project: Cloud Virtual Machine

1. Configure a cloud provider.
2. Define provider credentials securely.
3. Create a virtual network.
4. Define a security group or firewall.
5. Provision a virtual machine.
6. Configure outputs.
7. Review the execution plan.
8. Apply the infrastructure.
9. Verify connectivity.
10. Destroy the resources when finished.

### 🖆 Project: Reusable Network Module

1. Create a network module.
2. Define input variables.
3. Create network resources.
4. Define useful outputs.
5. Call the module from a root configuration.
6. Apply the configuration.
7. Test it in another environment.

# 🗁 Key Takeaways

* Terraform is an Infrastructure as Code tool for provisioning and managing infrastructure.
* It uses declarative HCL configuration.
* Providers connect Terraform to infrastructure platforms.
* Resources represent managed infrastructure objects.
* Data sources retrieve information about existing infrastructure.
* Variables and locals make configuration reusable.
* Outputs expose useful infrastructure information.
* Modules organize reusable infrastructure components.
* State tracks Terraform-managed resources.
* Backends define where Terraform stores state.
* The core workflow includes initialization, planning, and applying.
* Terraform can integrate with Git, CI/CD pipelines, cloud platforms, Docker, and Kubernetes.
* Safe Terraform operations require state protection, plan reviews, version control, and disciplined change management.
