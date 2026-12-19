# Terraform State Basics

Terraform state is a critical component of Terraform's infrastructure management system. It records information about the resources Terraform manages and maintains the relationship between configuration files and real infrastructure.

Without state, Terraform would have difficulty determining which infrastructure objects it manages, what their current attributes are, and what changes are required to reach the desired configuration.

# 🗁 What Is Terraform State?

Terraform state is a data structure that stores information about managed infrastructure.

It maintains a mapping between resources declared in Terraform configuration and their corresponding real-world infrastructure objects.

For example, consider this configuration:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

After applying the configuration, Terraform records information about the created instance in its state.

Conceptually, the state maintains a relationship similar to:

```text
Terraform Configuration
        |
        v
aws_instance.web
        |
        v
Terraform State
        |
        v
Real Infrastructure
        |
        v
AWS EC2 Instance
```

Terraform uses this information to determine whether infrastructure must be created, updated, replaced, or destroyed.

# 🗁 Why Terraform Needs State

Terraform uses state for several important purposes.

**Resource tracking**

State records which infrastructure resources Terraform manages.

**Resource mapping**

State connects Terraform resource addresses with real infrastructure identifiers.

**Change detection**

Terraform compares the current configuration with recorded state and refreshed infrastructure information to determine necessary changes.

**Dependency management**

State and resource references help Terraform understand relationships between managed resources.

**Metadata storage**

State stores information such as resource attributes, dependencies, and provider-related metadata.

**Performance optimization**

State allows Terraform to maintain information about infrastructure without querying every possible object during every operation.

# 🗁 How Terraform State Works

Terraform uses configuration, state, and provider APIs to manage infrastructure.

A simplified workflow:

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["Terraform Plan"]
    C["Existing State"] --> B
    D["Provider APIs"] --> B
    B --> E["Execution Plan"]
    E --> F["Terraform Apply"]
    F --> G["Infrastructure Changes"]
    F --> H["Updated State"]
```

The process works as follows:

1. Terraform reads configuration files.
2. Terraform loads the existing state.
3. Terraform obtains relevant information about infrastructure through provider operations.
4. Terraform calculates the difference between the desired and existing infrastructure.
5. Terraform creates an execution plan.
6. Terraform applies approved changes.
7. Terraform updates the state to reflect the managed infrastructure.

The exact provider refresh behavior depends on the command and options used. For example, `terraform plan -refresh=false` disables the normal refresh operation.

# 🗁 Terraform State File

By default, Terraform stores state locally in a file named:

```text
terraform.tfstate
```

A typical project structure:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tfstate
└── terraform.tfstate.backup
```

The state file is generated and managed by Terraform.

Do not manually edit the state file as a normal configuration-management practice.

Terraform provides dedicated commands for inspecting and modifying state safely.

# 🗁 State File Structure

Terraform state uses JSON serialization.

A simplified example:

```json
{
  "version": 4,
  "terraform_version": "1.x",
  "serial": 1,
  "lineage": "example-lineage-id",
  "outputs": {},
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
            "instance_type": "t3.micro",
            "ami": "ami-0123456789abcdef0"
          }
        }
      ]
    }
  ]
}
```

This is an illustrative structure, not a complete representation of every state file.

Important state metadata includes:

| Field | Purpose |
|---|---|
| `version` | State file format version. |
| `terraform_version` | Terraform version associated with the state snapshot. |
| `serial` | State snapshot sequence number. |
| `lineage` | Identifier used to distinguish state histories. |
| `outputs` | Root-module output values. |
| `resources` | Recorded managed resources and data sources. |

The state structure is an implementation detail. Use Terraform commands and supported state operations rather than depending on undocumented JSON internals.

# 🗁 Resource Addresses in State

Terraform identifies managed objects using resource addresses.

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

Its resource address is:

```text
aws_instance.web
```

For a resource using `count`:

```hcl
resource "aws_instance" "web" {
  count = 3

  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

Resource addresses include instance indexes:

```text
aws_instance.web[0]
aws_instance.web[1]
aws_instance.web[2]
```

For a resource using `for_each`:

```hcl
resource "aws_instance" "web" {
  for_each = {
    production = "t3.large"
    staging    = "t3.small"
  }

  ami           = "ami-0123456789abcdef0"
  instance_type = each.value
}
```

Resource addresses include map keys:

```text
aws_instance.web["production"]
aws_instance.web["staging"]
```

These addresses are important when inspecting, importing, moving, or removing resources from state.

# 🗁 Local State

Local state is the default storage mechanism when a Terraform backend is not configured.

Terraform stores state in the working directory.

Default file:

```text
terraform.tfstate
```

A backup may also be created:

```text
terraform.tfstate.backup
```

Advantages:

* Simple to configure.
* No remote storage infrastructure required.
* Convenient for individual learning environments.
* Useful for isolated experiments.

Disadvantages:

* Difficult to share safely across a team.
* Concurrent operations can create coordination problems.
* State may be lost if the working directory or computer is damaged.
* State files can contain sensitive information.
* Collaboration requires additional state-management practices.

Local state is suitable for learning and small experiments, but shared infrastructure generally benefits from remote state.

# 🗁 State Refresh

Terraform refreshes its knowledge of infrastructure by querying providers.

This helps identify changes made outside Terraform.

Example:

```bash
terraform plan
```

During a normal plan, Terraform attempts to refresh relevant managed resource information before calculating the proposed changes.

Suppose Terraform records:

```text
instance_type = "t3.micro"
```

But someone manually changes the instance type in the cloud console.

Terraform may detect that the actual infrastructure differs from its recorded state and configuration.

The resulting plan depends on the provider's behavior and the resource's configuration.

**Refresh-only planning:**

```bash
terraform plan -refresh-only
```

This generates a plan focused on updating state to reflect observed remote infrastructure changes.

**Apply a refresh-only plan:**

```bash
terraform apply -refresh-only
```

This updates state without attempting to modify the remote infrastructure to match the configuration.

The older standalone `terraform refresh` command is deprecated. Prefer the refresh-only workflow.

# 🗁 Inspecting Terraform State

Terraform provides commands for inspecting state information.

**List managed objects:**

```bash
terraform state list
```

Example:

```text
aws_instance.web
aws_security_group.web
aws_vpc.main
```

**Show a specific resource:**

```bash
terraform state show aws_instance.web
```

**Display outputs:**

```bash
terraform output
```

**Display state as JSON:**

```bash
terraform show -json
```

**Display the current state in a readable format:**

```bash
terraform show
```

These commands help developers understand which objects Terraform currently tracks.

Remember that state inspection can expose sensitive values.

# 🗁 Terraform State Lifecycle

State changes throughout the infrastructure lifecycle.

```mermaid
flowchart TD
    A["Initialize Terraform"] --> B["No Existing State"]
    B --> C["Create Infrastructure"]
    C --> D["Generate State"]
    D --> E["Update Configuration"]
    E --> F["Plan Changes"]
    F --> G["Apply Changes"]
    G --> H["Update State"]
    H --> I["Manage Infrastructure"]
    I --> J["Destroy Resources"]
    J --> K["Update or Remove State Entries"]
```

Typical lifecycle stages:

1. Initialize the Terraform working directory.
2. Create infrastructure resources.
3. Generate the initial state.
4. Update configuration as requirements change.
5. Calculate infrastructure differences.
6. Apply infrastructure changes.
7. Update state with the latest information.
8. Destroy resources when they are no longer required.

Terraform state is not simply a record of the initial deployment. It evolves as Terraform manages infrastructure.

# 🗁 State and Infrastructure Drift

Infrastructure drift occurs when actual infrastructure differs from the configuration or state Terraform expects.

Common causes include:

* Manual changes through cloud consoles.
* Changes made by external automation.
* Infrastructure modifications by another team.
* Changes made through another Terraform state.
* Provider-side changes or externally managed settings.

Example:

Terraform configuration:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

An administrator manually changes the instance type to `t3.large`.

Terraform can detect the difference during planning and may propose changing the instance back to `t3.micro`.

A drift inspection workflow:

```bash
terraform plan -refresh-only
```

Review the proposed state updates before applying them.

To reconcile infrastructure with the declared configuration:

```bash
terraform plan
terraform apply
```

The exact action depends on the resource schema, provider behavior, and configuration.

# 🗁 State and Dependency Relationships

Terraform uses dependency information to determine safe resource operation order.

Example:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "web" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

The subnet depends on the VPC.

Terraform creates the VPC before creating the subnet and considers the dependency when planning changes and destruction.

```mermaid
flowchart TD
    A["aws_vpc.main"] --> B["aws_subnet.web"]
```

State records dependency-related metadata that helps Terraform manage infrastructure consistently.

# 🗁 State Locking

State locking prevents multiple Terraform operations from modifying the same state simultaneously when the configured backend supports locking.

Without locking, concurrent operations could interfere with each other and cause inconsistent state updates.

Example:

```text
Developer A
    |
    v
Terraform Apply
    |
    v
State Lock Acquired
    |
    v
State Updated
    |
    v
Lock Released

Developer B
    |
    v
Waits or Receives Lock Error
```

State locking behavior depends on the backend.

Local state does not provide the same distributed locking capability required for multi-user collaboration.

For remote state, use a backend that supports locking and follow its documented locking configuration.

# 🗁 State Security

Terraform state can contain sensitive information, including:

* Database passwords.
* API credentials.
* Private keys.
* Connection strings.
* Infrastructure identifiers.
* Secret resource attributes.

Marking a variable or output as sensitive does not guarantee that its value is absent from state.

Important security practices:

* Restrict state file access.
* Encrypt state storage at rest.
* Use secure transport when accessing remote state.
* Enable access logging where supported.
* Avoid committing state files to version control.
* Protect state backups.
* Use appropriate IAM or access-control policies.
* Keep credentials outside ordinary configuration files.
* Use secret-management systems for sensitive values.

A common `.gitignore` configuration:

```gitignore
# Terraform working directory
.terraform/

# Terraform state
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

# CLI configuration
.terraformrc
terraform.rc
```

Do not commit state files or backup state files to a public repository.

# 🗁 State Backups

Terraform may create local state backups when updating state.

Example:

```text
terraform.tfstate
terraform.tfstate.backup
```

Backups can help recover from accidental state modifications.

However, a local backup is not a complete disaster-recovery strategy.

For important infrastructure:

* Use remote state with versioning where available.
* Maintain protected backups.
* Restrict access to historical state versions.
* Test restoration procedures.
* Document recovery responsibilities.

State backups must receive the same security protection as the active state file.

# 🗁 Common State Commands

| Command | Purpose |
|---|---|
| `terraform state list` | Lists resources tracked in state. |
| `terraform state show ADDRESS` | Displays details of a tracked resource. |
| `terraform state pull` | Retrieves the current state snapshot. |
| `terraform state mv` | Moves a resource address within state. |
| `terraform state rm` | Removes a resource from state tracking. |
| `terraform state replace-provider` | Replaces a provider source address in state. |
| `terraform show` | Displays the current state or a saved plan. |
| `terraform output` | Displays root-module outputs. |

State modification commands should be used carefully, with a verified backup and an understanding of the infrastructure consequences.

# 🗁 Practical Example

Create a simple local Terraform project.

**main.tf**

```hcl
terraform {
  required_version = ">= 1.5.0"
}

resource "local_file" "example" {
  filename = "${path.module}/example.txt"
  content  = "Managed by Terraform"
}

output "file_path" {
  value = local_file.example.filename
}
```

Initialize the project:

```bash
terraform init
```

Review the proposed changes:

```bash
terraform plan
```

Create the resource:

```bash
terraform apply
```

Inspect tracked resources:

```bash
terraform state list
```

Example:

```text
local_file.example
```

Inspect the resource:

```bash
terraform state show local_file.example
```

Display the state:

```bash
terraform show
```

Display the output:

```bash
terraform output file_path
```

Inspect state JSON:

```bash
terraform show -json
```

Destroy the resource:

```bash
terraform destroy
```

This exercise demonstrates how Terraform state tracks a resource throughout its lifecycle.

# 🗁 Common Mistakes

**Deleting the state file manually**

Deleting state does not delete the actual infrastructure. Terraform may lose its mapping to existing resources and attempt to create duplicates.

**Committing state files to Git**

State files can contain sensitive infrastructure information and must be excluded from source control.

**Editing state JSON directly**

Manual editing can introduce invalid or inconsistent state. Use Terraform's supported state commands.

**Assuming state always reflects live infrastructure**

External changes may cause drift. Use planning and refresh operations to inspect the actual infrastructure.

**Running concurrent operations without locking**

Concurrent operations against shared state can cause conflicts or inconsistent updates.

**Treating local backups as complete disaster recovery**

Local backups may be lost together with the working directory. Use protected remote storage and versioned backups for important environments.

# 🗁 Best Practices

* Understand the relationship between configuration, state, and real infrastructure.
* Use remote state for shared production environments.
* Enable state locking when supported by the backend.
* Protect state files as sensitive data.
* Keep state files out of version control.
* Use Terraform commands for state inspection and modification.
* Review plans before applying infrastructure changes.
* Maintain secure and tested state backups.
* Monitor infrastructure drift.
* Restrict access to state snapshots and historical versions.
* Document state ownership and recovery procedures.

# 🗁 Summary

Terraform state is the foundation of Terraform's infrastructure tracking system.

Important concepts include:

* State maps Terraform resources to real infrastructure.
* The default local state file is `terraform.tfstate`.
* Resource addresses identify objects managed by Terraform.
* State supports planning, dependency tracking, and change detection.
* Refresh operations help detect infrastructure drift.
* State locking protects shared state from concurrent modifications when supported.
* State files can contain sensitive information.
* Terraform provides dedicated commands for inspecting and managing state.

Understanding state is essential before working with remote backends, state locking, state migration, and advanced state management.
