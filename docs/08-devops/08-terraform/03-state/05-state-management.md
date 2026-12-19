# Terraform State Management

Terraform state management involves inspecting, modifying, importing, moving, and maintaining the relationship between Terraform configuration and real infrastructure resources.

State management becomes especially important when infrastructure evolves, resources are reorganized, existing infrastructure is adopted into Terraform, or state recovery is required.

Terraform provides dedicated commands for managing state without manually editing the underlying JSON state file.

# 🗁 What Is State Management?

Terraform state management is the process of maintaining accurate resource tracking.

For example, Terraform might manage:

```text
aws_instance.web
aws_security_group.application
aws_vpc.main
aws_subnet.private
```

If a resource is renamed in configuration, moved into a module, or created outside Terraform, the state must be updated appropriately.

State management helps maintain the relationship between:

* Terraform resource addresses.
* Real infrastructure objects.
* Provider-generated resource identifiers.
* Resource attributes.
* Dependency relationships.

# 🗁 Terraform State Management Commands

Terraform provides several commands for inspecting and modifying state.

| Command | Purpose |
|---|---|
| `terraform state list` | Lists tracked resources. |
| `terraform state show` | Displays resource details. |
| `terraform state mv` | Moves a resource address. |
| `terraform state rm` | Removes a resource from state. |
| `terraform state pull` | Retrieves the current raw state. |
| `terraform state push` | Writes a state snapshot. |
| `terraform import` | Imports an existing resource into state. |
| `terraform state replace-provider` | Replaces provider references in state. |

These commands should be used carefully because state modifications affect Terraform's understanding of infrastructure.

# 🗁 Listing Resources

Use `terraform state list` to display resources tracked by the current state.

```bash
terraform state list
```

Example output:

```text
aws_instance.web
aws_security_group.application
aws_vpc.main
aws_subnet.private
```

Filter resources using an address pattern:

```bash
terraform state list aws_instance
```

List resources belonging to a module:

```bash
terraform state list module.network
```

This command is useful when:

* Auditing managed infrastructure.
* Finding a resource address.
* Preparing state migration.
* Troubleshooting missing resources.
* Reviewing module-managed resources.

# 🗁 Inspecting Resource State

Use `terraform state show` to inspect a particular resource.

```bash
terraform state show aws_instance.web
```

Example output:

```text
# aws_instance.web:
resource "aws_instance" "web" {
    ami           = "ami-0123456789abcdef0"
    instance_type = "t3.micro"
    id            = "i-0123456789abcdef0"
    subnet_id     = "subnet-0123456789abcdef0"
}
```

The output displays attributes recorded in the current state.

For nested module resources:

```bash
terraform state show module.network.aws_vpc.main
```

This command is particularly useful when investigating resource identifiers and recorded configuration attributes.

# 🗁 Moving Resource Addresses

Use `terraform state mv` when a resource's address changes but the underlying infrastructure object should remain the same.

For example, suppose the original configuration contains:

```hcl
resource "local_file" "old_file" {
  filename = "example.txt"
  content  = "Managed by Terraform"
}
```

You rename the resource:

```hcl
resource "local_file" "new_file" {
  filename = "example.txt"
  content  = "Managed by Terraform"
}
```

Without updating state, Terraform may interpret the change as removing one resource and creating another.

Move the state address:

```bash
terraform state mv \
  local_file.old_file \
  local_file.new_file
```

Terraform now associates the existing tracked object with the new resource address.

The command does not rename the actual file. It updates Terraform's resource tracking.

# 🗁 Moving Resources into Modules

State movement is also useful when reorganizing Terraform configurations into reusable modules.

Original configuration:

```hcl
resource "local_file" "application" {
  filename = "application.txt"
  content  = "Application configuration"
}
```

New module structure:

```text
terraform-project/
├── main.tf
└── modules/
    └── application/
        └── main.tf
```

Module resource:

```hcl
resource "local_file" "application" {
  filename = "application.txt"
  content  = "Application configuration"
}
```

Move the resource:

```bash
terraform state mv \
  local_file.application \
  module.application.local_file.application
```

This preserves the existing resource association under its new module address.

For configuration refactoring, Terraform also supports declarative `moved` blocks.

Example:

```hcl
moved {
  from = local_file.application
  to   = module.application.local_file.application
}
```

A `moved` block communicates the address change through configuration and allows Terraform to update the state mapping during planning.

Use declarative `moved` blocks when the refactoring should be reproducible and documented in version control.

# 🗁 Removing Resources from State

Use `terraform state rm` to stop Terraform from tracking a resource without deleting the actual infrastructure object.

Example:

```bash
terraform state rm local_file.application
```

After removal:

* Terraform no longer tracks the resource.
* The actual file remains on disk.
* Terraform may attempt to create the resource again if the resource block remains in configuration.

This command is useful when:

* Transferring infrastructure ownership.
* Removing incorrect resource tracking.
* Preparing resources for management by another Terraform state.
* Correcting state configuration.

**Important distinction:**

| Operation | State entry | Real infrastructure |
|---|---|---|
| `terraform state rm` | Removed | Remains |
| `terraform destroy` | Removed after successful destruction | Destroyed |
| `terraform state mv` | Address changed | Remains |

If the resource should no longer be managed, also update the Terraform configuration appropriately.

# 🗁 Importing Existing Infrastructure

Terraform import allows existing infrastructure to become managed by Terraform without recreating it.

Suppose a cloud virtual machine was created manually and must now be managed through Terraform.

First, define the resource configuration:

```hcl
resource "aws_instance" "existing" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

Import the existing resource:

```bash
terraform import \
  aws_instance.existing \
  i-0123456789abcdef0
```

The import operation associates the existing infrastructure object with the Terraform resource address.

The command does not automatically generate a complete configuration for every resource.

Review the imported state:

```bash
terraform state show aws_instance.existing
```

Then ensure the Terraform configuration accurately represents the imported infrastructure.

Run:

```bash
terraform plan
```

Review any proposed changes carefully.

# 🗁 Declarative Import Blocks

Modern Terraform supports declarative imports through `import` blocks.

Example:

```hcl
import {
  to = aws_instance.existing
  id = "i-0123456789abcdef0"
}
```

Define the resource:

```hcl
resource "aws_instance" "existing" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

Generate an import plan:

```bash
terraform plan
```

Apply the import:

```bash
terraform apply
```

Declarative import is useful because the import operation can be reviewed as part of a normal Terraform plan and maintained in version control.

Terraform also provides configuration generation for supported import workflows:

```bash
terraform plan -generate-config-out=generated.tf
```

This can generate resource configuration for import targets that do not already have a resource configuration.

Generated configuration should be reviewed and refined before use.

# 🗁 Replacing Provider References

Use `terraform state replace-provider` when provider source addresses change.

For example, replacing an old provider source with a new provider source:

```bash
terraform state replace-provider \
  registry.terraform.io/-/local \
  registry.terraform.io/hashicorp/local
```

Terraform updates provider references in the state.

The exact source addresses must match the providers currently recorded in the state and the intended replacement provider.

After replacing a provider:

```bash
terraform init
terraform plan
```

Verify that the configuration uses the intended provider and that the resulting plan is correct.

# 🗁 State File Backup Before Modification

Before performing state-changing operations, preserve the current state.

For local state:

```bash
cp terraform.tfstate terraform.tfstate.backup
```

On Windows PowerShell:

```powershell
Copy-Item terraform.tfstate terraform.tfstate.backup
```

For a backend that supports state pulling:

```bash
terraform state pull > state-backup.json
```

Keep backup files in a secure location because they may contain sensitive infrastructure information.

For remote backends, also consider native versioning and recovery features.

# 🗁 State Management with Modules

Terraform resource addresses can contain module paths.

Example:

```text
module.network.aws_vpc.main
module.network.aws_subnet.private
module.application.aws_instance.web
module.database.aws_db_instance.main
```

A module address identifies a resource within a particular module instance.

List module resources:

```bash
terraform state list module.network
```

Inspect a module resource:

```bash
terraform state show module.network.aws_vpc.main
```

Move a resource between module locations:

```bash
terraform state mv \
  module.network.aws_subnet.private \
  module.infrastructure.aws_subnet.private
```

When refactoring modules, verify that the new module configuration preserves the resource's intended arguments and dependencies.

# 🗁 State Management and Resource Count

Terraform can manage multiple instances of a resource through `count`.

Example:

```hcl
resource "local_file" "application" {
  count    = 2
  filename = "application-${count.index}.txt"
  content  = "Application instance ${count.index}"
}
```

The resource addresses become:

```text
local_file.application[0]
local_file.application[1]
```

Inspect all instances:

```bash
terraform state list
```

Inspect one instance:

```bash
terraform state show 'local_file.application[0]'
```

Move a specific instance:

```bash
terraform state mv \
  'local_file.application[0]' \
  'local_file.application[1]'
```

Be careful when moving indexed instances because the destination address may already exist.

# 🗁 State Management with for_each

Terraform also supports resource instances created through `for_each`.

Example:

```hcl
resource "local_file" "application" {
  for_each = {
    api    = "API service"
    worker = "Background worker"
  }

  filename = "${each.key}.txt"
  content  = each.value
}
```

The state addresses become:

```text
local_file.application["api"]
local_file.application["worker"]
```

Inspect a specific instance:

```bash
terraform state show 'local_file.application["api"]'
```

Move an instance:

```bash
terraform state mv \
  'local_file.application["api"]' \
  'local_file.application["backend"]'
```

When using `for_each`, quote resource addresses carefully to prevent shell interpretation problems.

# 🗁 State Management Across Environments

Production infrastructure should generally have a separate state from development and staging infrastructure.

Example:

```text
terraform-state/
├── development/
│   ├── network.tfstate
│   └── application.tfstate
├── staging/
│   ├── network.tfstate
│   └── application.tfstate
└── production/
    ├── network.tfstate
    └── application.tfstate
```

Separate state files provide:

* Independent infrastructure lifecycles.
* Environment-specific access controls.
* Reduced operational coupling.
* Smaller state snapshots.
* Easier recovery and troubleshooting.

Never point multiple independent environments at the same state object.

# 🗁 Terraform State Recovery

State recovery restores Terraform's resource tracking after corruption, accidental modification, or failed migration.

A general recovery process:

1. Stop active Terraform operations.
2. Preserve the current state.
3. Identify the last known valid state snapshot.
4. Verify the snapshot's lineage and serial information.
5. Restore state using the appropriate backend recovery procedure.
6. Inspect tracked resources.
7. Run a Terraform plan.
8. Investigate unexpected changes before applying.

For a local state backup:

```bash
cp terraform.tfstate.backup terraform.tfstate
```

For a remote backend, use its supported recovery mechanism or a carefully validated state push procedure.

Do not restore an old state snapshot blindly. Infrastructure may have changed after that snapshot was created.

# 🗁 State Management and Refresh

Terraform refreshes its knowledge of infrastructure through provider reads.

The normal workflow is:

```bash
terraform plan
```

Terraform refreshes managed resource information as part of planning by default, unless refresh behavior is disabled.

You can also run:

```bash
terraform apply -refresh-only
```

This creates a plan to update state and root-module outputs to reflect changes detected in the real infrastructure without proposing normal configuration changes to infrastructure.

Review the plan before applying.

The older `terraform refresh` command is deprecated. Prefer the refresh-only planning and apply workflow.

# 🗁 Common State Management Mistakes

**Deleting state without preserving infrastructure ownership**

Terraform loses its resource mappings even though the infrastructure may still exist.

**Moving resources without updating configuration**

Terraform may plan to destroy or recreate resources because the configuration and state addresses no longer match.

**Removing state entries without understanding the result**

The infrastructure remains, but Terraform may attempt to create another resource with the same intended configuration.

**Importing resources without matching configuration**

Terraform may propose unwanted changes immediately after import.

**Editing state JSON manually**

Direct changes can introduce invalid resource mappings or metadata.

**Using stale state backups**

An older snapshot may not represent the current infrastructure.

**Running state commands during active operations**

Concurrent modifications can create conflicts even when the backend provides locking.

# 🗁 Best Practices

* Back up state before performing destructive state operations.
* Prefer declarative `moved` blocks for configuration refactoring.
* Use declarative `import` blocks for reproducible import workflows.
* Inspect resource addresses before moving or removing resources.
* Keep Terraform configuration synchronized with state changes.
* Use remote state with locking for collaborative environments.
* Separate environments and infrastructure ownership boundaries.
* Review plans after imports, migrations, and state refactoring.
* Avoid direct state JSON modifications.
* Protect backups and exported state snapshots.
* Document manual state operations.
* Verify actual infrastructure before restoring older snapshots.

# 🗁 Practical Example

Create a Terraform project:

```text
terraform-state-lab/
├── main.tf
└── versions.tf
```

Define a resource:

```hcl
resource "local_file" "old_name" {
  filename = "application.txt"
  content  = "Terraform State Management"
}
```

Initialize Terraform:

```bash
terraform init
```

Create the resource:

```bash
terraform apply
```

List tracked resources:

```bash
terraform state list
```

Inspect the resource:

```bash
terraform state show local_file.old_name
```

Rename the resource in configuration:

```hcl
resource "local_file" "new_name" {
  filename = "application.txt"
  content  = "Terraform State Management"
}
```

Move the state address:

```bash
terraform state mv \
  local_file.old_name \
  local_file.new_name
```

Verify the new address:

```bash
terraform state list
```

Inspect the resulting plan:

```bash
terraform plan
```

The plan should not recreate the file simply because its Terraform resource address changed.

Finally, remove the resource from Terraform management without deleting the actual file:

```bash
terraform state rm local_file.new_name
```

Verify that the file still exists:

```bash
ls -l application.txt
```

This exercise demonstrates resource inspection, state movement, plan verification, and state removal.

# 🗁 Summary

Terraform state management maintains the relationship between Terraform configuration and real infrastructure.

Important operations include:

* `terraform state list` for resource discovery.
* `terraform state show` for resource inspection.
* `terraform state mv` for changing resource addresses.
* `terraform state rm` for removing resource tracking.
* `terraform import` for importing existing infrastructure.
* Declarative `import` blocks for reproducible imports.
* `terraform state replace-provider` for updating provider references.
* State backups and recovery procedures for protecting infrastructure tracking.
* Refresh-only operations for reconciling state with real infrastructure.

With state management understood, the Terraform state section is complete. The next section introduces reusable Terraform modules and their structure.
