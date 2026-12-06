# Terraform Variables

Terraform variables allow you to parameterize infrastructure configurations instead of hardcoding values directly into resource definitions.

They make Terraform configurations reusable, maintainable, and adaptable to different environments.

For example, the same Terraform configuration can deploy infrastructure in development, staging, and production by supplying different variable values.

Without variables:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0123456789abcdef0"
  instance_type = "t3.micro"
}
```

With variables:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type
}
```

The second approach separates infrastructure logic from environment-specific configuration.

# 🗁 Variable Declaration

Terraform variables are declared using the `variable` block.

General syntax:

```hcl
variable "<VARIABLE_NAME>" {
  description = "Variable description"
  type        = string
  default     = "value"
}
```

Example:

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

The variable can be accessed using:

```hcl
var.instance_type
```

# 🗁 Variable Block Attributes

A variable block supports several important arguments.

| Argument | Description |
|---|---|
| `type` | Defines the expected data type |
| `default` | Provides a default value |
| `description` | Documents the variable |
| `sensitive` | Marks the value as sensitive |
| `nullable` | Controls whether null is accepted |
| `validation` | Defines custom validation rules |
| `ephemeral` | Prevents the value from being persisted in Terraform state or plan files |

Example:

```hcl
variable "database_password" {
  description = "Database authentication password"
  type        = string
  sensitive   = true
}
```

# 🗁 Using Variables

Variables are referenced with the `var` namespace.

Example:

```hcl
variable "region" {
  type    = string
  default = "ap-southeast-1"
}

provider "aws" {
  region = var.region
}
```

Another example:

```hcl
variable "environment" {
  type    = string
  default = "development"
}

resource "aws_s3_bucket" "application" {
  bucket = "company-${var.environment}-storage"
}
```

Terraform evaluates variable references when processing the configuration.

# 🗁 Terraform Variable Types

Terraform supports primitive and complex types.

Primitive types:

* `string`
* `number`
* `bool`

Complex types:

* `list`
* `set`
* `map`
* `object`
* `tuple`

The `any` type can also be used when a value's exact type is not known in advance, although it should be used selectively.

# 🗁 String Variables

A string represents text.

```hcl
variable "environment" {
  type    = string
  default = "production"
}
```

Usage:

```hcl
tags = {
  Environment = var.environment
}
```

# 🗁 Number Variables

A number represents numeric values.

```hcl
variable "instance_count" {
  type    = number
  default = 3
}
```

Usage:

```hcl
resource "aws_instance" "web" {
  count = var.instance_count

  ami           = var.ami_id
  instance_type = "t3.micro"
}
```

# 🗁 Boolean Variables

A boolean represents either `true` or `false`.

```hcl
variable "enable_monitoring" {
  type    = bool
  default = true
}
```

Usage:

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = "t3.micro"

  monitoring = var.enable_monitoring
}
```

# 🗁 List Variables

A list stores an ordered collection of values of the same element type.

```hcl
variable "availability_zones" {
  type = list(string)

  default = [
    "ap-southeast-1a",
    "ap-southeast-1b",
    "ap-southeast-1c"
  ]
}
```

Access an individual element:

```hcl
var.availability_zones[0]
```

Iterate over the list:

```hcl
resource "aws_subnet" "public" {
  count = length(var.availability_zones)

  availability_zone = var.availability_zones[count.index]
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index)
}
```

# 🗁 Set Variables

A set stores unique values without guaranteeing a particular ordering.

```hcl
variable "allowed_ports" {
  type = set(number)

  default = [
    80,
    443,
    8080
  ]
}
```

Sets are useful when duplicate values should be eliminated.

Example:

```hcl
variable "allowed_regions" {
  type = set(string)

  default = [
    "ap-southeast-1",
    "us-east-1"
  ]
}
```

# 🗁 Map Variables

A map stores key-value pairs where all values have the same element type.

```hcl
variable "instance_types" {
  type = map(string)

  default = {
    development = "t3.micro"
    staging     = "t3.small"
    production  = "t3.medium"
  }
}
```

Access a value:

```hcl
var.instance_types["production"]
```

Use a map to select an environment-specific value:

```hcl
variable "environment" {
  type    = string
  default = "development"
}

resource "aws_instance" "application" {
  ami = var.ami_id

  instance_type = var.instance_types[var.environment]
}
```

# 🗁 Object Variables

An object groups multiple named attributes that can have different types.

```hcl
variable "application" {
  type = object({
    name        = string
    environment = string
    port        = number
    enabled     = bool
  })

  default = {
    name        = "web-application"
    environment = "development"
    port        = 8080
    enabled     = true
  }
}
```

Access individual attributes:

```hcl
var.application.name
var.application.port
var.application.enabled
```

Objects are useful for grouping related configuration values into a structured input.

# 🗁 Tuple Variables

A tuple is an ordered collection where each element can have a different type.

```hcl
variable "application_settings" {
  type = tuple([
    string,
    number,
    bool
  ])

  default = [
    "web-application",
    8080,
    true
  ]
}
```

Access tuple elements by index:

```hcl
var.application_settings[0]
var.application_settings[1]
var.application_settings[2]
```

Tuples are useful when a fixed sequence of differently typed values is required.

# 🗁 Any Type

The `any` type represents a placeholder for an input type that Terraform can infer or determine during type conversion.

Example:

```hcl
variable "configuration" {
  type = any
}
```

Example value:

```hcl
configuration = {
  name    = "application"
  enabled = true
}
```

Use `any` only when a module genuinely needs flexible input types. Prefer explicit object and collection types when the expected structure is known.

# 🗁 Default Values

The `default` argument defines a fallback value.

Example:

```hcl
variable "region" {
  type    = string
  default = "ap-southeast-1"
}
```

When no value is supplied, Terraform uses the default.

A variable without a default is required unless it receives a value through another supported input mechanism.

Example:

```hcl
variable "project_name" {
  type = string
}
```

Terraform prompts for this variable when an appropriate value is not supplied and interactive input is available.

# 🗁 Variable Input Methods

Terraform supports several ways to provide variable values.

Common methods include:

* Default values
* Command-line `-var` arguments
* Variable definition files
* Automatic variable files
* Environment variables
* Interactive prompts

Different input sources have precedence rules.

Explicit command-line variable arguments override variable definition files, while environment variables have lower precedence than variable files.

# 🗁 Command-Line Variables

Use `-var` to provide a variable value directly.

Example:

```bash
terraform plan \
  -var="region=ap-southeast-1" \
  -var="instance_type=t3.small"
```

Apply with variables:

```bash
terraform apply \
  -var="environment=production"
```

This is useful for temporary values and automation scripts.

Avoid placing sensitive values directly in command-line arguments because they may be exposed through shell history or process information.

# 🗁 Variable Definition Files

Terraform supports `.tfvars` files for supplying variable values.

Create a file named:

`terraform.tfvars`

Example:

```hcl
region        = "ap-southeast-1"
instance_type = "t3.micro"
environment   = "development"
```

Terraform automatically loads a file named `terraform.tfvars`.

It also automatically loads files ending in `.auto.tfvars` and `.auto.tfvars.json`.

Other variable files can be specified explicitly:

```bash
terraform plan -var-file="production.tfvars"
```

Apply using a variable file:

```bash
terraform apply -var-file="production.tfvars"
```

# 🗁 Environment Variables

Terraform supports environment variables with the `TF_VAR_` prefix.

For example:

```bash
export TF_VAR_region="ap-southeast-1"
export TF_VAR_environment="production"
```

PowerShell:

```powershell
$env:TF_VAR_region = "ap-southeast-1"
$env:TF_VAR_environment = "production"
```

Terraform maps these values to the corresponding declared input variables.

Environment variables are useful in CI/CD pipelines and automated execution environments.

# 🗁 Variable Precedence

When the same variable receives multiple values, Terraform uses a defined precedence order.

From lower to higher precedence:

1. Environment variables such as `TF_VAR_name`
2. `terraform.tfvars`
3. `terraform.tfvars.json`
4. Automatically loaded `*.auto.tfvars` and `*.auto.tfvars.json` files, in lexical filename order
5. Explicit `-var` and `-var-file` command-line options, in command-line order

Later command-line assignments override earlier assignments for the same variable.

Understanding precedence helps prevent unexpected configuration values.

# 🗁 Variable Validation

Terraform allows custom validation rules inside variable declarations.

Example:

```hcl
variable "environment" {
  type        = string
  description = "Deployment environment"

  validation {
    condition = contains(
      ["development", "staging", "production"],
      var.environment
    )

    error_message = "Environment must be development, staging, or production."
  }
}
```

The `condition` must evaluate to true for the supplied value to be accepted.

Validation is useful for enforcing allowed values, numeric ranges, naming conventions, and other input requirements.

# 🗁 Numeric Validation

Example:

```hcl
variable "instance_count" {
  type    = number
  default = 2

  validation {
    condition = (
      var.instance_count >= 1 &&
      var.instance_count <= 10
    )

    error_message = "Instance count must be between 1 and 10."
  }
}
```

This prevents invalid instance counts from being accepted.

# 🗁 String Validation

Example:

```hcl
variable "project_name" {
  type = string

  validation {
    condition     = length(var.project_name) >= 3
    error_message = "Project name must contain at least three characters."
  }
}
```

Additional functions such as `regex`, `can`, and `length` can help validate string inputs.

# 🗁 Sensitive Variables

The `sensitive` argument marks a variable as sensitive.

Example:

```hcl
variable "database_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

Terraform redacts sensitive values in many CLI outputs.

However, sensitivity does not automatically encrypt values in state files or prevent them from being stored there.

Use secure state storage and dedicated secret-management systems for sensitive information.

# 🗁 Nullable Variables

By default, Terraform variables can accept `null` in situations where their type allows it.

Set `nullable = false` when a variable must have a non-null value.

Example:

```hcl
variable "environment" {
  type     = string
  nullable = false
  default  = "development"
}
```

This prevents callers from explicitly assigning `null` to the variable.

# 🗁 Ephemeral Variables

Ephemeral variables allow sensitive or temporary values to be used without persisting those values in Terraform state or plan files.

Example:

```hcl
variable "temporary_token" {
  type      = string
  sensitive = true
  ephemeral = true
}
```

Ephemeral values have restrictions on where they can be referenced. They are intended for supported contexts that do not require persisting their values.

This is particularly useful for temporary credentials and short-lived authentication tokens.

# 🗁 Variable Files and Project Structure

A practical Terraform project can organize variable definitions and values separately.

Example:

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tf
├── terraform.tfvars
├── development.tfvars
└── production.tfvars
```

Typical responsibilities:

| File | Purpose |
|---|---|
| `main.tf` | Main resource definitions |
| `variables.tf` | Input variable declarations |
| `outputs.tf` | Output declarations |
| `providers.tf` | Provider configurations |
| `terraform.tf` | Terraform and provider requirements |
| `terraform.tfvars` | Default environment values |
| `development.tfvars` | Development-specific values |
| `production.tfvars` | Production-specific values |

Terraform loads all `.tf` files in a module directory as one configuration. The filenames provide organization rather than defining execution order.

# 🗁 Complete Practical Example

Project configuration:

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
  region = var.region
}

variable "region" {
  type    = string
  default = "ap-southeast-1"
}

variable "environment" {
  type = string

  validation {
    condition = contains(
      ["development", "staging", "production"],
      var.environment
    )

    error_message = "Invalid deployment environment."
  }
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "instance_count" {
  type    = number
  default = 1

  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 5
    error_message = "Instance count must be between 1 and 5."
  }
}

resource "aws_instance" "application" {
  count = var.instance_count

  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = "${var.environment}-application-${count.index + 1}"
    Environment = var.environment
  }
}

output "instance_ids" {
  value = aws_instance.application[*].id
}
```

The example also requires a declaration for `ami_id`, which can be added as:

```hcl
variable "ami_id" {
  type        = string
  description = "AMI identifier for the application instances"
}
```

Example `production.tfvars`:

```hcl
region         = "ap-southeast-1"
environment    = "production"
instance_type  = "t3.small"
instance_count = 2
ami_id         = "ami-0123456789abcdef0"
```

Run:

```bash
terraform init
terraform fmt
terraform validate
terraform plan -var-file="production.tfvars"
terraform apply -var-file="production.tfvars"
```

This configuration demonstrates reusable infrastructure definitions with environment-specific inputs.

# 🗁 Common Variable Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| No value for required variable | No value supplied | Provide a default or input value |
| Invalid value | Type mismatch | Check the declared type |
| Validation failure | Custom condition is false | Correct the supplied value |
| Unexpected environment | Variable precedence | Inspect all input sources |
| Sensitive value exposed | Secret handled as ordinary data | Mark sensitive and use secure secret storage |
| Null value rejected | `nullable = false` | Supply a non-null value |
| Missing variable declaration | Reference does not match a declared input | Check variable names and declarations |

# 🗁 Best Practices

* Declare input variables in a dedicated `variables.tf` file.
* Define explicit types for variables.
* Add descriptions to important inputs.
* Use validation rules for critical configuration constraints.
* Keep environment-specific values outside resource definitions.
* Use separate variable files for different environments.
* Avoid committing sensitive `.tfvars` files.
* Mark sensitive inputs with `sensitive = true`.
* Remember that sensitive marking does not encrypt Terraform state.
* Prefer ephemeral variables for supported temporary values.
* Avoid excessive use of the `any` type.
* Use consistent naming conventions.
* Document required variables and their expected values.

# 🗁 Quick Reference

| Syntax | Purpose |
|---|---|
| `variable "name" {}` | Declare an input variable |
| `var.name` | Reference a variable |
| `type = string` | Declare a string variable |
| `default = "value"` | Set a default value |
| `sensitive = true` | Mark a value as sensitive |
| `nullable = false` | Reject null input |
| `validation {}` | Define custom validation |
| `-var="name=value"` | Supply a CLI variable |
| `-var-file="file.tfvars"` | Load a variable file |
| `TF_VAR_name` | Supply a variable through the environment |

# 🗁 Summary

Terraform variables provide reusable inputs for infrastructure configurations.

They support primitive and complex data types, default values, validation, sensitive values, and multiple input mechanisms.

Using variables effectively separates infrastructure logic from environment-specific settings, making Terraform projects easier to maintain, test, and reuse.

The next topic introduces Terraform locals, which allow you to define reusable expressions and calculated values within a module.
