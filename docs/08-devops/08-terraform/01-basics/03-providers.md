# Terraform Providers

Terraform providers are plugins that allow Terraform to interact with external platforms, infrastructure services, and APIs.

Terraform itself provides the core engine for reading configuration, building execution plans, and managing state. Providers implement the platform-specific operations required to create, read, update, and delete resources.

Examples of platforms supported by providers include:

* AWS
* Microsoft Azure
* Google Cloud Platform
* Kubernetes
* Docker
* GitHub
* Cloudflare
* PostgreSQL

Each provider exposes a collection of resources and data sources that Terraform configurations can use.

# 🗁 How Providers Work

A provider acts as an integration layer between Terraform and an external API.

For example, when Terraform manages an AWS virtual machine, the AWS provider translates Terraform operations into API requests that AWS understands.

```mermaid
flowchart TD
    A["Terraform Configuration"] --> B["Terraform Core"]
    B --> C["Provider Plugin"]
    C --> D["External Platform API"]
    D --> E["Infrastructure Resources"]
    E --> D
    D --> C
    C --> B
    B --> F["Terraform State"]
```

The provider is responsible for platform-specific behavior, including:

* Authentication
* API communication
* Resource creation
* Resource updates
* Resource deletion
* Data retrieval
* Error handling

# 🗁 Provider Sources

Terraform providers are distributed through provider registries.

The primary public registry is the HashiCorp Terraform Registry:

`https://registry.terraform.io/`

Provider source addresses generally follow this structure:

```text
<NAMESPACE>/<TYPE>
```

Example:

```text
hashicorp/aws
hashicorp/azurerm
hashicorp/google
hashicorp/kubernetes
kreuzwerker/docker
integrations/github
```

The namespace identifies the provider publisher, while the type identifies the provider.

A fully qualified provider source address includes the registry hostname:

```text
registry.terraform.io/hashicorp/aws
```

# 🗁 Required Providers Block

Terraform uses the `required_providers` block to declare provider dependencies.

Example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

Explanation:

| Attribute | Description |
|---|---|
| `aws` | Local provider name used in configuration |
| `source` | Provider registry address |
| `version` | Acceptable provider version constraint |

The local name does not necessarily have to match the provider type, although using the conventional name improves readability.

# 🗁 Configuring a Provider

A provider block configures how Terraform connects to an external platform.

Example using AWS:

```hcl
provider "aws" {
  region = "ap-southeast-1"
}
```

The provider block specifies the AWS region.

Authentication should generally use an external credential mechanism, such as environment variables, shared credentials files, or an assigned machine identity.

Avoid placing long-lived access keys directly inside Terraform configuration files.

# 🗁 Complete Provider Configuration

A basic AWS configuration:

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
  region = "ap-southeast-1"
}
```

Initialize the project:

```bash
terraform init
```

Terraform downloads the required provider plugin and prepares the working directory.

# 🗁 Provider Installation

Terraform providers are installed during initialization.

Run:

```bash
terraform init
```

Terraform performs several tasks:

1. Reads the Terraform configuration.
2. Identifies required providers.
3. Resolves provider versions.
4. Downloads provider packages.
5. Creates or updates the dependency lock file.
6. Prepares the working directory.

Downloaded provider plugins are stored in Terraform's local plugin cache or working-directory data, depending on the configuration.

# 🗁 Provider Version Constraints

Provider versions can be restricted using version constraints.

| Constraint | Meaning |
|---|---|
| `5.0.0` | Exactly version 5.0.0 |
| `>= 5.0` | Version 5.0 or newer |
| `> 5.0` | Newer than version 5.0 |
| `< 6.0` | Older than version 6.0 |
| `~> 5.0` | Version 5.x, allowing compatible minor updates |
| `~> 5.2` | Version 5.2 or newer within the 5.x series, below 6.0 |

Example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0, < 6.0"
    }
  }
}
```

Version constraints help control compatibility and reduce unexpected changes during initialization.

# 🗁 Dependency Lock File

Terraform creates a dependency lock file named:

```text
.terraform.lock.hcl
```

This file records the selected provider versions and package checksums.

Example:

```hcl
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.0.0"
  constraints = "~> 5.0"

  hashes = [
    "h1:example-checksum"
  ]
}
```

The checksum above is illustrative.

The lock file provides reproducibility by helping Terraform select the same provider versions across different machines.

Best practices:

* Commit `.terraform.lock.hcl` to version control.
* Review provider updates before accepting them.
* Avoid manually editing lock-file contents.
* Use `terraform init -upgrade` when intentionally upgrading provider dependencies.

# 🗁 Multiple Providers

A Terraform configuration can use multiple providers.

Example:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }

    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"
}

provider "cloudflare" {}
```

This allows one Terraform project to manage infrastructure across multiple platforms.

For example:

* AWS manages compute and networking.
* Cloudflare manages DNS and CDN configuration.

# 🗁 Provider Aliases

Provider aliases allow multiple configurations of the same provider.

This is useful when managing multiple regions, accounts, subscriptions, or environments.

Example:

```hcl
provider "aws" {
  region = "ap-southeast-1"
}

provider "aws" {
  alias  = "us"
  region = "us-east-1"
}
```

The default provider configuration has no alias. The second configuration uses the alias `us`.

Reference an aliased provider from a resource:

```hcl
resource "aws_s3_bucket" "primary" {
  bucket = "example-primary-bucket"
}

resource "aws_s3_bucket" "secondary" {
  provider = aws.us
  bucket   = "example-secondary-bucket"
}
```

The first resource uses the default AWS provider configuration, while the second uses the aliased configuration.

# 🗁 Passing Providers to Modules

Reusable Terraform modules can receive provider configurations from their parent modules.

Example:

```hcl
module "network" {
  source = "./modules/network"

  providers = {
    aws = aws.us
  }
}
```

The child module can then use the supplied AWS provider configuration.

For multiple aliases, the child module must declare the provider configurations it expects through its `configuration_aliases` requirement.

# 🗁 Provider Credentials

Providers often require credentials to authenticate with external platforms.

Common credential sources include:

* Environment variables
* Shared credentials files
* Cloud instance identities
* Managed identities
* Workload identity federation
* External credential processes

Example AWS environment variables:

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_DEFAULT_REGION="ap-southeast-1"
```

PowerShell example:

```powershell
$env:AWS_ACCESS_KEY_ID = "your-access-key"
$env:AWS_SECRET_ACCESS_KEY = "your-secret-key"
$env:AWS_DEFAULT_REGION = "ap-southeast-1"
```

These examples illustrate environment configuration. For production workloads, prefer short-lived credentials or workload identity mechanisms when available.

# 🗁 Provider Development and Custom Providers

Organizations can develop custom Terraform providers when an external service does not have an appropriate existing provider.

A custom provider typically implements:

* Provider configuration
* Authentication
* Resource schemas
* Data source schemas
* CRUD operations
* API integration
* Diagnostics and error reporting

Terraform providers are commonly developed using the Terraform Plugin Framework or other supported provider development approaches.

Custom providers can be distributed through private registries or other controlled installation mechanisms.

# 🗁 Provider Debugging

Useful commands for inspecting provider dependencies include:

```bash
terraform version
terraform providers
terraform init
terraform init -upgrade
```

The `terraform providers` command displays provider requirements associated with the configuration and state.

For detailed diagnostic logs:

```bash
TF_LOG=DEBUG terraform plan
```

On PowerShell:

```powershell
$env:TF_LOG = "DEBUG"
terraform plan
```

Terraform logs may contain sensitive operational details. Protect diagnostic output and remove sensitive information before sharing it.

# 🗁 Common Provider Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Provider not found | Incorrect source address | Verify the provider registry address |
| Version conflict | Incompatible constraints | Review version requirements |
| Authentication failure | Missing or invalid credentials | Verify credential configuration |
| Initialization failure | Registry or network issue | Check connectivity and registry availability |
| Unexpected provider version | Lock file selects another version | Review lock file and constraints |
| Wrong region | Incorrect provider configuration | Verify region and provider alias |
| Module provider error | Missing provider mapping | Configure provider requirements and mappings |

# 🗁 Best Practices

* Declare provider sources explicitly.
* Use appropriate version constraints.
* Commit the dependency lock file.
* Keep provider versions consistent across environments.
* Use separate provider aliases for different accounts or regions.
* Prefer external credential management.
* Avoid hardcoding sensitive credentials.
* Review provider release notes before upgrading.
* Use official or trusted provider publishers.
* Test provider upgrades in non-production environments.

# 🗁 Quick Reference

| Command | Purpose |
|---|---|
| `terraform init` | Install required providers |
| `terraform providers` | Display provider requirements |
| `terraform init -upgrade` | Upgrade provider dependencies within constraints |
| `terraform version` | Display Terraform and provider-related version information |
| `terraform validate` | Validate configuration syntax and internal consistency |

# 🗁 Summary

Terraform providers connect Terraform configurations to external infrastructure platforms and services.

They handle authentication, API communication, and platform-specific resource operations.

Understanding provider sources, version constraints, aliases, credentials, and dependency lock files is essential for building reliable multi-platform infrastructure configurations.

The next topic explores Terraform resources, which represent the infrastructure objects managed through providers.
