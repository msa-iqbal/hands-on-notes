# Terraform Apply Command

`terraform apply` is the Terraform command used to execute infrastructure changes defined in Terraform configuration files.

It creates, updates, replaces, or destroys infrastructure resources according to the generated execution plan.

The command communicates with configured providers to make the required changes and updates Terraform state to record the resulting infrastructure.

It is the primary command used to deploy infrastructure managed by Terraform.

# 🗁 What Does Terraform Apply Do?

The `terraform apply` command performs several operations:

* Reads Terraform configuration.
* Evaluates variables and expressions.
* Determines required infrastructure changes.
* Generates or uses an execution plan.
* Requests approval when applying an interactive plan.
* Executes the planned infrastructure operations.
* Updates Terraform state.
* Displays the operation results.

Example:

```bash
terraform apply
```

Unlike `terraform plan`, this command can modify real infrastructure.

# 🗁 Terraform Apply Workflow

The typical Terraform deployment workflow includes initialization, planning, review, and application.

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["terraform init"]
    B --> C["terraform plan"]
    C --> D["Review Execution Plan"]
    D --> E{"Approve Changes?"}
    E -->|No| F["Stop or Modify Configuration"]
    E -->|Yes| G["terraform apply"]
    G --> H["Provider API Operations"]
    H --> I["Update Terraform State"]
    I --> J["Infrastructure Deployed"]
```

# 🗁 Basic Terraform Apply

Navigate to the project directory:

```bash
cd terraform-project
```

Initialize the working directory:

```bash
terraform init
```

Review the proposed infrastructure changes:

```bash
terraform plan
```

Apply the configuration:

```bash
terraform apply
```

Terraform generates an execution plan and displays the proposed changes.

For an interactive apply, Terraform normally asks for confirmation:

```text
Do you want to perform these actions?

  Terraform will perform the actions described above.

  Enter a value: 
```

Enter:

```text
yes
```

Terraform then executes the approved operations.

# 🗁 Automatic Approval

Terraform supports the `-auto-approve` option.

Example:

```bash
terraform apply -auto-approve
```

This skips the interactive approval prompt.

It is useful in automated deployment pipelines where approval is handled through an external process.

However, it should be used carefully because Terraform can execute infrastructure changes without an interactive confirmation.

A production pipeline should have appropriate review and authorization controls before using automatic approval.

# 🗁 Applying a Saved Execution Plan

Terraform can apply a previously generated execution plan.

First, generate and save the plan:

```bash
terraform plan -out=tfplan
```

Review the saved plan:

```bash
terraform show tfplan
```

Apply that exact saved plan:

```bash
terraform apply tfplan
```

When a saved plan is supplied, Terraform executes the planned operations without requesting another interactive approval.

This is useful in CI/CD pipelines where planning and deployment are separate stages.

Saved plans can contain sensitive information and should be protected accordingly.

# 🗁 Terraform Apply with Variables

Terraform variables control resource configuration.

Example:

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type
}
```

Apply with a custom variable:

```bash
terraform apply -var="instance_type=t3.small"
```

Use a variable file:

```bash
terraform apply -var-file="production.tfvars"
```

Example `production.tfvars`:

```hcl
instance_type = "t3.large"
ami_id        = "ami-example"
```

Terraform evaluates the supplied values when generating and executing the plan.

For controlled deployments, generate a saved plan with the intended variables and apply that saved plan.

# 🗁 Applying Changes to Specific Resources

Terraform supports the `-target` option for applying a selected resource or module and its dependencies.

Example:

```bash
terraform apply -target=aws_instance.web
```

Target a module:

```bash
terraform apply -target=module.network
```

Targeting can be useful in exceptional situations, such as recovering from a partially completed operation.

However, targeted applies can leave other configuration changes unapplied.

Use a normal full deployment workflow for routine infrastructure management.

# 🗁 Terraform Apply with Refresh-Only Mode

Terraform supports refresh-only operations.

Example:

```bash
terraform apply -refresh-only
```

This applies a refresh-only plan to update Terraform state based on observed remote infrastructure.

It does not intentionally change the remote infrastructure to match the configuration.

For example:

```text
Terraform Configuration:
    instance_type = "t3.micro"

Terraform State:
    instance_type = "t3.micro"

Remote Infrastructure:
    instance_type = "t3.small"
```

A refresh-only operation can update the recorded state to reflect the remote value.

A later normal plan may still propose changing the instance back to `t3.micro` because that remains the desired configuration.

# 🗁 Terraform Apply with Destroy

Terraform can apply a destruction plan.

Generate a destruction plan:

```bash
terraform plan -destroy -out=destroy.tfplan
```

Review it:

```bash
terraform show destroy.tfplan
```

Execute it:

```bash
terraform apply destroy.tfplan
```

This destroys the resources included in the saved plan.

The destruction workflow should be treated as a controlled infrastructure operation because it can permanently remove important resources and data.

# 🗁 Terraform Apply and Resource Lifecycle

Terraform uses resource lifecycle rules to control how resources are created, updated, replaced, and destroyed.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  lifecycle {
    create_before_destroy = true
  }
}
```

The `create_before_destroy` option tells Terraform to create a replacement before destroying the existing resource when replacement is necessary and the provider and resource constraints allow it.

Other lifecycle settings include:

**prevent_destroy**

Prevents Terraform from destroying a resource while the lifecycle rule remains in its configuration.

```hcl
lifecycle {
  prevent_destroy = true
}
```

**ignore_changes**

Ignores changes to selected resource attributes during Terraform's update planning.

```hcl
lifecycle {
  ignore_changes = [
    tags
  ]
}
```

**replace_triggered_by**

Triggers resource replacement when specified managed resource changes occur.

```hcl
lifecycle {
  replace_triggered_by = [
    aws_security_group.web
  ]
}
```

Lifecycle rules influence Terraform's execution plan and therefore affect the behavior of `terraform apply`.

# 🗁 Understanding Apply Output

Terraform displays progress while executing infrastructure operations.

Example:

```text
Terraform will perform the following actions:

  # aws_instance.web will be created
  + resource "aws_instance" "web" {
      + ami           = "ami-example"
      + instance_type = "t3.micro"
      + id            = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.

aws_instance.web: Creating...
aws_instance.web: Creation complete after 25s

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

Important output messages include:

| Message | Meaning |
|---|---|
| `Creating...` | Terraform is creating a resource. |
| `Modifying...` | Terraform is updating a resource. |
| `Destroying...` | Terraform is deleting a resource. |
| `Creation complete` | Resource creation succeeded. |
| `Modifications complete` | Resource update succeeded. |
| `Destroy complete` | Resource deletion succeeded. |
| `Apply complete!` | The apply operation completed successfully. |

Actual operation durations and output messages depend on the provider and resource.

# 🗁 Terraform Apply and State Updates

Terraform state records information about managed infrastructure.

After a successful resource operation, Terraform updates state to reflect the resulting infrastructure.

Example:

```text
Before Apply:

Terraform State:
    No EC2 instance

Configuration:
    EC2 instance required

After Apply:

Terraform State:
    EC2 instance recorded

Remote Infrastructure:
    EC2 instance created
```

The state file stores resource identifiers and other information needed to manage infrastructure.

For remote backends, Terraform updates the remote state according to the backend's state-management behavior.

State must be protected because it can contain sensitive information.

# 🗁 Terraform Apply with Remote State

When using a remote backend, Terraform accesses shared state through the configured backend.

Example S3 backend:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "production/network.tfstate"
    region       = "us-east-1"
    use_lockfile = true
  }
}
```

Apply infrastructure:

```bash
terraform init
terraform plan
terraform apply
```

The backend stores the state remotely.

State locking helps prevent concurrent operations from modifying the same state simultaneously.

Remote state is particularly useful for teams working with shared infrastructure.

# 🗁 Terraform Apply and State Locking

Terraform uses state locking when the configured backend supports it.

The lock prevents concurrent state-changing operations from interfering with each other.

Example:

```bash
terraform apply
```

Terraform normally acquires a state lock before performing the relevant operation and releases it afterward.

The `-lock-timeout` option controls how long Terraform waits for a lock.

```bash
terraform apply -lock-timeout=5m
```

The `-lock=false` option disables locking:

```bash
terraform apply -lock=false
```

Disabling state locking in shared environments can cause state corruption or conflicting operations.

It should generally be avoided.

# 🗁 Terraform Apply with Parallelism

Terraform executes independent resource operations concurrently.

The `-parallelism` option controls the maximum number of concurrent operations.

Example:

```bash
terraform apply -parallelism=5
```

The default parallelism is generally 10.

Reducing parallelism can help when:

* Provider APIs impose strict rate limits.
* Infrastructure operations overwhelm a service.
* Troubleshooting resource deployment problems.
* Working with providers that have limited concurrency support.

Terraform still respects dependency relationships between resources.

# 🗁 Terraform Apply Exit Codes

Terraform returns process exit codes that can be used by scripts and CI/CD systems.

| Exit code | Meaning |
|---|---|
| `0` | Command completed successfully. |
| `1` | An error occurred. |

Unlike `terraform plan -detailed-exitcode`, the ordinary apply command does not use exit code `2` to indicate pending infrastructure changes.

A successful apply with no infrastructure changes still returns a successful exit status.

# 🗁 Handling Partial Apply Failures

An apply operation may fail after some infrastructure changes have already succeeded.

Example:

```text
Resource A: Created successfully
Resource B: Created successfully
Resource C: Failed
Resource D: Not created
```

Terraform may have already updated its state to reflect successful operations.

The infrastructure can therefore be partially deployed.

Recommended recovery process:

1. Read the complete error output.
2. Identify which resources were successfully created or changed.
3. Inspect Terraform state.
4. Verify actual remote infrastructure.
5. Correct the underlying problem.
6. Generate a new plan.
7. Apply the remaining required changes.

Useful commands:

```bash
terraform state list
terraform state show aws_instance.web
terraform plan
```

Do not assume a failed apply automatically rolls back all completed infrastructure operations.

# 🗁 Terraform Apply and Idempotency

Terraform is designed to converge infrastructure toward the desired configuration.

An operation is idempotent when repeating it with the same intended inputs does not introduce additional unintended changes.

Example:

```bash
terraform apply
```

After a successful deployment, running the command again may produce:

```text
No changes. Your infrastructure matches the configuration.
```

This behavior depends on stable configuration, accurate state, and provider behavior.

External infrastructure changes, nondeterministic configuration, or changing data sources can still produce new plans.

# 🗁 Terraform Apply in CI/CD Pipelines

Terraform apply is commonly used in automated deployment workflows.

A typical pipeline separates planning from deployment.

```mermaid
flowchart TD
    A["Pull Request"] --> B["Terraform Init"]
    B --> C["Terraform Validate"]
    C --> D["Terraform Plan"]
    D --> E["Review Plan"]
    E --> F{"Approval Granted?"}
    F -->|No| G["Stop Deployment"]
    F -->|Yes| H["Terraform Apply"]
    H --> I["Verify Infrastructure"]
    I --> J["Deployment Complete"]
```

Example GitHub Actions workflow:

```yaml
name: Terraform Deployment

on:
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest

    permissions:
      contents: read
      id-token: write

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Initialize Terraform
        run: terraform init -input=false

      - name: Validate Configuration
        run: terraform validate

      - name: Generate Plan
        run: terraform plan -input=false -out=tfplan

      - name: Apply Infrastructure
        run: terraform apply -input=false -auto-approve tfplan
```

The workflow assumes that AWS authentication has been configured separately, such as through GitHub Actions OpenID Connect and an appropriately scoped cloud IAM role.

For production, add environment protection rules and approval requirements before the apply job.

# 🗁 Terraform Apply Best Practices

* Run `terraform plan` before applying infrastructure changes.
* Review resource creation, updates, replacements, and destruction.
* Use saved execution plans for controlled deployments.
* Protect saved plan files and state data.
* Use remote state and state locking for shared environments.
* Avoid unnecessary use of `-target`.
* Avoid disabling state locking.
* Use appropriate variable files for each environment.
* Investigate partial failures before retrying.
* Use controlled approval workflows for production.
* Verify infrastructure after deployment.
* Keep provider versions and module dependencies predictable.

# 🗁 Practical Example

Create a Terraform project that deploys an AWS EC2 instance.

Project structure:

```text
terraform-apply-lab/
├── main.tf
├── variables.tf
├── outputs.tf
└── versions.tf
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

**variables.tf**

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "us-east-1"
}

variable "ami_id" {
  description = "AMI identifier"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

**main.tf**

```hcl
provider "aws" {
  region = var.aws_region
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = "terraform-apply-lab"
    Environment = "development"
    ManagedBy   = "Terraform"
  }
}
```

**outputs.tf**

```hcl
output "instance_id" {
  description = "Created EC2 instance ID"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "Public IP address"
  value       = aws_instance.web.public_ip
}
```

Initialize:

```bash
terraform init
```

Validate:

```bash
terraform validate
```

Generate and save the plan:

```bash
terraform plan -out=tfplan
```

Inspect the plan:

```bash
terraform show tfplan
```

Apply the saved plan:

```bash
terraform apply tfplan
```

Inspect the resulting state:

```bash
terraform state list
```

Display the instance details:

```bash
terraform state show aws_instance.web
```

The instance is now managed through Terraform state.

The example requires a valid AMI identifier and appropriate AWS credentials.

# 🗁 Summary

`terraform apply` executes infrastructure changes defined by Terraform configuration.

Key concepts include:

* Creates, updates, replaces, and destroys infrastructure.
* Supports interactive and automatic approval.
* Can execute saved plans.
* Supports variable files and command-line variables.
* Can apply refresh-only and destruction plans.
* Updates Terraform state after resource operations.
* Uses state locking when supported by the backend.
* Supports parallel resource operations.
* Can partially complete before encountering an error.
* Is commonly integrated into CI/CD deployment pipelines.

A disciplined apply workflow ensures infrastructure changes are reviewed, authorized, executed, and verified consistently.
