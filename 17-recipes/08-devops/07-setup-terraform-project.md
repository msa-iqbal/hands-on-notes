# Set Up a Terraform Project

Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp. It allows infrastructure to be defined, provisioned, and managed through declarative configuration files.

Instead of manually creating cloud resources through a web console, Terraform describes the desired infrastructure in configuration files. Terraform compares the configuration with its state and the actual infrastructure, then determines which changes are required.

Terraform supports multiple infrastructure providers, including AWS, Azure, Google Cloud, Kubernetes, and many other platforms.

This recipe explains how to install Terraform, configure a project, define infrastructure, initialize providers, create resources, manage state, use variables and outputs, organize reusable modules, and integrate Terraform into a development workflow.

# 🗁 Learning Objectives

After completing this recipe, you should be able to:

* Understand Infrastructure as Code.
* Understand Terraform architecture and workflow.
* Install and configure Terraform.
* Create a Terraform project.
* Configure providers.
* Define infrastructure resources.
* Use variables, locals, and outputs.
* Initialize and validate configurations.
* Generate and review execution plans.
* Apply and destroy infrastructure.
* Understand Terraform state.
* Use remote state and state locking.
* Create reusable Terraform modules.
* Manage environments.
* Handle sensitive values.
* Follow Terraform security and operational best practices.

# 🗁 Prerequisites

* Basic Linux command-line knowledge.
* Basic understanding of cloud infrastructure.
* A supported operating system.
* Terraform CLI.
* An account with an infrastructure provider, such as AWS, Azure, or Google Cloud.
* Appropriate provider credentials and permissions.
* Git installed for version control.

# 🗁 Understand Infrastructure as Code

Infrastructure as Code (IaC) is the practice of managing infrastructure through machine-readable configuration files rather than manual operations.

Traditional infrastructure management often involves manually creating virtual machines, networks, databases, and storage resources.

With IaC, infrastructure is described in code and managed through repeatable workflows.

**Traditional infrastructure management:**

```text
Administrator
    |
    v
Cloud Console
    |
    v
Manual Resource Creation
    |
    v
Infrastructure
```

**Infrastructure as Code:**

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["Terraform CLI"]
    B --> C["Provider API"]
    C --> D["Cloud Infrastructure"]
    D --> E["Terraform State"]
```

# 🗁 Benefits of Infrastructure as Code

| Benefit | Description |
|---|---|
| Automation | Reduces manual infrastructure operations |
| Repeatability | Recreates infrastructure consistently |
| Version control | Tracks infrastructure changes |
| Collaboration | Enables team-based infrastructure development |
| Scalability | Manages infrastructure across environments |
| Documentation | Configuration files describe infrastructure |
| Reliability | Reduces configuration inconsistencies |
| Reviewability | Plans can be reviewed before changes are applied |

# 🗁 Understand Terraform

Terraform is a declarative IaC tool.

You describe the desired infrastructure state, and Terraform determines the operations needed to reach that state.

Terraform configuration files use HashiCorp Configuration Language (HCL).

Example:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "example-application-storage"
}
```

This configuration declares an AWS S3 bucket resource.

Terraform uses the AWS provider to communicate with AWS APIs and manage the resource.

# 🗁 Understand Terraform Architecture

Terraform consists of several important components:

| Component | Responsibility |
|---|---|
| Terraform CLI | Executes Terraform commands |
| Configuration | Describes desired infrastructure |
| Provider | Communicates with an infrastructure platform |
| Resource | Represents infrastructure managed by Terraform |
| Data source | Reads information about existing infrastructure |
| State | Tracks managed infrastructure |
| Module | Packages reusable Terraform configuration |
| Backend | Stores Terraform state |

Architecture:

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["Terraform CLI"]
    B --> C["Configuration Parser"]
    C --> D["Dependency Graph"]
    D --> E["Provider Plugins"]
    E --> F["Infrastructure APIs"]
    F --> G["Cloud Resources"]
    B <--> H["Terraform State"]
    B --> I["Execution Plan"]
```

# 🗁 Understand Terraform Workflow

Terraform generally follows this workflow:

```mermaid
flowchart TD
    A["Write Configuration"] --> B["terraform init"]
    B --> C["terraform fmt"]
    C --> D["terraform validate"]
    D --> E["terraform plan"]
    E --> F{"Review Plan"}
    F -->|Approved| G["terraform apply"]
    F -->|Changes Needed| A
    G --> H["Infrastructure Updated"]
```

The common workflow commands are:

| Command | Purpose |
|---|---|
| `terraform init` | Initializes the working directory |
| `terraform fmt` | Formats configuration files |
| `terraform validate` | Validates configuration syntax and consistency |
| `terraform plan` | Previews proposed infrastructure changes |
| `terraform apply` | Applies infrastructure changes |
| `terraform destroy` | Destroys managed infrastructure |

# 🗁 Install Terraform on Ubuntu

Install required packages:

```bash
sudo apt update
sudo apt install -y gnupg software-properties-common curl
```

Add the HashiCorp GPG key:

```bash
wget -O- https://apt.releases.hashicorp.com/gpg \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
```

Add the HashiCorp repository:

```bash
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list
```

Update package information:

```bash
sudo apt update
```

Install Terraform:

```bash
sudo apt install terraform
```

Verify the installation:

```bash
terraform version
```

# 🗁 Install Terraform on Windows

Using Windows Package Manager:

```powershell
winget install Hashicorp.Terraform
```

Verify:

```powershell
terraform version
```

Alternatively, download the appropriate Terraform binary from the official HashiCorp website and configure its directory in the Windows PATH environment variable.

# 🗁 Install Terraform on macOS

Using Homebrew:

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

Verify:

```bash
terraform version
```

# 🗁 Configure Terraform CLI

Terraform uses the current working directory to locate configuration files.

Display the Terraform CLI version:

```bash
terraform version
```

Display available commands:

```bash
terraform -help
```

Display command-specific help:

```bash
terraform plan -help
```

Terraform supports a CLI configuration file for settings such as provider installation and credentials.

Common locations:

* Linux: `~/.terraformrc`
* macOS: `~/.terraformrc`
* Windows: `%APPDATA%\terraform.rc`

An alternative configuration path can be specified using the `TF_CLI_CONFIG_FILE` environment variable.

# 🗁 Create a Terraform Project

Create a project directory:

```bash
mkdir terraform-project
cd terraform-project
```

Create the initial configuration files:

```bash
touch main.tf
touch variables.tf
touch outputs.tf
touch providers.tf
touch terraform.tf
touch .gitignore
```

Recommended project structure:

```text
terraform-project/
├── main.tf
├── providers.tf
├── terraform.tf
├── variables.tf
├── outputs.tf
├── locals.tf
├── terraform.tfvars
├── modules/
├── environments/
└── .gitignore
```

The files have the following responsibilities:

| File | Responsibility |
|---|---|
| `main.tf` | Main infrastructure resources |
| `providers.tf` | Provider configuration |
| `terraform.tf` | Terraform and provider requirements |
| `variables.tf` | Input variables |
| `outputs.tf` | Output values |
| `locals.tf` | Local expressions |
| `terraform.tfvars` | Variable values |
| `modules/` | Reusable infrastructure modules |
| `environments/` | Environment-specific configuration |
| `.gitignore` | Excludes generated and sensitive files |

Terraform loads all `.tf` files in the current module directory. The filenames are a convention for organization rather than a required execution order.

# 🗁 Configure Terraform Version Requirements

Create `terraform.tf`:

```hcl
terraform {
  required_version = ">= 1.6.0, < 2.0.0"
}
```

This configuration specifies the compatible Terraform CLI version range.

For a team project, use a consistent Terraform version across development, CI/CD, and production environments.

# 🗁 Configure AWS Provider

This example uses AWS as the infrastructure provider.

Create `providers.tf`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

The provider configuration defines:

* Provider source.
* Provider version constraint.
* AWS region.

The version constraint allows compatible updates within the selected major version range.

Review provider upgrade changes before applying them to production infrastructure.

# 🗁 Configure AWS Credentials

Terraform needs credentials to communicate with AWS.

The recommended approach is to use the AWS CLI credential chain, IAM roles, or another supported identity mechanism.

For local development, configure the AWS CLI:

```bash
aws configure
```

This normally stores credentials in:

```text
~/.aws/credentials
~/.aws/config
```

Verify the active identity:

```bash
aws sts get-caller-identity
```

For cloud-hosted Terraform execution, prefer IAM roles or workload identity federation instead of long-lived access keys.

Avoid hardcoding AWS access keys in Terraform configuration files.

# 🗁 Configure Input Variables

Create `variables.tf`:

```hcl
variable "aws_region" {
  description = "AWS region for infrastructure deployment"
  type        = string
  default     = "ap-southeast-1"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "development"
}

variable "project_name" {
  description = "Project identifier"
  type        = string
  default     = "terraform-demo"
}
```

Variables make configurations reusable across different environments.

# 🗁 Understand Variable Types

Terraform supports several variable types.

| Type | Example |
|---|---|
| `string` | `"development"` |
| `number` | `3` |
| `bool` | `true` |
| `list(string)` | `["web", "api"]` |
| `set(string)` | `["web", "api"]` |
| `map(string)` | `{ region = "ap-southeast-1" }` |
| `object` | Structured attributes |
| `tuple` | Fixed-position values |

Example:

```hcl
variable "instance_count" {
  description = "Number of application instances"
  type        = number
  default     = 2
}

variable "enable_monitoring" {
  description = "Enable monitoring"
  type        = bool
  default     = true
}

variable "tags" {
  description = "Resource tags"
  type        = map(string)

  default = {
    Project     = "terraform-demo"
    Environment = "development"
  }
}
```

# 🗁 Configure Variable Values

Create `terraform.tfvars`:

```hcl
aws_region  = "ap-southeast-1"
environment = "development"
project_name = "terraform-demo"
```

Terraform automatically loads files named `terraform.tfvars` and `terraform.tfvars.json`.

It also automatically loads files ending in `.auto.tfvars` or `.auto.tfvars.json`.

A custom variable file can be specified explicitly:

```bash
terraform plan -var-file="production.tfvars"
```

Do not commit sensitive variable files containing credentials or secrets.

# 🗁 Configure Local Values

Local values allow expressions to be reused within a module.

Create `locals.tf`:

```hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }

  resource_prefix = "${var.project_name}-${var.environment}"
}
```

Reference local values using:

```hcl
local.common_tags
local.resource_prefix
```

Locals are useful for avoiding repeated expressions and maintaining consistent resource configuration.

# 🗁 Create an AWS S3 Bucket

Add the following resource to `main.tf`:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "${var.project_name}-${var.environment}-storage"

  tags = local.common_tags
}
```

The resource declaration has three main parts:

```hcl
resource "PROVIDER_RESOURCE_TYPE" "LOCAL_NAME" {
  # Resource configuration
}
```

For this example:

* `aws_s3_bucket` is the resource type.
* `application` is the Terraform local resource name.
* `bucket` is the actual AWS bucket name.

S3 bucket names must be globally unique. Change the naming expression if another AWS account already owns the generated name.

# 🗁 Configure S3 Bucket Security

S3 buckets should normally block public access unless public access is an explicit requirement.

Add:

```hcl
resource "aws_s3_bucket_public_access_block" "application" {
  bucket = aws_s3_bucket.application.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Enable bucket versioning:

```hcl
resource "aws_s3_bucket_versioning" "application" {
  bucket = aws_s3_bucket.application.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

Enable server-side encryption:

```hcl
resource "aws_s3_bucket_server_side_encryption_configuration" "application" {
  bucket = aws_s3_bucket.application.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
```

These are separate Terraform resources that reference the same bucket.

# 🗁 Understand Resource References

Terraform supports references between resources.

Example:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "${var.project_name}-${var.environment}-storage"
}

resource "aws_s3_bucket_versioning" "application" {
  bucket = aws_s3_bucket.application.id

  versioning_configuration {
    status = "Enabled"
  }
}
```

The expression:

```hcl
aws_s3_bucket.application.id
```

references the bucket ID.

Terraform uses these references to infer dependencies and construct the resource dependency graph.

# 🗁 Understand Resource Dependencies

Terraform automatically identifies many dependencies through resource references.

```mermaid
flowchart TD
    A["S3 Bucket"] --> B["Public Access Block"]
    A --> C["Versioning Configuration"]
    A --> D["Encryption Configuration"]
```

When a dependency cannot be inferred from a reference, use `depends_on` carefully.

Example:

```hcl
resource "aws_s3_bucket_policy" "application" {
  bucket = aws_s3_bucket.application.id

  depends_on = [
    aws_s3_bucket_public_access_block.application
  ]

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = []
  })
}
```

The example policy contains no permissions and is only illustrative. Define an appropriate policy before using a bucket policy resource in a real deployment.

# 🗁 Configure Output Values

Create `outputs.tf`:

```hcl
output "bucket_name" {
  description = "Name of the application S3 bucket"
  value       = aws_s3_bucket.application.bucket
}

output "bucket_arn" {
  description = "ARN of the application S3 bucket"
  value       = aws_s3_bucket.application.arn
}

output "aws_region" {
  description = "Configured AWS region"
  value       = var.aws_region
}
```

Outputs expose useful values after Terraform applies the configuration.

Display outputs:

```bash
terraform output
```

Display one output:

```bash
terraform output bucket_name
```

# 🗁 Initialize the Terraform Project

Initialize the working directory:

```bash
terraform init
```

Terraform performs several operations:

* Downloads required provider plugins.
* Initializes the configured backend.
* Creates or updates the dependency lock file.
* Prepares the directory for Terraform commands.

The initialization process creates a `.terraform/` directory.

The `.terraform.lock.hcl` file records provider selections and checksums. Commit this lock file to version control for consistent provider installation.

# 🗁 Format Terraform Configuration

Format the configuration:

```bash
terraform fmt
```

Format all Terraform files recursively:

```bash
terraform fmt -recursive
```

Check formatting without modifying files:

```bash
terraform fmt -check -recursive
```

Consistent formatting improves readability and reduces unnecessary code differences.

# 🗁 Validate Terraform Configuration

Validate the project:

```bash
terraform validate
```

Terraform checks whether the configuration is syntactically valid and internally consistent.

Validation does not prove that:

* Provider credentials are valid.
* Cloud resources can be created.
* Permissions are sufficient.
* The deployment will succeed.
* The infrastructure is secure.

Use validation together with planning and infrastructure-specific checks.

# 🗁 Generate an Execution Plan

Generate a plan:

```bash
terraform plan
```

Terraform compares the desired configuration with its current state and queries the provider as needed to determine proposed changes.

Save the plan:

```bash
terraform plan -out=tfplan
```

Display a saved plan:

```bash
terraform show tfplan
```

A plan helps reviewers understand what Terraform intends to change before execution.

Plan output may contain sensitive values. Protect saved plan files and avoid publishing them in public repositories or unrestricted CI artifacts.

# 🗁 Apply Terraform Configuration

Apply the configuration interactively:

```bash
terraform apply
```

Terraform displays a proposed execution plan and requests confirmation.

To apply a previously saved plan:

```bash
terraform apply tfplan
```

Saved plans are useful in automated workflows because the reviewed plan can be applied without generating a different plan during the approval step.

Infrastructure changes should be reviewed before they are applied to production.

# 🗁 Understand Terraform Resource Actions

Terraform plans commonly show these action symbols:

| Symbol | Meaning |
|---|---|
| `+` | Create resource |
| `-` | Destroy resource |
| `~` | Update resource in place |
| `-/+` | Destroy and recreate resource |
| `<=` | Read data source |

A replacement operation may cause downtime or data loss depending on the resource.

Always inspect replacement actions before applying a plan.

# 🗁 Inspect Terraform State

Terraform state records the relationship between configuration and real infrastructure.

Inspect the state:

```bash
terraform state list
```

Show a resource:

```bash
terraform state show aws_s3_bucket.application
```

Display the current state:

```bash
terraform show
```

Terraform state can contain sensitive infrastructure information and sometimes secret values.

Protect state files with appropriate access controls and encryption.

# 🗁 Understand the Terraform State File

With the default local backend, Terraform stores state in:

```text
terraform.tfstate
```

A backup file may also be created:

```text
terraform.tfstate.backup
```

State contains information such as:

* Resource identifiers.
* Provider-specific attributes.
* Resource relationships.
* Dependency information.
* Terraform metadata.

Do not manually edit the state file.

Use Terraform state commands for supported state operations.

# 🗁 Configure Remote State with S3

For team environments, remote state storage is generally preferable to storing state on individual developer machines.

Terraform supports remote backends such as S3, Azure Blob Storage, and Google Cloud Storage.

An S3 backend example:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "application/development/terraform.tfstate"
    region       = "ap-southeast-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

The backend bucket must exist before Terraform initializes this configuration.

Configure the bucket with appropriate security controls:

* Block public access.
* Enable encryption.
* Restrict access through IAM.
* Enable versioning.
* Monitor access.
* Apply retention and recovery policies.

The S3 backend supports lock files through `use_lockfile`. Confirm that the installed Terraform version supports this setting.

Initialize the backend:

```bash
terraform init
```

If migrating an existing local state to a newly configured backend:

```bash
terraform init -migrate-state
```

Review migration prompts carefully and verify the remote state before removing or replacing any local recovery copy.

# 🗁 Understand State Locking

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

This reduces the risk of concurrent state corruption.

With the S3 backend, enable lock-file support:

```hcl
use_lockfile = true
```

The identity used by Terraform must have the necessary permissions to read, write, and delete the state lock object.

Do not disable state locking to bypass a legitimate concurrent operation.

# 🗁 Understand Terraform State Commands

Useful commands include:

```bash
terraform state list
terraform state show RESOURCE_ADDRESS
terraform state mv OLD_ADDRESS NEW_ADDRESS
terraform state rm RESOURCE_ADDRESS
terraform state pull
terraform state push
```

These commands manipulate or inspect Terraform state.

Use state-changing commands carefully. For example, `terraform state rm` removes a resource from Terraform management without deleting the real infrastructure.

Before performing manual state operations, create a secure backup and understand the impact on subsequent plans.

# 🗁 Import Existing Infrastructure

Terraform can bring existing infrastructure under management.

Define a matching resource configuration:

```hcl
resource "aws_s3_bucket" "existing" {
  bucket = "existing-company-bucket"
}
```

Import the existing bucket:

```bash
terraform import aws_s3_bucket.existing existing-company-bucket
```

After importing, run:

```bash
terraform plan
```

Review the configuration and adjust it until Terraform's desired configuration matches the existing resource.

Importing an object into state does not automatically generate a complete configuration for that object.

# 🗁 Use Terraform Import Blocks

Modern Terraform supports declarative import blocks.

Example:

```hcl
import {
  to = aws_s3_bucket.existing
  id = "existing-company-bucket"
}
```

Run:

```bash
terraform plan
terraform apply
```

The import operation is included in the Terraform plan and applied through the normal workflow.

# 🗁 Create a Reusable Terraform Module

A module is a collection of Terraform configuration files managed as a reusable unit.

Create this directory structure:

```text
terraform-project/
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
└── modules/
    └── s3-bucket/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

Create `modules/s3-bucket/variables.tf`:

```hcl
variable "bucket_name" {
  description = "Name of the S3 bucket"
  type        = string
}

variable "environment" {
  description = "Deployment environment"
  type        = string
}
```

Create `modules/s3-bucket/main.tf`:

```hcl
resource "aws_s3_bucket" "this" {
  bucket = var.bucket_name

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket = aws_s3_bucket.this.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Create `modules/s3-bucket/outputs.tf`:

```hcl
output "bucket_id" {
  description = "S3 bucket ID"
  value       = aws_s3_bucket.this.id
}

output "bucket_arn" {
  description = "S3 bucket ARN"
  value       = aws_s3_bucket.this.arn
}
```

Use the module from the root configuration:

```hcl
module "application_storage" {
  source = "./modules/s3-bucket"

  bucket_name = "${var.project_name}-${var.environment}-storage"
  environment = var.environment
}
```

Access module outputs:

```hcl
output "application_bucket_arn" {
  value = module.application_storage.bucket_arn
}
```

# 🗁 Understand Module Structure

```mermaid
flowchart TD
    A["Root Module"] --> B["S3 Bucket Module"]
    A --> C["Network Module"]
    A --> D["Compute Module"]
    B --> E["S3 Bucket"]
    C --> F["VPC and Subnets"]
    D --> G["Compute Resources"]
```

Modules improve reuse, organization, and consistency.

A well-designed module should expose clear inputs and outputs rather than tightly coupling itself to a single environment.

# 🗁 Use Terraform Workspaces

Terraform workspaces allow multiple state instances to use the same configuration.

List workspaces:

```bash
terraform workspace list
```

Create a workspace:

```bash
terraform workspace new development
```

Switch workspace:

```bash
terraform workspace select development
```

Show the current workspace:

```bash
terraform workspace show
```

Create another workspace:

```bash
terraform workspace new staging
```

Workspaces use separate state instances for the same configuration.

They are useful for some isolation scenarios, but they are not a complete environment security boundary. Separate root configurations, backends, credentials, and access controls may be more appropriate for production environments.

# 🗁 Organize Multiple Environments

A project can use separate directories for development, staging, and production.

Example:

```text
terraform-project/
├── modules/
│   └── s3-bucket/
└── environments/
    ├── development/
    │   ├── main.tf
    │   ├── providers.tf
    │   └── terraform.tfvars
    ├── staging/
    │   ├── main.tf
    │   ├── providers.tf
    │   └── terraform.tfvars
    └── production/
        ├── main.tf
        ├── providers.tf
        └── terraform.tfvars
```

Each environment can call the same reusable modules with different values.

Example development configuration:

```hcl
module "storage" {
  source = "../../modules/s3-bucket"

  bucket_name = "company-app-development-storage"
  environment = "development"
}
```

Example production configuration:

```hcl
module "storage" {
  source = "../../modules/s3-bucket"

  bucket_name = "company-app-production-storage"
  environment = "production"
}
```

Use separate state locations and appropriate credentials for each environment.

# 🗁 Manage Sensitive Variables

Terraform supports marking variables as sensitive.

Example:

```hcl
variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

The `sensitive` flag helps prevent the value from being displayed in ordinary CLI output.

It does not encrypt the value in Terraform state or guarantee that the value is absent from all logs and saved plans.

Use a secure secret-management system, such as AWS Secrets Manager, Azure Key Vault, or HashiCorp Vault, when managing production secrets.

# 🗁 Configure Environment Variables

Terraform supports environment variables for CLI and input configuration.

Examples:

```bash
export TF_LOG=INFO
export TF_LOG_PATH=terraform.log
export TF_INPUT=0
```

Provider-specific environment variables can also supply credentials and configuration.

For example, AWS provider configuration can use:

```bash
export AWS_REGION=ap-southeast-1
```

Avoid exposing secrets in shell history, CI logs, or process listings.

Disable verbose Terraform logging when it is no longer required because debug logs can contain sensitive information.

# 🗁 Configure Terraform Git Ignore

Create `.gitignore`:

```gitignore
# Terraform working directory
.terraform/

# Terraform state
*.tfstate
*.tfstate.*

# Terraform variable files
*.tfvars
*.tfvars.json

# Saved plans
*.tfplan
tfplan

# Crash logs
crash.log
crash.*.log

# CLI configuration
.terraformrc
terraform.rc

# Override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

Important:

* Commit `.terraform.lock.hcl`.
* Do not commit state files containing sensitive information.
* Do not commit secret variable files.
* Review generated artifacts before committing.
* Use an approved secure process for sharing plan artifacts.

Some teams intentionally commit non-sensitive `.tfvars` files. If so, use a more selective ignore policy.

# 🗁 Understand Terraform Dependency Locking

Terraform generates `.terraform.lock.hcl` during initialization.

This file records provider selections and checksums.

Example:

```hcl
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.0.0"
  constraints = "~> 5.0"

  hashes = [
    "h1:EXAMPLE_CHECKSUM"
  ]
}
```

The example is illustrative and is not a usable lock-file entry.

Commit the actual generated lock file to source control.

When upgrading providers, review the version changes and regenerate the lock file intentionally.

# 🗁 Upgrade Terraform Providers

Inspect installed provider selections:

```bash
terraform providers
```

Upgrade providers within the configured version constraints:

```bash
terraform init -upgrade
```

Review the lock-file changes and run:

```bash
terraform validate
terraform plan
```

Provider upgrades can change resource behavior and introduce configuration incompatibilities.

Test upgrades in a non-production environment before applying them to production.

# 🗁 Destroy Terraform Infrastructure

Preview destruction:

```bash
terraform plan -destroy
```

Destroy managed infrastructure:

```bash
terraform destroy
```

Terraform requests confirmation before destroying resources.

Destroying infrastructure may permanently remove data or interrupt services.

Review the destruction plan and resource dependencies carefully. Some resources may have retention policies or provider-specific deletion behavior.

# 🗁 Protect Critical Resources

Terraform lifecycle rules can help protect important resources.

Example:

```hcl
resource "aws_s3_bucket" "production" {
  bucket = "company-production-storage"

  lifecycle {
    prevent_destroy = true
  }
}
```

With `prevent_destroy`, Terraform rejects plans that would destroy the resource while this lifecycle rule remains in configuration.

This is a safeguard, not a replacement for backups, access controls, or deletion policies.

Other lifecycle options include:

```hcl
lifecycle {
  create_before_destroy = true
}
```

and:

```hcl
lifecycle {
  ignore_changes = [
    tags
  ]
}
```

Use lifecycle settings only when their effects are understood. `ignore_changes` can conceal configuration drift.

# 🗁 Detect Infrastructure Drift

Infrastructure drift occurs when real infrastructure changes outside Terraform's configuration workflow.

For example, an administrator may manually modify a resource through the AWS console.

Terraform can detect many forms of drift during planning:

```bash
terraform plan
```

Review the proposed changes to understand whether Terraform intends to update the resource, replace it, or make no changes.

Avoid making unmanaged manual changes to Terraform-controlled resources unless there is a documented operational reason.

# 🗁 Use Terraform in CI/CD

Terraform can be integrated into GitHub Actions or other CI/CD platforms.

A typical workflow:

```mermaid
flowchart TD
    A["Developer Pushes Changes"] --> B["CI Pipeline"]
    B --> C["terraform fmt -check"]
    C --> D["terraform init"]
    D --> E["terraform validate"]
    E --> F["terraform plan"]
    F --> G["Review and Approval"]
    G --> H["terraform apply"]
    H --> I["Infrastructure Updated"]
```

Example GitHub Actions workflow:

```yaml
name: Terraform Validation

on:
  pull_request:
    paths:
      - "terraform/**"
  push:
    branches:
      - main
    paths:
      - "terraform/**"

permissions:
  contents: read

jobs:
  terraform:
    name: Validate Terraform
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: terraform

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.9.0

      - name: Terraform Format
        run: terraform fmt -check -recursive

      - name: Terraform Init
        run: terraform init -backend=false

      - name: Terraform Validate
        run: terraform validate
```

This workflow performs formatting and configuration validation. It does not authenticate to AWS, generate a deployment plan, or apply infrastructure changes.

For production deployments:

* Use a protected deployment environment.
* Require approval before applying changes.
* Use short-lived credentials or workload identity federation.
* Restrict workflow permissions.
* Review saved plan artifacts securely.
* Separate validation and deployment responsibilities.

# 🗁 Use Terraform Plan in CI/CD

A planning workflow should initialize the configured backend and authenticate to the provider.

A typical command sequence is:

```bash
terraform init
terraform fmt -check -recursive
terraform validate
terraform plan -out=tfplan
terraform show tfplan
```

For production, protect the plan artifact because it can contain sensitive values.

Apply the reviewed saved plan:

```bash
terraform apply tfplan
```

The planning and applying stages should use compatible configuration, provider versions, backend state, and execution identity.

# 🗁 Understand Terraform Security

Terraform security involves more than protecting configuration files.

Important areas include:

* Provider authentication.
* State-file access.
* Secret handling.
* Remote backend permissions.
* CI/CD identity.
* Resource configuration.
* Provider version management.
* Infrastructure policy enforcement.

Recommended controls:

* Apply least-privilege IAM permissions.
* Encrypt remote state.
* Restrict access to state and plan files.
* Use state locking.
* Avoid hardcoded secrets.
* Prefer short-lived credentials.
* Review infrastructure plans.
* Use trusted provider sources.
* Pin and review provider versions.
* Scan Terraform configuration for security issues.
* Protect production deployment workflows.

# 🗁 Common Terraform Mistakes

**Skipping initialization**

Terraform cannot use required providers or backends until the working directory is initialized.

Run:

```bash
terraform init
```

**Applying without reviewing the plan**

Unreviewed changes can destroy resources or introduce downtime.

Run:

```bash
terraform plan
```

Review the output before applying.

**Committing state files**

State may contain sensitive infrastructure information.

Exclude local state from version control and use a protected remote backend for shared environments.

**Hardcoding credentials**

Credentials in source files can leak through Git history, logs, and artifacts.

Use provider credential chains or a secure identity mechanism.

**Ignoring the lock file**

Without a committed lock file, different environments may select different provider versions.

Commit `.terraform.lock.hcl`.

**Using one state for unrelated environments**

Shared state increases the risk of accidental cross-environment changes.

Use appropriately isolated state locations.

**Making manual infrastructure changes**

Manual changes create drift and make infrastructure behavior harder to reproduce.

Use Terraform as the normal management interface for Terraform-controlled resources.

**Using broad permissions**

Overly permissive provider identities increase the impact of mistakes and compromised credentials.

Apply least-privilege access controls.

**Destroying critical resources accidentally**

Review destructive actions and use lifecycle protections for important infrastructure.

# 🗁 Useful Terraform Commands

| Command | Purpose |
|---|---|
| `terraform version` | Display Terraform version |
| `terraform init` | Initialize project |
| `terraform fmt` | Format configuration |
| `terraform fmt -check` | Check formatting |
| `terraform validate` | Validate configuration |
| `terraform providers` | Show provider requirements |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform destroy` | Destroy managed resources |
| `terraform show` | Show current state or plan |
| `terraform output` | Display outputs |
| `terraform state list` | List managed resources |
| `terraform workspace list` | List workspaces |
| `terraform graph` | Generate dependency graph |
| `terraform console` | Evaluate expressions interactively |
| `terraform import` | Import existing resources into state |

# 🗁 Verification Checklist

* [ ] Terraform CLI is installed.
* [ ] Terraform version requirements are configured.
* [ ] Project directory structure is organized.
* [ ] Provider source and version are configured.
* [ ] Cloud credentials work.
* [ ] Input variables are defined.
* [ ] Resource configurations are valid.
* [ ] Local values are used appropriately.
* [ ] Outputs are defined.
* [ ] Terraform initialization succeeds.
* [ ] Configuration formatting succeeds.
* [ ] Terraform validation succeeds.
* [ ] Execution plans are reviewed.
* [ ] Infrastructure is applied successfully.
* [ ] State is stored securely.
* [ ] Remote state and locking are configured where appropriate.
* [ ] Sensitive values are protected.
* [ ] Modules are reusable and documented.
* [ ] Environments use appropriate isolation.
* [ ] CI/CD validation is configured.
* [ ] Production changes require appropriate review.
* [ ] Infrastructure drift is monitored.
* [ ] Critical resources have suitable protection.
* [ ] Destruction plans are reviewed before execution.

# 🗁 Useful References

* [Terraform Official Documentation](https://developer.hashicorp.com/terraform/docs)
* [Terraform Installation](https://developer.hashicorp.com/terraform/install)
* [Terraform CLI Documentation](https://developer.hashicorp.com/terraform/cli)
* [Terraform Language Documentation](https://developer.hashicorp.com/terraform/language)
* [Terraform Providers](https://developer.hashicorp.com/terraform/language/providers)
* [Terraform Modules](https://developer.hashicorp.com/terraform/language/modules)
* [Terraform State](https://developer.hashicorp.com/terraform/language/state)
* [Terraform S3 Backend](https://developer.hashicorp.com/terraform/language/backend/s3)
* [Terraform Best Practices](https://developer.hashicorp.com/terraform/cloud-docs/recommended-practices)
* [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)
