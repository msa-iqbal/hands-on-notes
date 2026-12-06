# Terraform Modules

Terraform modules are reusable collections of Terraform configuration files that manage related infrastructure resources.

Modules help organize infrastructure code, reduce duplication, standardize deployments, and make complex infrastructure easier to maintain.

Instead of defining every resource in a single Terraform configuration, developers can divide infrastructure into smaller, reusable components.

# 🗁 What Is a Terraform Module?

A Terraform module is a directory containing Terraform configuration files.

Every Terraform configuration has at least one module: the **root module**.

A root module can call other modules, which are called **child modules**.

Example:

```text
terraform-project/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    ├── application/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── database/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

The root module coordinates the child modules, while each child module manages a specific infrastructure component.

# 🗁 Root Module

The root module is the working directory containing the Terraform configuration from which Terraform commands are executed.

Example:

```text
infrastructure/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
└── terraform.tf
```

When you execute:

```bash
terraform init
terraform plan
terraform apply
```

Terraform evaluates the configuration in the current working directory as the root module.

The root module can:

* Define infrastructure resources directly.
* Declare input variables.
* Define output values.
* Configure providers.
* Call reusable child modules.
* Coordinate infrastructure components.

# 🗁 Child Modules

A child module is a module called by another module.

Example:

```text
infrastructure/
├── main.tf
└── modules/
    └── network/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

The root module calls the network module:

```hcl
module "network" {
  source = "./modules/network"
}
```

Terraform loads the child module and includes its resources in the overall configuration.

Child modules can themselves call other modules, creating nested module structures.

# 🗁 Why Use Terraform Modules?

Modules provide several architectural and operational advantages.

**Code reusability**

Define infrastructure once and reuse it across projects and environments.

**Maintainability**

Organize large configurations into smaller components.

**Consistency**

Use standardized infrastructure definitions across development, staging, and production.

**Encapsulation**

Expose only the inputs and outputs required by consumers.

**Scalability**

Build complex infrastructure from smaller, independently understandable components.

**Team collaboration**

Different teams can maintain separate infrastructure modules.

**Testing**

Reusable modules can be validated independently from the infrastructure that consumes them.

# 🗁 Creating Your First Module

Create a project structure:

```text
terraform-project/
├── main.tf
└── modules/
    └── storage/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Define the child module.

**modules/storage/main.tf**

```hcl
resource "local_file" "application" {
  filename = var.filename
  content  = var.content
}
```

**modules/storage/variables.tf**

```hcl
variable "filename" {
  description = "Path of the application file"
  type        = string
}

variable "content" {
  description = "Content of the application file"
  type        = string
}
```

**modules/storage/outputs.tf**

```hcl
output "file_path" {
  description = "Path of the created file"
  value       = local_file.application.filename
}

output "file_id" {
  description = "Identifier of the created file"
  value       = local_file.application.id
}
```

Now call the module from the root configuration.

**main.tf**

```hcl
module "storage" {
  source = "./modules/storage"

  filename = "application.txt"
  content  = "Created using a Terraform module"
}
```

Initialize:

```bash
terraform init
```

Review:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Terraform executes the resource configuration inside the child module.

# 🗁 Calling a Module

A module block defines a module call.

General syntax:

```hcl
module "MODULE_NAME" {
  source = "MODULE_SOURCE"

  # Module input arguments
}
```

Example:

```hcl
module "network" {
  source = "./modules/network"

  environment = "production"
  cidr_block  = "10.0.0.0/16"
}
```

Important module arguments include:

| Argument | Purpose |
|---|---|
| `source` | Identifies the module location. |
| `version` | Selects a module version when supported by the module source. |
| `count` | Creates multiple instances of a module. |
| `for_each` | Creates module instances from a collection. |
| `providers` | Passes provider configurations to the child module. |
| `depends_on` | Defines explicit dependencies. |

Other arguments are generally input values declared by the child module.

# 🗁 Module Source Types

Terraform supports several module source types.

**Local modules**

Modules stored inside the project.

```hcl
module "network" {
  source = "./modules/network"
}
```

A local module can also be referenced using a relative parent path:

```hcl
module "shared" {
  source = "../shared/network"
}
```

**Terraform Registry modules**

Modules published in the Terraform Registry.

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "production-vpc"
  cidr = "10.0.0.0/16"
}
```

**Git modules**

Modules stored in Git repositories.

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git"
}
```

You can select a Git branch:

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=main"
}
```

Or a specific tag:

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=v1.2.0"
}
```

**Private Git repositories**

Private modules can use an appropriate Git authentication mechanism, such as SSH keys or credential helpers.

Example:

```hcl
module "network" {
  source = "git::ssh://git@github.com/company/terraform-network.git?ref=v1.2.0"
}
```

**Archive modules**

Terraform can retrieve modules from supported archive URLs.

```hcl
module "network" {
  source = "https://example.com/modules/network.zip"
}
```

The archive must contain a valid Terraform module.

# 🗁 Module Inputs

Module inputs are values passed from the calling module to the child module.

They are declared using `variable` blocks.

Child module:

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
}

variable "instance_type" {
  description = "Compute instance type"
  type        = string
}
```

Root module:

```hcl
module "application" {
  source = "./modules/application"

  environment   = "production"
  instance_type = "t3.medium"
}
```

The child module receives the supplied values through its input variables.

Module inputs make modules configurable without requiring changes to their internal implementation.

# 🗁 Module Outputs

Module outputs expose selected values from a child module to its parent.

Child module:

```hcl
output "instance_id" {
  description = "Application instance identifier"
  value       = aws_instance.application.id
}
```

Root module:

```hcl
module "application" {
  source = "./modules/application"
}
```

Access the output:

```hcl
output "application_instance_id" {
  value = module.application.instance_id
}
```

The general syntax is:

```hcl
module.MODULE_NAME.OUTPUT_NAME
```

Outputs allow modules to communicate without exposing their entire internal configuration.

# 🗁 Module Dependencies

Terraform automatically determines many dependencies through references between resources and module outputs.

Example:

```hcl
module "network" {
  source = "./modules/network"
}

module "application" {
  source = "./modules/application"

  subnet_id = module.network.private_subnet_id
}
```

The application module depends on the network module because it references one of its outputs.

Terraform understands this dependency and creates the network infrastructure before the dependent application infrastructure.

Explicit dependencies can also be declared:

```hcl
module "application" {
  source = "./modules/application"

  depends_on = [
    module.network
  ]
}
```

Use `depends_on` when a dependency exists but cannot be represented through an ordinary value reference.

Prefer implicit dependencies whenever possible because they provide more precise dependency information.

# 🗁 Module Providers

Providers allow Terraform modules to interact with external infrastructure platforms.

A child module normally inherits default provider configurations from its parent.

Root module:

```hcl
provider "aws" {
  region = "us-east-1"
}

module "network" {
  source = "./modules/network"
}
```

The child module can use the inherited AWS provider configuration.

For more advanced configurations, a parent module can explicitly pass providers.

```hcl
provider "aws" {
  alias  = "primary"
  region = "us-east-1"
}

provider "aws" {
  alias  = "secondary"
  region = "ap-southeast-1"
}

module "network" {
  source = "./modules/network"

  providers = {
    aws = aws.primary
  }
}
```

The child module receives the selected provider configuration.

A child module can also declare provider aliases that it requires:

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"

      configuration_aliases = [
        aws.secondary
      ]
    }
  }
}
```

Provider configurations are generally managed in the root module and passed to reusable child modules.

# 🗁 Module Variables and Validation

Modules can validate input values to prevent invalid configurations.

Example:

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

A module can also define defaults:

```hcl
variable "instance_type" {
  description = "Compute instance type"
  type        = string
  default     = "t3.micro"
}
```

Use validation to enforce module-specific requirements and provide meaningful errors.

# 🗁 Module Versioning

Reusable modules should have clear versioning policies.

Example:

```hcl
module "network" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.8.1"
}
```

A version constraint can also be used:

```hcl
module "network" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"
}
```

Version constraints help control which module releases Terraform can select.

For production infrastructure, prefer predictable version constraints and review module changes before upgrading.

Local module sources do not support the Registry-style `version` argument. Their versioning must be managed through another mechanism, such as Git tags or repository release practices.

# 🗁 Module Installation and Initialization

Terraform downloads and prepares module dependencies during initialization.

Run:

```bash
terraform init
```

Terraform:

* Initializes the backend.
* Downloads required providers.
* Retrieves external modules.
* Prepares the working directory.

To upgrade installed modules and providers within their configured constraints:

```bash
terraform init -upgrade
```

Use this command intentionally because it may update dependency selections.

To inspect module dependencies:

```bash
terraform get
```

The `.terraform/modules/` directory contains downloaded module files and metadata.

Do not manually modify downloaded module contents. Make changes in the original module source.

# 🗁 Module Resource Addresses

Resources inside modules use fully qualified resource addresses.

Example:

```text
module.network.aws_vpc.main
module.network.aws_subnet.private
module.application.aws_instance.web
```

Nested modules include multiple module path components:

```text
module.platform.module.network.aws_vpc.main
```

Inspect module resources:

```bash
terraform state list
```

Inspect an individual resource:

```bash
terraform state show module.network.aws_vpc.main
```

Module resource addresses are important when inspecting state, moving resources, importing infrastructure, and troubleshooting deployments.

# 🗁 Module Reusability Across Environments

A single module can be reused with different input values.

Example:

```hcl
module "development" {
  source = "./modules/application"

  environment   = "development"
  instance_type = "t3.micro"
}

module "production" {
  source = "./modules/application"

  environment   = "production"
  instance_type = "t3.large"
}
```

Both module calls use the same implementation but create separate module instances.

This approach helps standardize infrastructure while allowing environment-specific configuration.

For independent production and development lifecycles, separate root configurations and state files are often preferable to placing both environments in one root module.

# 🗁 Module Composition

Module composition means combining smaller modules to create a larger infrastructure architecture.

Example:

```mermaid
flowchart TD
    A[Root Module] --> B[Network Module]
    A --> C[Security Module]
    A --> D[Application Module]
    A --> E[Database Module]
    B --> D
    C --> D
    C --> E
    D --> F[Application Infrastructure]
    E --> G[Database Infrastructure]
```

A production architecture might contain:

* Network module for VPCs and subnets.
* Security module for security groups and policies.
* Application module for compute resources.
* Database module for database infrastructure.
* Monitoring module for observability resources.

The root module connects these components through input variables and outputs.

# 🗁 Module Best Practices

* Keep modules focused on a clear infrastructure responsibility.
* Use meaningful module names.
* Expose configurable behavior through input variables.
* Provide useful outputs.
* Document module inputs and outputs.
* Use input validation where appropriate.
* Avoid unnecessary dependencies between modules.
* Prefer implicit dependencies over excessive `depends_on` usage.
* Pin or constrain external module versions.
* Keep provider configuration primarily in root modules.
* Avoid embedding environment-specific secrets in modules.
* Test reusable modules independently.
* Keep module interfaces stable when possible.
* Avoid building overly generic modules that become difficult to understand.
* Use version control for shared module development.

# 🗁 Practical Example

Build a reusable local file module.

Project structure:

```text
terraform-modules-lab/
├── main.tf
├── outputs.tf
└── modules/
    └── application/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

**modules/application/variables.tf**

```hcl
variable "application_name" {
  description = "Name of the application"
  type        = string
}

variable "environment" {
  description = "Deployment environment"
  type        = string
}
```

**modules/application/main.tf**

```hcl
resource "local_file" "application" {
  filename = "${var.application_name}-${var.environment}.txt"

  content = <<-EOT
    Application: ${var.application_name}
    Environment: ${var.environment}
    Managed By: Terraform Module
  EOT
}
```

**modules/application/outputs.tf**

```hcl
output "file_path" {
  description = "Generated application file path"
  value       = local_file.application.filename
}
```

**Root main.tf**

```hcl
module "application" {
  source = "./modules/application"

  application_name = "web-platform"
  environment      = "development"
}
```

**Root outputs.tf**

```hcl
output "application_file" {
  value = module.application.file_path
}
```

Initialize:

```bash
terraform init
```

Review:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Inspect module resources:

```bash
terraform state list
```

Expected resource address:

```text
module.application.local_file.application
```

Display the module output:

```bash
terraform output application_file
```

This example demonstrates module creation, input variables, resource encapsulation, and output exposure.

# 🗁 Summary

Terraform modules are reusable units of infrastructure configuration.

Important concepts include:

* The root module is the main Terraform working configuration.
* Child modules are called by other modules.
* Module inputs configure reusable infrastructure.
* Module outputs expose selected values.
* Module sources can be local, Registry-based, Git-based, or archive-based.
* Providers can be inherited or explicitly passed.
* Terraform automatically manages dependencies through references.
* Module versioning helps control infrastructure changes.
* Module composition allows complex infrastructure to be built from smaller components.

Modules provide the foundation for reusable infrastructure architecture. The next topic examines how to organize module files and directories effectively.
