# Terraform Module Versioning

Terraform module versioning is the practice of assigning identifiable versions to reusable modules so that infrastructure configurations can depend on specific, predictable module releases.

As infrastructure projects grow, modules evolve. Developers may add features, fix bugs, change input variables, modify outputs, or introduce new resources.

Without versioning, an update to a shared module can unexpectedly affect existing infrastructure deployments.

Module versioning provides a controlled way to distribute changes while maintaining compatibility.

# 🗁 Why Module Versioning Matters

Consider an organization using a shared network module across several environments.

```text
Infrastructure Project
├── Development
│   └── Network Module
├── Staging
│   └── Network Module
└── Production
    └── Network Module
```

If the shared module changes, every environment using an unpinned source may receive different configuration.

Versioning allows each environment to use an explicitly selected release.

For example:

* Development uses module version `2.0.0`.
* Staging uses module version `1.5.0`.
* Production uses module version `1.4.2`.

This allows teams to test new releases before adopting them in production.

# 🗁 Semantic Versioning

A widely used versioning convention is Semantic Versioning (SemVer).

The version format is:

```text
MAJOR.MINOR.PATCH
```

Example:

```text
2.4.1
```

Each component has a specific meaning.

| Component | Meaning | Example |
|---|---|---|
| MAJOR | Incompatible or breaking changes | `2.0.0` |
| MINOR | Backward-compatible functionality | `2.4.0` |
| PATCH | Backward-compatible bug fixes | `2.4.1` |

**Major version**

Increment the major version when introducing breaking changes.

Examples:

* Renaming required input variables.
* Removing existing outputs.
* Changing variable types incompatibly.
* Changing resource behavior in a way that breaks consumers.

**Minor version**

Increment the minor version when adding backward-compatible functionality.

Examples:

* Adding optional variables.
* Introducing additional outputs.
* Supporting new configuration options.
* Adding new optional resources.

**Patch version**

Increment the patch version for backward-compatible fixes.

Examples:

* Correcting an incorrect expression.
* Fixing a resource tagging issue.
* Improving validation without changing the public interface.
* Updating documentation.

Example release progression:

```text
1.0.0
1.0.1
1.0.2
1.1.0
1.2.0
2.0.0
```

# 🗁 Versioning Local Modules

Local module sources reference directories within the current project.

Example:

```hcl
module "network" {
  source = "./modules/network"
}
```

A local module source does not support selecting a module release through the `version` argument.

To manage local module versions, teams can use:

* Git repositories and tags.
* Separate release branches.
* Versioned module directories.
* Monorepo release-management conventions.

Example directory structure:

```text
terraform-project/
├── main.tf
└── modules/
    ├── network-v1/
    ├── network-v2/
    └── network-v3/
```

Then select a specific implementation:

```hcl
module "network" {
  source = "./modules/network-v2"
}
```

This approach works but can create duplication. Version-controlled Git sources are generally more scalable.

# 🗁 Versioning Terraform Registry Modules

Terraform Registry modules support version constraints through the `version` argument.

Example:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"

  name = "production-vpc"
  cidr = "10.0.0.0/16"
}
```

This selects version `5.0.0` of the module.

The `version` argument is supported for modules from registries that provide versioned module releases.

It is not used for ordinary local directory sources or Git sources.

# 🗁 Terraform Module Version Constraints

Terraform supports version constraints for Registry modules.

Common constraint operators include:

| Operator | Meaning |
|---|---|
| `=` | Exact version |
| `!=` | Exclude a version |
| `>` | Greater than |
| `>=` | Greater than or equal |
| `<` | Less than |
| `<=` | Less than or equal |
| `~>` | Pessimistic constraint |

Examples:

```hcl
version = "5.0.0"
```

Selects exactly version `5.0.0`.

```hcl
version = ">= 5.0.0"
```

Allows version `5.0.0` or later, including later major versions.

```hcl
version = ">= 5.0.0, < 6.0.0"
```

Allows versions starting from `5.0.0` but excludes version `6.0.0` and later.

```hcl
version = "~> 5.0"
```

Allows versions `5.x` starting at `5.0`, but excludes `6.0` and later.

```hcl
version = "~> 5.2.0"
```

Allows versions starting at `5.2.0` but below `5.3.0`.

For production infrastructure, choose constraints that balance controlled upgrades with the required flexibility.

# 🗁 Versioning Git-Based Modules

Terraform supports Git repositories as module sources.

Example:

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git"
}
```

To select a particular Git tag:

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=v1.2.0"
}
```

The `ref` query parameter can select:

* Git tags.
* Branches.
* Commit hashes.

**Select a branch:**

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=main"
}
```

**Select a tag:**

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=v1.2.0"
}
```

**Select a commit:**

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=8c5a3d1"
}
```

Tags and commit references provide more predictable deployments than tracking a moving branch.

# 🗁 Creating Versioned Module Releases

A Git-based module can be released using annotated tags.

Example workflow:

**Check repository status:**

```bash
git status
```

**Commit module changes:**

```bash
git add .
git commit -m "Add network module configuration"
```

**Create a release tag:**

```bash
git tag -a v1.0.0 -m "Release network module v1.0.0"
```

**Push the commit:**

```bash
git push origin main
```

**Push the release tag:**

```bash
git push origin v1.0.0
```

Consumers can now reference the release:

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=v1.0.0"
}
```

A release tag should point to a stable, tested commit.

Avoid moving or reusing an existing release tag because consumers may receive different code under the same version identifier.

# 🗁 Module Versioning in a Monorepo

A monorepo stores multiple modules in one Git repository.

Example:

```text
terraform-modules/
├── modules/
│   ├── network/
│   ├── compute/
│   └── database/
├── examples/
│   ├── network/
│   ├── compute/
│   └── database/
└── README.md
```

Terraform supports selecting a subdirectory using the `//` source syntax.

Example:

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-modules.git//modules/network?ref=v1.0.0"
}
```

The source points to the `modules/network` directory at the specified Git reference.

A monorepo can use repository-wide tags or a coordinated release strategy for individual modules.

If modules need independent release schedules, teams should define a clear tagging convention and avoid ambiguous release references.

# 🗁 Terraform Lock File and Module Versions

Terraform uses `.terraform.lock.hcl` to record selected provider versions and checksums.

Example:

```hcl
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.40.0"
  constraints = "~> 5.0"

  hashes = [
    "h1:example-checksum"
  ]
}
```

The lock file helps maintain consistent provider selections across environments.

An important distinction:

* Provider selections and checksums are recorded in `.terraform.lock.hcl`.
* Module version selections are recorded in Terraform's initialization metadata under `.terraform/modules/modules.json`.

The dependency lock file does not lock Registry module versions in the same way that it locks provider versions.

For reproducible module dependencies, use explicit module versions or immutable Git references.

# 🗁 Upgrading Module Versions

When a module has a newer release, update its version constraint or source reference.

Before:

```hcl
module "network" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
}
```

After:

```hcl
module "network" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.1.0"
}
```

Initialize Terraform to download the selected module version:

```bash
terraform init
```

For an intentional module upgrade, Terraform also supports:

```bash
terraform init -upgrade
```

The upgrade option updates eligible dependencies within their configured constraints.

Review the proposed infrastructure changes:

```bash
terraform plan
```

Do not assume that a module upgrade changes only configuration files. It may change resource arguments, dependencies, or infrastructure behavior.

# 🗁 Module Upgrade Workflow

A controlled upgrade process should follow these steps:

```mermaid
flowchart TD
    A["Identify Available Module Release"] --> B["Review Release Notes"]
    B --> C["Check Compatibility"]
    C --> D["Update Version Constraint"]
    D --> E["Run terraform init"]
    E --> F["Run terraform validate"]
    F --> G["Review terraform plan"]
    G --> H{"Changes Approved?"}
    H -->|No| I["Investigate or Revert"]
    H -->|Yes| J["Apply in Test Environment"]
    J --> K["Verify Infrastructure"]
    K --> L["Promote to Production"]
```

This workflow reduces the likelihood of unexpected infrastructure changes.

# 🗁 Breaking Changes and Major Releases

Breaking changes require particular attention because they can affect existing module consumers.

Consider an earlier module interface:

```hcl
variable "instance_size" {
  type    = string
  default = "t3.micro"
}
```

A later release changes the variable name:

```hcl
variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

Existing configurations using `instance_size` will fail unless they are updated.

The new release should therefore be treated as a major version when the old interface is no longer supported.

A good migration process includes:

* Identifying removed or renamed inputs.
* Documenting changed outputs.
* Providing migration instructions.
* Testing existing module consumers.
* Publishing a new major version.
* Allowing consumers to upgrade deliberately.

# 🗁 Backward Compatibility

Backward compatibility means new module releases continue supporting existing valid configurations.

For example, adding an optional variable is generally backward-compatible:

```hcl
variable "enable_monitoring" {
  description = "Whether monitoring should be enabled"
  type        = bool
  default     = true
}
```

Existing callers do not need to provide the new variable because it has a default.

By contrast, adding a required variable without a default can break existing consumers.

A stable module interface makes upgrades easier and reduces maintenance costs.

# 🗁 Module Release Channels

Some teams use release channels to organize module development and deployment.

Example:

| Channel | Purpose |
|---|---|
| Development | Active feature development |
| Alpha | Early experimental releases |
| Beta | Feature-complete testing |
| Release candidate | Final pre-release validation |
| Stable | Production-ready releases |

Semantic Versioning supports pre-release identifiers.

Examples:

```text
1.0.0-alpha.1
1.0.0-beta.1
1.0.0-rc.1
1.0.0
```

Pre-release versions should generally be used for testing rather than automatically adopted by production environments.

# 🗁 Module Versioning Best Practices

* Follow Semantic Versioning consistently.
* Use major versions for breaking interface changes.
* Use minor versions for backward-compatible features.
* Use patch versions for backward-compatible fixes.
* Publish immutable Git release tags.
* Prefer explicit versions for production dependencies.
* Review release notes before upgrading.
* Test upgrades in non-production environments.
* Avoid relying on moving Git branches.
* Document breaking changes and migration steps.
* Keep module interfaces stable.
* Use automated validation and testing before releasing modules.

# 🗁 Practical Example

Create a Git-based network module with a versioned release.

**Module repository:**

```text
terraform-network/
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
└── README.md
```

**variables.tf**

```hcl
variable "vpc_cidr" {
  description = "CIDR range for the VPC"
  type        = string
}

variable "vpc_name" {
  description = "Name of the VPC"
  type        = string
}
```

**main.tf**

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr

  tags = {
    Name = var.vpc_name
  }
}
```

**outputs.tf**

```hcl
output "vpc_id" {
  description = "Created VPC ID"
  value       = aws_vpc.main.id
}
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

Commit and release the module:

```bash
git init
git add .
git commit -m "Initial network module"
git tag -a v1.0.0 -m "Initial stable release"
```

Push the repository and tag to its configured remote:

```bash
git remote add origin https://github.com/example/terraform-network.git
git push -u origin main
git push origin v1.0.0
```

**Consumer configuration:**

```hcl
module "network" {
  source = "git::https://github.com/example/terraform-network.git?ref=v1.0.0"

  vpc_name = "production-network"
  vpc_cidr = "10.0.0.0/16"
}
```

Initialize and validate:

```bash
terraform init
terraform validate
terraform plan
```

The root configuration now uses a specific, versioned module release.

# 🗁 Summary

Terraform module versioning provides controlled management of reusable infrastructure components.

Key concepts include:

* Semantic Versioning uses `MAJOR.MINOR.PATCH`.
* Registry modules support version constraints.
* Git modules can reference tags, branches, or commits through `ref`.
* Local module sources do not support the `version` argument.
* Monorepos can distribute modules through Git subdirectory sources.
* `.terraform.lock.hcl` locks provider selections, not Registry module versions.
* Module upgrades should be reviewed and tested.
* Breaking changes require deliberate migration.
* Immutable release references improve deployment reproducibility.

Versioned modules allow infrastructure teams to evolve shared components without forcing every environment to adopt changes immediately.
