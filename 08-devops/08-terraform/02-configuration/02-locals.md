# Terraform Locals

Terraform locals allow you to assign reusable names to expressions and values within a module.

They help simplify complex configurations, eliminate repeated expressions, and improve readability.

Unlike input variables, which receive values from outside the module, local values are calculated or defined inside the configuration.

For example, without locals:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "${var.project_name}-${var.environment}-storage"

  tags = {
    Name        = "${var.project_name}-${var.environment}-storage"
    Environment = var.environment
    Project     = var.project_name
  }
}
```

With locals:

```hcl
locals {
  bucket_name = "${var.project_name}-${var.environment}-storage"
}

resource "aws_s3_bucket" "application" {
  bucket = local.bucket_name

  tags = {
    Name        = local.bucket_name
    Environment = var.environment
    Project     = var.project_name
  }
}
```

The second approach avoids repeating the same expression.

# 🗁 Local Values Syntax

Local values are declared using the `locals` block.

General syntax:

```hcl
locals {
  local_name = expression
}
```

Example:

```hcl
locals {
  project_name = "web-application"
  environment  = "development"
  region       = "ap-southeast-1"
}
```

Access local values using the `local` namespace:

```hcl
local.project_name
local.environment
local.region
```

The `locals` block can contain multiple local values.

# 🗁 Locals vs Variables

Variables and locals both provide reusable values, but they serve different purposes.

| Feature | Variables | Locals |
|---|---|---|
| Declaration | `variable` block | `locals` block |
| Reference | `var.name` | `local.name` |
| Main purpose | External configuration inputs | Internal calculated values |
| Values supplied externally | Yes | No |
| Default values | Supported | Not applicable |
| Input validation | Supported | Not applicable |
| Sensitive argument | Supported | Not applicable |
| Scope | Current module | Current module |

Example:

```hcl
variable "environment" {
  type    = string
  default = "production"
}

locals {
  resource_prefix = "company-${var.environment}"
}
```

Here, `environment` is an input variable, while `resource_prefix` is an internal local value derived from it.

# 🗁 Using Locals in Resources

Local values can be referenced inside resource definitions.

Example:

```hcl
variable "project_name" {
  type    = string
  default = "application"
}

variable "environment" {
  type    = string
  default = "development"
}

locals {
  resource_name = "${var.project_name}-${var.environment}"
}

resource "aws_s3_bucket" "application" {
  bucket = "${local.resource_name}-storage"

  tags = {
    Name        = local.resource_name
    Environment = var.environment
  }
}
```

This keeps resource definitions concise and consistent.

# 🗁 Calculated Local Values

Local values can contain expressions and calculations.

Example:

```hcl
variable "instance_count" {
  type    = number
  default = 3
}

locals {
  total_instances = var.instance_count
  doubled_count   = var.instance_count * 2
  instance_limit  = var.instance_count > 5 ? 5 : var.instance_count
}
```

Access the calculated values:

```hcl
output "total_instances" {
  value = local.total_instances
}

output "doubled_count" {
  value = local.doubled_count
}

output "instance_limit" {
  value = local.instance_limit
}
```

Terraform evaluates these expressions when processing the configuration.

# 🗁 String Formatting with Locals

Locals are useful for constructing resource names and labels.

Example:

```hcl
variable "project" {
  type    = string
  default = "inventory"
}

variable "environment" {
  type    = string
  default = "production"
}

locals {
  application_name = "${var.project}-${var.environment}"
  bucket_name      = "${local.application_name}-storage"
  log_group_name   = "/applications/${local.application_name}"
}
```

The resulting values are:

| Local | Result |
|---|---|
| `application_name` | `inventory-production` |
| `bucket_name` | `inventory-production-storage` |
| `log_group_name` | `/applications/inventory-production` |

String interpolation makes it easier to build consistent naming conventions.

# 🗁 Locals with Conditional Expressions

Local values can use conditional expressions.

General syntax:

```hcl
condition ? true_value : false_value
```

Example:

```hcl
variable "environment" {
  type    = string
  default = "development"
}

locals {
  instance_type = var.environment == "production" ? "t3.medium" : "t3.micro"
}
```

Use the result:

```hcl
resource "aws_instance" "application" {
  ami           = var.ami_id
  instance_type = local.instance_type
}
```

This allows infrastructure configuration to adapt based on input values.

# 🗁 Locals with Collections

Locals can define lists, sets, and maps.

Example:

```hcl
locals {
  environments = [
    "development",
    "staging",
    "production"
  ]

  common_tags = {
    ManagedBy   = "Terraform"
    Application = "Inventory"
    Department  = "Engineering"
  }

  instance_types = {
    development = "t3.micro"
    staging     = "t3.small"
    production  = "t3.medium"
  }
}
```

Access individual values:

```hcl
local.environments[0]
local.common_tags["ManagedBy"]
local.instance_types["production"]
```

These collections can be reused throughout the module.

# 🗁 Common Tags with Locals

A common Terraform practice is defining shared resource tags in one local value.

Example:

```hcl
variable "environment" {
  type    = string
  default = "development"
}

locals {
  common_tags = {
    ManagedBy   = "Terraform"
    Environment = var.environment
    Project     = "WebPlatform"
  }
}
```

Use the common tags in multiple resources:

```hcl
resource "aws_s3_bucket" "application" {
  bucket = "company-application-storage"

  tags = local.common_tags
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  tags = local.common_tags
}
```

This ensures consistent tagging across infrastructure resources.

# 🗁 Merging Local Maps

Terraform provides the `merge()` function to combine maps or objects.

Example:

```hcl
variable "environment" {
  type    = string
  default = "production"
}

locals {
  common_tags = {
    ManagedBy = "Terraform"
    Project   = "WebPlatform"
  }

  environment_tags = {
    Environment = var.environment
    CostCenter  = "IT-001"
  }

  resource_tags = merge(
    local.common_tags,
    local.environment_tags
  )
}
```

The resulting map contains all entries from both maps.

When keys overlap, values from later arguments take precedence.

Example:

```hcl
locals {
  default_tags = {
    Environment = "development"
    ManagedBy   = "Terraform"
  }

  production_tags = {
    Environment = "production"
  }

  final_tags = merge(
    local.default_tags,
    local.production_tags
  )
}
```

The final `Environment` value is `production`.

# 🗁 Locals with For Expressions

For expressions transform collections into new collections.

Example:

```hcl
variable "servers" {
  type = list(string)

  default = [
    "web",
    "api",
    "worker"
  ]
}

locals {
  server_names = [
    for server in var.servers :
    "company-${server}"
  ]
}
```

The resulting list is:

```hcl
[
  "company-web",
  "company-api",
  "company-worker"
]
```

A map can also be constructed:

```hcl
locals {
  server_map = {
    for server in var.servers :
    server => upper(server)
  }
}
```

This produces a map containing each server name and its uppercase equivalent.

# 🗁 Locals with Terraform Functions

Locals can use built-in Terraform functions to transform and process values.

Example:

```hcl
variable "project_name" {
  type    = string
  default = "Web Platform"
}

variable "allowed_ports" {
  type    = list(number)
  default = [80, 443, 8080]
}

locals {
  normalized_name = lower(replace(var.project_name, " ", "-"))
  port_count      = length(var.allowed_ports)
  port_list       = join(", ", [for port in var.allowed_ports : tostring(port)])
}
```

Results:

| Local | Result |
|---|---|
| `normalized_name` | `web-platform` |
| `port_count` | `3` |
| `port_list` | `80, 443, 8080` |

Functions make locals useful for normalization, formatting, and collection processing.

# 🗁 Multiple Locals Blocks

Terraform allows multiple `locals` blocks within the same module.

Example:

```hcl
locals {
  project_name = "inventory"
  environment  = "production"
}

locals {
  resource_prefix = "${local.project_name}-${local.environment}"
}

locals {
  bucket_name = "${local.resource_prefix}-storage"
}
```

All local values belong to the same module namespace.

However, locals must not form circular dependencies.

For example, one local cannot depend on another local that ultimately depends on the first.

# 🗁 Locals and Dependency Evaluation

Local values can reference variables, data sources, resources, and other locals.

Example:

```hcl
variable "environment" {
  type    = string
  default = "production"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

locals {
  vpc_identifier = aws_vpc.main.id
  environment    = var.environment
}

output "infrastructure_details" {
  value = {
    vpc_id      = local.vpc_identifier
    environment = local.environment
  }
}
```

The VPC ID may be unknown during planning because the resource has not yet been created.

Terraform tracks these dependencies and resolves values when they become available.

# 🗁 Complete Practical Example

This example demonstrates variables, locals, resources, and outputs together.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

variable "project_name" {
  type    = string
  default = "inventory"
}

variable "environment" {
  type    = string
  default = "development"
}

variable "region" {
  type    = string
  default = "ap-southeast-1"
}

variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

provider "aws" {
  region = var.region
}

locals {
  resource_prefix = "${var.project_name}-${var.environment}"

  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }

  bucket_name = "${local.resource_prefix}-storage"
}

resource "aws_s3_bucket" "application" {
  bucket = local.bucket_name

  tags = local.common_tags
}

resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = merge(
    local.common_tags,
    {
      Name = "${local.resource_prefix}-web"
    }
  )
}

output "bucket_name" {
  value = aws_s3_bucket.application.bucket
}

output "instance_id" {
  value = aws_instance.web.id
}

output "resource_prefix" {
  value = local.resource_prefix
}
```

Example variable file:

```hcl
project_name  = "inventory"
environment   = "production"
region        = "ap-southeast-1"
ami_id        = "ami-0123456789abcdef0"
instance_type = "t3.small"
```

Execute:

```bash
terraform init
terraform fmt
terraform validate
terraform plan -var-file="production.tfvars"
terraform apply -var-file="production.tfvars"
```

This example uses locals to centralize naming conventions and common tags.

# 🗁 Common Locals Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Local value not found | Incorrect local name | Verify the `local.name` reference |
| Circular dependency | Locals reference each other indirectly | Redesign the expression dependencies |
| Unexpected result | Incorrect expression or function | Inspect the expression and input types |
| Invalid map operation | Incompatible collection types | Check map and object structures |
| Unknown value during planning | Depends on an infrastructure attribute | Allow Terraform to resolve it during apply |
| Duplicate local declaration | Same local name declared more than once | Use unique names within the module |

# 🗁 Best Practices

* Use locals for calculated and reusable expressions.
* Keep input variables separate from internal calculations.
* Centralize common resource tags.
* Use locals for consistent resource naming.
* Avoid unnecessarily complex local expressions.
* Use descriptive names that communicate purpose.
* Avoid circular dependencies.
* Break large configurations into logical files.
* Prefer direct variable references when a local adds no meaningful clarity.
* Keep environment-specific inputs in variable definitions rather than hardcoding them in locals.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `locals {}` | Declare local values |
| `local.name` | Reference a local value |
| `merge()` | Combine maps or objects |
| `join()` | Combine strings from a list |
| `lower()` | Convert text to lowercase |
| `upper()` | Convert text to uppercase |
| `length()` | Return collection or string length |
| `replace()` | Replace matching text |
| `for` expression | Transform collections |
| `terraform validate` | Validate configuration |

# 🗁 Summary

Terraform locals provide reusable internal values and calculated expressions within a module.

They help simplify resource definitions, centralize naming conventions, manage shared tags, and transform configuration data.

Variables provide external inputs, while locals organize and calculate values derived from those inputs or other configuration elements.

The next topic introduces Terraform outputs, which expose useful information from a Terraform configuration to users, automation systems, and other modules.
