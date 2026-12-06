# Terraform Commands

Terraform is an Infrastructure as Code (IaC) tool developed by HashiCorp. It allows infrastructure to be defined, provisioned, and managed using declarative configuration files.

Terraform supports infrastructure providers such as:

* AWS
* Microsoft Azure
* Google Cloud Platform
* Kubernetes
* Docker
* Cloudflare
* DigitalOcean
* VMware

Terraform commands are used to initialize projects, validate configurations, preview infrastructure changes, provision resources, manage state, and destroy infrastructure.

# 🗁 Installation

Check whether Terraform is installed:

```bash
terraform version
```

Install on Ubuntu using the official HashiCorp repository:

```bash
sudo apt-get update
sudo apt-get install -y gnupg software-properties-common

wget -O- https://apt.releases.hashicorp.com/gpg \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(. /etc/os-release && echo "$VERSION_CODENAME") main" \
  | sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt-get update
sudo apt-get install terraform
```

Install on macOS using Homebrew:

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
```

Install on Windows using winget:

```powershell
winget install Hashicorp.Terraform
```

Verify installation:

```bash
terraform version
```

# 🗁 Terraform Project Structure

A typical Terraform project contains the following files:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── versions.tf
├── terraform.tfvars
├── locals.tf
├── modules/
├── environments/
└── .terraform.lock.hcl
```

| File | Purpose |
|---|---|
| `main.tf` | Main infrastructure resources |
| `variables.tf` | Input variable declarations |
| `outputs.tf` | Output value declarations |
| `providers.tf` | Provider configuration |
| `versions.tf` | Terraform and provider version constraints |
| `terraform.tfvars` | Variable values |
| `locals.tf` | Local value definitions |
| `.terraform.lock.hcl` | Locked provider dependency selections |
| `.terraform/` | Local Terraform initialization data |

Terraform configuration files use the HashiCorp Configuration Language (HCL).

# 🗁 Basic Syntax

```bash
terraform [GLOBAL OPTIONS] COMMAND [OPTIONS]
```

Display available commands:

```bash
terraform
```

Display help:

```bash
terraform -help
```

Display help for a specific command:

```bash
terraform plan -help
```

Display Terraform version:

```bash
terraform version
```

# 🗁 Initializing a Terraform Project

Use `terraform init` to initialize a working directory.

```bash
terraform init
```

This command:

* Initializes the configured backend.
* Downloads required provider plugins.
* Installs referenced modules.
* Creates or updates the dependency lock file.
* Prepares the directory for Terraform operations.

Initialize with backend reconfiguration:

```bash
terraform init -reconfigure
```

Migrate existing state to a newly configured backend:

```bash
terraform init -migrate-state
```

Upgrade provider and module selections within configured version constraints:

```bash
terraform init -upgrade
```

Initialize without prompting for interactive input:

```bash
terraform init -input=false
```

Initialize using a specific backend configuration file:

```bash
terraform init -backend-config=backend.hcl
```

Use backend configuration files carefully. They may contain sensitive configuration values.

# 🗁 Validating Configuration

Use `terraform validate` to check whether configuration files are syntactically valid and internally consistent.

```bash
terraform validate
```

Typical validation checks include:

* HCL syntax.
* Resource argument structure.
* Required resource attributes.
* Variable and output declarations.
* Provider configuration consistency.

Format files before validating:

```bash
terraform fmt
terraform validate
```

Validation does not verify whether infrastructure can actually be created in a remote provider.

# 🗁 Formatting Terraform Files

Use `terraform fmt` to format Terraform configuration files.

Format the current directory:

```bash
terraform fmt
```

Format recursively:

```bash
terraform fmt -recursive
```

Check formatting without modifying files:

```bash
terraform fmt -check
```

Display formatting differences:

```bash
terraform fmt -diff
```

Format a specific file:

```bash
terraform fmt main.tf
```

Format all Terraform files recursively and report modified files:

```bash
terraform fmt -recursive -write=true
```

Formatting is useful in code reviews and automated CI pipelines.

# 🗁 Planning Infrastructure Changes

Use `terraform plan` to preview infrastructure changes before applying them.

```bash
terraform plan
```

Terraform compares the configuration with the current state and remote infrastructure information to calculate the proposed changes.

Save a plan:

```bash
terraform plan -out=tfplan
```

Display a saved plan:

```bash
terraform show tfplan
```

Generate a plan using a variable file:

```bash
terraform plan -var-file=production.tfvars
```

Generate a plan without interactive input:

```bash
terraform plan -input=false
```

Generate a plan targeting a specific resource:

```bash
terraform plan -target=aws_instance.web
```

Resource targeting is intended for exceptional recovery or troubleshooting situations, not routine infrastructure management.

# 🗁 Applying Infrastructure Changes

Use `terraform apply` to create, update, or delete infrastructure according to the configuration.

```bash
terraform apply
```

Terraform normally displays a proposed execution plan and requests confirmation.

Apply a previously saved plan:

```bash
terraform apply tfplan
```

Apply without interactive confirmation:

```bash
terraform apply -auto-approve
```

Apply using a variable file:

```bash
terraform apply -var-file=production.tfvars
```

Apply with a variable supplied directly:

```bash
terraform apply -var="region=ap-south-1"
```

Apply with an environment variable:

```bash
export TF_VAR_region="ap-south-1"
terraform apply
```

Saved plans should be protected because they can contain sensitive information and represent specific infrastructure changes.

# 🗁 Destroying Infrastructure

Use `terraform destroy` to remove resources managed by the current Terraform configuration and state.

```bash
terraform destroy
```

Destroy without interactive confirmation:

```bash
terraform destroy -auto-approve
```

Generate a destruction plan:

```bash
terraform plan -destroy
```

Save a destruction plan:

```bash
terraform plan -destroy -out=destroy.tfplan
```

Apply the saved destruction plan:

```bash
terraform apply destroy.tfplan
```

Destroy a specific resource:

```bash
terraform destroy -target=aws_instance.web
```

Targeted destruction should be used cautiously because dependent resources and infrastructure relationships can make partial destruction difficult to manage.

# 🗁 Terraform State Commands

Terraform state records the relationship between configuration resources and real infrastructure objects.

List resources in the current state:

```bash
terraform state list
```

Show details of a resource:

```bash
terraform state show aws_instance.web
```

Show the complete state:

```bash
terraform show
```

Display state as JSON:

```bash
terraform show -json
```

Move a resource address within state:

```bash
terraform state mv aws_instance.old aws_instance.new
```

Rename a resource address:

```bash
terraform state mv aws_instance.web aws_instance.application
```

Remove a resource from state without destroying the actual infrastructure:

```bash
terraform state rm aws_instance.web
```

Import an existing infrastructure object into state:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

Pull the current state from the configured backend:

```bash
terraform state pull
```

Push a local state file to the configured backend:

```bash
terraform state push terraform.tfstate
```

State manipulation commands can affect infrastructure management significantly. Back up state and verify resource addresses before making changes.

# 🗁 Importing Existing Infrastructure

Terraform can manage infrastructure that was created outside Terraform.

Declare the corresponding resource in configuration:

```hcl
resource "aws_instance" "web" {
  # Define the required resource configuration.
}
```

Import an existing resource:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

Import blocks provide a declarative alternative:

```hcl
import {
  to = aws_instance.web
  id = "i-0123456789abcdef0"
}
```

Generate configuration for supported import workflows:

```bash
terraform plan -generate-config-out=generated.tf
```

Review generated configuration carefully before applying it.

Importing associates an existing object with a Terraform resource address. It does not automatically guarantee that the configuration fully represents the object's current settings.

# 🗁 Managing Workspaces

Terraform workspaces provide separate state instances for a configuration.

List workspaces:

```bash
terraform workspace list
```

Show the current workspace:

```bash
terraform workspace show
```

Create a workspace:

```bash
terraform workspace new development
```

Switch workspaces:

```bash
terraform workspace select development
```

Create and switch to a workspace:

```bash
terraform workspace new staging
```

Delete a workspace:

```bash
terraform workspace delete staging
```

Select a workspace and create it if it does not exist:

```bash
terraform workspace select -or-create production
```

The default workspace is named `default`.

Workspaces are useful for separate state instances but are not a complete replacement for environment isolation. Separate configurations, backends, credentials, and access controls may be more appropriate for production environments.

# 🗁 Managing Variables

List declared variables:

```bash
terraform console
```

Set a variable directly:

```bash
terraform plan -var="region=us-east-1"
```

Load variables from a file:

```bash
terraform plan -var-file=development.tfvars
```

Use multiple variable files:

```bash
terraform plan \
  -var-file=common.tfvars \
  -var-file=production.tfvars
```

Set variables through environment variables:

```bash
export TF_VAR_region="us-east-1"
export TF_VAR_environment="production"

terraform plan
```

Unset a variable:

```bash
unset TF_VAR_region
```

Terraform variable values can be supplied through several mechanisms. Explicit command-line values and later variable files can override earlier values according to Terraform's variable precedence rules.

# 🗁 Terraform Console

Use `terraform console` to evaluate Terraform expressions interactively.

```bash
terraform console
```

Evaluate a simple expression:

```hcl
1 + 2
```

Evaluate a string:

```hcl
"Hello Terraform"
```

Inspect a variable:

```hcl
var.region
```

Evaluate a local value:

```hcl
local.environment
```

Evaluate a function:

```hcl
upper("production")
```

Exit the console:

```text
exit
```

Run an expression without entering interactive mode:

```bash
echo 'upper("terraform")' | terraform console
```

The console is particularly useful for testing expressions, functions, and complex variable transformations.

# 🗁 Working with Outputs

Use `terraform output` to display declared output values.

Display all outputs:

```bash
terraform output
```

Display a specific output:

```bash
terraform output instance_ip
```

Display output as JSON:

```bash
terraform output -json
```

Display a sensitive output:

```bash
terraform output -raw database_password
```

Use raw output for machine-readable string values:

```bash
terraform output -raw instance_ip
```

Output values marked sensitive are normally redacted in standard output. The `-raw` and `-json` options can expose sensitive values, so handle their results carefully.

# 🗁 Working with Providers

Providers allow Terraform to communicate with infrastructure platforms and services.

Example provider configuration:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

Initialize provider plugins:

```bash
terraform init
```

Upgrade provider selections within configured constraints:

```bash
terraform init -upgrade
```

Inspect provider requirements:

```bash
terraform providers
```

The exact provider version should be selected according to project compatibility requirements. The example version constraint is illustrative; verify the current provider release before using it in a new project.

# 🗁 Managing Modules

Terraform modules allow reusable infrastructure configurations.

Initialize module dependencies:

```bash
terraform init
```

Inspect module and provider dependencies:

```bash
terraform providers
```

Example module configuration:

```hcl
module "network" {
  source = "./modules/network"

  environment = "production"
  cidr_block  = "10.0.0.0/16"
}
```

Use a module from a Git repository:

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=v1.0.0"
}
```

Use a registry module:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"

  name = "production-vpc"
}
```

Initialize or update module dependencies:

```bash
terraform init -upgrade
```

Pin module versions in production to avoid unexpected changes.

# 🗁 Working with Data Sources

Data sources allow Terraform to read information about existing infrastructure.

Example:

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true

  owners = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}
```

Reference the data source:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

Inspect resulting values:

```bash
terraform console
```

```hcl
data.aws_ami.ubuntu.id
```

Data sources are generally evaluated during planning, although some values may be deferred until apply when dependencies are not yet known.

# 🗁 Managing Dependencies

Terraform automatically builds a dependency graph from resource references.

Inspect the dependency graph:

```bash
terraform graph
```

Generate a graph image using Graphviz:

```bash
terraform graph | dot -Tsvg > graph.svg
```

Create an explicit dependency:

```hcl
resource "aws_instance" "web" {
  depends_on = [
    aws_security_group.web
  ]
}
```

Explicit dependencies should only be added when Terraform cannot infer the required relationship from resource references.

# 🗁 Managing Locks

Terraform uses state locking when supported by the configured backend to prevent concurrent operations from modifying the same state.

Force-unlock a state lock:

```bash
terraform force-unlock LOCK_ID
```

Force-unlock without confirmation:

```bash
terraform force-unlock -force LOCK_ID
```

Use force-unlock only when the lock is confirmed to be stale and the original operation is no longer running. Removing an active lock can allow conflicting state operations.

# 🗁 Working with Backend Configuration

A backend determines where Terraform stores state and how state operations are managed.

Inspect backend configuration in the Terraform files:

```bash
grep -R "backend" -n .
```

Initialize with a backend configuration file:

```bash
terraform init -backend-config=backend.hcl
```

Reconfigure the backend:

```bash
terraform init -reconfigure
```

Migrate state to a different backend:

```bash
terraform init -migrate-state
```

Backend configuration example for an S3 backend:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Backend options and capabilities depend on the Terraform and backend versions in use. Configure appropriate access permissions, encryption, and state locking.

# 🗁 Working with Saved Plans

Generate a saved execution plan:

```bash
terraform plan -out=tfplan
```

Inspect the saved plan:

```bash
terraform show tfplan
```

Inspect a saved plan in JSON:

```bash
terraform show -json tfplan
```

Apply the saved plan:

```bash
terraform apply tfplan
```

Remove the saved plan:

```bash
rm -f tfplan
```

Saved plans can contain sensitive data and should be stored securely. They may become stale if the underlying infrastructure or state changes.

# 🗁 Terraform Environment Variables

Terraform supports environment variables for controlling CLI behavior and supplying input values.

| Variable | Purpose |
|---|---|
| `TF_LOG` | Enables Terraform logging |
| `TF_LOG_PATH` | Specifies a log output file |
| `TF_INPUT` | Controls interactive input |
| `TF_VAR_name` | Supplies an input variable |
| `TF_CLI_ARGS` | Supplies additional CLI arguments |
| `TF_CLI_ARGS_plan` | Supplies arguments specifically to `plan` |
| `TF_DATA_DIR` | Changes the local data directory |
| `TF_WORKSPACE` | Selects a workspace |
| `TF_IN_AUTOMATION` | Indicates an automation environment |
| `TF_PLUGIN_CACHE_DIR` | Configures a provider plugin cache directory |

Enable debug logging:

```bash
export TF_LOG=DEBUG
terraform plan
```

Save logs to a file:

```bash
export TF_LOG=TRACE
export TF_LOG_PATH=terraform-debug.log

terraform plan
```

Disable logging:

```bash
unset TF_LOG
unset TF_LOG_PATH
```

Disable interactive input:

```bash
export TF_INPUT=0
```

Mark automation execution:

```bash
export TF_IN_AUTOMATION=1
```

Terraform logs may expose sensitive information. Protect log files and avoid enabling verbose logging unnecessarily in shared CI environments.

# 🗁 Terraform CLI Configuration

Terraform CLI configuration is commonly stored in:

Linux and macOS:

```text
~/.terraformrc
```

Windows:

```text
%APPDATA%\terraform.rc
```

Example provider plugin cache configuration:

```hcl
plugin_cache_dir = "$HOME/.terraform.d/plugin-cache"
```

Create the cache directory:

```bash
mkdir -p ~/.terraform.d/plugin-cache
```

The CLI configuration file is separate from the Terraform project configuration.

# 🗁 Working with Terraform in CI/CD

Terraform is frequently integrated into automated infrastructure pipelines.

Format check:

```bash
terraform fmt -check -recursive
```

Initialize:

```bash
terraform init -input=false
```

Validate:

```bash
terraform validate
```

Generate a plan:

```bash
terraform plan -input=false -out=tfplan
```

Apply the saved plan:

```bash
terraform apply -input=false tfplan
```

A typical pipeline:

```mermaid
flowchart TD
    A["Commit Terraform Configuration"] --> B["Initialize"]
    B --> C["Format Check"]
    C --> D["Validate"]
    D --> E["Generate Plan"]
    E --> F["Review Plan"]
    F --> G{"Approved?"}
    G -->|Yes| H["Apply Saved Plan"]
    G -->|No| I["Revise Configuration"]
    I --> B
    H --> J["Verify Infrastructure"]
```

Recommended pipeline practices:

* Pin Terraform and provider versions.
* Use remote state with locking.
* Run formatting and validation checks.
* Review plans before applying changes.
* Use short-lived or workload-based credentials where supported.
* Protect state files and plan artifacts.
* Separate development, staging, and production environments.
* Require approval for production changes.
* Avoid storing secrets directly in configuration files.

# 🗁 Terraform Command Reference

| Command | Purpose |
|---|---|
| `terraform version` | Display Terraform version |
| `terraform -help` | Display help |
| `terraform init` | Initialize a working directory |
| `terraform fmt` | Format configuration files |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Apply infrastructure changes |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform show` | Display state or plan information |
| `terraform output` | Display output values |
| `terraform console` | Evaluate expressions |
| `terraform providers` | Display provider requirements |
| `terraform graph` | Generate dependency graph |
| `terraform import` | Import existing infrastructure into state |
| `terraform state list` | List state resources |
| `terraform state show` | Show resource state |
| `terraform state mv` | Move resource addresses |
| `terraform state rm` | Remove resource from state |
| `terraform state pull` | Pull remote state |
| `terraform state push` | Push local state |
| `terraform workspace list` | List workspaces |
| `terraform workspace show` | Show current workspace |
| `terraform workspace new` | Create workspace |
| `terraform workspace select` | Select workspace |
| `terraform workspace delete` | Delete workspace |
| `terraform force-unlock` | Remove a stale state lock |

# 🗁 Common Troubleshooting

**Terraform command not found**

Check the installation:

```bash
terraform version
```

Check the executable location:

```bash
which terraform
```

On Windows:

```powershell
where.exe terraform
```

**Provider initialization failure**

Reinitialize the project:

```bash
terraform init
```

Upgrade provider selections when appropriate:

```bash
terraform init -upgrade
```

Check network connectivity, provider source addresses, version constraints, and registry availability.

**Configuration formatting problems**

Run:

```bash
terraform fmt -recursive
```

**Configuration validation errors**

Run:

```bash
terraform validate
```

Inspect the reported file, line, and configuration argument.

**Provider authentication failure**

Verify the credentials and provider authentication configuration.

For AWS CLI credentials:

```bash
aws sts get-caller-identity
```

For Azure CLI:

```bash
az account show
```

For Google Cloud CLI:

```bash
gcloud auth list
```

**State lock errors**

Check whether another Terraform operation is still running. Do not force-unlock an active operation.

**Resource drift**

Generate a fresh plan:

```bash
terraform plan
```

Review differences between the declared configuration, state, and actual infrastructure.

**Unexpected infrastructure changes**

Generate and inspect a saved plan:

```bash
terraform plan -out=tfplan
terraform show tfplan
```

Do not apply changes until the proposed actions are understood.

# 🗁 Best Practices

* Use version control for Terraform configuration.
* Keep Terraform and provider versions controlled.
* Commit `.terraform.lock.hcl` to version control.
* Do not commit state files containing infrastructure data.
* Use remote state for collaborative projects.
* Enable state locking where supported.
* Encrypt state at rest and in transit.
* Use separate credentials and access policies for environments.
* Store secrets in an appropriate secrets manager.
* Use variables instead of hardcoding environment-specific values.
* Organize reusable configurations into modules.
* Run `terraform fmt` and `terraform validate` before committing.
* Review every production execution plan.
* Prefer saved plans for controlled deployment workflows.
* Avoid unnecessary use of `-target`.
* Back up state before state manipulation.
* Avoid using `-auto-approve` for unreviewed production changes.
* Use least-privilege permissions for infrastructure credentials.
* Monitor infrastructure changes through provider audit logs.
* Test configuration changes in non-production environments first.

# 🗁 Official Documentation

* Terraform documentation: <https://developer.hashicorp.com/terraform/docs>
* Terraform CLI commands: <https://developer.hashicorp.com/terraform/cli/commands>
* Terraform language documentation: <https://developer.hashicorp.com/terraform/language>
* Terraform providers: <https://developer.hashicorp.com/terraform/language/providers>
* Terraform modules: <https://developer.hashicorp.com/terraform/language/modules>
* Terraform state: <https://developer.hashicorp.com/terraform/language/state>
* Terraform backends: <https://developer.hashicorp.com/terraform/language/backend>
* Terraform installation: <https://developer.hashicorp.com/terraform/install>
