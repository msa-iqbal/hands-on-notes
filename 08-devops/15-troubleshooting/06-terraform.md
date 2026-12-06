# Terraform Troubleshooting

Terraform troubleshooting is the process of diagnosing and resolving problems that occur while managing infrastructure through Terraform configuration, providers, state files, modules, and execution workflows.

Terraform uses declarative configuration to describe the desired infrastructure state. It compares that configuration with the recorded state and the actual infrastructure to determine which changes are required.

Problems can occur during initialization, validation, planning, applying, importing, or destroying resources.

Common Terraform issues include:

* Invalid HCL syntax.
* Missing or incompatible providers.
* Provider authentication failures.
* Incorrect resource configuration.
* Missing variables.
* Module initialization errors.
* State file inconsistencies.
* State locking failures.
* Resource dependency problems.
* API rate limits.
* Infrastructure drift.
* Failed resource creation or deletion.
* Incorrect backend configuration.
* Permission and network errors.

A reliable troubleshooting process begins by identifying the failing Terraform operation and inspecting its diagnostic output before modifying configuration or state.

# 🗁 Understanding Terraform Execution

A typical Terraform workflow is:

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["terraform init"]
    B --> C["terraform validate"]
    C --> D["terraform plan"]
    D --> E{"Plan Approved?"}
    E -->|No| F["Review or Correct Configuration"]
    F --> C
    E -->|Yes| G["terraform apply"]
    G --> H["Provider API Operations"]
    H --> I["Infrastructure Changes"]
    I --> J["Update Terraform State"]
```

Each stage has distinct failure modes.

| Command | Common failure |
|---|---|
| `terraform init` | Provider or backend initialization |
| `terraform validate` | Configuration syntax or type errors |
| `terraform plan` | Provider authentication or resource evaluation |
| `terraform apply` | API errors or resource creation failures |
| `terraform destroy` | Dependency or deletion failures |
| `terraform import` | Incorrect resource identifier or address |
| `terraform refresh` | Provider access or infrastructure discovery issues |

# 🗁 Initial Diagnostic Commands

Start by checking the Terraform version:

```bash
terraform version
```

Inspect the working directory:

```bash
pwd
ls -la
```

Format configuration files:

```bash
terraform fmt -recursive
```

Validate configuration:

```bash
terraform validate
```

Inspect the current workspace:

```bash
terraform workspace show
```

Inspect providers and modules:

```bash
terraform providers
```

Generate a plan:

```bash
terraform plan
```

Inspect the state:

```bash
terraform state list
```

These commands help identify configuration problems before making infrastructure changes.

# 🗁 Troubleshooting Initialization Failures

The `terraform init` command initializes a Terraform working directory.

It downloads required providers and modules and configures the backend.

Common initialization problems include:

* Provider registry unavailable.
* Incorrect provider source.
* Unsupported provider version.
* Invalid backend configuration.
* Authentication failure.
* Network connectivity problems.
* Module source unavailable.
* Incompatible Terraform version.

Run initialization:

```bash
terraform init
```

Upgrade provider and module selections within configured constraints:

```bash
terraform init -upgrade
```

Reconfigure the backend when its configuration has intentionally changed:

```bash
terraform init -reconfigure
```

For a backend migration, use:

```bash
terraform init -migrate-state
```

Use `-migrate-state` only when intentionally migrating existing state to a new backend.

Inspect the provider requirements:

```hcl
terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

Check that the provider source and version constraints are correct.

Do not delete `.terraform.lock.hcl` merely to resolve an initialization failure. The lockfile helps maintain consistent provider selections across environments.

# 🗁 Troubleshooting Configuration Validation Errors

Terraform configuration is written in HashiCorp Configuration Language (HCL).

Invalid syntax, unsupported arguments, incorrect types, and missing required attributes can prevent Terraform from validating or planning infrastructure.

Typical error:

```text
Error: Unsupported argument

An argument named "invalid_argument" is not expected here.
```

Check formatting:

```bash
terraform fmt -check -recursive
```

Validate configuration:

```bash
terraform validate
```

Inspect configuration files:

```bash
find . -name "*.tf" -type f
```

Common causes include:

* Missing braces.
* Incorrect block nesting.
* Invalid attribute names.
* Incorrect resource types.
* Invalid variable types.
* Missing required attributes.
* Incorrect interpolation syntax.

Example:

Incorrect:

```hcl
resource "aws_instance" "web" {
  instance_type = "t3.micro"
  invalid_argument = true
}
```

Correct configuration should contain only attributes supported by the selected provider resource schema.

# 🗁 Troubleshooting Provider Errors

Terraform providers communicate with external platforms such as cloud providers, DNS services, and infrastructure APIs.

Provider failures may result from:

* Incorrect provider configuration.
* Unsupported provider versions.
* Invalid credentials.
* Expired credentials.
* Missing permissions.
* Incorrect region or endpoint.
* API service unavailability.
* Network connectivity issues.

Example AWS provider configuration:

```hcl
provider "aws" {
  region = "ap-southeast-1"
}
```

Verify AWS identity:

```bash
aws sts get-caller-identity
```

Check the active AWS region:

```bash
aws configure get region
```

For other cloud providers, use their corresponding authentication and identity commands.

Recommended practices:

* Use environment-based credentials or workload identity federation.
* Avoid hardcoding credentials in `.tf` files.
* Use least-privilege permissions.
* Verify provider version compatibility.
* Check provider API availability.
* Confirm that the selected account and region are correct.

# 🗁 Troubleshooting Authentication and Authorization

Authentication identifies the user or service account making an API request.

Authorization determines whether that identity has permission to perform the requested operation.

Typical errors:

```text
Error: AccessDenied
```

```text
Error: Unauthorized
```

```text
Error: InvalidClientTokenId
```

Investigate:

* Credential validity.
* Credential expiration.
* Active account or subscription.
* IAM role or service principal.
* Resource-level permissions.
* Required API permissions.
* Organization policies.
* Region restrictions.

For AWS:

```bash
aws sts get-caller-identity
```

For Azure:

```bash
az account show
```

For Google Cloud:

```bash
gcloud auth list
```

Ensure the identity used by Terraform has the permissions required for both reading and modifying the target resources.

# 🗁 Troubleshooting Variable Errors

Terraform variables allow configuration values to be supplied externally.

Missing or incorrectly typed variables can prevent Terraform from evaluating the configuration.

Typical error:

```text
Error: No value for required variable
```

Declare variables with appropriate types:

```hcl
variable "instance_type" {
  description = "Compute instance type"
  type        = string
  default     = "t3.micro"
}
```

Supply values through a variable file:

```hcl
instance_type = "t3.small"
```

Run Terraform with the variable file:

```bash
terraform plan -var-file="production.tfvars"
```

Inspect declared variables:

```bash
terraform console
```

Check:

* Variable names.
* Variable types.
* Required values.
* Default values.
* Variable file paths.
* Environment variable names.
* Sensitive value handling.

Terraform automatically loads certain variable files, including `terraform.tfvars` and `*.auto.tfvars`.

Environment variables can also provide input:

```bash
export TF_VAR_instance_type="t3.small"
```

Avoid committing sensitive variable values to source control.

# 🗁 Troubleshooting Data Sources

Data sources allow Terraform to read information about existing infrastructure.

A data source failure may occur because:

* The referenced resource does not exist.
* The lookup identifier is incorrect.
* The provider lacks read permissions.
* The resource is in another region.
* The resource is not yet available.
* The data source filters are incorrect.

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

Inspect the plan:

```bash
terraform plan
```

Use the console to evaluate expressions:

```bash
terraform console
```

For a data source:

```hcl
data.aws_ami.ubuntu.id
```

Verify that the query matches an existing resource and that the provider identity has sufficient read permissions.

# 🗁 Troubleshooting Resource Creation Failures

Resource creation failures generally occur when Terraform sends an API request that the target infrastructure platform cannot complete.

Common causes:

* Invalid resource configuration.
* Quota or service limits.
* Missing dependencies.
* Unsupported instance or machine types.
* Insufficient permissions.
* Invalid network configuration.
* Duplicate resource names.
* Region or availability restrictions.

Typical error:

```text
Error: Error launching source instance:
InvalidParameterValue
```

Start with a plan:

```bash
terraform plan
```

Inspect the affected resource:

```bash
terraform state show aws_instance.web
```

Check provider API errors and platform-side resource limits.

For AWS, inspect relevant service quotas:

```bash
aws service-quotas list-service-quotas --service-code ec2
```

Possible resolutions:

* Correct invalid attributes.
* Select a supported resource type.
* Increase service quotas when appropriate.
* Resolve missing dependencies.
* Correct permissions.
* Select an available region or zone.

# 🗁 Troubleshooting Dependency Errors

Terraform builds a dependency graph to determine the correct order of resource operations.

Dependencies may be explicit or inferred through resource references.

Typical error:

```text
Error: Cycle:
resource_a, resource_b
```

A dependency cycle means Terraform cannot determine a valid execution order because resources depend on each other.

Example:

```hcl
resource "example_resource" "first" {
  name = example_resource.second.name
}

resource "example_resource" "second" {
  name = example_resource.first.name
}
```

This creates a circular dependency.

Inspect dependencies:

```bash
terraform graph
```

Generate a graph image using Graphviz:

```bash
terraform graph | dot -Tpng -o dependency-graph.png
```

Possible resolutions:

* Remove unnecessary references.
* Separate resources into independent stages.
* Introduce an intermediate resource.
* Reconsider resource ownership and architecture.
* Use `depends_on` only for dependencies Terraform cannot infer.

Explicit dependencies should not be used to conceal an underlying architectural cycle.

# 🗁 Troubleshooting Infrastructure Drift

Infrastructure drift occurs when actual infrastructure changes outside Terraform or otherwise becomes inconsistent with the recorded configuration and state.

Examples:

* A cloud administrator manually changes an instance type.
* A resource is deleted from the cloud console.
* A security group rule is modified manually.
* An external automation tool changes resource attributes.

Inspect the plan:

```bash
terraform plan
```

Terraform compares the configuration, state, and available remote infrastructure information to determine required actions.

Possible outcomes:

* Terraform proposes an update.
* Terraform proposes resource replacement.
* Terraform detects a resource that no longer exists.
* Terraform detects configuration changes.
* Terraform identifies externally modified attributes.

For an existing state, inspect the resource:

```bash
terraform state show aws_instance.web
```

Possible resolutions:

* Update configuration to match the intended infrastructure.
* Apply Terraform changes to restore the desired state.
* Import an existing resource when it should be managed by Terraform.
* Use `ignore_changes` only for intentionally externally managed attributes.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"

  lifecycle {
    ignore_changes = [
      tags["LastModifiedBy"]
    ]
  }
}
```

Do not ignore important infrastructure attributes merely to eliminate plan differences.

# 🗁 Troubleshooting Terraform State Errors

Terraform state maps configuration resource addresses to real infrastructure objects.

State contains important information such as resource identifiers and tracked attributes.

State problems can affect every subsequent Terraform operation.

Common causes:

* Corrupted state file.
* Incorrect resource mapping.
* Manual state modification.
* Missing state.
* Concurrent operations.
* Incorrect workspace.
* Backend connectivity problems.
* Failed resource operations.

Inspect tracked resources:

```bash
terraform state list
```

Inspect an individual resource:

```bash
terraform state show aws_instance.web
```

Pull remote state for inspection:

```bash
terraform state pull
```

Before state operations, ensure an appropriate backup exists.

Create a backup:

```bash
terraform state pull > terraform-state-backup.json
```

Protect this backup because state files may contain sensitive information.

Important rules:

* Never edit remote state directly without a supported procedure.
* Do not delete state to fix an ordinary configuration problem.
* Avoid concurrent state modifications.
* Use remote state locking.
* Verify the workspace and backend before applying changes.

# 🗁 Troubleshooting State Locking Failures

Terraform state locking prevents multiple operations from modifying the same state simultaneously when the backend supports locking.

Typical error:

```text
Error acquiring the state lock

Error message: ConditionalCheckFailedException
```

Common causes:

* Another Terraform operation is running.
* A previous operation terminated unexpectedly.
* The backend lock was not released.
* Backend permissions are insufficient.
* The locking service is unavailable.

Investigate the lock information shown in the error.

Verify whether another Terraform process is active.

Do not force-unlock while another operation may still be modifying the state.

When a stale lock is confirmed, use the lock ID reported by Terraform:

```bash
terraform force-unlock LOCK_ID
```

Force-unlock should only be used after verifying that the lock is stale and no active operation owns it.

For team environments, use a backend with reliable state locking and restrict state access to authorized users.

# 🗁 Troubleshooting Remote Backend Errors

Remote backends store Terraform state outside the local working directory.

Examples include:

* Amazon S3.
* Azure Blob Storage.
* Google Cloud Storage.
* HCP Terraform.

Backend failures may occur because of:

* Incorrect backend configuration.
* Invalid credentials.
* Missing storage permissions.
* Network connectivity issues.
* Incorrect bucket or container names.
* State locking failures.
* Backend migration problems.

Example S3 backend:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/network/terraform.tfstate"
    region       = "ap-southeast-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Backend configuration must match the actual storage resources and access policies.

Check:

* Storage bucket or container existence.
* Object read and write permissions.
* Encryption requirements.
* Locking support and permissions.
* Backend region.
* Credential configuration.

Do not assume that successfully initializing a backend means that every subsequent state operation will succeed.

# 🗁 Troubleshooting Module Errors

Terraform modules organize infrastructure into reusable configuration units.

Module failures may occur because:

* The source path is incorrect.
* The remote repository is unavailable.
* A required module input is missing.
* An incompatible module version is selected.
* Module outputs do not match expected types.
* Module dependencies are incorrect.

Example module:

```hcl
module "network" {
  source  = "./modules/network"
  version = null

  vpc_cidr = "10.0.0.0/16"
}
```

For local modules, the `version` argument should not be specified. For registry modules, a version constraint can be used.

Example registry module:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "production-vpc"
  cidr = "10.0.0.0/16"
}
```

Reinitialize modules:

```bash
terraform init
```

Inspect module requirements:

```bash
terraform providers
```

Verify the module source, version, required variables, and declared outputs.

# 🗁 Troubleshooting Resource Replacement

Terraform sometimes proposes destroying and recreating a resource instead of updating it in place.

A replacement may be required when an attribute is immutable or when the provider defines a change as requiring recreation.

Inspect the plan:

```bash
terraform plan
```

A replacement is indicated by the `-/+` action symbol.

Example:

```text
-/+ resource "example_resource" "server" {
      ~ immutable_attribute = "old" -> "new" # forces replacement
  }
```

Investigate:

* Which attribute forces replacement.
* Whether the resource supports in-place updates.
* Whether dependent resources will be affected.
* Whether replacement causes downtime.
* Whether data could be lost.
* Whether the new resource can coexist with the old one.

Lifecycle configuration:

```hcl
resource "example_resource" "server" {
  name = "application-server"

  lifecycle {
    create_before_destroy = true
  }
}
```

`create_before_destroy` requests creation of the replacement before destruction of the old resource when supported by the resource and dependency graph.

It does not guarantee zero downtime or eliminate naming and capacity constraints.

Review destructive plans carefully before applying them.

# 🗁 Troubleshooting Import Errors

Terraform import associates an existing infrastructure object with a Terraform resource address.

Import failures may occur because:

* The resource identifier is incorrect.
* The provider cannot find the resource.
* The resource belongs to another account or region.
* The Terraform resource address is incorrect.
* The user lacks read permissions.
* The resource is already managed by another state.

Example:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

Verify the resource address:

```bash
terraform state list
```

Inspect the imported resource:

```bash
terraform state show aws_instance.web
```

After import, write configuration that accurately represents the existing resource.

Run:

```bash
terraform plan
```

The objective is to reconcile configuration and state without unintentionally replacing or modifying the imported infrastructure.

# 🗁 Troubleshooting Destroy Failures

Destroy operations remove infrastructure managed by Terraform.

Failures may occur because:

* Resources are still in use.
* Deletion permissions are missing.
* Dependencies prevent removal.
* Resources have deletion protection.
* The resource was modified externally.
* The provider API is unavailable.
* State no longer matches remote infrastructure.

Inspect the proposed changes:

```bash
terraform plan -destroy
```

Execute destruction only after reviewing the consequences:

```bash
terraform destroy
```

For a particular resource:

```bash
terraform destroy -target=aws_instance.web
```

Targeted operations are intended for exceptional situations, not as a routine replacement for normal dependency management.

Check:

* Resource dependencies.
* Deletion protection settings.
* Retained data requirements.
* Backup requirements.
* Provider permissions.
* State consistency.

Never remove critical infrastructure simply to clear a Terraform error.

# 🗁 Troubleshooting Provider Rate Limits

Cloud providers often enforce API request limits.

Terraform may generate multiple API calls concurrently, causing throttling.

Typical error:

```text
Throttling: Rate exceeded
```

Possible causes:

* Too many concurrent operations.
* Large infrastructure changes.
* Provider API restrictions.
* Multiple Terraform processes.
* Cloud service limits.

Reduce parallelism when necessary:

```bash
terraform apply -parallelism=5
```

The default Terraform parallelism is generally 10.

Other possible resolutions:

* Retry transient failures.
* Reduce unnecessary data source lookups.
* Split very large operations into manageable stages.
* Coordinate concurrent automation.
* Follow provider retry and backoff behavior.
* Request quota adjustments where appropriate.

Reducing parallelism can improve reliability but may increase deployment time.

# 🗁 Troubleshooting Terraform Expressions

Terraform expressions calculate values using variables, resource attributes, functions, and operators.

Expression errors may result from:

* Incorrect types.
* Invalid indexing.
* Null values.
* Missing object attributes.
* Invalid function arguments.
* Incorrect conditional expressions.

Use the console:

```bash
terraform console
```

Example expressions:

```hcl
var.environment
```

```hcl
length(var.subnet_cidrs)
```

```hcl
upper(var.environment)
```

```hcl
lookup(var.tags, "Environment", "development")
```

Check that expressions return the expected values and types.

For conditional expressions:

```hcl
instance_type = var.environment == "production" ? "t3.large" : "t3.micro"
```

Ensure both conditional branches produce compatible types.

# 🗁 Troubleshooting Sensitive Data Exposure

Terraform state and plan files can contain sensitive information.

Marking a variable as sensitive changes how Terraform displays it, but does not necessarily prevent the value from being stored in state or plan files.

Example:

```hcl
variable "database_password" {
  type      = string
  sensitive = true
}
```

Recommended practices:

* Use remote state with access controls.
* Enable encryption at rest.
* Restrict access to state and plan files.
* Avoid printing sensitive values in outputs.
* Never commit state or plan files containing secrets.
* Protect CI/CD artifacts.
* Use secret-management systems for credentials.

Add appropriate files to `.gitignore`:

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars
*.auto.tfvars
crash.log
```

Do not treat `.gitignore` as a replacement for protecting already committed sensitive files.

# 🗁 Terraform Debugging and Logging

Terraform provides detailed logging through environment variables.

Enable debug logging:

```bash
export TF_LOG=DEBUG
terraform plan
```

Available log levels include:

* `TRACE`
* `DEBUG`
* `INFO`
* `WARN`
* `ERROR`

Write logs to a file:

```bash
export TF_LOG=DEBUG
export TF_LOG_PATH=terraform-debug.log

terraform plan
```

Disable logging afterward:

```bash
unset TF_LOG
unset TF_LOG_PATH
```

Debug logs may contain sensitive configuration details, provider responses, and infrastructure metadata. Protect them accordingly.

For detailed provider diagnostics, use the appropriate provider-specific logging options when available.

# 🗁 Terraform Troubleshooting Workflow

```mermaid
flowchart TD
    A["Terraform Operation Fails"] --> B["Identify Failed Command"]
    B --> C["Read Diagnostic Output"]
    C --> D{"Failure Category?"}
    D -->|Initialization| E["Inspect Backend and Providers"]
    D -->|Validation| F["Check HCL and Types"]
    D -->|Plan| G["Inspect Variables and Data Sources"]
    D -->|Apply| H["Inspect API and Resource Errors"]
    D -->|State| I["Check Backend, Lock, and State"]
    D -->|Destroy| J["Inspect Dependencies and Protection"]
    E --> K["Identify Root Cause"]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L["Apply Targeted Correction"]
    L --> M["Validate Configuration"]
    M --> N["Generate New Plan"]
    N --> O{"Plan Expected?"}
    O -->|No| C
    O -->|Yes| P["Review and Apply"]
    P --> Q["Verify Infrastructure"]
```

# 🗁 Practical Troubleshooting Scenarios

**Scenario 1: Terraform initialization fails**

Symptoms:

```text
Error: Failed to query available provider packages
```

Investigation:

```bash
terraform version
terraform providers
terraform init
```

Possible resolution:

* Verify network connectivity.
* Check provider source.
* Correct version constraints.
* Verify registry availability.
* Inspect proxy configuration.
* Reinitialize after correcting the issue.

**Scenario 2: Terraform reports an authentication error**

Symptoms:

```text
Error: No valid credential sources found
```

Investigation:

```bash
aws sts get-caller-identity
aws configure get region
```

Possible resolution:

* Configure the correct identity.
* Renew expired credentials.
* Verify IAM permissions.
* Confirm account and region selection.
* Prefer short-lived credentials for automation.

**Scenario 3: Terraform detects infrastructure drift**

Symptoms:

Terraform proposes an unexpected resource update or replacement.

Investigation:

```bash
terraform plan
terraform state list
terraform state show aws_instance.web
```

Possible resolution:

* Identify the external change.
* Decide whether it is intentional.
* Update configuration or apply the desired state.
* Import unmanaged resources where appropriate.
* Avoid ignoring important differences.

**Scenario 4: Terraform cannot acquire the state lock**

Symptoms:

```text
Error acquiring the state lock
```

Investigation:

* Inspect lock metadata.
* Identify other running Terraform processes.
* Check backend access.
* Confirm whether the lock is stale.

Possible resolution:

* Wait for the active operation.
* Restore backend connectivity.
* Force-unlock only after verifying that no active operation owns the lock.

**Scenario 5: Terraform proposes destroying a production resource**

Symptoms:

```text
-/+ resource "aws_instance" "web"
```

Investigation:

```bash
terraform plan
terraform state show aws_instance.web
```

Possible resolution:

* Identify the attribute forcing replacement.
* Review provider documentation.
* Evaluate downtime and data-loss risks.
* Adjust configuration if the replacement is unintended.
* Use a controlled migration when replacement is necessary.

# 🗁 Terraform Troubleshooting Checklist

* [ ] Verify Terraform version.
* [ ] Confirm the correct working directory.
* [ ] Check the active workspace.
* [ ] Validate configuration formatting.
* [ ] Run `terraform validate`.
* [ ] Inspect provider and module requirements.
* [ ] Verify provider credentials and permissions.
* [ ] Check required variables.
* [ ] Inspect backend configuration.
* [ ] Verify state availability and locking.
* [ ] Review resource dependencies.
* [ ] Investigate infrastructure drift.
* [ ] Inspect resource API errors.
* [ ] Review replacement and destruction actions.
* [ ] Protect state and plan files.
* [ ] Generate a fresh execution plan.
* [ ] Review the plan before applying.
* [ ] Verify the resulting infrastructure.
* [ ] Document the root cause and resolution.

# 🗁 Best Practices

* Keep Terraform configuration under version control.
* Use `.terraform.lock.hcl` to maintain consistent provider selections.
* Use remote state for team environments.
* Enable state locking when supported.
* Protect state files as sensitive data.
* Use separate workspaces or state configurations where appropriate.
* Keep provider and module versions controlled.
* Use reusable modules with clear interfaces.
* Validate configuration before applying changes.
* Review every production plan.
* Avoid unnecessary targeted operations.
* Do not manually edit state files.
* Use short-lived cloud credentials where possible.
* Monitor infrastructure drift.
* Test infrastructure changes in non-production environments.
* Maintain backups and recovery procedures.

# 🗁 Summary

Terraform troubleshooting requires understanding the relationship between configuration, providers, state, dependency graphs, and actual infrastructure.

The most useful diagnostic commands include:

* `terraform init` for initialization.
* `terraform fmt` for formatting.
* `terraform validate` for configuration validation.
* `terraform plan` for change inspection.
* `terraform providers` for provider analysis.
* `terraform state` for state inspection.
* `terraform console` for expression evaluation.
* `terraform graph` for dependency visualization.
* `terraform force-unlock` for verified stale-lock recovery.
* `TF_LOG` for detailed diagnostics.

The safest troubleshooting approach is to understand the failure, protect the state, correct the underlying problem, generate a new plan, and review all infrastructure changes before applying them.
