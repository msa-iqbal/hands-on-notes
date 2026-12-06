# Terraform Plan Command

`terraform plan` is the Terraform command used to preview infrastructure changes before they are applied.

It compares the desired infrastructure configuration with the current Terraform state and, when necessary, refreshes its understanding of remote infrastructure.

Terraform then generates an execution plan describing which resources need to be created, updated, replaced, or destroyed.

The plan allows developers and infrastructure engineers to review proposed changes before modifying real infrastructure.

# 🗁 What Does Terraform Plan Do?

The `terraform plan` command performs several important operations:

* Reads Terraform configuration files.
* Evaluates input variables and expressions.
* Refreshes information about managed infrastructure when applicable.
* Compares configuration with the current state.
* Determines required infrastructure changes.
* Displays proposed resource operations.
* Reports planning errors and dependency problems.

Example:

```bash
terraform plan
```

Terraform does not normally modify managed infrastructure during this operation.

# 🗁 Terraform Plan Workflow

The planning process compares three important sources of information:

* Desired configuration: what infrastructure should look like.
* Current state: what Terraform currently records.
* Remote infrastructure: what exists in the actual provider environment.

```mermaid
flowchart TD
    A["Terraform Configuration"] --> D["Terraform Plan"]
    B["Terraform State"] --> D
    C["Remote Infrastructure"] --> D
    D --> E["Compare Desired and Current State"]
    E --> F["Calculate Required Changes"]
    F --> G["Generate Execution Plan"]
    G --> H["Review Proposed Changes"]
    H --> I{"Approved?"}
    I -->|Yes| J["terraform apply"]
    I -->|No| K["Modify Configuration or Stop"]
```

# 🗁 Basic Terraform Plan

Navigate to the Terraform project directory:

```bash
cd terraform-project
```

Initialize the project if necessary:

```bash
terraform init
```

Generate an execution plan:

```bash
terraform plan
```

Terraform displays the proposed infrastructure changes.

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
```

The exact output depends on the provider, configuration, and current infrastructure.

# 🗁 Understanding Terraform Plan Symbols

Terraform uses symbols to identify resource operations.

| Symbol | Meaning |
|---|---|
| `+` | Create a resource. |
| `-` | Destroy a resource. |
| `~` | Update a resource in place. |
| `-/+` | Destroy and recreate a resource. |
| `+/-` | Create a replacement resource before destroying the old one. |
| `<=` | Read a data source. |

Example:

```text
+ aws_instance.web
~ aws_security_group.web
- aws_instance.old
-/+ aws_instance.database
```

Interpretation:

* The web instance will be created.
* The security group will be updated in place.
* The old instance will be destroyed.
* The database instance will be replaced.

Replacement order depends on the resource lifecycle and provider behavior.

# 🗁 Plan Summary

At the end of a plan, Terraform displays a summary.

Example:

```text
Plan: 3 to add, 2 to change, 1 to destroy.
```

The three numbers represent:

* Add: resources Terraform plans to create.
* Change: resources Terraform plans to update.
* Destroy: resources Terraform plans to delete.

A replacement generally contributes to both the add and destroy counts.

For example:

```text
Plan: 1 to add, 0 to change, 1 to destroy.
```

This may represent one resource replacement rather than two unrelated resource operations.

# 🗁 Terraform Plan with Input Variables

Terraform variables influence the generated execution plan.

Example:

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = var.instance_type
}
```

Generate a plan with a different instance type:

```bash
terraform plan -var="instance_type=t3.small"
```

Terraform evaluates the configuration using the supplied variable value.

Other variable input methods include:

**Variable definition file:**

```bash
terraform plan -var-file="production.tfvars"
```

**Environment variable:**

```bash
export TF_VAR_instance_type="t3.small"

terraform plan
```

Variable precedence determines which value Terraform uses when multiple sources provide the same variable.

# 🗁 Terraform Plan with Saved Variable Files

A variable file can contain environment-specific values.

Example `production.tfvars`:

```hcl
instance_type = "t3.large"
environment   = "production"
```

Execute:

```bash
terraform plan -var-file="production.tfvars"
```

This makes it easier to manage different configurations without changing the Terraform resource definitions.

# 🗁 Terraform Plan with Target

The `-target` option limits planning to a selected resource or module and its dependencies.

Example:

```bash
terraform plan -target=aws_instance.web
```

Target a module:

```bash
terraform plan -target=module.network
```

Targeting can be useful in exceptional situations, such as recovering from an interrupted operation or addressing a specific infrastructure issue.

However, targeted plans can omit other changes that would normally be considered in a full plan.

Use a normal full plan for routine infrastructure changes.

# 🗁 Terraform Plan with Destroy

Terraform can generate a plan showing what would happen if managed infrastructure were destroyed.

Command:

```bash
terraform plan -destroy
```

Example output:

```text
Terraform will perform the following actions:

  # aws_instance.web will be destroyed
  - resource "aws_instance" "web" {
      - id = "i-example"
    }

Plan: 0 to add, 0 to change, 1 to destroy.
```

This is a preview of a destruction operation.

It does not destroy the infrastructure.

The actual destruction occurs when an approved destroy plan is applied or when `terraform destroy` is executed.

# 🗁 Terraform Plan with Refresh Options

Terraform needs to understand the current remote infrastructure before calculating reliable changes.

By default, planning performs a refresh of managed resources when possible.

The `-refresh-only` option creates a plan that updates Terraform state to reflect remote infrastructure changes without proposing configuration-driven modifications to those resources.

Example:

```bash
terraform plan -refresh-only
```

This is useful when infrastructure has changed outside Terraform.

For example:

```text
Terraform State:
    instance_type = "t3.micro"

Remote Infrastructure:
    instance_type = "t3.small"
```

A refresh-only plan identifies the difference between the recorded state and the observed infrastructure.

It does not automatically modify remote infrastructure.

If the refresh-only plan is applied, Terraform updates its state to reflect the observed remote values.

The older `-refresh=false` option disables refresh during planning, but can produce an incomplete or misleading plan. It should generally be avoided.

# 🗁 Terraform Plan with Output File

Terraform can save a generated execution plan to a file.

Example:

```bash
terraform plan -out=tfplan
```

The saved plan contains the decisions Terraform calculated during planning.

Apply that exact saved plan:

```bash
terraform apply tfplan
```

This is useful for controlled deployment workflows.

The saved plan can preserve the planned actions instead of generating a new plan during application.

Important considerations:

* Saved plans can contain sensitive information.
* Protect plan files as sensitive artifacts.
* Do not modify the plan file manually.
* Ensure the plan is still appropriate before applying it.
* Regenerate the plan if configuration or relevant infrastructure changes invalidate the intended deployment.

A saved plan is not a permanent guarantee that the remote infrastructure will remain unchanged between planning and application.

# 🗁 Terraform Plan in JSON Format

Terraform can generate machine-readable plan output.

First, save the plan:

```bash
terraform plan -out=tfplan
```

Then convert it to JSON:

```bash
terraform show -json tfplan
```

This format is useful for:

* CI/CD automation.
* Policy enforcement.
* Infrastructure security checks.
* Automated change analysis.
* Compliance validation.

Example command that writes JSON to a file:

```bash
terraform show -json tfplan > tfplan.json
```

Plan JSON can contain sensitive values, including values that are marked as sensitive in configuration.

Treat generated JSON files as sensitive artifacts.

# 🗁 Terraform Plan with Detailed Exit Codes

Terraform supports the `-detailed-exitcode` option.

Example:

```bash
terraform plan -detailed-exitcode
```

The command uses these exit codes:

| Exit code | Meaning |
|---|---|
| `0` | Successful plan with no changes. |
| `1` | Error during planning. |
| `2` | Successful plan with changes. |

This is especially useful in automation pipelines.

Example shell script:

```bash
terraform plan -detailed-exitcode

result=$?

if [ "$result" -eq 0 ]; then
  echo "No infrastructure changes."
elif [ "$result" -eq 2 ]; then
  echo "Infrastructure changes detected."
elif [ "$result" -eq 1 ]; then
  echo "Terraform planning failed."
  exit 1
fi
```

This allows a CI/CD system to distinguish between a clean configuration, a pending change, and an actual planning error.

# 🗁 Terraform Plan with Locking

Terraform uses state locking when the configured backend supports it.

A lock prevents concurrent operations from modifying the same state simultaneously.

By default, Terraform attempts to acquire the appropriate lock during planning.

Example:

```bash
terraform plan
```

The `-lock=false` option disables state locking:

```bash
terraform plan -lock=false
```

Disabling locking can introduce race conditions when other Terraform operations are running against the same state.

It should generally be avoided in shared environments.

The `-lock-timeout` option specifies how long Terraform should wait to acquire a state lock.

Example:

```bash
terraform plan -lock-timeout=5m
```

# 🗁 Terraform Plan with Parallelism

Terraform can evaluate independent operations concurrently.

The `-parallelism` option controls the maximum number of concurrent operations during planning or application.

Example:

```bash
terraform plan -parallelism=5
```

The default parallelism is generally 10.

Reducing parallelism may help when:

* Working with provider API rate limits.
* Debugging dependency-related issues.
* Managing environments with restricted API capacity.

Increasing parallelism should be done carefully because it can increase API pressure.

# 🗁 Terraform Plan with Refresh-Only Mode

Refresh-only mode is particularly useful for detecting infrastructure drift.

Infrastructure drift occurs when actual infrastructure changes outside Terraform's normal management workflow.

Example:

```bash
terraform plan -refresh-only
```

Suppose someone manually changes a cloud resource:

```text
Terraform Configuration:
    instance_type = "t3.micro"

Terraform State:
    instance_type = "t3.micro"

Remote Infrastructure:
    instance_type = "t3.small"
```

A refresh-only plan identifies the remote difference.

The resulting plan can update the recorded state without changing the remote infrastructure.

However, if the desired configuration still specifies `t3.micro`, a subsequent normal plan may propose changing the instance back to that configured value.

# 🗁 Terraform Plan and Infrastructure Drift

Drift is a difference between the desired infrastructure configuration and the actual infrastructure.

Example:

```mermaid
flowchart TD
    A["Terraform Configuration"] --> D["Compare Infrastructure"]
    B["Terraform State"] --> D
    C["Actual Cloud Resources"] --> D
    D --> E{"Drift Detected?"}
    E -->|No| F["Infrastructure Matches"]
    E -->|Yes| G["Review Differences"]
    G --> H["Update Configuration or State"]
    H --> I["Generate New Plan"]
```

Example scenario:

A developer manually changes an EC2 instance type from `t3.micro` to `t3.small`.

Terraform configuration still specifies:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-example"
  instance_type = "t3.micro"
}
```

A normal plan may propose restoring the configured instance type.

The correct response depends on whether the manual change was intentional.

* If intentional, update Terraform configuration.
* If accidental, allow Terraform to restore the desired configuration.
* If the change should be recorded without modifying infrastructure, consider a refresh-only workflow.

# 🗁 Terraform Plan Exit and Review Process

A plan should be reviewed before it is applied.

Important review questions include:

* Are the correct resources being created?
* Are any existing resources being destroyed?
* Are replacements expected?
* Are resource names and configurations correct?
* Are security rules appropriate?
* Are database or storage changes safe?
* Are production resources affected?
* Are unexpected changes caused by infrastructure drift?

For production deployments, require an approval process for significant changes.

# 🗁 Common Terraform Plan Errors

**Provider configuration errors**

Example:

```text
Error: Provider configuration not present
```

Possible causes:

* Missing provider configuration.
* Incorrect provider alias.
* Missing provider mapping in a module.

Review provider configuration and module provider mappings.

**Variable errors**

Example:

```text
Error: No value for required variable
```

Possible causes:

* Missing required variable.
* Incorrect variable file.
* Missing environment variable.

Provide the required variable through an appropriate input method.

**Resource dependency errors**

Example:

```text
Error: Reference to undeclared resource
```

Possible causes:

* Incorrect resource name.
* Invalid resource reference.
* Missing module output.
* Incorrect dependency expression.

Check the resource and module references.

**Backend or state errors**

Possible causes:

* Backend access failure.
* State locking problems.
* Missing permissions.
* Inconsistent state information.

Check backend configuration, credentials, and state availability.

**Provider API errors**

Possible causes:

* Invalid resource configuration.
* Insufficient permissions.
* Invalid identifiers.
* API rate limits.
* Unavailable cloud services.

Inspect the provider error details and verify the affected configuration.

# 🗁 Terraform Plan in CI/CD Pipelines

A common CI/CD workflow generates a plan for review before deployment.

Example GitHub Actions workflow:

```yaml
name: Terraform Plan

on:
  pull_request:
    branches:
      - main

jobs:
  terraform:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Initialize Terraform
        run: terraform init -input=false

      - name: Format Check
        run: terraform fmt -check -recursive

      - name: Validate Configuration
        run: terraform validate

      - name: Generate Plan
        run: terraform plan -input=false -out=tfplan
```

The pipeline can publish the plan summary for review.

For production deployment, a separate approved workflow can apply the saved plan.

Credentials should be supplied through secure CI/CD authentication mechanisms rather than hardcoded into workflow files.

# 🗁 Plan and Apply Comparison

`terraform plan` and `terraform apply` have different responsibilities.

| Feature | terraform plan | terraform apply |
|---|---|---|
| Reads configuration | Yes | Yes |
| Evaluates dependencies | Yes | Yes |
| Calculates infrastructure changes | Yes | Yes |
| Displays proposed operations | Yes | Yes |
| Changes managed infrastructure | No | Yes |
| Updates Terraform state | Normally no persistent infrastructure update | Yes, as operations complete |
| Supports saved plans | Creates them | Applies them |

Example workflow:

```bash
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

This separates planning and deployment into explicit stages.

# 🗁 Terraform Plan Best Practices

* Always review infrastructure changes before applying them.
* Use saved plans for controlled deployment workflows.
* Protect saved plan files and JSON outputs.
* Commit `.terraform.lock.hcl` to version control.
* Use `-var-file` for environment-specific configuration.
* Avoid routine use of `-target`.
* Avoid disabling state locking.
* Investigate unexpected resource replacements.
* Use refresh-only plans when investigating drift.
* Use detailed exit codes in automation.
* Review destructive changes carefully.
* Test infrastructure changes in non-production environments.
* Require appropriate approval for production deployments.

# 🗁 Practical Example

Create a Terraform configuration and inspect its proposed infrastructure changes.

Project structure:

```text
terraform-plan-lab/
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
  ami           = "ami-example"
  instance_type = var.instance_type

  tags = {
    Name = "terraform-plan-lab"
  }
}
```

**outputs.tf**

```hcl
output "instance_id" {
  description = "Created EC2 instance ID"
  value       = aws_instance.web.id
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

Generate a plan:

```bash
terraform plan
```

Generate a plan with a different instance type:

```bash
terraform plan -var="instance_type=t3.small"
```

Save the plan:

```bash
terraform plan -out=tfplan
```

Inspect the saved plan:

```bash
terraform show tfplan
```

Apply the saved plan:

```bash
terraform apply tfplan
```

The example uses a placeholder AMI identifier. Replace it with a valid AMI for the selected AWS region before executing a real deployment.

# 🗁 Summary

`terraform plan` previews infrastructure changes before deployment.

Key concepts include:

* Compares desired configuration with current infrastructure information.
* Generates an execution plan.
* Identifies resource creation, updates, replacements, and destruction.
* Supports variable files and command-line variables.
* Supports targeted and destroy plans.
* Supports refresh-only planning for drift investigation.
* Saves plans using `-out`.
* Produces machine-readable output through `terraform show -json`.
* Supports automation through detailed exit codes.
* Helps prevent unexpected infrastructure changes.

Terraform planning is an essential review stage between configuration and infrastructure deployment.
