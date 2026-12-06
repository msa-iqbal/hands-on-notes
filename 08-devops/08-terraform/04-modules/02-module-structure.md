# Terraform Module Structure

Terraform module structure defines how configuration files, variables, outputs, resources, and supporting documentation are organized within a module.

A well-designed module structure improves readability, maintainability, reusability, testing, and collaboration.

As infrastructure grows, organizing Terraform modules consistently becomes essential for managing complex environments.

# 🗁 Basic Module Structure

A Terraform module is simply a directory containing Terraform configuration files.

A minimal module can look like this:

```text
network/
├── main.tf
├── variables.tf
└── outputs.tf
```

Each file has a specific responsibility:

| File | Responsibility |
|---|---|
| `main.tf` | Defines resources and data sources. |
| `variables.tf` | Declares module input variables. |
| `outputs.tf` | Exposes module output values. |

Terraform automatically loads all `.tf` files in the same directory as one configuration.

The filenames are conventions for organization, not special execution-order instructions.

# 🗁 Recommended Module Structure

A reusable module should have a predictable directory layout.

Example:

```text
terraform-project/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
├── versions.tf
├── terraform.tfvars
├── README.md
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── outputs.tf
    │   ├── versions.tf
    │   └── README.md
    ├── application/
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── outputs.tf
    │   ├── versions.tf
    │   └── README.md
    └── database/
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        ├── versions.tf
        └── README.md
```

This structure separates infrastructure components into independent modules.

# 🗁 Main Configuration File

The `main.tf` file generally contains the primary resource and data source definitions.

Example:

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = var.vpc_name
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnet_cidr
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.vpc_name}-public"
  }
}
```

A module's main configuration should focus on its primary infrastructure responsibility.

For example:

* Network module: VPCs, subnets, route tables.
* Application module: Compute instances and application resources.
* Database module: Database instances and related configuration.
* Security module: Security groups and access policies.

Avoid putting unrelated infrastructure into a single module.

# 🗁 Variables File

The `variables.tf` file declares configurable module inputs.

Example:

```hcl
variable "vpc_name" {
  description = "Name assigned to the VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR range for the VPC"
  type        = string
}

variable "public_subnet_cidr" {
  description = "CIDR range for the public subnet"
  type        = string
}
```

Input variables allow the same module to work with different environments and configurations.

Use:

* Meaningful variable names.
* Explicit type constraints.
* Descriptions.
* Defaults where appropriate.
* Validation for important constraints.
* Sensitive declarations when appropriate.

Example with validation:

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string

  validation {
    condition = contains(
      ["development", "staging", "production"],
      var.environment
    )

    error_message = "Environment must be development, staging, or production."
  }
}
```

# 🗁 Outputs File

The `outputs.tf` file exposes useful information from a module.

Example:

```hcl
output "vpc_id" {
  description = "ID of the created VPC"
  value       = aws_vpc.main.id
}

output "public_subnet_id" {
  description = "ID of the public subnet"
  value       = aws_subnet.public.id
}
```

The parent module can access these values through module references.

```hcl
module.network.vpc_id
```

Outputs define the public interface of a module.

Expose only values that consumers genuinely need.

# 🗁 Terraform Version and Provider Requirements

The `versions.tf` file commonly contains Terraform and provider requirements.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

A reusable child module should declare the provider source and compatible version constraints it requires.

It should generally not configure provider credentials or hardcode provider regions.

Provider configurations are usually supplied by the root module.

# 🗁 Provider Configuration File

The root module can use `providers.tf` to organize provider configurations.

Example:

```hcl
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Project     = var.project_name
      Environment = var.environment
      ManagedBy   = "Terraform"
    }
  }
}
```

For reusable modules, avoid defining provider configurations inside ordinary child modules.

Instead, allow the calling module to pass the appropriate provider configuration.

# 🗁 Locals File

The `locals.tf` file can contain local values used throughout the module.

Example:

```hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }

  resource_name = "${var.project_name}-${var.environment}"
}
```

Use local values when expressions are reused or when calculated configuration values deserve a meaningful name.

Locals should simplify configuration rather than introduce unnecessary abstraction.

# 🗁 Data Sources File

The `data.tf` file is a common organizational convention for data sources.

Example:

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}

data "aws_caller_identity" "current" {}
```

Data sources retrieve information about existing infrastructure or external systems.

They do not generally create managed infrastructure resources.

A module may keep data sources in `data.tf` when doing so improves readability.

Terraform does not require a dedicated `data.tf` file.

# 🗁 Splitting Large Modules into Multiple Files

As a module grows, putting every resource in `main.tf` can become difficult to maintain.

For example:

```text
network/
├── main.tf
├── variables.tf
├── outputs.tf
├── locals.tf
├── data.tf
├── versions.tf
├── vpc.tf
├── subnets.tf
├── routing.tf
├── security-groups.tf
└── README.md
```

Each file groups related configuration.

Example responsibilities:

| File | Content |
|---|---|
| `vpc.tf` | VPC resources. |
| `subnets.tf` | Public and private subnets. |
| `routing.tf` | Route tables and associations. |
| `security-groups.tf` | Network access rules. |
| `data.tf` | Data source declarations. |
| `locals.tf` | Shared calculated values. |

All `.tf` files in the same directory are loaded together.

Splitting files does not create separate Terraform modules. A separate directory is required for that.

# 🗁 Nested Module Structure

A module can contain subdirectories with additional modules.

Example:

```text
infrastructure/
├── main.tf
└── modules/
    └── platform/
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        └── modules/
            ├── network/
            │   ├── main.tf
            │   ├── variables.tf
            │   └── outputs.tf
            └── security/
                ├── main.tf
                ├── variables.tf
                └── outputs.tf
```

The platform module can call its nested modules:

```hcl
module "network" {
  source = "./modules/network"
}

module "security" {
  source = "./modules/security"
}
```

The parent module can expose selected child module outputs:

```hcl
output "vpc_id" {
  value = module.network.vpc_id
}
```

Nested modules are useful for composing larger infrastructure components.

However, excessive nesting can make dependencies and resource addresses harder to understand.

# 🗁 Environment-Specific Root Modules

A common architecture separates environments into independent root configurations.

Example:

```text
terraform-project/
├── modules/
│   ├── network/
│   ├── application/
│   └── database/
├── environments/
│   ├── development/
│   │   ├── main.tf
│   │   ├── providers.tf
│   │   ├── variables.tf
│   │   └── backend.tf
│   ├── staging/
│   │   ├── main.tf
│   │   ├── providers.tf
│   │   ├── variables.tf
│   │   └── backend.tf
│   └── production/
│       ├── main.tf
│       ├── providers.tf
│       ├── variables.tf
│       └── backend.tf
└── README.md
```

Each environment calls the same reusable modules with different configuration values.

Development example:

```hcl
module "application" {
  source = "../../modules/application"

  environment   = "development"
  instance_type = "t3.micro"
}
```

Production example:

```hcl
module "application" {
  source = "../../modules/application"

  environment   = "production"
  instance_type = "t3.large"
}
```

Each environment should use its own state location and appropriate access permissions.

# 🗁 Module Documentation

Every reusable module should include a `README.md` file.

Documentation should describe:

* Module purpose.
* Supported Terraform versions.
* Required providers.
* Input variables.
* Output values.
* Usage examples.
* Dependencies.
* Security considerations.
* Known limitations.

Example:

```markdown
# Network Module

Creates a reusable cloud network.

## Requirements

- Terraform >= 1.5.0
- AWS Provider

## Inputs

| Name | Description | Type |
|---|---|---|
| vpc_name | VPC name | string |
| vpc_cidr | VPC CIDR range | string |

## Outputs

| Name | Description |
|---|---|
| vpc_id | Created VPC ID |
| public_subnet_id | Public subnet ID |

## Usage

Refer to the module usage example in the root configuration.
```

Good documentation makes modules easier to adopt and maintain across teams.

# 🗁 Public and Private Module Organization

Terraform modules can be organized according to their distribution model.

**Private modules**

Used internally within an organization.

Examples:

* Company network module.
* Internal Kubernetes module.
* Standard application deployment module.
* Organization-specific security module.

**Public modules**

Shared with external users through public Git repositories or the Terraform Registry.

Examples:

* Reusable VPC modules.
* Database deployment modules.
* Kubernetes infrastructure modules.
* Cloud monitoring modules.

Public modules should have clear interfaces, documentation, examples, and compatibility requirements.

# 🗁 Module Structure and Naming Conventions

Consistent naming improves readability.

Recommended conventions:

| Element | Convention | Example |
|---|---|---|
| Module directory | Descriptive lowercase | `network/` |
| Main configuration | `main.tf` | `main.tf` |
| Variables | `variables.tf` | `variables.tf` |
| Outputs | `outputs.tf` | `outputs.tf` |
| Version requirements | `versions.tf` | `versions.tf` |
| Local values | `locals.tf` | `locals.tf` |
| Data sources | `data.tf` | `data.tf` |
| Documentation | `README.md` | `README.md` |

Avoid vague names such as:

```text
module1/
common/
misc/
stuff/
```

Prefer names that explain the infrastructure responsibility.

# 🗁 Formatting and Validation

Terraform provides commands for maintaining consistent configuration quality.

**Format configuration:**

```bash
terraform fmt -recursive
```

This formats Terraform configuration files in the current directory and subdirectories.

**Validate configuration:**

```bash
terraform validate
```

This checks whether the configuration is syntactically valid and internally consistent.

Validation generally requires successful initialization of the relevant providers and modules.

**Initialize modules:**

```bash
terraform init
```

**Inspect module dependencies:**

```bash
terraform get
```

**Review infrastructure changes:**

```bash
terraform plan
```

These commands should be part of a module development workflow.

# 🗁 Common Module Structure Mistakes

**Putting unrelated resources into one module**

This creates tightly coupled infrastructure components.

**Creating too many tiny modules**

Excessive abstraction introduces unnecessary module calls and complexity.

**Hardcoding environment-specific values**

This reduces reusability and makes deployments difficult to customize.

**Placing provider credentials inside modules**

This creates security and configuration-management problems.

**Exposing unnecessary outputs**

An oversized module interface becomes difficult to maintain.

**Ignoring documentation**

Other developers cannot easily understand how to use the module.

**Confusing files with modules**

Multiple `.tf` files in one directory are part of the same module. Separate directories define separate module boundaries.

# 🗁 Best Practices

* Keep modules focused on a clear infrastructure responsibility.
* Use predictable filenames and directory structures.
* Separate resources, inputs, and outputs logically.
* Declare provider requirements in reusable modules.
* Keep provider configuration in root modules.
* Use locals for repeated expressions.
* Split large resource configurations into logical files.
* Avoid unnecessary nested module structures.
* Maintain separate root configurations for independent environments.
* Document module inputs, outputs, and usage.
* Run formatting and validation checks.
* Keep module interfaces stable and backward-compatible where possible.

# 🗁 Practical Example

Build a reusable network module with a clean directory structure.

Project:

```text
terraform-structure-lab/
├── main.tf
├── outputs.tf
├── providers.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        ├── locals.tf
        └── versions.tf
```

**modules/network/versions.tf**

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

**modules/network/variables.tf**

```hcl
variable "vpc_name" {
  description = "Name of the VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR range of the VPC"
  type        = string
}
```

**modules/network/locals.tf**

```hcl
locals {
  common_tags = {
    Name      = var.vpc_name
    ManagedBy = "Terraform"
  }
}
```

**modules/network/main.tf**

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = local.common_tags
}
```

**modules/network/outputs.tf**

```hcl
output "vpc_id" {
  description = "ID of the created VPC"
  value       = aws_vpc.main.id
}

output "vpc_cidr" {
  description = "CIDR range of the created VPC"
  value       = aws_vpc.main.cidr_block
}
```

**Root providers.tf**

```hcl
provider "aws" {
  region = "us-east-1"
}
```

**Root main.tf**

```hcl
module "network" {
  source = "./modules/network"

  vpc_name = "production-network"
  vpc_cidr = "10.0.0.0/16"
}
```

**Root outputs.tf**

```hcl
output "vpc_id" {
  value = module.network.vpc_id
}
```

Initialize:

```bash
terraform init
```

Format:

```bash
terraform fmt -recursive
```

Validate:

```bash
terraform validate
```

Review:

```bash
terraform plan
```

This example demonstrates a modular directory structure with separate responsibilities for resources, variables, locals, outputs, and provider requirements.

# 🗁 Summary

Terraform module structure determines how reusable infrastructure configuration is organized.

Key concepts include:

* `main.tf` contains primary resource definitions.
* `variables.tf` declares module inputs.
* `outputs.tf` exposes module outputs.
* `versions.tf` declares Terraform and provider requirements.
* `locals.tf` contains reusable calculated values.
* `data.tf` commonly organizes data sources.
* Separate directories define separate module boundaries.
* Environment-specific root modules can reuse shared modules.
* Documentation and consistent naming improve module maintainability.
* Formatting and validation help maintain configuration quality.

A well-structured module provides a stable foundation for reusable infrastructure. The next topic explores how to design modules that can be reused across projects and environments.
