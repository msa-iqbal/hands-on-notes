# Terraform Destroy Command

`terraform destroy` is the Terraform command used to remove infrastructure resources managed by a Terraform configuration.

It identifies the resources recorded in Terraform state, determines the required destruction operations, and executes them after approval.

The command is commonly used to clean up development environments, temporary infrastructure, test resources, and deployments that are no longer required.

Unlike deleting resources manually through a cloud provider's console, Terraform uses its state and dependency information to coordinate infrastructure destruction.

# 🗁 What Does Terraform Destroy Do?

The `terraform destroy` command performs the following operations:

* Reads the current Terraform configuration.
* Loads the existing Terraform state.
* Identifies managed resources.
* Calculates which resources must be destroyed.
* Determines resource dependency order.
* Generates a destruction execution plan.
* Requests confirmation when running interactively.
* Executes resource deletion through providers.
* Updates Terraform state to reflect the results.

Example:

```bash
terraform destroy
```

Terraform normally displays the proposed destruction operations before asking for confirmation.

# 🗁 Terraform Destroy Workflow

The destruction workflow follows the reverse of the resource creation dependency order.

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["Read Terraform State"]
    B --> C["Identify Managed Resources"]
    C --> D["Generate Destruction Plan"]
    D --> E["Review Planned Deletions"]
    E --> F{"Approve Destruction?"}
    F -->|No| G["Cancel Operation"]
    F -->|Yes| H["terraform destroy"]
    H --> I["Provider API Deletion"]
    I --> J["Update Terraform State"]
    J --> K["Infrastructure Removed"]
```

Terraform generally destroys dependent resources before the resources they depend on.

For example, a virtual machine attached to a network interface must be handled according to the dependency relationships defined by Terraform and the provider.

# 🗁 Basic Terraform Destroy

Navigate to the Terraform project directory:

```bash
cd terraform-project
```

Initialize the working directory if necessary:

```bash
terraform init
```

Review the resources that Terraform intends to destroy:

```bash
terraform plan -destroy
```

Execute the destruction:

```bash
terraform destroy
```

Terraform displays a plan similar to:

```text
Terraform will perform the following actions:

  # aws_instance.web will be destroyed
  - resource "aws_instance" "web" {
      - id            = "i-0123456789abcdef0"
      - instance_type = "t3.micro"
    }

Plan: 0 to add, 0 to change, 1 to destroy.
```

It then requests confirmation:

```text
Do you really want to destroy all resources?

  Terraform will destroy all your managed infrastructure.

  Enter a value:
```

Enter:

```text
yes
```

Terraform proceeds with the destruction operations.

# 🗁 Automatic Approval

The `-auto-approve` option skips the interactive confirmation prompt.

Example:

```bash
terraform destroy -auto-approve
```

This is useful for automated cleanup pipelines and disposable environments.

However, automated destruction should be protected by appropriate authorization, environment restrictions, and approval controls.

# 🗁 Destroying with a Saved Execution Plan

Terraform supports generating and applying a saved destruction plan.

Generate the plan:

```bash
terraform plan -destroy -out=destroy.tfplan
```

Review the saved plan:

```bash
terraform show destroy.tfplan
```

Execute the plan:

```bash
terraform apply destroy.tfplan
```

This approach separates planning from execution.

It is particularly useful when infrastructure destruction requires a review process.

A saved plan represents a specific set of operations based on the configuration and state at planning time. If the relevant state or remote infrastructure changes, Terraform may reject the plan as stale.

Saved plan files can contain sensitive information and must be protected.

# 🗁 Terraform Destroy and Resource Dependencies

Terraform builds a dependency graph to determine the order of resource operations.

Consider the following example:

```hcl
resource "aws_security_group" "web" {
  name = "web-security-group"

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  vpc_security_group_ids = [
    aws_security_group.web.id
  ]
}
```

The EC2 instance depends on the security group.

Terraform understands this dependency through the resource reference:

```hcl
aws_security_group.web.id
```

During destruction, Terraform generally removes the dependent EC2 instance before deleting the security group.

```mermaid
flowchart TD
    A["EC2 Instance"] --> B["Security Group"]
    B --> C["VPC"]
```

The actual destruction order depends on the complete dependency graph and provider behavior.

# 🗁 Destroying Specific Resources

Terraform provides the `-target` option to target specific resources.

Example:

```bash
terraform destroy -target=aws_instance.web
```

Target a resource inside a module:

```bash
terraform destroy -target=module.web.aws_instance.app
```

Targeting is intended for exceptional operations, such as addressing a specific infrastructure problem.

It can produce an incomplete infrastructure result because other configuration changes may remain unapplied.

For normal infrastructure management, prefer reviewing and applying a complete destruction plan.

# 🗁 Terraform Destroy and Lifecycle Rules

Terraform lifecycle rules influence how resource operations are planned.

Consider `prevent_destroy`:

```hcl
resource "aws_db_instance" "production" {
  identifier        = "production-database"
  allocated_storage = 20
  engine            = "mysql"
  instance_class    = "db.t3.micro"

  lifecycle {
    prevent_destroy = true
  }
}
```

This setting prevents Terraform from planning destruction of the resource while the lifecycle rule remains in the configuration.

Attempting to destroy the protected resource produces an error.

Important lifecycle settings include:

| Lifecycle rule | Purpose |
|---|---|
| `prevent_destroy` | Rejects planned destruction of the protected resource. |
| `create_before_destroy` | Creates a replacement before destroying the existing resource when applicable. |
| `ignore_changes` | Ignores selected attribute changes when planning updates. |
| `replace_triggered_by` | Triggers replacement when specified resource changes occur. |

Removing the resource's configuration entirely also removes its lifecycle rule. Therefore, `prevent_destroy` should not be treated as a complete protection against infrastructure deletion.

For critical infrastructure, use additional provider-level safeguards, access controls, and backup strategies.

# 🗁 Terraform Destroy and State Management

Terraform state records the resources managed by Terraform.

After successful destruction, Terraform removes the corresponding resource records from state.

Before destruction:

```text
Terraform State:
    aws_instance.web
    aws_security_group.web

Remote Infrastructure:
    EC2 Instance
    Security Group
```

After successful destruction:

```text
Terraform State:
    No managed resources

Remote Infrastructure:
    Resources destroyed
```

Inspect the state before destruction:

```bash
terraform state list
```

Inspect a specific resource:

```bash
terraform state show aws_instance.web
```

After destruction:

```bash
terraform state list
```

If no managed resources remain, the command displays an empty resource list.

State can still contain other metadata, such as outputs or information about previously managed objects, depending on the configuration and backend.

# 🗁 Terraform Destroy and Remote State

Terraform can destroy resources managed through a remote backend.

Example S3 backend configuration:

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

Execute:

```bash
terraform init
terraform plan -destroy
terraform destroy
```

Terraform retrieves the appropriate remote state and coordinates the destruction operation.

When supported by the backend, state locking prevents concurrent state-changing operations from interfering with the destruction process.

Destroying managed infrastructure does not automatically mean that the remote state storage itself is deleted.

# 🗁 Terraform Destroy and State Locking

State locking protects shared state during supported operations.

Example:

```bash
terraform destroy -lock-timeout=5m
```

Terraform waits up to five minutes to acquire the state lock.

The following option disables locking:

```bash
terraform destroy -lock=false
```

Disabling locking in a shared environment can result in concurrent operations and inconsistent state.

It should generally be avoided.

# 🗁 Terraform Destroy with Parallelism

Terraform can destroy independent resources concurrently.

Control the maximum number of concurrent operations using `-parallelism`.

Example:

```bash
terraform destroy -parallelism=5
```

The default parallelism is generally 10.

Reducing parallelism can help when:

* Provider APIs enforce rate limits.
* Resources have slow deletion operations.
* Provider services experience throttling.
* Troubleshooting deletion failures.
* Infrastructure cleanup must be performed more gradually.

Terraform still respects dependency relationships when scheduling destruction operations.

# 🗁 Terraform Destroy and Variables

Terraform variables may be required when evaluating the configuration and generating the destruction plan.

Pass variables directly:

```bash
terraform destroy -var="environment=development"
```

Use a variable file:

```bash
terraform destroy -var-file="development.tfvars"
```

Example `development.tfvars`:

```hcl
environment  = "development"
instance_type = "t3.micro"
```

Use the same intended variable values when reviewing and executing the destruction plan.

# 🗁 Terraform Destroy and Data Sources

Terraform data sources retrieve information about infrastructure that Terraform does not directly manage.

Example:

```hcl
data "aws_vpc" "existing" {
  id = var.vpc_id
}
```

The VPC is discovered through a data source rather than managed as a resource.

Running:

```bash
terraform destroy
```

does not delete the VPC merely because Terraform references it through a data source.

Terraform destroys managed resources, not externally managed infrastructure simply referenced by data sources.

# 🗁 Terraform Destroy and Manually Created Resources

Terraform manages infrastructure through configuration and state.

Suppose an EC2 instance is created manually through the AWS console and is never imported into Terraform state.

Terraform does not automatically destroy that instance simply because it exists in the AWS account.

Likewise, if a Terraform-managed resource is manually deleted outside Terraform, the next operation may detect that the resource no longer exists.

Terraform then reconciles its state and configuration.

For infrastructure that must be managed through Terraform, import existing resources rather than assuming Terraform controls everything in the provider account.

# 🗁 Terraform Destroy and Persistent Data

Some resources contain important data, including:

* Database instances.
* Storage volumes.
* Object storage buckets.
* Persistent disks.
* Managed database clusters.
* File systems.

Destroying these resources may cause data loss, depending on their configuration and provider-specific deletion behavior.

For example, an AWS database resource can be configured with deletion protection:

```hcl
resource "aws_db_instance" "database" {
  identifier        = "application-database"
  allocated_storage = 20
  engine            = "mysql"
  instance_class    = "db.t3.micro"

  deletion_protection = true

  skip_final_snapshot = false
  final_snapshot_identifier = "application-database-final"
}
```

Deletion protection must be disabled before AWS permits deletion of the protected database instance.

A final snapshot can preserve database data for later recovery.

However, snapshot creation and deletion behavior depend on the resource and provider configuration.

Always understand resource-specific retention policies before destroying persistent infrastructure.

# 🗁 Terraform Destroy and `removed` Blocks

Terraform supports `removed` blocks for removing resources from Terraform management without destroying the remote infrastructure.

Example:

```hcl
removed {
  from = aws_instance.web

  lifecycle {
    destroy = false
  }
}
```

When this change is applied, Terraform removes the resource from its management state without requesting deletion of the actual infrastructure.

This is useful when transferring management responsibility to another Terraform configuration or management system.

Unlike `terraform destroy`, this approach intentionally leaves the remote resource in place.

# 🗁 Terraform Destroy and `terraform state rm`

The `terraform state rm` command removes resource tracking from Terraform state without destroying the remote infrastructure.

Example:

```bash
terraform state rm aws_instance.web
```

Afterward, Terraform no longer manages that instance through the removed state entry.

The actual EC2 instance continues running.

If the resource remains in the Terraform configuration, a subsequent plan may propose creating another instance because the configured resource is no longer recorded in state.

For controlled removal from management, consider using a `removed` block with `destroy = false`.

# 🗁 Terraform Destroy in CI/CD Pipelines

Terraform destruction can be automated for temporary environments.

For example, a pipeline may destroy preview infrastructure after a pull request is closed.

Example GitHub Actions workflow:

```yaml
name: Terraform Environment Cleanup

on:
  workflow_dispatch:

jobs:
  destroy:
    runs-on: ubuntu-latest

    environment: infrastructure-cleanup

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

      - name: Generate Destroy Plan
        run: terraform plan -destroy -input=false -out=destroy.tfplan

      - name: Execute Destroy Plan
        run: terraform apply -input=false -auto-approve destroy.tfplan
```

The workflow assumes that cloud authentication has been configured separately.

For production environments, configure environment protection rules and mandatory approvals before allowing destruction.

Restrict the credentials used by cleanup workflows to the resources and environments they are authorized to manage.

# 🗁 Terraform Destroy Exit Codes

Terraform returns process exit codes that can be used in scripts and automation.

| Exit code | Meaning |
|---|---|
| `0` | Command completed successfully. |
| `1` | An error occurred. |

A successful destruction command may complete without errors even if there were no resources to destroy.

Automation should also inspect command output and verify the intended infrastructure state rather than relying exclusively on the exit code.

# 🗁 Handling Terraform Destroy Failures

Destruction may fail because of:

* Insufficient provider permissions.
* Resource deletion protection.
* Dependency constraints.
* API rate limits.
* Network connectivity problems.
* Resources still being used by other services.
* Provider-specific deletion restrictions.
* State locking conflicts.

Example:

```text
aws_db_instance.database: Destroying...

Error: deleting RDS DB Instance:
InvalidDBInstanceState:
Cannot delete protected DB instance.
```

A practical troubleshooting process:

1. Read the complete error message.
2. Identify the resource that failed.
3. Inspect its configuration and lifecycle rules.
4. Check provider-side deletion protection.
5. Verify the resource's dependency relationships.
6. Inspect the current Terraform state.
7. Correct the underlying issue.
8. Generate a new destruction plan.
9. Review and execute the updated plan.

Useful commands:

```bash
terraform state list
terraform state show aws_db_instance.database
terraform plan -destroy
```

Do not assume that a failed destruction operation automatically restores resources that were already deleted.

# 🗁 Terraform Destroy Best Practices

* Generate and review a destruction plan before execution.
* Use saved plans for controlled destruction workflows.
* Confirm the correct Terraform workspace and backend.
* Verify the target environment before destroying resources.
* Protect production infrastructure with approval controls.
* Maintain backups of databases and persistent storage.
* Understand provider-specific deletion protection.
* Avoid unnecessary use of `-target`.
* Preserve state backups and remote state access.
* Use appropriate IAM permissions.
* Verify actual infrastructure after destruction.
* Document resources that must be retained.
* Avoid running destructive automation against shared environments without authorization.

# 🗁 Practical Example

Create a simple AWS EC2 infrastructure project.

Project structure:

```text
terraform-destroy-lab/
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
variable "ami_id" {
  description = "AWS AMI identifier"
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
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = "terraform-destroy-lab"
    Environment = "development"
  }
}
```

**outputs.tf**

```hcl
output "instance_id" {
  description = "EC2 instance identifier"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "EC2 public IP address"
  value       = aws_instance.web.public_ip
}
```

Initialize Terraform:

```bash
terraform init
```

Validate the configuration:

```bash
terraform validate
```

Create the infrastructure:

```bash
terraform apply -var="ami_id=ami-example"
```

Review the destruction plan:

```bash
terraform plan -destroy -var="ami_id=ami-example"
```

Save the destruction plan:

```bash
terraform plan -destroy \
  -var="ami_id=ami-example" \
  -out=destroy.tfplan
```

Inspect it:

```bash
terraform show destroy.tfplan
```

Execute the destruction:

```bash
terraform apply destroy.tfplan
```

Verify the state:

```bash
terraform state list
```

The managed EC2 instance should no longer exist, and its resource record should no longer appear in the active Terraform state.

The example requires a valid AMI identifier and appropriately configured AWS credentials.

# 🗁 Summary

`terraform destroy` removes infrastructure managed by Terraform.

Key concepts include:

* Generates a plan for infrastructure destruction.
* Requests interactive approval by default.
* Supports automatic approval.
* Can execute saved destruction plans.
* Respects resource dependencies.
* Uses lifecycle rules to influence destruction behavior.
* Updates Terraform state after successful operations.
* Supports remote state and state locking.
* Can destroy independent resources concurrently.
* Does not automatically delete resources referenced only through data sources.
* Can cause permanent data loss if persistent resources are not protected.
* Is commonly used for development cleanup and temporary environments.

A reliable destruction workflow combines plan review, authorization, state management, data retention, and post-destruction verification.
