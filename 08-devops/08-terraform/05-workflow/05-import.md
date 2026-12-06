# Terraform Import Command

Terraform import is the process of bringing existing infrastructure under Terraform management without recreating the infrastructure.

Organizations often have infrastructure that was created manually through cloud provider consoles, command-line tools, scripts, or other infrastructure management systems.

Terraform can manage these existing resources by associating them with resource blocks in configuration and recording their identifiers in Terraform state.

The `terraform import` command is used to import existing resources into Terraform state.

Importing a resource does not automatically generate its complete Terraform configuration. The configuration must be written or generated separately and reconciled with the imported infrastructure.

# 🗁 Why Terraform Import Is Needed

Consider an AWS EC2 instance created manually through the AWS Management Console.

The instance already exists, but Terraform does not know that it should manage the instance.

Without importing it, adding a matching resource block to Terraform configuration may cause Terraform to propose creating another instance.

Import allows Terraform to adopt the existing resource.

Common use cases include:

* Migrating manually created infrastructure to Terraform.
* Adopting resources created by another management system.
* Bringing legacy infrastructure under Infrastructure as Code.
* Standardizing infrastructure management.
* Integrating existing cloud resources into Terraform modules.
* Migrating infrastructure between Terraform configurations.

# 🗁 Terraform Import Workflow

The typical import process involves identifying the resource, defining its configuration, importing its remote identifier, and validating the resulting state.

```mermaid
flowchart TD
    A["Existing Infrastructure"] --> B["Identify Resource"]
    B --> C["Write Terraform Resource Block"]
    C --> D["Find Provider Resource ID"]
    D --> E["terraform import"]
    E --> F["Update Terraform State"]
    F --> G["Inspect Imported Resource"]
    G --> H["Reconcile Configuration"]
    H --> I["terraform plan"]
    I --> J{"Unexpected Changes?"}
    J -->|Yes| H
    J -->|No| K["Resource Managed by Terraform"]
```

# 🗁 Basic Terraform Import Syntax

The traditional import command follows this syntax:

```bash
terraform import ADDRESS ID
```

Where:

* `ADDRESS` is the Terraform resource address.
* `ID` is the identifier of the existing remote resource.

Example:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

This command imports the specified EC2 instance into the Terraform state address:

```text
aws_instance.web
```

The resource must have a corresponding resource block in Terraform configuration.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

The exact resource identifier format depends on the provider and resource type.

# 🗁 Importing an AWS EC2 Instance

Suppose an EC2 instance already exists in AWS.

Its identifier is:

```text
i-0123456789abcdef0
```

Create a Terraform configuration:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web" {
}
```

Initialize the Terraform project:

```bash
terraform init
```

Import the existing instance:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

Terraform reads the remote resource through the AWS provider and records its information in Terraform state.

Inspect the imported resource:

```bash
terraform state show aws_instance.web
```

The state now contains information about the imported EC2 instance.

However, the resource block is still incomplete.

You must add the required configuration attributes and reconcile them with the actual remote infrastructure.

# 🗁 Terraform Import and Resource Configuration

Importing a resource does not automatically produce a complete configuration file when using the traditional import command.

For example, the imported EC2 instance may have these properties:

```text
Instance Type: t3.small
AMI: ami-0123456789abcdef0
Availability Zone: us-east-1a
```

But the initial configuration may be:

```hcl
resource "aws_instance" "web" {
}
```

The configuration should be updated to describe the intended infrastructure.

Example:

```hcl
resource "aws_instance" "web" {
  ami               = "ami-0123456789abcdef0"
  instance_type     = "t3.small"
  availability_zone = "us-east-1a"

  tags = {
    Name = "production-web"
  }
}
```

After updating the configuration, generate a plan:

```bash
terraform plan
```

Review any proposed changes carefully.

The goal is to make Terraform configuration accurately represent the infrastructure you intend to manage.

# 🗁 Importing Multiple Resources

Terraform allows multiple resources to be imported through separate import commands.

Example:

```bash
terraform import aws_instance.web i-0123456789abcdef0

terraform import aws_security_group.web sg-0123456789abcdef0

terraform import aws_vpc.main vpc-0123456789abcdef0
```

Each resource requires:

* A corresponding resource block.
* A valid Terraform resource address.
* The correct provider-specific resource identifier.

For complex infrastructure, organize imported resources into modules and maintain a clear configuration structure.

# 🗁 Importing Resources into Modules

Terraform resource addresses can include module paths.

Example:

```text
module.web.aws_instance.server
```

Import a resource into that module:

```bash
terraform import module.web.aws_instance.server i-0123456789abcdef0
```

The corresponding module must contain the resource definition.

Example project structure:

```text
terraform-project/
├── main.tf
└── modules/
    └── web/
        ├── main.tf
        └── variables.tf
```

Inside `modules/web/main.tf`:

```hcl
resource "aws_instance" "server" {
  ami           = var.ami_id
  instance_type = var.instance_type
}
```

The root module must instantiate the child module:

```hcl
module "web" {
  source        = "./modules/web"
  ami_id        = var.ami_id
  instance_type = "t3.small"
}
```

The import address must match the actual resource address in the configuration.

# 🗁 Importing Resources with `for_each`

Resources managed using `for_each` require an instance-specific address.

Example configuration:

```hcl
resource "aws_instance" "web" {
  for_each = {
    frontend = "t3.small"
    backend  = "t3.medium"
  }

  ami           = var.ami_id
  instance_type = each.value
}
```

Import the frontend instance:

```bash
terraform import 'aws_instance.web["frontend"]' i-0123456789abcdef0
```

Import the backend instance:

```bash
terraform import 'aws_instance.web["backend"]' i-0abcdef1234567890
```

The quoted resource address prevents the shell from interpreting its special characters.

# 🗁 Importing Resources with `count`

Resources created using `count` also require an indexed resource address.

Example configuration:

```hcl
resource "aws_instance" "web" {
  count         = 2
  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

Import the first instance:

```bash
terraform import aws_instance.web[0] i-0123456789abcdef0
```

Import the second instance:

```bash
terraform import aws_instance.web[1] i-0abcdef1234567890
```

Depending on the shell, resource addresses containing brackets may need quotation marks.

A safer form is:

```bash
terraform import 'aws_instance.web[0]' i-0123456789abcdef0
```

# 🗁 Declarative Import Blocks

Modern Terraform supports declarative imports through `import` blocks.

Unlike the traditional import command, an import block is written directly in Terraform configuration.

Example:

```hcl
import {
  to = aws_instance.web
  id = "i-0123456789abcdef0"
}
```

Define the corresponding resource:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.small"
}
```

Generate a plan:

```bash
terraform plan
```

Terraform identifies the existing resource and proposes importing it into the specified address.

Apply the plan:

```bash
terraform apply
```

Terraform performs the import and records the resource in state.

After successful import, the import block can be removed if it is no longer needed.

Import blocks are particularly useful for repeatable, reviewable infrastructure adoption workflows.

# 🗁 Traditional Import vs Declarative Import

| Feature | `terraform import` | Import block |
|---|---|---|
| Defined in | CLI command | Terraform configuration |
| Requires resource block | Yes | Yes, for normal managed-resource adoption |
| Generates a plan | Not as a normal planned import operation | Yes |
| Review before execution | Limited to command workflow | Through `terraform plan` |
| Suitable for automation | Yes | Yes |
| Repeatable configuration | Requires maintaining separate import instructions | Import intent is represented in configuration |
| State updated | Immediately by the command | During `terraform apply` |

Declarative import blocks provide a plan-and-apply workflow, making infrastructure adoption easier to review and integrate into version-controlled processes.

# 🗁 Generating Configuration for Imported Resources

Terraform supports generating configuration for resources described by import blocks.

This is useful when adopting existing infrastructure whose configuration is not already written.

Example import block:

```hcl
import {
  to = aws_instance.web
  id = "i-0123456789abcdef0"
}
```

Generate configuration:

```bash
terraform plan -generate-config-out=generated.tf
```

Terraform attempts to generate a resource configuration from the remote resource attributes.

Review the generated file carefully.

Generated configuration may contain provider defaults, computed values, or attributes that should be simplified or adjusted.

Configuration generation is a starting point, not a replacement for reviewing the infrastructure design.

# 🗁 Importing Existing Infrastructure into a Module

A common migration scenario is adopting existing resources into reusable modules.

Example:

```hcl
module "web" {
  source = "./modules/web"

  ami_id        = "ami-0123456789abcdef0"
  instance_type = "t3.small"
}
```

The resource address inside the module is:

```text
module.web.aws_instance.server
```

Traditional import:

```bash
terraform import module.web.aws_instance.server i-0123456789abcdef0
```

Declarative import:

```hcl
import {
  to = module.web.aws_instance.server
  id = "i-0123456789abcdef0"
}
```

The module must define the destination resource.

# 🗁 Terraform Import and State Inspection

After importing a resource, inspect the state.

List all managed resources:

```bash
terraform state list
```

Inspect an individual resource:

```bash
terraform state show aws_instance.web
```

Display the complete state:

```bash
terraform show
```

These commands help verify that Terraform has recorded the expected remote infrastructure.

# 🗁 Terraform Import and State Backups

Import modifies Terraform state.

Before large migration operations, preserve a backup of the current state.

For a local backend:

```bash
terraform state pull > terraform-state-backup.json
```

The state file may contain sensitive information.

Store backups securely and restrict access.

For remote backends, use the backend's versioning and recovery capabilities where available.

# 🗁 Importing Existing Resources Does Not Recreate Them

One important property of Terraform import is that it adopts existing resources rather than creating replacement infrastructure.

Example:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

This operation does not create a new EC2 instance.

Instead, it associates the existing instance with a Terraform resource address.

The next Terraform plan compares:

* Terraform configuration.
* Terraform state.
* Actual remote infrastructure.

If these do not agree, Terraform may propose updates or replacement operations.

Always review the plan before applying changes.

# 🗁 Importing Resources with Different Configuration

Suppose an existing EC2 instance uses:

```text
Instance Type: t3.small
```

But the Terraform configuration specifies:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

After import, Terraform may propose changing the instance type.

Example plan:

```text
# aws_instance.web will be updated in-place

~ resource "aws_instance" "web" {
    ~ instance_type = "t3.small" -> "t3.micro"
  }
```

Some attributes require resource replacement instead of in-place updates.

To avoid unintended changes, reconcile the configuration with the desired remote infrastructure before applying.

# 🗁 Importing Resources into Different Terraform States

A resource may need to move from one Terraform state to another.

For example, an existing EC2 instance may be managed by an older Terraform project but needs to move into a new project.

A possible migration workflow is:

1. Back up both states.
2. Identify the resource address in the old state.
3. Remove the resource from the old state without destroying it.
4. Import the resource into the new state.
5. Reconcile the new configuration.
6. Review plans in both projects.
7. Verify that only one Terraform state manages the resource.

Example:

Remove the old state association:

```bash
terraform state rm aws_instance.web
```

Import into the new project:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

This changes Terraform management ownership without intentionally deleting the actual instance.

A migration should be performed carefully to avoid a period in which multiple configurations manage the same resource or neither configuration manages it.

# 🗁 Terraform Import Limitations

Terraform import has several important limitations:

* The resource must be supported by the provider.
* The resource identifier must match the provider's expected format.
* A valid destination resource address is required.
* Traditional import does not automatically create a complete configuration.
* Not all remote attributes are configurable.
* Some resources require additional related resources to be imported separately.
* Provider-specific import behavior may differ.
* Importing a resource does not guarantee that the existing configuration matches it.

Some provider resources represent multiple related remote objects through a single resource, while others require separate imports.

Consult the relevant provider documentation to determine the exact import identifier and behavior.

# 🗁 Common Import Errors

**Resource address does not exist**

Example:

```text
Error: resource address does not exist
```

Possible cause:

The destination resource block is missing or its address is incorrect.

Solution:

Verify the resource declaration and its module or instance address.

**Resource already managed by Terraform**

Example:

```text
Error: resource already managed by Terraform
```

Possible cause:

The remote object is already associated with another resource address in the same state.

Solution:

Inspect the state:

```bash
terraform state list
```

Determine whether the resource needs to be moved or removed from its previous address.

**Invalid import identifier**

Example:

```text
Error: unexpected format for ID
```

Possible cause:

The supplied identifier does not match the provider's expected import format.

Solution:

Check the provider documentation for the correct resource identifier.

**Provider authentication failure**

Example:

```text
Error: error configuring provider credentials
```

Possible cause:

Terraform cannot authenticate with the cloud provider.

Solution:

Verify credentials, permissions, environment variables, and provider configuration.

**Configuration mismatch after import**

Example:

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

Possible cause:

The resource configuration does not match the existing remote infrastructure.

Solution:

Inspect the state and remote attributes, then reconcile the configuration before applying.

# 🗁 Practical Example

Adopt an existing AWS EC2 instance into Terraform management.

Assume an EC2 instance already exists:

```text
Instance ID: i-0123456789abcdef0
Region: us-east-1
Instance Type: t3.small
```

Create a project:

```text
terraform-import-lab/
├── main.tf
├── variables.tf
└── outputs.tf
```

**main.tf**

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
  region = "us-east-1"
}

resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.small"

  tags = {
    Name = "existing-web-server"
  }
}
```

Initialize Terraform:

```bash
terraform init
```

Import the existing instance:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

Inspect the imported resource:

```bash
terraform state show aws_instance.web
```

Review the infrastructure:

```bash
terraform plan
```

If the configuration accurately describes the existing infrastructure, Terraform should ideally report:

```text
No changes. Your infrastructure matches the configuration.
```

The EC2 instance is now managed by Terraform without being recreated.

The example uses illustrative identifiers and assumes the resource attributes and AWS credentials are valid.

# 🗁 Summary

Terraform import brings existing infrastructure under Terraform management.

Key concepts include:

* Adopts existing infrastructure without recreating it.
* Associates remote resource identifiers with Terraform addresses.
* Traditional import uses `terraform import`.
* Declarative imports use configuration `import` blocks.
* Import blocks support plan-and-apply workflows.
* Configuration must be reconciled with actual infrastructure.
* Imported resources become part of Terraform state.
* Resources can be imported into modules and indexed instances.
* State backups are important during migrations.
* Import does not automatically guarantee a no-change execution plan.

Terraform import is an essential capability for migrating existing infrastructure into Infrastructure as Code and establishing consistent infrastructure management.
