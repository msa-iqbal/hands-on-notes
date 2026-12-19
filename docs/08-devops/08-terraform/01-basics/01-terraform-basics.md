# Terraform Basics

Terraform is an Infrastructure as Code (IaC) tool that allows engineers to define, provision, and manage infrastructure using declarative configuration files.

Instead of manually creating infrastructure through cloud dashboards or command-line tools, Terraform describes the desired infrastructure state and calculates the changes required to achieve it.

Terraform is commonly used to manage:

* Virtual machines.
* Virtual networks.
* Storage resources.
* Databases.
* Firewalls and security groups.
* DNS records.
* Containers.
* Kubernetes resources.
* Cloud infrastructure.

# 🗁 How Terraform Works

Terraform follows a declarative infrastructure management model.

You describe the desired infrastructure, and Terraform compares that configuration with its current state and the real infrastructure.

It then generates an execution plan describing the required operations.

### 🖆 Terraform Execution Model

The typical execution process involves:

1. Write Terraform configuration files.
2. Initialize the working directory.
3. Validate the configuration.
4. Generate an execution plan.
5. Review the proposed changes.
6. Apply the configuration.
7. Update Terraform state.

### 🖆 Execution Flow

```mermaid
flowchart TD
    A[Write HCL Configuration] --> B[Terraform Init]
    B --> C[Terraform Validate]
    C --> D[Terraform Plan]
    D --> E{Review Plan}
    E -->|Reject| F[Modify Configuration]
    F --> C
    E -->|Approve| G[Terraform Apply]
    G --> H[Provider API Calls]
    H --> I[Infrastructure Created or Updated]
    I --> J[Terraform State Updated]
```

# 🗁 Declarative Infrastructure

Terraform describes what the infrastructure should look like rather than requiring users to write every provisioning operation.

### 🖆 Declarative Example

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello from Terraform"
}
```

This configuration declares that a local file named `example.txt` should exist with the specified content.

Terraform determines whether it needs to create the file or update it.

### 🖆 Imperative vs Declarative

Imperative approach:

```bash
touch example.txt
echo "Hello from Terraform" > example.txt
```

Declarative approach:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello from Terraform"
}
```

| Characteristic | Imperative | Declarative |
|---|---|---|
| Focus | Operations | Desired state |
| Execution | Explicit commands | Desired configuration |
| Change management | Often manually coordinated | Planned by Terraform |
| Reusability | Depends on scripts | Configuration and modules |
| Infrastructure tracking | Requires additional mechanisms | Terraform state |

# 🗁 Terraform Configuration Language

Terraform uses HashiCorp Configuration Language (HCL).

HCL uses blocks, arguments, expressions, and references to define infrastructure.

### 🖆 Basic HCL Structure

```hcl
block_type "label_1" "label_2" {
  argument = "value"

  nested_block {
    setting = true
  }
}
```

The meaning of each block depends on its type.

### 🖆 Terraform Resource Syntax

```hcl
resource "resource_type" "resource_name" {
  argument = "value"
}
```

For example:

```hcl
resource "local_file" "application_config" {
  filename = "application.conf"
  content  = "environment=production"
}
```

The components are:

* `resource`: Declares a managed resource.
* `local_file`: Identifies the resource type.
* `application_config`: Defines the Terraform-local resource name.
* `filename`: Specifies the file path.
* `content`: Specifies the file contents.

The complete Terraform resource address is:

```text
local_file.application_config
```

# 🗁 Terraform Blocks

Terraform configuration consists of different block types.

### 🖆 Terraform Block

The `terraform` block configures Terraform itself.

It can specify:

* Required Terraform version.
* Required provider dependencies.
* Backend configuration.
* Other Terraform settings.

Example:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
```

### 🖆 Provider Block

A provider block configures a provider.

Example:

```hcl
provider "local" {}
```

Providers allow Terraform to interact with external systems.

### 🖆 Resource Block

A resource block defines infrastructure that Terraform manages.

Example:

```hcl
resource "local_file" "notes" {
  filename = "notes.txt"
  content  = "Terraform fundamentals"
}
```

### 🖆 Data Block

A data block retrieves information about an existing object.

Example:

```hcl
data "local_file" "existing" {
  filename = "notes.txt"
}
```

The data source reads the file but does not manage its creation or deletion.

### 🖆 Variable Block

A variable block defines configurable input values.

Example:

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"
  default     = "development"
}
```

### 🖆 Locals Block

A locals block defines reusable expressions.

Example:

```hcl
locals {
  project_name = "inventory-api"
  environment  = "production"
}
```

### 🖆 Output Block

An output block exposes information from the Terraform configuration.

Example:

```hcl
output "environment_name" {
  value = local.environment
}
```

# 🗁 Terraform Providers

Terraform providers are plugins responsible for interacting with external APIs and infrastructure platforms.

A provider defines the resources and data sources available for a platform.

### 🖆 Provider Architecture

```mermaid
flowchart TD
    A[Terraform Configuration] --> B[Terraform Core]
    B --> C[Provider Plugin]
    C --> D[Provider API Client]
    D --> E[External Platform API]
    E --> F[Managed Infrastructure]
```

### 🖆 Provider Source

A provider source identifies where Terraform obtains the provider.

Example:

```hcl
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
```

The provider source is:

```text
hashicorp/local
```

It identifies the publisher namespace and provider name.

### 🖆 Provider Version Constraints

Provider versions can be constrained to improve consistency.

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
```

Terraform uses the constraint when selecting a compatible provider version.

The dependency lock file, `.terraform.lock.hcl`, records the selected provider versions and checksums.

# 🗁 Terraform Resources

Resources are the primary components used to create and manage infrastructure.

### 🖆 Resource Address

Terraform identifies resources using their type and local name.

Example:

```hcl
resource "local_file" "config" {
  filename = "config.txt"
  content  = "application=true"
}
```

Resource address:

```text
local_file.config
```

### 🖆 Multiple Resources

A configuration can define multiple resources.

```hcl
resource "local_file" "application" {
  filename = "application.txt"
  content  = "Application configuration"
}

resource "local_file" "database" {
  filename = "database.txt"
  content  = "Database configuration"
}
```

Terraform manages each resource independently while considering their dependencies.

### 🖆 Resource Arguments

Arguments configure resource behavior.

For example:

```hcl
resource "local_file" "example" {
  filename        = "example.txt"
  content         = "Terraform example"
  file_permission = "0644"
}
```

Available arguments depend on the resource type and provider.

### 🖆 Resource Attributes

Attributes describe information associated with a resource.

Some attributes are configurable arguments, while others are computed by the provider.

For example, a cloud virtual machine may expose:

* Instance identifier.
* Private IP address.
* Public IP address.
* Availability zone.
* Resource status.

Computed attributes can be referenced elsewhere in Terraform configuration.

# 🗁 Terraform Expressions

Expressions calculate values and reference other configuration elements.

### 🖆 Literal Expressions

Literal expressions represent fixed values.

```hcl
name        = "application"
port        = 3000
enabled     = true
description = null
```

### 🖆 References

References access values from variables, resources, locals, and data sources.

Examples:

```hcl
var.environment
local.project_name
local_file.config.filename
data.local_file.existing.content
```

### 🖆 String Interpolation

Terraform supports interpolation inside strings.

```hcl
variable "environment" {
  type    = string
  default = "production"
}

locals {
  service_name = "api-${var.environment}"
}
```

The resulting value is:

```text
api-production
```

### 🖆 Conditional Expressions

Conditional expressions select values based on a condition.

```hcl
variable "environment" {
  type    = string
  default = "development"
}

locals {
  instance_size = var.environment == "production" ? "large" : "small"
}
```

### 🖆 Collection Expressions

Terraform supports collections such as lists, sets, and maps.

```hcl
variable "regions" {
  type = list(string)

  default = [
    "us-east-1",
    "us-west-2",
    "eu-west-1"
  ]
}
```

# 🗁 Terraform Dependencies

Terraform builds a dependency graph to determine the correct order for resource operations.

A dependency exists when one resource requires information or behavior from another.

### 🖆 Implicit Dependencies

Terraform automatically detects dependencies through references.

Example:

```hcl
resource "local_file" "source" {
  filename = "source.txt"
  content  = "Source configuration"
}

resource "local_file" "backup" {
  filename = "backup.txt"
  content  = local_file.source.content
}
```

The backup resource references the source resource's content attribute.

Terraform therefore understands that the source resource must be available before the backup resource can use its value.

### 🖆 Explicit Dependencies

Sometimes a dependency exists without a direct attribute reference.

In such cases, use `depends_on`.

```hcl
resource "local_file" "application" {
  filename = "application.txt"
  content  = "Application configuration"
}

resource "local_file" "deployment_marker" {
  filename = "deployment.txt"
  content  = "Deployment completed"

  depends_on = [
    local_file.application
  ]
}
```

Terraform waits for the specified dependency before processing the dependent resource.

Use explicit dependencies only when Terraform cannot infer the required relationship from configuration references.

### 🖆 Dependency Graph

```mermaid
flowchart TD
    A[Network] --> B[Subnet]
    B --> C[Security Group]
    B --> D[Virtual Machine]
    C --> D
    D --> E[Application Deployment]
```

# 🗁 Terraform State Fundamentals

Terraform state connects configuration resources with real infrastructure objects.

It helps Terraform determine:

* Which resources it manages.
* Which infrastructure identifiers correspond to resources.
* Which attributes were recorded.
* Which resources need updates.
* Which resources need deletion.

### 🖆 State File Location

By default, Terraform stores local state in:

```text
terraform.tfstate
```

It may also create a backup file:

```text
terraform.tfstate.backup
```

State files should be protected because they can contain sensitive values.

### 🖆 State and Configuration Relationship

```mermaid
flowchart TD
    A[Terraform Configuration] --> C[Terraform Planning]
    B[Terraform State] --> C
    D[Actual Infrastructure] --> C
    C --> E[Proposed Changes]
    E --> F[Apply]
    F --> B
    F --> D
```

# 🗁 Terraform CLI Commands

Terraform provides commands for managing the configuration lifecycle.

### 🖆 Initialize

```bash
terraform init
```

Initializes the working directory and downloads required providers and modules.

### 🖆 Format

```bash
terraform fmt
```

Formats Terraform configuration files according to standard formatting conventions.

Format all files in subdirectories:

```bash
terraform fmt -recursive
```

### 🖆 Validate

```bash
terraform validate
```

Checks whether the configuration is syntactically valid and internally consistent.

### 🖆 Plan

```bash
terraform plan
```

Creates an execution plan describing the changes Terraform intends to make.

Save the plan:

```bash
terraform plan -out=tfplan
```

### 🖆 Apply

```bash
terraform apply
```

Creates or updates infrastructure according to the approved plan.

Apply a previously saved plan:

```bash
terraform apply tfplan
```

### 🖆 Destroy

```bash
terraform destroy
```

Plans and applies the removal of Terraform-managed resources.

### 🖆 Show

```bash
terraform show
```

Displays the current state or a saved plan in a human-readable format.

### 🖆 Output

```bash
terraform output
```

Displays the root module's declared output values.

### 🖆 State List

```bash
terraform state list
```

Lists resource addresses recorded in Terraform state.

# 🗁 Terraform Installation Overview

Terraform is available for multiple operating systems.

Supported installation methods include:

* Linux package managers.
* Windows package managers.
* macOS package managers.
* Direct binary downloads.

After installation, verify the CLI:

```bash
terraform version
```

A successful installation displays the installed Terraform version.

# 🗁 Basic Terraform Project

Let's create a small project using the local provider.

### 🖆 Project Structure

```text
terraform-basics/
├── versions.tf
├── main.tf
├── outputs.tf
└── README.md
```

### 🖆 versions.tf

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
```

### 🖆 main.tf

```hcl
provider "local" {}

resource "local_file" "application" {
  filename = "application.txt"

  content = <<-EOT
    Application: Inventory API
    Environment: Development
    Managed by: Terraform
  EOT
}
```

### 🖆 outputs.tf

```hcl
output "generated_file" {
  description = "Path of the generated application file"
  value       = local_file.application.filename
}
```

### 🖆 Initialize the Project

```bash
terraform init
```

### 🖆 Format the Configuration

```bash
terraform fmt
```

### 🖆 Validate the Configuration

```bash
terraform validate
```

### 🖆 Review the Execution Plan

```bash
terraform plan
```

### 🖆 Apply the Configuration

```bash
terraform apply
```

Review the proposed changes and confirm when prompted.

Terraform creates the file.

### 🖆 Inspect the Result

```bash
cat application.txt
```

Display the output:

```bash
terraform output
```

### 🖆 Destroy the Resource

```bash
terraform destroy
```

Terraform removes the file it manages.

# 🗁 Terraform Best Practices

### 🖆 Keep Configuration Organized

Use meaningful files and directories to separate providers, resources, variables, and outputs.

### 🖆 Pin Provider Versions

Use version constraints and commit `.terraform.lock.hcl` to version control.

### 🖆 Use Meaningful Resource Names

Prefer descriptive local names that explain the purpose of each resource.

### 🖆 Review Plans Before Applying

Inspect proposed infrastructure changes before applying them.

### 🖆 Protect State

Use secure storage, appropriate access controls, and state locking for shared environments.

### 🖆 Avoid Hardcoded Credentials

Use environment variables, supported credential providers, or secure secret-management systems.

### 🖆 Prefer Implicit Dependencies

Use resource references whenever possible instead of adding unnecessary explicit dependencies.

### 🖆 Use Modules for Repeated Patterns

Extract reusable infrastructure configurations into modules when appropriate.

### 🖆 Automate Validation

Run formatting and validation checks in CI pipelines.

### 🖆 Keep Infrastructure Reproducible

Use version-controlled configuration and controlled provider dependencies.

# 🗁 Common Beginner Mistakes

### 🖆 Skipping Initialization

**Problem:** Terraform cannot find required providers or modules.

**Solution:**

```bash
terraform init
```

### 🖆 Applying Without Reviewing

**Problem:** Unexpected infrastructure changes may be created or destroyed.

**Solution:**

```bash
terraform plan
```

Review the plan before applying.

### 🖆 Editing State Manually

**Problem:** Manual state changes can create inconsistencies between configuration, state, and actual infrastructure.

**Solution:**

Use Terraform state commands and supported workflows.

### 🖆 Committing State Files

**Problem:** State may expose sensitive infrastructure information.

**Solution:**

Use appropriate access controls and secure remote state storage.

### 🖆 Ignoring Provider Versions

**Problem:** Different provider versions can introduce behavior changes.

**Solution:**

Define version constraints and commit the dependency lock file.

### 🖆 Using Unnecessary depends_on

**Problem:** Excessive explicit dependencies can reduce parallelism and make configurations harder to maintain.

**Solution:**

Prefer natural resource references.

# 🗁 Practical Exercises

### 🖆 Exercise: First Terraform Configuration

1. Install Terraform.
2. Create a project directory.
3. Configure the local provider.
4. Create a local file resource.
5. Initialize the working directory.
6. Format the configuration.
7. Validate the configuration.
8. Generate a plan.
9. Apply the configuration.
10. Verify the generated file.

### 🖆 Exercise: Multiple Resources

1. Create an application configuration file.
2. Create a database configuration file.
3. Create a deployment information file.
4. Reference one resource from another.
5. Inspect the dependency graph.
6. Apply the configuration.
7. Inspect Terraform state.

### 🖆 Exercise: Variables and Outputs

1. Define an environment variable.
2. Define an application name variable.
3. Use both values in a resource.
4. Create an output for the generated filename.
5. Apply the configuration.
6. Inspect the outputs.

### 🖆 Exercise: Terraform Lifecycle

1. Create a resource.
2. Apply the configuration.
3. Modify its content.
4. Generate a new plan.
5. Apply the update.
6. Inspect the resulting state.
7. Destroy the resource.

# 🗁 Key Takeaways

* Terraform manages infrastructure through declarative configuration.
* HCL is the primary language used to define Terraform infrastructure.
* Providers connect Terraform to external infrastructure platforms.
* Resources represent infrastructure objects managed by Terraform.
* Data sources retrieve information about existing objects.
* Variables, locals, and outputs help organize reusable configuration.
* Terraform uses dependency graphs to determine resource operation order.
* Terraform state records managed infrastructure relationships.
* `terraform init` initializes the working directory.
* `terraform fmt` formats configuration files.
* `terraform validate` checks configuration consistency.
* `terraform plan` previews infrastructure changes.
* `terraform apply` executes approved changes.
* `terraform destroy` removes managed resources.
* Safe Terraform usage requires version control, state protection, provider version constraints, and plan reviews.
