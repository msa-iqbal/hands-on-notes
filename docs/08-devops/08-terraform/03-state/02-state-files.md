# Terraform State Files

Terraform state files store the information Terraform needs to track and manage infrastructure resources. They maintain the relationship between Terraform resource addresses and real infrastructure objects while recording resource attributes, dependencies, outputs, and other metadata.

Understanding state files is essential for infrastructure troubleshooting, collaboration, backup management, and state migration.

# 🗁 What Is a Terraform State File?

A Terraform state file is a structured representation of the infrastructure managed by a Terraform configuration.

By default, Terraform stores local state in:

```text
terraform.tfstate
```

Example project structure:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tfstate
└── terraform.tfstate.backup
```

Terraform automatically creates and updates the state file during infrastructure operations.

The state file is not a replacement for Terraform configuration. Configuration describes the desired infrastructure, while state records Terraform's knowledge of managed infrastructure.

# 🗁 Why State Files Are Important

State files provide several important capabilities:

* **Resource tracking:** Records which infrastructure objects Terraform manages.
* **Resource identification:** Maps Terraform resource addresses to real infrastructure identifiers.
* **Attribute storage:** Maintains resource attributes returned by providers.
* **Dependency information:** Helps Terraform understand resource relationships.
* **Change planning:** Provides information needed to calculate infrastructure changes.
* **Output storage:** Stores root-module output values.
* **Metadata management:** Tracks state lineage, serial numbers, and format information.

Without state, Terraform cannot reliably manage previously created resources.

# 🗁 State File Format

Terraform state is stored using JSON serialization.

A simplified state file might look like this:

```json
{
  "version": 4,
  "terraform_version": "1.x",
  "serial": 1,
  "lineage": "example-lineage-id",
  "outputs": {
    "instance_id": {
      "value": "i-0123456789abcdef0",
      "type": "string"
    }
  },
  "resources": [
    {
      "mode": "managed",
      "type": "aws_instance",
      "name": "web",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "attributes": {
            "id": "i-0123456789abcdef0",
            "instance_type": "t3.micro"
          }
        }
      ]
    }
  ]
}
```

This is an illustrative example. Actual state files contain additional metadata and may have different structures depending on resource types and Terraform versions.

# 🗁 Important State File Fields

| Field | Description |
|---|---|
| `version` | State format version. |
| `terraform_version` | Terraform version associated with the snapshot. |
| `serial` | Sequence number of the state snapshot. |
| `lineage` | Identifier distinguishing a state history. |
| `outputs` | Root-module output values. |
| `resources` | Resource and data source records. |
| `provider` | Provider configuration reference associated with a resource. |
| `instances` | Individual instances and their recorded information. |

Two fields are particularly important during state operations:

**Serial number**

The serial number identifies the sequence of state snapshots within a state lineage. Terraform uses it to detect certain stale-state situations.

**Lineage**

The lineage identifies a particular state history. It helps Terraform distinguish unrelated state histories when working with state operations.

# 🗁 Terraform State and Resource Attributes

State records attributes associated with managed resources.

Consider this configuration:

```hcl
resource "local_file" "example" {
  filename = "${path.module}/example.txt"
  content  = "Managed by Terraform"
}
```

After applying it, Terraform records information about the file resource.

Inspect the resource:

```bash
terraform state show local_file.example
```

Example output:

```text
# local_file.example:
resource "local_file" "example" {
    content  = "Managed by Terraform"
    filename = "./example.txt"
    id       = "..."
}
```

The exact attributes depend on the provider and resource schema.

Terraform uses the recorded information when evaluating future infrastructure changes.

# 🗁 State File and Configuration Relationship

Configuration and state serve different purposes.

| Configuration | State |
|---|---|
| Defines desired infrastructure. | Records Terraform's knowledge of managed infrastructure. |
| Written and maintained by developers. | Generated and maintained by Terraform. |
| Uses `.tf` and `.tf.json` files. | Uses state snapshots. |
| Describes resource arguments. | Records resource attributes and metadata. |
| Defines desired outputs. | Stores evaluated root-module output values. |

Example:

Configuration:

```hcl
resource "local_file" "example" {
  filename = "example.txt"
  content  = "Hello Terraform"
}
```

State conceptually records:

```text
Resource address:
local_file.example

Resource identifier:
Provider-generated resource ID

Attributes:
filename = example.txt
content  = Hello Terraform
```

Terraform compares desired configuration with refreshed infrastructure information and the existing state to determine necessary changes.

# 🗁 State File Creation

Terraform creates a state file when it successfully manages infrastructure without an existing state snapshot.

Example workflow:

Initialize:

```bash
terraform init
```

Review changes:

```bash
terraform plan
```

Create infrastructure:

```bash
terraform apply
```

Inspect the generated file:

```bash
ls -la
```

On Windows PowerShell:

```powershell
Get-ChildItem -Force
```

You should see:

```text
terraform.tfstate
```

Terraform updates the state as infrastructure changes are applied.

# 🗁 State File Backups

Terraform may create local state backups when writing updated state.

Common files:

```text
terraform.tfstate
terraform.tfstate.backup
```

The primary state file contains the current snapshot, while the backup may contain a previous snapshot.

Important considerations:

* Backup creation and behavior depend on the backend.
* Remote backends may provide their own versioning and recovery mechanisms.
* Local backup files are not a substitute for independent backups.
* Backups can contain the same sensitive information as the primary state.
* Never assume a backup is current without inspecting its contents and metadata.

Protect both state files and their backups.

# 🗁 Inspecting State Files

Terraform provides commands for examining state without manually parsing JSON.

**Display the current state:**

```bash
terraform show
```

**List tracked resources:**

```bash
terraform state list
```

**Inspect a specific resource:**

```bash
terraform state show local_file.example
```

**Display outputs:**

```bash
terraform output
```

**Retrieve the current state as JSON:**

```bash
terraform show -json
```

**Retrieve the current raw state snapshot:**

```bash
terraform state pull
```

The `terraform show -json` command produces a machine-readable representation of the current state. The `terraform state pull` command retrieves the current raw state snapshot.

These commands are useful for debugging, auditing, and automation.

# 🗁 State File Security

Terraform state files can contain sensitive information even when the corresponding variables or outputs are marked as sensitive.

Potentially sensitive data includes:

* Database credentials.
* API tokens.
* Private keys.
* Connection strings.
* Secret resource attributes.
* Internal network information.
* Cloud infrastructure identifiers.

A state file must be treated as confidential infrastructure data.

**Recommended security controls:**

* Restrict filesystem permissions.
* Encrypt state storage.
* Use secure remote storage.
* Enable access logging where supported.
* Avoid exposing state contents in CI/CD logs.
* Exclude state files from Git repositories.
* Protect backup copies.
* Use least-privilege access policies.
* Rotate credentials if they are exposed.

Example `.gitignore`:

```gitignore
# Terraform working directory
.terraform/

# State files and backups
*.tfstate
*.tfstate.*

# Variable files
*.tfvars
*.tfvars.json

# Crash logs
crash.log
crash.*.log

# Local override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Terraform CLI configuration
.terraformrc
terraform.rc
```

# 🗁 State Files and Git

Terraform state should generally not be committed to Git.

There are several reasons:

1. State may contain sensitive values.
2. State changes frequently during infrastructure operations.
3. Multiple developers can overwrite each other's state.
4. Git does not provide Terraform-aware state locking.
5. State history can expose infrastructure information even after secrets are removed from the latest version.

Instead of storing state in Git, use a supported remote backend with appropriate access control and locking capabilities.

Git should primarily contain Terraform configuration, reusable modules, documentation, and deployment automation.

# 🗁 State File Corruption

State corruption occurs when Terraform cannot properly read or use a state snapshot.

Possible causes include:

* Interrupted state writes.
* Manual modification of state JSON.
* Filesystem problems.
* Incorrect state restoration.
* Incompatible state manipulation.
* Concurrent operations against improperly coordinated state storage.

When state corruption is suspected:

1. Stop concurrent Terraform operations.
2. Preserve the current state file.
3. Preserve available backups.
4. Inspect Terraform error messages.
5. Identify the last known valid snapshot.
6. Restore state using an appropriate recovery procedure.
7. Verify the resource mappings before applying further changes.

For local state, inspect the available backup:

```bash
ls -l terraform.tfstate*
```

For remote state, use the backend's versioning and recovery mechanisms.

Never overwrite the only available state snapshot before confirming that a valid recovery copy exists.

# 🗁 Pulling and Pushing State

Terraform provides commands to retrieve and write raw state snapshots.

**Pull state:**

```bash
terraform state pull
```

This retrieves the current state snapshot and writes it to standard output.

To save a local copy:

```bash
terraform state pull > state-backup.json
```

**Push state:**

```bash
terraform state push state-backup.json
```

The push command uploads a state snapshot to the configured backend.

Terraform performs safety checks involving state lineage and serial numbers. The `-force` option can bypass certain protections and should not be used casually.

Before pushing state:

* Confirm that the snapshot belongs to the intended state lineage.
* Verify its serial number.
* Preserve the current state.
* Ensure no concurrent operation is running.
* Confirm that the state contents are appropriate for the target infrastructure.

`terraform state push` is an advanced recovery and state-management operation, not a normal deployment command.

# 🗁 State File Versioning

Terraform tracks state snapshot versions using metadata such as the state format version and serial number.

These concepts should not be confused with application or infrastructure versioning.

| Version concept | Purpose |
|---|---|
| State format version | Identifies the serialized state structure. |
| Terraform version | Identifies the Terraform version associated with a snapshot. |
| Serial number | Identifies the snapshot's sequence within its lineage. |
| Lineage | Identifies the state history. |
| Provider version | Identifies provider software used to manage resources. |

When upgrading Terraform or providers, follow the upgrade process and review state compatibility requirements.

# 🗁 State File Migration Considerations

State migration moves state management from one storage location or backend to another.

Examples include:

* Local state to remote state.
* One remote backend to another.
* Separate state files into a reorganized infrastructure layout.

Migration must preserve resource mappings and state history.

Important considerations:

* Back up the existing state.
* Verify backend configuration.
* Avoid concurrent state operations.
* Use Terraform's supported migration workflow.
* Check state lineage and serial information.
* Verify resources after migration.
* Test that normal plans do not unexpectedly recreate infrastructure.

The actual migration procedure is covered in the remote-state and state-management topics.

# 🗁 Practical Example

Create a project that manages a local file.

**main.tf**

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

resource "local_file" "application" {
  filename = "${path.module}/application.txt"

  content = <<-EOT
    Application: Web Platform
    Environment: Development
    Managed By: Terraform
  EOT
}

output "application_file" {
  value = local_file.application.filename
}
```

Initialize:

```bash
terraform init
```

Review:

```bash
terraform plan
```

Apply:

```bash
terraform apply
```

Inspect state files:

```bash
ls -la terraform.tfstate*
```

List tracked resources:

```bash
terraform state list
```

Inspect the resource:

```bash
terraform state show local_file.application
```

Display the state:

```bash
terraform show
```

Export a backup:

```bash
terraform state pull > state-backup.json
```

Inspect the state as JSON:

```bash
terraform show -json
```

Finally, destroy the resource:

```bash
terraform destroy
```

This exercise demonstrates state creation, inspection, backup, and resource tracking.

# 🗁 Common Mistakes

**Manually deleting the state file**

Deleting state does not delete the actual infrastructure. Terraform can lose track of resources that still exist.

**Committing state to Git**

State files may expose credentials and other confidential infrastructure information.

**Editing state JSON directly**

Manual edits can damage resource mappings and metadata. Use supported Terraform state commands.

**Confusing state backups with remote backups**

A local backup may be lost if the local machine or project directory is damaged.

**Pushing an incorrect state snapshot**

An incorrect snapshot can disconnect Terraform's resource tracking from actual infrastructure.

**Ignoring state locking**

Concurrent operations can cause state conflicts when the backend does not properly coordinate access.

# 🗁 Best Practices

* Keep state files out of source control.
* Protect state and backup files with strict access permissions.
* Use remote state for team environments.
* Enable backend locking where supported.
* Maintain versioned and recoverable backups.
* Use Terraform commands to inspect state.
* Avoid manual JSON modifications.
* Verify state lineage and serial numbers during recovery.
* Review Terraform and provider compatibility before upgrades.
* Test state restoration procedures periodically.
* Treat all state snapshots as potentially sensitive.

# 🗁 Summary

Terraform state files are structured records of Terraform-managed infrastructure.

Important concepts include:

* The default local state file is `terraform.tfstate`.
* State uses JSON serialization.
* State records resource attributes, outputs, and metadata.
* Resource addresses connect configuration to infrastructure.
* State backups help recover previous snapshots.
* `terraform state pull` retrieves raw state.
* `terraform state push` writes a state snapshot.
* State files must be protected and excluded from version control.
* State migration and recovery require careful handling of lineage and serial information.

Understanding state files provides the foundation for remote state, state locking, and advanced state management.
