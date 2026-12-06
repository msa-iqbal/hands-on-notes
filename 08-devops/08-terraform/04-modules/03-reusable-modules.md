# Reusable Terraform Modules

Reusable Terraform modules are infrastructure components designed to be deployed multiple times with different configurations.

They allow teams to standardize infrastructure, reduce duplicated code, simplify maintenance, and establish consistent deployment patterns across projects and environments.

Instead of writing the same resource definitions repeatedly, developers create a module once and reuse it wherever needed.

# 🗁 What Makes a Module Reusable?

A reusable module should:

* Accept configuration through input variables.
* Expose useful information through outputs.
* Avoid hardcoded environment-specific values.
* Have clearly defined provider requirements.
* Manage a focused infrastructure responsibility.
* Include documentation and usage examples.
* Support predictable behavior across deployments.

For example, instead of defining multiple virtual networks independently, create one network module and configure it differently for each environment.

# 🗁 Reusable Module Architecture

A common reusable infrastructure architecture separates shared modules from environment-specific root configurations.

```text
terraform-project/
├── modules/
│   ├── network/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   ├── compute/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   └── database/
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── versions.tf
├── environments/
│   ├── development/
│   │   ├── main.tf
│   │   └── providers.tf
│   ├── staging/
│   │   ├── main.tf
│   │   └── providers.tf
│   └── production/
│       ├── main.tf
│       └── providers.tf
└── README.md
```

Each environment uses the same modules with different input values.

# 🗁 Designing a Reusable Module

Consider a network module that creates a VPC and a subnet.

The module should not assume a particular environment, project name, or CIDR range.

Instead, these values should be configurable.

**Module directory:**

```text
modules/network/
├── main.tf
├── variables.tf
├── outputs.tf
└── versions.tf
```

**variables.tf**

```hcl
variable "vpc_name" {
  description = "Name assigned to the VPC"
  type        = string
}

variable "vpc_cidr" {
  description = "CIDR range for the VPC"
  type        = string
}

variable "subnet_cidr" {
  description = "CIDR range for the subnet"
  type        = string
}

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

**main.tf**

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name        = var.vpc_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "aws_subnet" "main" {
  vpc_id     = aws_vpc.main.id
  cidr_block = var.subnet_cidr

  tags = {
    Name        = "${var.vpc_name}-subnet"
    Environment = var.environment
  }
}
```

**outputs.tf**

```hcl
output "vpc_id" {
  description = "ID of the created VPC"
  value       = aws_vpc.main.id
}

output "subnet_id" {
  description = "ID of the created subnet"
  value       = aws_subnet.main.id
}
```

**versions.tf**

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

The module is now configurable and can be called with different values.

# 🗁 Calling a Reusable Module

A root module uses the `module` block to instantiate a child module.

Example:

```hcl
module "development_network" {
  source = "./modules/network"

  vpc_name     = "development-network"
  vpc_cidr     = "10.10.0.0/16"
  subnet_cidr  = "10.10.1.0/24"
  environment  = "development"
}
```

Another instance can use different values:

```hcl
module "production_network" {
  source = "./modules/network"

  vpc_name     = "production-network"
  vpc_cidr     = "10.20.0.0/16"
  subnet_cidr  = "10.20.1.0/24"
  environment  = "production"
}
```

Both module instances use the same source code but have separate configurations and resource addresses.

For example:

```text
module.development_network.aws_vpc.main
module.production_network.aws_vpc.main
```

Terraform tracks each instance independently in state.

# 🗁 Reusing Modules Across Environments

A shared module can be called from different root configurations.

**Development environment:**

```hcl
module "network" {
  source = "../../modules/network"

  vpc_name    = "dev-network"
  vpc_cidr    = "10.10.0.0/16"
  subnet_cidr = "10.10.1.0/24"
  environment = "development"
}
```

**Production environment:**

```hcl
module "network" {
  source = "../../modules/network"

  vpc_name    = "prod-network"
  vpc_cidr    = "10.20.0.0/16"
  subnet_cidr = "10.20.1.0/24"
  environment = "production"
}
```

The same module implementation supports both environments.

Separate root configurations can also use different backends, state files, credentials, and deployment permissions.

# 🗁 Module Composition

Module composition means combining smaller modules to build larger infrastructure systems.

For example, an application platform might consist of:

* Network module.
* Security module.
* Compute module.
* Database module.

The root module connects them through input variables and outputs.

```hcl
module "network" {
  source = "./modules/network"

  vpc_cidr = "10.0.0.0/16"
}

module "security" {
  source = "./modules/security"

  vpc_id = module.network.vpc_id
}

module "compute" {
  source = "./modules/compute"

  subnet_id        = module.network.subnet_id
  security_group_id = module.security.security_group_id
}

module "database" {
  source = "./modules/database"

  subnet_id = module.network.subnet_id
}
```

The output of one module can become the input of another.

This creates explicit dependencies between infrastructure components.

# 🗁 Passing Providers to Reusable Modules

A child module normally inherits the default provider configuration from its parent.

Example root configuration:

```hcl
provider "aws" {
  region = "us-east-1"
}

module "network" {
  source = "./modules/network"
}
```

For multiple provider configurations, explicitly pass the required provider.

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

module "west_network" {
  source = "./modules/network"

  providers = {
    aws = aws.west
  }
}
```

The child module declares its provider requirements but generally does not configure provider credentials or regions itself.

This separation makes the module more portable.

# 🗁 Multiple Provider Configurations

A module can use multiple provider configurations when it needs to interact with different accounts or regions.

The child module must declare the provider configurations it expects.

Example:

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

The calling module can pass both configurations:

```hcl
module "multi_region" {
  source = "./modules/multi-region"

  providers = {
    aws           = aws
    aws.secondary = aws.west
  }
}
```

This is useful for cross-region infrastructure and multi-account architectures.

# 🗁 Using for_each with Module Blocks

Terraform supports `for_each` on module blocks.

This allows the same module to be instantiated for multiple named configurations.

Example:

```hcl
variable "networks" {
  type = map(object({
    vpc_cidr    = string
    subnet_cidr = string
  }))
}

module "network" {
  source   = "./modules/network"
  for_each = var.networks

  vpc_name    = each.key
  vpc_cidr    = each.value.vpc_cidr
  subnet_cidr = each.value.subnet_cidr
  environment = each.key
}
```

Example variable values:

```hcl
networks = {
  development = {
    vpc_cidr    = "10.10.0.0/16"
    subnet_cidr = "10.10.1.0/24"
  }

  staging = {
    vpc_cidr    = "10.20.0.0/16"
    subnet_cidr = "10.20.1.0/24"
  }

  production = {
    vpc_cidr    = "10.30.0.0/16"
    subnet_cidr = "10.30.1.0/24"
  }
}
```

Terraform creates separate module instances:

```text
module.network["development"]
module.network["staging"]
module.network["production"]
```

Use `for_each` when instances have meaningful keys and independently configured values.

# 🗁 Using count with Module Blocks

The `count` meta-argument can also create multiple module instances.

Example:

```hcl
module "application" {
  source = "./modules/application"

  count = 3

  instance_name = "application-${count.index + 1}"
}
```

This creates three module instances:

```text
module.application[0]
module.application[1]
module.application[2]
```

Use `count` when instances are interchangeable and can be identified by numeric indexes.

For named or independently configured instances, `for_each` is generally more appropriate.

# 🗁 Module Dependencies

Terraform automatically determines dependencies from references between module inputs and outputs.

Example:

```hcl
module "network" {
  source = "./modules/network"
}

module "application" {
  source = "./modules/application"

  subnet_id = module.network.subnet_id
}
```

Because the application module references the network module output, Terraform knows that the network must be created first.

An explicit dependency can be added when a dependency exists but is not represented by an expression:

```hcl
module "application" {
  source = "./modules/application"

  depends_on = [
    module.network
  ]
}
```

Use explicit dependencies sparingly. Prefer direct input-output references because they communicate the actual relationship more precisely.

# 🗁 Avoiding Hardcoded Values

Hardcoded values reduce module portability.

Less reusable:

```hcl
resource "aws_instance" "app" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

More reusable:

```hcl
variable "ami_id" {
  description = "AMI ID for the instance"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

resource "aws_instance" "app" {
  ami           = var.ami_id
  instance_type = var.instance_type
}
```

The caller can now choose an appropriate image and instance type.

Avoid hardcoding:

* Cloud regions.
* Account-specific identifiers.
* Environment names.
* Network CIDR ranges.
* Resource names.
* Credentials.
* Environment-specific sizing decisions.

Some fixed defaults are reasonable when they represent intentional module behavior.

# 🗁 Variable Validation and Preconditions

Reusable modules should validate important input constraints.

Variable validation example:

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string

  validation {
    condition     = length(var.instance_type) > 0
    error_message = "Instance type cannot be empty."
  }
}
```

Resource precondition example:

```hcl
resource "aws_instance" "app" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = var.environment != "production" || var.instance_type != "t3.micro"
      error_message = "Production instances cannot use the t3.micro instance type."
    }
  }
}
```

Validation and preconditions help enforce module-specific requirements before infrastructure is applied.

# 🗁 Sensitive Module Inputs and Outputs

Modules should identify sensitive data correctly.

Example input:

```hcl
variable "database_password" {
  description = "Database administrator password"
  type        = string
  sensitive   = true
}
```

Example output:

```hcl
output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

The `sensitive` argument controls how Terraform displays values in many outputs and command results.

It does not automatically encrypt every copy of the value or prevent it from being stored in state.

Use appropriate secret-management systems and secure state storage.

# 🗁 Module Testing and Validation

Reusable modules should be tested before being used in production.

A basic validation workflow:

```bash
terraform fmt -recursive
terraform init
terraform validate
terraform plan
```

For additional testing, Terraform supports native test files ending in `.tftest.hcl`.

Example:

```hcl
run "validate_network" {
  command = plan

  assert {
    condition     = aws_vpc.main.cidr_block == var.vpc_cidr
    error_message = "VPC CIDR does not match the configured input."
  }
}
```

Run tests using:

```bash
terraform test
```

A test can verify expected configuration behavior without requiring the infrastructure to be deployed.

More advanced tests can use plan or apply execution and provider-specific testing arrangements.

# 🗁 Reusable Module Distribution

Modules can be consumed from different sources.

**Local module:**

```hcl
module "network" {
  source = "./modules/network"
}
```

**Git repository:**

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git"
}
```

**Git repository with a version tag:**

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=v1.2.0"
}
```

**Terraform Registry:**

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
}
```

Registry module versions use the `version` argument.

Git sources use the source URL and can select a branch, tag, or commit through the `ref` query parameter.

Pin versions or references deliberately to make infrastructure deployments predictable.

# 🗁 Common Reusability Mistakes

**Overly generic modules**

Trying to support every possible configuration makes a module difficult to understand and maintain.

**Excessive module nesting**

Too many layers create unnecessary complexity and make dependencies harder to trace.

**Hardcoded infrastructure decisions**

Environment-specific values prevent the module from being portable.

**Unstable interfaces**

Changing variable names, types, or outputs without considering consumers can break existing configurations.

**Unnecessary outputs**

Exposing every internal resource attribute creates a large and difficult-to-maintain interface.

**Ignoring provider compatibility**

A module should declare its provider requirements and test supported versions.

**Sharing sensitive state**

Sensitive variables and outputs do not replace secure state storage or proper access controls.

# 🗁 Reusable Module Design Best Practices

* Design modules around cohesive infrastructure responsibilities.
* Keep the public interface small and meaningful.
* Use descriptive variables and outputs.
* Avoid hardcoded environment-specific values.
* Declare Terraform and provider requirements.
* Keep provider configuration in root modules.
* Use direct output references to express dependencies.
* Prefer `for_each` for named module instances.
* Add validation for important inputs.
* Protect sensitive data and state.
* Document usage and compatibility.
* Test modules before releasing them.
* Use versioned module sources for reproducible deployments.
* Introduce breaking interface changes deliberately.

# 🗁 Practical Example: Reusable Application Infrastructure

Consider an application infrastructure setup that uses separate network and compute modules.

Project structure:

```text
terraform-reusable-lab/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
└── modules/
    ├── network/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── compute/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

**Root main.tf**

```hcl
module "network" {
  source = "./modules/network"

  vpc_cidr = var.vpc_cidr
}

module "compute" {
  source = "./modules/compute"

  subnet_id     = module.network.subnet_id
  ami_id        = var.ami_id
  instance_type = var.instance_type
}
```

**Root variables.tf**

```hcl
variable "vpc_cidr" {
  type = string
}

variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

**Root outputs.tf**

```hcl
output "vpc_id" {
  value = module.network.vpc_id
}

output "instance_id" {
  value = module.compute.instance_id
}
```

**Root providers.tf**

```hcl
provider "aws" {
  region = "us-east-1"
}
```

The network module creates a VPC and subnet. The compute module creates an instance inside that subnet.

Different environments can call these modules with different input values without duplicating the underlying resource definitions.

# 🗁 Summary

Reusable Terraform modules provide a consistent way to define and deploy infrastructure components.

Key concepts include:

* Input variables make modules configurable.
* Outputs expose values to calling configurations.
* Module composition combines smaller components.
* Provider mappings support different provider configurations.
* `for_each` and `count` create multiple module instances.
* Input-output references establish dependencies.
* Validation and tests improve reliability.
* Versioned sources support predictable deployments.
* Clear interfaces make modules easier to maintain.

Reusable modules turn infrastructure configuration into maintainable building blocks that can be shared across environments, teams, and projects.
